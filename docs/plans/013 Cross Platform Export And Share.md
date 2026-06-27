# 013 Cross-Platform Export And Share

## Goal

Implement the PRD export/share behavior on both platforms using the shared export bundle contract.

## Scope

- Metadata JSON generation.
- Audio plus metadata plus photos bundle creation.
- Platform share sheet/integration.
- Temporary export cleanup.
- Cross-platform fixture comparison.

## Implementation Steps

1. Finalize export schema.
   - Re-read `docs/specs/export-format.md`.
   - Increment an export schema version only if the spec changed.
   - Keep schema version separate from app version.

2. Implement shared export fixtures.
   - Add expected JSON examples for memo with location and photos.
   - Add expected JSON examples for memo with denied location and no photos.
   - Keep examples synthetic and non-sensitive.

3. Implement iOS export.
   - Build a temporary export directory in app-private temporary/export storage.
   - Copy audio file.
   - Write `metadata.json`.
   - Copy attached photos under `photos/`.
   - Package as a folder or archive depending on platform share support.
   - Present native share sheet.
   - Clean temporary files after share completion or next launch cleanup.

4. Implement Android export.
   - Build a temporary export directory in app-private temporary/export storage.
   - Copy audio file.
   - Write `metadata.json`.
   - Copy attached photos under `photos/`.
   - Package as a folder or archive depending on platform share support.
   - Use FileProvider or platform share mechanism for temporary access.
   - Revoke/clean temporary access after share completion where possible.

5. Add metadata serializer tests.
   - Verify timestamp format.
   - Verify timezone and locale.
   - Verify GPS fields and permission state.
   - Verify attachment references and stable filenames.
   - Verify absent optional fields are encoded according to spec.

6. Update UI.
   - Enable share from memo detail.
   - Disable or explain share when audio file is missing.
   - Keep share separate from destructive actions.

## Verification

- Run iOS export serializer tests.
- Run Android export serializer tests.
- Export a memo with no photos.
- Export a memo with multiple photos.
- Export a memo with denied/unavailable location.
- Inspect the generated bundle and verify audio, `metadata.json`, and `photos/` contents.
- Verify shared files open outside the app where platform share targets support them.
- Verify temporary export files are cleaned.
- Run `xcodebuild test`.
- Run `./gradlew testDebugUnitTest`.
- Run `git diff --check`.

## Done Criteria

- Both platforms export the same metadata semantics.
- Share surfaces expose audio, metadata, and photos together where supported.
- Temporary exports do not become permanent duplicate app data.
