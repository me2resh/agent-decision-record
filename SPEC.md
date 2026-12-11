# AgDR Specification

This is the **single normative reference** for the Agent Decision Record (AgDR) format. `README.md`, `agdr-template.md`, and every integration under `tools/` refer to this file for the rules and do not repeat them. For the template to copy, see [agdr-template.md](agdr-template.md). For real examples, see [examples/](examples/).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** in this document follow their [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) meaning.

This spec is machine-checkable: [`schema/agdr.schema.json`](schema/agdr.schema.json) encodes the frontmatter rules below. [`scripts/validate-agdr.js`](scripts/validate-agdr.js) enforces the frontmatter schema. It also enforces the body-structure rules that a JSON Schema cannot express: the Y-statement shape, the required headings, filename and id consistency, and id uniqueness across files. CI runs the same validator on every PR — see [.github/workflows/validate-agdr.yml](.github/workflows/validate-agdr.yml).

## 1. File location and naming

- An AgDR MUST be stored per-project at `docs/agdr/AgDR-{NNNN}-{slug}.md` (not in a central location, so that each decision stays with the code that it affects).
- `{NNNN}` MUST be a zero-padded, monotonically increasing integer, unique within the project (`0001`, `0002`, …).
- `{slug}` MUST be a lowercase, hyphenated summary, 50 characters or fewer.
- The `id` frontmatter field MUST match the file's `AgDR-{NNNN}` prefix.

Examples: `AgDR-0001-use-vitest-for-testing.md`, `AgDR-0015-postgres-over-mysql.md`.

## 2. Frontmatter fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `id` | MUST | `AgDR-NNNN` | Matches the filename (§1). |
| `timestamp` | MUST | ISO-8601 with time and timezone | e.g. `2026-01-30T18:45:00Z`. |
| `agent` | MUST | string | The AI agent that made the decision, e.g. `claude-code`, `codex`, `copilot`, `cursor`, `windsurf`. Not restricted to a fixed list — name the tool you used. |
| `model` | MUST | string | The specific model used, e.g. `claude-opus-4-5-20251101`, `gpt-4-turbo`. Record the model that was actually in use at decision time. Do not leave a placeholder in a real, committed AgDR. |
| `session` | SHOULD | string | Session identifier, when your tool exposes one. It improves traceability. |
| `trigger` | MUST | enum | One of: `user-prompt`, `hook`, `automation`, `self-initiated` (see §3). |
| `status` | MUST | enum | One of: `proposed`, `executed`, `superseded`, `deprecated` (see §4). |
| `supersedes` | MAY | `AgDR-NNNN` | ID of the AgDR this one replaces, when `status: superseded` applies to the *other* record. |
| `approver_type` | MAY | enum | The kind of party that approved the decision. One of: `human`, `agent`, `app`. |
| `rules_version` | MAY | string | The commit SHA or content hash of the approval policy or rules in force when the decision was approved. |

### 3. `trigger` values

| Trigger | When used |
|---------|-----------|
| `user-prompt` | The user explicitly asked the agent to make a decision. |
| `hook` | A pre-commit or CI hook detected a decision pattern. |
| `automation` | An automated pipeline triggered the decision. |
| `self-initiated` | The agent proactively documented a decision while coding, unprompted. |

### 4. `status` values

| Status | Meaning |
|--------|---------|
| `proposed` | Decision documented but not yet implemented. |
| `executed` | Decision made and implemented. |
| `superseded` | Replaced by a newer AgDR (link it via `supersedes` on the newer record). |
| `deprecated` | No longer valid, and not replaced by anything. |

## 5. Body structure

An AgDR body MUST contain:

1. **A title** (`# {Short descriptive title}`) — the first line after frontmatter.
2. **A Y-statement** — a single blockquote line immediately under the title, in the exact shape:

   > In the context of **{situation}**, facing **{concern}**, I decided **{decision}** to achieve **{goal}**, accepting **{tradeoff}**.

   Every clause MUST contain something specific. "I decided to use a better library to achieve better performance, accepting some tradeoffs" is not a Y-statement. It has the form of a sentence, but each clause is a placeholder. See §6 for a good example and a bad example.
3. **`## Options Considered`** — a table of at least 2 real options with pros and cons. Do not add options that you did not seriously consider.
4. **`## Decision`** — the chosen option, with a `because …` justification that gives specific reasons (benchmarks, docs, team experience — not "it's better").

An AgDR SHOULD also contain, when there is relevant content for them:

- **`## Context`** — 2-4 bullets of decision-relevant context only (the problem, the constraints, the current state). Omit anything that does not inform the choice.
- **`## Consequences`** — the positive outcomes AND at least one real tradeoff. Every decision has tradeoffs. Name the tradeoffs of this decision.
- **`## Artifacts`** — links to the PR, commit, or related AgDRs.

