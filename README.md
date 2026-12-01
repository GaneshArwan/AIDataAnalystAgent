# Analytics Engine

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-green)](https://orm.drizzle.team/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)

A web interface for querying a PostgreSQL database and charting the results, built with Next.js 16 and Drizzle ORM.

## Live demo

Live deployment: [ai-data-analyst-agent-fawn.vercel.app](https://ai-data-analyst-agent-fawn.vercel.app/)

![Walkthrough of the workspace and the configuration dialog](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Configuration dialog | Dialog with the sidebar collapsed |
| :---: | :---: |
| ![Configuration dialog with the history sidebar open](docs/media/screenshot-desktop.png) | ![Configuration dialog with the history sidebar collapsed](docs/media/screenshot-interactive.png) |

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Frontend | Next.js 16 (App Router), React |
| Styling | Tailwind CSS v4, Lucide React icons |
| Database access | Drizzle ORM, node-postgres (`pg`) |
| Charts | Recharts |
| Testing | Vitest |

## Features

- A dialog for entering API keys and choosing the processing provider.
- A connection field that accepts PostgreSQL or Supabase URI strings.
- Bar, area, and pie charts built from tabular query results.
- Local storage of previous queries.

## Workflow

```mermaid
graph TD
    A[User Query] --> B(Schema Discovery)
    B --> C(Query Synthesis)
    C --> D{Execute Query}
    D -- Error --> E(Auto-Healing/Fix)
    E --> D
    D -- Success --> F(Analysis & Visualization)
    F --> G[Final Output & Charts]
```

## Directory structure

```text
/
├── app/               # Next.js App Router (Layout, Page, API Routes)
├── components/        # React UI Components (Charts, Tables, Sidebar, SQL Display)
├── lib/
│   ├── agent/         # State Machine & Orchestration Logic
│   ├── db.ts          # Postgres Pool & Read-Only Tx Logic
│   ├── chart.ts       # Recharts Data Formatting
│   ├── schema.ts      # Drizzle ORM Schemas
│   └── serverUtils.ts # Security & SSRF Protection Utils
├── public/            # Static Assets
├── scripts/           # Dev & Build Scripts
└── next.config.ts     # Next.js Configuration
```

## Security

- SQL runs inside a `SET TRANSACTION READ ONLY` block.
- A regex filter blocks `INSERT`, `UPDATE`, `DELETE`, `DROP`, `TRUNCATE`, and `ALTER`.
- Every query gets `LIMIT 1000` appended.
- API keys and connection strings are stored in the browser's `localStorage`.

## Getting started

```bash
git clone https://github.com/GaneshArwan/AIDataAnalystAgent.git
cd AIDataAnalystAgent
npm install
npm run dev
```

## License

MIT License © 2026 GaneshArwan
