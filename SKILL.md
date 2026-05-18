---
name: 书读你
description: 基于微信读书全量历史数据生成个人阅读报告，Guardian/Pudding.cool 风格，单页 HTML，无外部依赖
version: 1.0.0
---

# 书读你 — 微信读书个人报告生成器

> 核心目标：通过阅读数据认识自己。不是数据看板，不是完成度统计，是一份私人阅读自画像。

**触发词**："生成阅读报告"、"做个读书报告"、"微信读书报告"、"weread 报告"、"书读你"

---

## 安装检测（用户给 URL 时执行）

如果用户给了这个仓库的 GitHub URL 并要求安装，执行以下步骤：

**第一步：检测平台**

```bash
which openclaw 2>/dev/null && echo "PLATFORM=openclaw" || \
which claude 2>/dev/null && echo "PLATFORM=claudecode" || \
echo "PLATFORM=other"
```

**第二步：克隆到对应目录**

- OpenClaw / MyAgents：`git clone <url> ~/.myagents/skills/weread-report`，再软链接到项目 `.claude/skills/`
- Claude Code：`git clone <url> ~/.claude/skills/weread-report`，或放入当前项目 `.claude/skills/`
- 其他：克隆到用户可访问的 skills 目录

**第三步：引导配置 API Key**

安装完成后告知用户：
> "书读你 Skill 已安装。在开始之前，你需要先获取微信读书 API Key：
> 1. 打开 https://weread.qq.com/r/weread-skills 完成安装并获取 Key
> 2. 在终端执行：`export WEREAD_API_KEY=wrk-xxxxxxxx`
> 建议写入 ~/.zshrc 永久生效。完成后说"生成阅读报告"即可。"

---

---

## Step 0: 前置检查

检查 `WEREAD_API_KEY` 环境变量是否已设置：

```bash
echo $WEREAD_API_KEY
```

**已设置（输出 `wrk-` 开头的字符串）** → 直接进入 Step 1。

**未设置（空输出）** → 显示以下引导，停止执行：

---

需要先安装微信读书 Skills 并获取 API Key：

1. 打开 https://weread.qq.com/r/weread-skills，按页面说明安装项目并获取 API Key
2. 在终端执行（替换为你的实际 Key）：
   ```bash
   export WEREAD_API_KEY=wrk-xxxxxxxx
   ```
3. 建议永久写入，避免每次重设：
   ```bash
   echo 'export WEREAD_API_KEY=wrk-xxxxxxxx' >> ~/.zshrc && source ~/.zshrc
   ```
4. 重新运行报告 Skill

---

## Step 1: 数据采集

所有 API 调用通过统一入口，使用当前 weread skill 的 `skill_version`：

```bash
curl -X POST "https://i.weread.qq.com/api/agent/gateway" \
  -H "Authorization: Bearer $WEREAD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{...}'
```

### 1.1 整体统计（1 次调用）

```json
{"api_name": "/readdata/detail", "mode": "overall", "skill_version": "1.0.3"}
```

提取：
- `totalReadTime` → 总阅读时长（秒）
- `readDays` → 有效阅读天数
- `registTime` → 注册时间戳
- `preferTimeWord` → 偏好时段文案（如"偏好白天阅读"）
- `preferTime` → 24 小时分布数组（注意：从 6 点开始，不是 0 点）
- `authorCount` → 作者总数

### 1.2 逐年统计（每年 1 次调用）

从注册年份到当前年份，逐年调用：

```json
{"api_name": "/readdata/detail", "mode": "annually", "baseTime": <该年份内任意时间戳>, "skill_version": "1.0.3"}
```

每年提取：
- `totalReadTime` → 该年总时长（秒）
- `dailyReadTimes` → 每日阅读时长明细（键为日期时间戳，值为秒），**这是热力图的核心数据**
- `preferCategory` → 该年品类分布（每项含 `categoryTitle`、`readingTime`）
- `readDays` → 该年阅读天数

> 注：`dailyReadTimes` 不保证所有年份都返回，若某年没有则跳过。

### 1.3 书架数据（1 次调用）

```json
{"api_name": "/shelf/sync", "skill_version": "1.0.3"}
```

提取：
- `books[]`：`bookId`、`title`、`author`、`category`、`finishReading`、`secret`、`readUpdateTime`
- `albums[]`：专辑/有声书数组
- `mp`：文章收藏入口（非空则 +1）

### 1.4 笔记本数据（分页调用直到 hasMore=0）

```json
{"api_name": "/user/notebooks", "count": 100, "skill_version": "1.0.3"}
// 下一页：加 "lastSort": <上一页最后一条的 sort 值>
```

每本书提取：
- `bookId`、`book.title`、`book.author`
- `noteCount`（划线数）、`reviewCount`（想法/点评数）
- `readingProgress`（阅读进度 0-100）
- `markedStatus`（1=读完）
- `sort`（翻页游标）

### 1.5 划线文本（Top 15 本书，每本 1 次调用）

按 `noteCount + reviewCount` 降序排列，取前 15 本书（不含私密书），依次调用：

