# writing-pipeline-zh

中文写作流水线 — Claude Code Skills

将素材（视频字幕、技术文档、研究报告等）转化为高质量中文文章的四阶段写作流水线。

**语言：中文** | Language: Chinese

## 安装

```bash
npx @anthropic-ai/skills install anc/writing-pipeline-zh
```

## 包含的 Skills

### 核心流水线

| Skill | 说明 |
|-------|------|
| `writing-pipeline` | 编排器。定义四阶段流程和体裁维度框架 |
| `wp-topic-select` | 阶段一：选题。五方向发散 + 对抗分析 |
| `wp-outline-build` | 阶段二：大纲。读者画像、逻辑线、追问链、对抗检验 |
| `wp-write` | 阶段三：写作。七维度定位 + 五关键动作翻译 |
| `wp-polish` | 阶段四：润色。分层制动（surface → text-based）+ 全局目标锁定 |

### 风格 Skills

| Skill | 说明 |
|-------|------|
| `wp-style-blog` | 博客风格。按体裁维度定义操作规则 |
| `wp-style-report` | 分析报告风格。按体裁维度定义操作规则 |

## 工作流程

```
素材 → [选题] → topic-selection.md → [大纲] → outline.md → [写作] → draft.md → [润色] → article.md
```

## 体裁维度框架

基于以下学术理论构建：

- **Swales Genre Theory** — 交际目的、语步结构
- **Halliday SFL Register Theory** — 语场 (Field)、语旨 (Tenor)、语式 (Mode)
- **Martin Appraisal Theory** — 评价姿态
- **Biber Multi-Dimensional Analysis** — 信息密度

核心 skill 定义维度和默认值，风格 skill 提供该体裁在每个维度上的具体取值和操作规则。

## 使用方式

直接告诉 Claude 你想写什么：

```
把这篇视频字幕写成一篇博客文章：/path/to/subtitle.md
```

```
基于这两份技术文档写一篇分析报告：/path/to/doc1.md 和 /path/to/doc2.md
```

## 许可证

MIT
