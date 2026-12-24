<h1 align="center">Shield AirPlay</h1>

<p align="center">
  Open-source 4K AirPlay receiver for NVIDIA Shield and Android TV, patched for reliable audio output on MediaTek TVs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NVIDIA%20Shield%20%7C%20Android%20TV-black?logo=android" alt="NVIDIA Shield | Android TV" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-green" alt="GPL-3.0 License" /></a>
</p>

---

## What it does

- **4K video & mirroring:** AirPlay URL/HLS playback with frame-rate matching, H.264/HEVC screen mirroring, optional HDR passthrough, GLES Contrast-Adaptive Sharpening, and Stats HUD.
- **Music & TV UX:** AAC/ALAC audio lounge mode, D-pad navigation, Picture-in-Picture, OLED pixel shift, PIN protection, and automatic mDNS discovery recovery.
- **MediaTek TV audio fix (fork):** Forces Oboe onto the standard `OpenSLES` mixer path (`PerformanceMode::None`, `Usage::Media`) in [audio_output.h](app/src/main/cpp/audio_output.h) to bypass broken AAudio MMAP on MediaTek-based Android/Google TVs.
- **32-bit ARM debug builds (fork):** Restricts debug NDK `abiFilters` to `armeabi-v7a` in [build.gradle.kts](app/build.gradle.kts) for faster local builds targeting 32-bit TV hardware.

## Install

Requires Android SDK, NDK, and `adb` (see [SHIELD_BUILD.md](SHIELD_BUILD.md) for toolchain details):

```zsh
git clone --recurse-submodules https://github.com/passs0/shield-airplay.git
cd Shield-AirPlay
./gradlew assembleDebug
adb connect <TV_IP>
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Open **Shield AirPlay**, grant **Display over other apps** if you want incoming casts to open automatically, and cast or mirror from an Apple device on the same LAN. DRM-protected video and AirPlay 2 multi-room audio are not supported.

## Credits

- Forked from [ebreen/shield-airplay](https://github.com/ebreen/shield-airplay).
- Built on [jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server), [UxPlay](https://github.com/FDH2/UxPlay), [FFmpeg](https://ffmpeg.org), [libplist](https://github.com/libimobiledevice/libplist), and [Next Player](https://github.com/anilbeesetti/nextplayer).
- Built with [Google Antigravity](https://antigravity.google) — MediaTek OpenSL ES audio fix and `armeabi-v7a` debug build configuration, steered and tested by hand.

## License

[GPL-3.0](LICENSE) — Not affiliated with Apple Inc. Product names and trademarks belong to their respective owners.