```json
{"api_name": "/book/bookmarklist", "bookId": "<bookId>", "skill_version": "1.0.3"}
```

提取每条划线的 `markText` 字段，合并为全量划线文本。用于 Step 2.7 词频统计。

---

## Step 2: 数据加工

将 Step 1 的原始 API 数据处理为报告所需的中间结构。

### 2.1 overview（总览统计）

```
totalReadTime_sec  = overall.totalReadTime
totalReadTime_hours = round(totalReadTime_sec / 3600, 1)
readDays           = overall.readDays
registDate         = timestamp_to_date(overall.registTime)  # 格式 YYYY-MM-DD
yearsReading       = 当前年份 - registDate 年份
preferTimeWord     = overall.preferTimeWord
authorCount        = overall.authorCount
totalNoteCount     = notebooks.totalNoteCount
```

### 2.2 shelf_summary（书架概览）

```
totalBooks    = books.length + albums.length + (mp 非空 ? 1 : 0)
secretCount   = books[secret=1].length + albums[secret=1].length + (mp 非空 ? 1 : 0)
finishedCount = books[finishReading=1].length
shadowBooks_count = books.length - finishedCount  # 未读完的书
```

### 2.3 heatmap（每日热力图）

合并所有年份的 `dailyReadTimes`，统一为：

```
{ "YYYY-MM-DD": seconds, ... }
```

日期时间戳转换：`date_str = datetime.fromtimestamp(ts).strftime('%Y-%m-%d')`

### 2.4 yearly（年度汇总）

```
yearly = [
  { "year": 2024, "totalReadTime_sec": ..., "totalReadTime_hours": ..., "readDays": ... },
  ...
]
```

### 2.5 monthly_categories（年度品类分布）

从每年的 `preferCategory` 数组构建：

```
category_by_year = {
  "2024": { "文学": 3600, "历史": 7200, ... },
  "2025": { ... },
  ...
}
```

`categoryTitle` 为品类名，`readingTime` 为秒。

### 2.6 quadrant_books（四象限）

从 notebooks 数据构建，只保留 `noteCount + reviewCount > 0` 的书：

```
quadrant_books = [
  {
    "title": "...",
    "author": "...",
    "progress": readingProgress,          # 0-100
    "notes": noteCount + reviewCount,
    "finished": markedStatus == 1,
    "engagement": (noteCount + reviewCount) / max(readingProgress, 1)  # 投入度
  },
  ...
]
```

按 `notes` 降序排列，取前 50 本用于散点图，标注前 7 本书名。

### 2.7 词频 + 语义分组（wordcloud）

**第一步：提取词频**

将 Step 1.5 收集的所有划线文本合并，让 LLM 分析：

> 「以下是一个用户在微信读书中的划线文本合集。请从中提取出现频率最高的 150 个有实际含义的词语（名词、动词、形容词为主，过滤"的/了/是/在"等虚词和无意义词），统计每个词的出现次数，输出 JSON 格式：`[{"word": "...", "count": N}, ...]`，按 count 降序排列。」

**第二步：语义分组**

将 top 150 词送给 LLM 做语义聚类：

> 「请将以下词语按语义归组为 5-8 个类别，每个类别给一个简洁的中文名称（2-6 字，如"社会·权力"、"人性·价值"），每个词只归属一个类别，输出 JSON：`[{"group": "...", "words": [{"word": "...", "count": N}, ...], "total": N}, ...]`，按 total 降序排列。」

**结果命名**：

```
wordcloud = {
  "groups": [...],      # 语义分组
  "top150": [...]       # 原始词频 top150
}
```

### 2.8 secret_books（私密书）

```
secret_books = books[secret=1] 的 title、author 列表
```

### 2.9 shadow_recent（阴影书库）

从 notebooks 中筛选 `markedStatus != 1`（未读完），按 `noteCount + reviewCount` 降序取前 20，作为"最接近读完的阴影"。

### 2.10 hours（24 小时分布）

从 `overall.preferTime` 获取，注意该数组从 6 点开始（索引 0 = 6:00，索引 1 = 7:00，以此类推，到 5:00 结束）。转换为标准 0-23 时数组后使用。

---

## Step 3: 文案生成

**先读 `WRITING_GUIDE.md`**，逐条遵守规则，然后为以下每个 Section 生成文案。

文案生成原则（必须满足）：
- 短句，不超过 25 字
- 反问多于判断
- 用画面说话，不用学术黑话
- 每段过"所以呢"测试
- Hero 只有一行金句，不解释报告
- 结尾召唤而非命令

每个 Section 的文案包括：
- **section-title**：4-8 字的章节标题
- **section-desc**：1-3 段正文（每段 2-4 句）
- **chart-note**：图表下方小字注释（说明图表怎么读，不进入正文）
- **insight**（可选）：深色 block 里的金句

生成完毕后，对照 `WRITING_GUIDE.md` 末尾的快速自检清单，逐项验证。

---

## Step 4: HTML 报告生成

**先读 `STYLE_GUIDE.md`**，遵守所有视觉和图表规范，然后生成完整 HTML。

### 技术约束

