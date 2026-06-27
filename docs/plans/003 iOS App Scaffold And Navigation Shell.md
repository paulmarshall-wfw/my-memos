# 003 iOS App Scaffold And Navigation Shell

## Goal

Create a native iOS/iPadOS SwiftUI app scaffold with the core Voice Memos-like navigation surfaces and no functional recording yet.

## Scope

- `apps/ios` project setup.
- SwiftUI app entrypoint.
- Phone navigation stack.
- iPad split view shell.
- Placeholder views for Library, Recording, Memo Detail, Folders, Recently Deleted, Settings/About, and permission states.
- iOS unit/UI test scaffolding.

## Implementation Steps

1. Create the iOS project.
   - Prefer a maintainable project generator such as XcodeGen only if the repo will commit its spec and setup docs.
   - Otherwise create a normal Xcode project under `apps/ios`.
   - Set the app display name to `My Memos`.
   - Set the bundle identifier to a project-owned reverse-DNS value.
   - Set version from root `VERSION` where practical, or document the manual mirror until automation exists.

2. Add app architecture folders.
   - `App/`
   - `Features/Library/`
   - `Features/Recorder/`
   - `Features/MemoDetail/`
   - `Features/Folders/`
   - `Features/RecentlyDeleted/`
   - `Features/Settings/`
   - `Domain/`
   - `Infrastructure/`
   - `Resources/`
   - `Tests/`

3. Implement the shell.
   - Use SwiftUI `NavigationStack` for compact width.
   - Use SwiftUI `NavigationSplitView` for iPad/tablet width.
   - Keep tabs or top-level navigation minimal and native.
   - Add visible product identity and version in About or Settings rather than forcing it into every mobile screen.
   - Add placeholder states that make unavailable features clear without implying they are implemented.

4. Add placeholder data.
   - Use in-memory sample memos only.
   - Include sample rows with title, date, duration, folder, and attachment count.
   - Ensure sample data is compiled only as development/demo data and not confused with persistence.

5. Add accessibility and theming baseline.
   - Use system colors and dynamic type.
   - Add accessibility labels for placeholder buttons.
   - Support light/dark appearance through system colors.

6. Add test scaffolding.
   - Add a unit test target.
   - Add a UI test target.
   - Include one smoke UI test that launches the app and verifies the library placeholder appears.

7. Document iOS commands.
   - Update `README.md` and `docs/testing.md` with exact `xcodebuild` commands after verifying them locally.
   - Document how to choose a simulator if a hard-coded simulator is not available.

## Verification

- Run the iOS app in an available iPhone simulator.
- Run the iOS app in an available iPad simulator.
- Run `xcodebuild test` for the app scheme and a valid simulator destination.
- Verify compact navigation does not show tablet-only sidebars.
- Verify iPad layout shows folder/list/detail structure.
- Verify no real microphone, camera, location, photo, transcription, editing, or sharing behavior is exposed yet.
- Run `git diff --check`.

## Done Criteria

- The iOS app builds and launches.
- The navigation shell matches the PRD structure at placeholder fidelity.
- The repo documents the verified iOS build/test command.
