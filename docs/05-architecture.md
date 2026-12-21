# App architecture — Castro's Test (Flutter)

> Global view: [castros-hub C4 L3 for Castro's Test](https://github.com/castros-labs/castros-hub/blob/main/docs/02-architecture/c4-components-test.md). This document details the Flutter app. The `/check` web app mirrors the same layers in TypeScript inside `castros-hub/src/check`.

## Principles

1. **Offline by design.** No session step needs the network. The only network code is one optional client for static files.
2. **Pure domain.** Catalog rules, the session engine, the report builder and the CT1 codec are plain Dart with no Flutter imports, so they run in unit tests and are ported 1:1 to TypeScript against the same vectors.
3. **One runner per test code.** Hardware access lives behind the `TestRunner` interface; the engine never calls a plugin directly.
4. **Nothing to protect, nothing to leak.** No accounts, no secrets, no Firebase, no analytics. Privacy is enforced by CI checks, not only by convention.

## Layers

```mermaid
flowchart TB
  subgraph ui["presentation (Flutter)"]
    direction LR
    H["Home · profile + mode · Livre picker"]
    TS["Test screens (one widget per runner UI)"]
    SUM["Summary"]
    QRS["QR screen (carousel)"]
    PAIR["Pairing scanner"]
    ABT["About · Privacidade"]
  end
  subgraph app["application"]
    SC["SessionController (Riverpod Notifier)"]
    UC["UpdateChecker"]
    CU["CleanupService"]
  end
  subgraph domain["domain (pure Dart)"]
    CAT["Catalog model + validator<br/>(generated from test-catalog.schema.json)"]
    ENG["SessionEngine<br/>plan · availability · results · summary"]
    RB["ReportBuilder<br/>canonical JSON · limits · note cleaning"]
    CODEC["Ct1Encoder<br/>raw deflate · CRC-32 · Base45 · split"]
    PT["PairingParser (CTP1)"]
  end
  subgraph infra["infrastructure"]
    CC["CatalogClient<br/>(castros-check host only)"]
    CS["CatalogStore<br/>baseline asset + cache file"]
    RR["RunnerRegistry<br/>25 Android runners"]
    PERM["PermissionBroker<br/>(permission_handler)"]
    TMP["TempStore<br/>session.json · recordings"]
    PC["Platform channels<br/>BatteryManager · AudioManager · KeyEvents · Sensors"]
  end
  ui --> app
  app --> domain
  app --> infra
  RR --> PC
  RR --> PERM
  SC --> ENG
  SC --> RR
  SC --> RB --> CODEC
  UC --> CC
  CC --> CS
```

## Packages

| Concern | Package | Notes |
|---|---|---|
| State, navigation | `flutter_riverpod`, `go_router` | Same base as the other apps |
| Permissions | `permission_handler` | Just-in-time requests |
| Camera preview, torch, focus | `camera` | Preview use case only; no capture |
| QR scan (pairing) | `mobile_scanner` | Bundled model, works offline |
| QR render | `qr_flutter` | Alphanumeric mode, ECC M |
| Deflate | — (`dart:io` inside `castros_contracts`) | Raw deflate (no zlib header), level 9; the whole CT1 codec lives in `castros_contracts` ([ADR-0011](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0011-shared-dart-packages.md)) |
| Audio tone / playback | `just_audio` | Earpiece routing through a platform channel (`AudioManager`) |
| Microphone | `record` | Writes to the temp dir only |
| Sensors | `sensors_plus` | Accelerometer, gyroscope; proximity and light via platform channel |
| Vibration | `vibration` | |
| NFC | `nfc_manager` | Reader mode; the tag object is never stored |
| Wi-Fi scan | `wifi_scan` | Count only |
| Bluetooth scan | `flutter_blue_plus` | Count only |
| Biometrics | `local_auth` | Success/failure only |
| Battery basics | `battery_plus` | Details (voltage, temperature, health, cycles) via platform channel |
| Brightness, wakelock | `screen_brightness`, `wakelock_plus` | Restored on exit |
| HTTP | `http` | Wrapped by `CatalogClient`; a lint forbids other clients |
| JSON Schema validation | Generated models + a small invariant validator | Same rules as `contracts/tools/validate.py` |

Plugins are pinned and reviewed for network or analytics code before each upgrade (Dependabot PRs are not auto-merged in this repo).

## Platform channels (Kotlin)

| Channel | Methods | Why not a plugin |
|---|---|---|
| `castros/battery` | `snapshot() → {level, voltageMv, tempDeciC, health, cycles?, status, currentMa?}` | Cycle count and health codes are not exposed by `battery_plus` |
| `castros/audio` | `routeToEarpiece()`, `restore()`, `hasHeadsetJack()`, `onHeadsetChanged` | Fine control of `AudioManager` modes and device list |
| `castros/keys` | `startVolumeCapture()`, `stop()`, stream of `up`/`down` | Consume volume keys only while the test is visible |
| `castros/sensors` | `hasProximity()`, `hasLight()`, streams | Simple wrappers around `SensorManager` |
| `castros/device` | `info() → {manufacturer, model, release}`, `screenInches()` | Avoids pulling a device-info plugin that reads more than needed |

## Repository structure

```
castros-test/
├── lib/
│   ├── main.dart                     # flavor + dart-defines
│   ├── domain/                       # pure Dart, 100% unit-tested
│   │   ├── catalog/                  # validator; models from package castros_contracts (ADR-0011)
│   │   ├── session/                  # SessionEngine, plan, summary
│   │   ├── report/                   # ReportBuilder, note cleaning, limits
│   │   ├── codec/                    # thin wrapper over the CT1 codec in castros_contracts
│   │   └── pairing/                  # CTP1 parser
│   ├── application/                  # SessionController, UpdateChecker, CleanupService
│   ├── infrastructure/
│   │   ├── catalog/                  # CatalogClient, CatalogStore
│   │   ├── runners/                  # one file per test code (25)
│   │   ├── platform/                 # MethodChannel wrappers
│   │   └── storage/                  # TempStore
│   └── presentation/
│       ├── home/ · session/ · tests/ · summary/ · qr/ · pairing/ · about/
│       └── theme/
├── android/                          # Kotlin channels, manifest, signing config (key.properties is git-ignored)
├── assets/catalog/catalog-baseline.json   # replaced by release.yml
├── test/                             # unit + widget + golden
│   └── vectors/                      # loads castros-hub contracts (CI checkout)
├── integration_test/                 # emulator: session, cleanup, resume
├── tool/                             # check_manifest.dart, check_forbidden_deps.dart
├── docs/
└── .github/workflows/                # ci.yml, release.yml
```

## Testing strategy

| Layer | Tests | Gate |
|---|---|---|
| Domain | Unit tests + **shared vectors** (`test-session.json`, `qr-codec.json`, catalog example) + fuzz tests of the encoder | ≥ 80% coverage (RNF-23); 100% of vectors |
| Runners | Fakes for every plugin/channel: availability, permission refused, timeout, success | Every runner has the four cases |
| UI | Widget and golden tests (light/dark, 100% and 130% text) for Home, a test screen, Summary, QR | Goldens reviewed in PRs |
| Integration | Emulator: full `PHONE` Completo session with fake sensors, kill-and-resume, cleanup leaves the temp dir empty | `integration_test` in CI |
| Privacy | Merged manifest permission allow-list, forbidden dependencies, single HTTP client | CI fails on violation |
| Real devices | Bench matrix before each release ([03-traceability.md](03-traceability.md#matriz-de-bancada-testes-manuais-por-release)) | Release checklist |

## CI (`ci.yml`)

`flutter analyze` → format check → contracts checkout and model regeneration diff (RNF-25) → unit + vectors + coverage → widget/golden → `tool/check_manifest.dart` and `tool/check_forbidden_deps.dart` on a release build → integration tests on an emulator (API = minimum supported and latest). Actions are pinned by SHA; no `pull_request_target`.
