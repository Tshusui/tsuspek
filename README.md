<div align="center">

# TSUSPEK

**Acoustic Spectrum Analyser for Android — Spek-style spectrograms with DSD64–DSD512 & Hi-Res support.**

Part of the **Mysivate** ecosystem by [Tshusui](https://tshusui.github.io/)

[![Latest Release](https://img.shields.io/github/v/release/Tshusui/tsuspek?style=for-the-badge&color=6750A4)](https://github.com/Tshusui/tsuspek/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Tshusui/tsuspek/releases)
[![Engine](https://img.shields.io/badge/Engine-Mysivate%20Core%20V5-E5223B?style=for-the-badge)](https://tshusui.github.io/)
[![Offline](https://img.shields.io/badge/100%25-Offline%20%7C%20No%20Ads-1F2937?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-4B5563?style=for-the-badge)](LICENSE)

[**Download Latest APK**](https://github.com/Tshusui/tsuspek/releases/latest) · [**Report an Issue**](https://github.com/Tshusui/tsuspek/issues) · [**Website**](https://tshusui.github.io/)

</div>

---

## Preview

<!-- Upload your screenshots to /assets and remove the HTML comment tags below -->
<!--
<p align="center">
  <img src="assets/portrait.png" alt="tsuspek Portrait" width="260" />
  <img src="assets/landscape.png" alt="tsuspek Full Screen Landscape" width="520" />
</p>
-->

> **Tip:** Tap **Full Screen** in the bottom-left corner to inspect wide spectrograms in immersive landscape mode, or tap **Save** to render a clean `1920×1080` PNG without UI overlays.

---

## Features

- **Spek-Grade STFT / FFT DSP:** Radix-2 Cooley-Tukey FFT (`W = 2048`, **Hann** window), calibrated to the `0 dB` to `-120 dB` dBFS range with the classic Spek Windows color palette on a pure `#000000` canvas.
- **Native DSD64 – DSD512 Analysis:** Direct `.dsf` and `.dff` decoding using multistage 64-bit floating-point FIR decimation (`176.4 kHz` for DSD64, `352.8 kHz` for DSD128–DSD512) to preserve ultrasonic noise-shaping curves.
- **Memory-Bounded Streaming:** Processes multi-gigabyte Hi-Res, WavPack, DSD512, and DVD-Audio files in constant RAM without loading full PCM tracks into memory.
- **Interactive Inspection:** Pinch-to-zoom up to `12x`, pan across time and frequency with dynamically recalculated axes, double-tap to reset, and switch to **Full Screen Landscape**.
- **Independent High-Res PNG Export:** Renders a `1920×1080` Spek-style PNG directly via Android Canvas (with 2-line `INFO FILE`, frequency axis, time axis, and dB colorbar — no UI screenshots).
- **Material You 3 & Zero Clutter:** Dynamic Color on Android 12+, automatic Light/Dark mode, 100% offline, zero ads, and no unnecessary permissions.

---

## Supported Formats

Powered by the **Mysivate Core V5 (C++17 NDK, Decode-Only)** engine with built-in native fallbacks:

| Category | Formats |
| :--- | :--- |
| **DSD (1-bit)** | Sony DSF (`.dsf`), Philips DSDIFF (`.dff`) — **DSD64, DSD128, DSD256, DSD512** |
| **Lossless PCM** | FLAC, Ogg FLAC, WavPack (`.wv`, `.wvpack`), Monkey's Audio (`.ape`), ALAC (`.m4a`), TTA, Shorten (`.shn`), WAV / RF64 (8–32-bit Int & 32/64-bit Float), AIFF / AIFC, AU / SND, CAF, QOA |
| **DVD-Audio** | `.iso` (with built-in Group/Track picker), `.aob`, `.mlp` (Meridian Lossless Packing) |
| **Lossy & Containers** | MP3, AAC / M4A, Opus, Ogg Vorbis, Matroska Audio (`.mka`) |

---

## Technical Specifications

- **FFT Window:** `W = 2048`, `F = Hann`
- **Amplitude Range:** `0 dB` down to `-120 dB`
- **Export Output:** `1920×1080` lossless PNG (`<track_name>_spek.png`)
- **Minimum Android Version:** Android 8.0 Oreo (API 26)
- **Architecture:** `arm64-v8a`, `armeabi-v7a`, `x86_64`

---

## Installation

1. Open the [**Releases**](https://github.com/Tshusui/tsuspek/releases/latest) page and download the latest `.apk`.
2. Install the APK on your Android 8.0+ device.
3. Tap **Open** to pick any audio file via the Android system file picker.

---

## Credits & License

- **App:** `tsuspek`
- **Developed & Presented by:** Tshusui
- **Ecosystem:** Mysivate by Tshusui ([tshusui.github.io](https://tshusui.github.io/))

This repository distributes official compiled releases and documentation for **tsuspek**. The application source code is closed-source.
