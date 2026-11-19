# SQLite 移动端存储后端设计（阶段四B）

> 状态：**已实施**（2026-09；core 全量测试绿）。实施偏差一处：rusqlite
> 包装层降级为直用其 bundled 底层 `libsqlite3-sys` + 自持薄同步封装
> （实施环境离线拉取不到 rusqlite 本体；选型理由不受影响，详见
> `core/src/storage/sqlite.rs` 模块头注记与 Cargo.toml 依赖注释）。
>
> 依据：[architecture](architecture) §平台差异（桌面 sled / 移动 SQLite，
> Android 先行）；内核存储抽象 `StorageBackend`
> （`code/core/src/storage/mod.rs:109–124`）。归属说明：存储是内核基础层
> 而非同步语义，本文放 architecture/ 根目录，不放 sync/。

## 1. 现状盘点（文件:行号）

- `StorageBackend` trait：`get(&self)` / `scan(&self)` / `put(&mut self)` /
  `delete(&mut self)` / `batch(&mut self)`，键值均 `String`，同步接口
  （`storage/mod.rs:109–124`；「后端自行决定如何在异步运行时中使用」，
  mod.rs:12）；
- 既有后端：`MemoryStorage`（BTreeMap，mod.rs:127–199）与 `SledStorage`
  （`storage/sled.rs`——Clone 共享同一 `sled::Db`（内部 Arc），**p2p 事件
  循环与 kernel 门面各持一份句柄并发访问**，sled.rs:4–6；batch =
  `sled::Batch` 原子应用）；
- 契约测试：`storage/contract.rs::check_storage_contract`（162 行，同一组
  语义断言跑在两个后端上——**新后端必须过同一契约**）；
- 键序语义：字节序（sled）= UTF-8 字节序 = Rust str 字典序，scan 的
  start 含/end 排他 + reverse + limit 语义见 contract.rs 逐条；
- 选择点：`kernel/mod.rs:384–386` `open_storage`——唯一后端打开点
  （`SledStorage::open(data_dir/sled-{rootId})`），src-tauri 只供
  `config.data_dir`，不参与选型；`KernelStorage =
  VersionedStorage<SledStorage>`（kernel/mod.rs:163）是**具体类型**，
  选型改动会碰到它；
- 依赖惯例：Cargo.toml 注释说明选型理由（sled「维护模式 API 冻结可
  接受」、rquickjs 的 bindgen/Android 交叉编译注意事项）；全仓暂无
  rusqlite/sqlx。

## 2. 后端设计

### 2.1 表结构与编码

单表：

```sql
CREATE TABLE IF NOT EXISTS kv (
  key   TEXT PRIMARY KEY COLLATE BINARY,  -- 键即主键
  value TEXT NOT NULL
) WITHOUT ROWID;
```

- `COLLATE BINARY` = UTF-8 字节 memcmp，与 sled 字节序/Rust str 字典序
  **逐字节一致**——契约测试的键序断言（含中文/emoji 非 ASCII 键）原样
  通过；`WITHOUT ROWID` 去二级索引开销（键即主键的纯 KV 形态）；
- 键值均为 TEXT（trait 语义即 String）；`get` 用主键点查。

### 2.2 语义映射

| StorageBackend | SQLite 实现 |
| --- | --- |
| `get` | `SELECT value FROM kv WHERE key = ?1` |
| `put` | `INSERT OR REPLACE INTO kv (key, value) VALUES (?1, ?2)` |
| `delete` | `DELETE FROM kv WHERE key = ?1`（不存在不报错，语义天然一致） |
| `batch` | `conn.transaction()` 内按序应用 → commit——**事务即原子性**，与 `sled::Batch` 对齐；任一语句失败回滚 |
| `scan` | `SELECT key, value FROM kv WHERE key >= ?1 AND key < ?2 ORDER BY key [DESC] [LIMIT ?3]`；start/end 取 `ScanOptions::resolved_start/resolved_end`（U+10FFFF 上界语义在 SQL 比较层天然成立）；`start >= end` 与 `limit=0` 直接返回空（不进 SQL，与 MemoryStorage 的防御一致） |

### 2.3 并发模型（关键裁决）

trait 的 `&mut self` 不表达互斥（ sled 的 Clone 共享证明调用方靠
**Clone 句柄跨线程并发**）。rusqlite `Connection` 是 `Send + !Sync`，
不能照搬 sled 形态。裁决：

- `SqliteStorage { conn: Arc<Mutex<Connection>> }`，`Clone` 共享同一连接；
  所有方法锁内执行（毒化处理用 `unwrap_or_else(|e| e.into_inner())`，
  全仓既有惯例）；
- **单连接串行化是可接受的**： sled 内部同样串行化写；本库负载是
  移动端单用户 KV，读多写少但读写均为毫秒级 sled 同量级操作；
  WAL 模式下读不阻塞写（读快照），单连接 + Mutex 已足够，不引入
  连接池（多连接的 SQLITE_BUSY/快照一致性问题是净负复杂度）；
- PRAGMA 组合（open 时设置）：`journal_mode=WAL`（崩溃完整性 + 读写
  并发）、`synchronous=NORMAL`（WAL 下的标准耐久性/性能平衡点）、
  `busy_timeout=5000`（防极端竞争下 SQLITE_BUSY 上抛）、
  `foreign_keys=OFF`、`page_size` 默认（4096；不预设 4K 页对齐收益，
  实测后再调）。

### 2.4 依赖选型

**rusqlite（`bundled` feature）**，否决 sqlx：

- bundled = vendored SQLite C 源码经 `cc` 编译——无系统库依赖、版本
  确定；Android 交叉编译只需 NDK 工具链（cc 直接可用，**不需要
  libclang**——对照 rquickjs 的 bindgen 坑，这是选型主理由之一）；
