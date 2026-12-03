# Report, CT1 QR and pairing

> Requirements: RF-TEST-38…46, 69, 70 · Gherkin: SES-05, SES-13…15, PAR-01…05 · Contract: [`qr-payload.schema.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/qr-payload.schema.json) and the [CT1 envelope](https://github.com/castros-labs/castros-hub/blob/main/contracts/README.md#the-ct1-qr-envelope) · Vectors: `qr-codec.json`, `test-session.json` · Decision: [ADR-0005](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0005-offline-qr-diagnostics-transport.md).

## From results to QR

```mermaid
flowchart LR
  R["Session results<br/>(by test code)"] --> B["Report builder<br/>r sorted by catalog index<br/>n only for Falhou<br/>b from BAT_INFO"]
  B --> J["Canonical JSON<br/>schema key order, no spaces<br/>≤ 4096 bytes"]
  J --> Z["raw deflate<br/>level 9"]
  Z --> C["CRC-32<br/>of the deflated bytes"]
  Z --> E["Base45<br/>(QR alphanumeric set)"]
  E --> S["split ≤ 1200 chars<br/>≤ 4 parts"]
  C --> H
  S --> H["CT1:p/n:SID:CRC:chunk<br/>SID = 6 random [0-9A-Z]"]
  H --> Q["QR codes<br/>alphanumeric mode, ECC M"]
```

## Payload fields written by the app

| Key | Value in the APK | Value in `/check` |
|---|---|---|
| `v` | `1` | `1` |
| `cv` | Catalog version of the session snapshot | Same |
| `p` | `a` | `wm` or `wl` |
| `pf`, `m` | Profile code, mode (`q`, `c`, `f`) | Same |
| `d` | `Build.MANUFACTURER` (≤ 32), `Build.MODEL` (≤ 40), `"Android " + RELEASE` (≤ 24) | Best effort from UA Client Hints / UA: brand, "Telemóvel"/"Tablet"/"Portátil", OS + version |
| `t`, `du` | Start (UTC epoch s), duration (s) | Same |
| `ap` | App version (SemVer) | `/check` build version |
| `pt` | Pairing token (**required**: no session starts without it) | Same |
| `r` | `[index, status, value?]` | Same |
| `n` | `[index, note]` for Falhou with a note | Same |
| `b` | Battery block from `BAT_INFO` | Only when `LAP_BATTERY` ran on Chromium (`l` only) |
| `x` | Only on a cancelled session: `{rc, rt?}` | Same |

Never written: IMEI, serial number, Android ID, accounts, SSIDs, MAC addresses, coordinates, photos, recordings.

## Size limits

| Limit | Value | Why |
|---|---|---|
| Canonical JSON | ≤ 4096 bytes | The Tech/Hub decoder inflates with a 4096-byte cap (decompression-bomb guard) |
| Parts | ≤ 4 × 1200 chars | Envelope header allows `[1-4]/[1-4]`; 1200 chars keeps each code easy to scan |
| Notes | ≤ 40 code points each, ≤ 64 notes | Schema |

If the JSON is too large (only possible with very large future catalogs), the builder shortens the longest notes to 20 code points, then drops notes, and shows "Algumas notas foram encurtadas para caber no QR". Worst case measured: 128 results and 64 notes of 40 accented characters = 4319 bytes → 3039 bytes after shortening to 20.

**Measured (seed v1):** the reference report (25 results, 2 notes, battery) is 484 JSON bytes → 306 deflated bytes → **483 QR chars, one code**.

## Cross-stack agreement

- The **canonical JSON** must be byte-identical between Dart and TypeScript for the same results (`test-session.json` and `qr-codec.json`).
- Deflate output may differ between libraries, so it is **not** compared. What is guaranteed: every decoder accepts every encoder's output. CI runs the Python reference decoder (`contracts/tools/validate.py`) on envelopes produced by the Dart encoder and by the TS encoder.
- Base45 follows RFC 9285. The CRC is CRC-32/IEEE, printed as 8 uppercase hex digits.

## QR screen

| Item | Behaviour |
|---|---|
| Brightness | Set to maximum while the screen is open, restored afterwards |
| Screen | Kept awake |
| Size | Square, full usable width, quiet zone of 4 modules |
| Multi-part | Carousel "Parte 1/2", auto-advance every 3 s, swipe to move, dots indicator |
| Summary strip | "2 falharam · 1 ignorado · 1 não aplicável · Catálogo v1" above the code |
| Actions | "Voltar ao resumo", "Emparelhar" (rebuilds the QR), "Terminar" |

## Pairing (mandatory)

Every session belongs to a **test session opened in the WO** by Castro's Tech. A WO can have several (pre, post, re-tests), and each one ends in the WO history as **imported** or **cancelled with a reason** ([castros-tech diagnostics](https://github.com/castros-labs/castros-tech/blob/main/docs/04-domain/diagnostics.md#test-sessions)).

```mermaid
sequenceDiagram
  autonumber
  actor O as Owner
  participant TA as Castro's Tech
  participant CT as Castro's Test
  O->>TA: WO → "Nova sessão de teste" (or show the open one)
  TA-->>O: Full-screen QR "CTP1:k3J9xQ2mLp_A" + code "k3J9-xQ2m-Lp_A"
  O->>CT: Home → "Emparelhar" (scan) or "Introduzir código"
  CT->>CT: regex ^CTP1:([A-Za-z0-9_-]{12})$ (typed: dashes removed)
  alt match
    CT-->>O: "Emparelhado ✓" · Começar enabled (token in memory only)
  else other QR / wrong code
    CT-->>O: "Não é um QR de emparelhamento"
  end
  Note over CT: Report (completed or cancelled) always carries pt
  O->>TA: Import QR → token resolves the WO and the test session
```

- The token carries **no** WO number, name or phone: it is a random key that only means something inside the owner's Firestore.
- It lives in memory only: after a "Retomar" the app asks to pair again; the Tech keeps showing the same open session.
- **"Começar" stays disabled until the session is paired** (`error-not-paired` vector).
- **Typed code** for devices whose camera is broken: 12 characters, shown by the Tech in groups of four; dashes and spaces are ignored, letters are case-sensitive.

## Cancellation QR

| Reason (`rc`) | PT-PT label | `rt` |
|---|---|---|
| 1 | Cliente desistiu / levou o equipamento | Optional |
| 2 | Equipamento desligou ou ficou sem bateria | Optional |
| 3 | A app fechou ou bloqueou | Optional |
| 4 | Perfil, modo ou WO errado | Optional |
| 5 | Outro | **Required** |

- `rt` ≤ 60 code points, cleaned like notes. The report keeps the results recorded until the cancellation; planned tests without a result are Ignorado.
- Vector `phone-complete-cancelled-device-off`: 4 results, 21 Ignorado, `"x":{"rc":2,"rt":"Bateria a 1%, desligou-se"}`, one QR.
- The Tech logs it as "Cancelada (no teste)" with the reason. It is kept for history, never becomes the active diagnostic and never enters the pre/post comparison.
- If the app cannot produce the QR (it cannot be paired again after a crash), the owner cancels the open session in the Tech with a reason: the WO log stays complete either way.
