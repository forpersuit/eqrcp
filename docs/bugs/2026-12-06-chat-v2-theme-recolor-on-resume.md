# Chat v2 移动端息屏/切后台恢复后主题色变化

> 状态：📝 分析归档（Open）
> 归档日期：2026-12-06
> 审阅补充：2026-12-06（对照 v1.36.178 源码二次核对）
> 对应版本：v1.36.178
> 涉及模块：`pkg/chat/v2/session/session.go`、`pkg/chat/v2/web/src/services/websocket.ts`、`pkg/chat/v2/web/src/services/visibilityPolicy.ts`、`pkg/chat/v2/web/src/services/theme.ts`、`pkg/chat/v2/web/src/App.svelte`、`pkg/chat/v2/web/src/components/MessageList.svelte`、`pkg/chat/v2/web/src/app.css`、`pkg/chat/v2/http/routes.go`、`pkg/server/chat.go`（旧版对照）

---

## 一、预期

一台移动设备扫码进入 Chat 之后：

1. 本次分配到的主题色保持不变，直到用户**再次主动打开一条带新 `join` 凭证的扫码链接**（即真正的一次新扫码出码）。
2. 同一会话里，这台设备的颜色和其它设备不同。桌面端固定为 `theme-0`（样式表绿色 `#156f5a`）。

息屏、切换其它 App、再回到页面，属于同一次进入的连接恢复，不属于再次扫码。

**与旧版语义对齐（避免误读）：** 旧版 `chatThemeForClientLocked` 在 **`join` 为空**或 **`join` 与上次记录的 `clientThemeJoins` 相同** 时沿用原色；仅当携带**新的** `join` 时才换色（见 `pkg/server/chat_test.go` 的 `TestChatThemeChangesForNewJoinWithoutChangingDeviceIdentity`）。因此「系统用**同一条**初次扫码链接恢复页面」或「地址栏仍挂着**第一次**的 `join`」不应算作用户再扫；v2 若一律把「`join` 非空」当新扫码，即相对旧版回归。用户**故意再扫桌面新二维码**（新 `join`）时，旧版与 v2 测试都允许换色。

---

## 二、当前机制

颜色不是每台设备各存一套色值。设备持有 `theme-N`，界面由编号播种算出色相（`pkg/chat/v2/web/src/services/theme.ts` 的 `generateThemeColors`）。`theme-0` 是写死的桌面绿。

服务端 `Session.AssignTheme`（`pkg/chat/v2/session/session.go`）按 `peer` 把编号记在 `clientThemes` 里。断线只摘掉连接，不删这张表。**`clientThemes` / `clientThemeJoins` 仅存在于服务端进程内存**；桌面分享进程重启、房间 Session 被销毁并新建后，表清空。此时手机若仍保留 `chat_peer`，会走「该 `peer` 无记录 → 偏好色或随机」，可能与息屏前颜色不一致（与缺陷 2、7 叠加）。

分配规则：

| 条件 | 结果 |
| :--- | :--- |
| `peer` 是桌面 | 强制 `theme-0`，不看占用表 |
| `join` 非空，或客户端 `isNewScan == true` | 视为新扫码，随机新编号，并尽量避开自己的旧编号和别人已占用的编号 |
| 以上都不是，且该 `peer` 已有合法编号 | 沿用原编号 |
| 该 `peer` 没有记录，客户端上报的偏好色合法且没被别人占用 | 接受偏好色 |
| 否则 | 再随机一个 |

扫码链接由出码设备的当前主题拼出：

`/chat-v2/{房间}?join={本次凭证}&theme={出码设备的 theme}&lang=...`

`App.svelte` 中 `joinUrl` / 二维码使用 `currentTheme = ($currentDevice && $currentDevice.theme) || 'theme-0'`。在在线名单未到达前，**手机端生成的分享链接也会先带上 `theme-0`**，第二台设备从手机扫码时会强化缺陷 2。

桌面出码时 `theme` 为 `theme-0`。第一次 WebSocket `onopen` 之后，客户端只用 `history.replaceState` 删掉 `join`，`theme` 留在地址栏。

移动端切后台或锁屏超过 3 秒，会主动 `ws.close(1000, "page_hidden")` 并进入休眠（`websocket.ts`）。聊天页响应头是 `Cache-Control: no-store`（`pkg/chat/v2/http/routes.go` 的 `ServeHTTP`），**显著降低**往返缓存（bfcache）命中；代码未处理 `pageshow` / `persisted`。iOS 在息屏或切走 App 后仍经常杀掉页面进程。回来时往往是一次新的文档加载，不是内存里那次重连。

内存里的重连（同一份 JavaScript、`join` 已清空、`isNewScan` 已是 false、`peer` 未变）会命中 `clientThemes`，颜色不变。下面的缺陷都出在「文档被重新创建」「分配规则把恢复误判成扫码」「首次握手未完成就被休眠打断」，或「服务端主题表已丢失」上。

---

## 三、缺陷

