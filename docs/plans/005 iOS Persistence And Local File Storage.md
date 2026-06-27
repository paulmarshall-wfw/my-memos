# 005 iOS Persistence And Local File Storage

## Goal

Implement iOS local metadata persistence and app-private file storage for memos, location metadata, photo attachments, folders, waveform summaries, and soft deletion.

## Scope

- Swift persistence model.
- App-private storage layout.
- Repository/service layer.
- Folder CRUD and memo metadata CRUD.
- Recently Deleted metadata behavior.
- Tests for storage paths and model invariants.

## Implementation Steps

1. Choose persistence technology.
   - Use SwiftData if the deployment target and tooling support it cleanly.
   - Use SQLite if SwiftData compatibility or testability becomes a blocker.
   - Document the decision in `docs/specs/data-model.md` or an iOS architecture note.

2. Implement domain models.
   - `Memo`
   - `LocationMetadata`
   - `PhotoAttachment`
   - `Folder`
   - Match shared spec field names semantically even when Swift property names use platform conventions.

3. Implement app-private storage layout.
   - `Recordings/`
   - `Waveforms/`
   - `Photos/Originals/`
   - `Photos/Thumbnails/`
   - `Exports/Temporary/`
   - Use app support or documents storage according to platform backup and user-access expectations.
   - Do not expose raw files directly outside share/export APIs.

4. Implement repositories.
   - `MemoRepository`
   - `FolderRepository`
   - `AttachmentRepository`
   - `StorageService`
   - Keep UI views dependent on protocols where practical for tests.

5. Implement folder and library metadata behavior.
   - All Recordings query excludes soft-deleted memos.
   - Recently Deleted query includes only memos with `deletedAt`.
   - Folder assignment can be nil for All Recordings.
   - Rename updates only title metadata.
   - Soft delete preserves files until permanent delete.
   - Permanent delete removes metadata and owned files.

6. Add migration and seed behavior.
   - Create default folders only if the product requires them.
   - Add lightweight migration notes for schema evolution.
   - Do not seed user-like recordings.

7. Wire the shell to real persistence.
   - Replace placeholder library rows with persisted query results.
   - Keep empty states intentional.
   - Leave recording/playback/photo actions disabled until later slices.

## Verification

- Run iOS unit tests for model creation, folder assignment, rename, soft delete, restore, permanent delete, and storage path generation.
- Run app in simulator and verify an empty library state.
- Create test-only records through repository tests and verify library queries.
- Verify app-private directories are created lazily and do not require user-visible file access.
- Verify deleted records do not appear in All Recordings and do appear in Recently Deleted.
- Run `xcodebuild test` for the iOS scheme.
- Run `git diff --check`.

## Done Criteria

- iOS has durable local metadata and file storage abstractions.
- Library and Recently Deleted can be backed by real data.
- Recording and photo files have reserved app-private locations before capture features write to them.