- sqlx 是异步优先 + 运行时绑定（sqlx-core/sqlx-sqlite 整棵树），我们的
  trait 是同步接口，零收益、双倍体积；`rusqlite` 同步 API 与 trait
  丝印一致；
- 体积成本：bundled SQLite 约 +1MB 二进制——移动端可接受（QuickJS
  已同量级）。Cargo.toml 依赖注释按既有惯例写明选型理由。

### 2.5 feature gate 与平台选择

- **依赖非可选**（不做 feature gate）：bundled 编译在所有桌面目标上
  同样工作，契约测试可全平台跑；feature gate 节省的是桌面构建时间，
  换来的是「移动端路径在桌面 CI 不可见」的回归盲区——不划算；
- **运行期选型**：`cfg!(target_os = "android")`（iOS 随后同规则）→
  SQLite，其余 → sled；保留测试/诊断覆盖口（KernelConfig 加可选
  覆盖项或环境变量，供桌面跑 SQLite 后端联调）。

### 2.6 接线方式（谁决定用 SQLite）

**决策点在 core 内核，不在 src-tauri**：`open_storage`
（kernel/mod.rs:384）是唯一打开点。引入调度枚举保持 `KernelStorage`
具体类型不变：

```rust
/// 平台选型后的存储后端（KernelStorage = VersionedStorage<Backend>）。
pub enum Backend { Sled(SledStorage), Sqlite(SqliteStorage) }
impl StorageBackend for Backend { /* 逐方法委托 */ }
```

`open_storage` 内按 §2.5 规则构造对应后端装入 `Backend`，其余代码
（VersionedStorage、DataManagementService、全部业务）零感知。弃用
`Box<dyn StorageBackend>`（动态分发无收益，枚举显式且零成本）。

移动端文件位置：与 sled 目录同级——`{data_dir}/sqlite-{rootId}.db`
（WAL 伴生 `-wal`/`-shm` 文件）；`DataManagementService::new` 的参数由
目录改为该文件路径（语义为「数据文件位置」，注释同步）。

### 2.7 存量迁移

**无迁移**：桌面端继续 sled（既有安装不动）；移动端是新平台、无既有
数据。同一账号跨平台不共享存储文件（各自平台本地库 + pdsync 同步），
无需格式互转。

## 3. 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/Cargo.toml` | +`rusqlite = { version = "…", features = ["bundled"] }`（注释写明选型理由） |
| `code/core/src/storage/sqlite.rs`（新） | `SqliteStorage`：open（PRAGMA 组）/get/put/delete/batch（事务）/scan（范围 SQL）+ 单测 |
| `code/core/src/storage/mod.rs` | `pub mod sqlite` + `pub enum Backend` 调度（或 Backend 独立小节） |
| `code/core/src/kernel/mod.rs` | `KernelStorage` 类型改为 `VersionedStorage<Backend>`；`open_storage` 按平台选型；`storage_dir`/DataManagementService 参数语义同步 |
| `code/core/src/storage/contract.rs` | 零改动（契约即复用——新后端接入即受测） |
| `code/src-tauri`（mobile 构建配置） | 确认 data_dir 在 Android app-specific 目录可用；无需选型逻辑 |

## 4. 测试要求

- **契约测试必须跑在 SQLite 上**：`sqlite_passes_storage_contract`
  （tempdir 建库 → `check_storage_contract`），与 Memory/sled 同一组
  断言逐条过（含非 ASCII 键、reverse+limit、空范围、limit=0）；
- 持久化：写入 → 关库重开 → 读回（WAL 模式下含未 checkpoint 数据）；
- Clone 共享：两句柄并发写读一致（Mutex 共享语义）；
- batch 原子性：batch 中故意制造失败语句（如超长/非法——以可构造的
  失败为准），断言整体回滚；
- 并发冒烟：多线程各持 Clone 句柄混合读写 1k 次无 SQLITE_BUSY 上抛
  （busy_timeout 生效）；
- 回归：core 全量绿；桌面端 sled 路径零行为变化（契约对照）；
- 移动端验证：Android 真机/模拟器跑一次 kernel 冒烟（建库、写入、
  重启读回）——归入移动端联调批次。

## 5. 风险

- **Mutex 串行化的长尾**：scan 大结果集持锁期间写被堵——scan 实现
  先把结果集收集进 Vec 再出锁（SQL 游标不留存），与 sled 的物化语义
  一致；大数据集 scan（全库导出）在移动端首次发版前实测一次耗时；
- bundled SQLite 版本升级 = 依赖升级（无系统库漂移），升级时跑契约 +
  持久化用例即可；
- `WITHOUT ROWID` 与 WAL 在 Android 各版本 SQLite… bundled 编译即
  内嵌固定版本，无系统 SQLite 碎片化问题（这正是 bundled 的另一理由）；
- 若未来需要桌面也切 SQLite：选型规则一行改动，契约测试已双侧护航。

## 6. 分级

**本次必须做**：§2 全部（表结构/事务/扫描/并发模型/依赖/选型接线）+
§4 契约与持久化测试。

**可后续做**：桌面 SQLite 联调开关的常态化（CI 加一轨双后端跑契约）；
page_size/mmap 等移动端实测调优；iOS 目标接入（同规则，随 iOS 批次）。

2026-11-19 离线复核。事务 COMMIT 因延迟外键失败时显式 ROLLBACK，单测验证全部写入撤回且同一连接可继续写入。当前 core 与桌面使用 libsqlite3-sys 0.30；缓存的 rusqlite 0.40.2 在原生目标要求 0.38.2。二者共享 SQLite 的 native links，无法在同一图中并存。本轮保留 0.30，未来统一升级底层版本时再替换封装并对照 Android 历史数据库。
