# 007 iOS Recording, Permissions, And Location Capture

## Goal

Implement iOS recording sessions with pause/resume/stop/save, microphone permission handling, precise timestamp metadata, and best-available location capture.

## Scope

- AVFoundation recording.
- Recording session state model.
- Microphone permission flow.
- CoreLocation one-shot capture.
- Metadata persistence after save.
- Interruption and failure handling.

## Implementation Steps

1. Add permission descriptions.
   - Add microphone, location, and camera/photo usage descriptions only when the related feature is implemented or about to be implemented.
   - For this slice, include microphone and location descriptions.
   - Keep copy plain and tied to user benefit.

2. Implement recording session model.
   - States: `idle`, `requestingPermission`, `recording`, `paused`, `stopping`, `saving`, `saved`, `failed`.
   - Actions: start, pause, resume, stop, discard failed temporary recording.
   - Reject illegal transitions in the session controller, not just the UI.

3. Implement `AudioRecordingService`.
   - Use AVFoundation for audio capture.
   - Generate a stable app-private audio file URI.
   - Capture `startedAt`, `endedAt`, `durationMs`, `timezoneId`, `deviceLocale`, `fileFormat`, and `fileSizeBytes`.
   - Handle interruption notifications and app background/resume behavior.

4. Implement microphone permission UI.
   - Ask only when the user starts recording.
   - Show denied state with route to system settings.
   - Keep library browsing available when microphone is denied.

5. Implement location capture.
   - Start a one-shot best-available location request near recording start.
   - Store latitude, longitude, altitude when available, horizontal accuracy, vertical accuracy when available, provider, capturedAt, and permission state.
   - If permission is denied/unavailable/timed out, save the memo with permission/status metadata and no coordinate fix.

6. Persist saved recordings.
   - Save memo metadata and optional location metadata through repositories from slice 005.
   - Clean up temporary files on failed save.
   - Do not generate waveform UI yet unless a cheap summary is needed by the storage contract.

7. Update UI.
   - Enable record, pause/resume, and stop.
   - Show elapsed duration during recording.
   - Show permission denied and recording failure states.
   - Keep editing, photo, export, and advanced audio features absent.

## Verification

- Unit test recording session state transitions and illegal actions.
- Unit test metadata creation from fake recording and fake location services.
- Run simulator/manual test for microphone prompt if simulator support allows.
- Record a short memo, pause, resume, stop, and verify it appears in the library.
- Deny location permission and verify memo still saves with permission state.
- Interrupt or background the app if practical and verify no silent data loss.
- Run `xcodebuild test`.
- Run `git diff --check`.

## Done Criteria

- A user can create an iOS memo with audio and automatic time/location metadata.
- Optional location failure does not block recording.
- Permission states are clear and recoverable.
