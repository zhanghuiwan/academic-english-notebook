本项目的维护规则：

1. 用户在对话中逐步发送的英文单词、固定搭配和论文句子，是唯一默认收录来源；不执行固定12周课程。
2. 每个自然日维护 `daily/YYYY/MM/YYYY-MM-DD.md`，同一天内容追加，不覆盖旧记录。
3. 词汇去重后同步更新 `vocabulary/entries.md`、`site/data/vocabulary.json` 和当日日志。保留词性、语境义、搭配、词族、原句、来源、首次记录日期。
4. 每个长难句单独保存到 `sentences/analysis/`，并更新 `sentences/index.md`、`site/data/sentences.json` 和当日日志。按提示词七步分析：主干、谓语、从句、修饰、意群、重点表达、准确理解；最后给结构相似的独立练习句。
5. 提示词原文位于 `prompts/sentence-analysis.md`，未经用户要求不得改写。
6. 复习状态只有在用户反馈后才能写入 `review/review-log.md`；网页本地抽查不算实际复习。
7. Markdown 是主记录；JSON 是网页数据。每次更新检查 JSON、页面脚本和索引。运行 `node scripts/build-site.mjs`。
8. 修改前先读取现有文件，避免覆盖；按日期归档、去重；不编造用户没有提供的词句或论文来源。
9. 公开 GitHub Pages 不得保存密码、令牌或其他敏感信息。
