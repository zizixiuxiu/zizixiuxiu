<div align="left">

# 王美镪 · Meiqiang Wang

**AI Agent Engineering · Forward-Deployed Engineer (FDE) · Full-Stack Systems**

Chongqing, China · B.Eng. in Intelligent Science & Technology, Chongqing Institute of Engineering (2022–2026)

> **Live Interactive Portfolio & A4 Resume:** **[zizixiuxiu.github.io](https://zizixiuxiu.github.io)**

</div>

---

### Engineering Principle

> *“把繁琐重复交给机器，把复核与拍板留给一线。”*
> *Machines handle repetition; humans own the call.*

I build production AI Agents, industrial manufacturing ontologies, deterministic verification gates, and zero-dependency shop-floor systems that workers actually adopt without training.

---

### Selected Production Systems

| System | Architecture & Core Stack | Verified Outcome |
| :--- | :--- | :--- |
| **Enterprise Agentic RAG & Manufacturing Ontology** | LangGraph dual-graph + PyMilvus + HyDE/RRF/Rerank + PG Checkpoint + 3-layer guardrails | `3,896+` structured SKUs & `389` color cards distilled from `512 MB` manuals; `7`-entity ontology (`394` tables abstracted); zero-hallucination pricing over Feishu & WeCom |
| **Overseas Smart Quote, 2D Nesting & 3D Packing** | `218 KB` multi-currency core (VND/USD/RMB) + 5-strategy 3D packer + Exact AABB 3D viewer + HTTP `409` lock | `220.9ms / 7k+` cabinet pricing; `5.08ms/SKU` 3D carton optimization; `47/47` Excel parity & system tests pass (`±0.02%–1%`) |
| **Paint Workshop Barcode WMS (`v3.17`)** | Pure Node.js `>=22.5` ESM + built-in `node:sqlite` (`0 npm` deps, `10` domain modules) + 5-role RBAC + gate QR | `18,383 tx/s` (`BEGIN IMMEDIATE`), electronic scale stability lock, `32` inline 4xx recovery flows, `35/35` concurrent & fuzz tests pass |
| **Protocol-Level ERP/MES Auto-Booking & PDF Audit** | HTTP protocol booking + Read-Only SQL + Rust `python-calamine` + multi-line `pdftotext` geometric audit | `192x` faster sparse Excel parsing (`160.7s -> 0.84s` on `11 MB` sheets); `389+` unit tests & `101/101` baseline PDF regression pass |
| **Local-First Customer Context & AI Handoff** | Strict `127.0.0.1` zero-outbound + Read-Only SQLCipher + SILK-to-WAV + Swift offline `SpeechAnalyzer` ASR | `<30ms` full-text SQLite FTS retrieval with zero cloud leakage; structured audio/chat export ready for AI development handoff |
| **Feishu Document Microservice Hub** | Temporal durable workflow + `12+` isolated Docker Workers + IM dual-channel gateway + S3 archive | Deterministic `run -> verify` quality gates, `22` systemd inspection timers, daily snapshots & bare-repo rollback |

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **AI Agent & RAG** | Python · LangGraph · OpenAI Agents · MCP · PyMilvus · HyDE / RRF / Rerank · Ragas · Manufacturing Ontology |
| **Backend & Orchestration** | Python · FastAPI · AsyncIO · Node.js (`>=22` ESM) · Temporal · Docker Compose · PostgreSQL · SQLite / Read-Only SQL |
| **Frontend & Workbenches** | React · TypeScript · Tailwind CSS · Modern Web APIs (`<dialog>`, Print A4 CSS, SVG/Canvas) · Swift / PowerShell |
| **Parsing, Gates & Ops** | `python-calamine` · MinerU · `pdftotext` · Golden-Sample Regression Gates · Linux · `systemd` · Bare Git Rollback |

---

### Connect

- **Portfolio & Printable Resume:** [https://zizixiuxiu.github.io](https://zizixiuxiu.github.io)
- **Email:** [2165254976@qq.com](mailto:2165254976@qq.com)
- **WeChat:** `xm321_lz`
