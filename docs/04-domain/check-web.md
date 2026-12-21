# `/check` — the web version for iPhone, iPad and laptops

> Requirements: RF-TEST-51…58, 64 · Gherkin: WEB-01…05 · Code: `castros-hub/src/check` (React + Vite + TypeScript, built by the `publish-catalog` workflow) · Served at `https://castros-check.web.app/check` · Decision: [ADR-0007](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0007-ios-via-pwa.md).

## Why a web version

Castro's Test is an Android APK. iPhones and iPads cannot install it without a paid Apple program, and installing software on a client's laptop is intrusive. `/check` runs the same session model in the browser and produces the **same CT1 QR**, so the Tech imports it exactly like an APK report.

## Same concepts, different runtime

| Concern | APK | `/check` |
|---|---|---|
| Catalog | Embedded baseline + cache | `catalog-latest.json`, cached by the service worker on the first visit |
| Platforms | `android` | `webMobile`, `webLaptop` |
| Session engine | Dart | TypeScript port, same vectors (`test-session.json`) |
| Runners | Flutter plugins + platform channels | Web APIs ([test-runners.md](test-runners.md#check-web-runners)) |
| QR | CT1 codec from `castros_contracts` (`dart:io` deflate + Base45 + CRC-32), `qr_flutter` | `fflate` + Base45 + CRC-32, `qrcode` (SVG) |
| Pairing (mandatory) | Camera scan (`mobile_scanner`) or typed code | Camera/webcam scan (`BarcodeDetector` where available, otherwise a small JS decoder) or typed code |
| Cancellation | Reason + cancellation QR | Same |
| Cleanup | Deletes temp files, offers uninstall | Nothing persisted except the service worker cache and the theme preference; recordings live in memory only |

## Platform detection

```mermaid
flowchart TD
  A([Open /check]) --> B{"pointer: fine and<br/>no touch points?"}
  B -- yes --> L["webLaptop → Portátil"]
  B -- no --> C{"iPad, or smallest side ≥ 600 CSS px?"}
  C -- yes --> T["webMobile → Tablet (web)"]
  C -- no --> P["webMobile → Telemóvel (web)"]
  L & T & P --> S["Suggested profile · one tap to change"]
```

## Browser specifics

| Topic | Behaviour |
|---|---|
| iOS motion sensors | `DeviceMotionEvent.requestPermission()` must come from a user gesture: the test shows "Permitir sensores de movimento" first (WEB-02) |
| iOS camera and microphone | `getUserMedia` on HTTPS; the browser asks each time per session; refusal → Ignorado "Sem permissão" |
| Fullscreen | Fullscreen API where supported; on iPhone Safari (no element fullscreen) the colour tests ask to hide the toolbars by scrolling and use a fixed full-viewport canvas |
| Vibration, NFC, Bluetooth, battery on iOS | Not available on the web → not in the web profiles (ADR-0007) |
| Battery on laptops | Battery Status API only in Chromium browsers; otherwise `LAP_BATTERY` = Não aplicável (WEB-05) |
| Keyboard layout | Drawn PT-PT layout; keys matched by `KeyboardEvent.code`, so the test works whatever layout the OS uses |
| Supported browsers | Safari iOS 16.4+, last two versions of Chrome, Edge and Firefox (RNF-28) |

## Offline and installation

- The **service worker** precaches the app shell and the latest catalog on the first online visit (cache-first for the shell, network-first with a 3 s timeout for `catalog-latest.json`).
- Without a network after that, a full session and the QR work (WEB-04).
- "Adicionar ao ecrã principal" is offered but optional: the client does not need to keep anything.

## Security headers (castros-check site)

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'self'; img-src 'self' data: blob:; media-src 'self' blob:; connect-src 'self'; script-src 'self'; style-src 'self'; frame-ancestors 'none'` |
| `Permissions-Policy` | `camera=(self), microphone=(self), geolocation=(self), accelerometer=(self), gyroscope=(self)` and everything else `()` |
| `Referrer-Policy` | `no-referrer` |
| Cookies | None |

The draft preview (`?draft=1`) only accepts a `postMessage` whose origin is `https://castros-hub.web.app` (or the dev Hub origin) and that arrives within 10 s of opening; anything else is ignored (RF-TEST-64).

## Accessibility

WCAG 2.1 AA (RNF-20): every verdict button has text and an icon, focus is visible, the keyboard test can be cancelled with `Esc` twice, and the colour tests show their instructions before going full screen. `@axe-core/playwright` runs on the Home, a test screen, the summary and the QR screen.
