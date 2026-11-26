---
name: screenshot-verify
description: "截图与界面核对：截图只存 TEMP/_scratch、当场删不改收尾删、手机/桌面/网页三条截图通道、能用断言就别用眼睛、PDF 真实留白量法、SVG 缩字糊、按文件名特征清存量。当要截手机/桌面/网页图、要核对界面效果、要量 PDF 排版、或用户抱怨硬盘里留了截图时使用。"
---

# 截图与界面核对

用户对「截图留在硬盘里」这件事发过 **3 次火**。这份技能的唯一目的：**让截图活不过当轮**。

---

## 一、铁律：截图不许进 Downloads / 桌面 / 文档

**原话（2026-11-12）**：
> 「我在电脑的下载里面发现好多照片，我之前不是说了吗，这些中间产物都要删」

**当时干了什么**：用 `savePath` 把 `_y1.jpg` / `_p1.png` / `_f1~5.png` 等 **20 张**调试截图全存进了 `%USERPROFILE%\Downloads`，看完没删。

**更早还留了 3 张（11-10）**——说明「收尾删」从来没真正做到过。

### 唯一允许的落点

| 场景 | 落点 |
| --- | --- |
| 临时看一眼睛 | `%TEMP%` 或工作区 `_scratch\` |
| 要看多轮 | `_scratch\` |
| **绝不** | `Downloads` / `桌面` / `文档` / 工作区根目录 |

### 删的时机：当场，不是收尾

**原话（2026-11-05）**：
> 「截完图或其他的中间产物都可以用完就删」

**判据只有一条**：**这东西下一步还会被读吗？不会就删。**

---

## 二、怎么截（三个通道，别选错）

| 目标 | 工具 | 说明 |
| --- | --- | --- |
| **手机** | `adb exec-out screencap -p > /path.png` | 直线输出，不落手机存储 |
| **桌面程序** | `mcp__wincu__windows_computer_use_screenshot` | 能截指定窗口，`savePath` 可控 |
| **网页** | `dsh_browser_screenshot` | `savePath` 必须在 downloadDir 内 |
| **静态 HTML** | Playwright `page.screenshot()` | 要 `fullPage` 参数 |

### 手机截图（最常用）

```bash
ADB="$ANDROID_HOME/platform-tools/adb.exe"   # 或直接用 PATH 里的 adb
OUT="/tmp/_shot_$(date +%s).png"
"$ADB" exec-out screencap -p > "$OUT"
```

⚠️ **不要用 `adb shell screencap` 再 `adb pull`** —— 会在手机上留文件。

### 截图后立刻读

```python
# 或者是 read_image 工具
```

读完**立刻 rm**，不攒。

---

## 三、读图：三种工具怎么选

| 情况 | 用什么 |
| --- | --- |
| 看图里有什么、文字是什么 | `read_image`（直接返回图像给自己看） |
| 图很大 / 非视觉模型 | `modlens_read_image`（返回文字摘要 + 全文转录） |
| 要量像素坐标 | `read_image` + 自己在图里数，或 `wincu` 的 OCR 带坐标 |

**判断标准**：我是视觉模型 → `read_image` 就够。要精确坐标 → OCR 版。

---

## 四、界面核对：别靠眼睛，靠断言

**用户 2026-10-24 原话**：
> 「你到底在干啥」「你还不如让我来操控」

背景：`_tap.py` 在 WebView 里失效（没开无障碍，`uiautomator dump` 只出空节点），我按截图目测坐标**连点错三次**。

### 规矩：一轮点错就停手

```
第一次点错 → 停下
第二次不要试 → 改成：①请他帮我点 ②跳过真机验证直接交给他试
```

### 能断言的就别用眼睛

| 想确认 | 怎么断言 |
| --- | --- |
| 元素在不在 | `dsh_browser_find` / `wincu find` |
| 文字对不对 | `dsh_browser_content` / OCR |
| 布局有没有撞页 | 量 PDF blocks 间距（`get_text('blocks')`） |
| 颜色对不对 | 取像素，比对 hex |
| 显示效果 | **只有这个必须看图** |

**根因解法**：WebView 开无障碍（`setAccessibilityDelegate` / 补 `aria-label`），否则 `uiautomator` 永远是空。

---

## 五、「他看到的大小 ≠ 真实大小」

**这条专治 PPT / PDF 排版**。

用户报「答题区太小」时，很多时候是**分页造成的视觉错觉**，不是 CSS 的锅。

**正确做法**：
1. 改完 CSS 必须渲图
2. **量 PDF 真实留白**：`get_text('blocks')` 量相邻文字块的 y 间距
3. 分页写死 `page-break-before: always`，**页数不能多于原来**

```python
import fitz
doc = fitz.open(pdf_path)
for p in doc:
    blocks = p.get_text('blocks')
    # blocks[i][3] 是下边界，blocks[i+1][1] 是上边界
    gaps = [blocks[i+1][1] - blocks[i][3] for i in range(len(blocks)-1)]
    print(f'第 {p.number} 页最大留白: {max(gaps):.1f} pt')
