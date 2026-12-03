# Documentation — Castro's Test

| # | Document | Language | Content |
|---|---|---|---|
| 01 | [Requirements](01-requirements.md) | PT | 27 user stories (`US-TEST`), 72 functional requirements (`RF-TEST`): APK, `/check` and the Hub Test module (incl. its daily dashboard) |
| 02 | [Gherkin](02-gherkin.md) | PT | Session, QR report and cancellation · permissions and availability · mandatory pairing · `/check` on an iPhone |
| 03 | [Traceability](03-traceability.md) | PT | `US → RF → test case`, bench matrix of real devices, RNF coverage |
| 04 | [Domain rules](04-domain/) | EN | [Catalog, profiles & modes](04-domain/catalog-and-profiles.md) · [Session engine](04-domain/session-engine.md) · [Test runners](04-domain/test-runners.md) · [Report, QR & pairing](04-domain/report-and-qr.md) · [`/check` web](04-domain/check-web.md) · [Privacy & cleanup](04-domain/privacy-and-cleanup.md) · [Distribution & updates](04-domain/distribution-and-updates.md) |
| 05 | [App architecture](05-architecture.md) | EN | Layers, packages, platform channels, repo structure, testing and CI |
| 06 | [Screens](06-screens.md) | EN | APK, `/check` and Hub Test module |
| 07 | [Seed data](07-seed-data.md) | EN | Labels, thresholds, fixed texts (privacy text), fixtures |

## Related documents in castros-hub

| Topic | Link |
|---|---|
| C4 L3 — components of Castro's Test and `/check` | [c4-components-test.md](https://github.com/castros-labs/castros-hub/blob/main/docs/02-architecture/c4-components-test.md) |
| Offline QR flow and import validation | [seq-diagnostic-qr.md](https://github.com/castros-labs/castros-hub/blob/main/docs/04-flows/seq-diagnostic-qr.md) |
| Catalog publication pipeline | [seq-catalog-publish.md](https://github.com/castros-labs/castros-hub/blob/main/docs/04-flows/seq-catalog-publish.md) |
| Why QR is the only channel out | [ADR-0005](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0005-offline-qr-diagnostics-transport.md) |
| iOS through `/check` | [ADR-0007](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0007-ios-via-pwa.md) |
| Contracts (catalog, QR payload, CT1 envelope) | [contracts/](https://github.com/castros-labs/castros-hub/tree/main/contracts) |
| Import into the WO, pre/post comparison | [castros-tech diagnostics](https://github.com/castros-labs/castros-tech/blob/main/docs/04-domain/diagnostics.md) |

## Shared test vectors (`castros-hub/contracts/test-vectors/`)

| File | Rule |
|---|---|
| `test-session.json` | Plans by profile and mode, mandatory pairing, availability → Não aplicável, re-runs, finishing early, cancellation with reason, report building, note cleaning, verdict. The first session reproduces the `qr-codec.json` payload |
| `qr-codec.json` | CT1 encoding/decoding (shared with Castro's Tech and the Hub) |
| `examples/test-catalog.example.json` | Seed catalog v1: 35 tests, 9 profiles (embedded in the APK) |

The figures in these docs come from the reference implementation that produced the vectors.

## Future ideas

Not scheduled (no deadlines). To explore later, within the 0 € constraint and the "nothing leaves the device" rule:

| Idea | Notes |
|---|---|
| Post-MVP tests (R6) | GPS satellites, SIM detection, magnetometer, barometer (new runners + a catalog version) |
| Storage health | Read/write speed test in the app's temp dir (no access to user files) |
| Display uniformity helper | Guided photo-free check with on-screen reference patterns |
| Assisted notes | On-device suggestions for failure notes from a fixed list (no network, no AI service) |
