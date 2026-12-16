---
name: jagat-h5-bridge
description: 在 H5 页面中编写、修改或排查 jagat 全局桥接库（window.jagat / @utown/js-plugin）调用代码时使用，覆盖环境判断、用户与登录态、分享、埋点、页面跳转与唤醒 App、日历事件添加/更新/删除、腾讯插屏与 Banner 广告。出现 jagat.xxx() 调用、判断是否运行在 Jagat App 内、获取昵称头像、从外部浏览器唤醒 App、接入日历或广告、处理 UNSUPPORTED / not_preloaded / creation_failed 等问题时触发。不适用于普通 H5 开发、其他 App 的 JS Bridge 封装、纯 CSS 样式或 UI 还原任务。
---

# jagat H5 桥接库

`jagat` 是 H5 页面与 JAGAT App 原生能力通信的全局桥接库。页面加载 `<script src="https://www.jagat.io/registry/jagat_sdk.js"></script>`（国内可用 `https://www.jagat.cn/registry/jagat_sdk.js`，速度更快）后会在 `window` 挂载 `jagat`；使用 npm 包时通过 `import ut from '@utown/js-plugin'`，初始化后同时挂载 `window.jagat` 和 `window.ut`。下文统一以全局 `jagat` 为例。

本技能是编写调用代码的权威参考：包含全部对外方法签名、参数、返回值、错误结构与常见问题。**编写或修改任何 `jagat` 相关代码前，先读完「一、生成代码前的硬性约束」。**

## 一、生成代码前的硬性约束

### 1. 先判断环境与能力

`inApp()`、`isAndroid()`、`isIos()` 是同步方法，可用于最外层分支；多数方法已内置 App 外降级（如 `openJagatApp()`、`share()`、`track()`），但**日历仅支持 Jagat iOS App，没有降级**，必须先检查能力标记并处理 reject：

```javascript
if (!window.jagatCapabilities?.addCalendarEvent) {
  // 旧版或不支持的 App，隐藏入口或引导升级
}
```

### 2. 严格区分同步方法与异步方法

以下方法返回 `Promise`，**必须**用 `await`、`.then()` 或 `try/catch` 处理：

`getEnv()`、`getUUID()`、`isChinaApp()`、`share()`、`saveImageToAlbum()`、`getLocale()`、`getAccessToken()`、`getUser()`、`addCalendarEvent()`、`updateCalendarEvent()`、`deleteCalendarEvent()`、`showTencentInterstitialAd()`、`createTencentBannerAd()`，以及底层 `exec()`

其余方法（`isAndroid()`、`isIos()`、`inApp()`、`exit()`、`setTitle()`、`track()`、`openWebPageInApp()`、`openJagatApp()`、`openWebPageInBrowser()`、`openVipOrderPageInApp()`、`openMiniInApp()`、`destroyTencentBannerAd()`、`on()`、`off()`、`send()`）是同步的，直接读写返回值。

漏掉 `await` 时拿到的是 `Pending` 状态的 Promise 对象而不是数据，且不会报错，极难排查。异步调用统一包裹 `try/catch`：

```javascript
try {
  const user = await jagat.getUser();
} catch (e) {
  console.error('获取用户信息失败', e); // 桥接通信异常时降级
}
```

> 注意 reject 的值不一定是 `Error`：日历接口 reject 字符串错误码（如 `'UNSUPPORTED'`），广告接口 reject `{ reason, message }` 对象。

### 3. 唤醒类操作与日历新增必须由用户手势触发

`openJagatApp()`、`openWebPageInApp()`、`openWebPageInBrowser()`、`openVipOrderPageInApp()`、`openMiniInApp()`、`share()` 以及 `addCalendarEvent()` **只能**放在用户点击回调中执行。不要在页面加载、定时器、请求回调里自动调用，否则会被浏览器或系统安全策略拦截，表现为"点了没反应"；`addCalendarEvent()` 还会直接以 `'USER_ACTION_REQUIRED'` 拒绝。

### 4. 空值与 Promise reject 兜底

