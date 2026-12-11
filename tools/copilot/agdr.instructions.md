---
applyTo: "docs/agdr/**"
---

## Writing Agent Decision Records

When you create or edit AgDR files, follow this format strictly.

Use YAML frontmatter with these required fields: `id`, `timestamp` (ISO-8601), `agent` (copilot), `model`, `trigger` (user-prompt, hook, or automation), `status` (proposed, executed, superseded).

Start with a Y-statement as a blockquote: "In the context of [situation], facing [concern], I decided [decision] to achieve [goal], accepting [tradeoff]."

Include a Context section with 2-4 bullet points of decision-relevant context only.

Include an Options Considered table with at least 2 options, each with Pros and Cons columns.

Include a Decision section that starts with "Chosen: **{Option}**, because" and then gives a specific justification.

Include a Consequences section that lists what changes and which tradeoffs you accept.

Name the file `AgDR-{NNNN}-{slug}.md`, where NNNN is zero-padded and slug is lowercase and hyphenated (max 50 chars).

Template:

```markdown
---
id: AgDR-{NNNN}
timestamp: {YYYY-MM-DDTHH:MM:SSZ}
agent: copilot
model: {model-id}
trigger: user-prompt
status: executed
---

# {Short descriptive title}

> In the context of {situation}, facing {concern}, I decided {decision} to achieve {goal}, accepting {tradeoff}.

## Context
- {Decision-relevant context}

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| **Option A** | ... | ... |
| **Option B** | ... | ... |

## Decision
Chosen: **{Option}**, because {justification}.

## Consequences
- {Consequence 1}
- {Consequence 2}
```
