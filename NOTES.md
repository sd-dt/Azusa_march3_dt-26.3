首个基准包。

- Minecraft 26.3 / Fabric 0.20.1，纯客户端整合包（服务器为纯净服）
- 153 个模组：125 个来自 Modrinth（官方 CDN 下载），28 个非平台源内嵌在 overrides/mods/
- 含测试用空模组 **棍木 stickwood 1.0.0**（无游戏内容，只在日志打一行版本号，用于验证自动更新）
- overrides 含 config（已剔除 261 MB 的 muonium 缓存）、resourcepacks、shaderpacks、options.txt

附件：`Azusa_march3_dt-26.3-1.0.0.mrpack`（104,092,358 B，sha256 a6a88d35fb6dea85bf3188a9bbb6e85869e9024a1ebf77583ee7984f246c1d90）

自动同步（AutoModpack 静态托管到 https://sd-dt.github.io）随后接入。

---

## 贡献者署名（加第三个人时照抄这一节）

GitHub 的 Contributors 头像区**只统计提交里的作者身份**，光把仓库权限设成 Write / Admin 不会让人出现在里面。两种署名方式：

### 1) 直接以对方身份提交（头像立刻出现）

关键是作者邮箱必须是**对方账号的 noreply 地址**，格式固定：

```
<GitHub 数字 id>+<login>@users.noreply.github.com
```

数字 id 用 API 取（别手抄，容易错）：

```
gh api users/<login> --jq .id
```

本项目已确认的两个：

| 账号 | 数字 id | noreply 邮箱 |
|---|---|---|
| SukiMuelsyse（March7thSuki） | 367820234 | `367820234+SukiMuelsyse@users.noreply.github.com` |
| MoMortis（PetraSM） | 302539263 | `302539263+MoMortis@users.noreply.github.com` |

提交时用 `--author` 指定作者，committer 仍留自己（`git -c user.name/user.email` 那组）：

```bash
# 1. 先把对方要贡献的内容落到工作区（例如 credits/<名字>.md）
git add credits/<名字>.md

# 2. 作者给对方，committer 是自己
git -c user.name='sd-dt' -c user.email='sd-dt@users.noreply.github.com' \
    commit --author='<login> <<id>+<login>@users.noreply.github.com>' \
    -m "contrib: 记录 <login> 的贡献（做了啥）"

git push origin main
```

验证（两条都要过）：

```bash
# a) 提交页能按作者筛出来，且 HTTP 200
curl -s -o /dev/null -w '%{http_code}\n' "https://github.com/sd-dt/Azusa_march3_dt-26.3/commits?author=<login>"
# b) 提交页 HTML 里能搜到对方登录名
curl -sL "https://github.com/sd-dt/Azusa_march3_dt-26.3/commit/<sha>" | grep -c '<login>'
```

### 2) 已有提交事后挂名（Co-authored-by）

适合「提交已经存在、事后补署名」。在 commit message **末尾空一行**后加 trailer：

```
docs: 加贡献者章节

Co-authored-by: SukiMuelsyse <367820234+SukiMuelsyse@users.noreply.github.com>
Co-authored-by: MoMortis <302539263+MoMortis@users.noreply.github.com>
```

- 生效位置：提交页会并排显示所有共同作者头像
- **不会**立刻进 Contributors 侧栏（实测：REST `/contributors` 仍只统计 author）
- 想让它稳定进侧栏，还得走方式 1

### 3) 最正宗的一条路

把两人加成 Write 协作者（已完成，邀请在挂着），**他们接受邀请后自己提交**，之后所有提交都自然计入。上面两种只是「人不在场时先署上名」的替代方案。

### 坑位

- `<<<` here-string 是 bash 语法，PowerShell 里会报「缺少文件规范」→ commit message 先写进 `$env:TEMP\xxx.txt`，再 `git commit -F <file>`
- PowerShell 5.1 的 `Get-Content -Raw` 默认按 GBK 解码 UTF-8 中文，`-match '中文'` 会误判为「没匹配」→ 一律用 `[System.IO.File]::ReadAllText($p, [System.Text.Encoding]::UTF8)`
- Contributors 侧栏是缓存接口，刚推完可能还只显示旧数据，等几分钟到一小时；别据此判断失败
- 数字 id 是**账号** id，不是仓库 id，也不是 commit 的 author id
## AutoModpack bootstrap 契约（2026-12-12 实测）