`getEnv()`、`getUUID()`、`getUser()`、`getAccessToken()` 都可能返回 `null`（App 外通常直接返回 `null`/`false`）。使用前必须判空，否则会抛 `Cannot read properties of null`。广告与日历接口的失败通过 reject 返回，不要只写 `.then()` 而漏掉 `.catch()`。

```javascript
const user = await jagat.getUser();
if (!user) {
  /* 未登录态处理 */ return;
}
```

### 5. 埋点属性保持扁平

`track()` 的 `eventAttr` 只传字符串、数字、布尔等基础类型，**禁止**嵌套对象或数组，否则 App 端可能解析失败。`track()` 是同步方法、无返回值，**不要**用返回值做流程判断。App 外初始化完成前的早期 `track()` 调用会自动暂存，并在埋点 SDK 就绪后补发，无需业务方手动延迟。

### 6. 日历接口专用约束

- 仅支持 Jagat iOS App：要求 `window.jagatCapabilities?.addCalendarEvent === true` 且存在 `window.webkit.messageHandlers.callcmd`，否则 reject `'UNSUPPORTED'`（可引导用户升级）。
- 必须在 HTTPS 活动主页面调用；处于 iframe 中会 reject `'FORBIDDEN'`。
- 新增必须由真实用户点击直接发起；更新和删除是同步操作，返回后即可读结果。
- `showEditor` 仅新增有效，必须是 boolean（默认 `false` 静默保存），不能传字符串或数字。
- 更新是改期：仅更新起止时间、时区和重复规则，改期需传完整 `recurrence`；省略 `recurrence` 会改成单次。
- reject 是字符串错误码，不是对象；需按错误码做对应提示。

## 二、API 总览

| 分类 | 方法 | 调用方式 | 说明 |
| :--- | :--- | :--- | :--- |
| 环境与基础 | `isAndroid()` / `isIos()` / `inApp()` | 同步 | 设备与 App 环境判断 |
| 环境与基础 | `getEnv()` | 异步 | 当前环境值 `'TEST'` / `'BETA'` / `'PROD'`，取不到为 `null` |
| 环境与基础 | `getUUID()` | 异步 | 当前设备 id，取不到为 `null` |
| 环境与基础 | `isChinaApp()` | 异步 | 是否处于国内 JAGAT App |
| 环境与基础 | `exit()` | 同步 | 退出或关闭网页 |
| 用户与身份 | `getLocale()` | 异步 | App 内语言或浏览器语言，如 `zh-CN` |
| 用户与身份 | `getUser()` | 异步 | App 内当前用户信息，取不到为 `null` |
| 用户与身份 | `getAccessToken()` | 异步 | App 内登录 token，取不到为 `null` |
| App 交互 | `share({ url, text })` | 异步 | 调用分享，返回是否成功 |
| App 交互 | `saveImageToAlbum(picData)` | 异步 | 保存 Base64 图片到相册 |
| App 交互 | `setTitle(title)` | 同步 | 设置网页标题 |
| App 交互 | `track({ eventName, eventAttr })` | 同步 | 埋点上报，无返回值 |
| 页面跳转 | `openWebPageInApp(url)` | 同步 | App 内打开网页；App 外尝试唤起 App |
| 页面跳转 | `openJagatApp()` | 同步 | 唤醒 JAGAT App（仅 App 外生效） |
| 页面跳转 | `openWebPageInBrowser(url)` | 同步 | 在手机浏览器中打开网页 |
| 页面跳转 | `openVipOrderPageInApp()` | 同步 | 打开 App 内 VIP 订阅页 |
| 页面跳转 | `openMiniInApp({ appletId, path, query })` | 同步 | 打开 App 内小程序 |
| 日历 | `addCalendarEvent(params)` | 异步 | 添加活动到手机日历，返回结果状态 |
| 日历 | `updateCalendarEvent(params)` | 异步 | 改期，返回结果状态 |
| 日历 | `deleteCalendarEvent({ activityId })` | 异步 | 取消活动，删除日程 |
| 广告 | `showTencentInterstitialAd()` | 异步 | 展示一次腾讯插屏广告，关闭后 resolve |
| 广告 | `createTencentBannerAd(containerId, carousel?)` | 异步 | 在指定容器创建腾讯 Banner 广告 |
| 广告 | `destroyTencentBannerAd(containerId)` | 同步 | 销毁腾讯 Banner 广告，无返回值 |
| 底层/事件 | `on(cmd, listener)` / `off(cmd)` | 同步 | 监听/取消原生通知（如 `calendarEventOpened`） |
| 底层/事件 | `send(cmd, params)` / `exec(cmd, params, timeout?)` | 同步 / 异步 | 底层命令调用，`send` 无返回值 |

