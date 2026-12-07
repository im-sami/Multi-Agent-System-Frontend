# Multi-Agent System — Frontend

The **Next.js 16 + TypeScript** web interface for the collaborative **Multi-Agent Supervisor System (MAS)**, combining an interactive multi-agent orchestration chat workspace with a student progress, study session, reminder, and analytics dashboard.

> **Companion Backend:** Pair this UI with [Multi-Agent-System-Backend](https://github.com/im-sami/Multi-Agent-System-Backend) (FastAPI Supervisor + 14 pluggable worker agents).

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss)
![Recharts](https://img.shields.io/badge/Recharts-2.15-FF6B6B?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker)

---

## Features

### Multi-Agent Orchestration Dashboard (`/dashboard`)
- **Agent Discovery & Routing:** Browse registered backend agents, inspect health/capabilities, and route tasks through the Supervisor API.
- **Interactive Chat & Formatted Responses:** Markdown, math/equation, code, and structured agent output formatting (`RESPONSE_FORMATTING.md`) with request history management.
- **Standalone Mode Fallback:** Includes local mock data (`mock-data.json`) and `localStorage` persistence so UI views can also be explored without the backend running.

### Student Progress & Analytics Suite
- **Progress Overview (`/progress`):** Track total study hours, weekly sessions, average duration, active reminders, consistency heatmaps, and Recharts line/bar/pie visualizations.
- **Session Logging (`/sessions`):** Full CRUD study session tracker with course filtering, search, and calendar view.
- **Reminders (`/reminders`):** One-time, daily, and weekly study reminders with toggleable active/history views.
- **Instructor Analytics (`/analytics`):** Class-wide trends, participation distributions, and automated detection of low-activity students.
- **Personalized Insights (`/insights`) & Settings (`/settings`):** Actionable study suggestions, alerts, theme toggling (`dark` / `light`), and preferences.

---

## Quick Start

### Prerequisites

- **Node.js** 20+
- **pnpm** (recommended) or **npm**

### Local Development

```bash
git clone https://github.com/im-sami/Multi-Agent-System-Frontend.git
cd Multi-Agent-System-Frontend

pnpm install
# Optional: point to your running FastAPI Supervisor backend
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local

pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build & Checks

```bash
pnpm build
pnpm start
pnpm lint
```

### Docker

See [DOCKER.md](DOCKER.md) for containerized development hot-reload and production volume workflows.

---

## Project Structure

```text
Multi-Agent-System-Frontend/
├── app/
│   ├── dashboard/          # Multi-agent orchestration chat & agent discovery UI
│   ├── progress/           # Student study analytics & Recharts dashboards
│   ├── sessions/           # Study session CRUD & calendar views
│   ├── reminders/          # Recurring study reminders
│   ├── analytics/          # Instructor class-wide metrics
│   ├── insights/           # Personalized study feedback & alerts
│   └── settings/           # Theme & user preferences
├── components/
│   ├── charts/             # Line, bar, pie, and 28-day consistency heatmap
│   └── ui/                 # Shadcn / Radix UI primitives
├── context/                # Agent, session, reminder, insights & user state providers
├── lib/                    # Backend API client (`api-service.ts`) & helpers
├── DOCKER.md               # Docker setup & volume guide
├── RESPONSE_FORMATTING.md  # Agent response formatting spec
└── verify_contract.py      # Frontend–backend schema verification script
```

---

## Related Repository

- **Backend & Worker Agents:** [im-sami/Multi-Agent-System-Backend](https://github.com/im-sami/Multi-Agent-System-Backend)

## License

MIT