`实例根\automodpack\automodpack-bootstrap.json` 的字段与行为（javap rc.8 得出，日志验证）：

- 字段：`origin`、`endpoint`、`modpackId`、`connectionMode`、`secret`、`serverName`、`fingerprint`
- `BootstrapConfig.validate()`：`endpoint` 必须配 `modpackId` + `connectionMode`；否则抛 `Bootstrap endpoint requires a valid modpackId / requires connectionMode`
- `BootstrapConfig$Validated.installsModpack()` 等价于 `endpoint != null` —— **只写 origin 时它只往 servers.dat 记一条服务器、然后删掉 bootstrap 文件，不会选整合包**，于是启动时 `self-check CONTINUE` 什么都不做（1.0.1 就是这个坑）
- `connectionMode` 取值：`HOLEPUNCH` / `MAGIC` / `HTTP`（静态站用 `HTTP`）
- 端口：`AddressHelpers.parseStrict` 不写端口默认 25565，静态站必须显式写 `:443`
- 导入成功后文件自动删除；`*.exported.json`（`host bootstrap pin` 的产物）**不会被读**
- 应用更新时若文件被运行中的游戏占用，会启动 detached update helper 等游戏退出后应用；此时提示「重启游戏后即可游玩」
## 棍木 stickwood：常驻自测模组

