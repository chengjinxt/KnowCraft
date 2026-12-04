# Charles 抓取 WSS 消息与中文显示排错

记录日期为 2026-12-04。排查顺序是先确认代理路由，再确认能否看到加密连接里的正文，最后检查 Charles 的显示。

| 卡片 | 内容 |
| --- | --- |
| [01 代理路由](01-proxy-routing.png) | 确认连接由浏览器页面还是 Electron 主进程发起 |
| [02 WSS 解密](02-wss-ssl-proxying.png) | 配好代理、目标主机规则和证书信任后查看消息 |
| [03 中文方框](03-websocket-cjk-font.png) | 区分消息正文和字体问题，修复 Charles 4.5.6 气泡样式 |

## 1. Charles 和 DevTools 各能看到哪条连接

WebSocket 是客户端与服务端之间可双向收发消息的长连接。WS 是开发者工具里的 WebSocket 筛选项。WSS（WebSocket Secure，加密的 WebSocket）在 TLS（Transport Layer Security，传输层安全协议）上建立连接。

- 浏览器页面使用原生 WebSocket 时，在对应页面打开 DevTools（开发者工具），开始记录，再重新建连。选择 `Network → WS`，点开连接查看 `Messages`（消息）。[Chrome DevTools 网络面板说明](https://developer.chrome.com/docs/devtools/network/reference/#websocket)
- Electron 主进程若用 Node.js 的 WebSocket 库发起连接，页面 DevTools 的 Network 面板通常看不到这条连接。打开 Charles 的 `Proxy → Proxy Settings` 查看监听端口，在发起连接的库或调试配置里核对实际代理。常用回环地址示例为 `127.0.0.1:8888`，端口以本机设置为准。
- 应用界面的「使用浏览器代理」或「使用系统代理」由程序自己实现。Chromium 网络请求要检查它实际使用的 Electron Session（会话）。对于走 Node.js 网络库的连接，查看库支持的代理参数、代理 Agent 和绕过规则，并考虑运行时版本。改完后用新连接验证。[Electron Session 文档](https://www.electronjs.org/docs/latest/api/session) · [Node.js 代理配置说明](https://nodejs.org/learn/http/enterprise-network-configuration)

## 2. 让 Charles 显示加密的 WebSocket 消息

1. 打开录制，确认连接经过 Charles。只看到其他软件的记录时，检查目标应用的代理地址、端口、绕过规则及 Charles 的录制过滤器。
2. 打开 `Proxy → SSL Proxying Settings`（代理 → SSL 代理设置），启用 SSL Proxying（解密代理，SSL 原文为 Secure Sockets Layer），只添加 `<目标主机>:443` 或目标实际使用的端口。[Charles SSL Proxying 文档](https://www.charlesproxy.com/documentation/proxying/ssl-proxying/)
3. 在获准的调试设备上，使用 `Help → SSL Proxying → Install Charles Root Certificate` 安装并信任 Charles Root Certificate（根证书）。Windows 可使用当前用户的 `Trusted Root Certification Authorities`（受信任的根证书颁发机构）。如果发起连接的运行时使用独立的证书信任配置，要按该运行时的文档配置。[Charles 证书文档](https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/)
4. 断开旧连接并重新建连。选中目标记录，打开 `WebSocket` 页签查看双向消息帧。业务接口返回错误时，用同一条连接中的请求和响应定位业务问题。

| 现象 | 优先核对 |
| --- | --- |
| Charles 里没有目标连接 | 发起连接的网络库、实际代理地址、录制状态和过滤器 |
| 只有 `CONNECT`（建立代理隧道） | 目标主机和端口是否命中解密规则，以及是否已重新连接 |
| 出现证书信任错误 | 发起连接的客户端实际使用的信任库 |
| 消息已出现，中文显示成方框 | 先复制到记事本核对正文，再检查气泡字体 |

只在自有或已获授权的测试环境解密。调试结束后按需恢复代理配置，关闭解密规则并移除专为本次调试安装且已无需信任的根证书。公开分享时用合成消息重新演示。

## 3. Charles 4.5.6 中文方框的验证与回退

1. 在 `WebSocket` 页签的气泡里拖选文字，右键复制到记事本。复制后的中文正常时，可以先这样读正文。Charles 也支持把 WebSocket 消息导出为单独文件。[Charles 版本记录](https://www.charlesproxy.com/documentation/version-history/)
2. 「编辑 → 首选项 → 用户界面 → 显示字体」是界面首选项。检查这次 Windows 上的 Charles 4.5.6 后发现，气泡有单独的 CSS（Cascading Style Sheets，层叠样式表），普通文本优先选到 Arial。独立验证读取了归档里的原资源，比较两种字体规则，只有去掉 Arial 的规则通过了中文和不换行连字符的字形检查。
3. 需要用原快捷方式长期生效时，退出 Charles，在临时目录操作 `<Charles 安装目录>\lib\charles.jar` 的工作副本。保留原包作为回退。JAR（Java Archive，Java 归档）若带签名，应保留官方包，采用复制或导出来读正文。
4. 只更新以下资源中 `body` 的字体声明。先比较打包前后的条目清单和内容，确认只改了该样式，再以修补包替换安装目录的 `lib\charles.jar`。启动 `Charles.exe`，重新建立测试连接，用一条含中文的消息复测。需要回退时，退出 Charles 并用备份恢复同名原包。

样式资源路径

```text
com/xk72/charles/gui/transaction/viewers/websocket/websocket.css
```

修改前后

```diff
- font:small Arial,sans-serif;
+ font:small sans-serif;
```

可用现有 JDK（Java Development Kit，Java 开发工具包）的 `jar` 工具编辑副本。在临时工作目录执行，`<工作副本>` 先替换成副本文件名。解出文件后，按上面的差异修改一行再回装。

```powershell
$resource = 'com/xk72/charles/gui/transaction/viewers/websocket/websocket.css'
jar --list --file '<工作副本>'
jar --extract --file '<工作副本>' $resource
# 修改临时目录中解出的 CSS 后，再执行下一行
jar --update --file '<工作副本>' $resource
```

现场验证包含替换前后归档内容校验、安装路径启动及中文显示确认。结论适用于该 Windows 安装的 Charles 4.5.6。其他版本的资源路径、回退字体和签名状态需要重新核对。应用升级可能覆盖本地样式修复。[Charles 显示字体常见问题](https://www.charlesproxy.com/documentation/faqs/strange-characters-appear-in-the-response/)

## 图片与视频

三张 1200 × 1600 像素的原创卡片由 Pillow 本地排版，逐张检查了字号、术语、导航路径和 CSS 字符。发布文案见 [Content.md](Content.md)。[Shorts 视频](shorts.mp4) 为 12 秒无声竖版，1080 × 1920、H.264、30 fps、yuv420p、BT.709、TV 色彩范围。
