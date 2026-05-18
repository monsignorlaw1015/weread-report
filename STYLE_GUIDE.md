# 微信读书报告生成技术规范

> 目标：下次生成新的阅读报告时，稳定产出一份样式精美、图表克制、文字不重叠、可直接打开的单页 HTML 报告。
>
> 这份文档沉淀自 `report-v2.html` 的多轮视觉修复。它不是创意备忘，而是生成规范。

---

## 1. 产物标准

最终交付优先做成一个独立 HTML 文件：

- 不依赖构建工具。
- 数据以内联 JSON 进入 `<script>`，避免浏览器本地打开时 fetch 失败。
- 图表优先用原生 SVG，不引入 D3 / ECharts，除非新报告明确需要复杂交互。
- 页面可以通过 `file://` 打开，也可以通过本地 `http.server` 验证。
- 必须在桌面宽度和移动宽度都做截图 QA。

推荐文件结构：

```text
report-v3.html
data/pack.json
data/wordcloud.json
REPORT_GENERATION_STYLE_GUIDE.md
WRITING_GUIDE.md
```

---

## 2. 设计系统

### 2.1 视觉基调

报告不是后台系统，也不是营销页。它应该像一份“私人阅读年鉴”：

- 大留白，慢节奏。
- 暖纸白背景。
- 深色正文。
- 少量焦茶 / 深青石 / 暖橙强调。
- 图表颜色服从主题，不做彩虹色。

推荐 CSS 变量：

```css
:root {
  --bg: #FAF8F5;
  --bg-warm: #F4EFE7;
  --card: #FFFFFF;
  --fg: #2A2418;
  --fg-muted: #6B5D4D;
  --fg-subtle: #A69988;
  --border: rgba(139, 90, 43, 0.12);
  --shadow: rgba(44, 36, 22, 0.08);
  --accent: #8B4A12;
  --warm: #D4643A;
  --secondary: #2F4F4F;
  --font-serif: "Noto Serif SC", "Source Han Serif SC", Georgia, serif;
  --font-sans: "Noto Sans SC", -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: "JetBrains Mono", "SF Mono", monospace;
}
```

### 2.2 页面骨架

```css
body {
  margin: 0;
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font-sans);
}

section {
  padding: 120px 24px;
}

.container {
  max-width: 980px;
  margin: 0 auto;
}

.section-title {
  font-family: var(--font-serif);
  font-size: clamp(28px, 5vw, 46px);
  line-height: 1.22;
  font-weight: 900;
  letter-spacing: 0;
}

.section-desc {
  max-width: 680px;
  font-size: 17px;
  line-height: 1.75;
  color: var(--fg-muted);
}
```

排版原则：

- 不使用负字距。
- 不用 `vw` 控制正文字号。
- 大标题可以大，但卡片内标题要克制。
- 一屏内只允许一个视觉主角。
- 卡片半径通常不超过 `14px`，信息卡推荐 `8px-12px`。

---

## 3. Hero 规范

Hero 的任务是让读者停下来，不是解释报告。

推荐结构：

```html
<section class="hero">
  <div class="hero-number">625</div>
  <div class="hero-unit">小时</div>
  <div class="hero-question">
    <span class="hero-question-line">你读完了它们。</span>
    <span class="hero-question-line">现在，轮到它们来读你了。</span>
  </div>
  <div class="hero-meta">...</div>
</section>
```

关键规则：

- Hero 金句最多两行。
- 主动手动换行，不交给浏览器随机断句。
- Big number 和 meta 已经承载数据，hero-question 不再重复数字。
- 不要把 hero 文案放进卡片。
- Hero 首屏要安静，不要堆装饰图形。

CSS：

```css
.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 60px 24px;
}

.hero-number {
  font-family: var(--font-mono);
  font-size: clamp(72px, 15vw, 148px);
  line-height: 1;
  color: var(--accent);
}

.hero-question {
  margin-top: 48px;
  max-width: 680px;
  font-family: var(--font-serif);
  font-size: clamp(24px, 4vw, 34px);
  line-height: 1.55;
  font-weight: 700;
}

.hero-question-line {
  display: block;
}
```