- 定位：整合包内置的**自测用空模组**，永久随包发布，用户删掉它就能验证自动同步是否生效（被删 → 启动取回 → 退出应用 → 回来）。
- 已确认存在于三处：实例 `mods\stickwood-1.0.0-263.jar`(1,461 B)、导出树 `D:\pack-export\head` 的 ledger、1.0.2 mrpack 的 `overrides/mods/stickwood-1.0.0-263.jar`(1,461 B)。
- 发版时**不要**移除它：它同时充当「包完整性哨兵」，缺失时用户会立刻看到同步异常。
- 两份产物：`D:\1sd_dt\packs\_deploy\stickwood\stickwood-1.0.0-263.jar` 与 `-12111.jar`（各 1,461 B），源码在 `D:\1sd_dt\packs\_tmp\stickwood\`。
## mrpack 打包缺陷记录（2026-12-12）
`build.ps1` 曾写 `path = $f.path`，而 Modrinth `POST /v2/version_files` 返回的文件项字段名是 `filename`（无 `path`），导致 `modrinth.index.json` 的 125 条平台文件全部 `"path": null`。PCL 安装时报：
`Modrinth 整合包安装失败 → 下载额外文件失败 → 下载初始化失败 → 请输入含文件名的完整文件路径`（`System.ArgumentException`，`PCL.ModNet.LoaderDownload._Lambda$__13-2`）。
影响版本：1.0.0 / 1.0.1 / 1.0.2；修复版本：1.0.3（`path = "mods/" + filename`，125 条全部非空、唯一、无重复）。
自查命令：解包后读 `modrinth.index.json`，检查 `files[].path` 是否为空、是否唯一、basename 是否与 `downloads` 末端一致。
## 0.1.4：改为完整包，删除全部薄包（2026-12-12）

- 用户要求：整合包必须自带全部模组（不能靠装完再联网拉），此前 1.0.0–1.0.3 都是薄包（`files` 里 125 条 Modrinth CDN 项，`overrides/mods` 只有 28 个自制件）。
- 新版 `0.1.4`：`modrinth.index.json` 的 `files: []`，全部内容进 `overrides/`
  - `overrides/mods/` 153 个 jar / 435.5 MB（含 Flashback 191 MB）
  - `overrides/config/` 534 个 / 20.3 MB（已排除 `config/muonium` 261 MB 缓存）
  - `overrides/resourcepacks/` 11 个 / 49.1 MB、`overrides/shaderpacks/` 1 个 / 0.5 MB
  - `overrides/options.txt`、`overrides/configureddefaults/`、`overrides/automodpack/automodpack-bootstrap.json`(168 B)
- 产物：`Azusa_march3_dt-26.3-0.1.4.mrpack` 500,880,394 B（477.7 MB），SHA256 `45A1C5BF56582CAC6AFA1AE59FD330DDBAA34DF816FE833CD74A766DD7240081`，703 条目。
- 已删除 release `v1.0.0`/`v1.0.1`/`v1.0.2`/`v1.0.3`（含 tag）与中间产物 `v2.0.0`，仓库只保留 `v0.1.4`。
- 打包脚本仍为 `D:\1sd_dt\packs\_tmp\mrpack\build.ps1`（薄包流程），完整包用 staging `D:\1sd_dt\packs\_tmp\mrpack\full\` 重打包：`modrinth.index.json` 的 `versionId` 改版本号后按 `overrides/` 目录树 zip，条目时间戳统一 1980-02-01。
- 注意：PCL2 装完整包时只下载这一个文件，不再访问 `cdn.modrinth.com`；`files: []` 是合法 Modrinth 格式（PCL 与 Prism 都能装）。
## 0.1.5：把 Skija 原生库打进包里（下载即用）
- 现象：全新实例第一次启动时 MuoniumPlayer 的 SkijaHost 报 `Skija 原生库不可用 … config\muonium\native\skija 下面没有任何候选文件`，随后自己下载伴生包但需要「重启游戏后生效」；期间 Skia 渲染层被停用，主菜单只剩背景、按钮不绘制（看起来像卡死）。
- 修复：把已验证可用的三件原生库直接放进 `overrides/config/muonium/native/skija/`：
  - `windows/x64/skija.dll` 12,866,048 B
  - `windows/x64/icudtl.dat` 10,468,208 B
  - `windows/x64/skija.version` 8 B
  - 另附 `LICENSE-Skia.txt` / `LICENSE-Skija.txt` / `NOTICE-Skija.txt` / `README.txt`
- 效果：首次启动 `[MuoniumPlayer/SkijaNatives] 原生库最终走通：伴生包候选 windows/x64 · skija.dll · 0.143.17` 直接命中，不再需要二次重启，也不依赖玩家机联网拉伴生包。
- 体积：0.1.4 → 0.1.5 增加 23.3 MB（477.7 MB → 487.7 MB），条目 703 → 710。
- SHA256 `D3342461465E03D01021A36CF7DAD7D7F46676151ADB2F0E6203A405A1EEBB22`。
## 0.1.6：MuoniumPlayer 全部原生件内置（完全离线）
- 动机：玩家要求「下载即用」，不要模组启动后再联网补件、更不能靠外部工具修。
- 内置内容（全部来自已在本机跑通的实例，逐一确认可用）：
  - `config/muonium/native/skija/` 22.3 MB —— `windows/x64/skija.dll` 12,866,048 B、`icudtl.dat` 10,468,208 B、`skija.version` 8 B + 4 个 LICENSE/NOTICE
  - `config/muonium/qishui-backend/` 91.6 MB / 14 文件 —— `qishui-backend.exe` 86,958,080 B、`metasecml.dll` 8,836,368 B、`server.mjs` 27,388 B、`bdms.node` 164,216 B、`start.bat`、`config.json`、`README.txt` 等（**已排除** `cache/` 与 `backend.log`）
  - `config/muonium/fonts/` 11.8 MB —— `notosanskr_bold.ttf` / `notosanskr_regular.ttf`
  - `config/muonium/libs/` 13.1 MB —— `closure-compiler-v20240317.jar`
  - `config/muonium/smtc/` 0.1 MB —— `MuoniumSmtcWatcher.exe` / `.build` / `.cs`
- 体积：0.1.5 → 0.1.6：487.7 MB → **545.2 MB**（条目 710 → 730），压缩后净增 57.5 MB。
- 校验：`config` 561 文件、`mods` 153、`resourcepacks` 11、`shaderpacks` 1；包内无 `backend.log`、无 `cache/` 残留。
- SHA256 `1C62CD0777311CD31A719E20A8CD35FA33B8F42A06AB316A8F6A792B9699E2E2`。
## 0.1.7：移除 AutoModpack（彻底解决「模组被清空」）
- 实测证据（`versions\26.3test2\logs\latest.log`）：
  - `Prepared update changes: 0 changed, 151 removed`
  - `The update is blocked by paths held open by other processes: BadOptimizations-3.0.2-26.1-4.jar ... 150 paths are held open`
- 机制：AutoModpack 只承认自己通过对象库装进去的文件，`.mrpack` 直接铺进 `mods/` 的 151 个 jar 被判为「待删」；删除时游戏正占用这些 jar → 事务 `DEFERRED_LOCKED` → 退出后 helper 继续删 → `mods/` 被清空（只剩它自己的 jar / 之后补回的一两个）。
- 与「下载即用」目标直接冲突：全量包 + AutoModpack 不能共存。取舍：保留全量包，移除 AutoModpack。
- 0.1.7 = 0.1.6 − `overrides/mods/automodpack-5.0.0-rc.8.jar` − `overrides/automodpack/`；`mods` 152、`config` 561、其余不变；541.7 MB / 728 条目。
- SHA256 `81D8BB1C030E85D6112D403D1A2EE2A36FFA0B589C2E49BEDEE3F1CC9CE45175`。
- 更新方式改为「下载新版 .mrpack 覆盖导入」，`saves/` 与玩家自装模组不受影响。
## 0.1.8 / maumm 0.1.0（2026-12-13）

- 弃用 AutoModpack（它与「全量包」互斥：台账只认自己装的文件，会把 mrpack 铺进 mods 的 151 个 jar 全判外来并删除，见 0.1.7 说明）。
- 自研 `maumm`（id `maumm`，name `Map's Auto Update Modpack`）：
  - 引擎 `SyncEngine`：拉 JSON 清单 → 逐文件 SHA-256 比对 → 下载到 `maumm/incoming/*.part` → 校验 → 改名 → 写 `maumm/pending.json`；单个文件失败不影响其它文件。
  - 落地 `Helper`：shutdown hook 用 `java.home/bin/java.exe -cp <自身jar> dev.sd_dt.maumm.Helper <gameDir> <pid>` 拉起独立进程，轮询父进程退出后 move 覆盖 `mods/`，写 `maumm/helper.log`。
  - 配置 `config/maumm.json`：manifestUrl / enabled / checkOnStartup / notifyInChat；Mod Menu 设置页可改。
