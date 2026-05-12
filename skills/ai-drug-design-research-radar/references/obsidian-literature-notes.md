# Obsidian Literature Notes

Use this reference when the user wants to select papers from a Reading Queue, generate paper introductions, or save notes into Obsidian.

## User Configuration

The default paths below are the author's local setup. Other users should replace them with their own Obsidian vault paths before using journal-writing features.

```text
OBSIDIAN_DAILY_JOURNAL_ROOT=/Users/zhiwuyua/Documents/大四/obsidian/daily/journal
OPTIONAL_EXTERNAL_PROMPT=/Users/zhiwuyua/Documents/大四/obsidian/daily/未命名.md
```

If the user provides a different journal root or prompt path in the chat, use the chat-provided path for that run.

## Default Destination

Default daily journal root:

```text
/Users/zhiwuyua/Documents/大四/obsidian/daily/journal
```

Use the current local date unless the user specifies a date. The expected path is:

```text
/Users/zhiwuyua/Documents/大四/obsidian/daily/journal/{YYYY.M}/{YYYY.M.D}.md
```

Examples:

- 2026-05-12 -> `/Users/zhiwuyua/Documents/大四/obsidian/daily/journal/2026.5/2026.5.12.md`
- 2026-01-03 -> `/Users/zhiwuyua/Documents/大四/obsidian/daily/journal/2026.1/2026.1.3.md`

If the month directory or daily file does not exist, create it. If the file exists, append a new section rather than overwriting existing notes.

## Prompt Source

Built-in prompt file:

```text
references/paper-note-prompt.md
```

Read and follow this built-in prompt by default. It asks for:

- English title and Chinese title.
- A concise article summary written in the user's own words.
- Research purpose.
- Research background and problem statement.
- Method/algorithm and relation to prior methods.
- Evaluation setup, data/results of interest, and reusable or questionable aspects.
- Conclusions, separating strong conclusions from weak conclusions.

Optional external prompt file:

```text
/Users/zhiwuyua/Documents/大四/obsidian/daily/未命名.md
```

If the user uploads or points to another Markdown prompt file, read that file first and follow it instead of the built-in prompt. Treat the user-provided prompt as the highest-priority formatting instruction, while still preserving factual caution and source links.

If no prompt file is available, use the default note template below.

When the user mentions "the uploaded md prompt", first check any file explicitly attached or mentioned in the conversation, then the optional external prompt path above. If no external prompt file is available, use the built-in prompt.

## Workflow

1. Identify selected papers from the Reading Queue by number, title, URL, or user description.
2. Retrieve primary sources for each paper: paper page, PDF/abstract page, official project page, code repository, model card, and dataset page when available.
3. Extract only what can be verified from sources: title, authors if available, date, venue/source, task, method, benchmarks, code/data status, and key claims.
4. Generate notes in Chinese by default. Keep paper titles, model names, dataset names, benchmark names, and repository names unchanged.
5. Separate verified facts from inference. Mark inference with phrases such as "我的判断", "可能的启发", or "可延展方向".
6. Append notes to the daily journal under a stable heading. Do not overwrite existing user notes.
7. After writing, report the exact file path and list the papers added.

## Default Journal Section

Append paper notes under this section:

```markdown

## AI4Science 文献阅读

```

If the section already exists on the same day, append new papers under it.

Use stable heading levels so Obsidian outlines remain nested correctly:

- Daily literature section: `## AI4Science 文献阅读`
- Reading queue summary: `### 今日阅读队列`
- Each paper title: `### {Paper Title}`
- Each section inside a paper note: `#### 文章摘要`, `#### 研究目的`, `#### 研究背景以及问题陈述`, `#### 方法`, `#### 评价`, `#### 结论`

Do not use `##` headings inside an individual paper note because that breaks the nesting under the paper title.

## Default Paper Note Template

```markdown
### {Paper Title}

- 链接：{paper_url}
- 代码/项目：{code_url_or_not_found}
- 时间/来源：{date_or_source}
- 方向：{protein design / molecule generation / virtual screening / agent / other}

#### 文章摘要
{用一段完整文字说明这篇工作解决什么问题、核心方法是什么、为什么值得读。}

#### 研究目的
{说明作者的研究目标。}

#### 研究背景以及问题陈述
{说明它针对的科学问题或方法问题。}

#### 方法
{说明作者解决问题的方法/算法、是否基于前人方法、基于了哪些方法。}

#### 评价
{说明实验 setup、数据/基准、指标、关键结果，以及可以借鉴或需要质疑的地方。}

#### 结论
{说明作者结论，并区分 strong conclusions 和 weak conclusions。}
```

## Multi-Paper Selection Output

When several papers are selected, create one subsection per paper. Before the paper notes, optionally add:

```markdown
### 今日阅读队列

- {Paper 1}: {why selected}
- {Paper 2}: {why selected}
```

## Safety and Quality Checks

- Do not claim therapeutic efficacy unless the source provides experimental evidence.
- Do not present docking score gains as biological validation.
- Flag code/data/model availability as "未验证" when not confirmed.
- If a paper is not accessible, write a short placeholder note with source link and what still needs to be checked.
- Preserve existing Obsidian content exactly; append only.
