<p align="center" dir="ltr">
  🌐 &nbsp; <strong>English</strong> · <a href="docs/pt-PT.md">Português</a> · <a href="docs/es.md">Español</a> · <a href="docs/fr.md">Français</a> · <a href="docs/hi.md">हिन्दी</a> · <a href="docs/ar.md">العربية</a> · <a href="docs/zh-CN.md">简体中文</a> · <a href="docs/bn.md">বাংলা</a> · <a href="docs/ru.md">Русский</a> · <a href="docs/id.md">Bahasa&nbsp;Indonesia</a>
</p>

![VARland · 3D offside analysis for Windows, macOS and Linux. The demo highlights the attacker’s foot beyond the red wall.](docs/images/varland-en.jpg)

[Downloads](#downloads) · [3D demo](#3d-demo) · [Quick start](#quick-start)

Pause at the pass, step through the video frame by frame and rotate the 3D view to see which part of the attacker crosses the line. **Your video stays on your computer.**

**▶ VARland in 30 seconds** · [Landscape 16:9](https://raw.githubusercontent.com/Fradiqueland/varland/main/videos/VARland-2.13.0-16x9-EN.mp4) · [Portrait 9:16](https://raw.githubusercontent.com/Fradiqueland/varland/main/videos/VARland-2.13.0-9x16-EN.mp4)<br>
English audio and subtitles · MP4

## Downloads

Choose one ZIP and extract it completely. **Windows Portable** runs without installation.

<p align="center">
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Windows.zip"><img src="docs/buttons/windows-en.svg" width="244" alt="Download Windows · Installer (ZIP)"></a>
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Windows-Portable.zip"><img src="docs/buttons/portable-en.svg" width="244" alt="Download Portable · Windows · No install (ZIP)"></a>
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Mac-Universal.zip"><img src="docs/buttons/mac.svg" width="244" alt="Download Mac Universal · Intel + Apple silicon (ZIP)"></a>
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Linux.zip"><img src="docs/buttons/linux.svg" width="244" alt="Download Linux · DEB + TAR.GZ (ZIP)"></a>
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Universal.zip"><img src="docs/buttons/universal-en.svg" width="244" alt="Download Universal · All platforms (ZIP)"></a>
  <a href="https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Tutorial.zip"><img src="docs/buttons/tutorial-en.svg" width="244" alt="Download PDF guides · 10 languages (ZIP)"></a>
</p>

[VARland 2.13.0](https://github.com/Fradiqueland/varland/releases/tag/v2.13.0) · [SHA-256](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/SHA256SUMS.txt) · [All releases](https://github.com/Fradiqueland/varland/releases)

<details>
<summary>Which ZIP should I choose?</summary>

- **Windows 10 or 11** — Run the x64 installer on a standard PC. For ARM64 or 32-bit Windows, run Setup. The installation wizard is in Portuguese. The app starts in English.
- **Portable** — Open `VARland.exe` on x64, `VARland-ARM64.exe` on ARM64 or `VARland-x86.exe` on 32-bit Windows.
- **Mac** — Move `VARland.app` to Applications on macOS 11 or later.
- **Linux** — Install the Debian package on Debian or Ubuntu. On other distributions, extract the tar archive and run `./VARland` from its folder.
- **Universal** — Keep the launchers for all three systems together on a USB drive.

**[PDF guides](https://raw.githubusercontent.com/Fradiqueland/varland/main/downloads/VARland-Tutorial.zip)** · English · Português · Español · Français · हिन्दी · العربية · 中文 · বাংলা · Русский · Bahasa Indonesia

</details>

## 3D demo

Move the attacker in the built-in demo. Watch the foot in the white circle as the wall changes from green to red.

| Onside | Offside position |
|:---:|:---:|
| ![Onside · The foot stays behind the line](docs/images/onside-en.jpg) | ![Offside position · The foot crosses the line](docs/images/offside-en.jpg) |

<details>
<summary><strong>▶ Watch the camera rotate around the play</strong></summary>

The camera pauses for five seconds at the line. The pass is frozen so you can inspect the same instant from both sides.

![Animated 3D demo showing the foot crossing the wall](docs/images/rotation.webp)

</details>

## Quick start

1. **Open a clip.** Choose **Automatic → Open video** and select up to 60 seconds of footage. Keep the pass, attacker, defenders and pitch markings in view.
2. **Check the touch.** Review the suggested frame and the ones on either side. Use **Simple** to mark the scene yourself.
3. **Inspect the line.** When a 3D view is available, drag to rotate and zoom in on the highlighted area. Save the image or report before changing clips.

Change languages in **Menu → Language**.

![VARland desktop with camera controls, a 3D wall and a side view of the attacker’s foot](docs/images/desktop-en.jpg)

An offside position alone does not establish an offence. Check involvement in play under [Law 11](https://www.theifab.com/laws/latest/offside/). Occlusion, perspective or an uncertain touch can make the result inconclusive. VARland is an independent experimental tool without FIFA or UEFA certification.

<details>
<summary>Compatibility, privacy and updates</summary>

VARland uses an up-to-date local browser. Video playback and export depend on the system and codecs. The executables have no publisher signature and the Mac app is not notarized. If a launcher is blocked, keep security protections on and open the extracted local `VARland.html` in the portable, Mac, Linux or Universal folder.

Analysis works offline. At startup VARland checks GitHub and npm for updates. To turn this off, clear **Menu → Automatic checks**. Save your work before updating. Compatible libraries ship with the app. Internal updates stay in the current browser profile. Clearing browser data restores the installed version. Download a fresh ZIP for new launchers or another computer.

</details>

---

Created by **[Antonio Fradique](https://AntonioFradique.net)**
