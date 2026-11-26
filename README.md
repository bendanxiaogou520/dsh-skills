<div align="center">

# DSH Skills · 我的 AI 助手技能集

**8 个从真实项目里长出来的技能（Agent Skills 开放标准格式）。**
**8 skills grown out of real projects, in the open Agent Skills format.**

[中文](#中文) · [English](#english)

![skills](https://img.shields.io/badge/skills-8-2f6fed?style=flat-square)
![format](https://img.shields.io/badge/format-Agent%20Skills-brightgreen?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

</div>

---

## 中文

### 这是什么

一份 `SKILL.md` 就是一段**给 AI 助手看的操作手册**。当任务匹配时，助手会加载它，按里面的步骤干活，而不是每次从零开始猜。

这套技能不是从教程抄的，是**从真实项目里长出来的**——每条规矩背后都对应一次踩坑。

### 八个技能

| 技能 | 解决什么 | 来源 |
| --- | --- | --- |
| **android-webview-app** | 把一个 HTML 单页打成能长期用的 APK：Gradle 构建、签名发版、file:// 路由、长按去浏览器感、自适应图标 | 做过 4 个 WebView 壳 App |
| **chaoxing-quiz** | 超星/学习通字体加密课的答题：字形指纹库解密、页面选择器、提交链路 | 刷完 60 节西方美术欣赏 |
| **windows-disk-cleanup** | Windows 按清单卸软件 / 清残留：Everything 导出的 .efu、卸载残留、注册表死链 | C 盘清理若干次 |
| **personal-data-app** | 把个人平台数据做成 App：数据源优先级、抓取三铁律、compact 压缩、离线同步 | 做过 Steam 年报 App |
| **github-release** | GitHub 发版：固定资产名、CDN 缓存验证、release 说明写法、私有化与凭据扫描 | 维护 5 个仓库 |
| **screenshot-verify** | 截图与界面核对：只存 TEMP、当场删、三条截图通道、能用断言就别用眼睛 | 被抱怨过 3 次「硬盘里怎么还有截图」 |
| **memory-maintenance** | 长期 AI 记忆库的维护：分层结构、短锚点改文件、六项体检、项目线全流程 | 自己的 42KB 记忆库 |
| **tutor-method** | 一对一家教出卷方法论：12 条铁律、答题区排版、学生诊断流程、家长沟通 | 持续 2 个月的家教 |

### 怎么用

**Claude Code / Codex：**
```bash
git clone https://github.com/<your-username>/dsh-skills.git
cp -r dsh-skills/* ~/.claude/skills/     # 或 ~/.codex/skills/
```

**DeepSeek Harness（DSH）：**
```bash
cp -r dsh-skills/* ~/.dsh/skills/
```

**只装一个：**
```bash
cp -r dsh-skills/screenshot-verify ~/.claude/skills/
```

装完不用重启，下次任务匹配到 description 里的关键词时自动加载。

### 格式说明

每个技能就是一个目录 + 一个 `SKILL.md`：

```markdown
---
name: skill-name
description: "什么时候该用它（这段决定要不要加载）"
---

# 标题
正文：怎么做、踩过什么坑、不要做什么
```

`description` 是最重要的字段——**它决定这个技能会不会被触发**。写得太窄用不上，写得太宽会误加载。

### 这些技能的共同特点

1. **每条规矩都有出处**：不写「应该这样做」，写「这样做是因为某次出了什么问题」
2. **写明不要做什么**：负面清单比正面清单更能防止犯错
3. **不重复背景**：技能只管「怎么做」，事实和历史放在别处

### 关于本仓库

这些技能来自个人项目，已做脱敏处理：去掉了本机路径、用户名、账号 ID、学生姓名等。

`tutor-method` 是**通用方法论版**——原始版本含具体学生档案，保留在私有仓库。

---

## English

### What this is

A `SKILL.md` is an **operating manual written for an AI assistant**. When a task matches, the assistant loads it and follows the procedure instead of improvising from scratch.

These weren't copied from a tutorial — they grew out of real projects. Every rule traces back to a specific mistake.

### The eight skills

| Skill | What it solves |
| --- | --- |
| **android-webview-app** | Packaging a single-page HTML into a long-lived Android APK: Gradle build, signing, `file://` routing pitfalls, icon generation |
| **chaoxing-quiz** | Auto-answering font-obfuscated quizzes on Chaoxing: glyph fingerprint DB, page selectors, submit chain |
| **windows-disk-cleanup** | Windows bulk uninstall and leftover cleanup: `.efu` exports, uninstall residue, dead registry links |
| **personal-data-app** | Turning personal platform data into an app: source priority, three scraping rules, offline sync |
| **github-release** | GitHub releases: fixed asset names, CDN cache verification, changelog structure, going private |
| **screenshot-verify** | Screenshots and UI verification: TEMP only, delete immediately, assert over eyeballing |
| **memory-maintenance** | Maintaining a long-lived AI memory store: layering, safe edits, health checks |
| **tutor-method** | One-on-one tutoring worksheet methodology: 12 rules, layout, student diagnosis, parent comms |

### Install

```bash
git clone https://github.com/<your-username>/dsh-skills.git
cp -r dsh-skills/* ~/.claude/skills/     # Claude Code / Codex
cp -r dsh-skills/* ~/.dsh/skills/        # DeepSeek Harness
```

### What they have in common

1. **Every rule cites a real failure** — not "you should", but "you should because this broke once"
2. **Negative checklists** — what *not* to do prevents more mistakes than what to do
3. **No background duplication** — skills hold *how*, facts and history live elsewhere

<sub>Sanitized from personal projects: local paths, usernames, account IDs and student names removed. `tutor-method` is the generic version; the original with a specific student's profile stays in a private repo.</sub>

---

## License

MIT — see [LICENSE](LICENSE).
