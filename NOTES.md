首个基准包。

- Minecraft 26.3 / Fabric 0.20.1，纯客户端整合包（服务器为纯净服）
- 153 个模组：125 个来自 Modrinth（官方 CDN 下载），28 个非平台源内嵌在 overrides/mods/
- 含测试用空模组 **棍木 stickwood 1.0.0**（无游戏内容，只在日志打一行版本号，用于验证自动更新）
- overrides 含 config（已剔除 261 MB 的 muonium 缓存）、resourcepacks、shaderpacks、options.txt

这版是**手动分发基准**，AutoModpack 静态托管同步随后接入。