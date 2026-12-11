## Agent Decision Records (AgDR)

Before you make any technical decision, document it as an Agent Decision Record.

Technical decisions include the choice of a library, a schema design, an architecture pattern, an auth approach, a new dependency, or an implementation strategy.

When you detect a decision point, STOP before you implement the decision. Compare at least 2 real options with pros and cons. Create the AgDR file at `docs/agdr/AgDR-{NNNN}-{slug}.md` before you write implementation code.

Every AgDR must include a Y-statement summary: "In the context of [situation], facing [concern], I decided [decision] to achieve [goal], accepting [tradeoff]."

### Decision Gate Constraints

Before you create an AgDR, resolve these constraints:

- **Do not** document a decision before you understand the real problem
- **Do not** accept the first option. Compare at least 2 viable options. This rule applies to the full template and to the short template. When only one option is viable, still list at least one rejected option in the table. State in one line why that option is not viable.
- **Do not** list pros/cons that you have not verified. Base claims on evidence.
- **Do not** write "better" or "faster" without specific data. Use measurable criteria.
- **Do not** proceed until you name the tradeoff that you accept

Do not create AgDRs for trivial choices, such as variable names or formatting, or for choices that follow existing project conventions.

Reference: https://github.com/me2resh/agent-decision-record