## 三、环境判断

### `isAndroid(): boolean` / `isIos(): boolean` / `inApp(): boolean`

同步，App 内或 App 外都可以直接调用。`isAndroid()` 与 `isIos()` 都为 `false` 时，多半运行在普通桌面浏览器等非移动端环境。

```javascript
if (jagat.inApp()) {
  document.getElementById('app-only-entry').style.display = 'block';
} else {
  document.getElementById('open-app-guide').style.display = 'block';
}
```

### `getEnv(): Promise<'TEST' | 'BETA' | 'PROD' | null>`

获取当前环境值；App 外或取不到时返回 `null`。环境值固定为以下三个大写字符串，不得写小写或其他变体：

| 枚举值 | 说明 |
| :--- | :--- |
| `'TEST'` | 测试环境 |
| `'BETA'` | 灰度（预发）环境 |
| `'PROD'` | 生产环境 |

```javascript
const env = await jagat.getEnv();
if (env === 'TEST') { /* 测试环境 */ }
```

### `getUUID(): Promise<string | null>`

获取当前设备 id；App 外或取不到时返回 `null`。

### `isChinaApp(): Promise<boolean>`

是否处于国内 JAGAT App，国内版返回 `true`，海外版返回 `false`；App 外返回 `false`。页面初始化阶段可直接 `await`，内部已处理 App 环境配置的加载等待（最多等待约 1 秒，失败回退默认值）。

```javascript
const isChina = await jagat.isChinaApp();
if (isChina) {
  // 国内版本逻辑
} else {
  // 海外版本逻辑
}
```

## 四、用户与身份

### `getLocale(): Promise<string>`

获取 App 内语言或浏览器语言标识，形如 `zh-CN`。

### `getUser(): Promise<UserInfo | null>`

获取 App 内当前用户信息；未登录、App 外或取不到时返回 `null`。返回对象基于 App 返回的 `userInfo`，并补充转换两个字段：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `nickname` | `string` | 用户昵称 |
| `avatar` | `string` | 头像地址（由 `imgData.avatar` 转换） |
| `vip` | `boolean` | 是否是会员（由 `member.member` 转换） |
| `userId` / `countryCode` 等 | - | App 返回的其余字段原样透传 |

```javascript
const user = await jagat.getUser();
if (!user) return; // 未登录降级
document.getElementById('nickname').textContent = user.nickname;
document.getElementById('avatar').src = user.avatar;
```

### `getAccessToken(): Promise<string | null>`

获取 App 内登录 token；App 外或取不到时返回 `null`。

## 五、App 交互

### `share(params): Promise<boolean>`

```ts
share(params: { url: string; text: string }): Promise<boolean>;
```

| 参数 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `url` | `string` | 是 | 分享链接 |
| `text` | `string` | 是 | 分享文本 |

App 内调用原生分享并按结果返回 `true/false`；App 外走系统分享或写入剪贴板后返回 `true`。

```javascript
const ok = await jagat.share({
  url: 'https://example.jagat.cn/*****',
  text: '快来看看这个内容',
});
```

### `saveImageToAlbum(picData): Promise<boolean>`

保存图片到相册，仅支持 PNG 的 Base64 字符串。App 内按原生结果返回 `true/false`；App 外 iOS 走系统分享/下载、Android 走下载并返回 `true`。

```javascript
const ok = await jagat.saveImageToAlbum('iVBORw0KGgoAAAANSUhEUgAA...');
```

