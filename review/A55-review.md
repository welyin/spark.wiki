# A55 评审

评审对象：架构任务 A55「sdk.affairs.create 增公开发布声明位」未提交工作区改动（2026-10-09 评审）。
评审基准：wiki/product/bootstrap-plugins/decisions.md 档二-2；wiki/architecture/community-affairs.md §8（参数化扩展口径）；复用 C10 indexer_publish_meta 通路、不得新造。

评审范围（A55 相关文件）：

- `core/src/kernel/affair_ops.rs` / `affair_ops_tests.rs` / `core/tests/kernel_indexer.rs`
- `app/src-tauri/src/commands/affairs.rs`
- `packages/plugin-sdk/src/affair-wire.ts` / `bridge/client.ts` / `tests/affair-wire.test.ts`

验证方式：逐文件 diff 对照 + 实跑测试（非仅目测）：

- `cargo test --lib follow_publish_declaration`（core）：通过；
- `cargo test --test kernel_indexer publish_declaration_auto_announce_e2e`：通过（19.3s，双内核 loopback，含负面对照）；
- `cargo test --lib follow_with_publish_declaration_succeeds_offline`（src-tauri）：通过；
- `packages/plugin-sdk` vitest：affair-wire 10 用例全过（`tests/bridge.test.ts` 红为存量问题，见建议-3）。

## 结论

**通过（无硬伤）**。实现与档二-2 拍板口径一致：选择「声明位」而非独立 publish 接口（拍板原文「增公开发布声明位（或独立 publish 接口）」，两可之一）；严格复用既有 C10 `indexer_publish_meta` 通路，未新造任何协议/通路。

逐要点核对：

1. **线形正确性 ✅** — `publish` 置于创世记录顶层（非 extra），在签名与 `compute_affair_id` 之前入记录，随 affairId 被承诺（内核单测以复算相等证明）；缺省/显式 false 时字段不写入（`input.publish === true` 才展开），SDK 测试断言 `'publish' in draft === false` 且与无字段草稿 canonical 逐字节一致 → 存量逐字节兼容成立；内核门控 `genesis.get("publish").and_then(Value::as_bool) == Some(true)`（affair_ops.rs:423）对 `"true"`/`1`/`{}`/`null` 均 fail-closed，单测覆盖 `"true"` 字符串形态。
2. **内核行为 ✅** — `indexer_publish_meta` 在 `verify_genesis` 全链校验 + 关注簿记 + 创世落库（ingest_local_entries，公告从本地日志复算代际，时序前提满足）之后调用；`let _ =` 吞错，发布失败不影响创世落账；p2p 未启动时 `p2p_broadcast` 报 `NotStarted`（p2p_ops.rs:692）被吞掉，壳层离线测试实证关注照常成功。
3. **权限面 ✅（附讨论，见建议-1）** — 未新增权限位，dispatcher 权限表零改动；create 本就是 `identity.sign` + `affairs.follow`（`affairs:write`）的桥侧组合，声明位随此路径，登记最小必要成立。
4. **测试覆盖 ✅** — 正（true→公告可达 indexer 可搜）、反（未声明不出现在公共索引）、边界（缺省/false/字符串 "true"/extra 同名键优先级）均有；e2e 用 mesh 预热避免 gossipsub 网格未就绪导致的 flaky，不再重发公告，断言严谨。
5. **文档 ⚠️** — 协议线形文档未同步（不合理-1）；工作区混入无关任务改动（不合理-2）。

## 问题清单

### 硬伤

无。

### 不合理

