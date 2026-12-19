# cherryi

全栈开发，偏向前端。目前主要在做那套可整套私有化部署的实时协作白板，接下来准备动手做一个旅游行程规划的 Agent。

## 项目

### [Sakura-Whiteboard](https://github.com/cherryi6081/Sakura-Whiteboard) — 可整套私有化部署的实时协作白板

画布用 Excalidraw 渲染，协作层自研：Express + Socket.IO + PostgreSQL + Redis。

- **元素级同步**：画布改动先 diff 成元素级 op，50ms 合并后提交；服务端校验、落库、分配单调 `seq` 再广播给房间内其他连接。
- **冲突与断线**：远端更新按 `version` / `versionNonce` 做 LWW 收敛，不抢本地焦点、不打断拖拽；断线按 `since` 补拉，跨度过大回落整板快照。
- **分享与权限**：分享链接是可吊销的授权会话，能力位 `view / edit / comment / copy / export / download` 可单独开关，支持访问密码与 8 小时 HttpOnly `wb_share` 会话，换取会话、下载、导出都会写入访问审计。
- **团队空间**：`owner / editor / viewer` 三种角色，7 天邀请链接，支持退出、转让与解散。
- **版本历史与评论**：逐条 op、回滚事件与自动快照合并成一条时间轴，owner / editor 可回滚到任意历史 `seq`；画布评论支持元素锚点与固定场景坐标。
- **导出**：PNG / SVG 在浏览器生成，PDF / PPTX 由服务端封装；可导出整张画布或按 Frame 分页，大画布自动分块走异步导出任务。
- **演示模式**：按 Frame 顺序播放，观众可选择跟随演示者视角；激光笔点位单独合帧广播，不混进元素 op。
- **存储与部署**：图片与公开素材支持本地磁盘或 S3 兼容驱动；npm workspaces 单仓，Docker Compose 起 PostgreSQL / Redis / API，前端构建产物由 API 同源托管。

### [ATAW-Chat](https://github.com/cherryi6081/ATAW-Chat) — 仿微信的 C/S 架构聊天程序

用 C++ 写成，一个服务端对多个客户端，客户端之间不直接通信，消息统一经服务端解析后按类型转发。通信走 QTcpSocket，消息以 QJsonValue 封装。客户端包含登录注册、好友与群组、私聊与群聊、文件传输与截图。

## 技术栈

- **语言与前端**：TypeScript、React 18、Vite、Excalidraw
- **服务端与存储**：Express、Socket.IO、PostgreSQL、Redis
- **部署**：Docker（Docker Compose）
