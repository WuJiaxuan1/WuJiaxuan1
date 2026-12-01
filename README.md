# WuJiaxuan

**AI Agent 开发与全流程产品交付。**

从产品规划到上线部署，把想法做成完整产品。

我负责产品规划与项目推进，也承担核心开发。工作覆盖系统架构、前后端开发、
AI 与检索链路、硬件端集成、三维建模和服务器部署，连接软件、智能体与实体设备。

🎓 东南大学 · Southeast University  
📬 [chiahsvan.wu@icloud.com](mailto:chiahsvan.wu@icloud.com)

## 代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://43.160.252.245/personal-safety-check-in/">
        <img src="assets/here-project-cover.jpg" alt="HERE 校园安全与心理支持协同平台" width="100%" />
      </a>
      <h3 align="center">🌿 HERE</h3>
      <p><strong>让每一次表达，都有人接住</strong></p>
      <p>面向高校的校园安全与心理支持协同平台，把学生表达、工作人员受理、
      转介与跟进放进同一条可回看的照护链路。</p>
      <p>我负责学生端 Web 化、后端 AI 接入、高德地图链路、JWT / RBAC
      工单后端与公网部署：重构 Web 路由、同源 API 和 SQLite 映射，
      接入 DeepSeek 对话、周报与安全分析，完成校园 AOI 判断和 Nginx 同源部署。</p>
      <p><code>Expo</code> · <code>React Native Web</code> · <code>FastAPI</code> ·
      <code>DeepSeek</code> · <code>AMap</code> · <code>SQLite / SQL Server</code></p>
      <p align="center">
        <a href="https://43.160.252.245/personal-safety-check-in/">
          <img src="assets/button-open-here.svg" width="180" alt="打开 HERE 项目" />
        </a>
      </p>
      <p align="center"><sub>
        <a href="https://43.160.252.245/personal-safety-check-in/student/">学生端</a> ·
        <a href="https://43.160.252.245/personal-safety-check-in/admin/">管理端</a> ·
        <a href="https://github.com/Siki-Chen5127/HERE">源码</a>
      </sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/WuJiaxuan1/ai-tour-guide-device">
        <img src="assets/tour-project-cover.jpg" alt="枫叶精灵随身文旅导览智能体" width="100%" />
      </a>
      <h3 align="center">🍁 枫叶精灵</h3>
      <p><strong>可以带着走的 AI 导览伙伴</strong></p>
      <p>面向南京栖霞山的软硬件一体导览系统，连接手机网页、StopWatch
      终端和小智语音。</p>
      <p>Node.js API 管理路线、配对与 SSE 事件；终端通过 Chromium 和高德地图
      拉取下一站路线；小智云经 WSS / MCP 调用行程工具。项目同时完成
      Blender 建模与 3D 打印，打通软件、设备协议和实体制造。</p>
      <p><code>React / Vite</code> · <code>Node.js</code> · <code>MCP</code> ·
      <code>AMap</code> · <code>SQLite</code> · <code>Blender</code></p>
      <p align="center">
        <a href="https://github.com/WuJiaxuan1/ai-tour-guide-device">
          <img src="assets/button-open-tour.svg" width="180" alt="查看枫叶精灵项目" />
        </a>
      </p>
      <p align="center"><sub>
        <a href="https://github.com/WuJiaxuan1/ai-tour-guide-device/releases/tag/project-deliverables-20261102">实机演示</a>
      </sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://43.160.252.245/support/user">
        <img src="assets/support-project-cover.jpg" alt="智转有度 AI 售后客服分流系统" width="100%" />
      </a>
      <h3 align="center">💬 智转有度</h3>
      <p><strong>AI 售后客服分流系统</strong></p>
      <p>连接消费者咨询与人工客服工作台的双端系统，让常规问题自动处理，
      让安全风险、权限边界和能力不足的问题带着完整上下文进入人工队列。</p>
      <p>FastAPI 组织全局门禁、业务流程树、TF-IDF 检索和结构化交接；
      模型只提出候选路径，业务节点、状态推进和操作由服务端校验。
      我负责产品与 AI 流程、逻辑重构、端到端验证和问题修复。</p>
      <p><code>Vue 3</code> · <code>FastAPI</code> · <code>TF-IDF RAG</code> ·
      <code>Workflow Engine</code> · <code>Handoff / Audit</code></p>
      <p align="center">
        <a href="https://43.160.252.245/support/user">
          <img src="assets/button-open-support.svg" width="180" alt="打开智转有度体验" />
        </a>
      </p>
      <p align="center"><sub>
        <a href="https://43.160.252.245/support/agent">客服工作台</a> ·
        <a href="https://github.com/WuJiaxuan1/ai-after-sales-support">源码</a>
      </sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/WuJiaxuan1/career-pathfinder">
        <img src="assets/career-project-cover.jpg" alt="Career Pathfinder 职业规划智能体" width="100%" />
      </a>
      <h3 align="center">🧭 Career Pathfinder</h3>
      <p><strong>把职业规划做成一条可解释流程</strong></p>
      <p>覆盖简历画像、人岗匹配、职业路径、AI 咨询和报告生成的职业规划应用。</p>
      <p>独立开发。GraphRAG 检索岗位、技能与晋升关系，FSM Agent 组织咨询和
      工具调用，确定性规则统一四维评分与业务红线。公开 Demo 在缺少模型、
      图谱或授权数据时仍可降级运行。</p>
      <p><code>FastAPI</code> · <code>Vue 3</code> · <code>GraphRAG</code> ·
      <code>FSM Agent</code> · <code>FAISS</code> ·
      <code>PostgreSQL / Redis</code></p>
      <p align="center">
        <a href="https://github.com/WuJiaxuan1/career-pathfinder">
          <img src="assets/button-open-career.svg" width="180" alt="查看 Career Pathfinder 项目" />
        </a>
      </p>
    </td>
  </tr>
</table>
