# 011 iOS Photo Attachments

## Goal

Implement iOS camera capture and photo-library attachment support for one or more photos per memo.

## Scope

- Camera capture.
- PhotosUI library picker.
- Thumbnail generation.
- Attachment metadata persistence.
- Permission denied and limited-library states.
- Photo detail/preview surface.

## Implementation Steps

1. Add photo permission configuration.
   - Add camera usage description.
   - Add photo-library usage description if required by the selected picker behavior.
   - Use contextual prompts from memo detail, not app launch.

2. Implement camera attachment flow.
   - Present native camera capture from memo detail.
   - Copy captured image into app-private `Photos/Originals/`.
   - Generate thumbnail into `Photos/Thumbnails/`.
   - Persist `PhotoAttachment` with source `camera`, capturedAt, width, height, and fileSizeBytes.

3. Implement library attachment flow.
   - Use PhotosUI picker.
   - Support selecting one or more images.
   - Copy imported images into app-private storage.
   - Generate thumbnails.
   - Persist `PhotoAttachment` with source `library`, importedAt, width, height, and fileSizeBytes.

4. Update memo detail.
   - Show attached photo thumbnails.
   - Provide add camera photo and add library photo actions.
   - Provide remove attachment with confirmation where appropriate.
   - Provide a native preview/detail route for a selected photo.

5. Handle permission states.
   - Camera denied: show recoverable message and Settings route.
   - Photo library denied/limited: show available state without blocking existing attachments.
   - Keep recording/playback/library usable when photo permissions fail.

6. Add cleanup behavior.
   - Removing an attachment deletes copied original and thumbnail.
   - Permanent memo deletion deletes all owned attachment files.
   - Soft delete preserves attachments until permanent deletion.

## Verification

- Run iOS unit tests for attachment persistence and cleanup.
- Run UI tests or manual simulator/device checks for library picker.
- Test camera flow on a real device if simulator camera support is insufficient.
- Attach multiple library photos to one memo.
- Remove an attachment and verify metadata/files are cleaned.
- Deny camera/photo permission and verify recoverable UI.
- Verify photo actions are reachable in under three taps from memo detail.
- Run `xcodebuild test`.
- Run `git diff --check`.

## Done Criteria

- iOS memos can contain multiple camera and library photo attachments.
- Attachments are copied into app-owned storage with thumbnails.
- Permission failures do not block unrelated memo workflows.
