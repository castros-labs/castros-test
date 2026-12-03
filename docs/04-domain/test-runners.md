# Test runners

> Requirements: RF-TEST-16…21, 26…37, 52, 54…56 · Catalog seed v1 · Kinds: **A** automatic (the runner decides), **S** semi-automatic (the runner measures, the owner confirms), **M** manual (the owner decides).

Every runner declares its availability before the session and requests its permission just in time ([session-engine.md](session-engine.md)). Nothing a runner touches leaves the device, except the result, an optional number (`value`) and, for `BAT_INFO`, the battery block.

## Android (APK) — 25 tests

| # | Code | Test | Kind | How it runs | Passes when | `value` | Não aplicável when | Permission | Default |
|---|---|---|---|---|---|---|---|---|---|
| 0 | `DSP_COLOR` | Cores sólidas e píxeis mortos | S | Full-screen red, green, blue, white, black (immersive, tap to advance) | Owner confirms no dead pixels, tint or bleeding | — | — | — | 25 s |
| 1 | `DSP_TOUCH` | Grelha de toque | A | 12 × 20 grid painted with a finger (`gridCols`, `gridRows`) | Every cell painted before `timeoutSec` (60 s) | Cells left | — | — | 45 s |
| 2 | `DSP_MTOUCH` | Multitoque | A | Shows a dot per pointer | ≥ `minPointers` (5) at the same time | Max pointers | — | — | 10 s |
| 3 | `DSP_BURNIN` | Cinzentos (burn-in OLED) | M | 20% and 50% grey full screen | Owner sees no ghost image | — | — | — | 15 s |
| 4 | `DSP_BRIGHT` | Brilho | M | Ramps app brightness 0 → 100% | Owner sees a smooth change, no flicker | — | — | — | 15 s |
| 5 | `AUD_SPK` | Altifalante inferior | S | 1 kHz tone + short melody on the loudspeaker | Owner confirms clear sound | — | — | — | 10 s |
| 6 | `AUD_EAR` | Auricular superior | S | Same tone routed to the earpiece (communication mode, speaker off) | Owner confirms sound at the ear | — | No earpiece route (most tablets) | — | 10 s |
| 7 | `AUD_MIC` | Microfone (gravar e reproduzir) | S | Records `recordSec` (4 s) with a live level meter, plays it back, deletes it | Peak above threshold **and** owner confirms playback | Peak dBFS (rounded) | — | Microfone | 15 s |
| 8 | `AUD_JACK` | Deteção de jack | A | "Ligue uns auriculares com fio" → listens for a wired headset device | Wired headset detected | — | No 3,5 mm jack declared by the audio device list / hardware features | — | 15 s |
| 9 | `CAM_REAR` | Câmara traseira | S | Live preview; switches between the rear lenses the system exposes | Owner confirms a sharp image on each lens | Lenses shown | No rear camera | Câmara | 15 s |
| 10 | `CAM_FRONT` | Câmara frontal | S | Live preview | Owner confirms | — | No front camera | Câmara | 10 s |
| 11 | `CAM_FLASH` | Flash / lanterna | S | Torch on/off 3 times | Owner confirms | — | No flash unit | Câmara | 10 s |
| 12 | `CAM_FOCUS` | Autofoco | M | Tap to focus near (≈ 10 cm) and far | Owner confirms both | — | Fixed-focus camera | Câmara | 15 s |
| 13 | `SNS_ACCEL` | Acelerómetro | A | "Rode o equipamento" | All 3 axes vary above the threshold | — | No sensor | — | 10 s |
| 14 | `SNS_GYRO` | Giroscópio | A | Same | All 3 axes vary above the threshold | — | No sensor | — | 10 s |
| 15 | `SNS_PROX` | Proximidade | A | "Tape a parte de cima do ecrã" | near → far → near detected | — | No sensor | — | 10 s |
| 16 | `SNS_LIGHT` | Luz ambiente | A | "Tape e destape o sensor" | ≥ 50% change between covered and uncovered | Max lux | No sensor | — | 10 s |
| 17 | `HW_VIBRA` | Vibração | S | 3 pulses | Owner confirms | — | No vibrator | — | 8 s |
| 18 | `HW_VOLKEYS` | Botões de volume | A | Intercepts key events while the test is open (volume unchanged) | Volume + and volume − both seen | — | — | — | 8 s |
| 19 | `HW_CHARGE` | Porta de carga | A | "Ligue o carregador" | Plugged state (USB, AC or wireless) seen | Current mA when exposed | — | — | 15 s |
| 20 | `HW_NFC` | NFC (tag de bancada) | A | Reader mode; "Aproxime a tag" | Any tag read before `timeoutSec` (20 s) | — | No NFC hardware | — | 20 s |
| 21 | `HW_WIFI` | Wi-Fi (scan) | A | Starts a scan | ≥ 1 network found before `timeoutSec` (15 s) | Networks found | No Wi-Fi | Dispositivos próximos (13+) / Localização (≤ 12) | 15 s |
| 22 | `HW_BT` | Bluetooth (scan) | A | BLE scan | ≥ 1 device found before `timeoutSec` (15 s) | Devices found | No Bluetooth | Dispositivos próximos (12+) / Localização (≤ 11) | 15 s |
| 23 | `HW_BIO` | Biometria | S | System biometric prompt; with nothing enrolled, asks "Ignorar" or "Configurar" | Authentication succeeds | — | No biometric hardware | — (system prompt) | 15 s |
| 24 | `BAT_INFO` | Bateria | A | Reads the sticky battery broadcast and `BatteryManager` | Health "good" and temperature < 45 °C | — | — | — | 5 s |

