# 更新说明 / Release notes

[简体中文](README.zh-CN.md) · [English](readme.md) · **[官网下载 / Download](https://ziansoft.com)**

## 0.9.7.3 — 2026-12-03

- 新增与 ZianIME.Windows 离线拼音输入法的本地专有词单向共享：自动读取拼音个人专有词用于语音精确纠错，未安装 ZianIME 时无任何影响。

**安装与更新：** 已有用户可在软件内直接检查在线更新，升级保留设置与已安装模型；新用户请前往 [官网](https://ziansoft.com) 下载安装后通过在线更新升级至最新版本。手机端 ZianLink 保持 v0.9.5.0：Android 请从 [官网](https://ziansoft.com) 或 Google Play 获取，iOS IPA 可从 [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) 下载（需签名后安装）。

### English

- Added one-way local custom-word sharing with ZianIME.Windows offline Pinyin IME: automatically reads personal proprietary words for exact voice recognition correction, with zero impact when ZianIME is not installed.

**Installation and updates:** Existing users can update directly in-app via online update; settings and installed models are preserved. New users can install from the [official website](https://ziansoft.com) and update in-app to the latest version. ZianLink mobile apps remain on v0.9.5.0: Android is available via the [official website](https://ziansoft.com) or Google Play, and the iOS IPA is available in the [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) (must be signed before installation).

---

## 0.9.7.2 — 2026-12-03

- 新增无输入框防误触保护：当焦点位于视频播放器（如 PotPlayer、VLC、mpv）、系统桌面或非输入区域时，不再自动发送 `Ctrl+V`，改为仅将识别文本复制到剪贴板并弹出轻提示，避免误触播放器快捷键或丢失口述内容（可在设置 → 文本处理中开关）。

**安装与更新：** 已有用户可在软件内直接检查在线更新，升级保留设置与已安装模型；新用户请前往 [官网](https://ziansoft.com) 下载安装后通过在线更新升级至最新版本。手机端 ZianLink 保持 v0.9.5.0：Android 请从 [官网](https://ziansoft.com) 或 Google Play 获取，iOS IPA 可从 [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) 下载（需签名后安装）。

### English

- Added non-editable target protection: when focus is on a media player (such as PotPlayer, VLC, or mpv), the desktop, or a non-editable UI control, zian skips sending `Ctrl+V`, copies the recognized text to the clipboard instead, and shows a brief toast notification (configurable in Settings).

**Installation and updates:** Existing users can update directly in-app via online update; settings and installed models are preserved. New users can install from the [official website](https://ziansoft.com) and update in-app to the latest version. ZianLink mobile apps remain on v0.9.5.0: Android is available via the [official website](https://ziansoft.com) or Google Play, and the iOS IPA is available in the [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) (must be signed before installation).

---

## 0.9.7.1 — 2026-12-01

- 修复在剪贴板恢复模式下，复制带格式（HTML）内容后反复语音上屏导致 Ditto 等剪贴板管理工具重复收录同一条记录的问题。

**安装与更新：** 新用户请前往 [官网](https://ziansoft.com) 下载完整安装包；已有用户可在软件内直接检查在线更新，升级保留设置与已安装模型。手机端 ZianLink 保持 v0.9.5.0：Android 请从 [官网](https://ziansoft.com) 或 Google Play 获取，iOS IPA 可从 [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) 下载（需签名后安装）。

### English

- Fixed an issue where restoring clipboard content containing formatted HTML after voice dictation could cause clipboard managers such as Ditto to record duplicate entries.

**Installation and updates:** New users can download the full installer from the [official website](https://ziansoft.com). Existing users can update directly in-app via online update; settings and installed models are preserved. ZianLink mobile apps remain on v0.9.5.0: Android is available via the [official website](https://ziansoft.com) or Google Play, and the iOS IPA is available in the [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0) (must be signed before installation).

---

## 0.9.7.0 — 2026-11-23

- 新增 Qwen3-ASR 0.6B / 1.7B 两款可选模型，支持 CPU / GPU。
- 统一模型管理，简化安装状态和适用说明；三个可选模型支持在线安装和离线 ZIP 导入，统一保存在安装目录。
- 改进音频设备与识别引擎异常恢复，以及升级权限处理。
- 新增可选的末尾标点省略与续说补回。

### English

- Added optional Qwen3-ASR 0.6B and 1.7B models with CPU / GPU support.
- Unified model management with simpler status and guidance. All three optional models share online installation and offline ZIP import, with files stored in the installation folder.
- Improved recovery from audio device and recognition engine failures, and update permission handling.
- Added optional trailing punctuation omission and restoration when dictation continues.
