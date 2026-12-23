<p align="center">
  <img src="assets/cover.png" width="100%" alt="SnowBird, a long-tailed tit following the Mac pointer">
</p>

<h1 align="center">SnowBird · 雪团</h1>

<p align="center">
  <img src="assets/platform.svg" width="476" alt="Version 1.3 · macOS 13+ · arm64 and x86_64 · Objective-C">
</p>

<p align="center">
  <strong><a href="downloads/SnowBird-1.3-Universal.zip?raw=true">Download for Mac</a></strong>
  · <a href="assets/preview.gif">13-second demo</a>
  · <a href="README.md">简体中文</a>
</p>

SnowBird is a native macOS menu bar companion. A little long-tailed tit follows the pointer across displays, moving to the other side near screen edges. Its transparent window lets clicks pass through, so you can select text and drag files with the original system cursor.

## Meet the bird

| Move the pointer | Press and release | Scroll |
| :---: | :---: | :---: |
| ![Alternating steps](assets/walk.gif) | ![A hop with snowflakes](assets/jump.gif) | ![Looking up and down](assets/scroll.gif) |
| Tiny footsteps | A jump in the snow | A curious glance |

| Type | Pause for 5 seconds | Pause for 15 seconds |
| :---: | :---: | :---: |
| ![Swaying](assets/type.gif) | ![Preening](assets/preen.gif) | ![Sleeping in an eggshell](assets/sleep.gif) |
| A little sway | Time to preen | An eggshell nap |

The bird flutters about 1.5 seconds after the pointer stops, preens at 5 seconds and stretches around 12 seconds. Typing does not reset the idle timer. Move, click or scroll to wake it.

## Install

Requires **macOS 13 or later**. The universal build contains arm64 and x86_64. Tested on an M1 Pro running macOS 26.3 with two displays. M4 and Intel hardware have not been tested directly.

1. Download the [universal ZIP](downloads/SnowBird-1.3-Universal.zip?raw=true) and compare the result of the command below with [SHA256SUMS](downloads/SHA256SUMS). Quit and back up any older version first.
2. Unzip and double-click **安装雪团.command** to install in `~/Applications`, start SnowBird and request launch at login. For manual setup, drag **雪团.app** into that folder and open it.
3. Click the bird in the menu bar and select **演示全部动作（13 秒）** to see the demo.

```bash
shasum -a 256 "$HOME/Downloads/SnowBird-1.3-Universal.zip"
```

> [!IMPORTANT]
> The app is ad hoc signed and has not been notarized by Apple. Verify the source and checksum before opening. If blocked, review the prompt under System Settings → Privacy & Security. Keep system protections enabled.

## Menu and troubleshooting

| Menu label | Action |
| --- | --- |
| 山雀大小 | Choose a window width of 36, 50, 68 or 92 points |
| 打字时互动 | Toggle typing reactions |
| 暂时隐藏 | Hide the bird and pause animation |
| 登录时启动 | Toggle launch at login |
| 退出雪团 | Quit SnowBird |

```bash
"$HOME/Applications/雪团.app/Contents/MacOS/SnowBird" --status
```

Look for `running=1` and `visible=1`. If hidden, reopen the app or use the menu bar. Some secure and exclusive full-screen views may hide the bird. Login status `1` means enabled, and `2` means approval is pending in System Settings → General → Login Items.

To uninstall, disable launch at login, quit the app and move `~/Applications/雪团.app` to the Trash.

## Privacy

SnowBird runs locally without network requests. Mouse interaction requires no extra Input Monitoring permission. Optional typing reactions use the system key activity count. With existing permission, the app can also check the state of Return and Delete. It does not read typed text or store keystrokes.

## Support and sharing

Share the [download page](https://github.com/gm0616/SnowBird-Downloads) with friends. No GitHub account is required for downloads.

[Report a problem](https://github.com/gm0616/SnowBird-Downloads/issues/new) with the macOS version, chip, number of displays and steps to reproduce. Issues are public. Remove personal details from screenshots before posting.

This repository distributes the app, previews and user guides. The application source is private. Please obtain permission from the rights holder before redistributing or reusing the app or artwork.
