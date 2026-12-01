# WuJiaxuan

**AI Agent 开发与全流程产品交付。**

从产品规划到上线部署，把想法做成完整产品。

我负责产品规划与项目推进，也承担核心开发。工作覆盖系统架构、前后端开发、
AI 与检索链路、硬件端集成、三维建模和服务器部署，连接软件、智能体与实体设备。

🎓 东南大学 · Southeast University  
📬 [chiahsvan.wu@icloud.com](mailto:chiahsvan.wu@icloud.com)

## 代表项目

### 🌿 HERE｜让每一次表达，都有人接住

<a href="https://43.160.252.245/personal-safety-check-in/">
  <img src="assets/here-project-cover.jpg" alt="HERE 校园安全与心理支持协同平台" width="100%" />
</a>

面向高校的校园安全与心理支持协同平台，把学生表达、工作人员受理、
转介与跟进放进同一条可回看的照护链路。

我负责产品规划、学生端与管理端体验、前端实现、后端 AI 接入和公网部署。

- **学生端 Web 化**：将学生端从 Android 原生链路迁移为可部署的 React Native Web，
  重写路由、同源 API、定位与 SQLite 持久化映射，修复移动浏览器首次加载空白与存储超时。
- **AI 与算法链路**：在后端接入 DeepSeek，完成多轮对话、周报回顾和安全分析的
  上下文组织与错误处理，并结合角色权限和业务边界约束 AI 输出。
- **地图与校园识别**：接入高德 JS API 和 Web 服务，完成定位、逆地理编码、轨迹、
  围栏与校园 AOI 边界判断，处理生产环境同源代理和跨源隔离。
- **协同后端与部署**：实现 JWT / RBAC、工单与转介、知识审核、审计等 FastAPI 接口，
  完成 Nginx 同源部署、移动端兼容修复和线上问题定位。

[项目介绍](https://43.160.252.245/personal-safety-check-in/) ·
[学生端](https://43.160.252.245/personal-safety-check-in/student/) ·
[管理端](https://43.160.252.245/personal-safety-check-in/admin/) ·
[源码](https://github.com/Siki-Chen5127/HERE)

`Expo` · `React Native Web` · `React` · `FastAPI` · `DeepSeek` · `AMap` · `SQLite / SQL Server`

### 🍁 枫叶精灵｜随身文旅导览智能体

面向南京栖霞山的软硬件一体导览系统，连接手机网页、StopWatch 终端和小智语音。

Node.js API 管理路线、行程、一次性配对和 SSE 事件；终端通过 Chromium 与高德地图
拉取下一站路线并回传 ACK；小智云经 WSS / MCP 调用行程工具；SQLite 保存路线快照、
定位、问答和游览记忆。项目同时完成 Blender 外壳建模与 3D 打印，打通从线上服务、
设备协议到实体制造的产品链路。

[查看项目 →](https://github.com/WuJiaxuan1/ai-tour-guide-device) ·
[实机演示](https://github.com/WuJiaxuan1/ai-tour-guide-device/releases/tag/project-deliverables-20261102)

`React / Vite` · `Node.js` · `MCP` · `AMap` · `SQLite` · `Blender`

### 💬 智转有度｜AI 售后客服分流系统

连接消费者咨询与人工客服工作台的双端系统，让常规问题自动处理，
让安全风险、权限边界和能力不足的问题带着完整上下文进入人工队列。

后端以 FastAPI 组织全局门禁、业务流程树、TF-IDF 知识检索和结构化交接；
安全风险进入 P0，模型只提出已有流程中的候选路径，节点合法性、状态推进和
业务动作由服务端校验。我负责产品与 AI 流程设计、后续逻辑重构、端到端验证和问题修复。

[源码](https://github.com/WuJiaxuan1/ai-after-sales-support) ·
[消费者端](https://43.160.252.245/support/user) ·
[客服工作台](https://43.160.252.245/support/agent)

`Vue 3` · `FastAPI` · `TF-IDF RAG` · `Workflow Engine` · `Handoff / Audit`

### 🧭 Career Pathfinder｜职业规划智能体

把“简历画像 → 人岗匹配 → 职业路径 → AI 咨询 → 报告生成”组织成一条可解释流程。

独立开发。系统以 GraphRAG 检索岗位、技能、证书与晋升关系，以 FSM Agent
组织咨询和工具调用，再用确定性匹配规则统一四维打分与红线约束；
LLM 负责理解与生成，图谱负责知识 grounding，规则层负责业务可控性。
公开 Demo 在缺少模型、图谱和授权数据时仍可降级运行。

[查看项目 →](https://github.com/WuJiaxuan1/career-pathfinder)

`FastAPI` · `Vue 3` · `GraphRAG` · `FSM Agent` · `FAISS` · `PostgreSQL / Redis`