Use the [full template](agdr-template.md) when the Context, Consequences, and Artifacts sections have relevant content. Use the [short template](agdr-template.md#short-template) when they do not. For guidance on when to use the short template, see agdr-template.md.

## 6. The Y-statement, good vs. too vague

**Good** — every clause is concrete and falsifiable:

> In the context of a React Native app, facing slow list rendering with 1000+ items, I decided to use FlashList to achieve 60fps scrolling, accepting the learning curve of a new API.

**Too vague** — it has the grammar of a Y-statement, but every clause is only a placeholder:

> In the context of our app, facing performance issues, I decided to use a better library to achieve better performance, accepting some tradeoffs.

## 7. When to create an AgDR

Create one when the agent:

| Situation | Example |
|---------|---------|
| Compares options | "Should we use X or Y?" |
| Chooses a library | Adding a new dependency |
| Selects a pattern | "Let's use the repository pattern" |
| Makes an architecture choice | "I'll structure this as microservices" |
| Picks a convention | "We'll use kebab-case for file names" |

Do not create an AgDR for:

- A trivial choice (variable names, formatting).
- A choice that follows an existing project convention.
- A bug fix with an obvious, undebatable solution.

## 8. Non-normative guidance

The following are style advice, not requirements the validator enforces:

- Be specific: write "3x faster", not "much faster".
- Justify with evidence (benchmarks, docs, team experience) over assertion.
- Keep the AgDR short. If the AgDR is very long, the decision that it documents might be too big for one record.
- Link artifacts — connect the record to the PR, commit, or issue that implemented the decision.

## Change history

Substantive changes to this spec (new required fields, new enum values, stricter body requirements) break existing validators. These changes MUST be logged in [CHANGELOG.md](CHANGELOG.md).

<a id="9-json-serialisation"></a>
## 9. JSON serialization

JSON is an additional serialization of the AgDR information model. Markdown remains
the repository-native representation. An implementation MAY support Markdown, JSON,
or both. The two representations MUST preserve the same decision semantics.

### 9.1 Format identity

- The JSON media type is `application/vnd.agdr+json`.
- A JSON file SHOULD use the `.agdr.json` suffix when the surrounding tool does not
  already provide a format-specific name. The examples use `AgDR-NNNN-slug.json`.
- `mediaType` MUST be `application/vnd.agdr+json`.
- `specVersion` identifies the AgDR information model version. It is separate from
  the media type and MUST NOT be used to select a different decision model.
- The normative JSON Schema is [`schema/agdr-json.schema.json`](schema/agdr-json.schema.json).

### 9.2 Field mapping

| Markdown source | JSON field | Mapping rule |
|---|---|---|
| Frontmatter `id`, `timestamp`, `agent`, `model`, `session`, `trigger`, `status`, `supersedes`, `approver_type`, `rules_version` | Same field name | Copy the scalar value without changing its meaning. |
| First level-one heading | `title` | Copy the heading text without the `#` marker. |
| Y-statement blockquote | `yStatement` | Copy the statement text without the `>` marker or presentation emphasis. |
| `## Context` bullet list | `context` | Preserve bullet order as an array of strings. |
| `## Options Considered` table | `optionsConsidered` | Each row becomes an object with `name`, `pros`, and `cons` arrays. Preserve row order. |
| `## Decision` | `decision` | Copy the decision and justification as one string. |
| `## Consequences` bullet list | `consequences` | Preserve bullet order as an array of strings. |
| `## Artifacts` bullet list | `artifacts` | Preserve each link or reference as a string. |
| No Markdown equivalent | `related`, `extensions` | Use only for machine relationships or namespaced consumer data. They MUST NOT change the decision meaning. |

The mapping is structural. Markdown emphasis, table formatting, and list markers are
presentation syntax and are removed during conversion. The text, order, identity,
alternatives, chosen option, and decision rationale remain significant.

### 9.3 Conversion and round-trip behavior

Markdown → JSON conversion MUST:

1. Parse and validate the Markdown frontmatter and required body sections.
2. Map fields using the table in §9.2.
3. Set `mediaType` to `application/vnd.agdr+json` and set `specVersion` to the
   supported model version.
4. Preserve unknown Markdown content in an extension or report it as non-round-trippable.

JSON → Markdown conversion MUST:

1. Validate the JSON against the JSON Schema.
2. Write the identity fields as YAML frontmatter.
3. Render `title`, `yStatement`, `context`, `optionsConsidered`, `decision`,
   `consequences`, and `artifacts` using the Markdown structure in §5.
4. Preserve `related` and `extensions` in an explicitly named extension section, or
   report them as non-round-trippable.

A round trip is **information-preserving** when the mapped fields compare equal after
  removing Markdown presentation syntax. It is not byte-for-byte: heading markers,
  table pipes, list markers, and emphasis may change. Markdown comments, custom body
  sections, table cell formatting, and extension fields without a defined target are
  not guaranteed to round-trip. A converter MUST report those losses instead of
  silently discarding them.

The shared pair [`examples/AgDR-0001-auth-provider-choice.md`](examples/AgDR-0001-auth-provider-choice.md)
and [`examples/json/AgDR-0001-auth-provider-choice.json`](examples/json/AgDR-0001-auth-provider-choice.json)
is checked by `npm run validate:equivalence`. Every JSON example is checked by
`npm run validate:json` in CI.
