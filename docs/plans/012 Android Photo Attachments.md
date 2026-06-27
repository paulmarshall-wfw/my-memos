# 012 Android Photo Attachments

## Goal

Implement Android camera capture and photo-picker attachment support for one or more photos per memo.

## Scope

- CameraX capture.
- Android Photo Picker import.
- Thumbnail generation.
- Attachment metadata persistence.
- Permission denied and limited-access states.
- Photo detail/preview surface.

## Implementation Steps

1. Add photo permission configuration.
   - Add camera permission.
   - Prefer Android Photo Picker for library import so broad media storage permissions are not required.
   - Use contextual permission requests from memo detail, not app launch.

2. Implement camera attachment flow.
   - Use CameraX for capture or a platform camera intent only if the tradeoff is documented.
   - Save captured image into app-private `photos/originals/`.
   - Generate thumbnail into `photos/thumbnails/`.
   - Persist `PhotoAttachment` with source `camera`, capturedAt, width, height, and fileSizeBytes.

3. Implement library attachment flow.
   - Use Android Photo Picker.
   - Support selecting one or more images.
   - Copy selected images into app-private storage.
   - Generate thumbnails.
   - Persist `PhotoAttachment` with source `library`, importedAt, width, height, and fileSizeBytes.

4. Update memo detail.
   - Show attached photo thumbnails.
   - Provide add camera photo and add library photo actions.
   - Provide remove attachment with confirmation where appropriate.
   - Provide a native preview/detail route for a selected photo.

5. Handle permission states.
   - Camera denied: show recoverable message and app settings route.
   - Photo picker unavailable: show recoverable platform message.
   - Keep recording/playback/library usable when photo permissions fail.

6. Add cleanup behavior.
   - Removing an attachment deletes copied original and thumbnail.
   - Permanent memo deletion deletes all owned attachment files.
   - Soft delete preserves attachments until permanent deletion.

## Verification

- Run `./gradlew testDebugUnitTest`.
- Run `./gradlew assembleDebug`.
- Run emulator/device checks for Android Photo Picker.
- Test camera flow on a real device if emulator camera support is insufficient.
- Attach multiple library photos to one memo.
- Remove an attachment and verify metadata/files are cleaned.
- Deny camera permission and verify recoverable UI.
- Verify photo actions are reachable in under three taps from memo detail.
- Run `git diff --check`.

## Done Criteria

- Android memos can contain multiple camera and library photo attachments.
- Attachments are copied into app-owned storage with thumbnails.
- Permission failures do not block unrelated memo workflows.
