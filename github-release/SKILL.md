---
name: github-release
description: "GitHub 发版：固定资产名、CDN 缓存、release 说明写法、私有化与凭据扫描、topics 只加可验证的。当要给本机 App 发 GitHub release、改 README/CHANGELOG/LICENSE、补 topics、把仓库转私有、验证下载链接、或 release 链接 404 时使用。"
---

# GitHub 发版（私有工具 + 公开 App）

本机有 5 个仓库，其中 3 个公开（给外人下载）、2 个私有（自己的备份）：

| 仓库 | 可见性 | 用途 |
| --- | --- | --- |
| `pocket-ledger` | 公开 | 记账 App App |
| `word-loop` | 公开 | 背单词 App App |
| `dsh-workspace-kit` | 公开 | 脚本+技能 |
| `steam-wrapped` | **私有** | Steam 数据 App（2026-11-26 转私有） |
| `dsh-workspace` | **私有** | 记忆库备份 |

---

## 一、核心规矩：资产名固定，永不改

公开仓库的 README 里写死这个链接：

```
https://github.com/<your-username>/<repo>/releases/latest/download/<固定名>.apk
```

**所以每次发版必须上传两份同名文件**：

| 文件 | 用途 |
| --- | --- |
| `<固定名>.apk` | **给 README 链接用，永远叫这个名字** |
| `<固定名>-<版本>.apk` | 给人下载时区分版本 |

固定名对照：

| 仓库 | 固定名 |
| --- | --- |
| `word-loop` | `word-loop.apk` |
| `pocket-ledger` | `pocket-ledger.apk` |
| `steam-wrapped` | `steam-wrapped.apk` |

⚠️ **只传带版本号的那个，README 链接立刻 404。** 这个坑踩过：发 v1.48 时只传了 `pocket-ledger-1.48.apk`，链接直接挂。

---

## 二、发版四步

```bash
# 1. 改版本号（两处必须一起改）
#    *_v2/app/build.gradle  →  versionCode / versionName
#    网页里若有 const VER   →  一起改

# 2. 编译
cd <工程目录>/android && cmd //c build.bat

# 3. 发 release（两份资产）
gh release create v<版本> \
  "<apk路径>#<固定名>.apk" \
  "<apk路径>#<固定名>-<版本>.apk" \
  -R <your-username>/<repo> \
  --title "v<版本>" --notes-file release.md

# 4. 验证（见下）
```

---

## 三、验证：必须等 20 秒

**CDN 有缓存延迟，刚发完立刻测必然 404。** 这不是失败，别慌着重发。

```python
import urllib.request
for repo, name in [('word-loop','word-loop'), ('pocket-ledger','pocket-ledger')]:
    u = f'https://github.com/<your-username>/{repo}/releases/latest/download/{name}.apk'
    r = urllib.request.urlopen(urllib.request.Request(u, headers={'User-Agent':'p'}), timeout=30)
    print(repo, r.status, int(r.headers.get('Content-Length',0))//1024, 'KB')
```

**判定标准**：HTTP 200 + 体积与本地 APK 一致。

⚠️ `releases/download/v1.48/xxx.apk`（带具体 tag）比 `releases/latest/download/` 更新更慢，验证时优先测 latest。

---

## 四、release 说明的写法

**不要只写一句话。** 结构照这个来：

```markdown
## <一句话主题>

### 新增
| 功能 | 说明 |
| --- | --- |

### 修复
**<问题名>（重大/一般）** —— 根因 + 怎么修的

### 数据
| 项 | 值 |

### 安装
1. 下载 xxx.apk
2. 允许安装未知应用
3. 打开即用

### 校验
文件 / 大小（字节）/ versionCode / 系统要求
```

**为什么值得花这个功夫**：Releases 页面是外人判断「这项目还在不在维护」的地方。一句话的 release 等于告诉别人「这人不认真」。

---

## 五、仓库该有的文件

一个像样的公开仓库，除了 README 还应该有：

```
README.md       ← 徽章 + 定位 + 功能表 + 安装 + 版本历史 + 致谢
CHANGELOG.md    ← 逐版本变更
LICENSE         ← MIT（本机默认）
docs/
  DATA.md       ← 数据来源、字段说明（有数据的产品必须有）
```

README 顶部徽章：

```markdown
![version](https://img.shields.io/badge/version-2.4.0-2f6fed?style=flat-square)
![platform](https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white)
![size](https://img.shields.io/badge/APK-1.1%20MB-lightgrey?style=flat-square)
![offline](https://img.shields.io/badge/offline-100%25-brightgreen?style=flat-square)
```

---

## 六、Topics：只加能验证的

⚠️ **加 topics 前先看代码，不看代码就不加。** 2026-11-26 的事故：给两个 Java 写的 WebView 壳加了 `kotlin` 和 `jetpack-compose`，用户问「这是真的吗」，一查 `.kt` 文件 0 个。

```bash
# 加之前先查
find <工程>/app/src -name "*.kt" | head    # 空 = 纯 Java，别加 kotlin
grep -r "implementation" <工程>/app/build.gradle   # 看有没有 compose
```

安全的 topics（有实际内容支撑才能用）：

| topic | 什么时候能用 |
| --- | --- |
| `android` `apk` | 一定是 APK |
| `offline-first` `local-first` | 真的不联网 |
| `privacy` | 真的不申请网络权限 |
| `cet6` `vocabulary` `english-learning` | 内容真的是这个 |
| `expense-tracker` `ledger` `todo` | 功能真的是这个 |

---

## 七、私有化（反向操作）

某个仓库不想给人看了：

```bash
gh repo edit <your-username>/<repo> --visibility private --accept-visibility-change-consequences
```

**必须做匿名验证**（不带任何凭据）：

```python
import urllib.request
u = 'https://api.github.com/repos/<your-username>/<repo>'
try:
    urllib.request.urlopen(urllib.request.Request(u, headers={'User-Agent':'probe'}), timeout=20)
    print('⚠️ 仍可见！')
except urllib.error.HTTPError as e:
    print(e.code, '(404 = 正确)')
```

release 下载链接也要单独验一遍。

---

## 八、先查凭据泄露

**私有化之前、公开之前，都要扫一遍**：

```bash
# 三个敏感词
for kw in "<你的API Key>" "<YOUR_STEAM_ID>" "gouyou"; do
  gh api "search/code?q=$kw+repo:<your-username>/<repo>" --jq '.total_count'
done
```

命中 0 才是干净的。

---

## 九、工作区备份仓库（dsh-workspace）

这个不走 release，走脚本：

```bash
cd "<workspace>"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\tools\sync-to-github.ps1"
```

- 只在动了 `memory\` / `projects\` / `AGENTS.md` / `tutor\` / `技术\` 时跑
- 提交前预检：`pre-commit` 钩子跑 `check_memory.py` + `check_pages.py`，不绿就拦
- **被拦就去修，不要 `--no-verify`**
- git 作者名在 `.git\config` 里是乱码，脚本已用 `-c user.name=...` 覆盖

---

## 十、常见故障

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 下载链接 404（刚发） | CDN 缓存 | 等 20 秒重测 |
| 下载链接 404（一直） | 资产名不是固定名 | 补传 `<固定名>.apk` |
| `latest` 指向旧版 | 新 release 是 prerelease/draft | `gh release edit <tag> --prerelease=false --draft=false` |
| 推送失败 | 代理 | 脚本会自动探测 `127.0.0.1:7892` |
| `gh` 报未登录 | 凭据失效 | `gh auth status` 查，用户自己 `gh auth login` |
