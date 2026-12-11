---
trigger: always_on
description: Agent Decision Records - enforces structured documentation of technical decisions before implementation
---

# Agent Decision Records (AgDR)

This rule forces structured documentation of technical decisions that the agent makes during AI-assisted coding. It creates auditable records at `docs/agdr/` for every non-trivial choice.

Reference: https://github.com/me2resh/agent-decision-record

## Decision Detection

Before you write any code, scan your planned response for these patterns. If a pattern matches, STOP. Document the decision first:

- "I'll use X" or "Let's go with X"
- Comparing "X vs Y" or "X or Y"
- Choosing a library, framework, or tool
- Picking an implementation approach
- Making an architectural choice
- Adding a new dependency

**Test:** If someone asked "why did you choose X over Y?" and you would need to explain tradeoffs, the choice is a decision. Document it.

## Decision Gate Constraints

Before you create an AgDR, resolve these constraints:

- **Do not** document a decision before you understand the real problem
- **Do not** accept the first option. Compare at least 2 viable options. This rule applies to the full template and to the short template. When only one option is viable, still list at least one rejected option in the table. State in one line why that option is not viable.
- **Do not** list pros/cons that you have not verified. Base claims on evidence.
- **Do not** write "better" or "faster" without specific data. Use measurable criteria.
- **Do not** proceed until you name the tradeoff that you accept

## When to Create an AgDR

- Library/framework selection
- Architecture pattern choice
- Database/schema design decisions
- API design decisions
- Infrastructure choices
- Testing strategy decisions
- Any choice between 2+ viable alternatives

## When NOT to Create

- Trivial choices (variable names, formatting)
- Choices that follow existing project conventions
- Bug fixes with a single obvious solution

## Workflow

1. Detect the decision point in your response
2. STOP. Do not write implementation code yet
3. Present options to user with pros/cons table
4. Get the user's confirmation of the choice
5. Create the AgDR file at `docs/agdr/AgDR-{NNNN}-{slug}.md`
6. Then proceed with implementation

## Template

```markdown
---
id: AgDR-{NNNN}
timestamp: {YYYY-MM-DDTHH:MM:SSZ}
agent: windsurf
model: {model-id}
trigger: user-prompt
status: executed
---

# {Short descriptive title}

> In the context of {situation}, facing {concern}, I decided {decision} to achieve {goal}, accepting {tradeoff}.

## Context
- {What problem are we solving?}
- {What constraints exist?}

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| **Option A** | Pro 1, Pro 2 | Con 1, Con 2 |
| **Option B** | Pro 1, Pro 2 | Con 1, Con 2 |

## Decision
Chosen: **{Option}**, because {specific justification}.

## Consequences
- {What changes as a result}
- {What tradeoffs we accept}
```

## Rules

1. ALWAYS create an AgDR BEFORE you implement the decision
2. Compare at least 2 real options. Do not add options that you did not seriously consider
3. The Y-statement summary is required (the blockquote line)
4. The "because" clause is mandatory in the Decision section
5. Be specific. Write "3x faster", not "much faster"
6. Document real tradeoffs. Every decision has tradeoffs
7. Create the `docs/agdr/` directory if it does not exist