---

## 4. 图表选择原则

先问这张图要回答什么问题，再选图表。

### 4.1 时间趋势

用于回答：“阅读习惯什么时候上升、下降、断裂？”

推荐：

- 月度总量：柱状图。
- 月度品类结构：柱状图下方叠加品类色带，或堆叠面积图。
- 每日连续性：GitHub 风格热力图。

避免：

- 多层透明面积图。它容易脏、遮挡、颜色混浊。
- 把太多品类都画成曲线。读者看不出重点。

### 4.2 品类结构

用于回答：“读什么变多了，什么变少了？”

推荐：

- 每月柱状总量 + 品类占比色带。
- 少量关键月份加注释。

视觉规则：

- 品类色板固定，不随图变化。
- 同一品类在全报告中颜色必须一致。
- 注释只标 3-5 个关键节点。

### 4.3 投入度关系

用于回答：“哪些书真正占据了注意力？哪些书卡住了？”

最佳方案不是大气泡图，而是“二维小点云 + 少量标注”：

- X 轴：投入度，建议 `notes / progress`，用平方根比例压缩极端值。
- Y 轴：笔记量，建议用 `log10(notes + 1)`，避免头部书把其他书压扁。
- 点大小：固定小点，不再编码笔记量。
- 颜色：完读 / 未完 / 高投入未完。
- 外圈：未完书的阅读进度。
- 标签：只标 5-7 本关键书。

原因：

- 如果 Y 轴已经表达笔记量，再用气泡大小表达笔记量就是重复编码。
- 大气泡天然会重叠。
- 阅读报告不是数据探索工具，应该让读者先看懂故事。

### 4.4 语义词汇

用于回答：“笔记里的核心议题是什么？”

推荐：

- 不要直接做传统词云。
- 先做语义分组，再用主题卡 / 网络图 / 横向条形表达。
- 词频很高的词用数字显示，不要只靠字号。

### 4.5 作者关系

用于回答：“哪些作者像安全基地，哪些作者只是某种状态？”

推荐：

- 作者卡片列表。
- 右侧固定指标栏。
- 不要把 `77h · 431 notes` 这类自由文本直接塞右侧，容易换行漂移。

---

## 5. SVG 图表实现规范

### 5.1 SVG 坐标与留白

每张 SVG 都必须显式定义：

```js
const W = 760;
const H = 560;
const pad = { left: 86, right: 122, top: 56, bottom: 72 };
const cW = W - pad.left - pad.right;
const cH = H - pad.top - pad.bottom;
```

原则：

- 左侧如果有年份、轴标签，`pad.left` 不少于 `72`。
- 右侧如果有轴箭头或图例，`pad.right` 不少于 `96`。
- 顶部如果有标题或 Y 轴说明，`pad.top` 不少于 `48`。
- 标签永远不要贴边，必须 clamp 到绘图区内部。

### 5.2 热力图

推荐年度分行热力图：

```js
const years = [2024, 2025, 2026];
const cell = 11;
const gap = 3;
const labelW = 78;
const top = 28;
const yearGap = 28;
const rowH = 7 * (cell + gap) + yearGap;
```

重点：

- 年份和星期标签要分离，不能共用窄轴。
- 年份放 `x=0`，星期标签放 `x=labelW-16`。
- SVG 外层容器允许横向滚动，但整页不能横向溢出。
- 图例放在 SVG 下方居中。

颜色建议：

```js
function heatColor(seconds) {
  if (!seconds) return '#F0EDE8';
  const t = Math.min(seconds / 7200, 1);
  if (t < 0.18) return '#E6DDD2';
  if (t < 0.36) return '#D2BDA4';
  if (t < 0.58) return '#B9936D';
  if (t < 0.8) return '#8B5A2B';
  return '#5C341B';
}
```

### 5.3 投入度矩阵

推荐绘制逻辑：

```js
const maxEng = 9;
const maxNotes = 650;

function scaleX(v) {
  return pad.left + Math.sqrt(Math.max(0, v) / maxEng) * cW;
}

function scaleY(v) {
  return pad.top + cH -
    (Math.log10(v + 1) / Math.log10(maxNotes + 1)) * cH;
}
```