### 1. 同一次扫码凭证会被当成再扫一次

`AssignTheme` 把「`join` 非空」或「`isNewScan` 为真」一律当成新扫码，然后分配一个和上次不同的编号。

`clientThemeJoins` 记下了该 `peer` 上次的扫码凭证，分配时不读它。v2 里这张表只有写入（`session.go` 的 `AssignTheme`）。

旧版 `pkg/server/chat.go` 的 `chatThemeForClientLocked` 在凭证相同或 `join` 为空时沿用原色：

```go
if theme := session.clientThemes[client]; validChatTheme(theme) && (join == "" || session.clientThemeJoins[client] == join) {
    return theme
}
```

v2 的回归测试 `TestAssignThemePreservesThemeOnReconnect` 只覆盖了「重连时 `join` 为空则保留」和「换一个新的 `join` 则变色」。它没有覆盖「同一个 `join` 再次出现」。测试注释写 “whether same or new QR”，但用例 3 仅使用 `join-token-bbb`，与「同一 join 恢复」无关。

浏览器把最初那条扫码链接重新打开，并不是用户再扫了一次。只要地址上还带着原来的 `join`，服务端就会换色。`isNewScan` 由客户端计算：`Boolean(joinParam) && isInitialConnect`。`isInitialConnect` 是模块级变量，新文档加载后回到 `true`。因此「地址上还有第一次的 `join`」和「用户手动再扫」在服务端是同一个信号。

**协议边界：** 服务端还直接信任 `ClientInfo.IsNewScan`。正规前端仅在 `joinParam` 非空且 `isInitialConnect` 时为真；若 `join` 为空仍上报 `isNewScan: true`，也会触发换色（与息屏主路径无关，属异常/改包面）。

### 2. 地址栏里的 `theme` 会盖掉本机已经记住的颜色

构造 `ChatWebSocketClient` 时，只要地址上有 `theme`，就无条件写入 `localStorage` 的 `eqt_chat_theme`（`websocket.ts`）。桌面二维码写入的是 `theme-0`。

第一次连接成功后只删除 `join`，不删除 `theme`。之后每一次文档加载都会把手机自己被分配的编号，换成出码方的 `theme-0`，然后再用这个值作为 `connect` 的偏好色上报。用户若**收藏或书签的是仍带 `?theme=theme-0` 的地址**，每次从收藏打开都会再次污染 `eqt_chat_theme`。

服务端在该 `peer` 已有 `clientThemes` 记录时会忽略偏好色，在线名单（presence）到达后再把真实编号写回 `localStorage`——此时多为**短暂**错色。记录缺失时（新 `peer`、会话重建、服务端进程重启），上报的就是刚被写成的 `theme-0`，可能长期错误或再随机。

### 3. 新文档在名单到达之前永远是桌面绿

整页强调色只在 `$currentDevice.theme` 有值之后才写入 CSS 变量（`App.svelte`）。`app.css` 的 `:root` 默认就是桌面绿：

```css
--accent: #156f5a;
--accent-strong: #0d4e42;
```

启动时不读取 `localStorage` 里的个人编号。唤醒后套接字还没把在线名单送回来的整段时间里，手机页面和桌面同色。套接字慢、握手被拆掉或失败时，错误颜色会停在屏幕上。同一「名单未就绪」窗口内，出码分享链接也会暂时使用 `theme-0`（见第二节）。

### 4. 亮屏 / 聚焦会拆掉还没连上的握手

`visibilityPolicy.ts` 的 `shouldReconnectOnVisible` 规定：套接字处于 `CONNECTING` 或 `OPEN` 时不要重连。单测按这个写。

`websocket.ts` 里 **`visibilitychange` 与 `window.focus` 两条路径均未调用它**。页面变为 `visible` 或窗口获得焦点时，只要当前套接字不是 `OPEN`（含 `CONNECTING`），就执行 `connect()`。`connect()` 会拆掉正在握手的连接再开一条。

**同 tab、无需杀进程的高危路径：** 从 URL 读出 `join` 后发起首次 `connect`，在 `onopen` 之前（尚未 `replaceState`、尚未清空 `joinParam`、`isInitialConnect` 仍为 `true`）切后台超过 3s 被 `page_hidden` 关闭；回前台再次 `connect()` 仍会带上 `join` + `isNewScan: true`，服务端换色。这与整页重载带 `join`（缺陷 1）同类，但更容易在真机上复现。

息屏恢复时系统常连续发出恢复事件。若被拆掉的那次握手仍带着 `join` / `isNewScan`，颜色已经先被换成新编号；后一次握手若已清空 `join`，会按「重连」把这个新编号留住。

### 5. `theme-0` 可以分给手机，桌面又无条件占用它

手机在服务端没有记录时，会接受自己上报的偏好色，条件只是「别人还没占用」。`validChatTheme` 接受 `theme-0`。偏好色经常就是地址栏里的 `theme-0`。

桌面分支不查占用表：

