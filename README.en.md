<p align="center">
  <img src="assets/cover.png" width="100%" alt="SnowBird, a long-tailed tit following the Mac pointer">
</p>

<h1 align="center">SnowBird 2.0.1 · Aurora Diary</h1>

<p align="center">
  <img src="assets/platform.svg" width="476" alt="Version 2.0.1 · macOS 13+ · arm64 and x86_64 · Objective-C">
</p>

<p align="center">
  <strong><a href="downloads/SnowBird-2.0.1-Universal.zip?raw=true">Download SnowBird 2.0.1 for Mac · 5.50 MiB</a></strong>
  · <a href="assets/preview.gif">17-second demo</a>
  · <a href="README.md">简体中文</a>
</p>

SnowBird is a native macOS menu bar companion. A little long-tailed tit follows the pointer across displays, moving to the other side near screen edges. Its transparent window lets clicks pass through, so you can select text and drag files with the original system cursor.

## Meet the bird

<table>
  <tr>
    <td width="33%" align="center"><a href="assets/walk.gif"><img src="assets/walk.gif" width="100%" alt="Alternating steps"></a><br><strong>Move · Walk or ski</strong></td>
    <td width="33%" align="center"><a href="assets/jump.gif"><img src="assets/jump.gif" width="100%" alt="A hop with snowflakes"></a><br><strong>Click · Hop</strong></td>
    <td width="33%" align="center"><a href="assets/scroll.gif"><img src="assets/scroll.gif" width="100%" alt="Snowflakes orbiting the bird"></a><br><strong>Scroll · Snowflakes</strong></td>
  </tr>
  <tr>
    <td width="33%" align="center"><a href="assets/type.gif"><img src="assets/type.gif" width="100%" alt="Typing on a little laptop"></a><br><strong>Type · Glasses</strong></td>
    <td width="33%" align="center"><a href="assets/preen.gif"><img src="assets/preening.gif" width="100%" alt="SnowBird preens and sheds a feather"></a><br><strong>Idle 7s · Preen</strong></td>
    <td width="33%" align="center"><a href="assets/sleep.gif"><img src="assets/sleep.gif" width="100%" alt="Sleeping in an eggshell"></a><br><strong>Idle 18s · Sleep</strong></td>
  </tr>
</table>

Select any animation for a larger view. A short flick puts SnowBird on skis for about half a second after you stop. The wings stay steady for balance. Move slowly for tiny footsteps.

The bird flutters after about 3 seconds, preens at 7 seconds, yawns at 15 seconds and settles into an eggshell at 18 seconds. Between 10 pm and 6 am local time it puts on a nightcap before falling asleep. Moving, clicking or scrolling wakes it. Typing also wakes it and restarts the idle timer when typing reactions are on.

## Install

Requires **macOS 13 or later**. The universal build contains arm64 and x86_64. Tested on an M1 Pro running macOS 26.3 with two displays. M4 and Intel hardware have not been tested directly.

1. Download the [universal ZIP](downloads/SnowBird-2.0.1-Universal.zip?raw=true) and compare the result of the command below with [SHA256SUMS](downloads/SHA256SUMS). To upgrade, quit the old version and move its app out of ~/Applications for backup. The installer will stop if it finds a different app with the same name.
2. Unzip and double-click **安装雪团.command** to install in `~/Applications`, start SnowBird and request launch at login. For manual setup, drag **雪团.app** into that folder and open it.
3. Click the snowflake in the menu bar and select **极光日记 · 17 秒演示** to see the demo.

```bash
shasum -a 256 "$HOME/Downloads/SnowBird-2.0.1-Universal.zip"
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

SnowBird runs locally without network requests. Mouse interaction requires no extra Input Monitoring permission. Optional typing reactions use the system key activity count. Version 2.0.1 does not check individual keys, read typed text or store keystrokes.

## Previous versions

[Download SnowBird 2.0](downloads/SnowBird-2.0-Universal.zip?raw=true) · [Download SnowBird 1.3](downloads/SnowBird-1.3-Universal.zip?raw=true) · [Checksums for all versions](downloads/SHA256SUMS)

## Support and sharing

Share the [download page](https://github.com/gm0616/SnowBird-Downloads) with friends. No GitHub account is required for downloads.

[Report a problem](https://github.com/gm0616/SnowBird-Downloads/issues/new) with the macOS version, chip, number of displays and steps to reproduce. Issues are public. Remove personal details from screenshots before posting.

This repository distributes the app, previews and user guides. The application source is private. Please obtain permission from the rights holder before redistributing or reusing the app or artwork.
