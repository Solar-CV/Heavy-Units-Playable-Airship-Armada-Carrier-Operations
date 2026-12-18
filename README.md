# Heavy Units v1.6 · Playable Airship Armada & Carrier Operations

**[Download B · Auto Install / 自动安装版 ZIP](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.6-B-Auto.zip)**　|　[English](#english)　|　[简体中文](#简体中文)　|　[A · Manual / 手动版 · Nexus Mods](https://www.nexusmods.com/projectwingman/mods/918)

**Project Wingman · Windows / Steam · One PAK · 无需 UE4SS**

## English

**New in v1.6 · Condor** brings three flight decks and a wing of six blue-and-white F/C-15s. Launch the fighters, release four Anura escorts from under the wings, then let the fleet’s automatic batteries handle incoming targets. The hangar now includes six airships, the B-52 and the P.28 helicopter.

**Filming a sortie?** Try my [Free Cam mod](https://www.nexusmods.com/projectwingman/mods/929) for a side view of all three decks or a wide shot of the escort formation. It’s a separate, optional download.

### Install the automatic edition

**[Download HeavyUnits-v1.6-B-Auto.zip](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.6-B-Auto.zip)**. Choose **one** edition. A and B install the same gameplay PAK. Neither requires UE4SS, a mod manager or additional aircraft packs.

> **Need help installing?**  
> **If the instructions below are confusing, copy the complete installation guide into your own AI assistant and ask it to identify your game folder and guide you through the installation step by step.**

1. Close Project Wingman. In Steam, open **Project Wingman → Properties → Installed Files → Browse**. The game folder contains `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`.
2. Extract the **entire ZIP** to a folder outside the game. Double-click `Install.cmd` in the extracted folder.
3. Check the detected Steam path or paste the game folder from step 1. Review the proposed changes and enter **Y** to confirm. Keep the extracted folder for `Uninstall.cmd`.
4. Start the game, select **Condor** and equip **Air Escort** in the hangar. In Free Flight, select **SP2 · Launch Wing** and press the weapon fire button to launch fighters. Press **H** (default special module key) to deploy the escorts.

**Flying Suriname?** Equip **> Launch Wing** in the hangar and look for **READY / Launch Wing** on the HUD. Press **H** to launch fighters. Automatic flares still work with this module equipped.

### Upgrade or roll back

- **From v1.5 or v1.5.1, either edition**, run the v1.6 installer directly. Keep any `_AirshipArmada-v1.5-backup` or `_AirshipArmada-v1.5.1-backup` folders for earlier rollbacks.
- **Standard v1.4 installations can upgrade directly.** Setup recognizes original PAKs by hash, even if renamed or duplicated, and backs up the old `HeavyUnits`, `CarrierPaint`, `CarrierWing` and `RooseveltTurrets` Lua folders. It also recognizes Columba0307’s original patch and its `SkinPatch` folder.
- Keep `_AirshipArmada-v1.6-backup` in the game folder. UE4SS, the shared `mods.txt` and other mods stay in place. Old entries in `mods.txt` may remain after the scripts move.
- **To uninstall**, close the game and run `Uninstall.cmd`. It moves the v1.6 PAK to `_AirshipArmada-removed` and restores the previous installation when a backup exists.
- If setup detects custom files, review and back them up first. If Windows blocks the script, follow the manual edition’s guide. Remove development builds before installing.

### Flight guide

| Unit | HP | Cruise / full throttle (km/h) | Special feature |
| --- | ---: | ---: | --- |
| Anura Cruiser | 800 | 900 / 1,200 | Alternate livery |
| 205 Battleship | 2,000 | 800 / 1,100 | FLAK • 6 automatic launchers |
| Roosevelt | 3,200 | 700 / 1,000 | Cordium FlaK • 8 automatic launchers |
| Littoria | 1,200 | 900 / 1,200 | Alternate livery |
| Suriname Air Carrier | 1,600 | 700 / 1,000 | Launch Wing • alternate livery |
| Condor | 10,000 | 600 / 750 | SP2 Launch Wing • Air Escort |
| B-52 | 600 | 1,200 max | Automatic tail gun |
| P.28 | 300 | 500 max | Automatic chin gun |

- **Condor** launches two F/C-15s per deck. Launch Wing recharges in **60 seconds**. Air Escort releases four Anuras on an independent **180-second** cooldown. Condor carries 20 VT guns and 10 automatic Cordium SAM launchers. Each launcher reloads in **5 seconds**.
- **Suriname** launches two MG-29s per deck, four in total. Launch Wing recharges in **180 seconds**.
- **205 and Roosevelt** can equip FLAK and Cordium FlaK respectively. Press **H** to start a 20-second barrage. The 30-second cooldown starts immediately, so you can fire again 10 seconds after the barrage ends.

All six airships have engine-aligned contrails, smooth afterburner transitions and separate cruise and boost speeds. Five also leave Cordium trails, with Roosevelt keeping its own engine effects. Allow extra clearance around terrain. Multiple squadrons and dense effects can reduce frame rates.

### Compatibility

Built for the Windows Steam version. Frontline-59 missions require the DLC. Roosevelt uses Frontline-59 assets. If aircraft or features are missing, check for duplicate PAKs and other mods that replace `DB_Aircraft`, `DB_MF_Aircraft`, `DWeaponDB` or either persistent map.

---

## 简体中文

**v1.6 新增空中航母 Condor**。从三层甲板放飞六架蓝白涂装的 F/C-15，再从翼下释放四艘 Anura 组成护航编队。飞行中，舰载炮塔和垂直发射器会自主交战。机库现有六艘飞艇、B-52 轰炸机和 P.28 直升机。

**想拍一段舰队出击的视频？** 可以试试我做的 [Free Cam 自由镜头模组](https://www.nexusmods.com/projectwingman/mods/929)，从侧面拍下三层甲板放飞的瞬间，或拉远镜头拍摄整支护航编队。该模组可单独下载，按需选装。

### 自动版安装

**[下载 HeavyUnits-v1.6-B-Auto.zip](https://github.com/Solar-CV/Heavy-Units-Playable-Airship-Armada-Carrier-Operations/raw/refs/heads/main/downloads/HeavyUnits-v1.6-B-Auto.zip)**。A 手动版和 B 自动版使用相同的游戏 PAK，**二选一即可**。两版都无需 UE4SS、模组管理器或额外机体包。

> **安装遇到困难？**  
> **可以把完整安装指南复制给自己的 AI 助手，请它帮你找到游戏目录，并一步步指导安装。**

1. 退出游戏。在 Steam 打开 **Project Wingman → 属性 → 已安装文件 → 浏览**。游戏根目录下应能找到 `ProjectWingman\Binaries\Win64\ProjectWingman-Win64-Shipping.exe`。
2. 把 ZIP **完整解压到游戏目录以外的文件夹**，再双击其中的 `Install.cmd`。
3. 核对自动识别的 Steam 路径，或粘贴第一步找到的游戏根目录。查看拟执行的改动，输入 **Y** 确认。保留解压目录，卸载时会用到其中的 `Uninstall.cmd`。
4. 启动游戏，在机库选择 **Condor** 并装备 **Air Escort**。进入自由飞行后，选中 **SP2 · Launch Wing**，按武器发射键放飞舰载机。按特殊模块键（默认 **H**）释放护航艇。

**如果驾驶 Suriname**，请在机库确认已选中 **> Launch Wing**，进入关卡后 HUD 应显示 **READY / Launch Wing**。按 **H** 放飞舰载机。装备该模块后，自动热诱弹仍会正常工作。

### 升级与回退

- **从 v1.5 或 v1.5.1 的 A、B 任一版本升级**，直接运行 v1.6 安装器即可。如果已有 `_AirshipArmada-v1.5-backup` 或 `_AirshipArmada-v1.5.1-backup` 文件夹，请保留，方便继续回退到更早版本。
- **标准 v1.4 可以直接升级，无需提前卸载。** 安装器按文件校验值识别改过名或重复的原版 PAK，并备份旧版 `HeavyUnits`、`CarrierPaint`、`CarrierWing` 和 `RooseveltTurrets` 四个 Lua 目录。也支持识别 Columba0307 的原版补丁和对应的 `SkinPatch` 目录。
- 请保留游戏根目录下的 `_AirshipArmada-v1.6-backup`。安装器会保留 UE4SS、共用的 `mods.txt` 和其他模组。旧脚本移出后，列表中仍可能留有旧名称。
- **卸载或回退**时，退出游戏并运行 `Uninstall.cmd`。卸载器会把 v1.6 的 PAK 移到 `_AirshipArmada-removed`，有备份时会恢复此前的安装。
- 如果检测到自定义文件，请先检查并自行备份。如果 Windows 策略阻止脚本运行，请按 A 版说明手动安装。安装前请先移出开发测试版。

### 机体与特殊模块

| 机体 | 血量 | 巡航 / 加力速度（km/h） | 特色 |
| --- | ---: | ---: | --- |
| Anura Cruiser | 800 | 900 / 1,200 | 备选涂装 |
| 205 Battleship | 2,000 | 800 / 1,100 | FLAK · 6 具自动发射器 |
| Roosevelt | 3,200 | 700 / 1,000 | Cordium FlaK · 8 具自动发射器 |
| Littoria | 1,200 | 900 / 1,200 | 备选涂装 |
| Suriname Air Carrier | 1,600 | 700 / 1,000 | Launch Wing · 备选涂装 |
| Condor | 10,000 | 600 / 750 | SP2 放飞舰载机 · Air Escort 护航艇 |
| B-52 | 600 | 极速 1,200 | 自动尾炮 |
| P.28 | 300 | 极速 500 | 机鼻自动机炮 |

- **Condor** 每层甲板放飞两架 F/C-15，三层共六架，冷却 **60 秒**。Air Escort 一次释放四艘 Anura，独立冷却 **180 秒**。舰上配备 20 门 VT 机炮和 10 具自动碳铀 SAM 发射器，每具装填时间为 **5 秒**。
- **Suriname** 每层甲板放飞两架 MG-29，两层共四架，冷却 **180 秒**。
- **205 和 Roosevelt** 分别可选 FLAK 和 Cordium FlaK。按 **H** 触发后弹幕持续 20 秒，30 秒冷却从触发时起算，弹幕结束后再等 10 秒即可重新使用。

六艘飞艇都有与发动机对齐的凝结尾迹、平滑淡入淡出的加力尾焰，以及独立的巡航和加力速度。除 Roosevelt 外，其余五艘还有碳铀粒子尾迹。贴地飞行时请给大型舰体留足空间。多批僚机同时在场或特效密集时，帧率可能下降。

### 兼容性

适用于 Windows Steam 版。游玩 Frontline-59 任务需要对应 DLC，Roosevelt 使用了该 DLC 的资源。如果机体或功能缺失，请先检查重复 PAK，再排查覆盖 `DB_Aircraft`、`DB_MF_Aircraft`、`DWeaponDB` 或两张常驻地图的其他模组。

---

### File verification · 文件校验

| File / 文件 | SHA-256 |
| --- | --- |
| `HeavyUnits-v1.6-B-Auto.zip` | `04F283A34F3926F9A97D8C6C2482492F1BEAC6AEC83CDA3DAFBEDA29479B79F9` |
| `~~~~~~~~~~~HeavyUnits_P.pak` | `B8499A12B5BEA2E8F161637318411D8EA33A9C7B79E4B92F5820B870B9681A99` |

### Credits · 致谢

Thanks to **Columba0307** for the original v1.4 engine effects and livery patch, including the removal of inherited PW-Mk.I wingtip vortices. Thanks to **Sector D2** for Project Wingman.

感谢 **Columba0307** 提供 v1.4 引擎特效与涂装补丁，并移除 PW-Mk.I 残留的翼尖涡流。感谢 **Sector D2** 制作《僚机计划》。
