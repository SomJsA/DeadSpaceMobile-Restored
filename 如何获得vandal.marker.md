# 如何获得 `vandal.marker` / How to get `vandal.marker`

**已有旧版 `vandal.marker`？** 可以继续用，升级时无需重新下载。Windows 玩家如果只用原版纹理，也可以直接导入支持的 IPA 或本项目的 Android DATA / HD APK。

**Already have `vandal.marker`?** Keep your existing copy. For the original textures on Windows, you can also import a supported IPA or this project’s Android DATA or HD APK.

## 文件里有什么？ / What’s inside?

`vandal.marker` 是一个 ZIP 格式的资源包。Windows 安装器会从中读取原版 iPhone 1.3.34 游戏和你选择的高清纹理。可用 7-Zip 直接打开查看，正常安装时无需改名或解压。

`vandal.marker` is a ZIP archive containing the original iPhone 1.3.34 game and optional HD textures. You can inspect it with 7-Zip. For installation, select the file as downloaded.

| 内容 / Contents | 用途 / Purpose |
| --- | --- |
| `vandal.json` | 文件清单、大小和 SHA-256 / File manifest, sizes and SHA-256 checksums |
| `payload/DeadSpace.ipa` | 原版游戏 / Original game |
| 2×、4×、6× | 可选高清纹理 / Optional HD texture packs |

## 下载 / Download

Google Drive 链接直接打开 `vandal.marker` 文件页。MEGA、百度网盘和夸克网盘是文件夹，另有高清纹理和推荐的原版 IPA。

Google Drive opens the `vandal.marker` file directly. The MEGA, Baidu and Quark folders also include HD textures and the recommended original IPA.