点的编码：

```js
const isFinished = book.progress === 100;
const isHighEng = book.engagement >= 2.5;
const r = isLabeled ? 6.2 : 3.8;
```

未完进度外圈：

```js
function progressArc(progress, r) {
  const pct = Math.max(0.04, Math.min(progress / 100, 1));
  const circ = Math.PI * 2 * r;
  return `${circ * pct} ${circ * (1 - pct)}`;
}
```

标签规则：

- 只标关键点，不要每个点都标。
- 标签数量控制在 5-7 个。
- 标签位置使用人工 offset map。
- 每次新增重点书后，必须截图检查标签重叠。
- 如果右上角头部书太多，只保留最能讲故事的一本。

反模式：

- 大气泡。
- 所有书都标书名。
- 标签贴着点。
- 用颜色、大小、透明度同时表达同一指标。

---

## 6. 信息卡与列表规范

### 6.1 作者列表

作者条目不要用 flex 自由挤压，使用固定右栏 grid：

```css
.author-item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 168px;
  align-items: start;
  gap: 24px;
  padding: 12px 0;
  border-bottom: 1px solid var(--border);
}

.author-item-content {
  min-width: 0;
}

.author-item-stats {
  justify-self: end;
  width: 168px;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
}

.author-stat {
  padding: 8px 10px;
  border: 1px solid rgba(139, 90, 43, 0.12);
  border-radius: 9px;
  background: rgba(250, 247, 242, 0.82);
}
```

HTML：

```html
<div class="author-item">
  <div class="author-item-content">
    <div class="author-item-name">张玮（《历史的温度》）</div>
    <div class="author-item-analysis">...</div>
  </div>
  <div class="author-item-stats">
    <span class="author-stat">
      <span class="author-stat-value">77h</span>
      <span class="author-stat-label">阅读</span>
    </span>
    <span class="author-stat">
      <span class="author-stat-value">431</span>
      <span class="author-stat-label">笔记</span>
    </span>
  </div>
</div>
```

移动端：

```css
@media (max-width: 720px) {
  .author-item {
    grid-template-columns: 1fr;
    gap: 10px;
  }
  .author-item-stats {
    justify-self: start;
    width: min(100%, 260px);
  }
}
```

### 6.2 Insight Block

深色 insight block 要确保可读：

```css
.insight-block {
  background: linear-gradient(135deg, #2A2418 0%, #3D3425 100%);
  color: #FAF8F5;
}

.insight-block strong {
  color: #F2A66F;
}
```

避免：

- 中灰字放在深棕背景上。
- 大段文字透明度过低。
- 用同色系渐变导致字融进背景。

---

## 7. 数据管线

### 7.1 推荐数据包

`data/pack.json` 应该尽量提供以下字段：

```json
{
  "overview": {},
  "monthly_categories": {},
  "heatmap": {},
  "category_overall": {},
  "notebooks": [],
  "quadrant": [],
  "shadow": {},
  "authors": []
}
```

生成 HTML 前，先把必要数据整理成前端直接可用的常量：

```js
const MONTHLY_CATS = {...};
const MONTHLY_TOTALS = {...};
const DAILY_HEATMAP = {...};
const QUAD_BOOKS = [...];
const CAT_COLORS = {...};
const CAT_ORDER = [...];
```

不要在浏览器里做重型清洗。报告 HTML 只负责展示。

### 7.2 数据容错

每个图表都要能处理空数据：

- 无值显示浅色空格。
- 空数组不报错，显示一行提示。
- 极端值要压缩，不能让一个点毁掉整张图。
- 标签文字要截断。

---

## 8. 响应式规范

必须检查这些宽度：

- 桌面：`1440 x 1100`
- 笔记本：`1280 x 900`
- 移动：`390 x 1000`

关键 CSS：

```css
* {
  box-sizing: border-box;
}

svg {
  max-width: 100%;
}

.chart-scroll {
  overflow-x: auto;
}
```

不要让整页横向滚动。只有图表内部可以横向滚动。

移动端原则：