- 单文件 HTML，不依赖外部 JS 库（无 D3/ECharts）
- 所有图表用原生 SVG
- 数据全部内联到 `<script>` 标签（不 fetch 外部文件）
- `file://` 直接打开可用
- CSS 变量使用 STYLE_GUIDE 中定义的调色板
- 响应式：桌面宽度 ≤ 980px 居中，移动端单列

### 固定 8 Section 结构

#### Section 1: Hero

数据：`overview.totalReadTime_hours`

设计：
- 全屏深色或纸白背景
- 顶部大数字（阅读总小时数）+ 单位
- 下方 meta stats：注册年份、阅读天数、总书目数、总笔记数
- Hero 金句：1 行，遵循 WRITING_GUIDE Rule 6

示例金句参考（**不要原样复制，根据用户数据另写**）：
> 你读完了它们。现在，轮到它们来读你了。

#### Section 2: 阅读生命线

数据：`heatmap`（每日阅读时长）

图表：GitHub 风格热力图，按年分行，参考 STYLE_GUIDE Section 5.2

色阶（5 档）：
```
0s       → #F0EDE8（空白）
1-599s   → #E6DDD2（浅）
600-3599s → #D2BDA4
3600-7199s → #B9936D
≥7200s   → #5C341B（深）
```

文案重点：标注阅读量骤降/骤升的时间节点，用 WRITING_GUIDE Rule 5 翻译成体验画面。

#### Section 3: 品味演变

数据：`category_by_year`（年度品类分布）

图表：分组柱状图，X 轴为年份，每个年份内堆叠各品类。品类颜色全局固定，不随图变化。只标注 3-5 个关键节点。

文案重点：品类结构如何变化，哪年出现了转折？

#### Section 4: 内心议题

数据：`wordcloud.groups` + `wordcloud.top150`

设计（双层）：
- **第一层**：6-8 个语义组的卡片，显示组名 + 词频合计
- **第二层**（点击切换 or 直接展示）：选出最有张力的 2 个对比组，显示组内高频词的词频数字

文案重点：展示"你选择读的" vs "你的笔记透露的"之间的对比。

#### Section 5: 四象限

数据：`quadrant_books`（进度% × 笔记数）

图表：二维散点图，参考 STYLE_GUIDE Section 5.3
- X 轴：阅读进度（0-100%）
- Y 轴：笔记数（log 压缩）
- 颜色：读完（深茶色）/ 未读完（青石色）
- 标注前 7 本关键书名（人工 offset 避免重叠）
- 图例：读完 / 未读完 / 高投入未读完

文案重点：读完不代表在意，放下不代表无关。哪些书你放不下？

#### Section 6: 私密书架

数据：`secret_books`

若 `secretCount = 0`：跳过此 Section，或显示一句"你的书架是完全透明的" + 继续。

若有私密书：每本书一张卡片（书名 + 作者 + 一句反问）。不要解释"私密"的定义，直接呈现。

文案重点：这几本书，你为什么设成私密？

#### Section 7: 阴影书库

数据：`shadow_recent`（高笔记未读完书）+ `shelf_summary.shadowBooks_count`（总数）

设计：
- 顶部大数字：未读完总数（如 390）
- 密集书名墙（所有未读完书名，半透明）
- 中心叠加 highlight 文案
- 底部列出 `shadow_recent`：最接近读完的 10-15 本，每本显示进度%

文案重点：每本放下的书，都是曾经的一个"想成为"。

#### Section 8: Coda（结尾）

数据：`hours`（24 小时分布）+ 偏好作者（从 shelf 统计 ≥2 本的作者）

图表：
- 极坐标钟表图（radial bar），显示 24 小时阅读分布
- 作者列表：阅读本数 ≥2 的作者，显示本数

文案重点：回到 Hero 的大问题，用一个召唤式结尾关闭全篇。不给答案，给方向。

---

## Step 5: QA

### 语法检查

```bash
node - <<'NODE'
const fs = require('fs');
const html = fs.readFileSync('report.html','utf8');
const scripts = [...html.matchAll(/<script[^>]*>([\s\S]*?)<\/script>/gi)]
  .map(m => m[1]).join('\n');
new Function(scripts);
console.log('syntax ok');
NODE
```

### 溢出检查

用 Python + Playwright 截图，重点检查：
- 热力图是否有外层 `overflow-x: auto`
- 移动端（390px）是否有横向滚动

参考 `STYLE_GUIDE.md` Section 9 的完整 QA 脚本。

---

## Step 6: 输出

保存到当前工作目录（或用户指定位置）：

```
weread-report-<YYYYMMDD>.html
```

告知用户：
- 文件路径
- 用浏览器直接打开（`file://` 协议）
- 如果页面图表未渲染，检查浏览器控制台

---

## 附：数据量参考

| 指标 | 典型范围 | 说明 |
|------|---------|------|
| API 调用次数 | 25-40 次 | 随注册年数线性增长 |
| 书架书目 | 50-500+ 本 | |
| 有笔记书目 | 10-100 本 | |
| 划线采样书目 | Top 15 本 | 控制调用次数 |
| 报告生成耗时 | 3-8 分钟 | 含数据采集 + LLM 文案生成 |
