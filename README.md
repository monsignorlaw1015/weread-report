# 书读你

> 你以为你在读书。
> 其实，书一直在读你。

你花了多少小时读书不重要。
重要的是，你在哪些句子上停了下来——那才是真正的你。

这个 Skill 把你的微信读书数据变成一份**私人阅读自画像**。不是完读率，不是打卡记录——是藏在书架里的那个你。

![Hero 预览](preview-hero.png)

---

## 快速开始

**把这个 URL 发给你的 Agent（OpenClaw 或 Claude Code），说：**

```
帮我安装这个 skill：https://github.com/monsignorlaw1015/weread-report
```

Agent 会自动完成安装，然后引导你完成 API Key 配置。

安装完成后，说"生成阅读报告"或"书读你"即可开始。

---

## 它会生成什么

一份单页 HTML 报告，8 个章节，Guardian / Pudding.cool 风格：

| 章节 | 问的问题 |
|------|---------|
| 阅读轨迹 | 你的阅读习惯怎么随时间演变？ |
| 你的划线在说什么 | 书单是你的意志，划线是你的本能——它们一样吗？ |
| 阅读生命线 | 哪些时间段你在读书，哪些时间段你在逃避？ |
| 投入度矩阵 | 读完不代表在意，放下不代表无关 |
| 你和你的作者们 | 你反复回去的作者，和你一直读不完的作者 |
| 私密书架 | 那几本你不想让别人看到的书 |
| 阴影书库 | N 本未读完，是 N 种你考虑过的"可能的自己" |
| Coda | 你在找什么？ |

![划线议题](preview-themes.png)

![投入度矩阵](preview-quadrant.png)

---

## 前置条件：微信读书 API Key

**1. 安装微信读书 Skills**

打开 [https://weread.qq.com/r/weread-skills](https://weread.qq.com/r/weread-skills)，按页面说明完成安装，获取 API Key（格式：`wrk-xxxxxxxx`）。

**2. 设置环境变量**

```bash
export WEREAD_API_KEY=wrk-xxxxxxxx
```

建议永久写入，避免每次重设：

```bash
echo 'export WEREAD_API_KEY=wrk-xxxxxxxx' >> ~/.zshrc && source ~/.zshrc
```

---

## 手动安装（可选）

如果你的 Agent 无法自动克隆，手动操作：

```bash
git clone https://github.com/monsignorlaw1015/weread-report ~/.claude/skills/weread-report
```

Claude Code 用户把目录放入项目的 `.claude/skills/` 即可；OpenClaw / MyAgents 用户同理。

---

## 技术细节

- **数据来源**：微信读书官方 Skills API（需用户自行获取 API Key）
- **图表实现**：原生 SVG，无 D3 / ECharts 依赖
- **词频分析**：LLM 语义聚类（无需 Python / jieba）
- **单文件输出**：数据内联，`file://` 直接打开，无需服务器
- **响应式**：桌面 + 移动端均可阅读

---

## 文件说明

```
weread-report/
├── SKILL.md          # 主工作流（6 步 + 8 section 规范）
├── WRITING_GUIDE.md  # 文案规则（14 条 + 自检清单）
└── STYLE_GUIDE.md    # 视觉与图表技术规范
```

---

## License

MIT
