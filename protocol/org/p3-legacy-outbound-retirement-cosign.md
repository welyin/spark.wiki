# 阶段四A·P3（legacy 出站停发 + dm 限流豁免扩列）— 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-pull](org-pull) 文头注记（org-pull 出站停发）、
> [org-sync](org-sync) §7 注记（org-share 推送停发）、
> `p2p-dm`（已迁 code 仓库 docs/protocol/foundation/p2p/） §19 限流章节（豁免清单扩列核对）
> 依据文档：[org-member-split-and-legacy-retirement](../../architecture/sync/org-member-split-and-legacy-retirement)
> §4 P3 / §11（P4 入站面保留、删除清单冻结）
> 结论：**修订后通过**（两处停发注记准确；限流豁免扩列与 §20.8 灰度口径
> 的规格同步由本会签落笔，见 §2/§3）

## 1. 停发注记核对（规格 vs 实现）

| 注记声明 | 实现核对 | 结论 |
| --- | --- | --- |
| org-pull-list/org-pull-org 主动发起全部退役（keepalive 对账、手动 sync-now、join 主通道） | `kernel/org_sync/pull.rs`（反熵对账）与 `push.rs` 已删除——`org_sync/` 目录仅余 mod/orgsync_hello/stall_tests/tick；tick S2 legacy reconcile 已删（tick.rs:6、:185-186）；sync-now 改触发 orgsync-hello（orgsync_hello.rs:24-27，pull 计数恒 0） | ✅ |
| org-share 推送（含能力探测回退与 pubsub 兜底）全部删除 | 出站推送路径无残留调用（`build_org_share_request` 仅剩入站应答侧复用，`org_sync/mod.rs:283-286` 组织写入改即时 orgsync-hello）；能力探测已删（host/mod.rs:353） | ✅ |
| 入站面保留（旧端/legacy join 回退路径仍可能呼入，§9.2 校验规则不变），P4 统一清除 | 入站保留：`p2p/host.rs:56-75` trait + `kernel/host/mod.rs:213/:314/:342`（apply_incoming_org_share / handle_org_pull_list / handle_org_pull_org）+ `node/org_direct.rs:308-332` + `gossip.rs:335`；member_auth_status 校验未动（org/pull.rs:33-70）；legacy join 回退路径仍呼出 pull（org_join_ops.rs:301-346） | ✅ |
| 回滚 = 版本回退（未发版 flag-day，无混跑窗口） | 与设计 §4 P3 行（回滚列）一致 | ✅ |

## 2. dm 限流豁免扩列核对（dm.rs vs p2p-dm §19）

实现 `p2p/direct/dm.rs:65-97` `dm_kind_is_rate_limit_exempt` 新增三种豁免
kind：`org-invite-reply` / `org-member-removed` / `orgq-resp`。豁免理由
（dm.rs:72-76 注释）：reply/member-removed 是低频控制类信封（friend-accept
同族先例，join 编排连发会被同一 1 s 桶误限流）；orgq-resp 由请求方主动
拉起，洪泛面由 orgq-req 侧限流守住（req 不豁免口径不动）。

规格同步（本会签落笔）：

1. **p2p-dm.md §19 首部**：内容类清单移除 org-invite-reply/org-member-removed；
   豁免清单新增「组织控制类 org-invite-reply/org-member-removed」与
   「orgq 应答 orgq-resp（req 不豁免口径不动）」两组，附理由；修正追记一条；
2. **p2p-dm.md §19.2 表**：`org-invite-reply` 与 `org-member-removed` 两行的
   「计入限流」改为「限流豁免（P2/P3 起）」；
3. **org-orgsync.md §20.5 末条**：「orgq 两 kind 不在豁免名单」收窄为
   **orgq-req** 不豁免、**orgq-resp 自 P3 起豁免**（与 dm.rs 注释同口径）。

## 3. 连带修订：§20.8 灰度口径（P3 后状态）

org-orgsync.md §20.8 原写「出站按能力探测回退」「能力探测口径」「旧通道
停用按收件人能力」——能力探测已随 P3 出站停发删除（host/mod.rs:353：
pull-org 响应 pluginDocs 恒按旧端口径携带）。已修订：

- 文头注记：并存灰度 → P3 起出站已停发、入站保留至 P4；
- §20.8 首条：出站状态改为「已停发」（列明四个退役发起面 + legacy join
  回退例外）；
- §20.8 能力探测条：标注「P3 起已删除，留档」（原口径保留备查）；
- §20.8 pluginDocs 条：「按收件人能力停用」→「恒按旧端口径携带（不裁剪），
  P4 随 legacy 平面退役」。

另清除 org-pull.md / org-sync.md 两处「待协议守护会签」标注，替换为
会签指向。

## 4. 信封线形与 golden vectors

- 纯出站面删除 + 限流归类调整：所有信封/帧线形零变化（org-pull/org-share
  历史线形留档未删节，dm 信封 §19.1 线形不动）；
- golden vectors（dm_envelope.json / orgsync.json / org.json）无失效——
  向量钉线形与算法，不钉发送时机与限流归类（本轮 code 未触碰向量与构造器，
  未重跑测试）。

## 5. 漂移登记（备查，不阻塞）

1. **出站请求构造器残留**：`p2p/direct/org_share.rs:69/:99`
   `build_pull_list_request`/`build_pull_org_request` 已无调用方（legacy
   join 回退路径内联构造 JSON，未复用）——死代码，提请执行开发随 P4 或
   顺手清理。
2. **`kernel/mod.rs:205` 注释**（org-sync worker 自签 claim 的用途说明）
   P2 会签已登记，本轮仍未清理，继续挂账。
3. **org-known-issues §10**（reconcile 反推 targetRootId 恒为发起方自己）
   描述的是已删除的 TS 对账行为——属「历史线形留档」区的已知问题清单，
   口径不冲突，保留在案。

## 6. 会签结论

**修订后通过**：两处停发注记与实现严格一致（出站代码面已删、入站面保留、
回滚口径同设计）；dm 限流豁免扩列经核对属实并完成 p2p-dm/§20.5 规格同步；
§20.8 灰度口径按 P3 后状态回写。线形与向量零影响。
