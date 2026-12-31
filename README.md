# Azusa_march3_dt-26.3

sd-dt 的 **Minecraft 26.3 / Fabric 0.20.1 客户端整合包**，用于 TSL 服务器特供。

特别鸣谢

- **March7thSuki** 帮助完成了最坐牢的版本转换工作 —— https://github.com/SukiMuelsyse
- **MoMortis1917** 提供了 mo 改打印机、satella 等模组 —— https://github.com/MoMortis

## 包内容

- 服务器是纯净无模组服务器，本整合包只加强原版体验，全部模组都是客户端侧。
- 包内共 **152 个模组**，全部内置在 `overrides/mods/`（`files: []`，零 CDN 下载项，装完即玩）。
- `config/` 535 个文件、材质包 11 个、光影 1 个、`options.txt`、`configureddefaults/`、`defaultconfigs/`。
- **已移除 MuoniumPlayer**（其原生库体积大、且会弹更新提示顶掉其它界面），整合包不再包含它。
- 包含自研模组 **maumm（Map's Auto Update Modpack）**：负责整合包模组自动更新，见下文。
- 包含测试用空模组 **棍木（stickwood）**：没有任何游戏内容，只在日志里打一行版本号。

## 贡献者

| 贡献者 | 贡献 |
|---|---|
| [@sd-dt](https://github.com/sd-dt) | 整合包构建、模组兼容性验证、自制模组（azusa / instance-mover / litematicafastmove / shutdownfix / flashbackfix / maumm） |
| [@SukiMuelsyse](https://github.com/SukiMuelsyse) | 26.3 版本转换、模组兼容性验证 |
| [@MoMortis](https://github.com/MoMortis) | mo 改打印机、satella 等模组提供 |

## 怎么装

1. 在 [Releases](https://github.com/sd-dt/Azusa_march3_dt-26.3/releases/latest) 下载 **`Azusa_march3_dt-26.3-0.1.15.mrpack`**（472,990,608 B ≈ 451.1 MiB，完全离线完整包）。
2. Prism Launcher / MultiMC：直接「导入整合包」；PCL2：把 `.mrpack` 拖进 PCL 窗口，或用「安装整合包 → 从本地文件」；Axolotl / Modrinth App：`整合包 → 从文件安装`。
3. 启动即玩。材质包 / 光影已在包内 `options.txt` 里默认启用，模组全部就位，不需要再联网。
4. 日志里应能看到 `[maumm] 清单版本 0.5.2，条目 152` 与 `[maumm] Map's Auto Update Modpack 0.4.6 启动`。
5. 首次启动全包下载完成后，材质包会按 `options.txt` 的 `resourcePacks` 默认列表自动启用（与 26.3azusa-test1 实例一致）。

### 启动器兼容性（重要）

| 启动器 | 0.1.8 及以后 | 0.1.5 ~ 0.1.7 |
|---|---|---|
| PCL2 / Prism / MultiMC | 可以装 | 可以装（PCL 容忍 BOM） |
| Axolotl（美西螈）/ Modrinth App 系 | 可以装 | 提示「整合包数据无效」 |

原因：0.1.5–0.1.7 的 `modrinth.index.json` 带 UTF-8 BOM（`EF BB BF`），而 Modrinth App 系的解析是 `serde_json::from_str`，遇到 BOM 直接报 `expected value at line 1 column 1`，于是整包被判无效。0.1.4 与 0.1.8 的清单无 BOM，可正常安装。

## 自动更新（maumm）

从 0.1.8 开始，包内自带自研模组 **maumm（Map's Auto Update Modpack）**：

- 启动时拉取 `https://sd-dt.github.io/pack/manifest.json`，把 `mods/` 里每个 jar 的 SHA-256 与清单比对
- 有差异就下载到 `maumm/incoming/` 并校验，游戏内聊天栏提示「有 N 个模组待更新」
- 退出游戏后由独立助手进程落地（避开 Windows 文件占用），再进游戏即最新
- **默认只动 `mods/`**：config、材质包、光影、存档、你自己装的模组一概不碰（只有通用版显式打开「同步 config / 材质包 / 光影」时才会补这些资源）
- 模组菜单里点 maumm 的设置页可改清单地址、开关同步、立即检查一次（结果写 `maumm/maumm.log`）
- 主菜单右上角会显示「整合包更新 (N)」按钮，点开后询问界面有四个选项：「全包下载」（模组 + 资源：整合包里的 config / options.txt 只补本地缺的，本地已有的不覆盖；材质包 / 光影照常同步为整合包版本）、「仅模组部分」（只同步 mods/）、「稍后再说」、「不再提示」；选完显示同步进度条，完成后自动退出游戏并落地更新（回答按玩家 UUID 记在 `maumm/players.json`，同一版本不再重复询问）。0.4.3 起：选完选项（含 ESC 关闭）立即停止，本次启动不再重复弹窗，且只在主菜单弹、资源重载/加载 overlay 结束前不弹；0.4.4 起：实例迁移模组（instance-mover）首次询问未完成时先让它（等最多 30 秒）；0.4.5 起：资源同步（全包下载 / 通用版同步开关）不再覆盖本地已有的 `options.txt` 与 `config/` 下文件，只补本地缺的 —— 玩家键位与设置保留，更新不再重置键位；0.4.6 起：更新计划一出就立刻拉起落地助手（在后台等游戏进程退出后落地，玩家强杀游戏也能落地），助手单实例锁，停用退役模组时不再因旧 `.disabled` 已存在而跳过（修 ItemPhysic→ItemPhysicLite 切换后两个物理掉落模组同时加载、物品丢不出去的冲突）
- 通用版（`maumm-universal`）额外有一个开关「同步 config / 材质包 / 光影」，**默认关闭**：打开后会连 `config/`、`resourcepacks/`、`shaderpacks/`、`configureddefaults/` 一起补齐（资源清单是独立的 `pack/manifest-assets.json`，不影响老版本 maumm）

## 更新方式

下载新版 `.mrpack`，用同一种方式再导入一次即可 —— 启动器会把包内文件替换成新版，`saves/`、`screenshots/`、你自己加的模组与设置不会被删。

**包里不再包含 AutoModpack。** 之前版本让它接管 `mods/`，它会把「不是它自己装进去的模组」判成待删文件并清理（日志特征 `Prepared update changes: 0 changed, 151 removed`，随后卡在 `150 paths are held open`），导致装好的整包模组被清空。为满足「下载即用、游戏不自行改动 mods」的要求，从 0.1.7 起移除该模组。

## 目录说明

| 文件 | 说明 |
|---|---|
| `modrinth.index.json` | Modrinth 格式清单（`files: []`，零 CDN 下载项） |
| Release 附件 | `v0.1.15` 完整包（`overrides/` 含 152 个模组 + config + 材质包 11 + 光影 + `options.txt`） |

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1.15 | 2026-12-31 | **当前版本 · 完全离线**（472,990,608 B ≈ 451.1 MiB）。maumm 0.4.6：更新计划一出即拉起落地助手（强杀游戏也能落地）、助手单实例锁、停用退役模组覆盖旧 `.disabled` 不再跳过（修自动更新后 ItemPhysic 与 ItemPhysicLite 同时存在的物理掉落冲突）；其余同 0.1.14 |
| 0.1.14 | 2026-12-29 | 完全离线（472,989,978 B ≈ 451.1 MiB）。投影打印机 `litematica-printer-EMT.jar` 换为 EMT+261223 补丁版：Mixin handler `printer$renderFaceIfNeighborHidden` 去掉多余的 boolean 参数（对齐 litematica 0.29.2 的 `shouldRenderModelSide` 5 参签名），修规划框只画框不画方块；其余同 0.1.13 |
| 0.1.13 | 2026-12-29 | 完全离线（472,859,763 B ≈ 451.0 MiB）。ItemPhysic → ItemPhysicLite（轻量版掉落物理，`ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar`）；instance-mover 1.2.3、yuisync 0.1.6、maumm 0.4.4（选完选项不再重复弹窗、资源重载期间不弹、让位 instance-mover 首问）、mcedia 1.4.9；152 模组 / config 535 |
| 0.1.12 | 2026-12-16 | 完全离线（472,865,714 B ≈ 451.0 MiB）。`options.txt` 的 `resourcePacks` 默认启用列表对齐 26.3azusa-test1 实例的正确列表（16 项：新增 护眼大补丸 / 江原绘景 / 眨眼补丁等，共 11 个材质包 + 2 个内置项）；`pack/manifest-assets.json` 补上 `options.txt` 条目，maumm 全包同步后自动启用材质包；maumm 0.4.2 |
| 0.1.11 | 2026-12-15 | 完全离线（472,865,420 B ≈ 451.0 MiB）。maumm 0.4.0（询问界面四选项：全包下载 / 仅模组部分 / 稍后再说 / 不再提示；0.3.1 起 Modrinth 原站 < 300 KB/s 自动切自有服务器镜像 43.142.104.206:18443）；材质包 11；`options.txt` 默认启用项改为 march3 实例那套（缺的那个材质包没补进包，直接从列表去掉） |
| 0.1.9 | 2026-12-13 | （472,802,975 B ≈ 450.9 MiB）。152 模组（maumm 0.1.6 主菜单「整合包更新」按钮、instance-mover 1.1.9、guiscaleoddfix 1.0.0）+ config 535 + 材质包 11 + 光影 1；移除 MuoniumPlayer 与调试件 exitdiag |
| 0.1.8 | 2026-12-12 | 153 模组（+ maumm 0.1.0 自动更新）+ MuoniumPlayer 全部原生件（541.7 MiB）；清单无 BOM，所有启动器可装 |
| 0.1.7 | 2026-12-12 | 移除 AutoModpack（541.7 MiB）。清单带 BOM，Axolotl / Modrinth App 系会报「整合包数据无效」 |
| 0.1.6 | 2026-12-12 | 内置 MuoniumPlayer 全部原生件（545.2 MiB），仍含 AutoModpack |
| 0.1.5 | 2026-12-12 | 内置 Skija 渲染库（487.7 MiB），仍含 AutoModpack |
| 0.1.4 | 2026-12-12 | 首个完全离线完整包（477.7 MiB），仍含 AutoModpack |