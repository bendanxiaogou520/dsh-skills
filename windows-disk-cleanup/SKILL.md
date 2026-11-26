---
name: windows-disk-cleanup
description: "Windows 上按清单卸载软件 / 清理磁盘残留：Everything 导出的 .efu、卸载残留、Appx 商店应用、注册表死链、C 盘空间清理；也用于「除了 X 都删了」这类要保住特定资产（插件凭据、登录态）的删除任务。当用户给一份 .efu 或文件清单说「都给我卸载/删了」、说 C 盘满了要清、或要清某个软件的残留时使用。"
---

# Windows 磁盘清理 / 按清单卸载

治的是「自己裸写删除脚本删错东西」和「删完不敢说删干净了」。这类活的失败模式不是删不掉，是**删多了**（把插件的凭据当残留删了）或**漏删**（只看命令没报错就交差）。

## 0. 动手前先过三问

1. 是**按清单卸载**（用户给 .efu / 文件列表 /「除了 X 都删」）还是**空间不够清 C 盘**？前者走 §1–§5，后者走 §6。
2. 有没有**必须保住的东西**？用户话里的「除了……」就是命脉，§2 的判据**必须跑**，不能凭印象。
3. 报时间：「我按清单核对 + 删除 + 复查，大概 N 分钟」。

## 1. 解析 .efu（Everything 导出）

`.efu` 是 CSV，列序固定：`"Name","Size","Date Modified","Attributes","Folder"`。
**完整路径 = Folder + Name**（`Folder` 自带结尾反斜杠，直接拼）。`Size` 为空 = 目录行。

```powershell
$rows = Import-Csv "C:\Users\<user>\Downloads\1.efu"
$rows | ForEach-Object { [pscustomobject]@{
  Path = $_.Folder + $_.Name
  Size = [double]$_.Size
} } | Group-Object { Split-Path $_.Path -Parent } |
  Sort-Object Count -Descending | Select-Object -First 25 Count, Name
```

**先按父目录聚类看，不要逐行读 143 行。** 聚类后 80% 的噪音（Temp 碎片、pnpm-cache 元数据）会自己归堆，真正的目标只剩几个顶层目录。

## 2. ★★★ 判据：路径出现在插件源码里 = 命脉，必须留

**不要按「efu 列没列」决定删不删** —— Everything 是按文件名匹配的，它会把你的插件凭据一起列出来。真正的判据是：**DSH 插件源码会不会读这个路径？**

```powershell
$plug = "$env:USERPROFILE\.dsh\profiles\desktop\node_modules"
Get-ChildItem $plug -Recurse -Include *.js -EA SilentlyContinue |
  Select-String -Pattern 'CodeBuddyExtension|qoder|workbuddy' |
  ForEach-Object { "{0}:{1}: {2}" -f $_.Filename, $_.LineNumber, $_.Line.Trim() }
```

- **搜到 → 留**，报告里单列「故意保留」并引源码行号。实例：`host-heartbeat-BtMcdOIa.js:5866` 从 `%LOCALAPPDATA%\CodeBuddyExtension\Data\Public\auth\workbuddy-desktop.info` 读登录态 —— efu 明确列了这个文件，删了反代立刻变没号的空壳。
- 只搜到 `process.env.LOCALAPPDATA` 这类通用 env 取值，**不等于**依赖某个具体目录，那种可以删。
- 关键认知：**反代/插件的凭据通常不在 App 本体里**，在 `.dsh\*.json`、`.dsh\.xxx-pool.*.json` 或 `CodeBuddyExtension` 这类共享扩展目录。这就是「App 删了还能反代」的原因，也是用户会追问的那件事 —— 主动说，别等他问。
- 判断某个告警要不要管：去源码里找它对应的函数（如 `workbuddyAppExecutableCandidates()`），看它**只服务加密字段解密**还是主路径。主路径缺了才致命。

## 3. 分三类，别混

| 类别 | 处理 |
| --- | --- |
| 待删 | §4 逐条删，删完 §5 复查 |
| 保留（插件资产 / 项目文档） | 不动，**报告里写清为什么留** |
| 删不掉（要管理员） | §6，给一行命令，别反复试 |

## 4. 删除姿势

- 删前先 `Test-Path -LiteralPath` 确认存在，并量大小（报告要用）：
  `(Get-ChildItem $p -Recurse -File -EA SilentlyContinue | Measure-Object Length -Sum).Sum`
