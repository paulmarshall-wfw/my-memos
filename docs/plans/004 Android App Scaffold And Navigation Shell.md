# 004 Android App Scaffold And Navigation Shell

## Goal

Create a native Android Kotlin/Jetpack Compose scaffold with phone and tablet navigation surfaces and no functional recording yet.

## Scope

- `apps/android` Gradle project setup.
- Jetpack Compose app entrypoint.
- Phone navigation.
- Tablet two-pane adaptive shell.
- Placeholder screens for Library, Recording, Memo Detail, Folders, Recently Deleted, Settings/About, and permission states.
- Android unit/UI test scaffolding.

## Implementation Steps

1. Create the Android project.
   - Use Kotlin and Jetpack Compose.
   - Use Android Gradle Plugin with a numbered version in Gradle files.
   - Set app name to `My Memos`.
   - Set namespace/application ID to a project-owned reverse-DNS value.
   - Set `versionName` from root `VERSION` where practical, or document the manual mirror until automation exists.

2. Add module structure.
   - `app/src/main/java/.../app`
   - `app/src/main/java/.../features/library`
   - `app/src/main/java/.../features/recorder`
   - `app/src/main/java/.../features/memodetail`
   - `app/src/main/java/.../features/folders`
   - `app/src/main/java/.../features/recentlydeleted`
   - `app/src/main/java/.../features/settings`
   - `app/src/main/java/.../domain`
   - `app/src/main/java/.../data`
   - `app/src/test`
   - `app/src/androidTest`

3. Implement the shell.
   - Use Jetpack Compose Material 3.
   - Use Navigation Compose for phone navigation.
   - Use adaptive window size classes or equivalent layout logic for tablet two-pane behavior.
   - Keep actions minimal: placeholder record, search, folders, detail, delete, share, and add photo commands may appear only if disabled or marked as not implemented.

4. Add placeholder data.
   - Use in-memory sample memo rows only.
   - Include title, date, duration, folder, and attachment count.
   - Keep sample data isolated from future Room persistence.

5. Add accessibility and theming baseline.
   - Support dynamic color only if it does not obscure status semantics.
   - Support light/dark themes.
   - Add content descriptions for icon buttons.
   - Keep touch targets platform-appropriate.

6. Add test scaffolding.
   - Add a unit test for shell model/sample rendering state.
   - Add a Compose UI smoke test that launches and verifies the library placeholder.

7. Document Android commands.
   - Update `README.md` and `docs/testing.md` with exact Gradle commands after verifying them locally.
   - Include emulator requirements for later UI/permission tests.

## Verification

- Run `./gradlew testDebugUnitTest` from `apps/android`.
- Run `./gradlew assembleDebug`.
- Run a Compose UI smoke test on an emulator if available.
- Manually inspect phone and tablet emulator layouts if available.
- Verify no real microphone, camera, location, photo, transcription, editing, or sharing behavior is exposed yet.
- Run `git diff --check`.

## Done Criteria

- The Android app builds and launches.
- The phone and tablet shells match the PRD structure at placeholder fidelity.
- The repo documents verified Android build/test commands.
