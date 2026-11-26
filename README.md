# Luma Music — Android source

A custom Android music player built with Kotlin, Jetpack Compose and AndroidX Media3/ExoPlayer.

## Features in this source

### Player and library
- Import multiple audio files from Android's system document picker.
- Local playback with ExoPlayer: play/pause, seek, previous/next and a queue.
- Liked tracks and imported-file list persisted with SharedPreferences.
- Mini library, player screen, home and search tabs.

### Search and music sources
- **YouTube Music InnerTube WEB_REMIX search**: unofficial/private metadata endpoint used to retrieve song title, artist, thumbnail metadata and video ID. Selecting a result opens its YouTube Music watch page externally. This app does **not** extract, proxy, download or directly play YouTube audio.
- **Internet Archive Advanced Search + metadata endpoints**: finds audio items and selects a compatible audio file when the metadata indicates a Creative Commons or Public Domain license. The resulting HTTPS audio URL is played in-app by ExoPlayer. License metadata is supplied by uploaders and is not independently guaranteed; verify rights before reuse.
- Both source integrations can be independently enabled/disabled in Settings.

### Settings
- Themes: AMOLED, Midnight, Dark, Ocean, Purple and Rose.
- Audio quality cap: Auto, Low (96 kbps), High (256 kbps), Very High (320 kbps). This sets ExoPlayer's maximum audio bitrate where the source exposes selectable tracks; it cannot improve a low-bitrate source or force a server to provide a particular quality.
- Source toggles for YouTube Music search and Internet Archive streaming.

## APIs / endpoints

| Source | Endpoint | Purpose | Status |
|---|---|---|---|
| YouTube Music InnerTube | `https://music.youtube.com/youtubei/v1/search` | Search metadata via WEB_REMIX client | Unofficial; may break; no in-app YouTube playback |
| Internet Archive | `https://archive.org/advancedsearch.php` | Search audio items | Public endpoint |
| Internet Archive | `https://archive.org/metadata/{identifier}` | Read item metadata and file list | Public endpoint |
| Internet Archive file delivery | `https://archive.org/download/{identifier}/{filename}` | Direct progressive audio playback | Public HTTPS file URL; availability varies |

No API keys are embedded. No private credentials are required by these endpoints. The YouTube endpoint is undocumented and may change without notice.

## Build APK on GitHub from a phone

A GitHub Actions workflow is included at `.github/workflows/build-apk.yml`.

1. Create a new repository on https://github.com (for example `LumaMusic`).
2. Upload the **contents** of this project ZIP to the repository root. Make sure the `.github/workflows/build-apk.yml` file is included; GitHub's upload interface may hide dot-folders, so enable hidden files or upload the workflow separately if needed.
3. Open the repository's **Actions** tab.
4. Select **Build Luma Music APK** and press **Run workflow**. A push to `main` also starts a build.
5. When the run succeeds, open the run summary and download the `LumaMusic-debug-apk` artifact. Extract it on your phone and install the APK. Android may ask you to allow installs from that browser/file manager.

The workflow provisions JDK 17, Android SDK 35 and Gradle 8.9 on a GitHub-hosted runner. The APK is a debug-signed APK, suitable for testing, not a production release. A release build should use a private signing key stored as GitHub Actions secrets.

## Technical details
- Namespace/application ID: `com.luma.music`
- Kotlin 2.0.21, Android Gradle Plugin 8.7.3, Gradle 8.9
- compile/target SDK 35; minimum SDK 26
- AndroidX Media3 ExoPlayer 1.5.1
- Jetpack Compose Material 3

## Limitations / transparency
- This source has not been built or device-tested in the current environment. Use the GitHub Actions workflow to perform the actual Android build; fix any reported build errors before treating the APK as verified.
- No direct YouTube audio streaming is included. YouTube Music search results are metadata only and open externally. This avoids extracting or redistributing streams from an unofficial endpoint.
- Internet Archive results depend on item metadata, file availability and codec support. The app filters for license indicators, but the uploader's rights statement may be inaccurate. Respect each item's license and applicable law.
- Background playback/media-session notification and Android Auto integration are not yet implemented.
- This is an independent project and is not affiliated with Google, YouTube or the Internet Archive.