- 站点：`https://sd-dt.github.io/pack/manifest.json`（153 条）+ `pack/mods/` 29 个自托管 jar（48.76 MB），其余 124 条走 Modrinth CDN。
- 实测闭环（26.3test2）：删 `stickwood-1.0.0-263.jar` → 启动检出 1 个 → 下载 → 聊天提示 → 关闭游戏 → helper 落地 → `mods=153`、pending 清空、`RESULT: OK`。
- 产物：`Azusa_march3_dt-26.3-0.1.8.mrpack` 567,989,037 B / 729 条目 / SHA256 `F7D19FEC0C9C71B229A1CECA813983527B9A707BE6372C401B12A69C4BC5FE30`；jar `maumm-0.1.0.jar` 19,069 B。
- maumm 目前只出 26.3 版（编译用 mojmap 26.3 + modmenu 21.0.3）；1.21.11 需按该版本映射另编。

## 打包坑：modrinth.index.json 不能带 UTF-8 BOM（2026-12-13 实测）

**症状**：用 Axolotl（美西螈）/ Modrinth App 安装 0.1.5 / 0.1.6 / 0.1.7 时弹出「整合包数据无效」（英文 `Modpack data invalid`），PCL2 与 Prism 却能装。

**原因链**：
- Axolotl 是 Modrinth App 的分支，客户端安装走 `packages/app-lib/src/api/pack/install_mrpack.rs`
- 读清单：`read_entry_to_string(idx)` → `serde_json::from_str(&manifest)`（`install_mrpack.rs:2461-2462`、`1082-1084`），**没有剥 BOM**
- serde_json 遇到 `EF BB BF` 报 `expected value at line 1 column 1` → 归入 `parse_error` / `pack_error` → 前端映射到 `app.action-bar.install.summary.invalid-modpack` = 「整合包数据无效」（`install-job-notifications.ts:343-351` 的 case 表）

