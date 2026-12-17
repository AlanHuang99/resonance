# Changelog

All notable changes to Resonance will be documented in this file.

## [0.8.5] - 2026-12-17

### Fixed

- Show why Android could not complete a download, including server and storage errors. Show a separate message when the downloaded file is unavailable.

## [0.8.4] - 2026-12-01

### Fixed

- Resume the current song, position, and queue from Home's Jump back in card. The card offers a featured album when the queue is empty.

## [0.8.3] - 2026-11-09

### Fixed

- Trust CA certificates installed in Android's user certificate store when connecting to a music server.

## [0.8.2] - 2026-11-08

### Fixed

- Keep the lyrics screen open when the server is unavailable and clear previous lyrics when changing tracks.
- Stop playback and show an error when a stream redirects to an unsupported URL, preserving the selected track.

## [0.8.1] - 2026-10-27

### Fixed

- Keep bottom navigation labels on one line at narrow widths and larger text sizes, with an ellipsis when space is limited.

## [0.8.0] - 2026-10-26

### Added

- In-app offline playback with a Downloads library, saved artwork, progress, retry, removal, and account isolation.
- Album, playlist, and artist downloads, plus optional Wi-Fi syncing of favorite songs.
- Android Auto discovery, library browsing, search, and playback through a shared MediaLibraryService.
- System media-card artwork, favorite and repeat actions, and reserved previous/next controls.

### Fixed

- Synchronize the phone's queue and favorite state with external media controllers.
- Report playback from the service so scrobbling also works when a car starts playback.

## [0.7.0] - 2026-09-25

### Added

- Download a song from its menu to `Music/Resonance/Artist/Album`, preserving the original format, with Android download notifications and duplicate detection.

### Fixed

- Keep playback loading with the screen off and retry temporary connection failures without skipping through the queue.
- Make play/pause work while buffering and allow playback to restart after an error or the end of the queue.
- Seek once when releasing the progress slider instead of restarting the stream on every drag movement.
- Use mirrored Compose icons for direction-sensitive song, album, library, and playlist actions.

## [0.6.1] - 2026-06-13

### Changed
- Release builds are now reproducible: pinned R8 to a deterministic version and disabled the non-reproducible baseline profile, so a build from source can be verified against the published APK (for F-Droid)

## [0.6.0] - 2026-06-13

### Added
- Play next and add to queue, from a song's menu or for a whole album or playlist
- Editable play queue: drag to reorder, swipe to remove, and clear
- Artist pages now have a Tracks tab alongside Albums, plus play, shuffle, and loop
- Tap an artist or album name on the album screen or the player to navigate to it

### Changed
- "Play next" now inserts after the current track instead of playing immediately

## [0.5.2] - 2026-06-12

### Changed
- Slimmer top bar and a more compact bottom navigation, leaving more room for content

## [0.5.1] - 2026-06-12

### Fixed
- Pull-to-refresh indicator no longer lingers at the top of Home and Library when idle
- Lyrics screen shows "No lyrics available" instead of a blank page when a track has no lyrics

## [0.5.0] - 2026-06-12

### Added
- Favorite (star) toggle on the album and artist screens
- Artist detail: biography and a similar-artists strip
- Genres tab with a per-genre album grid
- Album library is now a grid with sort options (A–Z, recently added, recently played, most played, random)
- Multi-disc albums are grouped under "Disc N" headers
- Tap a synced lyric line to seek to it
- Pull down to refresh the home feed and the current library tab
- Player gestures: swipe the mini-player up to expand, swipe the full player down to minimize, swipe the album art left/right to change tracks

### Changed
- Search and Settings are now bottom-navigation tabs alongside Home and Library
- The full player opens as a slide-up screen over the bottom bar
- Removed the empty bands at the top and bottom of screens under edge-to-edge layout
- Stored credentials are excluded from cloud backup and device transfer
- F-Droid: omit AGP's DependencyInfoBlock from the APK

## [0.4.0] - 2026-06-12

### Added
- Redesigned home screen with a "jump back in" hero and a shuffle-all action
- New typography using the bundled Space Grotesk and Inter fonts
- New ripple launcher icon with a themed (monochrome) variant
- Redesigned login screen

### Changed
- Rebuilt the UI/playback link on a Media3 `MediaController`; playback position is now a separate flow, so the UI no longer recomposes on every position tick
- Shared, larger image cache and right-sized cover-art requests for faster scrolling
- Release builds now build from source without signing secrets (F-Droid friendly)

### Fixed
- Re-login or server change now takes effect without restarting the app
- Scrobbling now reports plays to the server
- Album art now loads in search results
- Favorite toggle reverts if the server request fails

### Removed
- Local song downloads and the unused on-device cache layer

## [0.3.1] - 2026-04-05

### Changed
- Hardened `PlaybackService` export with `BIND_MEDIA_SESSION_SERVICE`
- Disabled OkHttp HTTP logging in non-debuggable builds
- Refreshed launcher icon foreground

### Fixed
- Reduced playback error loops by pausing after repeated failures
- Improved Compose list performance via better `contentType` hints

### Added
- `signing.properties.example` template for local signing setup

## [0.1.0] - 2025-03-24

### Added
- Initial release
- Subsonic/Navidrome API integration (v1.16.1)
- Music streaming with ExoPlayer / Media3
- Background playback with foreground service and media notifications
- Browse by artists, albums, playlists, and favorites
- Full-text search across artists, albums, and songs
- Full player screen with shuffle, repeat, seek, and favorite controls
- Synced and plain-text lyrics display
- Offline song downloads with progress tracking
- Multi-theme support (Neon Pulse, Aurora, Midnight Ocean, Solar Flare)
- Mini player with playback controls on all screens
- Scrobble reporting
- Gapless playback option
- Cover art loading with caching

### Fixed
- Playback crashes from threading issues (ExoPlayer operations on wrong thread)
- Character encoding issues with non-ASCII usernames and passwords
- ForegroundServiceDidNotStartInTimeException under rapid interactions
- Mini player state lost when app is backgrounded and restored
- Memory leak in position update handler
- ANR risk from blocking calls during dependency injection
