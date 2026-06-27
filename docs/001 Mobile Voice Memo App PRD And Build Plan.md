# Mobile Voice Memo App PRD And Build Plan

## Summary

Build a local-first iOS, iPadOS, and Android app that closely follows the core Apple Voice Memos workflow: record audio, browse recordings, organize in folders, play back with waveform, rename, search, share, delete, and recover recently deleted recordings. Add capture of precise recording time and GPS metadata, plus photo attachments from camera or photo library. Do not include favorites, transcription, audio editing, playback speed changes, skip silence, or enhance recording.

Use native-first implementation because platform quality, permissions, audio capture, location, camera, media library, and tablet layouts matter more than shared UI code:
- iOS/iPadOS: Swift, SwiftUI, AVFoundation, CoreLocation, PhotosUI, SwiftData or SQLite.
- Android: Kotlin, Jetpack Compose, Media3, CameraX, Room, Fused Location Provider, Android Photo Picker.

## PRD

**Product Goal:** Provide a simple field-ready voice memo app for recordings that need trustworthy time, place, and visual context.

**Target Users:** People capturing location-sensitive notes, inspections, field observations, interviews, site records, travel notes, or personal memos where audio alone is insufficient.

**Core Requirements:**
- Record, pause, resume, stop, save, rename, delete, restore, permanently delete, share, and play audio memos.
- Automatically store recording start time, end time, duration, timezone, device locale, and best available GPS fix with latitude, longitude, altitude when available, horizontal accuracy, vertical accuracy when available, and permission/status state.
- Allow users to take one or more photos using the device camera and attach them to the memo.
- Allow users to attach one or more existing images from the platform photo picker.
- Display memo details: title, date/time, duration, location metadata, attached photo thumbnails, storage size, and file format.
- Provide a Voice Memos-like library: All Recordings, folders, Recently Deleted, searchable list, selected memo detail/player.
- Support iPhone compact navigation, iPad split view, Android phone navigation, and Android tablet two-pane layout.
- Work offline; all recordings and photos are stored locally on device in app-owned storage.
- Export/share a memo as audio plus a metadata sidecar JSON and attached photos, packaged as a shareable bundle where platform sharing supports it.

**Non-Goals:**
- No favorites.
- No transcription or transcript search.
- No waveform/audio editing, trimming, replacing, or appending.
- No playback speed controls.
- No skip silence.
- No enhance recording.
- No cloud sync in v1.
- No accounts, collaboration, or web app.

**Success Criteria:**
- A user can start a recording in one tap, stop it, and see accurate time/location metadata without manual entry.
- A user can add camera and library photos to a memo in under three taps from the memo detail view.
- Playback is stable, waveform rendering is responsive, and app navigation feels native on phone and tablet.
- Permission denial states are clear and recoverable without blocking unrelated features.
- Excluded Voice Memos features are absent from UI, command surfaces, and settings.

## Implementation Changes

**App Structure And UX**
- Use a native media/workspace layout: recording library, folder list, memo detail/player, metadata/photo panel, and record control.
- iPhone/Android phone: tab or navigation-stack model with Library, Recording, and Memo Detail screens.
- iPad/Android tablet: split view with folder/sidebar, recording list, and selected memo detail/player.
- Keep controls minimal: record, pause/resume, stop, play/pause, seek, 15-second back/forward, rename, share, delete, add camera photo, add library photo.
- Search titles, folder names, date/time, and location label if reverse geocoding is implemented; never search transcripts.

**Data Model / Interfaces**
- `Memo`: id, title, folderId, audioFileUri, waveformSummaryUri, createdAt, startedAt, endedAt, durationMs, timezoneId, deletedAt, fileFormat, fileSizeBytes.
- `LocationMetadata`: memoId, latitude, longitude, altitudeMeters optional, horizontalAccuracyMeters, verticalAccuracyMeters optional, capturedAt, provider, permissionState.
- `PhotoAttachment`: id, memoId, imageUri, thumbnailUri, source camera/library, capturedAt or importedAt, width, height, fileSizeBytes.
- `Folder`: id, name, sortOrder, createdAt.
- Export format: audio file plus `metadata.json` plus `/photos` directory when multiple artifacts are shared.