### `setTitle(title): void`

设置网页标题（同步）。App 内通知原生设置，App 外直接设置 `document.title`。

### `track(params): void`

上报自定义事件（同步，无返回值）。App 内发送原生埋点；App 外写入 Google Analytics，初始化前的早期调用会自动排队补发。

| 参数 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `eventName` | `string` | 是 | 事件名称 |
| `eventAttr` | `Record<string, any>` | 是 | 事件属性，值只用基础类型 |

```javascript
jagat.track({
  eventName: 'click_buy_button',
  eventAttr: { page: 'detail', productId: 123, position: 'bottom_bar' },
});
```

### `exit(): void`

退出或关闭当前网页（同步）。不可逆操作，调用前建议加二次确认。App 内通知原生退出，App 外调用 `window.close()`。

## 六、页面跳转与唤端

| 方法 | 参数 | 说明 |
| :--- | :--- | :--- |
| `openWebPageInApp(url)` | `url: string` | App 内打开网页；App 外通过中间页尝试唤醒 App |
| `openJagatApp()` | 无 | 仅 App 外生效，通过中间页唤醒 App |
| `openWebPageInBrowser(url)` | `url: string` | App 内让原生用浏览器打开；App 外直接跳转中间页 |
| `openVipOrderPageInApp()` | 无 | 打开 App 内 VIP 订阅页；App 外尝试唤醒 App |
| `openMiniInApp(params)` | `{ appletId: string; path: string; query?: Record<string, any> }` | `path` 默认 `pages/index/index`；`query` 会自动合并 `from: window.location.href` |

以上均为同步方法（`void`），依赖 App 唤醒能力，需由用户点击触发。

```javascript
jagat.openWebPageInApp('https://example.com/detail?id=123');
jagat.openWebPageInBrowser('https://example.com');
jagat.openMiniInApp({ appletId: 'fc2942257239592965', path: 'pages/index/index', query: { from: window.location.href } });
```

> App 内调用跳转类方法时，会自动等待 App 环境配置（国内/海外）就绪后再执行，避免早期调用选错域名；无返回值，无需处理 Promise。

## 七、日历

仅支持 Jagat iOS App，要求 `window.jagatCapabilities?.addCalendarEvent === true`，且需在 HTTPS 活动主页面、真实用户点击回调中调用，避免 iframe。新增和编辑可能等待系统授权/编辑完成，内部已放宽等待超时；更新和删除沿用 20 秒超时。

### `addCalendarEvent(params): Promise<CalendarEventResult>`

添加活动到手机日历。默认静默保存，传 `showEditor: true` 才打开系统编辑页。

| 字段 | 类型 | 必填 | 约定 |
| :--- | :--- | :--- | :--- |
| `activityId` | `string` | 是 | 活动 id，稳定且唯一 |
| `title` | `string` | 是 | 标题，不能为空白 |
| `startTime` / `endTime` | `number` | 是 | Unix 毫秒时间戳，结束需晚于开始 |
| `timeZone` | `string` | 否 | IANA 时区，默认设备当前时区 |
| `location` / `description` | `string` | 否 | 地点和备注 |
| `recurrence` | `CalendarRecurrence` | 否 | `frequency` 支持 `daily`/`weekly`/`monthly`/`yearly`；`interval` 默认 1；`count`（含首次总次数）与 `until`（截止毫秒时间戳）二选一，均省略则无限重复 |
| `showEditor` | `boolean` | 否 | 仅新增有效，默认 `false` 静默保存，不能传字符串或数字 |

```javascript
try {
  const result = await jagat.addCalendarEvent({
    activityId: 'summer-meetup-2027',
    title: 'Jagat 周末活动',
    startTime: Date.parse('2027-07-10T10:00:00+08:00'),
    endTime: Date.parse('2027-07-10T11:00:00+08:00'),
    timeZone: 'Asia/Shanghai',
    recurrence: { frequency: 'weekly', interval: 1, count: 4 },
  });
  // result.status: 'saved' | 'alreadySaved' | 'canceled'
  // result.syncAvailable: 本机能否继续同步
} catch (code) {
  // code 为字符串错误码，如 'USER_ACTION_REQUIRED'、'CALENDAR_PERMISSION_DENIED'
}
```

