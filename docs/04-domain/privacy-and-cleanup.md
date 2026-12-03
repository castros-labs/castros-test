# Privacy and cleanup

> Requirements: RF-TEST-06, 07, 47…50, 58 · Global: RNF-18, RNF-29, threat T10 in [castros-hub security](https://github.com/castros-labs/castros-hub/blob/main/docs/05-security.md).

Castro's Test runs on **devices that belong to clients**. The rule is simple: the app reads only what a test needs, keeps it on the device for the shortest time possible, and the only thing that leaves is the QR the owner scans.

## What the app reads, keeps and sends

| Data | Read | Kept | Leaves the device |
|---|---|---|---|
| Manufacturer, model, Android version | Yes | Session only | Yes, in the QR (`d`) |
| Test results, measured numbers, short notes | Yes | Session only (+ resume file ≤ 2 h) | Yes, in the QR |
| Battery level, voltage, temperature, health, cycles | Yes | Session only | Yes, in the QR (`b`) |
| Pairing token | Yes (scanned or typed) | Memory only | Yes, in the QR (`pt`) |
| Cancellation reason and text | Yes (owner) | Session only | Yes, in the cancellation QR (`x`) |
| Microphone recording | Yes | Temp file, deleted at the end of the test | **No** |
| Camera image | Preview only | Never | **No** |
| Wi-Fi / Bluetooth scan results | Count only | Session only | Count only |
| NFC tag | "Discovered" event only | Never | **No** |
| Biometrics, unlock code | System prompt result (success/failure) only; enrolment, if needed, happens in the system settings | Never | **No** |
| IMEI, serial number, Android ID, accounts, contacts, photos, files, SSIDs, MAC addresses, location | **Never** | — | — |

## Android permissions (manifest)

| Permission | Why | When requested |
|---|---|---|
| `INTERNET` | Optional download of `version.json` and `catalog-*.json` | Normal permission (no prompt) |
| `CAMERA` | Camera previews, flash, pairing scan | Before the first camera test or pairing |
| `RECORD_AUDIO` | Microphone test | Before `AUD_MIC` |
| `NFC` | NFC test | Normal permission |
| `VIBRATE` | Vibration test | Normal permission |
| `USE_BIOMETRIC` | Biometric test | Normal permission (system prompt) |
| `NEARBY_WIFI_DEVICES` (`neverForLocation`, 13+) / `ACCESS_FINE_LOCATION` (≤ 12, `maxSdkVersion 32`) | Wi-Fi scan | Before `HW_WIFI` |
| `BLUETOOTH_SCAN` (`neverForLocation`, 12+) / `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION` (≤ 11, `maxSdkVersion 30`) | Bluetooth scan | Before `HW_BT` |
| `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE` | Start a Wi-Fi scan | Normal permissions |
| `REQUEST_DELETE_PACKAGES` | "Desinstalar" shortcut (`ACTION_DELETE`) | Normal permission; the system always asks the user |

**Never declared:** `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `GET_ACCOUNTS`, `READ_CONTACTS`, `READ_MEDIA_*`, `READ/WRITE_EXTERNAL_STORAGE`, `ACCESS_BACKGROUND_LOCATION`, `POST_NOTIFICATIONS`, `REQUEST_INSTALL_PACKAGES`. A CI step parses the merged release manifest and fails on any permission outside the allowed list.

## Forbidden dependencies (CI check)

The build fails if `pubspec.lock` contains any of: `firebase_*`, `cloud_firestore`, `google_mobile_ads`, `sentry*`, `amplitude*`, `mixpanel*`, `posthog*`, `appsflyer*`, `adjust_sdk`, `facebook_*`, `datadog*`, `newrelic*`, `bugsnag*`, `instabug*`. Network calls go through one `CatalogClient` limited to the `castros-check` host (dev and prod), checked by a unit test and by a lint rule that forbids other `http`/`dio` clients.

## Cleanup at the end

```mermaid
flowchart TD
  A([QR screen → Terminar]) --> B["Delete the app temp dir<br/>(recordings left by a crash, session.json)"]
  B --> C["Clear memory: results, notes, pairing token"]
  C --> D["Restore brightness and audio mode"]
  D --> R{"Biometric enrolled<br/>for the test?"}
  R -- yes --> R1["Reminder: remove it<br/>(shortcut to security settings)"] --> E
  R -- no --> E{"Desinstalar agora?"}
  E -- yes --> F["ACTION_DELETE intent<br/>Android asks the client/owner to confirm"]
  E -- no --> G([Home, ready for a new session])
```

- The app also clears its temp dir on every cold start older than 2 hours, so nothing survives a forgotten session.
- Android Auto Backup is **disabled** (`android:allowBackup="false"`, `dataExtractionRules` excluding everything), so nothing is copied to the client's Google account.

## "Privacidade" screen (for the client)

Five short lines in PT-PT, reachable from Home ([07-seed-data.md](../07-seed-data.md#privacy-text)). The owner can show it when the client asks what the app does.
