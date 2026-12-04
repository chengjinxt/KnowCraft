# Charles 抓 WSS 排错

**找不到连接**

WSS 是使用传输层安全协议加密的 WebSocket。浏览器页面发起的连接，可在 DevTools（开发者工具）的 Network → WS → Messages 查看。Electron 主进程如果用 Node.js 的 WebSocket 库，要核对该库实际采用的代理。「使用系统代理」是否生效，取决于发起连接的模块。

**看不到正文**

先让应用经由 Charles，再在 SSL Proxying（解密代理）中加入目标主机和端口，并让发起连接的客户端信任 Charles 根证书。重新连接后，在 Charles 选中记录并打开 WebSocket 页签。仅调试自有或已获授权的流量。

**中文显示方框**

先把气泡正文复制到记事本。复制后中文正常，可检查气泡字体。Charles 4.5.6 的气泡样式优先用 Arial，调整界面的「显示字体」不会改变它。备份 `charles.jar` 后，将气泡的字体规则改为 `font: small sans-serif;`，重启后用中文消息复测。
