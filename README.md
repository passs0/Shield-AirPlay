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

- **4K video casting:** AirPlay URL and HLS playback with automatic frame-rate matching (`24p`/`25p`/`50p`/`60p`), live subtitles, audio track switching, fast-start buffering, and TV-remote controls.
- **Screen mirroring:** Mirror iPhone, iPad, and Mac screens with H.264/HEVC hardware decoding, optional HDR passthrough, contrast-adaptive sharpening, and a live stream stats overlay.
- **Music & TV experience:** AAC and ALAC audio with a fullscreen artwork lounge mode, D-pad navigation, Picture-in-Picture, OLED pixel shift, light and dark themes, optional 4-digit PIN protection, and automatic discovery recovery.
- **MediaTek TV audio fix (fork):** Routes audio through the standard Android mixer path instead of low-latency direct output so audio plays reliably on MediaTek-based Android and Google TVs.
- **32-bit ARM debug builds (fork):** Targets 32-bit ARM in debug builds for faster local compilation on 32-bit TV hardware, while release builds bundle both 32-bit and 64-bit ARM.

## Install

Requires Android SDK, NDK, CMake, JDK 21, and `adb` (see [SHIELD_BUILD.md](SHIELD_BUILD.md) for the pinned toolchain and signed release builds):

```zsh
git clone --recurse-submodules https://github.com/passs0/shield-airplay.git
cd shield-airplay
./gradlew assembleDebug
adb connect <TV_IP>
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Open **Shield AirPlay**, grant **Display over other apps** if you want incoming casts to open automatically, and cast or mirror from an Apple device on the same local network. DRM-protected video and AirPlay 2 multi-room audio are not supported.

## Credits

- Forked from [ebreen/shield-airplay](https://github.com/ebreen/shield-airplay).
- Built on [jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server), [UxPlay](https://github.com/FDH2/UxPlay), [FFmpeg](https://ffmpeg.org), [libplist](https://github.com/libimobiledevice/libplist), and [Next Player](https://github.com/anilbeesetti/nextplayer).
- Built with [Google Antigravity](https://antigravity.google) — MediaTek audio output fix and 32-bit ARM debug build configuration on top of upstream Shield AirPlay, steered and tested by hand.

## License

[GPL-3.0](LICENSE) — Not affiliated with Apple Inc. Product names and trademarks belong to their respective owners.