**实测证据**：
| 版本 | index 首字节 | Axolotl |
|---|---|---|
| 0.1.4 | `7B`（`{`） | 可装 |
| 0.1.5 / 0.1.6 / 0.1.7 | `EF BB BF 7B` | 整合包数据无效 |
| 0.1.8 | `7B` | 可装 |

**为什么会带上**：这几个版本的 index 是用 PowerShell `ConvertTo-Json` + `Set-Content`/`WriteAllText` 默认编码写的，Windows PowerShell 5.1 的 `Out-File`/`Set-Content` 默认带 BOM。

**规矩（以后打包必须遵守）**：
1. 写 `modrinth.index.json` 一律用 `[System.IO.File]::WriteAllText($path, $json, (New-Object System.Text.UTF8Encoding($false)))`
2. 打完包立刻验证：`[System.IO.Compression.ZipFile]` 取出该条目，首三字节不得是 `EF BB BF`，首字符必须是 `{`
3. 同时检查 `formatVersion` 为数字 `1`、`game` 为 `"minecraft"`、`dependencies` 含 `minecraft` 与 `fabric-loader`（Axolotl 在 `install_mrpack.rs:1083` 会硬校验 `pack.game == "minecraft"`）

## 0.1.9（2026-12-13）
- 152 模组（移除 MuoniumPlayer 与其原生件；移除调试件 exitdiag-1.0.0.jar——它把 dump 路径写死成 march2）
- maumm 0.1.6：主菜单右上角「整合包更新 (N)」按钮，点「立即应用并退出游戏」→ Minecraft.stop() → 退出后 helper 落地 → 再进即最新
- instance-mover 1.1.9（首启必弹 + 同步询问页 + firstRunDone 正确置位）、guiscaleoddfix 1.0.0（强制 Unicode 字体下保留奇数 GUI 缩放）
- 体积 472,802,975 B / 702 条目 / SHA256 8108780D78D8BD5635CB94B44F4C349BAF4EF8EC4485875A21D20FFEBA0E16AF
- 打包校验：index 首字节 123（无 BOM）、files 为空数组、game=minecraft、dependencies 含 26.3 与 fabric-loader 0.20.1、条目时间 1980-02-01
- 自测：解包到全新实例 versions\test-019 → Loading 350 mods、mods=152、maumm 报「清单版本 0.2.8，条目 152 / 已是最新」，remove 列表把 exitdiag 正确停用
## maumm 0.2.8：资源同步（config / 材质包 / 光影）与站点托管
- 新增通用版开关「同步 config / 材质包 / 光影」，默认 **关**（`config/maumm.json` 里 `syncAssets`）。开启后除模组外，还会补齐整合包里的 `config/`、`resourcepacks/`、`shaderpacks/`、`configureddefaults/`。
- **兼容老版本 maumm**：模组清单 `pack/manifest.json` 的字段与每一个已有 URL 一字未改，资源清单另开 `pack/manifest-assets.json`（`{version, generated, base, files:[{path,sha256,size,url}]}`），资源对象放 `pack/assets/<相对游戏目录路径>`。老版本根本不读这个文件，所以升级/降级互不影响。
- 代码侧细节：`SyncEngine` 只在 `Config.syncAssets` 为真时才去拉 `manifest-assets.json`（`assetsManifestUrl()` 由模组清单 URL 同级推导）；跳过 `mods/`、`config/maumm.json`、`maumm/` 前缀，保证不会覆盖玩家自己的 maumm 开关；下载进 `maumm/incoming-assets/<相对路径>`，校验 sha256 后写 `pending-assets.txt`，退出后由 helper 逐条落到游戏目录（先 `createDirectories` + 清只读 + `REPLACE_EXISTING`）。
- 站点侧：547 个资源对象 / 69.85 MB（config 535、resourcepacks 11、shaderpacks 1、configureddefaults 1）。

