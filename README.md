<div align="center">

<img src="docs/banner.svg" alt="AloAva — Light & Shadow" width="100%" />

<img src="docs/logo.jpg" alt="AloAva Logo" width="190" style="border-radius: 24px;" />

# AloAva (আলো-আভা)

**A local-first, desktop-class Android video editor — built in C++17, OpenGL ES 3.0 & Google Oboe.**  
*No watermarks. No accounts. No cloud uploads. No forced ads.*

<p>
  <a href="https://github.com/debnathsuman04/aloava-privacy/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-F5A623?style=for-the-badge&logo=android&logoColor=black" alt="Download Latest APK" height="44" />
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/debnathsuman04/aloava-privacy">
    <img src="https://img.shields.io/badge/GET_IT_ON-OBTAINIUM-8E7CFF?style=for-the-badge&logo=github&logoColor=white" alt="Get it on Obtainium" height="44" />
  </a>
</p>

[![Latest Release](https://img.shields.io/github/v/release/debnathsuman04/aloava-privacy?style=flat-square&color=F5A623)](https://github.com/debnathsuman04/aloava-privacy/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/debnathsuman04/aloava-privacy/total?style=flat-square&color=00C896)](https://github.com/debnathsuman04/aloava-privacy/releases)
[![Privacy](https://img.shields.io/badge/Media_Processing-100%25_On--Device-00C896?style=flat-square)](PRIVACY_POLICY.md)
[![Android](https://img.shields.io/badge/Android-8.0%2B_(arm64_%7C_armv7)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/debnathsuman04/aloava-privacy/releases)
[![Engine](https://img.shields.io/badge/Engine-C%2B%2B17_%7C_OpenGL_ES_3.0_%7C_Oboe-8E7CFF?style=flat-square)](#native-engine-pipeline)

[Highlights](#highlights) • [Screenshots](#screenshots) • [Comparison](#how-aloava-compares) • [Architecture](#native-engine-pipeline) • [Install](#installation) • [Privacy](PRIVACY_POLICY.md)

</div>

---

## Why AloAva?

**AloAva** comes from the Bengali words **আলো-আভা** (*Light & Shadow*)—the quiet foundation of every photograph and film frame.

Most mobile video editors put you in a corner: pay a steep monthly subscription, live with a watermark, or upload your private footage and voice to someone else's cloud just to get captions or background removal.

AloAva takes a different route. Every frame, shader, audio bus, and AI model runs directly on your phone. Core editing is free with **zero watermarks and no forced pop-ups**. Advanced export tiers are available through **AloAva Pro**—or you can unlock a single export by watching one optional rewarded ad.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%"><h3>100% Local</h3><sub>On-Device Media &amp; AI</sub></td>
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
      Native C++ 3-level Gaussian pyramid KLT tracker with forward-backward occlusion rejection, 4-point RANSAC homography, and inverse-homography perspective projection in OpenGL ES 3.0—live in preview and MP4 export.
    </td>
    <td width="50%" valign="top">
      <h3>🌊 2-Pass GPU Optical-Flow</h3>
      GLSL ES 3.00 coarse-to-fine dense motion estimation (<code>RGBA16F</code> flow FBO) with bidirectional occlusion-aware warping and automatic scene-cut bypass for smooth slow motion.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 On-Device Neural AI Suite</h3>
      Run <code>whisper.cpp</code> captions, <code>PP-MattingV2</code> background cutout, <code>Depth Anything V2</code> depth effects, <code>GTCRN</code> speech denoising, <code>Beat This!</code> beat detection, <code>Silero VAD</code> silence trim, and Face-Track Privacy Blur—all locally, with zero cloud uploads.
    </td>
    <td width="50%" valign="top">
      <h3>📈 Motion Curves &amp; Keyframes</h3>
      Interactive cubic Bezier graph editor with overshoot support, keyframe stepping, and magnetic canvas snapping for smooth, custom-eased motion on clips and overlays.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎚️ Broadcast Audio &amp; Voiceover</h3>
      Google Oboe C++ DSP engine with 5-band parametric EQ, auto-ducking, on-device voiceover recording, 1-tap <b>Trim Silences</b>, and true <b>-14 LUFS</b> loudness normalization.
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Desktop NLE Interchange</h3>
      Export timelines to <code>.otio</code>, <code>.edl</code>, <code>.fcpxml</code>, and Rough-Cut JSON—assemble on Android, then finish in DaVinci Resolve, Premiere Pro, or Final Cut Pro.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Cinema Color, Masks &amp; Custom GLSL</h3>
      Import custom <code>.cube</code> 3D LUTs and custom GLSL transitions, stack adjustment layers, and shape grades with 7-shape Power-Window masks.
    </td>
    <td width="50%" valign="top">
      <h3>⚡ 720p Edit Proxies &amp; Beat-Sync</h3>
      Scrub heavy 4K/VFR footage smoothly with automatic full-resolution swap on export, plus neural beat detection and 1-tap <b>Beat Cut</b>.
    </td>
  </tr>
</table>

---

## How AloAva Compares

| Feature | **AloAva v4.0.3** | CapCut | LumaFusion | VN Editor | Premiere Mobile |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **No Watermark on Free Tier** | ✅ Clean | ❌ Watermark | 💰 Paid App | ✅ Clean | ✅ Clean |
| **100% On-Device AI (Captions/Cutout/Denoise)** | ✅ Local | ❌ Cloud | ⚠️ Limited | ❌ Cloud | ❌ Cloud |
| **3D Planar Tracking & Corner-Pin** | ✅ C++ KLT/RANSAC | ⚠️ 2D Only | ❌ No | ❌ No | ❌ No |
| **2-Pass GPU Optical-Flow Slow-Mo** | ✅ GLSL `RGBA16F` | ⚠️ Pro Only | ❌ No | ❌ No | ❌ No |
| **-14 LUFS Mastering & GTCRN Denoise** | ✅ Native DSP/ONNX | ❌ No | ⚠️ Manual | ❌ No | ⚠️ Basic |
| **Desktop NLE Export (`.otio`/`.edl`/`.fcpxml`)** | ✅ Included | ❌ No | 💰 Paid | ❌ No | ❌ No |
| **720p Edit Proxies** | ✅ Included | ❌ No | ❌ No | ❌ No | ❌ No |

---

## Native Engine Pipeline

```mermaid
flowchart LR
    A[MediaCodec Hardware Decode] --> B[OpenGL ES 3.0 GlEngine]
    C[C++ KLT + RANSAC Tracker] --> B
    D[On-Device ONNX / MediaPipe AI] --> B
    B --> E[2-Pass RGBA16F Optical Flow & 3D LUTs]
    E --> F[Hardware H.264 / HEVC MP4 Export]
    G[Oboe C++ Audio DSP: 5-Band EQ, GTCRN & -14 LUFS] --> F
    H[Whisper.cpp Offline Captions] --> B
```

---

## Installation

1. **Direct APK:** Tap **Download Latest APK** above or visit [GitHub Releases](https://github.com/debnathsuman04/aloava-privacy/releases/latest) (Android 8.0+, `arm64-v8a` & `armeabi-v7a`).
2. **Auto-Updates via Obtainium:** Tap **Get it on Obtainium** above, or add `[https://github.com/debnathsuman04/aloava-privacy](https://github.com/debnathsuman04/aloava-privacy)` in Obtainium.

---

## Recent Milestones

- [x] **v3.3.0** — In/Out range export, `-14 LUFS` mastering, 1-tap Trim Silences, 720p proxies, `.otio`/`.edl` export, Beat Cut
- [x] **v3.5.0** — 3D Planar Motion Tracking (C++ KLT + RANSAC), 2-Pass GPU Optical-Flow Slow-Mo, Offline AI Auto-Reframe
- [x] **v4.0.3** — Full on-device ONNX AI suite (GTCRN, Depth Anything V2, Beat This!, Silero VAD, Face-Track Blur), Bezier Motion Curve editor, Custom GLSL transitions, FCPXML export, and stability hardening across tracking, undo history, and export flows

---

## Technical Specs & FAQ

<details>
<summary><b>📦 Supported Formats, Codecs &amp; Requirements</b></summary>
<br />

- **Android Version:** Android 8.0 (API 26) or higher (`arm64-v8a` & `armeabi-v7a`)
- **Video Export:** Hardware `MediaCodec` H.264 (AVC) & H.265 (HEVC), up to 4K 60fps
- **Color & FX:** `.cube` 3D LUTs, custom GLSL transitions, adjustment layers, 7-shape Power-Window masks
- **Audio Engine:** Google Oboe C++ DSP, 5-band parametric EQ, GTCRN neural speech denoiser, auto-ducking, `-14 LUFS` mastering, on-device voiceover
- **NLE Interchange:** OpenTimelineIO (`.otio`), CMX 3600 (`.edl`), Final Cut Pro (`.fcpxml`), and Rough-Cut JSON

</details>

<details>
<summary><b>❓ Frequently Asked Questions</b></summary>
<br />

- **Does AloAva upload my videos or voice to the cloud?**  
  Never. All editing, rendering, voiceover recording, and AI models run locally on your device. See our [Privacy Policy](PRIVACY_POLICY.md) for full details.
- **How does AloAva handle free vs. Pro features?**  
  Core editing and local AI tools are free with no watermarks and no forced pop-up ads. Advanced export options are unlocked with AloAva Pro, or you can watch one optional rewarded ad to unlock a single export.
- **Can I finish my AloAva edit on desktop?**  
  Yes. Export your timeline as `.otio`, `.edl`, or `.fcpxml` and open it in DaVinci Resolve, Premiere Pro, or Final Cut Pro.

</details>

---

## Star History

<a href="https://starchart.cc/debnathsuman04/aloava-privacy">
  <img src="https://starchart.cc/debnathsuman04/aloava-privacy.svg?variant=adaptive" alt="AloAva Star History" width="100%" />
</a>

---

## Credits

Crafted by **Suman Debnath** — **SuPra Studios**.  
*AloAva (আলো-আভা) — Light & Shadow.*
