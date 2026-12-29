<p align="center">
  <img src="https://raw.githubusercontent.com/nauapps/nau-video-download/main/src-tauri/icons/icon.png" alt="NAU Video Downloader logo" width="128">
</p>

<h1 align="center">NAU Video Downloader</h1>

<p align="center">A Windows desktop app for downloading online videos and audio, managing download jobs, and creating local SRT transcripts with Whisper.</p>

<p align="center">
  <a href="https://github.com/nauapps/nau-video-downloader-releases/releases/latest">Download latest release</a> ·
  <a href="https://github.com/nauapps/nau-video-downloader-releases/releases">View all releases</a> ·
  <a href="https://github.com/nauapps/nau-video-download">Source repository</a>
</p>

## Interface preview

<p align="center">
  <img src="https://raw.githubusercontent.com/nauapps/nau-video-download/main/docs/planning/assets/settings-redesign-v1.png" alt="NAU Video Downloader Settings interface" width="960">
</p>

## What it does

- Download video or MP3 audio from supported social and video sources.
- Inspect available media formats and choose the quality for each item.
- Manage multiple downloads with progress, retry, cancellation, and queue controls.
- Keep a local history of completed downloads and open the output folder quickly.
- Convert local MP4 or MP3 files into timestamped SRT subtitles with Whisper.
- Choose the Whisper model and transcription language from Settings. Automatic language detection is available by default.
- Keep transcription processing on the local machine. The app does not upload your media to a cloud transcription service.

## Getting started

1. Download the Windows installer from the [latest release](https://github.com/nauapps/nau-video-downloader-releases/releases/latest).
2. Install and launch **NAU Video Downloader**.
3. Set the download folder in **Settings**.
4. For transcription, open **Settings**, choose a Whisper model, and download it before opening **Transcript**.
5. Use **Transcript** to select an MP4 or MP3 file, choose the language for that file, and create an SRT transcript.

Whisper models are downloaded on demand and are not bundled in the installer. This keeps the installer smaller and lets you choose which model to store locally.

## System support

- Windows x64
- Desktop installation through the NSIS installer
- Internet access is required for online downloads, application updates, and first-time Whisper model downloads

## Releases

This repository contains signed Windows release artifacts and updater metadata for NAU Video Downloader. The application source code and development documentation are maintained in the [source repository](https://github.com/nauapps/nau-video-download).

Each published release includes the Windows installer, its updater signature, and `latest.json` for the in-app updater.

## License and third-party software

The application bundles and uses third-party software including yt-dlp and FFmpeg. See the notices included with each release and the source repository for licensing details.