### `updateCalendarEvent(params): Promise<CalendarEventResult>`

改期时同步更新日程，仅更新起止时间、时区和重复规则，保留标题、地点和备注。改期需传完整排期，省略 `recurrence` 会改成单次；未绑定或用户手动删除后返回 `notFound`。

```javascript
const result = await jagat.updateCalendarEvent({
  activityId: 'summer-meetup-2027',
  startTime: Date.parse('2027-07-11T10:00:00+08:00'),
  endTime: Date.parse('2027-07-11T11:00:00+08:00'),
  timeZone: 'Asia/Shanghai',
  recurrence: { frequency: 'weekly', interval: 1, count: 4 },
});
// result.status: 'updated' | 'unchanged' | 'notFound'
```

### `deleteCalendarEvent({ activityId }): Promise<CalendarEventResult>`

取消活动时删除对应日程，仅需传入 `activityId`，返回 `status: 'deleted' | 'notFound'`。

### 结果状态与异常

`CalendarEventResult`：`{ status: 'saved' | 'alreadySaved' | 'canceled' | 'updated' | 'unchanged' | 'deleted' | 'notFound'; syncAvailable?: boolean }`。`saved` 与 `alreadySaved` 均可展示“已添加”，但只有 `saved` 计入新增。

reject 为字符串错误码：`UNSUPPORTED`（能力缺失/旧版 App）、`USER_ACTION_REQUIRED`（非用户手势触发）、`FORBIDDEN`（不在顶层页面/iframe 中）、`CALENDAR_PERMISSION_DENIED`、`CALENDAR_BUSY`、`CALENDAR_UNAVAILABLE`、`CALENDAR_READ_ONLY`、`CALENDAR_ERROR`、`TIMEOUT` 等，需按错误码做对应提示。

编辑页实际展示时会触发 `calendarEventOpened` 通知，可监听用于埋点：

```javascript
jagat.on('calendarEventOpened', ({ activityId, cid }) => {
  console.log('编辑页已打开', activityId, cid);
});
// npm 包内可导入枚举：import ut, { N2T_SYNC_CMD } from '@utown/js-plugin';
// ut.on(N2T_SYNC_CMD.CALENDAR_EVENT_OPENED, listener);
```

## 八、腾讯广告

### `showTencentInterstitialAd(): Promise<{ reason: string; message: string }>`

展示一次已预加载的腾讯插屏广告，无参数，App 内或 App 外均可调用。广告关闭（或关闭检测 10 秒兜底结束）后 resolve `{ reason: 'closed', message }`；失败时 reject `{ reason, message }`：

| reject reason | 场景 |
| :--- | :--- |
| `'not_preloaded'` | 暂无已预加载素材；内部会自动触发一次预加载，稍后重试即可 |
| `'sdk_not_ready'` | 广告 SDK 尚未就绪 |
| `'already_showing'` | 当前已有插屏正在展示 |
| `'render_error'` | 渲染或关闭检测异常 |

```javascript
jagat.showTencentInterstitialAd().catch((err) => {
  console.warn('插屏展示失败', err.reason, err.message);
});
```

> 首次注册只 push 一次；加载失败后再次预加载会调用 `NATIVE.loadAd` 重试，不会重复注册。广告关闭后约 300ms 自动预加载下一条。

### `createTencentBannerAd(containerId, carousel?): Promise<{ reason: string; message: string }>`

在指定 DOM 容器创建 Banner 广告；每个容器需自行先渲染到页面。App 内或 App 外均可调用，但微信内不填充、iOS 非 QQ 浏览器不支持。

| 参数 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `containerId` | `string` | 是 | 显示 Banner 广告的元素 id |
| `carousel` | `number` | 否 | 轮播间隔毫秒，默认 10000（10 秒），小于 6000 不轮播 |

