# cherryi

写 Web 与 Qt 桌面端。

## 项目

### [Sakura-Whiteboard](https://github.com/cherryi6081/Sakura-Whiteboard) — 可整套私有化部署的实时协作白板

画布渲染用 Excalidraw，协作层自研：Express + Socket.IO + PostgreSQL + Redis。

**技术栈**：TypeScript、React 18、@excalidraw/excalidraw 0.18、Vite 7、Express 4、Socket.IO 4、PostgreSQL 16、Redis 7；npm workspaces 单仓，Node ≥ 20。

**可核实的功能点**（出处：仓库 `README.md`）

- 画布改动先 diff 成元素级 op，50ms 合并后提交；服务端校验、落库、分配单调 `seq` 再广播；冲突按 `version` / `versionNonce` 做 LWW 收敛，断线按 `since` 补拉。
- 分享链接是可吊销的授权会话：`view / edit / comment / copy / export / download` 能力位、可选访问密码、8 小时 HttpOnly `wb_share` 会话与访问审计。
- 团队空间 `owner / editor / viewer`，7 天邀请链接，支持退出、转让与解散。
- 版本历史把逐条 op、回滚事件与自动快照合并成一条时间轴；画布评论支持元素锚点与固定场景坐标。
- 导出 PNG / SVG 在浏览器生成，PDF / PPTX 由服务端封装；支持整张画布或按 Frame 分页，大板走异步导出任务。
- 存储可切本地磁盘或 S3 兼容驱动。

### [ATAW-Chat](https://github.com/cherryi6081/ATAW-Chat) — Qt 的 C/S 架构即时通讯程序（仿微信）

一个服务端对多个客户端，客户端之间不直接通信，消息统一经服务端解析后按类型转发。

**技术栈**：C++17、Qt Widgets（qmake 工程）、QTcpSocket、Qt SQL；消息以 QJsonValue 封装。

**可核实的功能点**（出处：仓库 `README.md`、`chat_Client/chat_Client.pro`、`chat_server/chat_server.pro` 及对应源码）

- 通信全部走 QTcpSocket，消息以 QJsonValue 封装。
- 服务端负责消息解析与转发（`chat_server/tcpserver.cpp`、`chat_server/clientsocket.cpp`）。
- 客户端包含登录 / 注册、好友与群组管理、私聊与群聊、群文件与私聊文件传输、截图（`chat_Client/CutScreen`）、天气卡片（`chat_Client/weather`）。
- 两个 qmake 工程分别构建服务端与客户端：`CONFIG += c++17`、`QT += core gui sql network`，客户端另有 `widgets`。

## 技术栈

- **Web 与服务端**：TypeScript、React、Excalidraw、Vite、Express、Socket.IO、PostgreSQL、Redis、Docker Compose
- **桌面端**：C++、Qt Widgets、QTcpSocket