1. **协议文档未登记 `publish` 字段，"零协议变更"自述不准确**（依据：docs/protocol/affairs/affair.md §2.1 创世字段表无 `publish` 行；affair_ops.rs:394-399 自述「零协议变更」）。内核此前对创世未知字段「不解释但承诺」，而本改动使内核第一次**解释**一个创世顶层字段并据此触发 C10 公告行为——语义上这是协议面的行为扩展（向后兼容的参数化扩展，档二-2 已拍板授权，故不定硬伤），但协议文档必须登记：字段名、严格布尔 fail-closed 口径、缺省不携带、关注即公告的触发语义。`docs/protocol/affairs/affair-metadata.md` §4 的公告发起口径同样未提及这一新触发点。
2. **工作区混入 A56（background 视图线形）改动，与 A55 无关**（依据：git status/diff）。`app/src/plugin/manifest.ts`（新文件）、`app/src/plugin/source.ts`、`bridge-dispatcher.ts` 注释、`app-icon.test.ts`、`packages/plugin-sdk/src/index.ts` 注释、`docs/architecture/plugins/runtime-and-trust.md` §4.4、`docs/dev/plugin-development-guide.md`、`app/src/tests/renderer/plugin-manifest.test.ts` 全部是 A56 内容，自述中未提及。评审已将其剥离，但若同批提交将污染 A55 变更集、review 与回滚粒度。
3. **SDK 文档句「缺省/false = 不发布（私有）」在边界上不成立**（依据：affair-wire.ts:238-241 展开顺序）。专用参数优先于 extra 同名键只在 `publish === true` 时成立；当专用参数缺省/false 而 `extra: { publish: true }` 时，extra 的 `publish: true` 照样入记录并触发内核公告——内核门控看的是**记录**而非 SDK 参数。extra 本就是显式逃生舱（任何顶层字段本就可经 extra 注入），行为可接受，但「不发布（私有）」的文档承诺应改为「门控在记录层：创世记录顶层严格布尔 `publish: true` 即发布」，避免读者误以为 SDK 参数是唯一开关。

### 建议

1. **公开发布的权限语义值得在决策档补一笔**。publish:true 会把 title/summary/tags 洪泛进全网公共目录，是隐私语义升级，却与普通写共用 `affairs:write`。档二-2 拍板未要求新权限位、缺省 fail-closed 也可辩护，但建议在 decisions.md 档二-2 下补一行拍板记录：为何不新增 `affairs:publish` 位、插件创建流是否要求 UI 层显式用户确认，免得后续复查时重新争论。
2. **放大效应确认有意为之**。任何关注者 follow 一条 `publish: true` 创世都会再发一次公告（affair_ops.rs:418-424 注释已援引 affair-metadata §4 多源洪泛/§5 去重口径，行为无害），建议在 affair-metadata.md 同步触发点时把「关注即转发」写成显式口径而非仅靠代码注释。
3. **`packages/plugin-sdk/tests/bridge.test.ts` 红为存量问题**（`describe is not defined`，未导入 vitest globals，186f7a2 引入），与 A55 无关，但全量跑 SDK 测试会红，建议顺手修。
4. 内核单测边界形态可补 `publish: 1` / `{}` / `null`（语义上 `as_bool` 已 fail-closed，属锦上添花）。

## 建议修复方案

按优先级：

1. **拆提交（对应不合理-2）**：A56 相关文件（manifest.ts、source.ts、bridge-dispatcher.ts、app-icon.test.ts、index.ts、两份 docs、plugin-manifest.test.ts）从 A55 变更集中剥离，各自成 commit。
2. **补协议文档（对应不合理-1、建议-2）**：
   - `docs/protocol/affairs/affair.md` §2.1 字段表增 `publish` 行：可选，严格布尔（仅 `true` 生效，其余形态被承诺但不触发行为），缺省不携带；声明公开的事务关注/创世入站后触发 affair-metadata §4 元数据公告；
   - `docs/protocol/affairs/affair-metadata.md` §4 公告发起口径补触发点：创世 `publish: true` 时 `affair_follow` 自动公告，关注者副本收到同声明创世亦转发（重复无害、§5 裁决去重）。
3. **修订 SDK 注释（对应不合理-3）**：affair-wire.ts 的 `publish` 字段注释改为「门控在记录层」口径，并说明与 extra 同名键的非对称优先级（true 覆盖、false/缺省不擦除）。
4. **决策档补录（对应建议-1）**：decisions.md 档二-2 下补权限位拍板记录（共用 affairs:write 的理由 / 是否需要 UI 确认）。
5. **顺手项（建议-3/4）**：修 bridge.test.ts 的 vitest 导入；内核单测补非布尔边界形态用例。
