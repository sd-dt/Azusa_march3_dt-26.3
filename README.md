# Azusa_march3_dt-26.3

sd-dt 的 **Minecraft 26.3 / Fabric 0.20.1 客户端整合包**，用于验证「整合包自动同步」这一套流程。

- 服务器是纯净无模组服务器，本整合包只加强原版体验，全部模组都是客户端侧。
- 包内共 **153 个模组**：125 个来自 Modrinth（走官方 CDN），28 个自制/非平台源模组直接内嵌在 `overrides/mods/`。
- 其中包含测试用空模组 **棍木（stickwood）**：没有任何游戏内容，只在日志里打一行版本号，用来确认自动更新到底有没有把新版拉下来。

## 怎么装

1. 在 Release 里下载 `Azusa_march3_dt-26.3-1.0.0.mrpack`
2. Prism Launcher / MultiMC / ATLauncher：直接「导入整合包」
   PCL2：把 `.mrpack` 拖进 PCL 窗口，或用「安装整合包 → 从本地文件」
3. 启动一次，日志里应能看到 `[stickwood] 棍木 1.0.0 已加载`

## 目录说明

| 文件 | 说明 |
|---|---|
| `modrinth.index.json` | Modrinth 格式清单（125 个平台模组的 sha1/sha512 + 下载地址），可直接与上游对比 diff |
| Release 附件 | 完整 `.mrpack`（含 `overrides/`：config、resourcepacks、shaderpacks、options.txt、28 个非平台模组） |

## 自动同步

本仓库是**手动分发基准**。自动同步走 AutoModpack 静态托管：

1. 在装了 AutoModpack 的实例里生成导出树（`head` / `journal` / `objects`）
2. 上传到 `https://sd-dt.github.io` 站点根（AutoModpack 客户端只认域名根的 `/head`、`/journal`、`/objects/<sha1>`）
3. 玩家放一次 `automodpack/automodpack-bootstrap.json`，之后每次启动自动增量更新

1.21.11 的对应基准仓库后续另开。

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 1.0.0 | 2026-12-12 | 首个基准包，153 模组，含棍木 1.0.0 |