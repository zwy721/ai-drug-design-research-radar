# AI Drug Design Research Radar

Codex skill for tracking recent AI drug design and AI4Science papers, open-source projects, transferable AI methods, and publishable research ideas.

The radar searches beyond arXiv: bioRxiv, medRxiv, ChemRxiv, Research Square, OpenReview, major AI venues, GitHub/Hugging Face, and high-priority journals such as Nature Machine Intelligence, Nature Computational Science, Nature Communications, Nature Methods, Nature Biotechnology, Nature Medicine, Nature Chemical Biology, JCIM, Journal of Medicinal Chemistry, Chemical Science, Digital Discovery, Bioinformatics, NAR, Cell Press journals, PNAS, and PLOS Computational Biology.

By default, reports use a dual-track strategy:

- `Journal Track`: learn complete research craft from mature papers.
- `Preprint Track`: capture fast-moving frontier ideas.
- `Transfer Track`: borrow adjacent AI4Science methods and adapt them to drug discovery.

## Install

Install this skill into Codex from this repository path after the repository is published:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo zwy721/ai-drug-design-research-radar \
  --path skills/ai-drug-design-research-radar
```

Restart Codex after installation.

## Reuse Notes

The skill is portable. Other users mainly need to change the Obsidian paths in:

```text
skills/ai-drug-design-research-radar/references/obsidian-literature-notes.md
```

Replace:

```text
OBSIDIAN_DAILY_JOURNAL_ROOT=/Users/zhiwuyua/Documents/大四/obsidian/daily/journal
OPTIONAL_EXTERNAL_PROMPT=/Users/zhiwuyua/Documents/大四/obsidian/daily/未命名.md
```

with their own vault path. The built-in paper-note prompt lives inside the skill at:

```text
skills/ai-drug-design-research-radar/references/paper-note-prompt.md
```

For Claude or Claude Code, copy the same `SKILL.md` and `references/` content into the corresponding Claude project/instructions path and adapt the Obsidian journal path. The research workflow and prompt templates are plain Markdown, so they are not Codex-specific; only the Codex skill installation metadata is Codex-specific.

## Example Prompts

```text
Use ai-drug-design-research-radar to find recent protein design papers and open-source projects from the past month.
```

```text
Build a weekly AI drug design research radar. Focus on protein language models, molecular generation, and virtual screening.
```

```text
Search recent LLM, search, and agent papers and identify which ideas could transfer to AI4Science drug discovery.
```

```text
Based on the current AI drug design frontier, propose 5 high-impact publishable research ideas.
```

```text
From the Reading Queue, write Obsidian literature notes for items 1, 3, and 5 using the built-in paper-note prompt, and save them to today's journal.
```
