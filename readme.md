[English](readme.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

# zian - Local-First Offline Voice Input

PC **v0.9.7.2**: [Official Website Download](https://ziansoft.com) · [Release Notes](CHANGELOG.md). ZianLink mobile apps remain on v0.9.5.0 ([iOS IPA](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0)).

> Keep your voice on your own device.
>
> Speak directly into any text field, or use your phone as a wireless microphone for your PC.

## Introduction

zian ([ziansoft.com](https://ziansoft.com)) is a local voice input and transcription tool for Windows.

Speech recognition runs on your PC without relying on a cloud speech-recognition service. Use zian to write documents, chat, enter code, or transcribe longer audio and video files.

ZianLink for Android and iOS can also connect to your PC over the local network and turn your phone into a wireless microphone.

## Features

- **Local voice input**: Hold `CapsLock` by default, speak, and release to enter text. The hotkey can be customized.
- **Four local recognition models**: SenseVoice is included; FunASR Nano and Qwen3-ASR 0.6B / 1.7B are optional. CPU and NVIDIA GPU editions are available.
- **Model management**: Download, import offline ZIPs, verify, or uninstall optional models from Settings. Installed models are preserved during app updates.
- **Correction and local rules**: Correct recent input, save recurring changes as local rules, and quickly recall the latest sentence.
- **zian Scribe**: Transcribe audio and video files with batch processing, progress display, preview, and export.
- **ZianLink phone microphone**: Use an Android phone or iPhone as a PC microphone over your LAN. Android supports both Hold and Tap recording modes.
- **Flexible text output**: Choose clipboard paste or simulated keystrokes for different editors, chat apps, and games.
- **Optional text cleanup**: Use punctuation processing, custom rules, and AI-assisted polishing when needed.
- **User-initiated updates**: zian checks for updates only when you ask it to; it does not silently check in the background.

## Privacy

zian's speech-recognition core runs locally and does not upload your recordings or transcripts for cloud recognition.

License activation, user-initiated update checks, and optional model downloads may access the internet. Phone-microphone audio travels over your local network and is processed by the models on your PC.

## Platform Support

### Windows

- Windows 10 or 11, 64-bit
- CPU and NVIDIA GPU editions
- Windows installer (CPU and NVIDIA GPU editions; full installers on [ziansoft.com](https://ziansoft.com), in-app online updates supported)
- 8 GB RAM or more recommended
- .NET Framework 4.7.2 or later

### Android - ZianLink

- Use an Android phone as a wireless microphone for zian on PC
- Hold and Tap recording modes
- Google Play and APK via [ziansoft.com](https://ziansoft.com)

### iOS - ZianLink

- Use an iPhone as a wireless microphone for zian on PC
- Recording control and input-completion feedback
- IPA available in [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) (must be signed before installation)

## Quick Start

1. Download the CPU or GPU full installer from [ziansoft.com](https://ziansoft.com).
2. Run the installer to complete setup.
3. Start `Zian.exe` and wait for the tray icon to appear.
4. Focus a text field, hold `CapsLock`, speak, and release to enter the result.
5. To use a phone microphone, enable ZianLink on the PC and connect from your phone.

## Downloads and Community

- Official website: https://ziansoft.com
- Discord: https://discord.gg/tQqecuFW
- QQ group for Chinese users: 1034895071

## License

zian is commercial software. Activate your license under **Settings → License Management**.

For licenses covering the open-source components used by zian, see `THIRD-PARTY-NOTICES.txt` in the application package.

---

Copyright © 2026 Zian. All Rights Reserved.
