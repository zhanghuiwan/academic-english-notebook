# Academic English Notebook

面向计算机视觉与人工智能论文阅读的长期英语学习笔记。项目不采用固定课程或打卡计划，而是持续收集实际阅读中遇到的单词、固定搭配和英文长难句，并将它们整理成可检索、可复习的 Markdown 知识库。

## 项目目标

- 积累论文中真实遇到的学术词汇、词族和固定搭配。
- 保存英文原句，并分析主干、谓语、从句、修饰关系和意群。
- 每个自然日创建一份独立的 Markdown 学习记录。
- 通过 GitHub Pages 实时浏览词汇、句子分析和每日记录。
- 提供长难句分析提示词，便于在 ChatGPT 中重复使用。

## 目录结构

```text
.
├── README.md
├── AGENTS.md
├── vocabulary/
│   ├── README.md
│   └── entries.md
├── sentences/
│   ├── README.md
│   ├── index.md
│   └── analysis/
├── daily/YYYY/MM/YYYY-MM-DD.md
├── prompts/sentence-analysis.md
├── review/
│   ├── README.md
│   └── review-log.md
├── scripts/build-site.mjs
├── site/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── data/
└── .github/workflows/deploy-pages.yml
```

## 如何使用

### 日常记录

在日常对话中发送需要记录的单词、短语或句子，并说明（可选）论文名称、上下文或你自己的理解。维护者应：

1. 先解释和整理内容，不把用户原文擅自改写成另一句话。
2. 更新当天 `daily/YYYY/MM/YYYY-MM-DD.md`。
3. 将词汇同步到 `vocabulary/entries.md` 和 `site/data/vocabulary.json`。
4. 将长难句分析保存到 `sentences/analysis/`，并更新 `sentences/index.md` 与 `site/data/sentences.json`。
5. 检查重复项；已有词条优先补充新例句、语境和用法。
6. 提交后运行 `node scripts/build-site.mjs`，确保网页数据与 Markdown 记录同步。

### 本地预览

项目不依赖构建框架或 npm 包。需要安装 Node.js 18 或更新版本。

```bash
node scripts/build-site.mjs
cd site
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

### GitHub Pages 发布

仓库包含 `.github/workflows/deploy-pages.yml`。首次配置时：

1. 在 GitHub 仓库进入 **Settings → Pages**。
2. 在 **Build and deployment → Source** 中选择 **GitHub Actions**。
3. 向默认分支推送代码后，Actions 会自动构建并部署 `site/`。
4. 之后每次更新记录并推送到默认分支，网页会自动重新发布。

部署使用 GitHub Actions，不需要额外服务器。GitHub Pages 网站是公开可访问的；即使源仓库为私有，已发布的网站仍然可能对所有人开放。请勿在记录中放入密码、令牌或其他敏感信息。

## 数据约定

- Markdown 是人工阅读和维护的主要记录形式。
- `site/data/*.json` 是网页使用的数据索引，需要随词条更新。
- `daily/` 每个日期最多一份文件；同一天的新内容追加到当天文件，不重复建文件。
- 日期按记录发生时用户所在时区确定，文件名统一使用 `YYYY-MM-DD`。
- 句子分析保留英文原文，并明确区分语言问题与技术问题。

## 长难句分析提示词

完整提示词见 [`prompts/sentence-analysis.md`](prompts/sentence-analysis.md)，网页的「提示词」页面也可以直接复制。
