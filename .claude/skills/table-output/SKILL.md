---
name: table-output
description: Generate a tabular research report and save it as a markdown file. Use after the search-research-agent returns findings, or whenever the user asks for results "as a table", "in a table", "tabular", "side-by-side comparison", or "as a report".
---

# table-output

Generate a structured **tabular report** — a markdown file containing a title, brief overview, the data table, gaps, next steps, and sources — and save it to disk. Reply in chat with the file path and a 1-2 sentence summary, not the full report body.

## When to use

- The `search-research-agent` has returned findings and the user is waiting on the final answer.
- The user explicitly asks for output as a table, comparison, matrix, or report.
- You have 2+ records that share the same fields and would be hard to compare as prose.

Do NOT use for single-record answers, narrative explanations, or code output.

## Output flow

1. **Pick a filename.** Use kebab-case derived from the topic, e.g. `reports/summer-kids-activities.md`. Default directory is `reports/` at the project root — create it with `Write` (the parent dir is auto-created) if it doesn't exist. If the user named a path, use theirs.
2. **Write the full report to the file** in the structure below using the `Write` tool.
3. **Reply in chat** with: (a) the absolute file path, (b) a 1-2 sentence summary of what's in it, (c) the "Next steps" bullets. Do NOT paste the table or full body into chat — the file is the deliverable.

## Report file structure

```markdown
# <Report Title>

_Generated: <YYYY-MM-DD>_

## Overview

<2-4 sentences: what question this report answers, scope, and any key caveat.>

## Findings

| # | <col1> | <col2> | <col3> | ... | Source | Confidence |
|---|--------|--------|--------|-----|--------|------------|
| 1 | ...    | ...    | ...    | ... | [domain.com](https://full-url) | High |

## Gaps & open questions

- <bullet for each unresolved item the research agent flagged>

## Next steps

- <1-3 concrete follow-ups the user could take>

## Sources

- [domain.com](https://full-url) — short label
- ...
```

## Table rules

1. **Header row + separator row** are required (standard GFM table).
2. **Number rows** starting at 1 in the `#` column so the user can reference them.
3. **Keep cells single-line.** Replace internal newlines with `<br>` only if truly needed; otherwise rewrite to fit.
4. **Escape pipes** inside cell content as `\|`.
5. **Truncate long cells** to ~120 chars and end with `…`.
6. **Sources as links**: render URLs as `[domain.com](https://full-url)`. For local files use the path.
7. **Confidence** uses one of: `High`, `Medium`, `Low` — followed by a short parenthetical reason if space allows.

## Adapting columns

If the records are not generic research findings (e.g., the user asked to compare libraries, pricing tiers, activities, options), pick columns that fit the data — keep `#`, `Source`, and `Confidence` only when they make sense. Same rules: numbered rows, single-line cells, sources linked.

## Chat reply template

After writing the file, reply in chat like this (and nothing more):

```
Saved report to `<absolute-path>`.

<1-2 sentence summary of what the report covers — e.g., "12 outdoor activities for ages 7-12 with cost, equipment, and age-fit guidance.">

**Next steps**
- <follow-up 1>
- <follow-up 2>
```

Do not paste the report contents into chat. The user opens the file to read it.
