# 014 Final Verification, CI, And Readiness Review

## Goal

Run the full PRD acceptance pass, harden automated verification, and leave the project ready for a later explicit release-preparation request.

## Scope

- Combined root verification.
- iOS and Android CI.
- Device/form-factor acceptance pass.
- Negative-feature audit.
- Accessibility and permission audit.
- Documentation reconciliation.

## Implementation Steps

1. Reconcile documentation.
   - Re-read the PRD and all `docs/specs` contracts.
   - Update `README.md`, `docs/testing.md`, and platform docs with commands that actually exist.
   - Ensure Build Mode remains explicit.
   - Do not add release, publishing, store, or tag instructions unless the user explicitly asks for release behavior.

2. Add or finalize root verification.
   - Provide one root `verify` command or Make target that runs practical local checks.
   - Include iOS unit/UI tests where available.
   - Include Android unit/UI tests where available.
   - Include markdown/spec checks if configured.
   - Keep slow connected-device checks documented separately if they cannot run reliably on every machine.

3. Add CI.
   - Add GitHub Actions or the repo's chosen CI only if credentials and runner constraints are clear.
   - iOS job: build/test on macOS runner with a simulator destination.
   - Android job: Gradle unit tests and debug build.
   - Avoid publishing artifacts as releases.
   - Preserve numbered versions and Git-derived traceability in build metadata.

4. Run PRD acceptance matrix.
   - Start, pause, resume, stop, save.
   - Playback, seek, waveform.
   - Rename.
   - Folder create/move/search.
   - Delete, restore, permanently delete.
   - Camera photo attach.
   - Library photo attach.
   - Metadata detail view.
   - Export/share bundle.
   - Offline use.
   - Storage-full or storage-failure behavior where practical.

5. Run permission matrix.
   - Microphone allowed/denied.
   - Location allowed/denied/unavailable.
   - Camera allowed/denied.
   - Photo library/media picker allowed/denied/limited where platform supports it.
   - Verify denied optional permissions do not block unrelated features.

6. Run device and accessibility matrix.
   - iPhone compact.
   - iPad split view.
   - Android phone.
   - Android tablet/two-pane.
   - Light mode.
   - Dark mode.
   - Dynamic type/text scaling.
   - VoiceOver/TalkBack labels for core controls.
   - Rotation and multitasking where supported.

7. Run negative-feature audit.
   - Confirm no UI, settings, menu, shortcut, code path, export field, or command exists for:
     - favorites
     - transcription
     - transcript search
     - audio editing
     - trimming
     - replacing/appending audio
     - playback speed changes
     - skip silence
     - enhance recording
     - cloud sync
     - accounts/collaboration

8. Record technical traceability.
   - Add a concise build-log entry for this final verification slice.
   - Include branch, short HEAD if available, dirty state, commands, pass/fail results, and known gaps.
   - Do not duplicate the same work in completed-task history unless project-local instructions require a pointer.

## Verification

- Run the root `verify` command.
- Run platform-specific commands:
  - iOS `xcodebuild test` for an available iPhone simulator.
  - iOS `xcodebuild test` or smoke run for an available iPad simulator.
  - Android `./gradlew testDebugUnitTest`.
  - Android `./gradlew assembleDebug`.
  - Android connected/Compose UI tests on emulator where available.
- Manually inspect the four target layout classes.
- Inspect one generated export bundle from each platform.
- Run `git diff --check`.
- Run build-log validator if adopted.

## Done Criteria

- Every PRD requirement is implemented or explicitly documented as an accepted gap.
- Every PRD non-goal is absent from the product surface.
- Both apps have repeatable build/test commands.
- CI or documented local verification gives a future session a clear readiness signal.
- The project remains in Build Mode with no release/publish side effects.
