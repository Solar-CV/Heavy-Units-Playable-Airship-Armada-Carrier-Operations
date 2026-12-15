# Heavy Units v1.5.1 · Playable Airship Armada & Carrier Operations

**[Download B · Auto Install / 自动安装版 ZIP](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.5.1-B-Auto.zip)**　|　[English](#english)　|　[简体中文](#简体中文)　|　[A · Manual / 手动版 · Nexus Mods](https://www.nexusmods.com/projectwingman/mods/918)

**Project Wingman · Windows / Steam · One PAK · 无需 UE4SS**

## English

**Optional v1.5.1 hotfix.** If Launch Wing already works for you in v1.5, you can skip this update. It fixes a hangar selection issue that could leave flares selected while Suriname’s preview was loading. The hangar now lists the carrier as **Suriname**.

Fly five airships, a B-52 or a P.28 helicopter. Launch a four-fighter squadron from Suriname’s twin decks, fill the sky with the 205’s FLAK or fly Roosevelt through its own glowing Cordium clouds. Your turrets and vertical launchers engage targets while you fly.

### Install the automatic edition

**[Download HeavyUnits-v1.5.1-B-Auto.zip](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.5.1-B-Auto.zip)**. Choose **one** edition. A and B install the same gameplay PAK. Neither requires UE4SS, a mod manager or additional aircraft packs.

> **Need help installing?**  
> **If the instructions below are confusing, copy the complete installation guide into your own AI assistant and ask it to identify your game folder and guide you through the installation step by step.**

1. Close Project Wingman. In Steam, open **Project Wingman → Properties → Installed Files → Browse**. The game folder contains `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`.
2. Extract the **entire ZIP** to a folder outside the game. Double-click `Install.cmd` in the extracted folder.
3. Check the detected Steam path or paste the game folder from step 1. Review the proposed changes and enter **Y** to confirm. Keep the extracted folder for `Uninstall.cmd`.
4. Start the game manually and check the hangar. For a quick test, select **Suriname → Launch Wing**, enter Free Flight and press **H** (default special module key). Look for four cyan markers.

If pressing H only releases flares, check for **> Launch Wing** in the hangar and **READY / Launch Wing** on the flight HUD. Automatic flares can still appear when the launch module is active.

### Upgrade or roll back

- **From v1.5 A or B**, run the new installer directly. Keep the earlier `_AirshipArmada-v1.5-backup` folder if present. The new uninstaller rolls back to v1.5. If you previously used v1.5 B, its own uninstaller can then restore the earlier setup.

- **Standard v1.4 installations can upgrade directly.** Setup recognizes original PAKs by hash, even if renamed or duplicated, and backs up the old `HeavyUnits`, `CarrierPaint`, `CarrierWing` and `RooseveltTurrets` Lua folders. It also recognizes Columba0307’s original patch and its `SkinPatch` folder.
- Keep `_AirshipArmada-v1.5.1-backup` in the game folder. UE4SS, the shared `mods.txt` and other mods stay in place. Old entries in `mods.txt` may remain after the scripts move.
- **To uninstall**, close the game and run `Uninstall.cmd`. It moves the v1.5.1 PAK to `_AirshipArmada-removed` and restores the previous installation when a backup exists.
- If setup detects custom files, review and back them up first. If Windows blocks the script, follow the manual edition’s guide. Remove development builds before installing.

### Flight guide

| Unit | HP | Cruise / full throttle (km/h) | Special feature |
| --- | ---: | ---: | --- |
| Anura Cruiser | 800 | 900 / 1,200 | Alternate livery |
| 205 Battleship | 2,000 | 800 / 1,100 | FLAK • 6 automatic launchers |
| Roosevelt | 3,200 | 700 / 1,000 | Cordium FlaK • 8 automatic launchers |
| Littoria | 1,200 | 900 / 1,200 | Alternate livery |
| Suriname Air Carrier | 1,600 | 700 / 1,000 | Launch Wing • alternate livery |
| B-52 | 600 | 1,200 max | Automatic tail gun |
| P.28 | 300 | 500 max | Automatic chin gun |

Select a module in the hangar, then press **H** in flight. **FLAK** and **Cordium FlaK** run for 20 seconds. Their 30-second cooldown starts on activation, leaving 10 seconds to wait after the barrage ends. **Launch Wing** sends up two MG-29s per deck every time you activate it and recharges in 180 seconds. The fighters use the game’s squadron AI, so their formations can differ from v1.4.

All five airships have engine-aligned contrails, smooth afterburner transitions and separate cruise and boost speeds. Four also leave Cordium trails, with Roosevelt keeping its own engine effects. Allow extra clearance around terrain. Multiple squadrons and dense effects can reduce frame rates.

### Compatibility

Built for the Windows Steam version. Frontline-59 missions require the DLC. Roosevelt uses Frontline-59 assets. If aircraft or features are missing, check for duplicate PAKs and other mods that replace `DB_Aircraft`, `DB_MF_Aircraft`, `DWeaponDB` or either persistent map.

---

## 简体中文

**v1.5.1 为可选修复。** 如果 v1.5 能正常放飞载机，可以跳过本次更新。修复了机库预览尚未加载完成时，选择放飞模块可能仍保留热诱弹的问题。机库中的航母名称已缩短为 **Suriname**。

驾驶五艘飞艇、B-52 轰炸机或 P.28 直升机。你可以从 Suriname 的双层甲板放飞四架僚机，用 205 的 FLAK 铺开防空弹幕，或驾驶 Roosevelt 穿过发光的碳铀云。飞行时，舰载炮塔和垂直发射器会自主交战。

### 自动版安装

**[下载 HeavyUnits-v1.5.1-B-Auto.zip](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.5.1-B-Auto.zip)**。A 手动版和 B 自动版使用相同的游戏 PAK，**二选一即可**。两版都无需 UE4SS、模组管理器或额外机体包。

> **安装遇到困难？**  
> **可以把完整安装指南复制给自己的 AI 助手，请它帮你找到游戏目录，并一步步指导安装。**

1. 退出游戏。在 Steam 打开 **Project Wingman → 属性 → 已安装文件 → 浏览**。游戏根目录下应能找到 `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`。
2. 把 ZIP **完整解压到游戏目录以外的文件夹**，再双击其中的 `Install.cmd`。
3. 核对自动识别的 Steam 路径，或粘贴第一步找到的游戏根目录。查看拟执行的改动，输入 **Y** 确认。保留解压目录，卸载时会用到其中的 `Uninstall.cmd`。
4. 手动启动游戏，在机库确认新增机体。想快速验证，可以选择 **Suriname → Launch Wing**，进入自由飞行，按特殊模块键（默认 **H**），观察是否出现四个青色友机标记。

如果按 H 后只看见热诱弹，请确认机库选项前有 **> Launch Wing**，进入关卡后 HUD 显示 **READY / Launch Wing**。启用放飞模块后，自动热诱弹仍会正常工作。

### 升级与回退

- **从 v1.5 A 或 B 升级**时，直接运行新版安装器。若已有 `_AirshipArmada-v1.5-backup`，请保留。使用新版卸载器可回到 v1.5。此前用的是 v1.5 B 时，回退后可再使用旧版卸载器恢复之前的安装。

- **标准 v1.4 可以直接升级，无需提前卸载。** 安装器按文件校验值识别改过名或重复的原版 PAK，并备份旧版 `HeavyUnits`、`CarrierPaint`、`CarrierWing` 和 `RooseveltTurrets` 四个 Lua 目录。也支持识别 Columba0307 的原版补丁和对应的 `SkinPatch` 目录。
- 请保留游戏根目录下的 `_AirshipArmada-v1.5.1-backup`。安装器会保留 UE4SS、共用的 `mods.txt` 和其他模组。旧脚本移出后，列表中仍可能留有旧名称。
- **卸载或回退**时，退出游戏并运行 `Uninstall.cmd`。卸载器会把 v1.5.1 的 PAK 移到 `_AirshipArmada-removed`，有备份时会恢复此前的安装。
- 如果检测到自定义文件，请先检查并自行备份。如果 Windows 策略阻止脚本运行，请按 A 版说明手动安装。安装前请先移出开发测试版。

### 机体与特殊模块

| 机体 | 血量 | 巡航 / 加力速度（km/h） | 特色 |
| --- | ---: | ---: | --- |
| Anura Cruiser | 800 | 900 / 1,200 | 备选涂装 |
| 205 Battleship | 2,000 | 800 / 1,100 | FLAK · 6 具自动发射器 |
| Roosevelt | 3,200 | 700 / 1,000 | Cordium FlaK · 8 具自动发射器 |
| Littoria | 1,200 | 900 / 1,200 | 备选涂装 |
| Suriname Air Carrier | 1,600 | 700 / 1,000 | Launch Wing · 备选涂装 |
| B-52 | 600 | 极速 1,200 | 自动尾炮 |
| P.28 | 300 | 极速 500 | 机鼻自动机炮 |

在机库选好特殊模块，飞行中默认按 **H** 启用。**FLAK** 和 **Cordium FlaK** 持续 20 秒，从触发时开始计算 30 秒冷却，所以弹幕结束后再等 10 秒即可重新使用。**Launch Wing** 每次从上下层甲板各放飞两架 MG-29，冷却 180 秒。僚机使用游戏原生编队 AI，归队距离可能与 v1.4 略有不同。

五艘飞艇都有与发动机对齐的凝结尾迹、平滑淡入淡出的加力尾焰，以及独立的巡航和加力速度。除 Roosevelt 外，其余四艘还有碳铀粒子尾迹。贴地飞行时请给大型舰体留足空间。多批僚机同时在场或特效密集时，帧率可能下降。

### 兼容性

适用于 Windows Steam 版。游玩 Frontline-59 任务需要对应 DLC，Roosevelt 使用了该 DLC 的资源。如果机体或功能缺失，请先检查重复 PAK，再排查覆盖 `DB_Aircraft`、`DB_MF_Aircraft`、`DWeaponDB` 或两张常驻地图的其他模组。

---

### File verification · 文件校验

| File / 文件 | SHA-256 |
| --- | --- |
| `HeavyUnits-v1.5.1-B-Auto.zip` | `D22B3DD5845BB61A2D0ED5D795A2167778127274C224BB3006C0E19AFB34CC52` |
| `~~~~~~~~~~~HeavyUnits_P.pak` | `C92B4D75EF862BE7802FD1EA99774167F5BCF44A3207D03D793B6A0EB718FBCC` |

### Credits · 致谢

Thanks to **Columba0307** for the original v1.4 engine effects and livery patch, including the removal of inherited PW-Mk.I wingtip vortices. Thanks to **Sector D2** for Project Wingman.

感谢 **Columba0307** 提供 v1.4 引擎特效与涂装补丁，并移除 PW-Mk.I 残留的翼尖涡流。感谢 **Sector D2** 制作《僚机计划》。
