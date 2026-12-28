# 死亡空间移动版 · 跨平台复原计划
**Dead Space Mobile: Restored**

基于原版 iOS 1.3.34 的非官方复原项目。在 Windows、Android、iOS / iPadOS、Linux 和 macOS 上体验 iOS 版的材质、额外模式和独有武器。

An unofficial restoration based on version 1.3.34 of the original iOS game. Play with the iOS edition’s textures, extra modes and exclusive weapon on Windows, Android, iOS / iPadOS, Linux and macOS.

本项目使用 AI 辅助开发，部分可选高清纹理也使用了 AI 放大。[了解详情](#ai-use)  
I use AI to help develop this project and upscale some textures in the optional HD packs. [How I use AI](#ai-use)

## 使用提示 / Before you download

- **升级前请备份存档。** 请从下表的 Releases 下载安装包，首次游玩建议使用智能分辨率。  
  **Back up your saves before updating.** Get the installer from Releases below. Start with Smart resolution.
- **Windows** 可导入原版 IPA、已有的 [`vandal.marker`](如何获得vandal.marker.md)，或从本项目的 iOS DATA 和 Android DATA / HD 安装包提取原版游戏。高清纹理仍需 [`vandal.marker`](如何获得vandal.marker.md)。  
  **Windows** accepts the original IPA or [`vandal.marker`](如何获得vandal.marker.md) and can extract verified original game data from this project’s iOS DATA and Android DATA / HD packages. HD textures still require [`vandal.marker`](如何获得vandal.marker.md).
- **Android** 首次安装选 DATA（原版纹理）或 HD（4× 纹理）。SHELL_UPDATEONLY 可以用于在 HD 或 DATA 版本上覆盖安装。**iOS / iPadOS** 的 DATA IPA 需签名侧载，游戏采用静态 ARM64 转译，无需 JIT。  
  **Android** users can start with DATA (original textures) or HD (4× textures). To update either installation, use SHELL_UPDATEONLY. **iOS / iPadOS** users need to sign and sideload the DATA IPA. The game uses ahead-of-time ARM64 translation and runs without JIT.

[报告问题 / Report an issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

## 下载 / Downloads

**R8.9.0Q** · 在交易站的「额外内容」中更换已购护甲，选择保留最高防护或按外观等级减伤。启动器可切换仿原版高清字幕、固定渲染短边、调整音频缓冲和开启手柄陀螺仪瞄准。  
Open **Extras** at a store to wear a suit you own and choose its protection. The launcher now offers Classic HD subtitles, fixed rendering resolution, audio buffer settings and optional gyro aiming on supported controllers.

本版已内置部分 MOD 扩展能力，敬请期待。  
This release lays the groundwork for future mod support. Stay tuned!

| 平台 / Platform | 发布页 / Releases | 公开源码 / Public source |
| --- | --- | --- |
| Windows x64 | [最新正式版 / Latest release](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/latest) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-pc) |
| Android ARM64 | [最新正式版 / Latest release](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/latest) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-android) |
| iOS／iPadOS ARM64 | [最新正式版 / Latest release](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/latest) | [Source](https://github.com/SomJsA/DeadSpaceLegacy-iOS) |
| Linux x86_64 | [最新正式版 / Latest release](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/releases/latest) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) |
| macOS Apple Silicon | [最新正式版 / Latest release](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/releases/latest) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) |
| 3DS | [双屏演示 / Dual-screen preview (Azahar)](https://www.reddit.com/r/DeadSpace/comments/1yvl1pe/dead_space_mobile_on_two_3ds_screens_a_c99_engine/) | [Source](https://github.com/SomJsA/DeadSpaceMobile-Restored-New3DS) |
| VITA | [AOT翻译中](https://github.com/SomJsA/DeadSpaceMobile-Restored-VITA/releases) | [Source](https://github.com/SomJsA/DeadSpaceMobile-Restored-VITA) |

**掌机移植进度 / Handheld development update**

原 touchHLE 路线给 New 3DS 增加了运行开销，实测拿到了 436 秒一帧的“好成绩”。PS Vita 上的运行负载也高到无法实际游玩。两端将改用开销更低的实现方案，预计开发约一个月。

The original touchHLE-based approach added overhead on New 3DS, yielding an “impressive” 436 seconds per frame in testing. The workload on PS Vita was also too heavy for playable performance. I’m moving both ports to a lower-overhead approach and estimate about one month of development.

## iOS 版独有内容与画面对照 / iOS exclusives and visual comparisons

### RIG 护甲 / RIG armor

![RIG 护甲 · 左为 Android，右为 iOS / RIG armor, Android on the left and iOS on the right](media/Dead-Space-textures-corridor.png)

**RIG 图两边都带有信用点增幅器（Credit Booster）、武器输出模块（Weapon Output Module）和护甲完整性模块（Armor Integrity Module）这三件附件。**它们原先通过 iOS App Store 内购取得。

在局内交易站打开 **额外内容**。进入 **内购模块** 可分别开关伤害、护甲和信用点模块。进入 **护甲换装** 可穿回已经购买的防护服。默认继承最高已购防护，关闭继承则按穿着的等级减伤。选择「应用」生效，应用前返回可取消。两个页面均可离线使用，无需付费。 [原 iOS 商店说明存档](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

**Both RIG panels show the Credit Booster, Weapon Output Module, and Armor Integrity Module.**

Open **Extras** at an in-game store. Under **IAP modules**, toggle Damage, Armor and Credits independently. **Suit wardrobe** lets you wear any suit you already own. Keep your best protection by default, or turn off **Keep best armor stats** to use the protection of the suit you wear. Select **Apply** to save or go back to cancel. Both options work offline and are free. [Archived App Store description](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

### 尸变体材质 / Necromorph textures

两张图中，标为 **Reference** 的最左栏均为原版 Android 材质，其余栏为 iOS 材质。Android 截图的具体版本和画质设置尚未确认，各栏的取帧和镜头角度也不同。

In both comparisons, the leftmost panel labeled **Reference** shows textures from the original Android edition. The remaining panels show iOS textures. The exact Android build and graphics settings are unconfirmed, and the frames and camera angles differ.

![尸变体材质 · 左为 Android，中间和右侧为 iOS / Necromorph textures, Android on the left and iOS in the other two panels](media/Dead-Space-textures-combat.png)

## 模式与武器 / Modes and weapons

原版 Android 发行版只有剧情。后期 iOS 版的「开始游戏」菜单还提供章节选择、无尽模式和夺命 5 分钟。下图为 PC 兼容版运行原版 iPad 1.3.11 时的英文菜单实拍。

The original Android release has Story mode. Later iOS releases add chapter selection, Endless, and 5 Minutes to Kill. The English menu below was captured on PC while running the original iPad 1.3.11 release.

![英文模式选择 / English Play menu with Story, Chapters, Endless, and 5 Minutes to Kill](media/ios-play-modes-en.jpg)

**重型脉冲步枪（Heavy Pulse Rifle）** 也是后期 iOS 更新加入的武器。原版 Android 发行版的武器表没有它。下图为 PC 兼容版的游戏内实拍。 [当年 iOS 更新报道](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

**The Heavy Pulse Rifle** was also introduced in a later iOS update. The original Android release lacks it. The screenshot below was captured in gameplay on the PC compatibility build. [Contemporary coverage of the iOS update](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

![PC 兼容版游戏内的重型脉冲步枪 / Heavy Pulse Rifle in gameplay on the PC compatibility build](media/heavy-pulse-rifle.jpg)

## 安装与平台状态 / Installation and platform status

- **Windows x64** — EXE 和无密码 ZIP 提供同一安装器。首次安装可导入支持的原版 IPA，推荐匹配 1.3.34 的 [`vandal.marker`](如何获得vandal.marker.md)。覆盖升级可留空资源来源。旧版 IPA 的验收范围见 [兼容表](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md)。  
  The EXE and password-free ZIP contain the same installer. First-time setup accepts a supported original IPA or the recommended 1.3.34 [`vandal.marker`](如何获得vandal.marker.md). Existing users can leave the resource field blank when upgrading. See the [compatibility matrix](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md) for legacy IPA coverage.
- **Android ARM64** — DATA 使用原版纹理，HD 内置 4× 高清纹理。SHELL_UPDATEONLY 可以用于在 HD 或 DATA 版本上覆盖安装。升级前请备份存档。如果启动器提示缺少游戏资源，用 DATA 或 HD 覆盖安装，保留现有应用。折叠屏和挖孔屏待专项验证。  
  DATA uses original textures and HD includes 4× textures. SHELL_UPDATEONLY can update either installation. Back up your saves first. If the launcher reports missing resources, install DATA or HD over the app. Foldables and display cutouts still need dedicated testing.
- **iOS／iPadOS** — 未签名 DATA IPA 需要签名侧载。iOS 15 跳过开发者模式步骤。[安装教程](https://github.com/SomJsA/DeadSpaceLegacy-iOS/blob/HEAD/INSTALL.zh-CN.md)。Duo 实验性支持在按下 Play 时锁定画幅，翻盖后等比显示，必要时留边。实体 Duo 与 iPad 待测。  
  The unsigned DATA IPA requires signing and sideloading. Skip Developer Mode on iOS 15. [Installation guide](https://github.com/SomJsA/DeadSpaceLegacy-iOS/blob/HEAD/INSTALL.md). Experimental Duo support locks the aspect ratio at Play and scales to fit after folding, adding bars when needed. Physical Duo and iPad testing is pending.
- **Linux x86_64** — 提供 DEB 和便携 tar.gz。测试覆盖 Debian VM 和软件渲染，原生 GPU 与 Wayland 待测。  
  Available as a DEB and a portable tar.gz. Tests covered a Debian VM and software rendering. Native GPU and Wayland testing is pending.
- **macOS Apple Silicon** — 解压 ZIP，首次使用请自备原版 1.3.34 IPA 或兼容 [marker](如何获得vandal.marker.md)。该 App 采用 ad-hoc 签名，未做公证。Retina 2× 和实体键鼠待测。  
  Extract the ZIP and bring your own original 1.3.34 IPA or compatible [marker](如何获得vandal.marker.md) for first-time setup. The app is ad hoc signed and unnotarized. Retina 2× and physical keyboard/mouse input remain untested.
- **Windows ARM64、Linux ARM64、Mac Intel** — 桌面源码仓库保留此前的 R0.9 RC1 历史发布，上方下载表列出此次实际提供的架构。  
  The desktop source repository retains the older R0.9 RC1 release. The download table lists the architectures currently available.

PC R6 之后，旧版 IPA 仍可通过 Issue 或发布帖评论提交适配请求。逐版专项回归与处理时间以实际安排为准。  
Legacy IPA compatibility requests remain welcome through Issues and release comments. Dedicated regression coverage and turnaround depend on the request.

## [marker](如何获得vandal.marker.md) 与高清资源 / [Marker](如何获得vandal.marker.md) and HD resources

[Google Drive · `vandal.marker`](https://drive.google.com/file/d/1Y3J_khnFwWAmIHUsF7dzpf3s2xiwsU7V/view?usp=sharing) · [下载资源、校验 SHA-256 或查看 Windows R6 兼容 IPA 列表 / Download resources, verify SHA-256 or check Windows R6 IPA compatibility](如何获得vandal.marker.md)

请使用安装器选择资源来源；不要把游戏资源、个人存档或签名凭据提交到本仓库。

Use the installer to select a resource source. Do not upload game resources, personal saves, or signing credentials to this repository.

## 源码、沿革与致谢 / Source, history, and credits

| 平台 / Platform | 源码与实现 / Source and implementation |
| --- | --- |
| Windows x64 | [源码 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-pc) · [WinForms 启动器 / Launcher](https://github.com/SomJsA/HyperHLE_ds_compat-pc/tree/20261208-r6/tools/pc-runtime) |
| Android | [源码 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-android) · [Android 宿主 / Host](https://github.com/SomJsA/HyperHLE_ds_compat-android/tree/20261127-r5.3/android) |
| iOS／iPadOS | [源码 / Source](https://github.com/SomJsA/DeadSpaceLegacy-iOS) · [ARM64 静态转译 / AOT](https://github.com/SomJsA/DeadSpaceLegacy-iOS/tree/ios-v0.89-F3-R7-60FPS/tools/ios-ci/guest_aot) |
| Windows ARM64、Linux、macOS | [桌面源码 / Desktop source](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) |

感谢 touchHLE 和 HyperHLE 的开发者、提供测试设备的玩家，以及参与汉化、反馈与复测的社区成员。早期 PC 兼容工作以 HyperHLE `2281c14` 为基线，针对 1.3.34 修复了 C++ RTTI、EAGL 帧呈现与 UIKit/CoreGraphics 兼容问题。后续逐步加入桌面输入适配、高清文字和 iOS 无 JIT 静态转译。

Thanks to the touchHLE and HyperHLE developers, the players who donated test devices, and the community members who contributed translations, reports, and testing. The early PC work used HyperHLE `2281c14` as its baseline and addressed C++ RTTI, EAGL frame presentation, and UIKit/CoreGraphics compatibility for 1.3.34. Later work added desktop input, HD text, and JIT-less static translation for iOS.

[HyperHLE 基线 / Baseline](https://github.com/HyperHLE/HyperHLE/commit/2281c14) · [touchHLE 记录 / Compatibility records](https://appdb.touchhle.org/apps/1312) · [PC 兼容改动 / Compatibility changes](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/CHANGES.md#2-run-time-compatibility-the-interesting-part)

原作由 IronMonkey Studios 开发、Electronic Arts 发行。兼容层的源码许可证见各源码仓库。游戏及截图中的原作内容归各自权利人。  
The original game was developed by IronMonkey Studios and published by Electronic Arts. Compatibility code is covered by the licenses in the source repositories. The game and original content shown in screenshots belong to their respective rights holders.

## Issue 反馈 / Issue feedback

提交 Issue 时请带上这些信息。

Include the following information in your report.

- 使用的平台和系统版本 / Platform and OS version
- 当前版本号 / Current version
- 具体 IPA 版本或文件指纹（如适用） / IPA version or file fingerprint, if applicable
- 可复现步骤 / Reproduction steps
- 日志或截图（请先移除个人信息） / Logs or screenshots, with personal information removed first

### iOS playtest reports

- **复现信息 / Reproduction** — 请注明设备型号、iOS/iPadOS 版本、测试版编号和复现步骤。性能问题请补充画质设置、场景、游玩多久后出现，以及大致帧率或截图。  
  Include your device model, iOS/iPadOS version, test build, and steps to reproduce. For performance reports, include graphics settings, the scene, how long you had been playing, and approximate FPS or a screenshot if available.
- **日志 / Logs** — 复现后打开「文件 → 我的 iPhone（或我的 iPad）→ DSL 3x FPS」，复制 `host-log.txt`。掉帧或卡顿可附 `Performance` 里对应那次试玩的记录。公开上传前请移除个人信息。  
  After reproducing the issue, go to **Files → On My iPhone (or On My iPad) → DSL 3x FPS** and copy `host-log.txt`. For stutters or FPS drops, also include the matching session from `Performance` if present. Remove personal information from logs and screenshots before posting.
- **复现存档 / Reproduction saves** — 在启动器选择「存档 → 游戏资料夹 → 抢救存档与设置」导出。请在 Issue 里注明有可复现的存档，等维护者联系后私下分享。  
  In the launcher, choose **Saves → Data Folder → Rescue Saves and Settings**. Mention in your issue that you have a reproduction save. Share the exported files privately if a maintainer asks for them.

- [提交 Issue / Open an Issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

欢迎携带无法适配的 IPA 版本提交反馈；请不要在 Issue 中上传游戏资源、个人存档或签名凭据。

IPA compatibility reports are welcome. Please do not upload game resources, personal saves, or signing credentials to Issues.

---

## 开发日志 / Development log

日期按香港时间（UTC+8）列出，年份均为 2026。公开版本采用 GitHub 发布日，部分标签沿用较早的构建日期。下方另列早期交付与开发记录。

Dates use Hong Kong time (UTC+8) and refer to 2026. Public releases are dated by GitHub publication. Some tags carry an earlier build date. Early deliveries and development milestones are listed separately.

[各平台下载 / Downloads](#下载--downloads) · [资源镜像 / Mirrors](如何获得vandal.marker.md) · [反馈问题 / Report an issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

### 2026-12-14 · R8 — 高帧率与更短的等待 / Higher frame rates, shorter waits

R7 让镜头看得更宽，R8 让菜单也跟上了。下面两张图来自同一个 747 × 320 的 Linux 窗口。修复前，音量条和语言选项挤在左边。修复后，它们与标题框居中对齐。

R7 widened the view. In R8, the menus caught up. These two shots show the same 747 × 320 Linux window. Watch the volume sliders and language selector move back under the Options header.

| 修复前 / Before | 修复后 / After |
| :---: | :---: |
| ![选项偏左 / Options shifted left](media/r8-options-before.png) | ![选项居中 / Options centered](media/r8-options-after.png) |

五端都增加了帧率选项，统一了智能分辨率、原味 3:2 和自定义模式。实际帧率取决于场景、硬件和系统策略。

All five platforms now offer frame-rate controls alongside Smart, Original 3:2 and Custom resolution modes. Actual frame rates vary by scene, hardware and system settings.

| 平台 / Platform | 这一版改了什么 / What changed |
| --- | --- |
| **Windows** | 缩短选章和剧情进关时的停顿，改善商店与工作台卡顿。可从本项目带数据的 IPA 或 APK 导入游戏。<br>Reduced stalls when entering a chapter, opening the shop or using the bench. You can now import game data from this project’s bundled IPA or APK. |
| **Android** | 改善主菜单切换，修复加载提示遮挡，以及关闭高清文字后用系统返回键暂停、再点继续仍卡在暂停页的问题。<br>Smoothed menu transitions, fixed clipped loading tips and resolved a pause loop triggered by Android Back with HD text off. |
| **iOS / iPadOS** | 新装默认 60 FPS，可选 120 FPS 或无上限。调试菜单可连续保存 32 帧。<br>Fresh installs default to 60 FPS. Options include 120 FPS, uncapped rendering and a 32-frame capture for debugging. |
| **macOS / Linux** | 减少退出选项页时重复读取和保存造成的停顿，修复英文章节标题重复。<br>Reduced stalls when leaving Options and fixed duplicate English chapter titles. |

<details>
<summary>各平台实测 / Platform test results</summary>

| 平台 / Platform | R8 实测 / R8 test coverage |
| --- | --- |
| Windows x64 | 验证 iOS DATA、Android DATA 和 HD、原版 IPA 与 [marker](如何获得vandal.marker.md) 导入。进入第一章并冷启复测。 / Verified imports from iOS DATA, both APKs, the original IPA and [marker](如何获得vandal.marker.md). Reached Chapter 1 and repeated a cold start. |
| Android ARM64 | 一加 PJE110 直装 DATA 到难度页。同运行库测试版进第七章，验证暂停和继续。 / On OnePlus PJE110, a clean DATA install reached difficulty selection. A test build with the same native libraries reached Chapter 7 and passed pause and resume. |
| iOS／iPadOS ARM64 | R8 0.92（96）已发布。iPhone SE 3 直装验证到启动器，使用 LiveContainer 3.8.15 已进入游戏并确认有声音。实机高刷未测。 / R8 0.92 (96) is live. On iPhone SE 3, a direct install reached the launcher and LiveContainer 3.8.15 reached gameplay with audio. High-refresh hardware remains untested. |
| Linux x86_64 | Xvfb 虚拟显示下用便携版读档进关。实体高刷未测。 / Loaded a save into gameplay with the portable build under Xvfb. No physical high-refresh test. |
| macOS Apple Silicon | M1 进关、暂停和继续。临时签名，未经公证，未接高刷屏。 / Gameplay, pause and resume on M1. Ad hoc signed, not notarized. No high-refresh display attached. |

建议先使用智能分辨率。部分场景仍有加载停顿。帧率上限、屏幕刷新率和游戏实际生成的新帧数可能不同。我们在一加 120 Hz 模式下观察到触控期间系统图层投递接近 120 次/秒，静置时可能回到 60。欢迎报告机型、系统、分辨率、帧率设置和复现场景。

Try Smart resolution first. Some loading stalls remain. A frame cap, screen refresh rate and the number of distinct frames the game produces can differ. On a OnePlus in 120 Hz mode, system layer submissions approached 120 per second during touch input and could fall back to 60 when idle. Please include your device, OS, resolution, frame-rate setting and scene in reports.

</details>

**实测 / Measured on Windows** — R8 开发期间，同一台电脑进入第一章时，选章路径的最慢一帧从 1.15 秒降到 0.84 秒，剧情路径从 1.70 秒降到 0.95 秒。这两组数值衡量单帧停顿，不代表总加载时间。

During R8 development, the longest frame entering Chapter 1 on the same PC dropped from **1.15s to 0.84s** via Chapter Select and from **1.70s to 0.95s** via Story. Each number measures a single frame. They do not measure total loading time.

[Windows](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261214-r8) · [Android](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261214-r8) · [iOS / iPadOS](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/0.92R8) · macOS / Linux（原链接失效 / old link unavailable）

### 2026-12-12 – 12-13 · R6 → R7.3 — 从兼容原版到适配屏幕 / From compatibility to full-frame rendering

R6 的重点是让 Windows 能运行更多版本的原版 IPA。R7 把全画幅渲染带到五个平台。21:9 显示器能看到镜头两侧更多场景，竖握 iPhone 时则能看到更多上下空间。

R6 expanded support for original iOS game builds on Windows. R7 brought full-frame rendering to all five platforms. An ultrawide monitor reveals more of the scene on either side, while an upright iPhone gives you a taller view.

![Windows 21:9（1680×720）· 第一章开场 / Windows 21:9 opening](media/r7-windows-21x9.jpg)

<p>
  <img src="media/r7-windows-5x6.jpg" alt="Windows 5:6（640×768）· 第二章局内 / Windows 5:6 gameplay" width="275">
  <img src="media/r7-ios-se3-portrait.jpg" alt="iPhone SE 3 真机竖屏（750×1334）· 主菜单 / iPhone SE 3 portrait main menu" width="275">
</p>

左下为 Windows 5:6，右侧为 iPhone SE 3 竖屏。图像按原画幅等比缩放。  
Windows 5:6 on the left, iPhone SE 3 in portrait on the right. Each capture retains its original aspect ratio.

![Android 4:3 · 第一章标志 / Android 4:3 Chapter 1 logo](media/r7-android-4x3.jpg)

- **12-12 · R7** — Windows 修复开场标志变形和远景异常，Android 默认启用全画幅，iOS 支持真正的竖屏游玩和实验性 Duo 内外屏切换。Apple Silicon Mac 和 Linux x86-64 加入公开测试。  
  Windows fixed stretched opening logos and distant scenery. Android enabled full-frame rendering by default. iOS added portrait gameplay and experimental Duo display switching. Public betas arrived for Apple Silicon Macs and x86-64 Linux.
- **12-12 · R7.1** — 启动器和高清字幕默认跟随系统语言，章节卡片按可用宽度分页。  
  The launcher and HD subtitles now follow the system language by default. Chapter selection adjusts the number of cards per page to fit the screen.
- **12-12 iOS · 12-13 Android · R7.2** — Android 增加 APK v3 签名，改善部分定制系统安装兼容性，修正版本号。iOS 修复关闭高级光影后的崩溃和黑屏。  
  Android added APK v3 signing for better installer compatibility and corrected the displayed version. iOS fixed crashes and black screens with advanced lighting off.
- **12-13 · R7.3 · iOS** — 修复 LiveContainer 中音乐、语音和音效全部消失的问题，已在 LiveContainer 3.8.15 上验证。  
  Restored music, dialogue and sound effects in LiveContainer. Tested with LiveContainer 3.8.15.

| 版本 / Release | GitHub |
| --- | --- |
| R7 | [Windows R7](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261211-r7) · [Android R7](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261211-r7) · [iOS 0.91R7](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/0.91R7) · Mac / Linux R7（原链接失效 / old link unavailable） |
| R7.1 | [Windows R7.1](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261212-r7.1) · [Android R7.1](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261212-r7.1) · [iOS 0.91.1R7.1](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/0.91.1R7.1) · Mac / Linux R7.1（原链接失效 / old link unavailable） |
| R7.2 | [Android R7.2](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261213-r7.2) · [iOS 0.91.2R7.2](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/0.91.2R7.2) |
| R7.3 | [iOS 0.91.3R7.3](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/0.91.3R7.3) |

<details>
<summary>R7.1 语言与选章 / Language and chapter selection</summary>

启动器提供中英文。初次使用会读取系统语言。游戏菜单和高清字幕可用的语言取决于原版数据。更新会保留手动选择。如果切换系统语言后显示仍不对，请把启动器和游戏语言都切回自动，再启动游戏。无需删除存档。

章节和列车段共 17 项。每页能放几张完整卡片，就按几张翻页。以 iPhone SE（第 3 代）横屏为例，第一页为第 1 至 3 章，第二页从矿区列车开始，第六页显示第 11、12 章。桌面端还有一处已知的翻译遗漏，英文界面下方向键提示图上的「选择」仍显示中文。

The launcher supports Chinese and English and follows the system on first use. Available game and subtitle languages depend on the original data. Updates preserve manual choices. If a system language change has no effect, set both launcher and game language preferences back to Auto and start the game again. You can keep your saves.

Chapter Select includes 17 entries counting the tram rides. Each page advances by the number of complete cards that fit. On an iPhone SE (3rd generation) in landscape, the first page shows Chapters 1–3, the second starts with Mines Tram, and the sixth shows Chapters 11 and 12. One desktop label is still untranslated. The arrow-key prompt shows 选择 (Select) even in English.

</details>

## 更早的版本 / Earlier releases

| 发布日期 · 香港时间 / Date · HKT | 平台与版本 / Release | 更新 / Highlights |
| --- | --- | --- |
| 12-10 | [iOS 0.89-F3-R7-60FPS](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.89-F3-R7-60FPS) · 预发布 / Preview | iOS 提前引入 R7 的全画幅渲染，开始实验性支持 Duo 内外屏切换。<br>Early access to R7 aspect-ratio support and experimental Duo display switching on iOS. |
| 12-08 | [Windows R6](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261208-r6) | Windows 正式支持直接导入多种已验证的原版 IPA。不同版本分开保存进度，并修正旧版选档、暂停导航、高清文字方向和英文教程。<br>Windows gained direct import for a range of verified original IPAs, separate saves by game version, and fixes for slot selection, pause navigation, HD text orientation and English tutorials. |
| 12-08 | [Windows R5.9](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261208-r5.9) · 预发布 / Preview | 改善旧 IPA 识别，减少已有便携资源时的重复安装提示。编辑器可按版本备份和还原存档，修正英文字幕换行及无重力教程。<br>Improved legacy IPA detection, reduced redundant setup prompts and added per-version save backup and restore. Fixed subtitle wrapping and zero-gravity hints. |
| 12-07 | [iOS 0.85.1-R4](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85.1-R4) | 调整 iOS 窗口与应用生命周期，处理 LiveContainer 启动即闪退的反馈。音频问题在后续 R7.3 修复。<br>Updated the iOS app lifecycle to address launch crashes in LiveContainer. The separate audio fix arrived in R7.3. |
| 12-06 | [iOS 0.85-R4](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85-R4) | 推出带 1.3.34 游戏数据的免 JIT 测试包，使用静态 ARM64 转译。未签名 IPA 仍需自行签装。<br>The DATA build bundled 1.3.34 and used ahead-of-time ARM64 translation. No JIT was required. The IPA still needed signing. |
| 11-30 | [Windows R5.7](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261130-r5.7) · 预发布 / Preview | 扩展旧 IPA 适配，调整菜单和加载页指针、两款 iPad 1.3.11 的画面方向、中英文按键提示和挣脱操作。<br>Expanded legacy IPA support with menu and loading-screen pointer fixes, orientation changes for two iPad 1.3.11 builds, bilingual prompts and revised escape controls. |
| 11-27 | [Android R5.3](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261127-r5.3) · 预发布 / Preview | 试验 USB 和蓝牙手柄。支持八项动作重映射、冲突按键交换和恢复默认。发布时仍待实体手柄验证。<br>Experimental USB and Bluetooth controller support added eight remappable actions, binding swaps and reset. Physical controller testing was still pending. |
| 11-25 | [Windows R5.1](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261125-r5.1) · [Android R5.2](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261125-r5.2) | 修复可重建纹理缓存持续增长的问题。Windows 上限为 2 GiB，Android 为 1.5 GiB。Android 还会回收高清贴图解包中断后的临时文件。<br>Bounded texture caches to 2 GiB on Windows and 1.5 GiB on Android. Android also cleans up interrupted HD texture extractions. |
| 11-21 | [iOS 0.4.2-experimental](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.4.2-experimental) · 实验预发布 / Experimental | 公开保留自 11 月 3 日的 iPad ARM64 免 JIT 宿主，记录早期移植状态。<br>Published the experimental JIT-free iPad ARM64 host built on November 3 as a record of the early port. |
| 11-17 | [Android R5.1](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261116-r5.1) | 游戏文字扩至中、英、法、德、意、韩、西七种语言，日语缺失内容回退到英文。修正暂停页与字幕设置的语言选择。<br>Added seven game-text languages in total, with English fallback for missing Japanese text. Aligned pause and subtitle settings with the selected languages. |
| 11-15 | [Windows R5](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261115-r5) · [Android R5](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261115-r5) | 推进多语言高清文字。Windows 在首次启动时选择文字语言。Android 可单独选择启动器语言，让游戏内文字、章节、目标和字幕一起切换。<br>Windows offered a first-launch HD text language choice. Android separated launcher language from the language used for the game, chapter titles, objectives and subtitles. |
| 11-15 | [Windows R4.9](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261115-r4.9-pre) · 预发布 / Preview | 继续验证不同 IPA 和多语言高清文字的组合。识别依据是包内程序及 Info.plist 的指纹，改名后仍可识别。<br>Tested more IPA and HD text combinations. Fingerprints of the internal executable and Info.plist allowed detection even after renaming a file. |
| 11-14 | [Windows R4.1](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261112-r4.1) → [Windows R4.2](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261112-r4.2) · 预发布 / Previews | R4.1 试行旧 IPA 支持。完整开场测试发现输入增强误用 1.3.34 专属地址，R4.2 增加版本校验和原生触控回退，并修正 iPad 1.0.3 方向及开场黑面。<br>R4.1 introduced legacy IPA support. R4.2 guarded version-specific input hooks, restored native touch fallback and fixed iPad 1.0.3 orientation and opening-scene rendering. |
| 11-13 | [Windows R4](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261112-r4) · [Android R4](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261112-r4) | 加入独立高级光影开关，修复开场黑面和部分缺失对白字幕。另修复 Windows 覆盖安装后启动报错、Android 触摸定位器重复显示。<br>Added a separate advanced lighting toggle, fixed opening-scene blackouts and restored missing dialogue cues. Fixed Windows upgrade crashes and a duplicate Android touch indicator. |
| 11-12 | [Windows R3](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261112-r3) · [Android R3](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261112-r3) | Android 将侧向主副模式切换改为默认关闭，保留用户原选择。Windows 用 R2 原安装包启用 GitHub 更新入口，无需重复安装。<br>Android made tilt-based mode switching opt-in and retained existing preferences. Windows reused the R2 installer to activate GitHub update checks. |

### 早期交付与开发记录 / Early deliveries and development milestones

以下时间线依据项目发起人的回忆、本地交付记录和源码历史整理。早期 R13、R15 和 Sabotage 的编号属于旧开发线，与后来的 R1–R8 发行序列分开。

This timeline draws on the project founder’s account, local delivery records and Git history. R13, R15 and the Sabotage builds used earlier numbering, separate from the later R1–R8 release series.

- **2026-11-12 · R2** — 修复 Android 存档编辑器读取共享设置与空槽时报错，调整侧向切换灵敏度。Windows 修正手柄选择难度时的行高亮。  
  Fixed Android save editor errors with shared settings and empty slots, adjusted tilt sensitivity and corrected difficulty highlighting with a controller on Windows.
- **2026-11-12 · R1** — Windows、Android 统一使用 DEAD SPACE MOBILE 名称。Windows 安装器提高深色界面对比度，交付 EXE、ZIP 和 Android DATA、HD 两种 APK。  
  Unified the DEAD SPACE MOBILE branding and improved Windows installer contrast. Deliveries included EXE and ZIP options for Windows and DATA and HD APKs for Android.
- **2026-11-11 · DeadSpace: Sabotage R2** — 调整 Android 横向翻转确认，加入中英文启动器选择，校准部分开场对白时序，减少原版字幕与高清文字重叠。  
  Revised Android rotation confirmation, added Chinese and English launcher choices, retimed opening dialogue and reduced overlapping stock and HD subtitles.
- **2026-11-04 – 11-06 · PC R15** — 优化高频图形调用，制作 Windows 标准安装器和 3D 加速预览版。  
  Optimized frequent graphics calls and prepared a standard Windows installer and a 3D acceleration preview.
- **2026-11-01 – 11-03** — 支持运行时加载修订文字，保留原 IPA。11 月 3 日留下早期 iPad ARM64 免 JIT 构建。  
  Revised game text could load at runtime while preserving the original IPA. An early JIT-free iPad ARM64 build followed on November 3.
- **2026-10-31 · R13 之后 / After R13** — 修正 Windows 原生菜单导航与手柄输入。  
  Fixed native menu navigation and controller input on Windows.
- **2026-10-20 – 10-25** — 留下 Android 基线快照，随后修正小行星深度显示和 Windows 键盘操作。  
  Recorded an Android baseline, then corrected asteroid depth rendering and Windows keyboard actions.

- **2026-10-16 – 10-18 · 键鼠操作 / Keyboard and mouse** — 加入相对鼠标视角、鼠标视角与点击模式切换、Esc 暂停及按游戏帧节奏限帧。调整交互提示，并避免将画面缩放应用到离屏缓冲。  
  Added relative mouse look, a switch between camera and cursor modes, Esc to pause and a frame cap paced by the game. Refined interaction prompts and kept display scaling off intermediate render targets.  
  `5eb7a720` · `df75f37c` · `029dd577` · `76f3f8fb` · `a9895d0e`
- **2026-10-12 – 10-13 · 画质实验 / Image quality experiments** — 为替换纹理生成多级缩略图，加入可选 CAS 锐化，支持导出带透明通道的纹理。  
  Added optional mipmaps for replacement textures, an experimental CAS sharpening pass and texture exports that preserve transparency.  
  `3715e4c8` · `1ea3cea9` · `9acb6ec5`
- **2026-10-10 – 10-11 · 字体与输入 / Fonts and input** — 改善高 DPI 显示、不同文字系统的字体回退和替换字形映射。修正鼠标拖动后触点释放的位置，让键盘模拟摇杆达到与拖动相同的行程。  
  Improved high-DPI handling, font fallback across scripts and glyph mapping for replacement fonts. Fixed where mouse drags release a touch and made keyboard movement use the full virtual stick range.  
  `66cb83da` · `ec383039` · `903bbfb3` · `af768b65` · `508669fb`
- **2026-10-09 · 零重力与调试 / Zero gravity and debugging** — 让需要摇动设备的零重力操作可以在电脑上触发。调试存档开始记录帧号，以便回到同一画面复查。  
  Made the zero-gravity shake gesture work on PC. Debug save states began recording frame numbers so developers could revisit the same moment.  
  `cfa483d4` · `44ac6a5a`
- **2026-10-07 · 旧版付费模块 / Delisted bonus modules** — 研究原游戏的解锁和存档机制，使已下架的付费模块能够重新显示。同期补充纹理过滤与深度测试诊断。  
  Early compatibility work used the game’s unlock and save paths to restore access to delisted bonus modules. Added diagnostics for texture filtering and depth testing.  
  `4dd2875f` · `1820f00a` · `f3bd6242`
- **2026-10-06 · 文字与纹理 / Text and textures** — 调整拉丁字母与数字的基线，修正界面缩放，开始跟踪 PVRTC 纹理解码，便于将画面中的贴图对应到资源。  
  Aligned Latin text and digits to the baseline, corrected view scaling and began tracing PVRTC texture decoding to identify assets on screen.  
  `e406f919` · `cae7e447` · `f6e78f83`
- **2026-10-05 · 最早可核实的项目提交 / Earliest verified project commits** — 目前能查到的首批提交记录了 `HyperHLE_ds_compat` 对原版 iOS 1.3.34 的兼容工作。首批工作修正 C++ 运行时类型判断、画面提交时出现的黑窗，以及 UIKit、CoreGraphics、中文显示和字体度量问题。  
  The first recorded project changes targeted the original iOS 1.3.34 game on top of HyperHLE snapshot `2281c140`. The fork was named `HyperHLE_ds_compat`. Early fixes covered C++ type checks, a black window during frame presentation, UIKit, CoreGraphics, Chinese localization and font metrics.  
  `8c5fd2f3` · `93675b83` · `ed81cc8e` · `ef6ec697` · `cbb39521` · `69544e2e` · `9598a202`
- **2026-09-26 · 确定技术路线 / Choosing HyperHLE** — 经过几天的资料收集和学习，我决定以 HyperHLE 为基础，沿用它运行原版 iOS 游戏的方式，针对《死亡空间》建立兼容分支。项目早期的 `CHANGES.md` 将当天的 HyperHLE 快照 `2281c140` 列为分支基线。  
  After several days of research and learning how HyperHLE runs iOS games, I decided to build a Dead Space compatibility fork on top of it. The project’s original `CHANGES.md` identifies that day’s HyperHLE snapshot, `2281c140`, as the starting point.
- **2026-09-22 · 本机项目启动 / Project kickoff** — 我在自己的电脑上启动了这个项目，开始收集资料，学习如何让原版 iOS《死亡空间》在其他平台上运行。  
  I started the project on my own computer, gathering reference material and learning what it would take to run the original iOS version of Dead Space on other platforms.

### 上游工作 / Earlier upstream work

- **2026-09-14 HKT · 上游独立记录 / Separate upstream history** — 上游已有针对 Dead Space 的首次屏幕方向通知修复及默认启动选项。原提交所在时区为 9 月 13 日。这两条记录归功于上游开发者 ciciplusplus，未计入本项目的发行版本。  
  Upstream developer ciciplusplus addressed a startup black screen by sending the initial orientation change and added default options for Dead Space. Both commits are dated September 13 in the author’s time zone. They are credited separately from this project’s releases.  
  `8b37a45f` · `ba555248`

> **原版内容还是复原项目新增功能？ / Original feature or restoration work?**  
> 尸变体纹理差异、三种付费模块、额外模式和重型脉冲步枪来自原版 iOS 的版本差异。全画幅、高清文字和帧率控制由复原项目提供。  
> The Necromorph texture differences, three premium modules, extra modes and Heavy Pulse Rifle come from the original iOS releases. Full-frame rendering, HD text and frame-rate controls are part of the restoration project.

<a name="ai-use"></a>

## AI 使用说明 / How I use AI

**开发与文档**  
我大量使用 AI 编程助手来编写和重构兼容层代码、分析崩溃日志、排查性能瓶颈和编写自动化测试。AI 也协助我起草文档和更新说明。

**测试与发布**  
我决定采用哪些改动、发布哪些版本。我会在真机上试玩，社区玩家也会提供存档、报告问题并复测修复。自动化测试和模拟器可以复现部分问题，但无法覆盖每款设备或每个关卡。各平台的公开源码快照可能晚于发布包。

**原版游戏与高清纹理**  
本项目基于 touchHLE 和 HyperHLE，运行原版 iOS 游戏的代码和数据。可选高清包中的部分贴图由原版纹理经 AI 模型离线放大制成。你可以选择原版纹理。各平台支持的高清档位不同。

**Development and documentation**  
I use AI coding assistants extensively to write and refactor compatibility code, analyze crash logs, investigate performance bottlenecks and write automated tests. AI also helps me draft documentation and release notes.

**Testing and releases**  
I decide which changes to keep and which builds to release. I playtest on real devices, and community players share saves, report bugs and try out fixes. Automated tests and simulators help reproduce specific issues, but they don’t cover every device or chapter. Public source snapshots may lag behind releases.

**Original game and HD textures**  
This project builds on touchHLE and HyperHLE to run the original iOS game code and data. I used AI models to upscale selected original textures offline for the optional HD packs. You can play with the original textures. Available HD options vary by platform.

<details>
<summary>高清纹理使用的模型 / Models used for HD textures</summary>

| [`vandal.marker`](如何获得vandal.marker.md) | 制作方式 / How the textures were prepared |
| --- | --- |
| 2× | Real-ESRGAN (RealESRGAN_x4plus) |
| 4× | 部分漫反射贴图使用 PBRify Upscaler V4。 / PBRify Upscaler V4 was used for selected diffuse textures. |
| 6× | PBRify V4 和 GameUpV2-TSCUNet 放大至 8× 后，用 Lanczos 缩至 6×。 / The 8× textures made with PBRify V4 and GameUpV2-TSCUNet were downsampled to 6× using Lanczos. |

</details>