Default durations add up to 351 s for `PHONE` Completo and 201 s for `PHONE` Rápido (estimate on the Home screen).

### Details that avoid false negatives

| Runner | Rule |
|---|---|
| Timeouts (`DSP_TOUCH`, `HW_NFC`, `HW_WIFI`, `HW_BT`) | Never fail on their own: "Repetir · Falhou · Ignorar" (RF-TEST-18) |
| `HW_WIFI`, `HW_BT` with the radio or location off | "Ligar" opens the system setting; the test resumes when the app returns to the foreground |
| `HW_WIFI`, `HW_BT` privacy | Only the **count** is kept. SSIDs, BSSIDs, device names and MAC addresses are discarded inside the runner |
| `HW_NFC` | The tag UID is never read into app state; the runner only receives "tag discovered" |
| `HW_BIO` with no biometric enrolled | Asks **"Ignorar"** (Ignorado, label "Não configurada") or **"Configurar"**: opens the system enrolment screen (`ACTION_BIOMETRIC_ENROLL` on Android 11+, security settings before that). The client can give the unlock code (kept on the device record and revealed in Castro's Tech, [device-passcode](https://github.com/castros-labs/castros-tech/blob/main/docs/04-domain/device-passcode.md)) so the owner enrols a test fingerprint or face; when the app returns to the foreground it checks again and runs the prompt. The app never sees the code or any biometric data. "Terminar" then reminds the owner to remove the test enrolment |
| `AUD_EAR` | Restores the audio mode and the previous volume when the test ends or is cancelled |
| `HW_VOLKEYS` | Key events are consumed only while the test screen is visible |
| `BAT_INFO` health ≠ good or temperature ≥ 45 °C | `Falhou` with a suggested note ("Sobreaquecimento", "Bateria degradada"), editable |
| Camera tests | Preview only: no capture use case is bound, so no image can be saved |

### Battery block (`b` in the QR)

| Field | Source | Notes |
|---|---|---|
| `l` level % | `EXTRA_LEVEL / EXTRA_SCALE` | Always |
| `mv` voltage | `EXTRA_VOLTAGE` | mV |
| `tc` temperature | `EXTRA_TEMPERATURE` | Tenths of °C |
| `h` health | `EXTRA_HEALTH` | 1 unknown … 7 cold |
| `cy` cycles | `EXTRA_CYCLE_COUNT` (Android 14+, some vendors) | `null` when not exposed |
| `cs` charging status | `EXTRA_STATUS` | 1 unknown … 5 full |

## `/check` web runners

| Code | Test | Kind | Web API | Passes when | `value` | Não aplicável when |
|---|---|---|---|---|---|---|
| `DSP_COLOR` | Cores sólidas | S | Fullscreen API + Canvas | Owner confirms | — | — |
| `DSP_TOUCH` | Grelha de toque | A | Pointer Events on a Canvas grid | All cells painted | Cells left | No touch (laptop) |
| `DSP_MTOUCH` | Multitoque | A | Pointer Events (`pointerId` count) | ≥ 5 pointers (if the browser reports fewer `maxTouchPoints`, the owner decides) | Max pointers | — |
| `DSP_BURNIN` | Cinzentos | M | Canvas | Owner confirms | — | — |
| `AUD_SPK` | Altifalante | S | Web Audio oscillator | Owner confirms | — | — |
| `AUD_STEREO` | Colunas esquerda / direita | S | Web Audio `StereoPannerNode` (−1, +1) | Owner confirms both sides | — | — |
| `AUD_MIC` | Microfone | S | `getUserMedia({audio})` + `AnalyserNode` + playback | Peak above threshold and owner confirms | Peak dBFS | No input device |
| `CAM_REAR`, `CAM_FRONT` | Câmaras / webcam | S | `getUserMedia({video: {facingMode}})` preview | Owner confirms | — | No matching camera |
| `SNS_ACCEL`, `SNS_GYRO` | Acelerómetro, giroscópio | A | `DeviceMotionEvent` (iOS: `requestPermission()` from a button tap) | 3 axes vary | — | No events within 3 s of permission |
| `LOC_GEO` | Localização | A | `navigator.geolocation.getCurrentPosition` | A position is returned before `timeoutSec` (30 s) | Accuracy in m (rounded) | API missing |
| `LAP_KEYS` | Teclado (layout PT) | A | `KeyboardEvent.code` on a drawn PT-PT layout | Every key of the layout seen | Keys left | — |
| `LAP_TOUCHPAD` | Touchpad e cliques | S | Pointer + wheel events: left click, right click, two-finger scroll, drag | All four gestures seen and owner confirms | — | — |
| `LAP_BATTERY` | Bateria (Chromium) | A | `navigator.getBattery()` | Level and charging state readable | Level % | Browser without the Battery API (Safari, Firefox) |
| `LAP_PORTS` | Portas | M | Checklist from the catalog `steps` | Owner marks each port | — | — |

The coordinates returned by the geolocation API are read only to confirm a fix and are discarded immediately (RF-TEST-54).

## Tech checklists (platform `tech`)

`CHK_CONSOLE`, `CHK_DESKTOP`, `CHK_WATCH` and `CHK_OTHER` are **not** run by Castro's Test: they are manual checklists inside Castro's Tech for devices that cannot install the app ([castros-tech diagnostics](https://github.com/castros-labs/castros-tech/blob/main/docs/04-domain/diagnostics.md)).

## Post-MVP tests (R6)

GPS satellites, SIM detection, magnetometer and barometer. They need a new app version (runners) **and** a catalog version that adds them; older APKs show them as Não aplicável with "Atualize a app".
