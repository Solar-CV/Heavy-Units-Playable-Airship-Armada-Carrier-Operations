# Heavy Units v1.7 · Playable Airship Armada & Carrier Operations

**[Download B · Auto Install / 自动安装版 ZIP](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/download/v1.7/HeavyUnits-v1.7-B-Auto.zip)** · [Release / 发布页](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/tag/v1.7) · [A · Nexus Mods](https://www.nexusmods.com/projectwingman/mods/918?tab=files) · [C · Aralanche guide / 兼容指南](ARALANCHE.md)

[English](#english) · [简体中文](#简体中文) · [Free Cam / 自由镜头](https://www.nexusmods.com/projectwingman/mods/929)

**Project Wingman · Windows / Steam · 11 flyable units · No UE4SS required**

## English

Look under the wings of the **CL-1201**. Eleven F/E-4s hang from each side. Equip **Launch Wing** in the hangar, then press **H** once in flight. The fighters drop clear one by one, form up and break away to engage nearby enemies.

Version 1.7 also adds the **T-4MS** and **DSB-LK**. Both have working landing gear, animated internal bays and a choice of weapons in slot 2. The T-4MS windshield panels move with wing sweep. The DSB-LK has two liveries and independently tracking defensive guns.

**Filming a launch?** Use my optional [Free Cam mod](https://www.nexusmods.com/projectwingman/mods/929) to follow the F/E-4s as they drop away or pull back far enough to frame Condor’s entire wingspan.

### Choose your download

| File | What to do |
| --- | --- |
| **[B · Auto Install · 158.7 MB](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/download/v1.7/HeavyUnits-v1.7-B-Auto.zip)** | Recommended for automatic setup, upgrades and Aralanche support. Includes the compatibility tool. |
| **[A · Manual · Nexus Mods](https://www.nexusmods.com/projectwingman/mods/918?tab=files)** | Copy the gameplay PAK yourself. A and B contain identical gameplay files. Choose one. |
| **[C · Aralanche guide](ARALANCHE.md#english)** | Text-only instructions and the 29 supported aircraft codes. The compatibility tools are included in v1.7 B. |

The v1.7 ZIP is the tested **Flight 37** build. Some filenames inside the package use that build number. On the release page, choose **HeavyUnits-v1.7-B-Auto.zip** under **Assets**. The source code archives do not include the current installer.

### Install or upgrade

> **Need help installing?**  
> **If the instructions below are confusing, copy the complete installation guide into your own AI assistant and ask it to identify your game folder and guide you through the installation step by step.**

1. Close Project Wingman. In Steam, open **Project Wingman → Properties → Installed Files → Browse**. The folder that opens is the game root. It contains `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`.
2. If you use Aralanche aircraft, install their original PAKs first. For **B**, extract the entire ZIP outside the game folder, run `Install.cmd`, review the game path and aircraft list, then enter **Y**. Keep the extracted folder.
3. For **A** instead, back up old manual Heavy Units PAKs outside the game. If switching from an automatic edition, run its uninstaller first. Copy the extracted `ProjectWingman` folder into the game root. The main file must be at `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~HeavyUnits_P.pak`.
4. Start the game. Select **CL-1201** and equip **Launch Wing**. Press the special module key (**H** by default) in Free Flight. Automatic flares operate separately.

**Upgrading from v1.4, v1.5, v1.5.1 or v1.6?** B recognizes the standard packages and keeps backups in the game root. Keep `_AirshipArmada-v1.7-F37-backup` and earlier backup folders. If migrating v1.4 manually, back up the old PAK outside the game. Move the related `HeavyUnits`, `CarrierPaint`, `CarrierWing` and `RooseveltTurrets` folders out of `ProjectWingman\Binaries\Win64\ue4ss\Mods`. Include `SkinPatch` only if it belongs to Columba0307’s patch. Leave unrelated mods and the loader alone.

**Uninstalling** — Close the game. For B, run `Uninstall.cmd` to roll back one version. For A, remove the compatibility layer first if present, then move the main Heavy Units PAK outside the game folder.

### Aralanche aircraft

B detects **29 supported aircraft packs** and builds a patch for the aircraft you have installed. If you have no Aralanche aircraft, skip this step.

**Already using manual A or public v1.6?** The v1.7 B folder includes a separate `Update-Compatibility.cmd` action. It can refresh your roster without running `Install.cmd` or replacing your main PAK. [Read the compatibility guide](ARALANCHE.md#english) for setup and removal.

**File C is now text only.** Nexus's automated checks quarantined the original standalone utility archive. The B installer includes the same C# merge component. If security software blocks a file, leave it blocked. This guide supersedes the older instructions inside the ZIP.

- After adding, updating or removing aircraft, close the game and run `Update-Compatibility.cmd` from the extracted v1.7 B folder. There is no background scan.
- To remove only the generated layer, run `Remove-Compatibility.cmd`. Keep `_HeavyUnits-Aralanche.sha256` alongside your installation in the game root. The generated PAK depends on your own aircraft list.
- XA44S uses STDM in slot 1 if XA02S is absent. Install XA02S and refresh to restore XSM-02. See the included guide for the tested pack list. Repacked or merged PAKs may not be recognized.

### Flight guide

Speeds are in km/h. A single value is the maximum speed.

| Unit | HP | Cruise / max | How to fly it |
| --- | ---: | ---: | --- |
| **CL-1201** | 1,600 | 950 | Launch Wing · 22 F/E-4s, 180 s cooldown. Four directional lasers and six automatic launchers. |
| **T-4MS** | 1,100 | 1,275 / 3,200 | Wing sweep and windshield panels move together from 900 to 2,100. Six selectable mounts in slot 2. |
| **DSB-LK** | 1,100 | 1,487 / 2,974 | Four selectable mounts in slot 2. Two gun turrets and two liveries. |
| **Condor** | 10,000 | 600 / 750 | Fire SP2 to launch six F/C-15s from three decks every 60 s. Equip Air Escort and press H to release four Anuras every 180 s. |
| **Suriname** | 1,600 | 700 / 1,000 | Launch Wing · four MG-29s from two decks every 180 s. |
| **205 Battleship** | 2,000 | 800 / 1,100 | FLAK · six automatic missile launchers. |
| **Roosevelt** | 3,200 | 700 / 1,000 | Cordium FlaK · eight automatic missile launchers. |
| **Anura Cruiser** | 800 | 900 / 1,200 | Alternate livery. |
| **Littoria** | 1,200 | 900 / 1,200 | Alternate livery. |
| **B-52** | 600 | 1,200 | Automatic tail gun. |
| **P.28** | 300 | 500 | Automatic chin gun. |

**EUBM** — Both new bombers carry four ASMs in slot 3 and four EUBM launchers in slot 4. EUBM carries 16 rounds, reloads in 10 seconds and locks air or ground targets up to 15 km away. Its proximity fuse triggers near the target. Stay more than **1.5 km from the detonation** to avoid damaging your own aircraft.

**Flak and carrier controls** — Equip the module in the hangar before pressing H. Both flak barrages last 20 seconds and recharge 30 seconds after activation. Condor’s SP2 and Air Escort have independent cooldowns. Allow plenty of terrain clearance and expect higher frame times when several squadrons are active.

Frontline-59 missions require the DLC. Roosevelt uses Frontline-59 assets. If planes or abilities disappear, check for old copies and other mods overriding `DB_Aircraft`, `DB_MF_Aircraft`, `DWeaponDB` or either persistent map.

---

## 简体中文

从 **CL-1201** 的机翼下方看，左右两侧各挂着 11 架 F/E-4。在机库装备 **Launch Wing**，飞行中按一次 **H**，22 架战斗机会依次脱离挂架、进入编队，遇到附近的敌机时自主出击。

v1.7 还加入了 **T-4MS** 和 **DSB-LK**。两款轰炸机都有活动起落架、内置弹舱和可自由选装的二号位。T-4MS 的前风挡护板会随变后掠翼伸缩。DSB-LK 有两套涂装，前后两座炮塔可独立索敌。

**想拍一段放飞视频？** 试试我做的 [Free Cam 自由镜头模组](https://www.nexusmods.com/projectwingman/mods/929)。可以从翼下跟拍 F/E-4 脱离挂架，也可以把镜头拉远，拍下 Condor 的完整翼展。自由镜头是独立可选模组。

### 下载选择

| 文件 | 使用方式 |
| --- | --- |
| **[B · 自动安装版 · 158.7 MB](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/releases/download/v1.7/HeavyUnits-v1.7-B-Auto.zip)** | 自动安装、识别旧版和已安装的 Aralanche 机体，内置兼容工具。 |
| **[A · 手动版 · Nexus Mods](https://www.nexusmods.com/projectwingman/mods/918?tab=files)** | 手动复制主包。A、B 的游戏内容相同，二选一即可。 |
| **[C · Aralanche 兼容指南](ARALANCHE.md#简体中文)** | 纯文字说明，含 29 个受支持的机体编号。兼容工具在 v1.7 B 包内。 |

v1.7 使用已通过试飞的 **Flight 37** 构建，包内部分文件名沿用了这个编号。请在发行页的 **Assets** 里下载 **HeavyUnits-v1.7-B-Auto.zip**。GitHub 自动生成的源码压缩包不含本版安装器。

### 安装与升级

> **需要安装帮助？**  
> **如果看不懂下方的步骤，可以把完整安装教程复制给自己的 AI 助手，让它帮你定位游戏文件夹并逐步指导安装。**

1. 退出游戏。在 Steam 库右键 **Project Wingman → 属性 → 已安装文件 → 浏览**。打开的游戏根目录内应有 `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`。
2. 如需 Aralanche 的飞机，请先安装原作者的机体包。使用 **B** 时，将整个 ZIP 解压到游戏目录外，运行 `Install.cmd`，核对游戏路径和机体列表，输入 **Y**。请保留解压目录，方便刷新和卸载。
3. 选择 **A** 时，把旧手动版主包备份到游戏目录外。从自动版切换过来时，先运行旧版安装器附带的卸载程序。将解压得到的 `ProjectWingman` 文件夹复制到游戏根目录。主包路径应为 `ProjectWingman\Content\Paks\~mods\~~~~~~~~~~~HeavyUnits_P.pak`。
4. 启动游戏，选择 **CL-1201**，在机库装备 **Launch Wing**。进入自由飞行后按特殊模块键（默认 **H**）即可放飞。自动热诱弹会独立工作。

**升级** — B 支持从标准版 v1.4、v1.5、v1.5.1 和 v1.6 直接升级。保留游戏根目录下的 `_AirshipArmada-v1.7-F37-backup` 及旧版备份。手动升级 v1.4 时，先把旧 PAK 备份到游戏目录外，再移出 `ProjectWingman\Binaries\Win64\ue4ss\Mods` 下旧版的 `HeavyUnits`、`CarrierPaint`、`CarrierWing`、`RooseveltTurrets`。若装过 Columba0307 的补丁，也要移出对应的 `SkinPatch`。保留其他模组和加载器。

**卸载** — 退出游戏。B 运行 `Uninstall.cmd` 可回退一个版本。A 如果生成过兼容层，先移除兼容层，再把主 PAK 移出游戏目录。

### Aralanche 机体兼容

B 在安装时检测 **29 个受支持的机体包**，按本机已有模型生成兼容 PAK。没有使用这些机体时可跳过兼容步骤。

**已手动安装 A 或使用原公开版 v1.6** 时，v1.7 B 解压目录里的 `Update-Compatibility.cmd` 可以单独刷新兼容层，无需运行 `Install.cmd`，原主包保持不变。详见 [兼容指南](ARALANCHE.md#简体中文)。

**C 包现为纯文字指南。** 原独立工具包被 Nexus 自动检查隔离，B 版内置的兼容功能使用同一份 C# 合并代码。如果安全软件阻止运行，请保留拦截状态。旧压缩包内提到单独下载 C 工具的说明以本指南为准。

- 增删或升级机体后，退出游戏，运行 v1.7 B 解压目录里的 `Update-Compatibility.cmd`。工具不在后台运行。
- 仅移除兼容层时运行 `Remove-Compatibility.cmd`。保留游戏根目录的 `_HeavyUnits-Aralanche.sha256`。生成的 PAK 只适合本机的安装组合。
- 单装 XA44S 时，首槽暂用 STDM。补装 XA02S 后刷新即可恢复 XSM-02。已测机体列表见包内说明。重新打包或合并过的 PAK 可能无法识别。

### 飞行指南

速度单位为 km/h。只列一项时表示极速。

| 机体 | 血量 | 巡航 / 极速 | 玩法 |
| --- | ---: | ---: | --- |
| **CL-1201** | 1,600 | 950 | Launch Wing 放飞 22 架 F/E-4，冷却 180 秒。配有 4 门定向激光和 6 具自动导弹发射器。 |
| **T-4MS** | 1,100 | 1,275 / 3,200 | 900 至 2100 之间风挡护板与变后掠翼联动，二号位 6 挂架自选。 |
| **DSB-LK** | 1,100 | 1,487 / 2,974 | 二号位 4 挂架自选，前后两座炮塔，两套涂装。 |
| **Condor** | 10,000 | 600 / 750 | 选择 SP2 并开火，从三层甲板放飞 6 架 F/C-15，冷却 60 秒。装备 Air Escort 后按 H，释放 4 艘 Anura，冷却 180 秒。 |
| **Suriname** | 1,600 | 700 / 1,000 | Launch Wing 从两层甲板放飞 4 架 MG-29，冷却 180 秒。 |
| **205 Battleship** | 2,000 | 800 / 1,100 | FLAK 弹幕，6 具自动导弹发射器。 |
| **Roosevelt** | 3,200 | 700 / 1,000 | Cordium FlaK 碳铀弹幕，8 具自动导弹发射器。 |
| **Anura Cruiser** | 800 | 900 / 1,200 | 可选第二套涂装。 |
| **Littoria** | 1,200 | 900 / 1,200 | 可选第二套涂装。 |
| **B-52** | 600 | 1,200 | 自动尾炮。 |
| **P.28** | 300 | 500 | 自动机鼻炮。 |

**EUBM** — 两架新轰炸机的三号位均为 4 挂架 ASM，四号位为 4 挂架 EUBM。EUBM 备弹 16 发，装填 10 秒，支持 15 公里内对空、对地锁定，配有近炸引信。请与**实际爆心保持 1.5 公里以上**的距离，避免自伤。

**弹幕与放飞** — 在机库装备对应的特殊模块，进入飞行后按 H。两种弹幕均持续 20 秒，从触发时开始计算 30 秒冷却。Condor 的 SP2 和 Air Escort 分开计时。贴地飞行要给大型机体留足空间。多批载机同时出击时，帧率可能下降。

适用于 Windows Steam 版。Frontline-59 任务需要对应 DLC，Roosevelt 使用该 DLC 的资源。若机体或功能缺失，请检查重复安装，以及覆盖 `DB_Aircraft`、`DB_MF_Aircraft`、`DWeaponDB` 或两张常驻地图的其他模组。

---

### File verification · 文件校验

| File / 文件 | SHA-256 |
| --- | --- |
| `HeavyUnits-v1.7-B-Auto.zip` | `C7AC1B3BF92FE58C2BD3B6AD3FB9F9CE5B71D69B2D6C68A821A75D771EFB3BAF` |
| `~~~~~~~~~~~HeavyUnits_P.pak` | `D55023DD56DF71B14B34B867A3B5A5B7659E6888A95B66D68E1E7D90C2B289C8` |

### Credits · 致谢

Thanks to **Sector D2** for Project Wingman, **Columba0307** for the original engine effects and livery patch, and **Aralanche** for the separately distributed aircraft supported by the compatibility tool. Download those aircraft from their original author.

感谢 **Sector D2** 制作《僚机计划》，感谢 **Columba0307** 提供发动机特效与涂装补丁，感谢 **Aralanche** 制作兼容工具支持的独立机体。额外机体请从原作者处获取。
