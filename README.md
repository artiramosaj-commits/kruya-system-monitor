# KruYa System Monitor

**Status: Early Access — still in development**

KruYa is a desktop system monitor I’m building with Tauri. The interface is made with React and TypeScript; Rust reads local system information and passes it to the interface.

The current code includes views for CPU, memory, disks, network counters, and processes. It also stores history locally and can export reports. Some hardware details depend on the operating system.

## How it works

The React interface calls commands through src/api.ts. Tauri passes those calls to Rust code in src-tauri. Rust gathers system information, runs the local calculations, and stores history in SQLite. The interface then displays the results.

The prediction screen uses thresholds and recent trends. It does not use machine learning or an AI model.

See [Architecture](docs/ARCHITECTURE.md) and [Features](docs/FEATURES.md) for module details and feature status.

## Current features

- CPU, memory, disk, network-counter, and process views.
- System, hardware, drive, and display details.
- Process search, history, and a process termination action.
- Local system and process history in SQLite.
- Foreground app-usage totals stored locally.
- Threshold notifications and rule-based trend summaries.
- CSV, JSON, and PDF report export.
- Battery and startup-program details where supported.
- An optional timed CPU stress utility.

This list describes functionality in the source. It does not mean every feature has been checked on every operating system.

## Run locally

You’ll need Node.js and npm, Rust, and the platform prerequisites listed in the [Tauri guide](https://v2.tauri.app/start/prerequisites/).

    npm ci
    npx tauri dev

Run npx tauri dev to open the desktop app with its native system-information commands. npm run dev opens only the web interface.

To build the frontend and the desktop app:

    npm run build
    npx tauri build

## Checks and limitations

The current JavaScript test suite has six chart tests. They passed during the portfolio review, and the frontend build passed. Lint reports an existing React hooks issue in ProcessExplorer.tsx. Rust tests could not start because Windows Application Control blocked a generated Cargo build script. The native app was not launched in that environment, so there is no runtime screenshot yet.

The app reads local system, process, foreground-window, and hardware details. History is stored on the computer in SQLite and app-usage totals in JSON. Exports can contain host, hardware, process, and window information, so review files before sharing.

Other known limits:

- Only the chart component has frontend tests.
- Battery and startup-program support varies by platform.
- The app has not been verified as a packaged native build.
- Its current Tauri Content Security Policy setting needs a security review.

See the [development guide](docs/DEVELOPMENT.md) and [roadmap](docs/ROADMAP.md).

## Technologies

Tauri provides the desktop window and Rust bridge. Rust handles system collection, local storage, calculations, and report generation. React and TypeScript build the interface. Vite serves the development interface and creates its web bundle; SQLite stores history.

Version 0.1.0-alpha.1 is the first public pre-release baseline prepared from the current source. It is not a published binary release. No older release history was recreated.

No license file is included.