**Platform Implementation**
- iOS/iPadOS: AVFoundation for recording/playback, SwiftUI split/navigation views, CoreLocation for one-shot high-accuracy location capture, PhotosUI for library selection, camera capture via native picker or custom camera view, SwiftData or SQLite for local metadata.
- Android: MediaRecorder or AudioRecord for capture, Media3 for playback, Jetpack Compose adaptive layouts, Google Play Services Fused Location Provider for precise fixes, CameraX for capture, Android Photo Picker for library selection, Room for metadata.
- Store audio/photos in app-private storage; expose files only through platform share/export APIs.
- Generate lightweight waveform summaries after recording; do not expose editing operations.
- Use contextual permission prompts for microphone, precise location, camera, and photo access. Location and photos should degrade gracefully if denied.

## User Stories

- As a user, I want to start recording quickly so I can capture an observation without setup.
- As a user, I want the app to automatically save the time and GPS location so I do not have to write down where and when the memo was recorded.
- As a user, I want to pause and resume a recording so I can skip interruptions without editing audio later.
- As a user, I want to play back a memo with a waveform and seek controls so I can review the exact moment I need.
- As a user, I want to take a photo and attach it to a memo so the audio has visual context.
- As a user, I want to add existing photos from my library so I can attach relevant images captured outside the app.
- As a user, I want to inspect location accuracy so I can judge whether the GPS metadata is reliable.
- As a user, I want to organize memos into folders so I can keep projects or trips separate.
- As a user, I want to search by title, date, folder, or location label so I can find recordings quickly without transcription.
- As a user, I want to delete and restore recordings so accidental deletion is recoverable.
- As a user, I want to share a memo with metadata and photos so the record can be used outside the app.
- As a privacy-conscious user, I want the app to explain and respect microphone, camera, photo, and location permissions.

## Dependencies

**iOS/iPadOS**
- Swift, SwiftUI, Foundation, AVFoundation, CoreLocation, PhotosUI, UIKit bridge for camera if needed.
- SwiftData for modern Apple-only persistence, or SQLite if exact parity with Android schema is preferred.
- XCTest and XCUITest for unit and UI tests.

**Android**
- Kotlin, Jetpack Compose, AndroidX Navigation, Room, Media3, CameraX, Android Photo Picker, Google Play Services Location.
- JUnit, Robolectric where useful, Espresso/Compose UI tests.

**Shared Project Tooling**
- Separate native app targets in one repository: `apps/ios` and `apps/android`.
- Shared documentation for data model, export format, permission behavior, and acceptance tests.
- CI builds for iOS simulator and Android emulator.
- Numbered app versioning; never use `latest`.

## Test Plan

- Recording: start, pause, resume, stop, save, playback, seek, background/resume behavior, interrupted microphone session.
- Metadata: verify start/end timestamps, timezone, duration, GPS coordinates, accuracy fields, and denied/unavailable location states.
- Photos: capture camera photo, attach library photo, remove attachment, thumbnail generation, permission denied and limited-library states.
- Library: create folders, move memos, search supported fields, delete, restore, permanently delete.
- Export/share: exported bundle contains audio, metadata JSON, and attached photos with stable filenames.
- Excluded features: confirm no UI, settings, menu, shortcut, or command exists for favorites, transcription, editing, speed, skip silence, or enhance recording.
- Device coverage: iPhone compact, iPad split view, Android phone, Android tablet, light/dark mode, dynamic type/text scaling, screen reader labels, offline use, storage-full error.

## Assumptions

- v1 is local-only with no cloud sync, accounts, or server backend.
- “Accurate GPS” means best available device location with accuracy metadata, not guaranteed survey-grade coordinates.
- Photos are attached to the memo record, not embedded inside the audio file.
- The app should resemble Voice Memos behaviorally and structurally, while using platform-appropriate Android UI instead of copying Apple visual chrome exactly.
