<div align="center">

<img src="docs/banner.svg" alt="AloAva — Light & Shadow" width="100%" />




<img src="docs/logo.jpg" alt="AloAva Logo" width="190" style="border-radius: 24px;" />

# AloAva (আলো-আভা)

**The 100% offline, desktop-class Android video editor — built in C++ & OpenGL ES 3.0.**  
*No watermarks. No subscriptions. No accounts. No cloud uploads. Ever.*

<p>
  <a href="https://github.com/debnathsuman04/aloava-privacy/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-F5A623?style=for-the-badge&logo=android&logoColor=black" alt="Download Latest APK" height="44" />
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/debnathsuman04/aloava-privacy">
    <img src="https://img.shields.io/badge/GET_IT_ON-OBTAINIUM-8E7CFF?style=for-the-badge&logo=github&logoColor=white" alt="Get it on Obtainium" height="44" />
  </a>
</p>

[![Latest Release](https://img.shields.io/github/v/release/debnathsuman04/aloava?style=flat-square&color=F5A623)](https://github.com/debnathsuman04/aloava-privacy/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/debnathsuman04/aloava-privacy/total?style=flat-square&color=00C896)](https://github.com/debnathsuman04/aloava-privacy/releases)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline%20%E2%80%A2%20Zero%20Cloud-00C896?style=flat-square)](#privacy--philosophy)](https://github.com/debnathsuman04/aloava-privacy/releases)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(arm64%20%7C%20armv7)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/debnathsuman04/aloava-privacy/releases)
[![Engine](https://img.shields.io/badge/Engine-C%2B%2B17%20%7C%20OpenGL%20ES%203.0%20%7C%20Oboe-8E7CFF?style=flat-square)](#native-engine-pipeline)

[Features](#highlights) • [Screenshots](#screenshots) • [Comparison](#how-aloava-compares) • [Architecture](#native-engine-pipeline) • [Install](#installation)

</div>

---

## What is AloAva?

**AloAva** comes from the Bengali words **আলো-আভা** (*Light & Shadow*)—the very essence of every photograph and film frame.

Most mobile editors force a painful trade-off: pay $10–$20/month subscriptions, accept watermarks, or upload your private footage and voice to cloud servers. **AloAva** brings desktop-grade cinema engineering natively to Android—100% on-device, with zero paywalls and zero telemetry.


<div align="center">
  <table>
    <tr>
      <td align="center" width="25%"><h3>0%</h3><sub>Cloud Uploads &amp; Telemetry</sub></td>
      <td align="center" width="25%"><h3>4K 60fps</h3><sub>Hardware H.264 / HEVC Export</sub></td>
      <td align="center" width="25%"><h3>-14 LUFS</h3><sub>Broadcast Audio Mastering</sub></td>
      <td align="center" width="25%"><h3>3D KLT</h3><sub>Native C++ Planar Tracking</sub></td>
    </tr>
  </table>
</div>

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="docs/screenshots/home.jpg" width="200" alt="AloAva Home" /><br /><sub><b>Home &amp; Projects</b></sub></td>
      <td align="center"><img src="docs/screenshots/timeline.jpg" width="200" alt="Multi-Track Timeline" /><br /><sub><b>Multi-Track Timeline</b></sub></td>
      <td align="center"><img src="docs/screenshots/tracking.jpg" width="200" alt="3D Planar Tracking" /><br /><sub><b>3D Planar Tracking</b></sub></td>
      <td align="center"><img src="docs/screenshots/about.jpg" width="200" alt="About AloAva" /><br /><sub><b>AloAva (আলো-আভা)</b></sub></td>
    </tr>
  </table>
</div>

---

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 3D Planar Motion Tracking</h3>
      Native C++ 3-level Gaussian pyramid KLT tracker with forward-backward occlusion rejection, 4-point RANSAC homography, and true inverse-homography 3D perspective projection in OpenGL ES 3.0—live in preview &amp; MP4 export.
    </td>
    <td width="50%" valign="top">
      <h3>🌊 2-Pass GPU Optical-Flow</h3>
      Real-time GLSL ES 3.00 coarse-to-fine dense motion estimation (<code>RGBA16F</code> flow FBO) paired with bidirectional occlusion-aware warping and automatic scene-cut bypass for buttery slow-mo.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎥 Offline AI Auto-Reframe</h3>
      On-device MediaPipe subject detection with 16-bin luma scene-cut snapping, critically damped spring camera solver, and editable keyframes—zero cloud uploads.
    </td>
    <td width="50%" valign="top">
      <h3>💬 Whisper Captions &amp; AI Cutout</h3>
      100% local <code>whisper.cpp</code> speech-to-text subtitles and <code>PP-MattingV2</code> neural background removal for PiP &amp; layered compositing. Works completely offline.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎚️ Broadcast Audio Mastering</h3>
      Google Oboe C++ DSP engine featuring 5-band parametric EQ, auto-ducking, 1-tap <b>Trim Silences</b>, and true <b>-14 LUFS</b> loudness normalization with zero peak clipping.
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Desktop NLE Interchange</h3>
      Export timelines with audio tracks to <code>.otio</code>, <code>.edl</code>, and JSON—rough-cut on Android, then finish in DaVinci Resolve, Premiere Pro, or Final Cut Pro.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 720p Proxies &amp; Beat-Sync</h3>
      Smooth scrubbing on heavy 4K/VFR footage with automatic full-res export swap, plus automatic beat detection and 1-tap <b>Beat Cut</b>.
    </td>
    <td width="50%" valign="top">
      <h3>🎨 Cinema Color &amp; Zero Catches</h3>
      Custom <code>.cube</code> 3D LUTs, adjustment layers, GPU seam transitions, hardware H.264/HEVC 4K60 export—with <b>no watermarks, no subscriptions, and no ads</b>.
    </td>
  </tr>
</table>

---

## How AloAva Compares

| Feature | **AloAva v3.5.0** | CapCut | LumaFusion | VN Editor | Premiere Mobile |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **No Watermark / No Subscription** | ✅ 100% Free | ❌ Paywall | 💰 $29.99+ | ✅ Free | ✅ Free |
| **100% Offline AI (Captions/Cutout)** | ✅ Local | ❌ Cloud | ⚠️ Limited | ❌ Cloud | ❌ Cloud |
| **3D Planar Tracking & Corner-Pin** | ✅ C++ KLT/RANSAC | ⚠️ 2D Only | ❌ No | ❌ No | ❌ No |
| **2-Pass GPU Optical-Flow Slow-Mo** | ✅ GLSL `RGBA16F` | ⚠️ Pro Only | ❌ No | ❌ No | ❌ No |
| **AI Auto-Reframe (Offline)** | ✅ MediaPipe | ⚠️ Pro Only | ❌ No | ❌ No | ⚠️ Limited |
| **-14 LUFS Broadcast Mastering** | ✅ Native DSP | ❌ No | ⚠️ Manual | ❌ No | ⚠️ Basic |
| **Desktop NLE Export (`.otio`/`.edl`)** | ✅ Included | ❌ No | 💰 Paid | ❌ No | ❌ No |
| **720p Edit Proxies** | ✅ Included | ❌ No | ❌ No | ❌ No | ❌ No |

---

## Native Engine Pipeline

```mermaid
flowchart LR
    A[MediaCodec Hardware Decode] --> B[OpenGL ES 3.0 GlEngine]
    C[C++ KLT + RANSAC Tracker] --> B
    D[Offline AI: MediaPipe & PP-MattingV2] --> B
    B --> E[2-Pass RGBA16F Optical Flow & 3D LUTs]
    E --> F[Hardware H.264 / HEVC MP4 Export]
    G[Oboe C++ Audio DSP: 5-Band EQ & -14 LUFS] --> F
    H[Whisper.cpp Offline Captions] --> B
```

---

## Installation

1. **Direct APK:** Tap **Download Latest APK** above or open [GitHub Releases](https://github.com/debnathsuman04/aloava-privacy/releases/latest) and install `AloAva-v3.5.0-release.apk` (Android 8.0+).
2. **Auto-Updates via Obtainium:** Tap **Get it on Obtainium** above, or paste `[https://github.com/debnathsuman04/aloava](https://github.com/debnathsuman04/aloava-privacy)` into Obtainium.

---

---

## Roadmap

- [x] **v3.3.0** — In/Out range export, `-14 LUFS` mastering, 1-tap Trim Silences, 720p proxies, `.otio`/`.edl` export, Beat Cut
- [x] **v3.5.0** — 3D Planar Motion Tracking (C++ KLT + RANSAC), 2-Pass GPU Optical-Flow Slow-Mo, Offline AI Auto-Reframe
- [x] **v3.5.0** — Multi-chipset GPU QA (Adreno/Mali), UI decluttering, LUT preset pack & faster proxy generation

---

## Technical Specs & FAQ

<details>
<summary><b>📦 Supported Formats, Codecs &amp; Requirements</b></summary>
<br />

- **Android Version:** Android 8.0 (API 26) or higher (`arm64-v8a` & `armeabi-v7a`)
- **Video Export:** Hardware `MediaCodec` H.264 (AVC) & H.265 (HEVC), up to 4K 60fps
- **Color Grading:** `.cube` 3D LUTs, adjustment layers, GPU shader color pipeline
- **Audio Engine:** Google Oboe C++ DSP, 5-band parametric EQ, auto-ducking, `-14 LUFS`
- **NLE Interchange:** OpenTimelineIO (`.otio`), CMX 3600 (`.edl`), and JSON project export

</details>

<details>
<summary><b>❓ Frequently Asked Questions</b></summary>
<br />

- **Is AloAva really 100% free with no watermarks?**  
  Yes. No watermarks, no subscriptions, no ads, and no account required.
- **Does AI Auto-Captions or Background Removal need internet?**  
  No. `whisper.cpp`, `MediaPipe`, and `PP-MattingV2` run completely on-device.
- **Can I finish my AloAva edit on PC?**  
  Yes. Export your timeline as `.otio` or `.edl` and open it directly in DaVinci Resolve, Premiere Pro, or Final Cut Pro.

</details>

---

## Star History

<a href="https://starchart.cc/debnathsuman04/aloava-privacy">
  <img src="https://starchart.cc/debnathsuman04/aloava.svg?variant=adaptive" alt="AloAva Star History" width="100%" />
</a>

---

## Credits

Crafted by **Suman Debnath** — **SuPra Studios**.  
*AloAva (আলো-আভা) — Light & Shadow.*
