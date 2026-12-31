# SindhSound for Android

A native Android music-link organiser and authorized direct-audio downloader.

## What works
- Paste one URL or a batch of URLs (one per line), and receive links shared from other apps.
- Recognises YouTube, YouTube Music, Spotify, SoundCloud, Apple Music, Facebook, Instagram, TikTok, Bandcamp and Deezer as platform links. These open using Android's app/link handling.
- Downloads direct HTTP(S) audio files with these extensions: MP3, M4A, AAC, WAV, OGG/OGA, FLAC and OPUS.
- Imports local `.m3u` and `.pls` playlist files, and expands remote `.m3u` / `.pls` playlist URLs. Entries must be absolute HTTP(S) direct-audio URLs or resolvable relative URLs in a remote playlist.
- Uses Android DownloadManager for background downloads and notifications. Files are saved under `Music/SindhSound/`.
- Keeps local download history and packages completed downloads into a ZIP through Android's Save dialog.

## Important source limitations
A YouTube, YouTube Music, Spotify, SoundCloud or social-platform page URL is not a direct audio file. SindhSound opens these pages in the official app/browser; it does not bypass DRM, login, subscription, stream encryption, or platform restrictions and does not extract protected streams. A streaming-platform playlist page is not an M3U/PLS file and cannot be expanded by this app.

MP3 files are saved as MP3. Other supported audio formats are saved in their original format. This build does not transcode M4A/AAC/OGG/FLAC into MP3.

Use the downloader only for files you own, have permission to download, or that the source explicitly makes downloadable.
