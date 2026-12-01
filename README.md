<div align="left">

# 王美镪 · Meiqiang Wang

[中文](#中文) · [English](#english) · **[在线作品集 / Live Portfolio (zizixiuxiu.github.io)](https://zizixiuxiu.github.io)**

</div>

---

## 中文

**AI Agent 工程化 · FDE 前沿部署工程师 · 全栈系统架构**

中国 · 重庆 ｜ 重庆工程学院 · 智能科学与技术（2022–2026 全日制本科）

### 代表生产系统

| 系统 | 核心架构与技术栈 | 实测与落地成果 |
| :--- | :--- | :--- |
| **企业级 Agentic RAG 与制造本体问答助手（飞书/企微双端）** | LangGraph 入库/查询双状态图 + PyMilvus + HyDE/RRF/Rerank + PG Checkpoint + 三层领域护栏 | 从 `512 MB` 工业手册提纯 `3,896+` 结构化 SKU 与 `389` 张色卡；抽象 `394` 张表为 `7` 大制造本体实体，向量故障可降级，飞书/企微零幻觉查价 |
| **越南海外工厂智能报价、2D 排板与 3D 装柜系统** | `218 KB` 多币种核价内核（VND/USD/RMB）+ 5 策略 3D 装箱 + 自研 Exact AABB 透视渲染 + HTTP `409` 锁 | `220.9ms` 完成 7 千台级算料，3D 装箱 `5.08ms/SKU`；`47/47` 原表逐格对账与系统测试全通过（偏差 `±0.02%–1%`） |
| **油漆车间四角色扫码防呆 WMS（`v3.17`）** | 纯 Node.js `>=22.5` ESM + 内置 `node:sqlite`（`0 npm` 运行依赖、`10` 子域）+ 5 角色 RBAC + 门禁强扫码 | `18,383 tx/s`（`BEGIN IMMEDIATE`）强事务吞吐；电子秤锁稳防误读、`32` 项 4xx 前端自愈闭环、`35/35` 并发与 Fuzz 测试通过 |
| **工厂 ERP/MES 协议级自动录单与 PDF 防错反查** | HTTP 协议层自动录单 + 只读 SQL 对账 + Rust `python-calamine` + `pdftotext` 跨行几何审计 | `11 MB` 稀疏排产大表解析提速 `192x`（`160.7s -> 0.84s`）；`389+` 单元测试与 `101/101` 历史生产单基线回归通过 |
| **本地零外发客户沟通沉淀与 AI 需求转交工作台** | 严格 `127.0.0.1` 回环监听 + SQLCipher 只读挂载 + SILK 转 WAV + Swift 端侧 `SpeechAnalyzer` 离线转写 | `<30ms` SQLite FTS 全文检索，数据 `0 Bytes` 云端外发；语音/聊天上下文结构化导出直供 AI 开发 |
| **飞书群聊单据自动核算与车间转码微服务中枢** | Temporal 持久化工作流 + `12+` 隔离 Docker Worker + IM 双通道 WebSocket 网关 + S3 归档 | 确定性 `run -> verify` 质量门禁、`22` 项 `systemd` 定时巡检、每日快照与 Bare Git 秒级回滚 |

### 核心技术栈

| 方向 | 技术与工程实践 |
| :--- | :--- |
| **AI Agent 与 RAG** | Python · LangGraph · OpenAI Agents · MCP · PyMilvus · HyDE / RRF / Rerank · Ragas · 企业制造本体建模（Ontology） |
| **后端与分布式编排** | Python · FastAPI · AsyncIO · Node.js（`>=22` ESM）· Temporal · Docker Compose · PostgreSQL · SQLite / 只读 SQL |
| **前端与工业工作台** | React · TypeScript · Tailwind CSS · 现代原生 Web APIs（`<dialog>`、Print A4 CSS、SVG/Canvas）· Swift / PowerShell |
| **高性能解析与运维交付** | `python-calamine` · MinerU · `pdftotext` · 金样本回归门禁 · Linux · `systemd` · Bare Git 秒级回滚 |

### 联系方式

- **在线作品集与 A4 简历：** [https://zizixiuxiu.github.io](https://zizixiuxiu.github.io)
- **邮箱：** [2165254976@qq.com](mailto:2165254976@qq.com)
- **微信：** `xm321_lz`

---

## English

**AI Agent Engineering · Forward-Deployed Engineer (FDE) · Full-Stack Systems**

Chongqing, China · B.Eng. in Intelligent Science & Technology, Chongqing Institute of Engineering (2022–2026)

### Selected Production Systems

| System | Architecture & Core Stack | Verified Outcome |
| :--- | :--- | :--- |
| **Enterprise Agentic RAG & Manufacturing Ontology** | LangGraph dual-graph + PyMilvus + HyDE/RRF/Rerank + PG Checkpoint + 3-layer guardrails | `3,896+` structured SKUs & `389` color cards distilled from `512 MB` manuals; `7`-entity ontology (`394` tables abstracted); zero-hallucination pricing over Feishu & WeCom |
| **Overseas Smart Quote, 2D Nesting & 3D Packing** | `218 KB` multi-currency core (VND/USD/RMB) + 5-strategy 3D packer + Exact AABB 3D viewer + HTTP `409` lock | `220.9ms / 7k+` cabinet pricing; `5.08ms/SKU` 3D carton optimization; `47/47` Excel parity & system tests pass (`±0.02%–1%`) |
| **Paint Workshop Barcode WMS (`v3.17`)** | Pure Node.js `>=22.5` ESM + built-in `node:sqlite` (`0 npm` deps, `10` domain modules) + 5-role RBAC + gate QR | `18,383 tx/s` (`BEGIN IMMEDIATE`), electronic scale stability lock, `32` inline 4xx recovery flows, `35/35` concurrent & fuzz tests pass |
| **Protocol-Level ERP/MES Auto-Booking & PDF Audit** | HTTP protocol booking + Read-Only SQL + Rust `python-calamine` + multi-line `pdftotext` geometric audit | `192x` faster sparse Excel parsing (`160.7s -> 0.84s` on `11 MB` sheets); `389+` unit tests & `101/101` baseline PDF regression pass |
| **Local-First Customer Context & AI Handoff** | Strict `127.0.0.1` zero-outbound + Read-Only SQLCipher + SILK-to-WAV + Swift offline `SpeechAnalyzer` ASR | `<30ms` full-text SQLite FTS retrieval with zero cloud leakage; structured audio/chat export ready for AI development handoff |
| **Feishu Document Microservice Hub** | Temporal durable workflow + `12+` isolated Docker Workers + IM dual-channel gateway + S3 archive | Deterministic `run -> verify` quality gates, `22` systemd inspection timers, daily snapshots & bare-repo rollback |

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **AI Agent & RAG** | Python · LangGraph · OpenAI Agents · MCP · PyMilvus · HyDE / RRF / Rerank · Ragas · Manufacturing Ontology |
| **Backend & Orchestration** | Python · FastAPI · AsyncIO · Node.js (`>=22` ESM) · Temporal · Docker Compose · PostgreSQL · SQLite / Read-Only SQL |
| **Frontend & Workbenches** | React · TypeScript · Tailwind CSS · Modern Web APIs (`<dialog>`, Print A4 CSS, SVG/Canvas) · Swift / PowerShell |
| **Parsing, Gates & Ops** | `python-calamine` · MinerU · `pdftotext` · Golden-Sample Regression Gates · Linux · `systemd` · Bare Git Rollback |

### Connect

- **Portfolio & Printable Resume:** [https://zizixiuxiu.github.io](https://zizixiuxiu.github.io)
- **Email:** [2165254976@qq.com](mailto:2165254976@qq.com)
- **WeChat:** `xm321_lz`
