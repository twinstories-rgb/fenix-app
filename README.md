# FENIX

![FENIX playing a song in the Now Playing view](images/01-fenix-hero.jpg)

A Liquid Glass music and video player for Windows, with live radio and TV.

**[Download the latest version](https://github.com/twinstories-rgb/fenix-app/releases/latest)** (Windows 64-bit)

## Features

- Music and video library with artwork, playlists, synced lyrics and subtitles
- Equalizer, crossfade and gapless playback
- Audio visualizer, Cinema Mode and a floating Mini Player
- Live radio by genre and country, and live TV by category and country
- Your own M3U, M3U8 and PLS playlists
- AVI, WMA, AIFF, MKV and other formats through the included FFmpeg

## Screenshots

| | |
| --- | --- |
| [![Music library](images/02-library.jpg)](images/02-library.jpg)<br>Music library | [![Synced lyrics](images/03-lyrics.jpg)](images/03-lyrics.jpg)<br>Synced lyrics |
| [![Visualizer](images/04-visualizer.jpg)](images/04-visualizer.jpg)<br>Visualizer | [![Radio by category](images/05-radio.jpg)](images/05-radio.jpg)<br>Radio by category |
| [![Cinema Mode](images/06-cinema.jpg)](images/06-cinema.jpg)<br>Cinema Mode | [![Mini Player styles](images/07-mini-player.jpg)](images/07-mini-player.jpg)<br>Mini Player styles |

The songs, artwork, film and stations shown are demo content.

## Install

1. Open the [latest release](https://github.com/twinstories-rgb/fenix-app/releases/latest) and download the `FENIX-Setup` file.
2. Run it. The installer isn't code-signed, so Windows SmartScreen may warn. Choose **More info**, then **Run anyway**.

Each release lists the SHA-256 of its installer, so you can check your download.

## Radio and TV

Stations come from [Radio Browser](https://www.radio-browser.info) and the public [iptv-org](https://github.com/iptv-org/iptv) list. FENIX doesn't host any stream. Some stations may be offline or unavailable in your country.

## About this repository

This repository holds the app downloads only. The "Source code" links that GitHub adds to every release contain just this README and its images.

## Third-party software

FENIX includes **FFmpeg 6.1.1** (`ffmpeg.exe`, essentials build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) as a separate program. FFmpeg is licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html). Its license text is installed with FENIX in `resources\ffmpeg\LICENSE`, and its source code is at [FFmpeg commit e38092ef93](https://github.com/FFmpeg/FFmpeg/commit/e38092ef93).

FENIX is built with Electron. The Electron and Chromium licenses are installed with the app.