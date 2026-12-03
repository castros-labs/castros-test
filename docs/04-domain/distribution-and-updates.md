# Distribution, updates and releases

> Requirements: RF-TEST-01…05, 08 · Global: [castros-hub CI/CD](https://github.com/castros-labs/castros-hub/blob/main/docs/06-operations/ci-cd.md), [catalog publication](https://github.com/castros-labs/castros-hub/blob/main/docs/04-flows/seq-catalog-publish.md), threat T11 (tampered APK).

## How the APK reaches a device

| Path | Steps | When |
|---|---|---|
| **Link / QR** | Tech or Hub → "Instalar Castro's Test" shows a QR to `https://castros-check.web.app/apk` → the device browser downloads the APK → allow "install unknown apps" for the browser → install | Device with internet |
| **Cable (`adb`)** | Owner's laptop: `adb install -r castros-test-<version>.apk` (USB debugging enabled temporarily, then disabled) | Device without internet, or browser blocked |
| **Local copy** | APK on a USB-C pen drive / OTG → open with the Files app | No internet and no laptop |

The app never asks for `REQUEST_INSTALL_PACKAGES`: updates are downloaded and installed by the browser, with the user confirming.

## Release pipeline

```mermaid
sequenceDiagram
  autonumber
  actor O as Owner
  participant GH as GitHub (castros-test)
  participant CI as release.yml
  participant H as castros-check prod
  participant HUB as castros-hub publish-catalog
  O->>GH: Tag vX.Y.Z
  GH->>CI: release.yml
  CI->>H: GET /catalog/catalog-latest.json (embed as baseline)
  CI->>CI: Validate baseline (schema, invariants, checksum)
  CI->>CI: flutter build apk --release (signed with the keystore from Secrets)
  CI->>CI: Manifest permission check · forbidden-deps check · SHA-256
  CI->>GH: GitHub Release: castros-test-X.Y.Z.apk + SHA-256 + notes
  Note over HUB: next hourly run (or manual dispatch)
  HUB->>GH: Download the latest release APK
  HUB->>H: Deploy /downloads/castros-test.apk + version.json {apkVersion, apkUrl, apkSha256, latestCatalog}
```

- **Signing**: one release keystore, stored as GitHub Secrets (`ANDROID_KEYSTORE_B64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) and in an offline encrypted backup. Losing it would block updates over existing installs (RB-07 in the Hub runbooks).
- **Version code** = `major × 10000 + minor × 100 + patch`.
- **Universal APK** (all ABIs) to keep sideloading simple; target ≤ 40 MB (RF-TEST-68).
- **Minimum Android**: the lowest version supported by the stable Flutter release at R3 (RNF-27), fixed in an ADR in this repo at R3.

## Update check in the app

```mermaid
flowchart TD
  A([Cold start]) --> B{"Network? GET /version.json<br/>timeout 3 s, non-blocking"}
  B -- no / error --> Z([Continue silently])
  B -- ok --> C{"apkVersion > installed?"}
  C -- no --> D{"latestCatalog > catalog in use?"}
  C -- yes --> E["Banner: Há uma versão nova (X.Y.Z)<br/>Descarregar → opens apkUrl in the browser"]
  E --> D
  D -- yes --> F["Download catalog-latest.json in background<br/>validate → cache for the next session"]
  D -- no --> Z
  F --> Z
```

- `apkSha256` is shown in "Sobre" next to the installed version, so the owner can compare with the GitHub Release when in doubt.
- A catalog that contains a test this APK does not know still works: that test becomes Não aplicável with "Atualize a app" (RF-TEST-05).

## Environments

| Flavor | Catalog host | App name | Use |
|---|---|---|---|
| `dev` | `https://castros-check-dev.web.app` | "Castro's Test DEV" (different application ID suffix `.dev`) | Development, emulators, draft testing of new runners |
| `prod` | `https://castros-check.web.app` | "Castro's Test" | Clients' devices |

Configuration comes from `--dart-define-from-file` ([`dart-defines.example.json`](../../dart-defines.example.json)). There are no secrets in the app: the only values are public URLs.
