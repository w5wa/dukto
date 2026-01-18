# Dukto modernization plan

## Goals
- Background, automatic LAN sync over Wi‑Fi (desktop + Android).
- Modernized, futuristic file explorer UI.
- Port to latest Qt (Qt 6.x) with a CMake build.
- Ship Android, macOS (Apple Silicon), and Windows builds.

## Phase 0: Baseline audit
- Inventory current Qt/QML usage (Qt Quick 2.15, qmake, legacy qmlapplicationviewer).
- Identify platform‑specific files and packaging steps in the existing qmake project.
- Document current network protocol responsibilities (UDP discovery + TCP transfers).

## Phase 1: Architecture split for sync + background operation
- Extract network and transfer logic into a shared core library (e.g., `dukto_core`).
- Keep `DuktoProtocol` as the primary transport service but move it behind a clean interface.
- Introduce a sync engine module:
  - Watches configured folders.
  - Tracks state in a local DB (SQLite) with hashes/mtimes.
  - Debounces filesystem events and batches transfers.
  - Handles conflict resolution with a clear strategy (timestamp + version suffix).
- Background service hosts:
  - **Desktop**: daemon or tray host that stays alive when UI closes.
  - **Android**: foreground service with Wi‑Fi lock and notification.

## Phase 2: Protocol upgrades
- Add a metadata exchange to negotiate sync state (manifest + hashes).
- Add resumable transfer support.
- Add optional mDNS/Bonjour discovery alongside UDP broadcast.
- Add per‑peer capability flags (e.g., supports sync v2, supports resuming).

## Phase 3: Qt 6 + CMake migration
- Introduce a top‑level `CMakeLists.txt` with Qt 6 targets.
- Replace `qmlapplicationviewer` with `QQmlApplicationEngine`.
- Migrate QML imports to Qt 6 modules (Qt Quick Controls 2).
- Validate Qt 6 compatibility for networking and models.

## Phase 4: UI redesign for a futuristic file explorer
- Adopt Qt Quick Controls 2 with a Fluent/Material style.
- Replace list-only UI with:
  - Card‑based previews.
  - Quick actions on hover.
  - Search and filters (type, size, date).
  - Drag‑and‑drop to send with animated drop zones.
- Add “sync status” badges and transfer activity indicators.

## Phase 5: Platform packaging
- **Android**: build AAB via Qt 6 + CMake + androiddeployqt.
- **macOS (M‑series)**: build arm64 and sign/notarize. Optional universal build.
- **Windows**: MSIX or installer (NSIS/WiX).

## Deliverables checklist
- [ ] Core sync engine library.
- [ ] Background service per platform.
- [ ] Qt 6 CMake build.
- [ ] Modernized QML UI.
- [ ] Android, macOS, Windows packages.