```

---

## 六、渲染 PDF / 图片时的坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| SVG 缩小后字糊 | 矢量整体缩放，13pt 缩到 44% 只剩 5.5pt | **提 `font-size` 到 19~26** + 重画扁而紧凑的图（压 viewBox 高度） |
| PDF 图片糊 | dpi 太低 | `dpi=105` + JPEG q78；局部要清晰用 `dpi=190` + `clip` |
| 字体渲染错 | 缺字体 | 检查 `fc-list` / 指定已装字体 |
| LibreOffice 渲染失败 | 沙箱权限 | 需要提权 |
| 中文乱码 | 编码 | `.ps1` 文件必须纯 ASCII；`.md` 用 UTF-8 |

---

## 七、清理：按文件名特征扫，别按体积

**2026-11-09 教训**：清存量时**按体积排名**——大头全是依赖，两次漏删都因此。

**要按文件名特征词扫**：

```bash
# 截图类
find . -maxdepth 2 \( -name "_shot*" -o -name "_screen*" -o -name "_v1*" -o -name "_p1*" \
  -o -name "_f[0-9]*" -o -name "_y1*" \) -not -path "./pyenv/*"

# 预览类
find . -name "preview" -type d

# 一次性探针
find . -maxdepth 2 \( -name "_probe*" -o -name "_diag*" -o -name "_verify*" -o -name "_check*" -o -name "_tools*" \)

# 样本
find . -maxdepth 1 -name "*-test"

# 临时导出
find . -maxdepth 2 \( -name "*_tmp*" -o -name "_tmp_*" \)
```

### 不删的

- 交付物本身
- 生成交付物的源工程（`build_html.py` 这种）
- 用户明确说留的
- 签名密钥、登录态、插件凭据

---

## 八、收尾标准动作

```bash
# 1. 列出本轮写了什么
ls -lt ~/Downloads/*.png 2>/dev/null | head
find . -maxdepth 1 -newermt "-2 hours" -name "*.png"

# 2. 逐个问「下一步还会被读吗」
# 3. 删
# 4. 回一句删了什么
```

**删完必须回一句**：「删了 X 张截图 / Y 个临时脚本」，让用户知道你没留垃圾。

---

## 九、常见故障

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `savePath` 被拒 | 不在 downloadDir 内 | 改用 `%TEMP%` |
| 截图全白 | 页面没渲染完 | 先 `wait` / `wait_idle` |
| 手机截图 0 字节 | USB 断了 | `adb devices` 查 |
| `uiautomator dump` 空 | WebView 没开无障碍 | 别再试，改成人工点或补 `aria-label` |
| 用户说「怎么还有图」 | 攒到收尾才删 | 改成当场删 |
