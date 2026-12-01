# WuJiaxuan

**AI Agent 开发与全流程产品交付。**

从产品规划到上线部署，把想法做成完整产品。

我负责产品方案与项目进度，也完成具体的技术实现。工作覆盖系统架构、
前后端开发、AI 与检索链路、硬件端集成、三维建模与服务器部署，
连接软件、智能体与实体设备。

🎓 东南大学 · Southeast University  
📬 [chiahsvan.wu@icloud.com](mailto:chiahsvan.wu@icloud.com)

## 代表项目

### 🌿 HERE｜让每一次表达，都有人接住

面向高校的校园安全与心理支持协同平台，把学生表达、工作人员受理、
转介与跟进放进同一条可回看的照护链路。

我负责学生端 Web 化、后端 DeepSeek 接入、高德地图链路、JWT / RBAC
工单后端与公网部署。将学生端从 Android 原生链路迁移为 Web，
重构路由、同源 API 与 SQLite 映射；接入高德地图、逆地理编码和校园 AOI，
并完成 Nginx 同源部署与移动端兼容修复。

`Expo` · `React Native Web` · `FastAPI` · `DeepSeek` · `AMap` · `SQLite / SQL Server`

[项目介绍](https://43.160.252.245/personal-safety-check-in/) ·
[学生端](https://43.160.252.245/personal-safety-check-in/student/) ·
[管理端](https://43.160.252.245/personal-safety-check-in/admin/) ·
[源码](https://github.com/Siki-Chen5127/HERE)

### 🍁 枫叶精灵｜随身文旅导览智能体

面向南京栖霞山的软硬件一体导览系统，连接手机网页、StopWatch 终端和小智语音。

Node.js API 管理路线、行程、一次性配对和 SSE 事件；终端通过 Chromium
和高德地图拉取下一站路线，小智云经 WSS / MCP 调用行程工具。
项目同时完成 Blender 外壳建模与 3D 打印，打通软件、设备协议与实体制造。

`React / Vite` · `Node.js` · `MCP` · `AMap` · `SQLite` · `Blender`

[查看项目](https://github.com/WuJiaxuan1/ai-tour-guide-device) ·
[实机演示](https://github.com/WuJiaxuan1/ai-tour-guide-device/releases/tag/project-deliverables-20261102)

### 💬 智转有度｜AI 售后客服分流系统

连接消费者咨询与人工客服工作台的双端系统，让常规问题自动处理，
让安全风险、权限边界和能力不足的问题带着完整上下文进入人工队列。

FastAPI 组织全局门禁、业务流程树、TF-IDF 检索和结构化交接；
模型只提出候选路径，业务节点与状态由服务端校验。我负责产品与 AI 流程、
逻辑重构、端到端验证和问题修复。

`Vue 3` · `FastAPI` · `TF-IDF RAG` · `Workflow Engine` · `Handoff / Audit`

[源码](https://github.com/WuJiaxuan1/ai-after-sales-support) ·
[消费者端](https://43.160.252.245/support/user) ·
[客服工作台](https://43.160.252.245/support/agent)

### 🧭 Career Pathfinder｜职业规划智能体

覆盖简历画像、人岗匹配、职业路径、AI 咨询和报告生成的可解释职业规划流程。

独立开发。GraphRAG 检索岗位、技能、证书与晋升关系，FSM Agent 组织咨询和
工具调用，确定性规则统一四维评分与业务红线；公开 Demo 在缺少模型、
图谱或授权数据时仍可降级运行。

`FastAPI` · `Vue 3` · `GraphRAG` · `FSM Agent` · `FAISS` · `PostgreSQL / Redis`

[查看项目](https://github.com/WuJiaxuan1/career-pathfinder)