```go
if isDesktopPeer(info.Peer) || isDesktopPeer(c.Peer) {
    s.clientThemes[c.Peer] = "theme-0"
    c.Theme = "theme-0"
    return
}
```

手机先连上并接受了 `theme-0`，桌面后加入时，两台设备同为绿色。占用检查是单向的。

### 6. 换色之后，同一条消息在各端颜色不一致

`MessageList.svelte` 的 `getMessageColors`：

- 自己的气泡优先用当前设备的实时 `theme`，忽略消息上的 `msg.theme`。
- 别人的气泡用发送时写在消息上的 `msg.theme`。
- 设备名单上的名字用在线名单里的实时 `theme`（`App.svelte` / `DevicePanel.svelte`）。

一次换编号之后：本机历史气泡全部跟着新色走；对端旧气泡仍是发送时的旧色，新气泡才是新色；名单上的名字又是实时色。一台设备同时出现三种颜色。此为**换色后的观感放大**，不是息屏换色的主因，但会加重「颜色乱了」的主观体验。

消息没有 `theme` 时还会落到第三条路径 `getSenderThemeColors`：按昵称哈希取色，和会话分配的编号无关。两台设备改成同一个名字会撞色，改名会让这类气泡变色（与分配编号无关的独立问题）。

### 7. 身份和颜色按源站全局存储，配色键不是房间级凭证

以下键在同一源站的所有 Chat 房间之间共用：

- `chat_peer`
- `eqt_chat_theme`
- `chat_label`
- `chat_avatar`
- `chat_token`
- `eqt_kicked_state`
- `eqt_manual_leave`

按路径区分的 `eqt-chat-token:{pathname}` 会在 `connect` 里发给服务端，但 `AssignTheme` 只按 `peer` 查颜色。

被踢出或主动离开会删除 `chat_peer`，不会删除 `eqt_chat_theme`。这两个标记本身也是全局的：一个房间的退出会拆掉同一浏览器里其它房间的设备身份。新 `peer` 对不上原来的 `clientThemes` 记录，分配再走一遍。存储被清掉、进程死亡后 `localStorage` 不再存在时，同样会生成新 `peer`，再叠加缺陷 2 的 `theme-0` 偏好。

`MessageList.svelte` 在 `$currentDevice` 尚未就绪时，把本机 `peer` 回落成 `'desktop'`（系统消息的「我」、传输任务查找）。`App.svelte` 的 `isMine` 使用 `client?.clientPeer || localStorage.getItem('chat_peer')`，**没有** `'desktop'` 默认：在无 `chat_peer` 且名单未就绪时不会把消息误判为桌面，但与 `MessageList` 的 `localPeer` 在传输/系统消息侧可能不一致（常与缺陷 3 同一时间窗出现）。

---

## 四、和现象的对应

| 用户看到的 | 对应缺陷 |
| :--- | :--- |
| 息屏或切走再回来，主题色变了 | 1（原链接仍带 `join`）；4（**首次 `onopen` 前**休眠，同 tab 仍带 `join`）；2 + 新 `peer` 或服务端 Session 重建（记录缺失）；4（亮屏/`focus` 拆掉握手后先换色再保住新色） |
| 回来先变成和桌面一样的绿 | 3；若名单没把原编号送回来，绿色会留下（2、5） |
| 自己的历史气泡变了，对端旧气泡没变 | 6 |
| 同一会话里两台设备同色 | 3（恢复过程中）；5（`theme-0` 被两边同时持有） |
| 桌面重启分享后，手机仅恢复页面也变色的另一族 | 第二节（内存 `clientThemes` 丢失）+ 2 / 7 |

已成功完成 `onopen` 且在同 tab 内清空 `join` 的 WebSocket 重连本身不会改色。要复现持久变色，需要：文档重新加载、本次 `connect` 仍被判定为扫码、或服务端不再持有该 `peer` 的主题记录。

---

## 五、尚未验证

- [未验证] 某一次具体的息屏恢复，地址栏里的 `join` 是否还在。代码上 `replaceState` 会删掉它；若系统按最初扫码链接恢复文档，缺陷 1 必然发生。若恢复的是删掉 `join` 之后的地址，持久换色来自缺陷 2（`peer` 丢失）、服务端 Session 重建，或缺陷 4 的「`onopen` 前休眠」；视觉上的绿色来自缺陷 3。
- [未验证] 在真机 Safari 上，`no-store` 页面被系统杀掉后恢复的是 `replaceState` 之后的 URL，还是第一次打开的 URL。
- [未验证] 首次连接尚未 `onopen` 即切后台 >3s 再回前台，同 tab 是否稳定换色（缺陷 4，无需杀进程）。
- [未验证] `replaceState` 后 URL 仍含 `theme`、且 `clientThemes[peer]` 仍在服务端时，是否仅为短暂桌面绿直至 presence 写回 `eqt_chat_theme`。
- [未验证] 桌面分享进程/Session 重建后，手机仅息屏或刷新是否必然触发重新分配。