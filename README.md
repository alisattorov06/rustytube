<p align="center">
  <img src="assets/logo.png" width="128" alt="RustyTube logo: Linux video player written in Rust">
</p>

<h1 align="center">RustyTube</h1>

<p align="center"><b>A lightweight YouTube-style video player for Linux, built with Rust and mpv</b></p>

<p align="center">
  <b>English</b> · <a href="README.uz.md">Oʻzbekcha</a>
</p>

<div align="center">

[![Release](https://img.shields.io/github/v/release/alisattorov06/rustytube?label=Release)](https://github.com/alisattorov06/rustytube/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/alisattorov06/rustytube/total?label=Downloads)](https://github.com/alisattorov06/rustytube/releases)
[![Platform](https://img.shields.io/badge/Ubuntu-26.10%20amd64-E95420?logo=ubuntu&logoColor=white)](#requirements)
[![Built with Rust](https://img.shields.io/badge/Built%20with-Rust-b7410e?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Powered by mpv](https://img.shields.io/badge/Powered%20by-mpv-691f69)](https://mpv.io/)

</div>

<p align="center">
  RustyTube is a desktop media player that plays your local videos with the controls<br>
  you already know from YouTube: same layout, same shortcuts, seek previews and autoplay.
</p>

<p align="center">
  <a href="https://github.com/alisattorov06/rustytube/releases/latest"><img src="https://img.shields.io/badge/Download%20.deb-ff0033?style=for-the-badge&logo=debian&logoColor=white" alt="Download RustyTube .deb"></a>
  &nbsp;
  <a href="#keyboard-shortcuts"><img src="https://img.shields.io/badge/Shortcuts-30363d?style=for-the-badge" alt="Keyboard shortcuts"></a>
  &nbsp;
  <a href="https://github.com/alisattorov06/rustytube/issues"><img src="https://img.shields.io/badge/Report%20a%20bug-30363d?style=for-the-badge" alt="Report a bug"></a>
</p>

<p align="center">
  <img src="assets/player.png" width="100%" alt="RustyTube video player on Linux with YouTube-style controls, red progress bar, chapters and seek preview thumbnail">
  <br>
  <sub>Seek preview and chapters while playing a 1080p video.</sub>
</p>

## Install

```bash
wget https://github.com/alisattorov06/rustytube/releases/download/v0.1.0/rustytube_0.1.0_amd64.deb
sudo apt install ./rustytube_0.1.0_amd64.deb
```

`apt` pulls in everything else, including libmpv and FFmpeg. Then open RustyTube from the app menu, or run:

```bash
rustytube video.mkv
rustytube https://example.com/video.mp4
```

To remove it: `sudo apt remove rustytube`.

## Features

| | |
| --- | --- |
| **YouTube-style interface** | Progress bar, volume slider, settings menu, big play button, auto-hiding controls |
| **Seek previews** | Thumbnail, time and chapter name when you hover the progress bar |
| **Chapters** | Markers on the progress bar and the current chapter title |
| **Subtitles** | SRT, ASS, SSA, VTT: embedded, next to the video, or dropped on the window |
| **Playback speed** | 0.25x to 2x |
| **Autoplay** | Continues with the next video in the same folder |
| **View modes** | Miniplayer, theater mode, fullscreen |
| **Audio tracks** | Switch between languages in the settings menu |
| **Loop and frame step** | Repeat a video or move one frame at a time |
| **Hardware decoding** | VAAPI (Intel, AMD) and NVDEC (NVIDIA), with software fallback |
| **Wayland and X11** | Native on both |

## Screenshots

<p>
<b>Settings menu</b><br>
<img src="assets/menu.png" width="100%" alt="RustyTube settings menu with speed, quality, subtitles, audio track, autoplay and loop">
</p>

<p>
<b>Playback speed</b><br>
<img src="assets/speed.png" width="100%" alt="Changing video playback speed in RustyTube from 0.25x to 2x">
</p>

<p>
<b>Subtitles</b><br>
<img src="assets/subtitles.png" width="100%" alt="RustyTube playing an MKV video with subtitles on Linux">
</p>

<p>
<b>Miniplayer</b><br>
<img src="assets/mini.png" width="400" alt="RustyTube miniplayer window">
</p>

<p>
<b>Home screen</b><br>
<img src="assets/home.png" width="100%" alt="RustyTube home screen with drag and drop">
</p>

The interface language is Uzbek. The icons and shortcuts match YouTube, so it is usable without knowing the language.

## Supported formats

RustyTube plays what mpv and FFmpeg can decode. These were tested with this release:

| | |
| --- | --- |
| **Containers** | MKV, MP4, WebM, AVI, MOV, WMV, FLV, MPG, TS, OGV, 3GP |
| **Video codecs** | H.264, H.265 (HEVC), AV1, VP9, VP8, MPEG-4, MPEG-2, ProRes, Theora, WMV, FLV1, H.263 |
| **Audio files** | MP3, FLAC |

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` / `K` | Play or pause |
| `J` / `L` | Back or forward 10 seconds |
| `←` / `→` | Back or forward 5 seconds |
| `↑` / `↓` | Volume |
| `M` | Mute |
| `0` to `9` | Jump to 0% to 90% |
| `Home` / `End` | Start or end of the video |
| `Shift` + `N` / `P` | Next or previous video in the folder |
| `Shift` + `.` / `,` | Faster or slower |
| `.` / `,` | Next or previous frame while paused |
| `C` | Subtitles |
| `F` | Fullscreen (or double-click) |
| `T` | Theater mode |
| `I` | Miniplayer |
| `Ctrl` + `O` | Open a file or URL |

## Memory use

Measured on Ubuntu with Intel Iris Xe graphics and software decoding, playing a 1080p H.264 file: about
120 to 180 MB (PSS), of which 70 to 80 MB is private to the player. The download is 3.4 MB.

## Requirements

- Ubuntu 26.10 on a 64-bit Intel or AMD processor. The package needs glibc 2.43, so older releases cannot install it.
- OpenGL graphics.

## FAQ

<details>
<summary><b>Does RustyTube play YouTube links?</b></summary>
<br>
Links are passed to <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a>, which <code>apt</code> installs as a recommended package.
YouTube links have not been tested in this release. Direct links to video files have.
</details>

<details>
<summary><b>Does it have search, comments or recommendations?</b></summary>
<br>
No. It is a player for your own files, not a YouTube client.
</details>

<details>
<summary><b>How do I turn on hardware decoding on Intel?</b></summary>
<br>
Install the driver with <code>sudo apt install intel-media-va-driver</code>. RustyTube picks it up on the next start.
</details>

<details>
<summary><b>The miniplayer does not stay on top. Why?</b></summary>
<br>
GNOME on Wayland does not let apps keep themselves above other windows. Press <code>Alt</code> + <code>Space</code> and choose <b>Always on Top</b>.
</details>

---

<div align="center">

[Download](https://github.com/alisattorov06/rustytube/releases/latest) &nbsp;·&nbsp;
[Issues](https://github.com/alisattorov06/rustytube/issues) &nbsp;·&nbsp;
[Oʻzbekcha](README.uz.md)

<sub>
This repository hosts the app releases, not the source code.<br>
Built on <a href="https://mpv.io/">mpv</a>, <a href="https://ffmpeg.org/">FFmpeg</a> and <a href="https://github.com/emilk/egui">egui</a>.
Screenshots show <a href="https://durian.blender.org/">Sintel</a>, © Blender Foundation, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a>.<br>
Not affiliated with YouTube or Google.
</sub>

</div>
