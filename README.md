# cherryi

全栈开发，偏向前端。目前主要在做那套可以整套私有化部署的实时协作白板；接下来准备动手做一个旅游行程规划的 Agent。

## 项目

### [Sakura-Whiteboard](https://github.com/cherryi6081/Sakura-Whiteboard) — 可整套私有化部署的实时协作白板

画布交给 Excalidraw 渲染，协作、权限、历史与导出自研，可以整套跑在自己的服务器上。

**分层**

- **客户端**：React 18 + Excalidraw 0.18 + Vite 7（`apps/web`），负责画布、本地缓存与导出的栅格化。
- **协作层**：Socket.IO 写路径与广播（`apps/server/src/realtime`），包含攒批、`seq` 分配、presence、光标、激光笔与演示状态。
- **状态与持久化**：LWW 裁决、快照、历史与回滚（`apps/server/src/domain`），落在 PostgreSQL 16 与 Redis 7。
- **权限与分享**：板级访问推导、分享会话与能力位（`domain/access.ts`、`domain/shareLinks.ts`、`auth/shareSession.ts`）。
- **导出与演示**：浏览器端渲染加服务端异步组装（`apps/web/src/board/exportBoard.ts`、`http/routes/exports.ts`、`realtime/presentation.ts`）。

**设计取舍**

1. **元素级 op + 单调 `seq`，而不是整板快照广播**
   画布改动先 diff 成元素级 op，按板 FIFO 攒批（单批上限 100 条），一个事务落库、取号段成功后才广播。代价是服务端要额外维护元素表、墓碑与序号空间，事务失败会留下序号空洞（只保证严格单调，不保证连续）；换来的是补拉只需要 `seq > since`，历史与回滚可以直接复用同一条 op 流。`realtime/opBatcher.ts`、`realtime/opStore.ts`

2. **LWW 只处理同一元素的版本竞争，不处理语义冲突**
   `version` 大者胜，相等时 `versionNonce` 小者胜；落败方收到 stale 提示后重取最终态。两个人改同一段文字的不同位置不会合并成两处修改，只会整体取一个版本——这是选择元素级 LWW 时明确放弃的部分，也是它比 CRDT 便宜的地方。`packages/shared/src/lww.ts`（服务端与客户端共用同一份裁决）

3. **快照 + op 重放的双层持久化**
   `elements` 表存当前态，`board_ops` 追加存变更；每 100 条 op 落一份快照、每块板保留 20 份。回滚 = 最近一份 `seq <= 目标` 的快照，再重放到目标 seq。写快照时先读 `boards.last_seq` 再读元素表，宁可快照里多出几条之后的改动（客户端按 LWW 重放会收敛），也不允许出现缺少 op 的快照。`domain/boardSnapshots.ts`、`domain/boardHistory.ts`

4. **开板先比水位，再决定要不要整板重载**
   水位接口只读 `boards.last_seq` 与最新快照的 `seq`，不读元素表、不解析快照内容，客户端在第一帧之前就能判断本地缓存落后多少，超过阈值才走整板快照。整板快照接口只返回「与 `last_seq` 同步」的那一份，快照落后时退回按元素表现算——否则会先画出已被删除的内容、再被 delete op 抹掉。`http/routes/boards.ts`

5. **分享链接是可吊销的短时授权，而不是长效 token**
   token 只用来换一次 8 小时 HttpOnly `wb_share` 会话，之后 REST 与 WebSocket 都只认这个会话；能力位拆成 `view / edit / comment / copy / export / download`，`view` 是底线。吊销会写 `revoked_at`、清掉该链接的会话并断开在线连接，异步导出任务在下载时还要重新校验权限。`auth/shareSession.ts`、`domain/shareLinks.ts`、`http/routes/shares.ts`

6. **导出分两条路径，各自承担不同的失败代价**
   PNG / SVG 在浏览器里由 Excalidraw 直接生成，不依赖服务端渲染；PDF / PPTX 由客户端逐页栅格化成 PNG、按自定义 WBEX 封装后提交，服务端只做组装，因此大画布走异步任务（202 + 任务 id），结果 24 小时过期。代价是 PDF / PPTX 为位图产物：文本不可复制，字体也无法嵌入。`apps/web/src/board/exportBoard.ts`、`http/routes/exports.ts`

7. **本地缓存是「先渲染，再对齐」**
   元素按 `[boardId, elementId]` 分键存进 IndexedDB，另有 outbox 记录未确认的 op、每块板记一个 `seq` 水位；启动时先用缓存出首帧，再按 `since` 补拉。落盘只写本次变化的元素，窗口 400ms——把单元素拖动从「每 150ms 整板重写」降成「每 400ms 写一条」，代价是极端情况下刷新会丢掉最近 400ms 的本地编辑。`apps/web/src/collab/BoardCollab.ts`、`store/cachePolicy.ts`

### [ATAW-Chat](https://github.com/cherryi6081/ATAW-Chat) — 仿微信的 C/S 架构聊天程序

用 C++ 写成，一个服务端对多个客户端，客户端之间不直接通信，消息统一经服务端解析后按类型转发。通信走 QTcpSocket，消息以 QJsonValue 封装。客户端包含登录注册、好友与群组、私聊与群聊、文件传输与截图。

## 计划中：旅游行程规划 Agent

尚未实现，只有方向与判断。

旅游行程规划麻烦的地方不在「生成一段文字」，而在于多种约束同时成立：时间预算、地点开放时间、通勤时长、用户偏好与预算，彼此会互相顶掉。所以打算把它做成一个有明确结构的规划器，而不是聊天壳：

- **结构化行程 schema**：每天若干时间段，每段绑定地点、停留时长、通勤方式与依据来源，先能校验再谈生成。
- **工具调用**：地点检索、路线与通勤时间、天气作为工具接入，模型只负责在约束下做选择与解释，数值不靠模型口算。
- **约束校验**：生成后统一跑一遍可满足性检查（时间是否够、是否在开放时间内、通勤是否可行），不满足就带着冲突原因重规划，而不是悄悄放宽条件。
- **可解释与可修改**：每个安排能说清为什么在这里、替换掉会牵连哪几天，用户改一处不会让整份行程失效。

先做单城市、单次输出的离线可验证版本，再考虑多轮修改与实时信息。

## 技术栈

- **语言与前端**：TypeScript、React 18、Vite、Excalidraw
- **服务端与存储**：Express、Socket.IO、PostgreSQL、Redis
- **部署**：Docker（Docker Compose）