- 双列卡片变单列。
- 固定右栏变为下方指标组。
- Hero meta 可以换行。
- 图表保留最小宽度，并在容器内横向滚动。

---

## 9. 视觉 QA 流程

每次生成或大改报告后，必须做四步检查。

### 9.1 脚本语法检查

```bash
node - <<'NODE'
const fs = require('fs');
const html = fs.readFileSync('report-v2.html','utf8');
const scripts = [...html.matchAll(/<script[^>]*>([\s\S]*?)<\/script>/gi)]
  .map(m => m[1])
  .join('\n');
new Function(scripts);
console.log('script syntax ok');
NODE
```

### 9.2 本地服务

```bash
python3 -m http.server 8976
```

### 9.3 Playwright 截图

```python
from pathlib import Path
from playwright.sync_api import sync_playwright

out = Path("/tmp/weread-shots")
out.mkdir(exist_ok=True)

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(viewport={"width": 1440, "height": 1100})
    errs = []
    page.on("pageerror", lambda e: errs.append(str(e)))
    page.goto("http://127.0.0.1:8976/report-v2.html", wait_until="networkidle")
    page.evaluate("""
      document.querySelectorAll('section').forEach(s => s.classList.add('visible'));
      if (window.drawRiverChart) drawRiverChart();
      if (window.drawThemeMap) drawThemeMap();
      if (window.drawHeatmap) drawHeatmap();
      if (window.drawQuadChart) drawQuadChart();
    """)
    page.locator(".hero").screenshot(path=str(out / "hero.png"))
    page.locator("#s3-heatmap").screenshot(path=str(out / "heatmap.png"))
    page.locator("#s4-quadrant").screenshot(path=str(out / "quadrant.png"))
    print("page errors:", errs)
    browser.close()
```

### 9.4 移动端溢出检查

```python
page.set_viewport_size({"width": 390, "height": 1000})
overflow = page.evaluate(
    "document.documentElement.scrollWidth > document.documentElement.clientWidth"
)
print("mobile horizontal overflow:", overflow)
```

如果 `overflow` 是 `True`，优先检查：

- SVG `min-width` 是否过大且外层没有 `overflow-x:auto`。
- 长标题是否没有断行。
- grid 固定列是否在移动端没有改为单列。
- 卡片内是否有 `white-space: nowrap`。

---

## 10. 最终人工检查清单

发布前逐项确认：

- Hero 主句没有尴尬换行。
- 每个 section 的标题和正文有足够呼吸感。
- 所有图表颜色与主题一致。
- 热力图年份和星期标签不重叠。
- 投入度矩阵标签不重叠，不被裁切。
- 列表右侧指标栏整齐，不出现英文换行碎片。
- 深色区域文字对比足够。
- 移动端无整页横向滚动。
- 浏览器控制台无错误。
- 图表无需滚动也能读懂主要结论。
- 每个图表下方或旁边都有一句“这个图说明什么”。

---

## 11. 常见返工原因

这些问题一旦出现，优先修：

1. **图表太像调试输出**：加留白、减颜色、减少标注。
2. **所有数据都想展示**：删到只展示能讲故事的数据。
3. **标签重叠**：减少标签数量，人工 offset，必要时只保留一个关键点。
4. **配色失控**：回到固定主题色板，不允许临时彩虹色。
5. **说明文字太学术**：按 `WRITING_GUIDE.md` 重写成朋友能听懂的话。
6. **移动端横向溢出**：检查 SVG、grid 固定列、nowrap。
7. **卡片太多太像仪表盘**：把重复卡片合并成段落或分组。

---

## 12. 下次生成建议流程

1. 先从数据里找 3-5 个真正有故事的变化。
2. 为每个故事选择图表，不要先画图再找解释。
3. 写 Hero 和 Coda，再写中间章节。
4. 搭 CSS 变量和页面骨架。
5. 做图表时先静态可读，再加动画。
6. 每完成一个图表就截图，不要最后一起修。
7. 做桌面 QA。
8. 做移动端 QA。
9. 对照 `WRITING_GUIDE.md` 清理文案。
10. 最后只保留最强的视觉和文字，不要舍不得删。