| 镜像 / Mirror | 链接 / Link | 访问信息 / Access |
| --- | --- | --- |
| Google Drive | [下载 / Download](https://drive.google.com/file/d/1Y3J_khnFwWAmIHUsF7dzpf3s2xiwsU7V/view?usp=sharing) | 单个文件 / Single file |
| MEGA | [下载 / Download](https://mega.nz/folder/J6pDTLxK#SNPFjStjTsbSzP0d1FWQ2Q) | 无需额外提取码 / No extra code |
| 百度网盘 / Baidu Netdisk | [下载 / Download](https://pan.baidu.com/s/1nlvVQSbl540G1ibmVWjaTQ) | 提取码 / Access code: `s0mj` |
| 夸克网盘 / Quark Netdisk | [下载 / Download](https://pan.quark.cn/s/6805b3cc67ea?pwd=2wp7) | 提取码 / Access code: `2wp7` |

## 如何验证 / How to verify

可以使用任意杀毒软件扫描下载文件，也可以解压到单独的文件夹后扫描内容。想确认下载是否完整，在文件所在目录打开 PowerShell，运行下方命令。核对 IPA 时，把文件名换成实际名称。

Feel free to scan the archive or its extracted contents with any antivirus software. To check the download, open PowerShell in the download folder and run the command below. For an IPA, substitute its filename.

```powershell
Get-FileHash -LiteralPath '.\vandal.marker' -Algorithm SHA256
```

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| `vandal.marker` · R15-20261105-v3 | 2,470,353,290 | `31eed3209ec3207cfb82d52b82dca1a41f4fe4240525fdb4cdbf5f646187577b` |
| 包内 / Inside · `payload/DeadSpace.ipa` | 532,322,054 | `1381cbd7de15bcaf8085edf8f191cc54261c00376087d4893ac62fb9b9f2da1c` |

请比对完整的 64 位十六进制值，大小写无关。相同表示文件与该样本逐字节一致。若同版资源包不匹配，先停止安装，检查下载是否完整或换镜像重试。旧版或重新打包的文件可能有不同的哈希。

Compare all 64 hexadecimal characters, ignoring case. A match identifies the exact sample. If a download of the same release differs, stop and check the download or try another mirror. Older releases and repacked files may have different hashes.

[Windows 安装器 / Windows installer](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/main/tools/pc-runtime/MarkerInstaller.cs) 会拒绝清单缺失、格式不支持或所选文件大小、SHA-256 与清单不符的资源包。仅把其他文件改名为 `vandal.marker` 无法通过检查。包内清单也可能被修改，建议同时核对上方整包哈希。

The installer rejects missing or unsupported manifests and selected files whose size or SHA-256 fails validation. Renaming an unrelated file to `vandal.marker` won’t work. Check the whole archive against the published hash too, since an internal manifest can be modified.

## 不用资源包也能玩 / Playing without the archive

只用原版纹理时，推荐直接导入 **iPhone 版 1.3.34**。可在 [Internet Archive 搜索 Dead Space 1.3.34 IPA](https://archive.org/search?query=%22Dead%20Space%22%20AND%20%221.3.34%22)。下表第一行是独立 IPA 样本，和上面的包内 IPA 版本相同，文件哈希不同。

For the original textures, import the **iPhone 1.3.34 IPA** directly. [Search the Internet Archive for Dead Space 1.3.34](https://archive.org/search?query=%22Dead%20Space%22%20AND%20%221.3.34%22). The first row below identifies the standalone IPA. It shares the version number of the bundled IPA but has a different file hash.

### Windows R6 兼容性记录 / Windows R6 compatibility

以下六个不同的 IPA 均在 Windows R6 测试中运行过。旧版的高清文字和部分交互测试覆盖有限。切换版本前请备份存档。

All six distinct IPAs below ran in Windows R6 tests. Coverage of HD text and some interactions was limited on older builds. Back up your saves before switching versions.

| 版本 / Version | 样本文件名 / Sample filename | SHA-256 |
| --- | --- | --- |
| iPhone 1.3.34 ⭐ | `Dead_Space__1.3.34_ios_4.3.ipa` | `038b64078ab5f05c8832b9f54dfdbecfca045fc4089668fba6c99e45eae7211a` |
| iPhone 1.0.3 (build 1.3.8) | `Dead_Space__1.0.3_ios_3.0.ipa` | `9da39d6b0ca5a35f2ba769de89bc7e6f3cb041b22d8d500c2fcbbe99ea4f7674` |
| iPad 1.0.3 (build 1.3.11) | `Dead_Space_1.0.3_ios_3.2.ipa` | `3df829645fab4ae1a2b1c104e9b916aa7c8a835acf8585ef1a4ad4ac97c86985` |
| iPad World 1.3.11 | `Dead_Space__for_iPad__World__1.3.11_ios_3.2.ipa` | `53e29e5c374e3a3c5634d11b1c6ef01d10a15f78ae786dae909b0300a269e976` |
| iPad 1.0.3 | `Dead_Space__for_iPad_1.0.3_ios_3.2.ipa` | `74b2e69428d263a23c24f92ce634ff2adbc0b2a3514355cb43f810d409661064` |
| iPhone World 1.0.1 | `Dead_Space___World__1.0.1_ios_3.0.ipa` | `80d36be806ed2633c5b59292b44ce48d2cc0222abfcd4edae07824b5effe6a54` |

## Windows 安装 / Windows setup

1. 从[各平台下载表](README.md#下载--downloads)打开 Windows Releases，下载并运行安装器。
2. 在资源来源中选择下载好的 `vandal.marker`，按提示完成安装。覆盖升级时可以留空。
3. 如需高清纹理，在安装器中选择需要的纹理包，再到启动器的画面设置中启用。导入 Android HD APK 只会提取原版游戏，Windows 高清纹理仍需 `vandal.marker`。

1. Open Windows Releases from the [downloads table](README.md#下载--downloads), download the installer and run it.
2. Select `vandal.marker` as the resource source and follow the prompts. You can leave this field blank when upgrading an existing installation.
3. For HD textures, select the texture pack in the installer and enable it in the launcher’s graphics settings. Importing the Android HD APK extracts only the original game. Windows still needs `vandal.marker` for HD textures.

[返回项目主页 / Back to the project](README.md)
