# Mobile Voice Memo Build Plan

Source PRD: [../001 Mobile Voice Memo App PRD And Build Plan.md](<../001 Mobile Voice Memo App PRD And Build Plan.md>)

## Build Mode

This plan is for Build Mode only. Do not tag, publish, release, create store builds, push registry images, or use `latest` unless a later user request explicitly asks for release behavior. Use numbered app versions and Git-derived traceability once the repository has an initial commit.

## Product Shape

Build a local-first native mobile and tablet product with two app targets in one repository:

- `apps/ios`: Swift, SwiftUI, AVFoundation, CoreLocation, PhotosUI, XCTest/XCUITest.
- `apps/android`: Kotlin, Jetpack Compose, Room, Media3, CameraX, Android Photo Picker, Fused Location Provider, JUnit/Robolectric/Compose UI tests.
- `docs/specs`: shared product contracts for data model, export format, permissions, state, and acceptance tests.
- `scripts`: root verification helpers only when they make the native workflows easier to run consistently.

The repository is intentionally a monorepo because iOS and Android must preserve the same product behavior, data semantics, export bundle shape, permission outcomes, and acceptance matrix while using platform-native UI.

## Sequence

1. [Project Preparation And Repo Baseline](<001 Project Preparation And Repo Baseline.md>)
2. [Shared Product Contracts And Acceptance Matrix](<002 Shared Product Contracts And Acceptance Matrix.md>)
3. [iOS App Scaffold And Navigation Shell](<003 iOS App Scaffold And Navigation Shell.md>)
4. [Android App Scaffold And Navigation Shell](<004 Android App Scaffold And Navigation Shell.md>)
5. [iOS Persistence And Local File Storage](<005 iOS Persistence And Local File Storage.md>)
6. [Android Persistence And Local File Storage](<006 Android Persistence And Local File Storage.md>)
7. [iOS Recording, Permissions, And Location Capture](<007 iOS Recording Permissions And Location Capture.md>)
8. [Android Recording, Permissions, And Location Capture](<008 Android Recording Permissions And Location Capture.md>)
9. [iOS Playback, Waveform, Library, And Delete Flow](<009 iOS Playback Waveform Library And Delete Flow.md>)
10. [Android Playback, Waveform, Library, And Delete Flow](<010 Android Playback Waveform Library And Delete Flow.md>)
11. [iOS Photo Attachments](<011 iOS Photo Attachments.md>)
12. [Android Photo Attachments](<012 Android Photo Attachments.md>)
13. [Cross-Platform Export And Share](<013 Cross Platform Export And Share.md>)
14. [Final Verification, CI, And Readiness Review](<014 Final Verification CI And Readiness Review.md>)

## Dependency Flow

The first two slices define the engineering and product contracts that all implementation slices depend on. Each platform then receives a scaffold, persistence layer, recording stack, playback/library stack, photo attachment stack, and export behavior. The final slice reconciles both apps against the PRD and makes the verification surface repeatable.

```mermaid
flowchart TD
  A["001 Repo Baseline"] --> B["002 Shared Contracts"]
  B --> C["003 iOS Shell"]
  B --> D["004 Android Shell"]
  C --> E["005 iOS Persistence"]
  D --> F["006 Android Persistence"]
  E --> G["007 iOS Recording"]
  F --> H["008 Android Recording"]
  G --> I["009 iOS Playback/Library"]
  H --> J["010 Android Playback/Library"]
  I --> K["011 iOS Photos"]
  J --> L["012 Android Photos"]
  K --> M["013 Export/Share"]
  L --> M
  M --> N["014 Final Verification"]
```

## Shared Guardrails

- Keep v1 local-only: no accounts, cloud sync, server backend, transcription, favorites, audio editing, playback speed controls, skip silence, or enhance recording.
- Use app-private storage for recordings, waveform summaries, thumbnails, and imported photo copies.
- Expose user files only through platform share/export APIs.
- Treat microphone access as required for recording; treat camera, photos, and location as optional features with recoverable denied states.
- Store precise time metadata automatically: start time, end time, duration, timezone, and device locale.
- Store location with permission/status state even when no coordinate fix is available.
- Keep tablet layouts native: iPad split view and Android two-pane adaptive layout.
- Keep phone layouts simple: library, recorder, detail/player, and folder surfaces reachable through native navigation.
- Add a concise `docs/build-logs/YYYY-MM.md` entry for each future technical implementation slice that mutates code, config, build tooling, tests, packaging, runtime setup, or verification docs.

## Verification Strategy

Each implementation slice must include:

- Targeted unit tests for new domain behavior.
- Platform build verification for the touched app.
- At least one manual simulator/emulator check for user-facing flows when UI or permissions change.
- A negative check for excluded features when command surfaces are touched.
- Repo-state verification with `git status --short` and `git diff --check`.

The final readiness slice must run the combined root verification command once it exists, plus platform-specific simulator/emulator smoke tests.
