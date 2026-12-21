# Castro's Test

> Offline hardware diagnostics for the **castros-labs** ecosystem. An Android (Flutter) app installed temporarily on a client's phone or tablet, plus the `/check` web version for iPhones, iPads and laptops. The result leaves the device **only as a QR code**, read by [Castro's Tech](https://github.com/castros-labs/castros-tech) and attached to the work order.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-specification-orange)
![Stack](https://img.shields.io/badge/stack-Flutter-02569B)
![Telemetry](https://img.shields.io/badge/telemetry-none-success)
![Cost](https://img.shields.io/badge/running%20cost-0%E2%82%AC-success)

## What it does

| Area | Highlights |
|---|---|
| **Tests** | 25 Android tests (display, touch, audio, cameras, sensors, buttons, charging, NFC, Wi-Fi, Bluetooth, biometrics, battery with cycles when available) and 16 web tests in `/check` (10 shared with Android plus location, stereo, laptop keyboard, touchpad, battery and ports) |
| **Sessions** | Profiles from a published catalog, modes **Rápido / Completo / Livre**, just-in-time permissions, missing features marked **Não aplicável** (no false failures), re-runs, finish early, resume after a crash |
| **Report** | Summary with a verdict, short notes on failures, compact **CT1 QR** (canonical JSON → deflate → CRC-32 → Base45): a 25-test report fits in one 483-char code |
| **Pairing** | Mandatory: every session starts from a test session opened in the work order (scan or typed code), so every test, even a failed or cancelled one, ends up in the work order history. Cancelling asks for a reason and produces a cancellation QR |
| **Privacy** | No account, no Firebase, no analytics. Never reads IMEI, serial number, accounts, photos or SSIDs. Recordings deleted after each test; offers to uninstall at the end |
| **Catalog** | Edited and published from the Hub Test module; immutable versions with permanent test indexes; the APK embeds a baseline and works on first run in airplane mode |

## Documentation

Start at **[docs/README.md](docs/README.md)**.

- Requirements: [US / RF](docs/01-requirements.md) · [Gherkin](docs/02-gherkin.md) · [Traceability](docs/03-traceability.md)
- Domain: [catalog & modes](docs/04-domain/catalog-and-profiles.md) · [session engine](docs/04-domain/session-engine.md) · [test runners](docs/04-domain/test-runners.md) · [report & QR](docs/04-domain/report-and-qr.md) · [`/check`](docs/04-domain/check-web.md) · [privacy](docs/04-domain/privacy-and-cleanup.md) · [distribution](docs/04-domain/distribution-and-updates.md)
- [App architecture](docs/05-architecture.md) · [Screens](docs/06-screens.md) · [Seed data](docs/07-seed-data.md) · [Future ideas](docs/README.md#future-ideas)

Global architecture, the CT1 QR contract, the catalog schema, the publication pipeline and the shared test vectors (`test-session.json`, `qr-codec.json`) live in [`castros-hub`](https://github.com/castros-labs/castros-hub). The `/check` code lives in `castros-hub/src/check`; its functional spec is here.

## Tech stack

Flutter 3 · Riverpod · go_router · permission_handler · camera · mobile_scanner · qr_flutter · castros_contracts (CT1 codec, CTP1) · sensors_plus · nfc_manager · wifi_scan · flutter_blue_plus · local_auth · Kotlin platform channels (battery, audio routing, volume keys, sensors).

## Install on a device

- **With internet:** open `https://castros-check.web.app/apk` (or scan the "Instalar Castro's Test" QR in Castro's Tech) and allow the browser to install it.
- **Without internet:** `adb install -r castros-test-<version>.apk` from the owner's laptop.
- **iPhone, iPad, laptop:** open `https://castros-check.web.app/check`.

Details: [distribution & updates](docs/04-domain/distribution-and-updates.md).

## Conventions

Trunk-based development, Conventional Commits, SemVer, English code and docs, PT-PT requirements and UI. Release signing keys live only in GitHub Secrets (`key.properties` is git-ignored). **No real brands or devices** in code, fixtures or screenshots ("Fabricante A", "Modelo X1").

## License

[MIT](LICENSE)
