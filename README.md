# cherryi

在重庆，写 Web 与 Qt 桌面端。习惯先把数据怎么流动想清楚，再决定界面上放什么。

---

## 正在做的事

[Sakura-Whiteboard](https://github.com/cherryi6081/Sakura-Whiteboard) 是目前投入最多的地方：一套可以整套私有化部署的实时协作白板。

渲染直接复用 React + Excalidraw，协作层自研——Express + Socket.IO + PostgreSQL + Redis。画布改动先 diff 成元素级 op，50ms 合并后提交；服务端校验、落库、分配单调 `seq`，再广播给房间里其他连接；冲突在应用层按 `version` / `versionNonce` 做 LWW 收敛，远端更新不抢本地焦点、不打断正在进行的拖拽。断线按 `since` 补拉，跨度过大就回落整板快照。

近期的迭代主要在两头：

- **写入与下行**：落库改成每批常数条 SQL（500 op 从 1500 条降到 4 条，实测 6.8×）；下行按批广播，200 op 突发时消息数 200 → 20，字节数约减半。
- **渲染健壮性**：首页 WebGL 统一像素预算，并监听 `webglcontextlost` 回退 SVG，避免多块全屏 canvas 把上下文撑爆后留下白屏。

```
apps/web        React + Excalidraw
apps/server     Express + Socket.IO + PostgreSQL + Redis
packages/shared 协议与共享类型
```

除协作内核之外，它还带着团队空间与角色、可吊销的分享会话（view / edit / comment / copy / export / download 能力位）、逐 op 的版本历史与回滚、画布评论，以及一套内置素材库（59 个主题包、489 款字体）。

## 项目

**[Sakura-Whiteboard](https://github.com/cherryi6081/Sakura-Whiteboard)** — 实时协作白板，可整套私有化部署
npm workspaces 单仓，Node ≥ 20。前端 React + Excalidraw，服务端 Express + Socket.IO + PostgreSQL + Redis；导出支持 PNG / SVG / PDF / PPTX，存储可切本地磁盘或 S3 兼容对象存储。
`TypeScript` `React` `Express` `PostgreSQL` `Redis`

**[ATAW-Chat](https://github.com/cherryi6081/ATAW-Chat)** — Qt 的 C/S 架构即时通讯，仿微信
服务端只做消息解析与转发，客户端负责登录、好友、群组、文件传输与截图；通信全部走 QTcpSocket，消息以 JSON 封装。Qt Widgets 6.1.5 + QML。
`C++` `Qt` `QML`

**[InFiniteUI](https://github.com/cherryi6081/InFiniteUI)** — 基于深度学习的口罩人脸识别系统
Qt 6.1.5 + CMake 的桌面端，界面用 QML、底层用 C++，README 记录了 Windows / macOS 两端的构建状态。
`QML` `C++` `CMake`

**[Humor-Detection-with-Theory-Informed-Adapters](https://github.com/cherryi6081/Humor-Detection-with-Theory-Informed-Adapters)** — 幽默检测的研究设计
多语言 BERT 主干 + 中英双文化适配器 + 门控特征融合，再挂一个以不协调、优越等经典幽默理论为依据的辅助任务。目前仓库里只有方法说明，代码尚未公开。

## 技术栈

- **Web 与服务端**：TypeScript、React、Express、Socket.IO、PostgreSQL、Redis
- **桌面端**：C++、Qt 6（Widgets / Quick）、QML、CMake
- **其他**：Python（素材批量转换与回环校验脚本）、Docker

## 其他

公开仓库里另有一个 ant-design 的 fork，与上面的自建项目无关，不计入。

有想讨论的，直接到对应仓库开 issue 就好。
