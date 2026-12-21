# CLAUDE.md — castros-test

Talk to the owner in **European Portuguese (PT-PT)**. Code, comments, commit messages and READMEs are in English. UI strings are in PT-PT.

## What this repo is

- **Castro's Test**: Flutter (Android APK) offline hardware diagnostics app. It runs on the client's device and hands the report over only as a **CT1 QR code**. A web version (`/check`) lives in castros-hub.
- It depends **only** on `castros_contracts` (generated models, CT1 codec, CTP1 pairing) from `castros-hub/packages` ([ADR-0011](https://github.com/castros-labs/castros-hub/blob/main/docs/adr/0011-shared-dart-packages.md)). Locally, a git-ignored `pubspec_overrides.yaml` points to `../castros-hub/packages/castros_contracts`.
- **The documentation is the specification.** If code and docs disagree, ask the owner; when the decision changes, the docs change in the same PR.

## Where to look (read only what the current slice needs)

| Topic | File |
|---|---|
| User stories and RF-TEST-xx | `docs/01-requirements.md` |
| Gherkin scenarios | `docs/02-gherkin.md` |
| Catalog, session engine, runners, report and QR, privacy and cleanup, distribution | `docs/04-domain/` |
| Architecture, platform channels, repo layout | `docs/05-architecture.md` |
| Screens | `docs/06-screens.md` |
| CT1 format and session vectors | `../castros-hub/contracts/README.md`, `../castros-hub/contracts/test-vectors/test-session.json`, `qr-codec.json` |

## How we work

1. Releases in order: the app is built in **R3**, after R0–R2. One slice (a few RFs) per session.
2. Start every slice in **plan mode**: read the RFs, Gherkin and domain docs of the slice, propose the plan, and wait for the owner's OK before writing code.
3. Implement until it **builds and opens on the emulator**. `flutter analyze` must be clean.
4. **No automated tests during the slices.** Everything is tested in the **Grande teste final** after R6. Do not add test files unless the owner asks.
5. One PR per slice, small commits, Conventional Commits. List the RF ids in the PR description.
6. **Never `git push`, publish releases or upload APKs without asking.**

## Rules that are never broken

- **Zero telemetry.** No Firebase, no Crashlytics, no analytics, and **never `castros_core`**. The only network calls are the public catalog and update-check files on Hosting. Check `tool/check_forbidden_deps.dart` and the manifest before adding any dependency or permission.
- **Offline first.** Every session works without internet. The report leaves the device only as a QR.
- **The client's device is not ours.** Request permissions just in time, clean up temporary files and enrolments, and leave no data behind (`docs/04-domain/privacy-and-cleanup.md`).
- **Pairing is mandatory**: "Começar" stays disabled until the device is paired with a WO.
- **Catalog test indexes are permanent**: never renumber, never reuse, keep retired tests.
- Fail notes: collapse whitespace, strip control characters, cut to the documented limit. The QR must stay within 4 parts of 1200 chars.
- **Generated models and the codec are never edited here.** Change them in castros-hub.
- `key.properties` and keystores are git-ignored. Never read, print or commit them.

## Commands

| What | Command |
|---|---|
| Dependencies | `flutter pub get` |
| Run (dev) | `flutter run --flavor dev --dart-define-from-file=env/dev.json` |
| Analyze | `flutter analyze` |
| Build APK (prod) | `flutter build apk --flavor prod --dart-define-from-file=env/prod.json` |
