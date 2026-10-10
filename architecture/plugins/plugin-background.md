# 插件后台运行时（QuickJS 沙箱）

> 插件常驻逻辑（bot 消息监听、定时任务等）运行在内核级 QuickJS 沙箱线程中，不依赖任何 UI 视图。ai-chat 与 spark-example 的 Bot 均已迁移至此模式。

## 入口契约

后台入口文件为 `background.ts`（与 `index.ts` 平级），必须为**零依赖纯脚本**：

```typescript
// plugins/<id>/background.ts
// 宿主直接 eval 此脚本，无模块解析——不得 import 任何运行时模块（import type 可用）
// vite 构建时建议 lib 模式独立入口
```

## 后台 JS API（PRELUDE 注入）

| API | 说明 |
| --- | --- |
| `spark.onMessage(handler)` | 监听归属 bot 的消息（bot 来消息时回调，`msgBody` / `sessionId` / `senderPeerId`） |
| `spark.onQuery('contact:delete-bot', handler)` | 宿主反向查询——删除联系人前询问（2s 超时，返回 `false` 阻止删除） |
| `spark.reply(sessionId, text)` | 以 bot 身份回复会话消息 |
| `spark.ensureBot(botId, name, avatar?)` | 注册/确保 bot 联系人存在（botId 不含插件前缀） |
| `spark.log(level, msg)` | 日志输出（debug / info / warn / error），映射宿主编译日志 |
| `spark.docs.{get,put,delete,query,defineCollection}` | 文档操作——与 iframe SDK 同接口，域解析自动兼容 `plugin:{pluginId}` |
| `spark.sys.exec(cmd)` | 执行系统命令（返回 Promise，5s 超时，开关由 per-plugin 配置控制） |
| `spark.sys.fetch(url, opts?)` | HTTP 请求（返回 Promise，10s 超时） |
| `spark.identity.verify({payload, sig, pubKey})` | ed25519 分离签名验签（纯函数 → `boolean`；基础权限 `identity:verify` 免使用时询问） |
| `spark.identity.sign(payload, domain?)` | 域身份签名（→ `{domain, domainId, publicKey, signature, payloadHash}`；域缺省 = `plugin:{pluginId}`；高级权限 `identity:sign` 使用时询问） |
| `spark.messages.sendAppMessage({summary, card?})` | 互动通知写应用会话 `app:{pluginId}`（运行时绑定 plugin_id 不信 JS 自报；`summary` 必填 ≤200 字符、`card` 可选；高级权限 `message:app` + 内核限流 10 条/60s） |
| `spark.data.online{Get,Query,Save,Delete}` | org data-accounts 集合的**在线** orgq 查询/写入（batch3 §3，返回 Promise：投递在线数据账号并等待应答；超时/全离线回退缓存语义/`{queued:true}` 入队确认——与 Tauri 通路口径一致；权限沿用 `storage:read`/`storage:write`）。写入三态应答（accepted/denied/queued）一律以 **resolved 值**返回——**denied 不 reject**，调用方须读值判态，不能用 catch 区分拒绝 |
| `console.*` | 映射宿主日志输出 |

## 构建配置

vite lib 模式多入口构建，后台入口独立产出：

```js
// vite.config.ts 关键配置
build: {
  lib: {
    entry: {
      'views/main': './index.ts',
      'views/background': './background.ts'
    }
  }
}
```

产物 `dist/views/background.js` 由内核启动时读取并 eval 执行。

## 运行时约束

- **一插件一线程一实例**：内核为每个启用后台的插件拉起专用 OS 线程（QuickJS runtime 嵌入二进制 ~1MB），内存堆上限 64MB，栈上限 1MB；
- **回调超时**：单次回调 5s 超时强制中断，防死循环；
- **崩溃隔离**：脚本异常只终止本插件线程（panic 被 catch），不影响其他插件与壳层；
- **零模块解析**：脚本被宿主 eval 执行，不得 import 运行时模块（import type 在编译期擦除，安全）；
- **bot 消息路由**：归属判定的权威来源是内核 session peerId（`bot:{pluginId}:{botId}`），发送者即 bot 本人的消息不回投（防 echo 自激），已注册 bot 的 peerId 才会入选路由；
- **宿主反向查询**：`onQuery` 当前仅支持 `contact:delete-bot`，内核在删除 bot 联系人前向后台查询—2s 内未返回或返回 `false` 则阻止删除。