- 成功或重复调用（创建中/已创建）均 resolve `{ reason: 'already_created', message: 'Banner广告已创建' }`，同容器重复调用不会重复插入广告位。
- 失败 reject 结构：
  - `{ reason: 'not_support', message: '不支持该浏览器!' }`：微信或 iOS 非 QQ 浏览器
  - `{ reason: 'not_containerId', message: 'containerId不存在' }`：容器不存在
  - `{ reason: 'creation_failed', message: res }`：连续 3 次无填充（100002，每 10 秒重试一次）或其他错误码
  - `{ reason: 'destroyed', message: 'Banner广告已销毁' }`：等待结果期间被销毁
- 重试期间复用同一个 Promise，最终一定 settle；必须用 `.catch()` 处理 reject。

```javascript
jagat.createTencentBannerAd('ad_banner', 10000).catch((err) => {
  console.warn('Banner创建失败', err.reason, err.message);
});
```

### `destroyTencentBannerAd(containerId): void`

同步方法，无返回值。销毁指定容器 Banner：清除重试定时器，等待中的创建 Promise 会以 `{ reason: 'destroyed' }` reject，晚到的 SDK 回调会被忽略。

```javascript
jagat.destroyTencentBannerAd('ad_banner');
```

## 九、底层事件与命令（进阶）

- `on(cmd, listener)` / `off(cmd)`：监听/取消原生通知，目前常用 `'calendarEventOpened'`、`'shareCallback'`。
- `send(cmd, params): void` 同步无返回值；`exec(cmd, params, timeout?): Promise<any>` 异步，`timeout` 省略时默认 20 秒超时。
- npm 包导出枚举 `T2N_SYNC_CMD`、`T2N_ASYNC_CMD`、`N2T_SYNC_CMD`、`N2T_ASYNC_CMD`，如 `import ut, { T2N_SYNC_CMD } from '@utown/js-plugin'; ut.send(T2N_SYNC_CMD.EXIT);`

## 十、标准接入范式

新页面接入时按下面结构起步：先做环境判断，再并行拉取身份信息，全程兜底。

```javascript
async function initPage() {
  if (!jagat.inApp()) {
    document.getElementById('open-app-guide').style.display = 'block';
    return;
  }
  jagat.setTitle('活动详情');
  try {
    const [locale, user] = await Promise.all([jagat.getLocale(), jagat.getUser()]);
    if (user) {
      document.getElementById('nickname').textContent = user.nickname;
      document.getElementById('avatar').src = user.avatar;
    }
  } catch (e) {
    console.error('身份信息获取失败，已降级展示默认内容', e);
  }
  jagat.track({ eventName: 'page_view', eventAttr: { page: 'detail' } });
}
initPage();
```

## 十一、TypeScript 类型声明

TypeScript 项目可将以下声明加入 `global.d.ts` 获取类型提示（若使用 npm 包，直接 `import` 即可获得完整类型）：

