# 008 Android Recording, Permissions, And Location Capture

## Goal

Implement Android recording sessions with pause/resume/stop/save, microphone permission handling, precise timestamp metadata, and best-available location capture.

## Scope

- MediaRecorder or AudioRecord capture.
- Recording session state model.
- Runtime microphone permission flow.
- Fused Location Provider one-shot capture.
- Metadata persistence after save.
- Interruption and failure handling.

## Implementation Steps

1. Add Android permissions.
   - Add `RECORD_AUDIO`.
   - Add precise/coarse location permissions required by the selected location approach.
   - Do not add broad storage permissions for app-private files.
   - Keep permission rationale copy tied to user benefit.

2. Implement recording session model.
   - States: `idle`, `requestingPermission`, `recording`, `paused`, `stopping`, `saving`, `saved`, `failed`.
   - Actions: start, pause, resume, stop, discard failed temporary recording.
   - Reject illegal transitions in the session controller/use case layer.

3. Implement `AudioRecordingService`.
   - Choose MediaRecorder unless AudioRecord is needed for waveform precision during recording.
   - Generate a stable app-private audio file URI.
   - Capture `startedAt`, `endedAt`, `durationMs`, `timezoneId`, `deviceLocale`, `fileFormat`, and `fileSizeBytes`.
   - Handle audio focus, lifecycle, and failure states.

4. Implement microphone permission UI.
   - Ask only when the user starts recording.
   - Show denied state with route to app settings.
   - Keep library browsing available when microphone is denied.

5. Implement location capture.
   - Use Fused Location Provider for a best-available one-shot fix near recording start.
   - Store latitude, longitude, altitude when available, horizontal accuracy, vertical accuracy when available, provider, capturedAt, and permission state.
   - If permission is denied/unavailable/timed out, save the memo with permission/status metadata and no coordinate fix.

6. Persist saved recordings.
   - Save memo metadata and optional location metadata through repositories from slice 006.
   - Clean up temporary files on failed save.
   - Do not implement editing, transcription, speed controls, skip silence, or enhancement.

7. Update UI.
   - Enable record, pause/resume, and stop.
   - Show elapsed duration during recording.
   - Show permission denied and recording failure states.

## Verification

- Unit test recording session transitions and illegal actions.
- Unit test metadata creation from fake recording and fake location providers.
- Run `./gradlew testDebugUnitTest`.
- Run `./gradlew assembleDebug`.
- On an emulator/device, record a short memo, pause, resume, stop, and verify it appears in the library.
- Deny location permission and verify memo still saves with permission state.
- Deny microphone permission and verify the library remains usable.
- Run `git diff --check`.

## Done Criteria

- A user can create an Android memo with audio and automatic time/location metadata.
- Optional location failure does not block recording.
- Permission states are clear and recoverable.