### 打包坑（重要）：资源对象必须按原始字节提交
首次上传后实测 39 个文本资源（`.toml` / `.properties` / `.json` / `.ini` / `.txt`）报「资源校验失败，丢弃」，原因是仓库开启了 `core.autocrlf=true`，提交时把 CRLF 规范化成 LF，Pages 发的字节与清单里的 sha256 对不上（例：`config/c2me.toml` 本地 13,867 B / 服务器 13,570 B）。
**修法**：仓库根加 `.gitattributes`
```
pack/assets/** -text
pack/mods/**   -text
```
然后 `git rm -r --cached pack/assets` + `git add pack/assets` 重新以原始字节入索引（commit `9a161ca`）。修完抽查 `config/c2me.toml`、`config/iris.properties`、`config/jei/client/default/jei-client.ini` 三个文件，服务器 sha256 与清单逐字相同。
**以后加任何二进制/配置资源进站点，先确认 `.gitattributes` 覆盖到了，再算 sha256 写清单。**

### 实测（versions\26.3-Fabric 0.20.1，universal 0.2.8）
- 打开 `syncAssets=true` 首轮：模组 1 项 + 资源 547 项 → 下载 508、失败 39（上述 CRLF 问题）
- 修好 `.gitattributes` 后重启：`失败 0 项`，只补缺的 37 个
- 两次累计 helper：`RESULT: OK 成功 398 项` + `RESULT: OK 成功 37 项`
- 落地结果：`config` 535 文件、`resourcepacks` 11、`shaderpacks` 1 —— 与整合包内完全一致；`mods` 152 jar + 2 `.disabled`（通用版把自己停用、内置版接管）
## 0.1.11（2026-12-15）
- maumm 0.4.0：询问界面改成四选项（全包下载 / 仅模组部分 / 稍后再说 / 不再提示）；全包=模组 + config/材质包/光影（`SyncEngine.check(gameDir,true)`），仅模组=只动 mods/。0.3.1 起 Modrinth 原站速度 < `directMinKbps`（默认 300 KB/s）自动切自有服务器镜像 `http://43.142.104.206:18443/modrinth{path}`（站点文件走 `http://43.142.104.206:18443{path}`）。
- `options.txt` 的 `resourcePacks` 默认启用项改为 `Azusa_march3_dt-26.3` 实例（march3 实例）那套，去掉该实例启用了但整合包没有的 呆鹅·银狼 材质包：
  `["vanilla","file/[眨眼补丁]FA+Player-vJE.zip","file/FA+Player-v1.1.zip","file/护眼大补丸1.19-26.3.zip","file/XK redstone display 26.3.0.zip","file/§cCozyUI§b  §7v1.11 §0.zip","file/!江原绘景 无缝玻璃 通透 扩展包 2602A.zip","chesttracker:darkmode_texture","punchy:punchy"]`
- 材质包 11（不新增材质包）；站点 `manifest-assets.json` 547 条（曾加过 呆鹅·银狼 后撤回：站点 `pack/assets/resourcepacks/` 与自有服务器同步删除，files 548→547）。
- 产物 `Azusa_march3_dt-26.3-0.1.11.mrpack` 472,865,420 B / 702 条目 / SHA256 `9206DE81756F2ABC627E762A9DCFC868BDC13CCE70AC1A791B8360CD3D4CC9ED`；index 首字节 `7B`（无 BOM）。
- 站点清单 0.4.2（maumm -> 0.4.0，remove + mods/maumm-pack-0.3.1.jar）。
- 同步更新自有服务器 /opt/dl/pack 的 manifest.json、manifest-assets.json、mods/maumm-pack-0.4.0.jar。

