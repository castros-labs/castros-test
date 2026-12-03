# Catalog, profiles and modes

> Requirements: RF-TEST-08…14, 59…64 · Contract: [`test-catalog.schema.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/test-catalog.schema.json) · Seed v1: [`test-catalog.example.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/examples/test-catalog.example.json) · Publication: [castros-hub seq-catalog-publish](https://github.com/castros-labs/castros-hub/blob/main/docs/04-flows/seq-catalog-publish.md).

## One catalog, four consumers

The catalog is the **single source** of what can be tested. It is edited in the Hub and published as immutable versions.

| Consumer | Reads | Uses |
|---|---|---|
| Castro's Test (APK) | Embedded baseline + cached `catalog-latest.json` | Profiles and tests with platform `android` |
| `/check` | `catalog-latest.json` (service worker cache) | Profiles and tests with platform `webMobile` / `webLaptop` |
| Castro's Tech and Hub (import) | `testCatalog/published/versions/{cv}` | Resolve `index → code, name, kind` of a QR report |
| Castro's Tech (checklists) | Same | Profiles and tests with platform `tech` (consoles, desktops, smartwatches, others) |

## Seed catalog v1

35 tests (25 Android, 6 web-only, 4 Tech checklists) and 9 profiles.

| Profile | Platform | Category | Items | Required (Rápido) |
|---|---|---|---|---|
| `PHONE` Telemóvel | android | phone | 25 | 14 |
| `TABLET` Tablet | android | tablet | 22 | 11 |
| `PHONE_WEB` Telemóvel (web) | webMobile | phone | 11 | 6 |
| `TABLET_WEB` Tablet (web) | webMobile | tablet | 9 | 3 |
| `LAPTOP_WEB` Portátil | webLaptop | laptop | 8 | 3 |
| `CONSOLE`, `DESKTOP`, `SMARTWATCH`, `OTHER` | tech | console, desktop, smartwatch, other | 1 checklist each | 1 |

## Where the app gets the catalog

```mermaid
flowchart TD
  A([App start]) --> B["Load embedded baseline<br/>(assets/catalog/catalog-baseline.json)"]
  B --> C{"Cached catalog newer<br/>than the baseline?"}
  C -- yes --> D[Use cached]
  C -- no --> E[Use baseline]
  D & E --> F{"Network? (non-blocking, 3 s)"}
  F -- no --> G([Ready])
  F -- yes --> H["GET /catalog/catalog-latest.json"]
  H --> I{"Valid schema, invariants and checksum<br/>and catalogVersion greater?"}
  I -- no --> G
  I -- yes --> J["Write to cache (atomic rename)<br/>applies from the NEXT session"]
  J --> G
```

- **Validation before caching**: JSON Schema, the invariants (`tests[i].index == i`, unique codes, profile items exist and support the profile platform) and `checksum = sha256(canonical {catalogVersion, tests, profiles})`. An invalid download is discarded.
- **One version per session**: the session snapshot is taken when "Começar" is pressed. A newer catalog downloaded meanwhile only applies to the next session (RF-TEST-10).
- **Baseline refresh**: every APK release embeds the latest published version at build time (`release.yml` downloads `catalog-latest.json` from the prod site).

## Permanent indexes

A QR report stores results by **index** to stay small. Indexes are resolved with the exact catalog version (`cv`), and they are also **permanent** across versions:

| Rule | Effect |
|---|---|
| A test gets its index at its **first publication**: the next free position | New tests are appended |
| A published test's index and code never change | `BAT_INFO` is 24 in every version |
| Retiring a test (`enabled = false`) keeps it in every new snapshot, outside all profiles | Positions never shift; old QR reports stay readable |
| Maximum 128 entries (schema and QR index limit) | Retired tests count; reuse is not allowed |

The Tech stores both `index` and `code` with each result, so reports stay readable even if a test is renamed later.

## Modes

| Mode | Code (`m`) | Plan | Typical use |
|---|---|---|---|
| **Rápido** | `q` | Required items of the profile, in profile order | Intake check at the counter |
| **Completo** | `c` | All items of the profile, in profile order | Full pre-repair diagnosis or a used-device check |
| **Livre** | `f` | Items the owner ticks (at least one), run in profile order | Confirming a replaced part after the repair |

Vectors (`test-session.json → plans`): `PHONE` Rápido 14 · Completo 25 · Livre with Bateria, Câmara traseira and Toque → Toque, Câmara traseira, Bateria · `TABLET` Rápido 11 · `PHONE_WEB` Rápido 6 · `LAPTOP_WEB` Completo 8. A profile on the wrong platform, a free pick outside the profile and an empty free selection are rejected.

## Profile suggestion

| Platform | Rule |
|---|---|
| Android | Screen diagonal from `DisplayMetrics` (physical size): ≥ 7" → `TABLET`, otherwise `PHONE` |
| `/check` | `webLaptop` when the primary pointer is fine (`pointer: fine`) and there is no touch, otherwise `webMobile`; ≥ 7" or iPad → `TABLET_WEB` |

The suggestion is always one tap away from being changed.

## Estimated duration

Sum, over the planned tests, of `params.typicalSec` when the catalog sets it, otherwise the runner's default duration ([test-runners.md](test-runners.md)); 20 s for anything else. The seed v1 sets none, so the defaults apply: `PHONE` Completo ≈ 6 min (351 s), Rápido ≈ 3,5 min (201 s). Shown as "~6 min".

## Hub — Test module (catalog editor)

| Area | Behaviour |
|---|---|
| Tests | Table with code, name, kind, platforms, profiles that use it, status (ativo / retirado / novo). Edit form with params as key/value pairs and checklist steps (≤ 30, ≤ 160 chars) |
| Profiles | One card per profile: drag to order, toggle "obrigatório", add only active tests available on the profile platform |
| Validation (live) | Schema, codes `^[A-Z0-9_]{3,16}$`, ≤ 128 tests, ≤ 64 items per profile, platform compatibility, code immutable once published |
| Pre-publication diff | Tests added / changed / retired, profiles changed, counts per profile and mode, new checksum |
| Publish | `RF-HUB-23` transaction (immutable `versions/{n}`) + audit entry; "Publicar agora" opens the `publish-catalog` workflow page (`RF-HUB-25`) |
| History | Versions with date, test count, checksum, "Ver JSON", "Descarregar" |
| Draft preview | "Testar no /check" opens `/check?draft=1` in a new window and sends the draft with `postMessage` (origin checked on both sides). Without that message the flag is ignored, so nobody else can load a draft. The APK never sees drafts |
