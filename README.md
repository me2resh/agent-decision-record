# Agent Decision Records (AgDR)

[![Stars](https://img.shields.io/github/stars/me2resh/agent-decision-record?style=flat&logo=github&label=Stars)](https://github.com/me2resh/agent-decision-record)
[![Forks](https://img.shields.io/github/forks/me2resh/agent-decision-record?style=flat&logo=github&label=Forks)](https://github.com/me2resh/agent-decision-record)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](LICENSE)
[![Validate AgDRs](https://github.com/me2resh/agent-decision-record/actions/workflows/validate-agdr.yml/badge.svg)](https://github.com/me2resh/agent-decision-record/actions/workflows/validate-agdr.yml)
[![Link Check](https://github.com/me2resh/agent-decision-record/actions/workflows/link-check.yml/badge.svg)](https://github.com/me2resh/agent-decision-record/actions/workflows/link-check.yml)
[![Changelog Lockstep](https://github.com/me2resh/agent-decision-record/actions/workflows/changelog-lockstep.yml/badge.svg)](https://github.com/me2resh/agent-decision-record/actions/workflows/changelog-lockstep.yml)
[![SkillShield](https://skillshield.io/api/v1/badge/1daff16083a7aeed.svg)](https://skillshield.io/report/1daff16083a7aeed)

**An AI agent can choose a library, a data model, and an architecture in seconds. Where is the record of *why* it made each choice?**

AI coding agents (Claude Code, Codex, Copilot, Cursor, Windsurf) now make consequential technical decisions very quickly: libraries, patterns, migrations, whole architectures. You skim the diff, approve the PR, and it ships. Six weeks later, a test fails, a cost increases suddenly, or a new hire asks *"why is it built this way?"* Nobody, human or agent, can reconstruct the reasoning. The context was lost when that session ended.

**An Agent Decision Record (AgDR) is that missing record.** It is a small, structured Markdown file that records the context, the options considered, the decision, and the accepted tradeoff. The agent writes it *at the moment it makes the decision*, and the file is committed with the code that it governs. It is similar to an [Architecture Decision Record](https://github.com/joelparkerhenderson/architecture-decision-record), but the agent writes it in real time, and the record carries the metadata (model, trigger, timestamp) that an audit actually needs.

It is an open standard: a Markdown representation, a JSON serialization, schemas for both, and validators that CI runs on every PR. Add it to any repo and use it with any agent. [No framework is required](#adopt-in-5-minutes). This README is an overview. **[SPEC.md](SPEC.md)** is the normative reference for every field, enum, representation, and body rule.

## What an AgDR looks like

This is a real AgDR that is valid against the spec. You can read it in about ten seconds:

```markdown
---
id: AgDR-0001
timestamp: 2026-01-30T18:45:00Z
agent: claude-code
model: claude-opus-4-5-20251101
trigger: user-prompt
status: executed
---

# Use Vitest for unit testing

> In the context of a new TypeScript + Vite monorepo, facing the need for fast feedback loops, I decided to use Vitest to achieve near-instant test runs, accepting that it is newer than Jest with a smaller plugin ecosystem.

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| Jest   | Industry standard, huge ecosystem | Slower, awkward ESM config |
| Vitest | Native Vite support, fast, Jest-compatible API | Newer, smaller ecosystem |

## Decision
Chosen: **Vitest**, because it runs on our existing Vite pipeline and executes
tests 3–5× faster while keeping a Jest-compatible API the team already knows.

## Consequences
- Test suite runs 3–5× faster than the Jest equivalent
- Team reuses Jest knowledge (compatible API)
- May need workarounds for a few Jest-only plugins
```

That is the complete structure: frontmatter that you can lint, a one-line [Y-statement](SPEC.md#6-the-y-statement-good-vs-too-vague), the alternatives that the agent actually considered, and a clear statement of the accepted tradeoff. See more in [examples/](examples/).

## Why it matters now

Agents write code faster than any team can record its own reasoning. Without a record that the agent writes at the same time as the code, the decisions still occur, but nobody can see them:

- **Decisions are invisible** — no record of why the agent chose React over Vue
- **Context is lost** — the next session starts fresh, with no memory of the last call
- **Teams cannot audit** — PR review sees *what* changed, never *why* it was chosen
- **Knowledge does not transfer** — new engineers cannot reconstruct AI-made decisions

With AgDR, the agent records each decision in a structured, human-readable file that is stored with the code. The file keeps the reasoning after the agent session ends.

## Key Differences from ADR

| Aspect | ADR | AgDR |
|--------|-----|------|
| **Author** | Human architect | AI agent |
| **Trigger** | Design meetings, RFCs | Detected decision patterns during coding |
| **Timing** | Before/after implementation | Real-time, as decisions are made |
| **Metadata** | Optional | Required (model, session, timestamp) |
| **Enforcement** | Manual process | Automated via hooks, skills, or prompts |
| **Location** | `docs/adr/` | `docs/agdr/` (per-project) |

<a id="adopt-in-5-minutes"></a>

## Adopt in 5 minutes

AgDR is a plain standard, not a product. **You do not need ApexYard or any framework to use it.** The fastest method is to use the agent that you already run. The most portable method is to copy the template and the validator.

**The zero-dependency method:** copy these three files into your repo:

1. **The template** — [`agdr-template.md`](agdr-template.md) (or [the short one](agdr-template-short.md)); agents write files to `docs/agdr/AgDR-NNNN-*.md`.
2. **The schema** — [`schema/agdr.schema.json`](schema/agdr.schema.json), so frontmatter is machine-checkable.
3. **The check** — vendor [`scripts/validate-agdr.js`](scripts/validate-agdr.js) (or the [`validate-agdr.yml`](.github/workflows/validate-agdr.yml) workflow) so CI rejects malformed records.

**Pin a version.** Those three files are a snapshot of a versioned standard. Take them from a tagged [release](https://github.com/me2resh/agent-decision-record/releases), not from `main`. If you take them from `main`, nothing records *which* version you adopted. The next person who re-vendors the files can then get a different version without notice:

```bash
git clone --branch v1.2.0 --depth 1 https://github.com/me2resh/agent-decision-record.git
```

Also cite that tag when you record your adoption of AgDR in an AgDR of your own. [CHANGELOG.md](CHANGELOG.md) lists what changed between versions.

Or add it directly to your agent:

### Install as Claude Code Plugin

```bash
/plugin marketplace add me2resh/agent-decision-record
/plugin install agent-decision-record@agent-decision-record
```

Then use:

```bash
/agent-decision-record:decide which testing framework to use
```

### Using Claude Code (manual)

Copy [commands/decide.md](commands/decide.md) to your project's `.claude/commands/decide.md`:

```bash
/decide which testing framework to use
```

### Using Codex

```text
$agdr-decide which testing framework to use
```

### Using System Prompts (any AI)

Add this text to the context of your AI assistant:

```
Before making any technical decision (choosing libraries, patterns, or architecture),
create an AgDR document following the template at:
https://github.com/me2resh/agent-decision-record
```

With each method, the agent produces an AgDR with the same structure as the one in [What an AgDR looks like](#what-an-agdr-looks-like). The AgDR is committed to `docs/agdr/` with the code that it governs.

### Confirm it

Do not assume that the output is well-formed. Check it. Clone this repo, or vendor `schema/` and `scripts/validate-agdr.js` into your repo. Then run the same validator that CI runs on every PR in this repo:

```bash
git clone https://github.com/me2resh/agent-decision-record.git && cd agent-decision-record
npm install
node scripts/validate-agdr.js /path/to/your-project/docs/agdr/AgDR-0001-*.md
```

A passing run confirms that your first AgDR has valid frontmatter, a real Y-statement, and the required sections. CI checks the `examples/` in this repo against the same requirements.

## AgDR Template

See [agdr-template.md](agdr-template.md) for the full and short templates. [SPEC.md](SPEC.md) is the single normative reference for every required field, enum value, and body-structure rule.

### Required Fields (summary)

| Field | Description | Example |
|-------|-------------|---------|
| `id` | Unique identifier | `AgDR-0001` |
| `timestamp` | ISO-8601 with time | `2026-01-30T18:45:00Z` |
| `agent` | Agent that made the decision | `claude-code`, `codex`, `copilot`, `cursor` |
| `model` | Model identifier | `{model-id}` (the model actually in use, e.g. `claude-opus-4-5`) |
| `trigger` | What initiated the decision | `user-prompt`, `hook`, `automation` |
| `status` | Decision status | `proposed`, `executed`, `superseded` |

Full field reference (including optional `session`/`supersedes`/`approver_type`/`rules_version` and the enum definitions): [SPEC.md §2](SPEC.md#2-frontmatter-fields).

### The Y-Statement

Every AgDR must include a one-line summary following the Y-statement format:

> In the context of **[situation]**, facing **[concern]**, I decided **[decision]** to achieve **[goal]**, accepting **[tradeoff]**.

Good vs. too-vague examples: [SPEC.md §6](SPEC.md#6-the-y-statement-good-vs-too-vague).

## Directory Structure

AgDRs are stored **per-project**, not centralized:

```
your-project/
├── docs/
│   └── agdr/
│       ├── AgDR-0001-use-vitest-for-testing.md
│       ├── AgDR-0002-jwt-for-authentication.md
│       └── README.md  # Index of decisions
├── src/
└── ...
```

**Why per-project?**
- Decisions stay with the code that they affect
- Each project has its own ID sequence
- PRs can reference AgDRs in the same repo
- The history is kept if the project is forked

## Validation & CI

A standard that asks agents for "rigor and traceability" should be able to check its own content. This repo runs three checks on every PR (see [.github/workflows/](.github/workflows/)):

| Workflow | Checks | Blocking? |
|----------|--------|-----------|
| [`validate-agdr.yml`](.github/workflows/validate-agdr.yml) | Every Markdown and JSON example against [`schema/agdr.schema.json`](schema/agdr.schema.json) and [`schema/agdr-json.schema.json`](schema/agdr-json.schema.json), plus the shared Markdown/JSON equivalence pair. | Yes |
| [`link-check.yml`](.github/workflows/link-check.yml) | Every markdown link in the repo resolves ([lychee](https://github.com/lycheeverse/lychee)). | Yes |
| [`changelog-lockstep.yml`](.github/workflows/changelog-lockstep.yml) | If `.claude-plugin/plugin.json`'s version changes, [`CHANGELOG.md`](CHANGELOG.md) must gain a matching `## [x.y.z]` entry in the same PR. Runs [`scripts/check-changelog-lockstep.js`](scripts/check-changelog-lockstep.js). | Yes |

Run any of them locally before opening a PR:

```bash
npm install
npm run validate              # validate-agdr.js against examples/
npm run validate:changelog    # check-changelog-lockstep.js against origin/main
```

## Tools & Integrations

| Tool | Format | Location |
|------|--------|----------|
| **Claude Code** | `/decide` skill | [tools/claude-code/](tools/claude-code/) |
| **Codex** | `SKILL.md` skill folder | [tools/codex/](tools/codex/) |
| **Cursor** | `.cursor/rules/agdr.mdc` | [tools/cursor/](tools/cursor/) |
| **GitHub Copilot** | `.github/copilot-instructions.md` + `.instructions.md` | [tools/copilot/](tools/copilot/) |
| **Windsurf** | `.windsurf/rules/agdr.md` | [tools/windsurf/](tools/windsurf/) |
| **Any AI** | System prompt | [tools/system-prompts/](tools/system-prompts/) |
| **Git** | Pre-commit hook | [tools/git-hooks/](tools/git-hooks/) |
| **Review** | Checklist | [agdr-review.md](agdr-review.md) |

### Claude Code

Install as a plugin for the namespaced `/agent-decision-record:decide` command, or copy [commands/decide.md](commands/decide.md) to your project's `.claude/commands/` for the shorter `/decide` name. See [Adopt in 5 minutes](#adopt-in-5-minutes) for details.

### Codex

Codex skill folder for AgDR decision gating and file generation: [tools/codex/](tools/codex/)

### Cursor

The [tools/cursor/](tools/cursor/) folder has an MDC rule with `alwaysApply: true` for the current Cursor `.cursor/rules/` format. It also includes a legacy `.cursorrules` file for backward compatibility: [tools/cursor/](tools/cursor/)

### GitHub Copilot

Repository-wide instructions (`.github/copilot-instructions.md`) plus path-specific instructions for AgDR files (`.github/instructions/agdr.instructions.md`): [tools/copilot/](tools/copilot/)

### Windsurf

Cascade rule with `trigger: always_on` for Windsurf's `.windsurf/rules/` format: [tools/windsurf/](tools/windsurf/)

### System Prompts

Generic prompts for any AI assistant: [tools/system-prompts/](tools/system-prompts/)

### Git Hooks

Pre-commit hooks to enforce AgDR creation: [tools/git-hooks/](tools/git-hooks/)

## Examples

Real-world AgDRs from production projects (anonymized):

| Example | Domain | Key Decision |
|---------|--------|-------------|
| [Auth Provider Choice](examples/AgDR-0001-auth-provider-choice.md) | Auth / Serverless | Cognito vs Auth0 vs Firebase vs Custom |
| [DynamoDB Key Design](examples/AgDR-0002-dynamo-partition-key-design.md) | Database | Workspace-partitioned vs entity-first keys |
| [Data Migration Strategy](examples/AgDR-0003-data-migration-strategy.md) | Migration | Copy-on-login vs script vs lazy dual-read |
| [MVVM Architecture](examples/AgDR-0004-mvvm-clean-architecture.md) | Mobile | MVVM vs MVI vs MVP for Android |
| [Release Workflow](examples/AgDR-0005-github-actions-release-workflow.md) | CI/CD | Manual dispatch vs tag-triggered vs Fastlane |
| [Image Loading Library](examples/AgDR-0006-coil-for-image-loading.md) | Mobile | Coil vs Glide for Compose |

[See all examples](examples/)

## When to Create an AgDR

Create an AgDR when the AI agent:

| Trigger | Example |
|---------|---------|
| Compares options | "Should we use X or Y?" |
| Chooses a library | Adding a new dependency |
| Selects a pattern | "Let's use the repository pattern" |
| Makes architecture choices | "I'll structure this as microservices" |
| Picks a convention | "We'll use kebab-case for file names" |

**Do not create AgDRs for:**
- Trivial choices (variable names, formatting)
- Choices that follow existing project conventions
- Bug fixes with obvious solutions

## Adopters

Organizations using AgDR:

| Organization | Description |
|--------------|-------------|
| [ApexYard](https://github.com/me2resh/apexyard) | Open-source SDLC framework that records its agents' decisions as AgDRs |

*To add your organization to this list, open a PR.*

> **AgDR and ApexYard.** [ApexYard](https://github.com/me2resh/apexyard) is a multi-project SDLC framework that *uses* AgDR to record the decisions of its agents. AgDR is an independent standard and does not depend on ApexYard. You can adopt AgDR on its own, in any repo, with any agent.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Ideas for contribution:
- Templates for specific domains (security, data, ML)
- Integrations with other AI tools
- Translations to other languages
- Case studies and examples

## Credits & Attribution

AgDR is based on the work of:

- **[Architecture Decision Records](https://github.com/joelparkerhenderson/architecture-decision-record)** by Joel Parker Henderson - The comprehensive ADR resource that inspired this project
- **[MADR](https://adr.github.io/madr/)** - Markdown Any Decision Records format
- **[Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)** - Original ADR proposal (2011)
- **[ADR GitHub Organization](https://adr.github.io/)** - Community standards for ADRs

## License

[CC BY 4.0](LICENSE) - Creative Commons Attribution 4.0 International

You are free to share and adapt this material with appropriate credit.

---

Created by [me2resh](https://github.com/me2resh)

## JSON serialization

JSON is an additional serialization of the existing AgDR information model for APIs, agents, and tooling. Markdown remains the repository-native representation and remains valid and supported. The JSON media type is `application/vnd.agdr+json`.

The schema is [`schema/agdr-json.schema.json`](schema/agdr-json.schema.json), with examples under [`examples/json/`](examples/json/). The field mapping and round-trip rules are defined in [SPEC.md §9](SPEC.md#9-json-serialization). Run `npm run validate:json` to validate every JSON example. Run `npm run validate:equivalence` to verify the shared Markdown/JSON example.