- **一律 `-LiteralPath`**，路径里有空格、`[ ]` 时普通 `-Path` 会被当通配符炸掉。
- 商店应用（Appx）：`Get-AppxPackage *关键字*` → `Remove-AppxPackage`。
  ★ **卸载后 `Program Files\WindowsApps\<pkg>`、`C:\ProgramData\Microsoft\Windows\AppRepository\<pkg>.xml` 及其 `Packages\` 子目录、`Local\Packages\<pkg>` 系统自己回收** —— 别手动去删，手动删只会撞 Access denied 然后你以为没删干净。
- 注册表卸载项：`HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\<GUID>`。**先读 `InstallLocation` / `UninstallString`**：指向的 exe 已不存在 = 死链（App 早被手动删过），直接 `Remove-Item` 这个键，**不要试图跑卸载器**。同类还有 `HKCU:\Software\<厂商>`、`HKCU:\Software\Classes\<协议>`。
- **efu 没列的要扫盘补删**：`%APPDATA%\Microsoft\Windows\Recent\*.lnk`、开始菜单 `$env:APPDATA\Microsoft\Windows\Start Menu\Programs`、`%TEMP%`。按关键字二次扫，这次就补删了 2 个 Recent 快捷方式。

## 5. 删后两步复查（必做）

「命令没报错」≠「删干净了」，也 ≠「没删多」。两个方向都要验：

```powershell
# ① 待删的确认 GONE
foreach ($p in $toDelete) { if (Test-Path -LiteralPath $p) { "STILL THERE: $p" } }
# ② 保留的确认还在（删多了不会报错，只会静默毁掉插件）
foreach ($p in $keepList) { if (-not (Test-Path -LiteralPath $p)) { "LOST: $p" } }
# ③ 全局扫一遍只剩保留清单
Get-ChildItem $env:USERPROFILE,$env:LOCALAPPDATA,$env:APPDATA,C:\ProgramData `
  -Recurse -Depth 4 -EA SilentlyContinue |
  Where-Object { $_.Name -match 'qoder|workbuddy' } | Select-Object FullName
```

Appx 另走 `Get-AppxPackage *关键字*`（空 = 成功）。

## 6. 空间不够清 C 盘（另一条路）

没有清单时按收益从高到低，**每一项先量再删**：
`%TEMP%` 与 `C:\Windows\Temp` → 各包管理器缓存（`%LOCALAPPDATA%\pnpm-cache`、`pip cache purge`、npm cache）→ 更新残留 `C:\Windows\SoftwareDistribution\Download` → 休眠文件 `hiberfil.sys`（`powercfg /h off`）→ 回收站 → 浏览器 Profile 里已死站点的 IndexedDB。
★ 量完先报「哪一项能省多少」再动手，别边量边删。

## 7. Medium 令牌删不掉的两类（别反复试）

pwsh 跑在 **Medium IL**（`whoami /groups` 里 `Mandatory Label\Medium Mandatory Level` = `S-1-16-8192`）：

- `C:\Windows\Prefetch\*.pf` —— 连**列目录**都 `UnauthorizedAccessException`；`Test-Path` 返回 `ItemExistsUnauthorizedAccessError`。**这不等于文件不存在**，别据此报「已消失」。
- `C:\ProgramData\<某 Installer Diagnostics>` —— ACL 只给 `BUILTIN\Users` 读，能看不能删。

→ 交付时**给一行管理员命令就完事**，不要为这两项提权重试（一次都删不掉，纯烧时间）：

```powershell
Remove-Item C:\Windows\Prefetch\QODER*.pf,WORKBUDDY*.pf -Force
```

AppData / 注册表 HKCU / ProgramData 普通子目录在 Medium 令牌下**都能直接删**，不用提权。

## 8. 本机工具坑（每条都白烧过一轮）

- `pwsh` 工具带 `sandbox_permissions` **必须同时带 `justification`**，否则 `invalid escalation: sandbox_permissions requires a justification`。
- **读中文 JSON**：`Get-Content -Raw | ConvertFrom-Json` 会按 cp936 误解码（中文变 `瀛崥?`）并可能解析失败 → 用
  `[System.IO.File]::ReadAllText($p,[System.Text.Encoding]::UTF8) | ConvertFrom-Json`。
- 脚本**一律纯 ASCII**（PowerShell 5.1 下无 BOM 文件按 cp936 误解码报语法错）；别在一条 scriptblock 里堆多层 `-replace`，引号错配就 `MissingEndCurlyBrace`。
- 跑插件自带 CLI：入口是 **`lib\bin.js`** 不是 `bin.js`（看 package.json 的 `bin` 字段）。部分插件的 standalone CLI 在 DSH 外接跑会 `ERR_MODULE_NOT_FOUND`（peerDep 只有宿主提供），**这不代表插件坏了**，换 `doctor` 子命令或在宿主里跑。
- 查进程默认被沙箱拒，别「先试一下」。

## 9. 交付

- 一张表：路径 / 类别（删·留·要管理员）/ 大小 / 复查结果。
- **保留项必须写清为什么留并引源码行号** —— 否则用户认定你漏删（这次 efu 明列了 auth 文件却没删，不解释就是事故）。
- C 盘 free 前后对比：`(Get-PSDrive C).Free / 1GB`。
- 剩的管理员项单独列，附可直接粘贴的命令。
