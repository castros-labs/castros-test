# Session engine

> Requirements: RF-TEST-15…25, 38, 39, 44, 69, 70 · Gherkin: SES-01…15, PER-01…08, PAR-01…05 · Vectors: [`test-session.json`](https://github.com/castros-labs/castros-hub/blob/main/contracts/test-vectors/test-session.json) (shared by the Dart app and the TypeScript `/check` port).

The engine is **pure domain code** (no Flutter, no browser APIs). Runners are injected behind one interface, so the same rules run in unit tests, in the APK and, ported to TypeScript, in `/check`.

## Result states

| State | Code in QR | Set by | Counts as an avaria? |
|---|---|---|---|
| **Passou** | `0` | Runner (A) or owner (S, M) | No |
| **Falhou** | `1` | Owner, or runner for A tests with a clear failure (e.g. battery health "dead") | **Yes** |
| **Ignorado** | `2` | Owner ("Ignorar"), permission refused, finished early | No |
| **Não aplicável** | `3` | Runner availability (`unavailable`) or no runner in this app version | No |

## Session state machine

```mermaid
stateDiagram-v2
  [*] --> Home
  Home --> Paired: Emparelhar (QR CTP1 or typed code)
  Paired --> Planning: Começar (profile + mode [+ picks])
  Planning --> Availability: plan built from the catalog snapshot
  Availability --> Running: unavailable → Não aplicável
  state Running {
    [*] --> Intro
    Intro --> Permission: runner needsPermission
    Intro --> Executing: no permission needed
    Permission --> Executing: granted
    Permission --> Recorded: refused → Ignorado "Sem permissão"
    Executing --> Recorded: A passed → auto-advance
    Executing --> Verdict: S measured / M shown
    Executing --> TimedOut: timeoutSec reached
    TimedOut --> Executing: Repetir
    TimedOut --> Recorded: Falhou / Ignorar
    Verdict --> Recorded: Passou / Falhou (+ note)
    Recorded --> Intro: next planned test
  }
  Running --> Summary: last test recorded
  Running --> Summary: Terminar agora → missing = Ignorado
  Running --> Cancelled: Cancelar sessão + reason
  Summary --> Cancelled: Cancelar sessão + reason
  Cancelled --> QR: cancellation QR (x = rc, rt)
  Summary --> Running: tap a test → re-run (last result wins)
  Summary --> QR: Gerar QR
  QR --> Summary: Voltar / Emparelhar (QR rebuilt)
  QR --> Cleanup: Terminar
  Cleanup --> Home: temp files deleted · state cleared · offer uninstall
  Running --> Suspended: app killed
  Suspended --> Running: reopened ≤ 2 h → Retomar + pair again
  Suspended --> Cancelled: Cancelar sessão (reason prefilled appError) + pair again
  Suspended --> Home: > 2 h, or cannot pair → "Cancele na Tech"
```

## Rules (all covered by vectors)

| # | Rule | Vector |
|---|---|---|
| 0 | A valid pairing token is required before planning: every session belongs to a WO test session | `error-not-paired` |
| 1 | Plan = profile items sorted by `order`; `q` keeps required ones, `c` keeps all, `f` keeps the picks (≥ 1, all from the profile) | `plans[*]` |
| 2 | The profile platform must equal the running platform (`android`, `webMobile`, `webLaptop`) | `error-profile-on-wrong-platform` |
| 3 | Runners that report `unavailable` are recorded as **Não aplicável** before the session; they are not shown in the sequence | `phone-complete-reproduces-qr-codec-example` (`AUD_JACK`) |
| 4 | Each result replaces any previous result of the same test (**last wins**) | `phone-quick-rerun-last-wins-finish-early` |
| 5 | Notes exist only for **Falhou**; a note given with any other result is dropped | same |
| 6 | Finishing early marks planned tests without a result as **Ignorado** | same (9 of 14) |
| 7 | An event for a test outside the plan is an error (cannot happen through the UI; guards the port) | `error-event-outside-plan` |
| 8 | Report `r` is sorted by **catalog index**, not by execution order; `value` only when present | all sessions |
| 9 | `du = finish − start` in whole seconds; `t` = start (UTC epoch seconds) | all sessions |
| 10 | Verdict: `cancelled` if the session was cancelled, else `requiredFailed` if a required item failed, else `optionalFailed` if any failed, else `noFailures` | `laptop-web-optional-failure-only`, `phone-complete-cancelled-device-off` |
| 11 | Cancelling adds `x = {rc, rt?}`: reasons 1–5, `rt` cleaned like notes but up to 60 code points, required for 5 (Outro); results recorded so far are kept and the rest become Ignorado | `phone-complete-cancelled-device-off`, `error-cancel-other-without-text` |

## Note cleaning (same in Dart and TypeScript)

```
1. replace every run of whitespace (spaces, tabs, newlines) with one space
2. remove remaining control and format characters (Unicode category C*)
3. trim
4. keep the first 40 code points (Dart: runes; TS: Array.from), trim again
5. empty → no note
```

| Raw | Stored |
|---|---|
| `"  3 zonas mortas  "` | `"3 zonas mortas"` |
| `"Linha⏎nova"` | `"Linha nova"` |
| 45 × `x` | 40 × `x` |
| `"Ecrã com manchas amareladas no canto superior esquerdo"` | `"Ecrã com manchas amareladas no canto sup"` |
| control characters only, or spaces only | no note |

## Runner interface

```dart
abstract interface class TestRunner {
  String get code;                                   // e.g. 'DSP_TOUCH'
  Future<Availability> availability();               // available | unavailable | needsPermission(permission)
  Future<RunnerOutcome> run(RunContext ctx);         // passed(value?) | failed(value?, suggestedNote?) | needsVerdict(value?) | timedOut
  Duration get typicalDuration;                      // estimate shown on Home
}
```

- `RunContext` gives the test params from the catalog snapshot, a cancellation token and the session temp dir.
- A **missing runner** for a catalog code → Não aplicável with "Atualize a app" (RF-TEST-05).
- Runners never write outside the temp dir and never touch the network.

## Persistence for "Retomar"

| Item | Stored | Where | Lifetime |
|---|---|---|---|
| Profile, mode, picks, catalog version, results, notes, start time | Yes | `session.json` in the app's private temp dir | Until "Terminar", "Descartar" or 2 h |
| Pairing token | **No** (memory only) | — | Asked again after a resume (the Tech shows the same open session) |
| Recordings | No | Deleted at the end of each test | — |

## Summary screen

- Totals by state and the verdict banner (green / amber / red, with icon and text).
- Failed tests first (required, then optional), each with its note field (40-char counter).
- Collapsed groups: Não aplicável, Ignorado, Passou.
- Device card (manufacturer, model, OS), battery card (level, voltage, temperature, health, cycles when known), catalog version, duration.
- Actions: "Repetir" on any test, "Emparelhar", "Gerar QR".
