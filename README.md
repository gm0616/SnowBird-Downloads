<a name="top"></a>
<p align="center">
  <img src="assets/cover.png" width="100%" alt="雪团 SnowBird，一只跟着 Mac 鼠标跑的北长尾山雀">
</p>

<h1 align="center">雪团 · SnowBird 2.0.1 ｜ 极光日记</h1>

<p align="center">
  <b>鼠标一快，它就踩着雪板追你。你敲键盘，它也戴上眼镜，打开自己的小电脑。</b>
</p>

<p align="center">
  <img src="assets/platform.svg" width="476" alt="版本 2.0.1 · macOS 13+ · Apple 芯片和 Intel · Objective-C">
</p>

<p align="center">
  <strong><a href="downloads/SnowBird-2.0.1-Universal.zip?raw=true">下载 雪团 2.0.1 · Mac 通用版 · 5.50 MiB</a></strong>
 　·　<a href="#快速安装">快速安装</a>
 　·　<a href="assets/preview.gif">17 秒完整演示</a>
 　·　<a href="README.en.md">English</a>
</p>

雪团是一个原生 macOS 菜单栏应用。它在系统指针旁画出一只北长尾山雀，保留原来的箭头、文本光标和点击位置。小鸟会跨屏跟随，靠近屏幕边缘时自动换到指针另一侧。你可以穿过它点击、选字和拖动文件。

