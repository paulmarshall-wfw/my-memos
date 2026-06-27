# 002 Shared Product Contracts And Acceptance Matrix

## Goal

Define the cross-platform contracts that both native apps must implement before platform-specific code diverges.

## Scope

- Data model contract.
- Recording lifecycle and allowed actions.
- Permission state contract.
- Export bundle format.
- Search and folder behavior.
- Recently Deleted behavior.
- Shared acceptance matrix and fixtures.

## Implementation Steps

1. Create `docs/specs/data-model.md`.
   - Define `Memo`, `LocationMetadata`, `PhotoAttachment`, and `Folder`.
   - Include required fields, nullable fields, generated fields, platform-specific storage URI notes, and data invariants.
   - State that photos are attached records and not embedded in audio files.
   - State that waveform summaries are lightweight derived artifacts.

2. Create `docs/specs/state-model.md`.
   - Define memo lifecycle states such as `recording`, `paused`, `saved`, `deleted`, and `permanentlyDeleted`.
   - Define recording session states such as `idle`, `requestingMicrophonePermission`, `recording`, `paused`, `stopping`, `saving`, `failed`.
   - Define allowed actions for each state.
   - Include guards for illegal transitions, such as restore only from Recently Deleted and permanent delete only after soft delete.

3. Create `docs/specs/permissions.md`.
   - Define microphone, location, camera, and photo-library/media permission states.
   - For each permission, document required vs optional behavior.
   - Include denied, restricted, limited, unavailable, and recoverable states where platform support differs.
   - Explicitly require the app to remain useful when optional permissions are denied.

4. Create `docs/specs/export-format.md`.
   - Define the exported bundle shape:
     - `audio/<stable-memo-file>`
     - `metadata.json`
     - `photos/<stable-photo-files>`
   - Define metadata JSON fields, units, timestamp format, timezone field, locale field, location accuracy fields, attachment references, and export schema version.
   - Require stable filenames that do not depend on localized UI strings.

5. Create `docs/specs/search-and-library.md`.
   - Define All Recordings, folders, Recently Deleted, search fields, sorting defaults, and supported move/rename/delete/restore actions.
   - State that transcript search is not supported because transcription is a non-goal.

6. Create `docs/specs/acceptance-matrix.md`.
   - Map PRD success criteria and user stories to platform acceptance tests.
   - Include phone, tablet, light/dark, dynamic type/text scaling, screen reader, offline, storage-full, and permission-denied coverage.
   - Include a negative-feature checklist for favorites, transcription, editing, playback speed, skip silence, and enhance recording.

7. Add fixture examples.
   - Add `docs/specs/examples/metadata.example.json`.
   - Add `docs/specs/examples/acceptance-memo-record.md` describing a sample memo with no real personal location.
   - Keep fixtures non-sensitive and synthetic.

## Verification

- Review each spec against the PRD and confirm every core requirement is represented.
- Confirm every non-goal appears in the negative-feature checklist.
- Confirm field names match the PRD names or document intentional platform naming differences.
- Run `git diff --check`.
- Run any markdown lint command if one exists; otherwise manually inspect headings and links.

## Done Criteria

- Both platform teams can implement from the same contracts.
- Export and permission behavior are specified before app code relies on them.
- Acceptance tests are traceable to the PRD.
