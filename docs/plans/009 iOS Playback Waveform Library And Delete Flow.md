# 009 iOS Playback, Waveform, Library, And Delete Flow

## Goal

Implement iOS playback, waveform summary rendering, search, folders, rename, soft delete, restore, permanent delete, and stable library/detail behavior.

## Scope

- AVFoundation playback.
- Waveform summary generation and rendering.
- Library search and folder organization.
- Rename and metadata detail.
- Recently Deleted restore/permanent delete.
- Accessibility for player controls.

## Implementation Steps

1. Implement playback service.
   - Use AVFoundation for playback.
   - Support play/pause, seek, 15-second back, and 15-second forward.
   - Track current position and duration.
   - Handle missing/corrupt file errors with a recoverable message.

2. Generate waveform summaries.
   - Generate lightweight summaries after recording save or on first playback.
   - Store summary artifact in app-private `Waveforms/`.
   - Render waveform for orientation and seeking only.
   - Do not expose trim, replace, append, enhance, skip silence, or speed controls.

3. Implement memo detail/player.
   - Show title, date/time, duration, location metadata, photo thumbnails placeholder area, storage size, and file format.
   - Show GPS accuracy fields where available.
   - Show denied/unavailable location states clearly.

4. Implement library search.
   - Search title, folder name, date/time strings, and location label only if reverse geocoding is implemented.
   - Do not search transcripts.
   - Keep search responsive for realistic local-library size.

5. Implement folders.
   - Create, rename, delete, and select folders.
   - Move memo between folders.
   - Keep All Recordings as a virtual scope.

6. Implement delete flows.
   - Soft delete moves memo to Recently Deleted.
   - Restore moves memo back to its previous folder/scope when possible.
   - Permanent delete removes metadata and owned files after confirmation.
   - Keep destructive actions visually distinct and separated from playback controls.

7. Add tests.
   - Unit test playback state with fake player.
   - Unit test search predicates.
   - Unit test folder move and delete behavior.
   - Unit test Recently Deleted restore/permanent delete behavior.

## Verification

- Run `xcodebuild test`.
- Record or seed a memo, play it, pause it, seek it, and use 15-second controls.
- Verify waveform renders and seeking updates playback position.
- Verify rename updates list and detail surfaces.
- Verify folder create/move/search behavior.
- Verify delete, restore, and permanent delete behavior.
- Verify excluded audio features remain absent.
- Verify VoiceOver labels exist for playback and destructive controls.
- Run `git diff --check`.

## Done Criteria

- iOS has a functional local memo library and player.
- Waveform supports review and seeking without editing features.
- Delete and recovery behavior matches the PRD.
