# M4/M5 渲染测试挂载点速查

> 供 tester 补充方案 §6 测试点 14/15 + M4 测试点 1-4 时参考。

## 通用挂载模板

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { createApp, h } from 'vue';
import ElementPlus from 'element-plus';

function mountApp(component: any, props: Record<string, unknown> = {}, api: any = {}): HTMLElement {
  (window as any).electronAPI = api;
  const host = document.createElement('div');
  document.body.appendChild(host);
  const app = createApp({ render: () => h(component, props) });
  app.use(ElementPlus);
  app.mount(host);
  return host;
}

async function flush(): Promise<void> {
  await new Promise((resolve) => setTimeout(resolve, 0));
  await new Promise((resolve) => setTimeout(resolve, 0));
}

beforeEach(() => {
  localStorage.clear();
});

afterEach(() => {
  vi.restoreAllMocks();
  document.body.innerHTML = '';
});
```

## 移动端布局打桩

`isMobileLayout` 读 `window.matchMedia('(max-width: 768px)')`。

```ts
function mockMobile(isMobile = true) {
  Object.defineProperty(window, 'matchMedia', {
    writable: true,
    value: vi.fn().mockImplementation((query: string) => ({
      matches: isMobile && query.includes('max-width: 768px'),
      media: query,
      addEventListener: vi.fn(),
      removeEventListener: vi.fn(),
    })),
  });
}
```

## SecurityModule

```ts
import SecurityModule from '../../components/mine/SecurityModule.vue';

const host = mountApp(
  SecurityModule,
  { rootId: 'root-render', detailMode: 'drawer' },
  {
    rootIdentity: { changePassword: vi.fn().mockResolvedValue({ success: true }) },
    biometric: {
      check: vi.fn().mockResolvedValue({ available: true, enrolled: true, hasSecret: true }),
      unlock: vi.fn().mockResolvedValue({ rootId: 'root-render', password: 'pw' }),
      storePassword: vi.fn().mockResolvedValue({ success: true }),
      delete: vi.fn().mockResolvedValue({ success: true }),
    },
    recovery: {
      status: vi.fn().mockResolvedValue({ pending: null, readyToConfirm: false }),
      initiate: vi.fn().mockResolvedValue({ success: true }),
      confirm: vi.fn().mockResolvedValue({ success: true }),
      veto: vi.fn().mockResolvedValue({ success: true }),
    },
    devices: { list: vi.fn().mockResolvedValue([]), revoke: vi.fn() },
    updater: { status: vi.fn().mockResolvedValue(null) },
  }
);
```

- 第三栏列表项选择器：`.mine-list-item`
- 默认激活项（`detailMode: 'column'`）：密码面板
- 移动端额外两项：生物识别解锁 / 忘记密码重置（含 inbound 时变「延迟恢复请求」）

## SecurityBiometricPanel

```ts
import SecurityBiometricPanel from '../../components/mine/SecurityBiometricPanel.vue';

localStorage.setItem('spark.settings.biometricUnlock', 'false');
const host = mountApp(
  SecurityBiometricPanel,
  { rootId: 'root-render' },
  {
    biometric: {
      check: vi.fn().mockResolvedValue({ available: true, enrolled: true, hasSecret: true }),
      storePassword: vi.fn().mockResolvedValue({ success: true }),
      delete: vi.fn().mockResolvedValue({ success: true }),
    },
  }
);
```

- 状态行选择器：`.status-row`
- 未开启时显示密码输入框（`.enable-form input[type="password"]`）
- 开启后显示 `.setting-row` + el-switch
- 置灰场景：`available: false`、`enrolled: false`、`hasSecret: false`

## SecurityRecoveryPanel

```ts
import SecurityRecoveryPanel from '../../components/mine/SecurityRecoveryPanel.vue';

