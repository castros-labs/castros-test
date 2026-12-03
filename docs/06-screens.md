# Screens — APK, `/check` and Hub Test module

> UI in PT-PT, system light/dark theme. Test accent colour: **amber** (Hub module switcher; Finance is emerald, Tech is blue). Large verdict buttons (≥ 64 dp) with icon + text.

## APK navigation

```mermaid
flowchart TB
  START([Abrir app]) --> RES{"Sessão por terminar<br/>(≤ 2 h)?"}
  RES -- sim --> RESUME["Sessão por terminar<br/>Retomar · Cancelar sessão"]
  RES -- não --> HOME
  RESUME --> HOME
  HOME["Início<br/>1. Emparelhar (obrigatório) · 2. perfil e modo<br/>n.º de testes · duração · Privacidade · Sobre"]
  HOME -->|Livre| PICK["Escolher testes<br/>Selecionar obrigatórios · Limpar"]
  HOME -->|Começar, se emparelhado| TEST
  PICK --> TEST["Teste n/N<br/>instrução · runner · Passou / Falhou · Repetir · Ignorar · Anterior"]
  TEST -->|permissão| PERM["Explicação → pedido do Android"]
  PERM --> TEST
  TEST -->|último| SUM["Resumo<br/>veredicto · falhas + notas · N.A. · ignorados · bateria"]
  TEST -->|Terminar agora| SUM
  SUM -->|tocar num teste| TEST
  SUM --> QR["QR<br/>Parte 1/2 · brilho máximo"]
  TEST -->|Cancelar sessão| CAN["Motivo do cancelamento<br/>lista + texto ≤ 60"]
  SUM -->|Cancelar sessão| CAN
  CAN --> QR
  HOME --> PAIR["Emparelhar<br/>ler QR · Introduzir código"]
  SUM --> PAIR
  PAIR --> HOME
  QR -->|Terminar| CLEAN["Limpeza → Desinstalar?"]
  CLEAN --> HOME
```

## Screen inventory (APK)

| Screen | Main content | Requirements |
|---|---|---|
| Sessão por terminar | Profile, mode, progress "10/25", time since it stopped; Retomar (pairs again) / Cancelar sessão (reason prefilled "A app fechou ou bloqueou") | RF-TEST-24, 69 |
| Início | Step 1 **Emparelhar com a WO** (scan or "Introduzir código"; chip "Emparelhado ✓" with Remover); step 2 suggested profile (chips) and mode (Rápido · Completo · Livre), "14 testes · ~3 min"; Começar disabled until paired; update banner; links Privacidade and Sobre | RF-TEST-03, 04, 11…13, 44, 45 |
| Escolher testes (Livre) | Checklist of the profile items with required badges; Selecionar obrigatórios, Limpar; Começar disabled with 0 selected | RF-TEST-14, 25 |
| Teste | Header "7/25 · Câmara traseira", instruction, runner area, verdict buttons (S/M) or auto-advance (A), Repetir, Ignorar, Anterior; menu: Terminar agora, Cancelar sessão | RF-TEST-15…23, 26…37, 69 |
| Cancelar sessão | Reason list (5 options), text field with 60-char counter (required for "Outro"), Confirmar → cancellation QR | RF-TEST-69, 70 |
| Biometria por configurar | "Este equipamento não tem biometria registada" · Ignorar · Configurar (opens the system enrolment) | RF-TEST-37 |
| Introduzir código | 12-character field (groups of 4), paste allowed, validation as you type | RF-TEST-44 |
| Explicação de permissão | Why the permission is needed and what is never stored; Continuar → system prompt; Agora não → Ignorado | RF-TEST-19 |
| Serviço desligado | "O Bluetooth está desligado" · Ligar · Ignorar | RF-TEST-21 |
| Timeout | "Não foi detetada nenhuma tag em 20 s" · Repetir · Falhou · Ignorar | RF-TEST-18 |
| Resumo | Verdict banner (or "Sessão cancelada · motivo"), counts, failed tests (required first) with note fields, collapsed N.A./Ignorado/Passou, device and battery cards, catalog version, duration; Repetir on any test; Emparelhar; Gerar QR | RF-TEST-38, 39, 45 |
| QR | Code(s), carousel with dots, summary strip, Voltar, Emparelhar, Terminar | RF-TEST-41…43 |
| Limpeza | "Ficheiros temporários apagados" · reminder to remove a test biometric enrolment (when used) · Desinstalar · Nova sessão | RF-TEST-06, 07 |
| Privacidade | The five-line text for the client | RF-TEST-50 |
| Sobre | App version, APK SHA-256 (from `version.json` when known), catalog version in use, licences | RF-TEST-04, 09 |

### Runner UI patterns

| Pattern | Used by | Layout |
|---|---|---|
| Full-screen stimulus | `DSP_COLOR`, `DSP_BURNIN`, `DSP_BRIGHT` | Immersive, tap to advance, verdict sheet at the end |
| Interactive canvas | `DSP_TOUCH`, `DSP_MTOUCH` | Grid / pointer dots, remaining count, auto-pass |
| Live meter | `AUD_MIC`, `SNS_*`, `HW_CHARGE` | Big gauge or 3-axis bars, threshold line, auto-pass (A) or confirm (S) |
| Waiting for an action | `AUD_JACK`, `HW_NFC`, `HW_VOLKEYS`, `HW_WIFI`, `HW_BT` | Illustration + countdown ring, auto-pass on detection |
| Preview | `CAM_*` | Camera preview, lens switcher, verdict buttons |
| Information card | `BAT_INFO` | Values with OK/attention colour, auto verdict, editable suggested note |
| System prompt | `HW_BIO` | Explanation → system biometric sheet |

## `/check` (web)

Same flow as the APK, adapted to the browser:

| Screen | Differences from the APK |
|---|---|
| Início | Pairing first (webcam/camera scan or typed code), then profiles `Telemóvel (web)`, `Tablet (web)`, `Portátil`; "Funciona offline depois desta visita" note after the service worker is ready |
| Teste | iOS motion permission button; laptop tests use the keyboard and touchpad; `Esc` twice cancels the keyboard test |
| Resumo, QR | Identical; QR rendered as SVG |
| Limpeza | "Nada ficou guardado neste equipamento" (no uninstall step) |

## Hub — Test module

| Page | Content | Requirements |
|---|---|---|
| Hoje (painel) | Atenção (open test sessions > 24 h, draft with unpublished changes), sessions this month (imported / cancelled + reasons), top 5 failing tests (90 days, by category), catalog and APK versions | RF-TEST-71 |
| Testes | Table (code, name, kind, platforms, used in profiles, status), filters, "Novo teste", edit drawer with params and checklist steps | RF-TEST-59, 61 |
| Perfis | Cards per platform, drag-and-drop order, "obrigatório" toggles, counts per mode and estimated duration | RF-TEST-60 |
| Publicar | Live validation, diff against the latest version, new checksum, "Publicar versão" and "Publicar agora" (opens the workflow page) | RF-TEST-62, RF-HUB-23…25 |
| Versões | History with date, tests, checksum, "Ver JSON", "Descarregar", "Testar no /check" (for the draft) | RF-TEST-63, 64 |
| Instalar | QR to `castros-check.web.app/apk` and to `/check`, latest APK version and SHA-256 | RF-TEST-01 |

Keyboard shortcuts in the module: `N` new test, `P` publish preview, `G T` tests, `G P` profiles.
