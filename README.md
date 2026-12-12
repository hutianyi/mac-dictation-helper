# Dictation Helper for macOS (默写小程序)

An offline Mac app that reads a pasted Chinese or English word list aloud for spelling and dictation practice. It hides the answers during the session and lets the learner advance, replay, or wait for the timer.

[Download for Apple Silicon](https://github.com/hutianyi/mac-dictation-helper/releases/tag/v1.4.1) · [Release history](https://github.com/hutianyi/mac-dictation-helper/releases) · [中文说明](#中文说明) · [MIT License](LICENSE)

## Install and use

On an **Apple Silicon Mac with macOS 13+**, download `dictation-helper-1.4.1-macOS.zip` from the release, unzip it, and move **默写小程序.app** to **Applications**. See [Build from source](#build-from-source) for a local build on your Mac.

1. Open the app and paste a list such as `苹果 认真 umbrella wonderful`. Whitespace, commas, and semicolons split entries.
2. Click **开始默写**. The app reads each item twice and hides the written answer.
3. Press **Space** for the next item or **R** to hear the current one again. At 15 seconds the app repeats the item and announces the remaining time. At 30 seconds it advances automatically. Manual replay leaves the timer running.

You can shuffle the list and adjust speech rate. The interface uses a fixed light appearance. It prefers the **Lili** Chinese and **Ava** English system voices when installed and falls back to available system voices. You can download the enhanced voices in macOS accessibility settings.

## Build from source

Use macOS 13+ with Apple Command Line Tools. From the repository folder in Terminal, run:

```sh
zsh build.sh
```

The script builds for the host architecture by default and writes `build/默写小程序.app`. To select a different installed SDK, set `DICTATION_SDK` to its full path when running the script. To run the existing local tests from the same folder:

```sh
zsh test.sh
```

## Privacy

Lists and preferences are stored on the Mac. The app uses local speech synthesis and requires no account, network connection, or API key.

## 中文说明

这是 macOS 上的离线中英文默写工具。粘贴词表后点「开始默写」，按空格跳到下一项，按 R 重读当前项。每项限时 30 秒，15 秒时自动重读并提示。Apple 芯片的 Mac 可下载发布页的 ZIP；也可按上方说明本机编译。iPhone 和 iPad 可用独立的 [简单默](https://github.com/hutianyi/ios-dictation-app) 源码工程。
