# 死亡空间移动版 · 跨平台复原计划
**Dead Space Mobile: Restored**

基于 iOS 1.3.34 原版的非官方兼容项目。**R8 公开测试版**新增帧率选项和调试帧转储，改善部分菜单切换、进关停顿和宽屏布局。iOS 版采用静态 ARM64 转译，无需 JIT。

An unofficial compatibility project for the original iOS 1.3.34 release. **R8 Public Beta** adds frame-rate controls and a frame dump for debugging, reduces some menu and level-loading stalls, and improves widescreen layouts. The iOS build uses static ARM64 translation and runs without JIT.

## 下载 / Downloads

| 平台 / Platform | 发布页 / Releases | 公开源码 / Public source | R8 实测与进度 / R8 test status |
| --- | --- | --- | --- |
| Windows x64 | [Releases](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-pc) | 验证 iOS DATA、Android DATA 和 HD、原版 IPA 与 marker 导入。进入第一章并冷启复测。 / Verified imports from iOS DATA, both APKs, the original IPA and marker. Reached Chapter 1 and repeated a cold start. |
| Android ARM64 | [Releases](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-android) | 一加 PJE110 直装 DATA 到难度页。同运行库测试版进第七章，验证暂停和继续。 / On OnePlus PJE110, a clean DATA install reached difficulty selection. A test build with the same native libraries reached Chapter 7 and passed pause and resume. |
| iOS／iPadOS ARM64 | [Releases](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases) | [Source](https://github.com/SomJsA/DeadSpaceLegacy-iOS) | R8 0.92（96）已发布。iPhone SE 3 直装验证到启动器，使用 LiveContainer 3.8.15 已进入游戏并确认有声音。实机高刷未测。 / R8 0.92 (96) is live. On iPhone SE 3, a direct install reached the launcher and LiveContainer 3.8.15 reached gameplay with audio. High-refresh hardware remains untested. |
| Linux x86_64 | [Releases](https://github.com/SomJsA/DeadSpaceMobile-Restored/releases) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) | Xvfb 虚拟显示下用便携版读档进关。实体高刷未测。 / Loaded a save into gameplay with the portable build under Xvfb. No physical high-refresh test. |
| macOS Apple Silicon | [Releases](https://github.com/SomJsA/DeadSpaceMobile-Restored/releases) | [Source](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) | M1 进关、暂停和继续。临时签名，未经公证，未接高刷屏。 / Gameplay, pause and resume on M1. Ad hoc signed, not notarized. No high-refresh display attached. |

[报告问题 / Report an issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

## R8 使用提示 / R8 notes

升级前请备份存档。Windows 安装器和启动器可直接读取本项目带数据的 iOS IPA 或 Android DATA、HD APK，只导入校验通过的原版游戏。Windows 高清纹理仍需 `vandal.marker`。下载请使用各平台 Releases 中的安装包，公开源码快照可能早于发行构建。

建议先使用智能分辨率。部分场景仍有加载停顿。帧率上限、屏幕刷新率和游戏实际生成的新帧数可能不同。我们在一加 120 Hz 模式下观察到触控期间系统图层投递接近 120 次/秒，静置时可能回到 60。欢迎报告机型、系统、分辨率、帧率设置和复现场景。

Back up your saves before updating. The Windows installer and launcher can import the verified original game directly from this project's iOS DATA IPA or Android DATA or HD APK. Windows HD textures still require `vandal.marker`. Download the packages under Releases. The public source snapshots may predate the binaries.

Try Smart resolution first. Some loading stalls remain. A frame cap, screen refresh rate and the number of distinct frames the game produces can differ. On a OnePlus in 120 Hz mode, system layer submissions approached 120 per second during touch input and could fall back to 60 when idle. Please include your device, OS, resolution, frame-rate setting and scene in reports.

## R7.1 语言与选章 / Language and chapter selection

启动器提供中英文。初次使用会读取系统语言。游戏菜单和高清字幕可用的语言取决于原版数据。更新会保留手动选择。如果切换系统语言后显示仍不对，请把启动器和游戏语言都切回自动，再启动游戏。无需删除存档。

章节和列车段共 17 项。每页能放几张完整卡片，就按几张翻页。以 iPhone SE（第 3 代）横屏为例，第一页为第 1 至 3 章，第二页从矿区列车开始，第六页显示第 11、12 章。桌面端还有一处已知的翻译遗漏，英文界面下方向键提示图上的「选择」仍显示中文。

The launcher supports Chinese and English and follows the system on first use. Available game and subtitle languages depend on the original data. Updates preserve manual choices. If a system language change has no effect, set both launcher and game language preferences back to Auto and start the game again. You can keep your saves.

Chapter Select includes 17 entries counting the tram rides. Each page advances by the number of complete cards that fit. On an iPhone SE (3rd generation) in landscape, the first page shows Chapters 1–3, the second starts with Mines Tram, and the sixth shows Chapters 11 and 12. One desktop label is still untranslated. The arrow-key prompt shows 选择 (Select) even in English.

## R7 全画幅实拍 / R7 full-frame captures

![Windows 21:9（1680×720）· 第一章开场 / Windows 21:9 opening](media/r7-windows-21x9.jpg)

<p>
  <img src="media/r7-windows-5x6.jpg" alt="Windows 5:6（640×768）· 第二章局内 / Windows 5:6 gameplay" width="275">
  <img src="media/r7-ios-se3-portrait.jpg" alt="iPhone SE 3 真机竖屏（750×1334）· 主菜单 / iPhone SE 3 portrait main menu" width="275">
</p>

左下为 Windows 5:6，右侧为 iPhone SE 3 竖屏。图像按原画幅等比缩放。  
Windows 5:6 on the left, iPhone SE 3 in portrait on the right. Each capture retains its original aspect ratio.

![Android 4:3 · 第一章标志 / Android 4:3 Chapter 1 logo](media/r7-android-4x3.jpg)

## 游戏内画面对照 / In-game visual comparisons

两张图中，标为 **Reference** 的最左栏均为原版 Android 材质，其余栏为 iOS 材质。Android 截图的具体版本和画质设置尚未确认，各栏的取帧和镜头角度也不同。

In both comparisons, the leftmost panel labeled **Reference** shows textures from the original Android edition. The remaining panels show iOS textures. The exact Android build and graphics settings are unconfirmed, and the frames and camera angles differ.

### 尸变体材质 / Necromorph textures

![尸变体材质 · 左为 Android，中间和右侧为 iOS / Necromorph textures, Android on the left and iOS in the other two panels](media/Dead-Space-textures-combat.png)

### RIG 护甲 / RIG armor

![RIG 护甲 · 左为 Android，右为 iOS / RIG armor, Android on the left and iOS on the right](media/Dead-Space-textures-corridor.png)

**RIG 图两边都带有信用点增幅器（Credit Booster）、武器输出模块（Weapon Output Module）和护甲完整性模块（Armor Integrity Module）这三件附件。**它们原先通过 iOS App Store 内购取得。现在只能通过修改支持它们的后期 iOS 存档恢复；原版 Android 及对照过的早期 iOS 存档没有这些对应键。 [原 iOS 商店说明存档](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

**Both RIG panels show the Credit Booster, Weapon Output Module, and Armor Integrity Module.** Originally sold through iOS App Store in-app purchases, they can now be restored by editing a compatible later iOS save. The corresponding keys are absent from the original Android saves and the early iOS saves examined. [Archived App Store description](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

## 模式与武器 / Modes and weapons

原版 Android 发行版只有剧情。后期 iOS 版的「开始游戏」菜单还提供章节选择、无尽模式和夺命 5 分钟。下图为 PC 兼容版运行原版 iPad 1.3.11 时的英文菜单实拍。

The original Android release has Story mode. Later iOS releases add chapter selection, Endless, and 5 Minutes to Kill. The English menu below was captured on PC while running the original iPad 1.3.11 release.

![英文模式选择 / English Play menu with Story, Chapters, Endless, and 5 Minutes to Kill](media/ios-play-modes-en.jpg)

**重型脉冲步枪（Heavy Pulse Rifle）** 也是后期 iOS 更新加入的武器。原版 Android 发行版的武器表没有它。下图为 PC 兼容版的游戏内实拍。 [当年 iOS 更新报道](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

**The Heavy Pulse Rifle** was also introduced in a later iOS update. The original Android release lacks it. The screenshot below was captured in gameplay on the PC compatibility build. [Contemporary coverage of the iOS update](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

![PC 兼容版游戏内的重型脉冲步枪 / Heavy Pulse Rifle in gameplay on the PC compatibility build](media/heavy-pulse-rifle.jpg)

## 安装与平台状态 / Installation and platform status

- **Windows x64** — EXE 和无密码 ZIP 提供同一安装器。首次安装可导入支持的原版 IPA，推荐匹配 1.3.34 的 `vandal.marker`。覆盖升级可留空资源来源。旧版 IPA 的验收范围见 [兼容表](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md)。  
  The EXE and password-free ZIP contain the same installer. First-time setup accepts a supported original IPA or the recommended 1.3.34 `vandal.marker`. Existing users can leave the resource field blank when upgrading. See the [compatibility matrix](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md) for legacy IPA coverage.
- **Android ARM64** — DATA 使用原版纹理，HD 内置 4× 高清纹理。两个包使用同一应用 ID，选择一个安装。折叠屏和挖孔屏待专项验证。  
  DATA uses the original textures. HD includes 4× textures. Both share the same app ID, so choose one to install. Foldables and display cutouts still need dedicated testing.
- **iOS／iPadOS** — 未签名 DATA IPA 需要签名侧载。Duo 实验性支持在按下 Play 时锁定画幅，翻盖后等比显示，必要时留边。实体 Duo 与 iPad 待测。  
  The unsigned DATA IPA requires signing and sideloading. Experimental Duo support locks the aspect ratio at Play and scales to fit after folding, adding bars when needed. Physical Duo and iPad testing is pending.
- **Linux x86_64** — 提供 DEB 和便携 tar.gz。测试覆盖 Debian VM 和软件渲染，原生 GPU 与 Wayland 待测。  
  Available as a DEB and a portable tar.gz. Tests covered a Debian VM and software rendering. Native GPU and Wayland testing is pending.
- **macOS Apple Silicon** — 解压 ZIP，首次使用请自备原版 1.3.34 IPA 或兼容 marker。R7 的 App 采用 ad-hoc 签名，未做公证。Retina 2× 和实体键鼠待测。  
  Extract the ZIP and bring your own original 1.3.34 IPA or compatible marker for first-time setup. The R7 app is ad hoc signed and unnotarized. Retina 2× and physical keyboard/mouse input remain untested.
- **Windows ARM64、Linux ARM64、Mac Intel** — 桌面源码仓库保留此前的 R0.9 RC1 历史发布，R7 下载表列出此次实际提供的架构。  
  The desktop source repository retains the older R0.9 RC1 release. The download table lists the architectures shipped in R7.

PC R6 之后，旧版 IPA 仍可通过 Issue 或发布帖评论提交适配请求。逐版专项回归与处理时间以实际安排为准。  
Legacy IPA compatibility requests remain welcome through Issues and release comments. Dedicated regression coverage and turnaround depend on the request.

## marker 与高清资源 / Marker and HD resources

以下镜像均包含 PC 安装所需的 `vandal.marker`、高清纹理以及最适配的 IPA 版本。已有旧 marker 可以继续沿用。

All mirrors below include `vandal.marker` for PC installation, HD textures, and the best-suited IPA version. Existing marker files can continue to be used.

| 镜像 / Mirror | 链接 / Link | 访问信息 / Access |
| --- | --- | --- |
| MEGA | [下载 / Download](https://mega.nz/folder/J6pDTLxK#SNPFjStjTsbSzP0d1FWQ2Q) | 无需额外提取码 / No extra code |
| 百度网盘 / Baidu Netdisk | [下载 / Download](https://pan.baidu.com/s/1nlvVQSbl540G1ibmVWjaTQ) | 提取码 / Access code: `s0mj` |
| 夸克网盘 / Quark Netdisk | [下载 / Download](https://pan.quark.cn/s/6805b3cc67ea?pwd=2wp7) | 提取码 / Access code: `2wp7` |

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
