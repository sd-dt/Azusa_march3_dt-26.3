# Azusa_march3_dt-26.3

sd-dt 的 **Minecraft 26.3 / Fabric 0.20.1 客户端整合包**，用于 TSL 服务器特供。

特别鸣谢

- **March7thSuki** 帮助完成了最坐牢的版本转换工作 —— https://github.com/SukiMuelsyse
- **MoMortis1917** 提供了 mo 改打印机、satella 等模组 —— https://github.com/MoMortis

## 包内容

- 服务器是纯净无模组服务器，本整合包只加强原版体验，全部模组都是客户端侧。
- 包内共 **153 个模组**：125 个来自 Modrinth（走官方 CDN），28 个自制/非平台源模组直接内嵌在 `overrides/mods/`。
- 其中包含测试用空模组 **棍木（stickwood）**：没有任何游戏内容，只在日志里打一行版本号，用来确认自动更新到底有没有把新版拉下来。

## 贡献者

| 贡献者 | 贡献 |
|---|---|
| [@sd-dt](https://github.com/sd-dt) | 整合包构建、模组兼容性验证、自动同步静态站、自制模组（azusa / instance-mover / litematicafastmove / shutdownfix / flashbackfix） |
| [@SukiMuelsyse](https://github.com/SukiMuelsyse) | 26.3 版本转换、模组兼容性验证 |
| [@MoMortis](https://github.com/MoMortis) | mo 改打印机、satella 等模组提供 |
## 怎么装

1. 在 [Releases](https://github.com/sd-dt/Azusa_march3_dt-26.3/releases/latest) 下载 **`Azusa_march3_dt-26.3-0.1.6.mrpack`**（545.2 MB，**完全离线完整包**：153 个模组 + config + 材质包 + 光影全部内置，安装后不再联网拉模组）
   - 整合包内 `files: []`，不含任何 CDN 下载项，PCL 只需要下载这一个文件
   - 包内自带 AutoModpack 与 bootstrap，装完即可自动同步
2. Prism Launcher / MultiMC / ATLauncher：直接「导入整合包」
   PCL2：把 `.mrpack` 拖进 PCL 窗口，或用「安装整合包 → 从本地文件」
3. 启动一次，日志里应能看到 `[stickwood] 棍木 1.0.0 已加载`
4. **装完即自动同步**：包内已带 AutoModpack 与 utomodpack/automodpack-bootstrap.json，首次启动自动连 https://sd-dt.github.io 拉清单，之后每次启动增量更新。若提示需要重启，重启一次即成

## 目录说明

| 文件 | 说明 |
|---|---|
| `modrinth.index.json` | Modrinth 格式清单（`files: []`，零 CDN 下载项） |
| Release 附件 | `v0.1.6` 完整包（`overrides/` 含 153 个模组 + config + 材质包 + 光影 + options.txt） |

## 只想补同步功能？（PlayerKit）

已经装好整合包、只想让客户端能自动同步时，下载 Release 里的 `Azusa_march3_dt-26.3-PlayerKit.zip`，解压后：

1. `mods\automodpack-5.0.0-rc.8.jar` → 你的实例 `mods\`
2. `automodpack\automodpack-bootstrap.json` → 你的实例 `automodpack\`（没有就新建，注意是「实例根/automodpack/」）
3. 启动游戏，模组会读一次该文件并自动删除，然后按 `https://sd-dt.github.io` 上的清单同步整合包

`automodpack-bootstrap.json` 必须同时有 `origin`、`endpoint`、`modpackId`、`connectionMode`；只有 `origin` 时它只记一条服务器、不会选中整合包（早期版本踩过的坑，当前版本已修）。
## 自测：确认自动同步在工作

`棍木（stickwood）` 是**常驻自测模组，永久留在包体里**：它除了在日志里打一行

```
[stickwood] 棍木 1.0.0 已加载 —— 本模组只会输出这一行，没有任何游戏内容
```

以外什么都不做，专门用来验证自动同步。

自测四步：

1. 打开实例目录 `mods\`，把 `stickwood-1.0.0-263.jar`（1.21.11 版是 `-12111.jar`）删掉或改名成 `.disabled`
2. 启动游戏 —— 启动阶段会自动从站点取回它，并提示「整合包更新已就绪，重启游戏后即可游玩」
3. 退出游戏（更新会在退出后应用，通常几秒）
4. 再看 `mods\`：`stickwood-1.0.0-263.jar` 回来了，日志里有上面那行 → 同步链路正常

如果第 4 步没回来：先看 `实例\automodpack\client\data\` 里有没有 `known-hosts.json`（没有就是没选中整合包 → bootstrap 里缺 `endpoint`/`modpackId`/`connectionMode`），再看 `实例\automodpack\helper\last-helper-run.log` 有没有 `RESULT: OK`。
## 自动同步（已上线）

静态托管站点：**https://sd-dt.github.io**

- `https://sd-dt.github.io/head` — 版本指针（当前 `contentToken` / `journalHead`）
- `https://sd-dt.github.io/journal` — 变更日志
- `https://sd-dt.github.io/objects/<sha1>` — 内容寻址文件（25 个自制模组，平台源模组直接从 Modrinth/CurseForge 拉）

### 玩家首次安装（只做一次）

1. 把 `automodpack-5.0.0-rc.8.jar` 放进实例 `mods\`
2. 在实例根新建 `automodpack\` 目录，放入 `automodpack-bootstrap.json`：

   ```json
   {
     "origin": "sd-dt.github.io:443",
     "serverName": "Azusa_march3_dt-26.3"
   }
   ```

3. 启动游戏 —— 模组会读一次该文件并自动删除，随后按站点清单同步整合包
4. 提示需要重启 → 重启即最新

之后每次启动自动增量更新，无需再动文件。

### 维护者发版流程

1. 在实例里改完模组/配置，执行 `/automodpack generate export-http D:\pack-export`
2. 把 `D:\pack-export` 里的 `head`、`journal`、`objects\` 整份覆盖进 `sd-dt.github.io` 仓库根（保留 `.nojekyll`）
3. 提交并推送，Pages 自动重建（约 30 秒）
4. 验证：`https://sd-dt.github.io/head` 的 `contentToken` 与本地 `head` 一致

### 已验证

- `/head`、`/journal`、`/objects/*` 全部 200；`head` 远端与本地 SHA256 完全一致
- 25 个对象逐个探测均 200；抽检最大对象（24,791,172 B）下载后 sha1 与文件名一致
- GitHub Pages 支持 `Range` 请求（206），符合 AutoModpack 原始 HTTP 客户端的分块续传需求

1.21.11 的对应基准仓库后续另开。

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 0.1.6 | 2026-12-12 | **当前版本 · 完整包**（545.2 MB）。153 个模组 + config + 材质包 + 光影全部内置，`files: []` 零 CDN 下载项；**内置 MuoniumPlayer 全部原生件**（Skija 渲染库 `config/muonium/native/skija/`、点歌后端 `qishui-backend/`、完整字体 `fonts/`、LX 转译器 `libs/`、SMTC `smtc/`），首次启动即正常渲染、无需「重启游戏生效」、也不联网拉这些大件；自带 AutoModpack + bootstrap，装完即可自动更新模组 |