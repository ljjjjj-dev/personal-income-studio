<p align="center">
  <img src="icon/icon.png" width="120" alt="personal-income-studio icon">
</p>

<h1 align="center">personal-income-studio</h1>

<p align="center">
  <a href="README.md">中文</a> | <strong>English</strong>
</p>

<p align="center">
  A local personal income tracker that runs directly on Node.js with all data stored on your machine.<br>
  Includes <strong>12 interactive SVG charts</strong>, fair year-to-date comparisons, annual projections, one-click privacy masking, and Excel / JSON / CSV import & export.
</p>

<p align="center">
  <a href="https://github.com/ljjjjj-dev/personal-income-studio/actions/workflows/ci.yml"><img src="https://github.com/ljjjjj-dev/personal-income-studio/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 18+">
  <img src="https://img.shields.io/badge/Storage-Local%20JSON%20%2B%20Daily%20Backup-007AFF" alt="Local JSON">
  <img src="https://img.shields.io/badge/Theme-Light%20%26%20Dark-black?logo=apple" alt="Light & Dark">
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#five-views">Five Views</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#data--privacy">Data & Privacy</a> •
  <a href="#how-it-works">How It Works</a>
</p>

---

## Features

Built to replace messy salary spreadsheets without formulas or manual dragging. Enter a month once — or copy last month's recurring items in one click — and every chart updates automatically:

1. **Runs locally without `npm install`**: Built on Node.js built-in modules, native ES Modules, and hand-crafted SVG charts. Works offline.
2. **Light & Dark themes**: Clean macOS-inspired layout with clear typography and high-contrast charts.
3. **Fair year-to-date comparisons**: Automatically aligns comparisons by the number of recorded months (e.g., Jan–Oct 2026 vs. Jan–Oct 2025) so partial years are never distorted.
4. **Custom categories & one-click carry-over**: Separate take-home cash from housing fund / benefits, add custom recurring or one-off income items, and carry over regular items each month.
5. **One-click privacy mode**: Blur every figure and number in insights before taking screenshots or sharing your screen.
6. **You own your data**: Saved atomically to `data/income-data.json` with automatic daily snapshots, plus multi-sheet Excel (`.xls`), CSV, and JSON import/export.

## Five Views

| View | What It Shows |
|---|---|
| **Overview** | Cumulative total, annual goal ring & projection, 24-month trend (monthly / cash vs. fund / cumulative), same-month comparison across years, plain-language summary |
| **Monthly Comparison** | Side-by-side year-over-year monthly bars, recurring income stability range, peak/trough detection |
| **Income Breakdown** | Donut & ranked bar breakdown by category, 100% stacked multi-year mix shift, cash vs. benefits split |
| **Annual Comparison** | Multi-year total / recurring / one-off comparison, waterfall bridge pinpointing exact sources of year-over-year gains or drops |
| **Ledger** | Full-category or compact table with frozen month/action columns, year filter, note search, and slide-over entry drawer |

## Quick Start

Requires **Node.js 18+** and any modern browser:

```bash
git clone https://github.com/ljjjjj-dev/personal-income-studio.git
cd personal-income-studio
node server.mjs
```

Open `http://localhost:3456` (or pass `PORT=xxxx node server.mjs`). Run unit tests with `npm test`.

> [!TIP]
> On first launch, the app loads built-in **demo data** ([`public/app/seed.js`](public/app/seed.js)) so you can explore every chart immediately. Edit directly in the ledger or import your own file from the top bar.

## Data & Privacy

- **Local only**: Binds strictly to `127.0.0.1`. No external API calls, no analytics, no cloud upload.
- **Atomic writes + daily backups**: Writes to a temporary file before renaming to `data/income-data.json`, and keeps daily backups under `data/backups/`.
- **Excluded from Git**: `data/` is listed in `.gitignore` so personal ledgers are never committed.

## How It Works

```mermaid
flowchart LR
    A[Browser UI<br/>ES Modules + SVG] -->|GET / POST /api/data| B[server.mjs<br/>Node.js Local Server]
    B --> C[data/income-data.json<br/>Atomic Writes]
    B --> D[data/backups/<br/>Daily Snapshots]
    A --> E[analytics.js<br/>YoY / YTD / Projection]
    E --> F[charts.js<br/>12 Interactive SVG Charts]
    A --> G[io.js<br/>Excel / CSV / JSON Import & Export]
```

## Disclaimer & License

- All pre-populated numbers and notes are **fictional demo data**. This tool is for personal record-keeping only and does not provide tax or financial advice.
- Licensed under [MIT](LICENSE).
