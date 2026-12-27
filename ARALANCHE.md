# Heavy Units · Aralanche aircraft compatibility

**Guide C · Windows / Steam · Heavy Units v1.7 and public v1.6**

[English](#english) · [简体中文](#简体中文) · [Heavy Units home](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations)

## English

**File C is a text guide.** It contains no installer, game assets or scripts. The original standalone tool archive was quarantined by Nexus's automated checks. This guide replaces the old instructions to download that tool. The compatibility feature in edition B shares the original C# merge code. No clearance from Nexus is implied. If your security software blocks a file, keep it blocked.

### Choose the setup you have

- **No Aralanche aircraft** — Install A or B. You can skip this guide and the compatibility patch.
- **Automatic installation with v1.7 B** — Install your Aralanche aircraft first. The installer checks for supported aircraft during setup. Keep the extracted installer folder for future updates.
- **Manual v1.7 or original public v1.6 already installed** — The v1.7 B package includes a separate compatibility action. You can use it without switching editions or upgrading the main PAK. Use **Update-Compatibility.cmd** from the extracted B folder. Leave **Install.cmd** and **Uninstall.cmd** alone to keep your existing main installation.

The v1.7 archive is called **HeavyUnits-v1.7-B-Auto.zip** on the [v1.7 release page](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/tag/v1.7). Its included documentation also calls this build Flight 37. Older references to a standalone C utility have been superseded by this guide.

### Add or change aircraft

1. Close Project Wingman and back up your saves before changing a campaign roster. Keep the original aircraft PAKs installed. This guide and the Heavy Units main download do not include Aralanche aircraft.
2. In Steam, open **Project Wingman → Properties → Installed Files → Browse**. Check the location of the main Heavy Units file under that folder.
   
   `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~HeavyUnits_P.pak`
3. Use **Update-Compatibility.cmd** from the extracted v1.7 B folder after adding, changing or removing aircraft. Check the detected game folder, aircraft count and proposed changes before confirming. The scan runs only when requested.
4. Start the game and check the hangar. Confirm that you can select both a Heavy Units aircraft and one of your installed Aralanche aircraft.

### What changes

Heavy Units and the other aircraft packages can replace the same aircraft and weapon tables. The tool checks for actual models and writes a separate patch for the local combination. It keeps the source aircraft PAKs intact. With no supported aircraft detected, no active compatibility patch is needed.

- Local patch under the game root — `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~~~~~~HeavyUnits-Aralanche_100_P.pak`
- Integrity receipt at the game root — `_HeavyUnits-Aralanche.sha256`

Keep the receipt. The generated PAK only matches your own installed aircraft. Do not redistribute it.

### Troubleshooting and removal

- **An aircraft is missing.** Check the original PAK is active, the aircraft code appears below and only one main Heavy Units version is present. Repacked, encrypted, merged and newer variants may not be recognized.
- **XA44S shows STDM in slot 1.** XA02S supplies XSM-02. Install XA02S and refresh compatibility to restore it. Other options requiring missing weapon packages may also be unavailable.
- **Only remove compatibility.** Close the game and use **Remove-Compatibility.cmd** from the extracted v1.7 B folder. This leaves the main PAK and original aircraft files in place.
- **A previous patch or receipt has changed.** Stop and check the files before proceeding. Keep a backup of any local edits.

## 简体中文

**C 包现在只是一份文字指南。** 内含中英文说明，不含安装器、机体资源或脚本。原独立兼容工具包被 Nexus 自动检查隔离。这份指南取代旧版“单独下载 C 工具”的说明。B 版兼容功能与原 C 工具共用 C# 合并代码，目前没有 Nexus 审核通过的结论。如安全软件阻止运行，请保留拦截状态。

### 按当前安装方式选择

- **没装 Aralanche 机体** — A、B 任选其一，不需要额外兼容文件。
- **使用 v1.7 B 自动安装** — 先装好需要的 Aralanche 机体，安装时会自动检测。请保留解压目录供后续刷新。
- **已经手动安装 v1.7 或使用原公开版 v1.6** — v1.7 B 包提供独立的兼容操作。只需使用解压目录内的 **Update-Compatibility.cmd** 即可保留原有主包。无需运行 **Install.cmd** 或 **Uninstall.cmd**，也无需更换版本。

[GitHub v1.7 发布页](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/tag/v1.7) 的自动版文件名为 **HeavyUnits-v1.7-B-Auto.zip**。包内的 Flight 37 指 v1.7 这一构建。若旧文档提到单独下载 C 工具，请以本指南为准。

### 安装与刷新

1. 退出游戏，更换战役机体组合前先备份存档。保留原作者提供的机体包，Heavy Units 主包与本指南均未附带 Aralanche 飞机。
2. 在 Steam 库右键 **Project Wingman → 属性 → 已安装文件 → 浏览**。核对该目录下的主包位置。
   
   `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~HeavyUnits_P.pak`
3. 每次增删或更新机体后，运行 v1.7 B 解压目录里的 **Update-Compatibility.cmd**。核对路径、识别数量和改动清单后再确认。工具不会在后台持续扫描。
4. 进入机库，分别选择一架 Heavy Units 机体和一架已安装的 Aralanche 机体，确认都能使用。

### 本地文件

双方模组可能覆盖相同的机体表和武器表。工具按实际安装的模型生成兼容层，保留原机体 PAK。没有检测到受支持的机体时，不需要生效的兼容层。

- 兼容补丁 — `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~~~~~~HeavyUnits-Aralanche_100_P.pak`
- 校验记录 — 游戏根目录下的 `_HeavyUnits-Aralanche.sha256`

请保留校验记录。生成的 PAK 只适合当前本机组合，请勿分享。

### 排查与移除

- **机库里缺少飞机** — 确认原作者的 PAK 已启用、型号在下方列表中，并且只启用一份 Heavy Units 主包。重新打包、加密、合并或更新过的版本可能无法识别。
- **XA44S 首槽显示 STDM** — XSM-02 由 XA02S 提供。补装 XA02S 并刷新后即可恢复。其他缺少相应武器资源的选项也可能不显示。
- **只移除兼容层** — 退出游戏后使用 v1.7 B 解压目录里的 **Remove-Compatibility.cmd**。主包及原机体包保持不变。
- **提示旧补丁或校验记录被改动** — 停止操作，先检查文件并备份个人修改。

## Supported aircraft packs · 已测试的 29 个机体包

```text
EFT20, FA02X, FA15C, FA15E, FA20B, FA23, FD14UB, FE15XT, FE4X, FF18E
FF18F, FF18X, FS15MTD, GA10, MG35S, MRD2K, RF10M, SG39E, SK30MK2, SK30SM
SK34K, SK35S, SK47K, SK57A, VX22A, VX35B, VX35C, XA02S, XA44S
```