**目录**　[动作图鉴](#动作图鉴) · [安装](#快速安装) · [偏好设置](#偏好设置) · [兼容性](#系统要求与兼容性) · [隐私](#隐私与权限) · [常见问题](#常见问题) · [更新记录](#更新记录) · [反馈](#反馈与分享)

## 动作图鉴

<table>
  <tr>
    <td width="33%" align="center"><a href="assets/walk.gif"><img src="assets/walk.gif" width="100%" alt="雪团跟着箭头交替抬脚"></a><br><strong>移动 · 走路或滑雪</strong></td>
    <td width="33%" align="center"><a href="assets/jump.gif"><img src="assets/jump.gif" width="100%" alt="先蹲低，再扑翅跳起，脚边扬雪"></a><br><strong>点击 · 跳起扬雪</strong></td>
    <td width="33%" align="center"><a href="assets/scroll.gif"><img src="assets/scroll.gif" width="100%" alt="雪花绕着雪团转"></a><br><strong>滚动 · 雪花环绕</strong></td>
  </tr>
  <tr>
    <td width="33%" align="center"><a href="assets/type.gif"><img src="assets/type.gif" width="100%" alt="戴上眼镜敲小电脑"></a><br><strong>打字 · 戴上眼镜</strong></td>
    <td width="33%" align="center"><a href="assets/preen.gif"><img src="assets/preening.gif" width="100%" alt="雪团低头整理翅膀，飘下一根羽毛"></a><br><strong>静止 7 秒 · 理毛</strong></td>
    <td width="33%" align="center"><a href="assets/sleep.gif"><img src="assets/sleep.gif" width="100%" alt="窝在蓝色斑点蛋壳里打盹"></a><br><strong>静止 18 秒 · 入睡</strong></td>
  </tr>
</table>

点击动图可看大图。轻快地划一下鼠标或触控板，雪团就会踩上滑雪板，微张双翼保持平衡，身后带起一串雪花。停下后，滑雪动作还会持续约半秒。慢慢移动时则会交替抬脚。

动图由应用的绘图程序放大生成。想看完整的待机过程，让鼠标和键盘一起歇一会儿。

| 停下多久 | 你会看到 |
| --- | --- |
| 约 3 秒 | 原地扑棱几下翅膀 |
| 约 7 秒 | 低头理毛，飘下一根小羽毛 |
| 约 13 至 16 秒 | 伸懒腰，打哈欠。当地时间 22:00 至次日 06:00 还会戴上睡帽 |
| 约 18 秒起 | 缩进蛋壳，拉好星星毯。移动鼠标、点击或滚动即可唤醒 |

默认开启「打字时互动」。敲键会唤醒雪团，重新计算静止时间。想让它在你写字时安静睡觉，可以在雪花菜单里关掉这项互动。

## 快速安装

> [!IMPORTANT]
> 雪团 2.0.1 使用临时签名，尚未经过 Apple 公证。请先确认下载来源并[核对 SHA-256](docs/INSTALL.md#校验下载)。如果系统拦截，请查看[首次打开说明](docs/INSTALL.md#首次打开)，保留系统安全保护。

1. **下载**　打开 [SnowBird-2.0.1-Universal.zip](downloads/SnowBird-2.0.1-Universal.zip?raw=true) 并解压。若看到 GitHub 文件页，点击 **Download raw file**。请下载上面的应用安装包，绿色 **Code → Download ZIP** 会打包整个下载仓库。
2. **安装**　双击解压目录内的「安装雪团.command」。它会校验签名、安装到 `~/Applications/雪团.app`，然后启动并申请登录时自动运行。想自己管理启动项，也可只拖入「雪团.app」再双击。
3. **试一试**　移动鼠标，无需点击就能看到跟随。点屏幕顶部菜单栏的雪花，选择「极光日记 · 17 秒演示」。

**从 1.3 或 2.0 升级**时，请先在菜单栏退出旧版，把旧的「雪团.app」移到其他文件夹备份，再安装 2.0.1。安装器遇到不同的同名应用会停止。详见[安装、升级与卸载](docs/INSTALL.md)或下载包中的[纯文本教程](安装教程.txt)。

<details>
<summary><b>用另一台 Mac 上的 Codex 安装</b> · 展开复制指令</summary>

将安装包放到另一台 Mac 的「下载」目录，再把这段发给 Codex。

```text
请在这台 Mac 上安装雪团 2.0.1。先用 sw_vers 和 uname -m 检查系统和架构。
核对 ~/Downloads/SnowBird-2.0.1-Universal.zip 的 SHA-256，应为
d5b883ee47b3e625ebb75942d6eb97b94dd9fc2de4203fd9e769da87dd4e5cf7
不一致时停止。解压到临时目录，检查安装脚本、应用标识 local.min.SnowBird、
codesign --verify --strict --all-architectures 和可执行文件架构。
保留已有的同名不同应用。用 /bin/bash 运行解压后的“安装雪团.command”。
执行 "$HOME/Applications/雪团.app/Contents/MacOS/SnowBird" --status，
报告运行、可见、登录启动三项状态与安装路径。遇到系统拦截或需本人批准时说明具体操作。
不要使用管理员权限或关闭系统安全保护。
```

</details>

## 偏好设置

所有设置都在 **菜单栏 → 雪花**。默认大小为「大」。选字比较多时可以试试「迷你」，演示时可以改成「特大」。

| 菜单项 | 用法 |
| --- | --- |
| 山雀大小 | 迷你、标准、大、特大，窗口宽度分别为 36、50、68、92 点 |
| 打字时互动 | 控制打字时的唤醒、圆眼镜和小电脑 |
| 暂时隐藏 | 隐藏小鸟并暂停动画。再次选择显示或重新打开应用可恢复 |
| 登录时启动 | 管理自动启动。待批准时到「系统设置 → 通用 → 登录项与扩展」确认 |
| 极光日记 · 17 秒演示 | 随时预览昼夜动作。点击或滚动可提前退出演示 |
| 退出雪团 | 结束应用，系统指针照常工作 |

## 系统要求与兼容性

仅需 macOS 13 Ventura 或更高版本。通用安装包同时包含两种架构，运行无需 Xcode、Python 或 Mousecape。

| 平台 | 验证情况 |
| --- | --- |
| Apple 芯片 · arm64 | M1 Pro、macOS 26.3（25D125）、双显示器实测通过 |
| M2、M3、M4 等 Apple 芯片 | 使用同一 arm64 版本，尚未逐机型实测 |
| Intel · x86_64 | 已校验架构和签名，尚未实机验证 |

## 隐私与权限

- **本地运行**。应用不联网，不上传鼠标活动、按键或屏幕内容。
- **鼠标跟随**。使用系统鼠标位置与事件，不需要额外授予输入监控权限。
- **打字互动**。2.0.1 只用系统按键活动总计数判断是否正在打字，不查询具体按键，不读取或保存输入内容。可在菜单栏关闭互动。

## 常见问题

<details>
<summary><b>只有点击时看见雪团，或切换桌面后找不到它？</b></summary>

确认打开的是 2.0.1 版，点菜单栏雪花检查是否已隐藏。先在普通桌面移动鼠标，再试「极光日记 · 17 秒演示」。系统安全界面和部分独占全屏应用可能隐藏跟随窗口。还没恢复时，按[状态检查](docs/INSTALL.md#状态检查)核对运行状态。

</details>

<details>
<summary><b>它会挡住点击吗？能直接替换系统箭头吗？</b></summary>

小鸟在独立的透明窗口里绘制。窗口忽略鼠标点击，也不会抢键盘焦点。原箭头和文本光标会保留，点击位置仍由系统指针决定。

</details>

<details>
<summary><b>如何彻底退出或卸载？</b></summary>

在雪花菜单中关闭「登录时启动」，点「退出雪团」，再把用户主目录下 Applications 文件夹中的「雪团.app」移到废纸篓。无需恢复系统光标文件。

</details>

## 更新记录

| 版本 | 变化 |
| --- | --- |
| **2.0.1 · 极光日记** | 轻快一划即可滑雪，双翼微张保持平衡，停下后继续滑约半秒。起跳和待机仍会扑翅 |
| [2.0 通用版](downloads/SnowBird-2.0-Universal.zip?raw=true) | 新增红围巾、雪花发饰和打字小电脑。调整理毛与入睡时间，加入夜间睡帽与星星毯 |
| [1.3 通用版](downloads/SnowBird-1.3-Universal.zip?raw=true) | 重画翅膀。收翅时顺着身体贴向尾部，展开时从肩部向两侧抬起 |
| 1.2 | 起跳扬雪，睡觉时加入斑点蛋壳、月亮和星星 |
| 1.1 | 改进无点击跟随、跨屏移动和交替迈步，加入扑翅与理毛 |

## 反馈与分享

把[雪团下载主页](https://github.com/gm0616/SnowBird-Downloads)发给朋友，就能看到最新安装说明和动作演示。下载无需登录 GitHub。

遇到问题或想为雪团设计新动作，可以[提交反馈](https://github.com/gm0616/SnowBird-Downloads/issues/new)。请写明 macOS 版本、芯片、显示器数量和复现步骤。反馈内容公开可见，请先遮住截图里的个人信息。

本仓库仅提供应用下载、演示和使用文档。应用源码未公开。分发或复用应用及美术素材前，请先取得权利人许可。

<p align="center"><a href="#top">回到顶部 ↑</a></p>
