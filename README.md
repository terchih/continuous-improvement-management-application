# FlowCycle — PDCA × DMAIC Continuous Improvement Platform
**Drive measurable improvement with structured methodologies.** Combining the **PDCA Cycle** (Plan–Do–Check–Act) with the **DMAIC framework** (Define–Measure–Analyze–Improve–Control) as its analysis engine.
---
## 📸 Overview
FlowCycle helps organizations analyze problems, manage improvement projects, track KPIs, and implement corrective actions — all in a single collaborative workspace.
| PDCA Phase | DMAIC step (nested in Plan) | Description |
|---|---|---|
| **Plan** | Define → Measure → Analyze → Improve → Control | Root-cause discovery with fishbone, 5-Whys, Pareto + AI suggestions |
| **Do** | — | Kanban task board with assignments, priorities & evidence upload |
| **Check** | — | Before-vs-after KPI comparison & lessons learned |
| **Act** | — | Standardize, approve improvements, replicate solutions |
---
## ✨ Features
- 📊 **Dashboard analytics** — KPI cards, pie/bar/area charts, risk alerts
- 🧠 **AI engine** — Department-aware root-cause suggestions, KPI trend analysis, risk prediction
- 📋 **Kanban task board** — Drag-and-drop, assignees, due dates, overdue flags
- 📄 **SIPOC diagrams** — Interactive supplier-input-process-output-customer mapping
- 🎯 **5-Whys, Fishbone & Pareto** — Built-in structured analysis tools
- 📑 **Auto-generated reports** — PDCA/DMAIC executive summaries with print support
- 👥 **Role-based access** — Admin, Manager, Team Member with approval workflow
- 🌙 **Modern UI** — Tailwind CSS, responsive sidebar, gradient theme
---
## 🚀 Quick Start
```bash
# Install dependencies
npm install
# Start development server
npm run dev
# Build for production (single-file output)
npm run build
```
---
## 🔐 Demo Accounts
| Role | Email | Password |
|---|---|---|
| Admin | `admin@flowcycle.io` | `admin123` |
| Manager | `manager@flowcycle.io` | `manager123` |
| Member | `member@flowcycle.io` | `member123` |
Data is persisted in **localStorage** (no backend required). Seeded with 3 sample projects.
---
## 🧱 Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 |
| Charts | Recharts |
| Icons | Lucide React |
| Routing | React Router 7 |
| DnD | @dnd-kit/core |
| IDs | UUID v14 |
---
## 📁 Project Structure
```
src/
├── App.tsx                  # Root router & providers
├── main.tsx                 # Entry point
├── index.css                # Tailwind import
├── lib/
│   ├── types.ts             # All TypeScript interfaces
│   ├── storage.ts           # localStorage persistence layer
│   └── ai.ts                # AI suggestions, KPI analysis, risk prediction
├── context/
│   ├── AuthContext.tsx       # Authentication & user state
│   └── DataContext.tsx       # Projects CRUD state
├── components/
│   └── Layout.tsx           # Sidebar + page header shell
└── pages/
    ├── Login.tsx            # Auth screen with demo quick-fill
    ├── Dashboard.tsx        # Analytics, charts, KPI overview
    ├── Projects.tsx         # Project grid, search, create
    ├── ProjectDetail.tsx    # Full PDCA/DMAIC workflow (largest file)
    └── Admin.tsx            # User & role management
```
---
## 🧪 PDCA × DMAIC Workflow
Each project moves through four PDCA phases. Inside the **Plan** phase, the DMAIC methodology provides a structured 5-step analysis engine:
1. **Define** — Problem statement, business impact, stakeholders, SIPOC
2. **Measure** — KPI definition, baseline data, CSV upload, trend chart
3. **Analyze** — 5 Whys, fishbone (6M), Pareto chart + AI suggestions
4. **Improve** — Solution proposals, cost/benefit, action plan
5. **Control** — Monitoring KPIs, control plan, SOPs, sustainability check
---
## 📄 License
MIT — feel free to use, modify and distribute.
