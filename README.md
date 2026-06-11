# ResearchBot

ResearchBot — an AI-powered research assistant built on Claude Code.

## How it works

A research request flows through two components:

1. **`search-research-agent`** (subagent) — takes a question, searches the web and local sources, cross-checks claims, and returns structured findings.
2. **`table-output`** (skill) — formats those findings as a clean markdown table with sources, confidence, and follow-up suggestions.

## Files

- `.claude/agents/search-research-agent.md` — agent definition + system prompt
- `.claude/skills/table-output/SKILL.md` — output-formatting skill

## Usage

Inside Claude Code in this repo, just ask a research question:

> Research the top three open-source vector databases for RAG and show the results as a table.

Claude will dispatch the `search-research-agent`, then invoke the `table-output` skill to render the answer.

You can also invoke the skill directly with `/table-output` once findings are available.
