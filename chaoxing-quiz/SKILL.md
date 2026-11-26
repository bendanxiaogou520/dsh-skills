---
name: chaoxing-quiz
description: "超星/学习通加密课自动答题：字体加密用字形指纹库解密（跨章节可复用）、页面选择器、提交链路、多选题与判断题得分策略、外部答案源的使用边界。当要刷 mooc1.chaoxing.com 的章节测验、遇到 font-cxsecret 字体加密、或题目文字变成乱码方块时使用。"
---

# 学习通 / 超星 加密课自动答题

适用：超星慕课（`mooc1.chaoxing.com`）的**章节测验**，题干和选项被 `font-cxsecret` 字体加密。
典型触发：「学习通答题」「超星刷课」「字体加密」「章节测验」「cxsecret」。

**核心结论先说：加密必须解，不能靠截图猜。** 已建成可复用的**字形指纹库**，跨章节、跨课程都能复用。

---

## 0. 为什么不能绕过（先认清难度）

- 加密字体是**思源黑体早期版的子集，但 glyf 轮廓被简化/重排过**，
  和系统 Noto Sans SC **0/47 命中** —— **别试图匹配系统字体，此路不通**（试过）。
- canvas 渲染后与系统字体比 IoU / 汉明距离**不可靠**，gap 太小，只能肉眼认。
- 但 ★ **跨章节同一个真字的 glyf 轮廓完全一致**（已验「的/国/一」`identical=True`）
  → **所以能建指纹库，一次认完永久复用。**

---

## 1. 完整流水线（已验证，按顺序执行）

```
1. 打开
   https://mooc1.chaoxing.com/mycourse/studentstudy?chapterId=<kid>
     &courseId=<cid>&clazzid=<clazzid>&cpi=<cpi>&enc=<enc>&mooc2=1
   （这些参数从课程页 URL 里抄，别自己拼）

2. 点进「章节测验」
   dsh_browser_execute：点 li[id^=dct] 里 textContent 含「章节测验」的那个
   → 等 5s → 工作 iframe 出现 .TiMu

3. 取加密字体
   读 style 里 font-cxsecret 的 base64
   → POST 到本地 sink（见第 3 节）→ 落盘 <name>.ttf

4. 解码
   python lxt/glyphdb.py decode <ttf>
   → 命中映射 + 未命中码点列表

5. 只看没认过的字
   python lxt/render_miss.py <ttf> out/miss.jpg
   → read_image 肉眼认（一次几十个，很快）

6. 入库
   写 known_<章>_<节>.json → python lxt/glyphdb.py learn <ttf> <json>

7. 还原页面文本
   把 MAP 注入页面，conv() 替换题干 / 选项

8. 作答
   q.querySelectorAll('ul.Zy_ulTop > li')[k].click()
   ★ 点的是 li，不是 li 里面的 a

9. 提交
   iframe: x.c.defaultView.btnBlueSubmit()
   → 等 2.6s → 顶层 document.getElementById('popok').click()
   → 等 4.6s → 读成绩（★ 要重复点 4 次，每次间隔 3s）
```

---

## 2. 页面结构（照这个选，别猜）

| 东西 | 选择器 |
| --- | --- |
| 题目容器 | `div.TiMu` |
| 题干 | `.Zy_TItle` |
| 选项列表 | `ul.Zy_ulTop > li`（**点 li**） |
| 工作 iframe | 提交要拿 `x.c.defaultView` 才能调 `btnBlueSubmit` |
| 提交确认弹窗 | 顶层 `document.getElementById('popok')` |

**成绩读取**：提交后 `innerText` 里混着 I18N 文案、Python 库说明等噪音，
**正则只认 `本次成绩(\d+(?:\.\d+)?)分`**。

★ **结果页没有「重做」按钮 —— 答错无法重来。** 所以宁可慢，不要猜。

---

## 3. 字体怎么落盘：用本地 HTTP sink，别用 `a.download`

`a.download` 存的字体在 Downloads 里是 **`.tmp`**，而且下载不总成功。

正解：本地起一个小服务收 POST。

```
lxt/font_sink.py   → 端口 8799，POST /font 收 base64，落盘 lxt/fonts/<name>.ttf
lxt/pipeline.py    → 一体化版，三个端点 /font /learn /map
```

起服务（后台跑）：
```bash
cd "<工作区>" && ./pyenv/Scripts/python.exe lxt/pipeline.py
```

---

## 4. 答案策略（分数就是靠这几条撑住的）

### 多选题：**宁可少选，绝不多选**
超星规则：**全对满分 / 少选得一半 / 错选 0 分**。
→ 不确定的选项**一律不选**，稳拿一半比赌 0 分强。
（实测 5.2「希腊艺术特点」答 ABC 得 10/25，说明 D 也该选，但比全错强。）

### 判断题：题干含否定词时，答案偏「对」
踩过的坑：10.8 最后两道判断题都是「对」，我按语气猜成「错」，双双 0 分。
→ **题干以「不是 / 并不 / 不属于」开头时，答案偏「对」。**

### 找陷阱：人名国籍 / 流派归属是高发区
- 5.1 伊万斯：说他「美国人」是陷阱 —— **他是英国人**。
- 3.3「壁画艺术」与「洞窟艺术」概念重复 → **重复概念的选项不选**。

### 多选题错题要记下来
`ANSWER_KEY.md` 里的多选错题复盘是最值钱的部分，下次同类题别再错。

---

## 5. 外部答案源怎么用

`lxt/ANSWER_KEY.md`（来自 renrendoc 的文档）覆盖 1.1～5.5，但 ★ **是另一个版本的课程**：
- 题目措辞有差异 → **必须按题干语义匹配，别按题号**
- 几乎全是单选 / 判断 → **多选题仍要自己推**

→ **答案源只当交叉验证，最终以页面实际题目为准。**

---

## 6. 成绩记录（复用时的基线）

已跑完 60 节（1.1～10.8）：
- **约 41 节满分**
- 最低：10.8 = 33.3、5.1 = 60、3.2 = 62.5
- 未做：11.1 阅读（0 任务点）、12 问卷调查（都非测验）

★ **满分率卡在多选题**。要提升就把多选错题全部整理成规则表。

---

## 7. 复用清单（下次开新课程）

1. 读 `lxt/glyphdb.json`（已 300+ 条）—— **命中率会随节数递增**，从第 1 节就开始积累
2. 确认工作区和 `pyenv` 路径（本机 `<workspace>\pyenv\Scripts\python.exe`）
3. 起 `pipeline.py`，确认 8799 端口通
4. 从课程页抄 URL 参数（courseId / clazzid / cpi / enc）
5. 按第 1 节流水线跑，**每节提交前核对题目文本是否已完全还原**
6. 遇到新字才走「渲染 → 肉眼认 → 入库」

---

## 8. 边界

- 只处理**章节测验**；作业、考试、视频任务点是另一套接口，别混。
- 提交前**必须人工看一眼还原后的题干**——错一个字就可能整题答错。
- 一门课的 `enc` 参数有时效，过期要回课程页重新取。