```typescript
type CalendarRecurrence = {
  frequency: 'daily' | 'weekly' | 'monthly' | 'yearly';
  interval?: number;
  count?: number;
  until?: number;
};

type CalendarEventResult = {
  status: 'saved' | 'alreadySaved' | 'canceled' | 'updated' | 'unchanged' | 'deleted' | 'notFound';
  syncAvailable?: boolean;
};

type AddCalendarEventParams = {
  activityId: string; title: string; startTime: number; endTime: number;
  timeZone?: string; location?: string; description?: string;
  recurrence?: CalendarRecurrence; showEditor?: boolean;
};

type UpdateCalendarEventParams = {
  activityId: string; startTime: number; endTime: number;
  timeZone?: string; recurrence?: CalendarRecurrence;
};

declare const jagat: {
  isAndroid(): boolean;
  isIos(): boolean;
  inApp(): boolean;
  getEnv(): Promise<'TEST' | 'BETA' | 'PROD' | null>;
  getUUID(): Promise<string | null>;
  isChinaApp(): Promise<boolean>;
  exit(): void;
  share(params: { url: string; text: string }): Promise<boolean>;
  saveImageToAlbum(picData: string): Promise<boolean>;
  setTitle(title: string): void;
  track(params: { eventName: string; eventAttr: Record<string, any> }): void;
  getLocale(): Promise<string>;
  getAccessToken(): Promise<string | null>;
  getUser(): Promise<{ nickname: string; avatar: string; vip: boolean; [key: string]: any } | null>;
  openWebPageInApp(url: string): void;
  openJagatApp(): void;
  openWebPageInBrowser(url: string): void;
  openVipOrderPageInApp(): void;
  openMiniInApp(params: { appletId: string; path: string; query?: Record<string, any> }): void;
  addCalendarEvent(params: AddCalendarEventParams): Promise<CalendarEventResult>;
  updateCalendarEvent(params: UpdateCalendarEventParams): Promise<CalendarEventResult>;
  deleteCalendarEvent(params: { activityId: string }): Promise<CalendarEventResult>;
  /** resolve: { reason: 'closed' }；reject: { reason: 'already_showing' | 'sdk_not_ready' | 'render_error' | 'not_preloaded', message } */
  showTencentInterstitialAd(): Promise<{ reason: string; message: string }>;
  /** resolve: { reason: 'already_created' }；reject: { reason: 'not_support' | 'not_containerId' | 'creation_failed' | 'destroyed', message } */
  createTencentBannerAd(containerId: string, carousel?: number): Promise<{ reason: string; message: string }>;
  destroyTencentBannerAd(containerId: string): void;
  on(cmd: string, listener: (data: any) => void): void;
  off(cmd: string): void;
  send(cmd: string, params?: Record<string, any>): void;
  exec(cmd: string, params?: Record<string, any>, timeout?: number): Promise<any>;
};

interface Window {
  jagat: typeof jagat;
}
```

## 十二、常见问题排查

| 现象 | 根因 | 修复方式 |
| :--- | :--- | :--- |
| `jagat is not defined` | 脚本未加载或加载顺序不对 | 确认 `jagat_sdk.js` 在业务代码前加载；npm 包需先 `import ut from '@utown/js-plugin'`，库为全局挂载而非具名导出 |
| 拿到 `Promise` 对象而非数据 | 异步方法漏了 `await` | 给 `getEnv`/`getUUID`/`isChinaApp`/`share`/`saveImageToAlbum`/`getLocale`/`getAccessToken`/`getUser`/日历三方法/广告方法补上 `await` 或 `.then` |
| `Cannot read properties of null` | 未对 `null` 返回值判空 | `getEnv`、`getUUID`、`getUser`、`getAccessToken` 使用前先判断 |
| 埋点数据在 App 端缺失 | `eventAttr` 传了嵌套对象 | 拆平为一层基础类型键值对 |
| 环境判断逻辑失效 | 硬编码了小写或变体字符串 | 只使用 `'TEST'` / `'BETA'` / `'PROD'` |
| 日历报 `UNSUPPORTED` | 非 iOS App、旧版 App 或缺少 `jagatCapabilities.addCalendarEvent` | 先检查能力标记，旧版引导升级；不要在 Android 或 Web 端展示入口 |
| 日历报 `USER_ACTION_REQUIRED` / `FORBIDDEN` | 非用户点击触发或在 iframe 中调用 | 放到真实点击回调直接发起；不要在页面加载/定时器中调用，避免 iframe |
| 插屏 reject `not_preloaded` / `sdk_not_ready` | 广告尚未预加载或 SDK 未就绪 | 捕获 reject 后稍后重试；内部已触发预加载，展示前确保 SDK 已加载 |
| Banner reject `not_support` / `not_containerId` / `creation_failed` | 微信或不支持浏览器、容器不存在、无填充重试 3 次仍失败 | 检查运行环境、容器 id 是否已渲染；`.catch` 中按 `reason` 降级隐藏广告位 |
| 页面出现未处理的 Promise rejection | 广告/日历异常路径未加 `.catch` 或 `try/catch` | 广告 reject `{ reason, message }`，日历 reject 字符串错误码；所有异步调用统一兜底 |
