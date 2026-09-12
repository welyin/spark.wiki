# 阶段四B SQLite 存储后端 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：SQLite 移动端存储后端（`code/` 未提交部分）——自持薄 FFI
> 封装（libsqlite3-sys）+ Backend 调度枚举 + 平台选型接线 + 契约/持久化
> 测试。
> 设计依据：[sqlite-backend](../architecture/sqlite-backend.md)（含实施偏差
> 注记：rusqlite → libsqlite3-sys 直封装）｜ 规范：
> `coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-p3-retire-review](org-p3-retire-review.md) 等。

## 1. 评审范围

- `core/Cargo.toml`：+`libsqlite3-sys = { version = "0.30", features = ["bundled"] }`
  （注释写明降级理由与选型理由存续）。
- `core/src/storage/sqlite.rs`（新，500 行）：`SqliteStorage` + `Connection`/
  `Statement` 两个内部 unsafe 封装类型 + 5 个单测。
- `storage/mod.rs`：`Backend::{Sled, Sqlite}` 调度枚举（逐方法委托 + flush +
  Debug）。
- `kernel/mod.rs`：`open_storage` 选型（android/ios → sqlite、其余 sled、
  `SPARK_STORAGE_BACKEND` 覆盖口）+ `KernelStorage` 换骨 + 选型单测。
- `kernel/host/*`：`SledStorage` → `Backend` 机械替换。
- 测试：契约移植 + WAL 重开 / Clone 共享 / batch 回滚 / 多线程 busy /
  桌面选型钉住。

## 2. 检查项与结果

### 2.1 FFI 安全性（最高优先，逐 unsafe 块）

| 块 | 核查 | 结论 |
| --- | --- | --- |
| `sqlite_transient()` | `transmute(-1isize)` → 可空函数指针哨兵（SQLITE_TRANSIENT 约定值，从不被调用）；运行期函数规避 const 求值 UB 检查的理由写明 | ✅ |
| `errmsg` | null 双判（db/ptr）+ `CStr::from_ptr` 立即 lossy 复制 | ✅ |
| `Connection::open` | FULLMUTEX 打开；`rc != OK` 时读错误消息后关闭半成品句柄，不泄漏；路径经 `as_encoded_bytes` + CString（NUL 报错不截断） | ✅ |
| `exec_batch` / `prepare` | 缓冲生命周期均在本调用内；prepare 失败无语句泄漏；bind 中途失败 → Statement Drop 配对 finalize | ✅ |
| `Statement::bind` | SQLITE_TRANSIENT（SQLite 内部复制）+ 显式长度——内嵌 NUL 不截断（键值含 NUL 也安全） | ✅ |
| `step_row`/`step_value`/`execute` | ROW/DONE/错误码三分支齐全，错误码携 rc 上抛 | ✅ |
| `column_text` | 指针+字节数成对取、立即复制出切片（注释明写有效期至下次 step/finalize）；NULL → 空串仅作防御（value NOT NULL）；from_utf8 校验失败上抛而非静默 | ✅ |
| Drop 配对 | Statement finalize 先于 Connection close（语句生命周期均在锁内方法作用域，不逃逸）；close 时无未 finalize 语句的断言注释成立 | ✅ |
| 线程安全 | Connection 仅 `unsafe impl Send`（!Sync 保持）；`Arc<Mutex>` 提供 Sync；FULLMUTEX 双保险；毒化处理用全仓惯例 | ✅ |

未发现 FFI 硬伤；健全性注记逐块成立。

### 2.2 语义对齐

- 键序：BINARY  collation = memcmp + 长度决胜，与 sled/Rust str 字节序一致
  （契约测试含非 ASCII 键原样通过）；内嵌 NUL 与极长键（>i32::MAX 不现实）
  无截断面。✅
- scan：`resolved_start/end`（U+10FFFF 上界）映射 SQL 范围比较；
  `start >= end` 与 `limit=0` 不进 SQL 直接空（与 MemoryStorage 防御一致）；
  `LIMIT -1` = 不限；结果物化进 Vec 出锁（与 sled 物化语义一致，无持锁
  长尾）。✅
- batch：BEGIN IMMEDIATE + 逐语句 + COMMIT/ROLLBACK（原错误优先、回滚失败
  仅日志）——故障注入测试钉住整体回滚。✅
- flush：WAL PASSIVE checkpoint（synchronous=NORMAL 下 commit 已保证崩溃
  完整性，checkpoint 仅收拢）——语义注释准确。✅

### 2.3 选型接线

- `cfg!(android/ios)` 为编译期宏求值为运行期 bool——用法正确；覆盖口
  `SPARK_STORAGE_BACKEND=sqlite|sled` 优先于平台默认。✅
- DataManagementService 的「数据文件位置」：sqlite 传 .db 文件路径——
  核实 `measure_disk_info` 用 fs4 total/available（文件路径同样取所在
  文件系统统计，无目录假设）；用量统计走存储层键扫描而非文件大小
  （WAL 伴生文件不影响口径）。✅
- Backend 枚举 Send+Sync 成立（Mutex<Connection: Send>）；host 三处机械
  替换完整（grep 无残留——剩余 SledStorage 引用均为合法的变体构造/
  测试/一处注释已修）。✅

### 2.4 契约测试真等价性

- 同一 `check_storage_contract` 跑在 Memory/sled/SQLite 三后端
  （mod.rs:279 / sled.rs:133 / sqlite.rs:413）——真等价。✅
- 评审加跑 `SPARK_STORAGE_BACKEND=sqlite` 的全量套件（见 §4）——覆盖口
  不只是编译摆设。

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **batch3 遗留：权限测试失能**（`plugin/host_env/mod.rs:432–435`）——
   batch3 插入的 `#[test]` 落在既有注释前，把原 `#[test]` 从
   `access_api_requires_storage_write_permission` 上夺走：该测试**不再
   运行**（never-used 警告）且新增测试带 duplicated attribute 警告。
   → 已修：两个 `#[test]` 各归其位（本轮全量 lib 测试数 511→512 回升
   证实原测试恢复运行）。
2. **选型测试对覆盖口不健壮**（`kernel/mod.rs` `desktop_defaults_to_sled`）——
   带 `SPARK_STORAGE_BACKEND=sqlite` 跑套件时该测试必然失败（覆盖口生效
   是预期行为而非回归）。→ 已修：覆盖口激活时跳过默认断言。
3. **两个测试直读 sled 存储形态**（sqlite 轨暴露，评审加跑覆盖口发现）——
   `kernel_identity::identity_full_lifecycle` 断言 sled 目录存在、
   `kernel_network::node_card_import_lands_unverified_pool_entry` 关停后
   直开 SledStorage 读邻居池——覆盖口下 sled 目录从不创建。
   → 已修：两测试按 `SPARK_STORAGE_BACKEND` 分岔（sqlite 轨断言/直读
   .db 单文件），sled 轨断言不变。
4. 注释残留：`org_sync/mod.rs:12` 头注仍写「存储经 SledStorage 克隆句柄」
   → 已改 Backend 口径。

### 建议（不阻塞）

1. **新 flake 观察**：kernel_plugin_runtime 在本轮默认全量跑出现 1 次
   失败（19+1；随后双跑 2/2 绿）——QuickJS 线程类用例的时序敏感面，
   与存量 flaky（batch1 记录的 deliver 用例）同册，移交测试工程师并案。
2. batch COMMIT 失败路径无显式 ROLLBACK 兜底（SQLite 通常在 commit 失败
   时自动回滚；磁盘满级罕见）——可后续加一行防御。
3. rusqlite 降级自持封装的偏差已在设计文档头注 + Cargo.toml 注释 + 模块
   头注三处记明，处置妥当；建议 crates.io 可达后评估迁回 rusqlite
   （自持 FFI 面随之删除）——记为后续项，不阻塞。
4. 存量挂账依旧（flaky / rustfmt 专项 / P4 门禁项）。

## 4. 验证

- 默认（sled）全量：**1222 passed / 0 failed**（与开发自报一致）。
- `SPARK_STORAGE_BACKEND=sqlite` 全量：**1222 passed / 0 failed**
  （修复 2 后；修复前该轨因选型测试误报 1 败）——SQLite 后端在全部
  kernel 集成测试路径上跑通，契约等价性超出设计要求得证。
- 过程说明：默认轨首跑命中 kernel_plugin_runtime 的一次性 flake（随后
  该套件双跑 2/2 绿，全量 no-fail-fast 复跑全绿）。

## 5. 结论

**修复后通过**。FFI 封装逐 unsafe 块核查无硬伤（资源配对/生命周期/
线程封闭/错误码/文本边界均成立）；语义与 sled 逐条对齐且双轨全量验证；
选型接线与数据治理口径核实正确。两处必须修（batch3 遗留测试失能 +
选型测试环境敏感）已修复并验证。移动端真机冒烟按设计 §4 归移动端
联调批次。