## 0.1.12（2026-12-16）
- 用户指认 `versions\26.3azusa-test1\options.txt` 的 `resourcePacks` 才是正确列表 → staging `overrides/options.txt` 第 68 行整行替换（16 项），`incompatibleResourcePacks:[]`；options.txt 变为 15,245 B，sha256 `205455f0aa6eca8f11b1e1be0f73f99969e51380d72cf2badb3f575b444a7e8b`。
- 站点 `pack/assets/options.txt` 同名覆盖；`pack/manifest-assets.json` 的 `options.txt` 条目 sha/size 同步为该值（files 548）；commit `0fd5d28` 已 push；自有服务器 `/opt/dl/pack/assets/options.txt` + `/opt/dl/pack/manifest-assets.json` 同步（HTTP 200 / 15245）。
- 产物 `Azusa_march3_dt-26.3-0.1.12.mrpack` 472,865,714 B / 702 条目 / SHA256 `ADE29BE70118E551FE10D512B537E1AAA584776D9758B45E7172B3E4F2FA0D10`；index 299 B 无 BOM；`overrides/options.txt` 为新的 16 项 resourcePacks 行；mods 152 / resourcepacks 11。

## 0.1.13（2026-12-29）
- 以 0.1.12 mrpack 为底（脚本 `_tmp\build_march3_0113.py`）：移除 ItemPhysic（含被改过 Throw.enabled 的禁用版）、instance-mover 1.2.2、yuisync 0.1.2、maumm 0.4.2；加入 ItemPhysicLite（FABRIC v1.6.13 mc26.3）、instance-mover 1.2.3、yuisync 0.1.6、maumm 0.4.4（含 0.4.3 的“选完停止/只在主菜单弹”与 0.4.4 的“overlay 未结束不弹”修复）、mcedia 1.4.9（站点新版）。
- 产物 `Azusa_march3_dt-26.3-0.1.13.mrpack` 472,859,763 B / 702 条目 / mods 152 / config 535 / resourcepacks 11 / shaderpacks 1 / options.txt / configureddefaults 1；SHA256 `0db6985d0640191c755497aca06e7982a4fa8be20243ed813c1f9d57742fd9c9`；index 无 BOM，versionId 0.1.13。
- 与站点清单 0.4.9 逐条核对：152 个 mod 的 path/sha256 完全一致。
- 站点 `pack/manifest.json` 0.4.9（maumm-pack-0.4.4.jar，replace 条目；remove 追加 ItemPhysic_v1.8.18 与 maumm-pack-0.4.2/0.4.3.jar；files 152，remove 33），站点与自有服务器 /opt/dl/pack 已同步。

## 0.1.14（2026-12-29）
- 投影打印机修复进主整合包：`mods/litematica-printer-EMT.jar` 由 EMT+261114（11,781,918 B，sha256 75762913278a37949f3eeb019a58a8b920cfbb15e0903bb517e9dee455c25b60）换成与 lite 1.0.4/1.0.5 相同的补丁版 EMT+261223（`_tmp\printer261223\printer-locked-261223.jar`，11,912,093 B，sha256 c7882807fa19d14bbdbde32453c986bb2b4bbbf8db27e52ab597125bbada50ea）。
- 原因：litematica 0.29.2 的 `BlockModelRendererSchematic.shouldRenderModelSide` 是 5 参，打印机 `MixinBlockModelRendererSchematic.printer$renderFaceIfNeighborHidden` 多带一个 boolean → Mixin InvalidInjectionException 整个类加载失败 → 规划框只有框没有方块。补丁把 handler 描述符去掉 Z 并改 VarInsn 槽位（详见 `_tmp/printer261223/patch/PatchPrinter.java`）。
- 产物 `Azusa_march3_dt-26.3-0.1.14.mrpack` 472,989,978 B / 702 条目 / mods 152 / 其余同 0.1.13；SHA256 `9925c85eeaa5025a914e89e4b2b082c20b1c825fa93877e598c77187ada28cfc`；index 无 BOM，versionId 0.1.14。
- 站点清单 → 0.5.0：`pack/mods/litematica-printer-EMT.jar` 替换、manifest 该条 size 11912093 / sha256 c7882807…；commit d3118f4 push；自有服务器 /opt/dl/pack/manifest.json + mods/litematica-printer-EMT.jar 同步（HTTP 200，11912093 B）。
- 备份原件：`_tmp\march3-printer-20261229\orig-litematica-printer-EMT-261114.jar`。

