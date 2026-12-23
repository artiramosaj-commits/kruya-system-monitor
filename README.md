# KruYa System Monitor

**Early Access desktop application**

KruYa combines a native Rust system-monitoring layer with a React and TypeScript dashboard. Tauri connects the interface to native commands; local snapshots and process history are stored in SQLite, and the app can export reports.

## What it monitors

- CPU, memory, disk, network counters, and running processes.
- Operating-system, hardware, drive, and display details.
- Process search, history, and a process-termination action.
- Foreground app-usage totals, threshold notifications, and rule-based trend summaries.
- CSV, JSON, and PDF report export.
- Battery and startup-program details on supported platforms.

## Architecture and local data

The React interface calls typed functions in `src/api.ts`. These use Tauri’s invoke bridge to call Rust commands in `src-tauri`. Rust gathers telemetry, runs threshold and trend calculations, stores snapshots and process history in SQLite, and returns results for the interface to display.

Foreground app-usage totals are stored separately in local JSON. The checked source has no network upload path. Local history and exports can contain host, hardware, process, and window information, so review report files before sharing them.

The prediction view uses fixed thresholds and recent trends; it does not call a trained model or AI service. Some hardware details depend on the operating system.

## Run locally

You’ll need Node.js and npm, Rust, and the platform prerequisites in the [Tauri guide](https://v2.tauri.app/start/prerequisites/).

```sh
npm ci
npx tauri dev
```

`npx tauri dev` runs the desktop app with its native system-information commands. `npm run dev` runs only the web interface.

To build the frontend and desktop app:

```sh
npm run build
npx tauri build
```

## Verification and next steps

Run the frontend build and chart tests from the repository root with:

```sh
npm run build
npm test
```

Both passed during the portfolio review; the suite contains six chart tests. Rust test execution was blocked by Windows Application Control, so native runtime behavior has not been verified in that environment. Lint reports an existing React hooks issue in `ProcessExplorer.tsx`.

Next work includes checking packaged builds on target operating systems and adding coverage beyond the chart components. See [Features](docs/FEATURES.md), [Architecture](docs/ARCHITECTURE.md), and the [roadmap](docs/ROADMAP.md).

## Technologies

| Technology | Role |
| --- | --- |
| Tauri 2 and Rust | Desktop bridge, system telemetry, local analysis, storage, and report generation |
| React and TypeScript | Dashboard views and typed calls to native commands |
| SQLite | Local system snapshots and process history |
| Vite | Frontend development server and web build |

