<div align="center">

<img src="https://img.shields.io/badge/SunHacks-2026-7F77DD?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/Status-Built_at_Hackathon-1D9E75?style=for-the-badge&logoColor=white" />
<img src="https://img.shields.io/badge/License-MIT-378ADD?style=for-the-badge&logoColor=white" />

<br /><br />

<h1>⚡ PEIP</h1>
<h3>Predictive Engineering Intelligence Platform</h3>

<p>A self-hosted, multi-agent AI system that connects to your GitHub or GitLab repository,<br/>
mines its entire commit history, and surfaces engineering risk as both technical insight and business impact.</p>

<br/>

[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com)

</div>

---

## 📌 What is PEIP?

PEIP produces two core outputs from a single analysis run:

| Output | Audience | What it delivers |
|--------|----------|-----------------|
| **Engineering Dashboard** | Dev teams | Health scores, risk rankings, predicted failure zones, remediation guidance |
| **Business Impact Report** | Leadership / CEO | Plain-language risk translated into time and money — cost of inaction |

> Run on demand. No continuous repository connection required after the initial scan.

---

## 🖥️ Screenshots

<img width="1710" height="1112" alt="PEIP Dashboard Overview" src="https://github.com/user-attachments/assets/50c8601d-c855-4757-b011-65d12e719d47" />
<img width="1710" height="1112" alt="PEIP Risk Rankings" src="https://github.com/user-attachments/assets/b84142e0-86d5-4393-8f41-cf7ecf21e686" />
<img width="1710" height="1112" alt="PEIP File Health View" src="https://github.com/user-attachments/assets/25a1bff3-ff74-4a9a-91ee-f8f1e218255e" />
<img width="1710" height="1112" alt="PEIP Business Report" src="https://github.com/user-attachments/assets/db9117bf-cbdf-4f7a-a22b-156025c015a5" />
<img width="1710" height="1112" alt="PEIP Agent Pipeline" src="https://github.com/user-attachments/assets/e10b38f1-d5d5-469c-a735-f0f7638fe2ef" />
<img width="1710" height="1112" alt="PEIP Graph View" src="https://github.com/user-attachments/assets/d79a23b3-00a4-4dcc-8c2d-97b73b5dc75b" />

---

## 🛠️ Tech Stack

### Frontend
[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)](https://ui.shadcn.com)
[![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square&logoColor=white)](https://recharts.org)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)](https://www.framer.com/motion/)

### Backend
[![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-FF6B6B?style=flat-square&logoColor=white)](https://www.langchain.com/langgraph)

### Database
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square&logoColor=white)](https://www.trychroma.com)

### Analysis Engine
[![PyDriller](https://img.shields.io/badge/PyDriller-Git_Mining-2ea44f?style=flat-square)](https://github.com/ishepard/pydriller)
[![Radon](https://img.shields.io/badge/Radon-Complexity_Analysis-yellow?style=flat-square)](https://radon.readthedocs.io)
![LLM Analysis](https://img.shields.io/badge/LLM-JS%2FTS_Analysis-7F77DD?style=flat-square)

### Graph & Prediction
![GNN](https://img.shields.io/badge/GNN-GAT_%2F_GraphSAGE-1D9E75?style=flat-square)
![GraphRAG](https://img.shields.io/badge/GraphRAG-Grounded_LLM-5DCAA5?style=flat-square)
![Time Series](https://img.shields.io/badge/Time--Series-Risk_Modeling-378ADD?style=flat-square)

### Deployment
[![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com)

---

## ✨ Key Features

- **🔍 Git History Mining** — Commit frequency, code churn, contributor density, hot file detection
- **❤️ Code Health Scoring** — 0–100 scores per file/module: `Healthy` / `Needs Attention` / `High Risk` / `Critical Risk`
- **📈 90-Day Failure Prediction** — Ensemble model predicting which components are most likely to fail or slow down
- **🤖 Multi-Agent Pipeline** — 9 specialized AI agents coordinated by a LangGraph supervisor
- **🕸️ Code Knowledge Graph** — Full graph of files, modules, developers, bugs, tests, and their relationships
- **🧠 GNN Risk Embeddings** — Graph Neural Network learning risk embeddings for every node
- **📎 GraphRAG Grounding** — Every LLM claim grounded in real evidence from the codebase
- **💼 CEO-Level Business Report** — Non-technical report with cost-of-inaction analysis
- **📊 Department Reports** — Tailored summaries for Finance, QA, and DevOps teams
- **🐛 GitHub Issue Auto-Creation** — Automatically opens issues for Critical Risk components (health score < 40)
- **⚡ Stress Simulator** — Resource allocation graph and simulated load-handling analysis
- **🔒 Vulnerable Library Detection** — Scans dependencies for known CVEs

---

## 🏗️ Architecture Overview

```
GitHub / GitLab Repo
        │
        ▼
  ┌─────────────┐
  │  Ingestion  │ ─── ChromaDB (vector cache)
  │    Layer    │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  Analysis   │ ─── PyDriller · Radon · LLM Analysis
  │    Layer    │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │ Graph Layer │ ─── Knowledge Graph · GNN Embeddings
  │             │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  Agent Layer│ ─── LangGraph Supervisor + 9 Agents
  │ (LangGraph) │
  └──────┬──────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌──────────────┐
│ Score │ │  Prediction  │
│ Engine│ │   Engine     │
└───┬───┘ └──────┬───────┘
    │             │
    ▼             ▼
┌───────────┐ ┌─────────────┐
│Engineering│ │  Business   │
│ Dashboard │ │   Report    │
│(Frontend) │ │ (CEO/Dept)  │
└───────────┘ └─────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Version |
|-------------|---------|
| [Node.js](https://nodejs.org) | 18+ |
| [Python](https://www.python.org) | 3.11+ |
| [Docker](https://www.docker.com) & Docker Compose | Latest |
| GitHub Personal Access Token | For private repos |

---

### Trigger Analysis

```bash
curl -X POST http://localhost:8000/analysis/run \
  -H "Authorization: Bearer internal-api-token" \
  -H "Content-Type: application/json" \
  -d '{
    "repo_url": "https://github.com/owner/repo",
    "provider": "github",
    "access_token": "ghp_xxxxxxxxxxxx",
    "developer_hourly_rate_usd": 85.0,
    "revenue_per_hour_usd": 10000.0
  }'
```

### Check Analysis Status

```bash
curl http://localhost:8000/analysis/{job_id}/status \
  -H "Authorization: Bearer internal-api-token"
```

---

## 🏆 Built at SunHacks 2026

PEIP was built during the **SunHacks 2026** hackathon — a 36-hour coding event challenging teams to build something meaningful at the intersection of **AI and developer tooling**.

---

## 👥 Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/divyanshu-patil">
        <img src="https://github.com/divyanshu-patil.png" width="80px" alt="Divyanshu Patil" style="border-radius:50%"/><br/>
        <sub><b>Divyanshu Patil</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Bhavesh-More">
        <img src="https://github.com/Bhavesh-More.png" width="80px" alt="Bhavesh More" style="border-radius:50%"/><br/>
        <sub><b>Bhavesh More</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/quantumKeyboard">
        <img src="https://github.com/quantumKeyboard.png" width="80px" alt="Harshvardhan Shinde" style="border-radius:50%"/><br/>
        <sub><b>Harshvardhan Shinde</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Om-Varma12">
        <img src="https://github.com/Om-Varma12.png" width="80px" alt="Om Varma" style="border-radius:50%"/><br/>
        <sub><b>Om Varma</b></sub>
      </a>
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>Made with ❤️ at SunHacks 2026</sub>
</div>