## maumm 0.4.5（站点清单 0.5.1，2026-12-31）
- 修「整合包更新会重置玩家键位」：SyncEngine.check(gameDir, true) 资源段（全包下载 / 通用版同步开关共用的那条路径）对本地已存在的 options.txt 与 config/ 下文件一律不覆盖（只补本地缺的文件），resourcepacks / shaderpacks / configureddefaults 等照常同步并覆盖；日志输出「保留玩家本地配置 N 个（options.txt / config 已存在的不覆盖）」。
- 修改：_tmp/maumm/src/dev/sd_dt/maumm/SyncEngine.java（资产规划段）、MaummClient.VERSION = "0.4.5"；uild_maumm.ps1 -Version 0.4.5 → _deploy/maumm/maumm-pack-0.4.5.jar 86,313 B sha256 a59d803abfacd464506facc6f7c162d23ed5de5fe951bd194b1bf4dc5ce0d813、maumm-universal-0.4.5.jar 86,368 B。
- 离线自测 _tmp/maumm/tests/dev/sd_dt/maumm/AssetProtectTest.java（本地 HttpServer + 假清单）：场景一老玩家 options.txt / config/testmod.json 本地已有 → pending-assets 只有缺的 config/newfile.json 与 resourcepacks/testrp.zip，本地两文件未被改；场景二全新实例 4 个全补；场景三与整合包一致的不重复下载。ALL PASS。
- 站点 pack/manifest.json 0.5.0 → 0.5.1（maumm-pack-0.4.5.jar 替换条目，remove 追加 maumm-pack-0.4.4.jar；files 152，remove 34），commit 91bf4e0 push；自有服务器 /opt/dl/pack/manifest.json + mods/maumm-pack-0.4.5.jar 同步（sha256 一致，HTTP 200 / 86313 B）。


## 0.1.15（2026-12-31）
- maumm 0.4.6（站点清单 0.5.2）：① SyncEngine.check 写出 pending 后立刻 `Helper.spawnIfPending(gameDir)` —— 落地助手在后台等游戏进程退出即落到 mods，玩家强杀游戏（关机钩子不跑）也能生效；② Helper 单实例 `FileLock`（`maumm/helper.lock`），关机钩子与提前拉起的两个助手不会互踩；③ Helper 等待父进程退出改为「等到进程真死」（上限 24 小时，超时直接退出不落地，不会在游戏还开着时动手）；④ 停用退役模组不再因同名的旧 `.disabled` 已存在而 `continue` 跳过（改为 `REPLACE_EXISTING` 覆盖）—— 修「自动更新 ItemPhysic→ItemPhysicLite 之后两个物理掉落模组同时加载、玩家丢不出物品」的冲突；⑤ 落地安装时顺手删除同名残留 `.disabled`。
- 离线自测（`_tmp/helper_test046`）：死 pid 直接落地（旧 .disabled 存在也会被覆盖）；模拟游戏 JVM 拉起助手 → 游戏存活期间不动文件，退出后落地停用成功；同时起两个助手 → 第二个「已有另一个落地助手在运行，本进程退出」。
- 产物 `Azusa_march3_dt-26.3-0.1.15.mrpack` 472,990,608 B / 702 条目 / mods 152 / 其余同 0.1.14（overrides 内 `maumm-pack-0.4.4.jar` 换成 `maumm-pack-0.4.6.jar`）；SHA256 `7b6173be18c8151b35e5c8ac055262e92a90e7667a66e04c81ce2b5b7e24e3dd`；index 无 BOM，versionId 0.1.15。
- 站点 `pack/manifest.json` 0.5.1 → 0.5.2（maumm-pack-0.4.6.jar 替换条目，remove 追加 maumm-pack-0.4.5.jar；files 152，remove 35），commit 5a01b90 push；自有服务器 /opt/dl/pack/manifest.json（md5 59b4db02e470bf95dab95287f42c9811）+ mods/maumm-pack-0.4.6.jar（86,764 B）同步。