const host = mountApp(
  SecurityRecoveryPanel,
  { rootId: 'root-render' },
  {
    biometric: { unlock: vi.fn().mockResolvedValue({ rootId: 'root-render', password: 'pw' }) },
    recovery: {
      status: vi.fn().mockResolvedValue({ pending: null, readyToConfirm: false }),
      initiate: vi.fn().mockResolvedValue({ success: true }),
      confirm: vi.fn().mockResolvedValue({ success: true }),
      veto: vi.fn().mockResolvedValue({ success: true }),
    },
  }
);
```

- 无 pending/inbound：`.panel-desc` 含「24 小时公示期」
- 发起按钮：`.panel-actions button[type="warning"]`
- pending 卡片：`.recovery-card` + `.countdown`
- readyToConfirm 后显示「确认重置」按钮
- inbound 卡片：标题含 `来自「{device}」`

## LoginPage

```ts
import LoginPage from '../../pages/auth/LoginPage.vue';

mockMobile(true);
localStorage.setItem('spark.settings.biometricUnlock', 'true');
const host = mountApp(
  LoginPage,
  { rootId: 'root-render', nickname: 'User' },
  {
    biometric: {
      check: vi.fn().mockResolvedValue({ available: true, enrolled: true, hasSecret: true }),
      unlock: vi.fn().mockResolvedValue({ rootId: 'root-render', password: 'pw' }),
    },
  }
);
```

- 自动解锁：onMounted 后检查 `emit('login', password)` 被调用
- 手动按钮：`.entry-link button` 文本「使用指纹/人脸」
- user-cancelled：mock biometric.unlock reject `'user-cancelled'`，断言手动按钮出现且密码框聚焦
- 失效兜底：mock unlock reject `'key-invalidated'`，断言 `localStorage` 设置项被清除 + `.el-alert` 提示

## RecoverPage 延迟恢复 tab

```ts
import RecoverPage from '../../pages/auth/RecoverPage.vue';

mockMobile(true);
const host = mountApp(
  RecoverPage,
  { rootId: 'root-render' },
  {
    rootIdentity: { recoverMnemonic: vi.fn().mockResolvedValue({ rootId: 'root-render' }) },
    recovery: {
      status: vi.fn().mockResolvedValue({
        pending: { requestId: 'req-1', state: 'initiated', deadline: Date.now() + 3600_000 },
        readyToConfirm: false,
      }),
    },
  }
);
```

- tab 切换：`.recover-tab` 文本「延迟恢复」
- 无 pending：`.delay-status-title` 含「没有进行中的延迟恢复请求」
- 有 pending：`.delay-status-row` 含请求 ID / 状态 / 剩余时间

## App.vue RecoveryUpdated 分支

建议直接单测 `stores/recovery` 的 `handleRecoveryP2pEvent`：

```ts
import { handleRecoveryP2pEvent, inboundRecovery } from '../../stores/recovery';

handleRecoveryP2pEvent('root-render', {
  kind: 'RecoveryUpdated',
  requestId: 'req-1',
  state: 'initiated',
  fromDevice: 'Phone',
  deadline: Date.now() + 3600_000,
  op: 'reset_password',
});

expect(inboundRecovery.value?.fromDevice).toBe('Phone');
```

- `vetoed` / `committed` 会清空 inbound 并调用 `ElMessage.info`

## 倒计时推进

`stores/recovery` 使用 `Date.now()` 和每秒刷新；测试里可用：

```ts
vi.useFakeTimers();
vi.advanceTimersByTime(65_000);
// 断言倒计时文本变化
```

## 错误码断言

恢复相关错误断言：面板中 `.el-message--error` 文案需包含：

| 错误 | 文案 |
| --- | --- |
| `TooEarly` | 尚未到确认时间 |
| `RecoveryVetoed` | 该请求已被否决 |
| `RecoveryPending` | 已有进行中的恢复请求 |
| `RecoveryNotFound` | 请求不存在或已结束 |
| `VetoWindowExpired` | 否决窗口已过 |
| `UnsupportedOp` | 该操作暂不支持 |
