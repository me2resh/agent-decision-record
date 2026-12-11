<!-- Canonical source for the /decide process. skills/decide/SKILL.md mirrors the
     Trigger/Process/Rules sections below (Claude Code skills need self-contained
     instructions and cannot only refer to another file). Keep these sections the same in both files.
     tools/claude-code/README.md links here rather than keeping its own copy. -->

# /decide - Technical Decision Gate

This command makes the agent follow a structured decision process and creates an auditable Agent Decision Record (AgDR).

## Trigger

```
/decide "what you're deciding"
/decide which state management library to use
/decide how to implement caching
```

## Decision Gate Constraints

Before you create an AgDR, resolve these constraints:

- **Do not** document a decision before you understand the real problem
- **Do not** accept the first option. Compare at least 2 viable options. This rule applies to the full template and to the short template. When only one option is viable, still list at least one rejected option in the table. State in one line why that option is not viable.
- **Do not** list pros/cons that you have not verified. Base claims on evidence.
- **Do not** write "better" or "faster" without specific data. Use measurable criteria.
- **Do not** proceed until you name the tradeoff that you accept

## Process

### 1. Parse Decision Topic

Extract the decision topic from the input. If the topic is not clear, ask:
```
What technical decision do you need to make?
```

### 2. Gather Context

Identify decision-relevant context only:
- What problem are we solving?
- What constraints exist?
- What is already in the codebase?

### 3. List Options

Present 2-4 options in a table:

```markdown
| Option | Pros | Cons |
|--------|------|------|
| Option A | ... | ... |
| Option B | ... | ... |
```

### 4. Make Decision

State the chosen option with justification.

### 5. Generate AgDR

Create the file at `{project-root}/docs/agdr/AgDR-{NNNN}-{slug}.md`:

```markdown
---
id: AgDR-{NNNN}
timestamp: {ISO-8601: YYYY-MM-DDTHH:MM:SSZ}
agent: claude-code
model: {model-id from environment}
session: {session-id if available}
trigger: user-prompt
status: executed
---

# {short title}

> In the context of {context}, facing {concern}, I decided {decision} to achieve {goal}, accepting {tradeoff}.

## Context
{Decision-relevant context only - 2-4 bullets}

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| ... | ... | ... |

## Decision
Chosen: **{option}**, because {justification}.

## Consequences
- {consequence 1}
- {consequence 2}

## Artifacts
- {commit/PR links when available}
```

### 6. Validate the AgDR

Run the portable validator against the file you created. In a repository that
installs the package, use:

```bash
npx --no-install agdr-validate docs/agdr/AgDR-{NNNN}-{slug}.md
```

When you work in the AgDR repository itself, use the local CLI:

```bash
node packages/validator/cli.js docs/agdr/AgDR-{NNNN}-{slug}.md
```

If validation reports any issue, correct the record. Then run the command again.
Do not report the decision as complete until it returns exit code 0. The
repository-wide validator remains the CI check for duplicate IDs and all files:

```bash
node scripts/validate-agdr.js docs/agdr/AgDR-{NNNN}-{slug}.md
```

### 7. Get Next ID

```bash
# Find highest existing AgDR number
ls docs/agdr/AgDR-*.md 2>/dev/null | sort -V | tail -1 | grep -oP 'AgDR-\K\d+'
# Increment by 1, or start at 0001
```

### 8. Return Decision

Output the decision so work can continue:

```
Decision: {chosen option}

AgDR-{NNNN} created at docs/agdr/AgDR-{NNNN}-{slug}.md

Conformance: passed (`agdr-validate`)

Proceeding with: {brief action}
```

## Rules

1. **Always create an AgDR** - Record every decision.
2. **Keep the context minimal** - Include only what influenced the decision.
3. **Include the Y-statement** - Put a one-line summary at the top.
4. **Include the options table** - Compare at least 2 options.
5. **Include the justification** - The "because" clause is mandatory.
6. **Use a precise timestamp** - Use the full ISO-8601 format with the time.
7. **Make the slug from the title** - Use lowercase letters and hyphens, max 50 chars.

## When to Use

Use `/decide` when:
- Comparing libraries or frameworks
- Choosing between implementation approaches
- Making architectural choices
- Selecting patterns or conventions
- Any "should I use X or Y" question

## Examples

```
/decide which testing framework for the new service
/decide how to handle authentication tokens
/decide whether to use REST or GraphQL for the new API
/decide monorepo vs polyrepo for the microservices
```
