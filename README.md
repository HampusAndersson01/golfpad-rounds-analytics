<div align="center">

# GolfPad Rounds Analytics

**A local-first golf analytics dashboard that evaluates historical rounds in their original handicap context.**

![Status: personal project](https://img.shields.io/badge/status-personal_project-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-optional-2496ED?logo=docker&logoColor=white)

[Technical reference](docs/technical-reference.md) · [Portfolio](https://hampusandersson.dev)

<img src="docs/dashboard.png" width="900" alt="GolfPad Rounds Analytics dashboard showing synthetic sample rounds and Stableford trends">

*Actual dashboard with synthetic sample data; no personal round history is shown.*

</div>

## Why I built it

A raw score history tells part of the story. As a player's handicap changes, identical gross scores can represent different performances. I built a dashboard that combines exported Golf Pad round data and Min Golf handicap history, matches records across the two sources, and evaluates each round against the available handicap context at the time.

The point is to make personal golf data easier to understand without maintaining a spreadsheet or uploading original exports to a third-party analytics service.

## Features

- Import Golf Pad ZIP archives containing round, hole and shot CSV files.
- Parse Min Golf handicap exports from XLSX/CSV and associate records with historical rounds using date, score and course information.
- Calculate estimated hole-level and round-level Stableford points, preserving gross score as a secondary metric.
- Explore score trends, recent form, club analytics, penalty patterns and zero-point holes.
- Visualize handicap history and heuristic season-end projections.
- Deduplicate round imports, reuse normalized records and export the local dataset.
- Run in the browser or use the optional Docker-backed persistence server.

## Engineering approach

~~~text
Golf Pad ZIP / CSV        Min Golf XLSX / CSV
       |                         |
       +---- Browser parsers ----+
                    |
       Normalization and record matching
                    |
        Handicap / Stableford analytics
                    |
            React / Recharts dashboard
                    |
       Browser storage or local JSON API
~~~

The interesting part is not displaying charts; it is establishing a consistent model from two different exports. Historical handicap context, match confidence and source provenance are stored alongside each round so the calculation can be revised as better data becomes available.

**Limitations:** handicap projections and derived Stableford values are analytical estimates, not official handicap calculations. Missing stroke indexes can fall back to hole number, and missing handicap data currently defaults to 28.8. Supply the actual historical information for meaningful comparisons.

## Quick start

Requires Node.js 22 (the Docker runtime used by this project).

~~~bash
git clone https://github.com/HampusAndersson01/golfpad-rounds-analytics.git
cd golfpad-rounds-analytics
npm ci
npm run dev
~~~

Open the local address printed by Vite (normally http://localhost:5173). Import a Golf Pad export first, then optionally a Min Golf handicap workbook. Without the persistence API, normalized data is kept in browser localStorage.

### Self-host with Docker

~~~bash
docker compose up --build -d
~~~

Open http://localhost:36490. The named volume stores normalized records and handicap history in /data/rounds.json; keep the volume when rebuilding. The local API does not provide authentication, so do not expose it directly on the public internet.

## Verification and structure

~~~bash
npm run build
~~~

The build runs TypeScript compilation and Vite bundling. There is no dedicated automated test command currently configured. A browser smoke test on the current code imported 24 synthetic rounds with 432 hole rows, skipped all 24 on repeated import, and retained the records after reload without JavaScript page errors. This verifies import, deduplication and persistence for that sample, not the accuracy of official handicap calculations.

| Path | Purpose |
|---|---|
| [src/golfpadParser.ts](src/golfpadParser.ts) | ZIP and CSV import |
| [src/minGolfParser.ts](src/minGolfParser.ts) | Handicap history import |
| [src/handicap.ts](src/handicap.ts) | Matching, historical context and forecasting |
| [src/analytics.ts](src/analytics.ts) | Scoring and dashboard metrics |
| [src/storage.ts](src/storage.ts) | Persistence and browser fallback |
| [src/components/](src/components/) | Dashboard and import components |
| [server.mjs](server.mjs) | Static server and local JSON API |

## Privacy, status and rights

Original files are parsed in the browser. The optional persistence API receives and saves **normalized data**, including imported round fields, on the host running the app; in browser-only mode, records are stored in localStorage. Treat your exports, database and backups as personal data.

Independent personal analytics project. Not affiliated with Golf Pad, Min Golf or a golf federation. Third-party services and data exports are subject to their own terms. No project-wide license is currently included in this repository.

For the full import schema, model assumptions and dashboard details, see the [technical reference](docs/technical-reference.md).
