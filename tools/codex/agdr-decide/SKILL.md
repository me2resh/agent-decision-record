---
name: agdr-decide
description: Enforce the Agent Decision Record (AgDR) workflow in Codex. Use this skill when you make a non-trivial technical decision. Examples are a library, framework or tool choice, an implementation pattern, an architecture choice, or an explicit "X vs Y" comparison. First, analyze the options. Then document the decision in docs/agdr/AgDR-NNNN-slug.md. Then implement it.
---

# AgDR Decision Gate

Follow this process before implementation whenever the decision is non-trivial.

## Decision Gate Constraints

Before you create an AgDR, resolve these constraints:

- **Do not** document a decision before you understand the real problem
- **Do not** accept the first option. Compare at least 2 viable options. This rule applies to the full template and to the short template. When only one option is viable, still list at least one rejected option in the table. State in one line why that option is not viable.
- **Do not** list pros/cons that you have not verified. Base claims on evidence.
- **Do not** write "better" or "faster" without specific data. Use measurable criteria.
- **Do not** proceed until you name the tradeoff that you accept

## 1. Parse the Decision Topic

Extract the specific decision from the user request. Restate the decision clearly.
If the decision is ambiguous, ask one short question to clarify it.

## 2. Gather Decision Context

Collect only context that influences the decision:

- Problem to solve
- Constraints (performance, cost, timeline, team familiarity, platform)
- Relevant current codebase state

Keep context concise (2-5 bullets).

## 3. Compare Real Options

Compare 2-4 realistic options in a table:

| Option | Pros | Cons |
|--------|------|------|
| Option A | ... | ... |
| Option B | ... | ... |

Do not add options that you did not seriously consider.

## 4. Make the Decision

Choose one option. Justify the choice with a clear `because` clause.
Acknowledge at least one tradeoff.

## 5. Create the AgDR File

Create `docs/agdr/AgDR-{NNNN}-{slug}.md` with zero-padded IDs.

To find `{NNNN}`, scan the existing files:

```bash
mkdir -p docs/agdr
last="$(find docs/agdr -maxdepth 1 -name 'AgDR-*.md' 2>/dev/null | sed -E 's|.*AgDR-([0-9]+)-.*|\1|' | sort -n | tail -1)"
if [ -z "$last" ]; then
  next="0001"
else
  next="$(printf "%04d" "$((10#$last + 1))")"
fi
echo "$next"
```

Use this structure:

```markdown
---
id: AgDR-{NNNN}
timestamp: {YYYY-MM-DDTHH:MM:SSZ}
agent: codex
model: {model-id}
session: {session-id-if-available}
trigger: {user-prompt | hook | automation | self-initiated}
status: {proposed | executed | superseded}
---

# {Short descriptive title}

> In the context of {situation}, facing {concern}, I decided {decision} to achieve {goal}, accepting {tradeoff}.

## Context
- ...
- ...

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| ... | ... | ... |

## Decision
Chosen: **{option}**, because {justification}.

## Consequences
- ...
- ...
- ...

## Artifacts
- {PR/commit/issue links if available}
```

Make a lowercase, hyphenated slug from the title. Keep the slug short.

## 6. Continue Implementation

After writing the AgDR, continue with the chosen implementation path.

## Rules

1. Always document non-trivial technical decisions before implementation.
2. Require at least 2 real options.
3. Require the Y-statement.
4. Keep context minimal and decision-focused.
5. Skip the AgDR only for trivial choices or for choices that follow a strict existing project convention.
