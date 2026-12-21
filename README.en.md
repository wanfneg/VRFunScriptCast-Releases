<div align="center">
    <img src="docs/assets/banner.png" width="100%" alt="VRFunScriptCast">
</div>



<div align="center">

[中文](README.md) | English

![Quest](https://img.shields.io/badge/Quest-3-8A2BE2)
![PICO](https://img.shields.io/badge/PICO-4-3DDC84)
![OpenXR](https://img.shields.io/badge/OpenXR-native-1E90FF)
![GitHub Repo stars](https://img.shields.io/github/stars/wanfneg/VRFunScriptCast-Releases)
![GitHub all releases](https://img.shields.io/github/downloads/wanfneg/VRFunScriptCast-Releases/total)

<p>Native OpenXR VR video player for Android (Quest / PICO)</p>

<img src="docs/assets/home-library-en.jpg" width="96%" alt="Home library" />
<br/>
<img src="docs/assets/player-en.jpg" width="32%" alt="Player" />
<img src="docs/assets/player-browse-en.jpg" width="32%" alt="File browser" />
<img src="docs/assets/player-preset-en.jpg" width="32%" alt="Preset mode" />
<br/>
<img src="docs/assets/player-linkage-en.jpg" width="32%" alt="Linkage control" />
<img src="docs/assets/player-devices-en.jpg" width="32%" alt="Device linking" />
<img src="docs/assets/player-mr-en.jpg" width="32%" alt="Video passthrough" />
<br/>
</div>


<br/>

## Supported platforms

- [x] Meta Quest 3 (Android 14, verified)
- [x] PICO 4 family (runs on real hardware; device / OS differences exist — include your device model and logs when reporting issues)
- [x] PICO Space Pro (eye-gaze + pinch gestures verified on real hardware)
- [x] Single `arm64-v8a` APK, no separate Quest / Pico builds

## Features

- [x] Playback & picture
  - [x] Projection formats: flat / equirectangular 180° / equirectangular 360° / fisheye 180° / fisheye 190° / lens-outline 200° / 220°, switchable during playback
  - [x] Stereo layouts: top-bottom / half-width SBS / full-width SBS / mono
  - [x] VR zoom: angular re-mapping, no distortion while grabbed
  - [x] Speed presets 0.25× / 0.50× / 0.75× / 1.00× / 1.25× / 1.50× / 2.00×, continuous playback, previous / next episode, retry on failure
  - [x] Funscript action heatmap on the seek bar
- [x] Flat-video enhancements
  - [x] Halo / ambient light layers with separate switches and strength; colours follow the video edge in real time, with a soft floor contact shadow
  - [x] 2D-to-3D (experimental, flat-projection mono only; depth and parallax estimated on the headset per frame, video never uploaded; the 3D popover adjusts Depth / Convergence or resets; **off by default**, can be auto-enabled in Settings → Playback defaults)
  - [x] AV1 software fallback (arm64 / Android 10+, 8-bit and 10-bit SDR; used when the platform decoder cannot handle a track or fails)
- [x] Video passthrough (MR)
  - [x] Green / blue / neutral-gray / light-gray chroma key + alpha channel + mask preview
  - [x] Auto-detects the dominant color of the current frame; survives video change / restart
- [x] Scenes & passthrough
  - [x] Default "Citrus Orchard Clear Sky" scene is bundled; the other 7 scenes have previews and download on demand (Poly Haven CC0 HDRIs; 4K ASTC on Quest, 2K WebP fallback elsewhere); one tap to switch to real-environment passthrough
- [x] Network sources & library
  - [x] Play from USB drives / portable SSDs (1.6.4+ reads exFAT / FAT / NTFS directly in user space, so drives PICO 4 refuses to expose also work; hot-plug refresh)
  - [x] Automatic LAN device discovery (experimental; manual sources still work)
  - [x] SMB / WebDAV / DLNA direct LAN streaming, no copying needed
  - [x] Real SMB share enumeration (custom shares included); WebDAV 302 download chains; MP4 interleaved prefetch and high-bitrate buffering
  - [x] Library shortcuts, per-folder scroll memory, three-source state sync
  - [x] Local / network video covers (cover-fill crop, in-memory cache), directory sort & scroll memory, per-file resume
  - [x] External subtitles `.srt` / `.vtt` / `.ass` / `.ssa` / `.smi` / `.sub` auto-loaded (same folder, language/tag suffixes, `Subs` / `Subtitles` subfolders; local / USB / network sources); embedded MKV subtitles (PGS / ASS etc.) with a unified CC toggle
- [x] FunScript sync
  - [x] Script auto-matching (same-name file → local script folder → remote script folder) + manual pick
  - [x] 24 waveform presets + RANDOM shuffle + BOOST; stroke range / speed sliders in real time
  - [x] One-tap emergency stop / boost / idle easing / linkage control
- [x] Device linking (requires a license)
  - [x] BLE toys over Bluetooth
  - [x] TCode / OSR classic Bluetooth SPP and Bluetooth Low Energy direct (OSR2 / SR6 / SSR1 and more; v0.2 / v0.3 / v0.4 selectable; single-axis / 4-axis / 6-axis, multi-axis is a test feature)
  - [x] Intiface Central bridge (Buttplug, compatible with new and legacy servers, hundreds of devices)
  - [x] The Handy (FW4, BLE; motion is beta and drives the device once a script plays; default 0–100 stroke range, custom ranges pending verification)
  - [x] Stroke range / speed limit / invert / OC mode
- [x] Interface & interaction
  - [x] Smoked-glass UI with Sarasa UI SC typography; buffering / seek hints on a world-fixed hint rail
  - [x] Settings → Controller guide: bilingual key-by-key tutorial
  - [x] Laser pointer with dot highlight, trigger to click, B / X to go back
  - [x] Thumbstick flick for ±10s seek, hold to fast seek; thumbstick up/down for zoom
  - [x] Hold grip to drag — move / rotate the playback window freely

<br/>

## Download

Get it from [Releases](https://github.com/wanfneg/VRFunScriptCast-Releases/releases/latest) or install from [SideQuest](https://sidequestvr.com/app/63810).
Single `arm64` APK; same-signature builds upgrade in place. Current **v1.7.1** (~75 MB; one bundled scene, the other 7 downloaded on demand); new versions can be downloaded and installed from inside the app; see Releases for the full bilingual notes.

- **Discord (feedback / testing):** https://discord.com/invite/fXKaVbn4NF
- **QQ group (feedback, China):** 1059840400
- **In-app report:** Settings → About → Report a problem — pick the problem types and get a log bundle in one tap

See the **[User Guide](docs/user-guide.en.md)** for details (known limitations / features / install / quick start / FAQ).

<br/>

## Sponsor & License

Playback, file browsing, network sources — **everything is free, forever**.
Only **device linking** (BLE / The Handy / TCode / Intiface) needs a one-time license: **lifetime, one code per headset, no subscription**.

| Region | Platform | Payment | Price | Link |
|---|---|---|---|---|
| Mainland China | Afdian | Alipay / WeChat | ¥30 | https://afdian.com/item/92b5f30edd1c11f1ad7d52540025c377 |
| Everywhere else | Ko-fi | PayPal / card | $9.99 | https://ko-fi.com/s/4bcd6114c5 |

**How to activate**: in-headset Settings → Activation → paste your order ID → tap Claim.
After changing devices or factory-resetting your headset, send your order ID to get it re-bound.

**ServeU (抚物) device owners**: activation is **free** — power on the device, keep it near the headset and tap "Activate via device" in Settings → Activation. It verifies automatically, no order ID needed. QQ `2831691505` remains a fallback contact.

<br/>

## Disclaimer

This project is developed by an individual out of personal interest. It does not provide, index, or contain any pirated or cracked content.
Do not resell the APK; credit the source when re-sharing.

Thanks for using it

<br/>

## Acknowledgements

- [Khronos OpenXR-SDK](https://github.com/KhronosGroup/OpenXR-SDK) (Apache-2.0)
- [Media3 / ExoPlayer](https://github.com/androidx/media)
- Kotlin / Jetpack Compose
- etc.

<br/>
<br/>
<br/>

## Star History

<a href="https://star-history.com/#wanfneg/VRFunScriptCast-Releases&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=wanfneg/VRFunScriptCast-Releases&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=wanfneg/VRFunScriptCast-Releases&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=wanfneg/VRFunScriptCast-Releases&type=Date" />
 </picture>
</a>
