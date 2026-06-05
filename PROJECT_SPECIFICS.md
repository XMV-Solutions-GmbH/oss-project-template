<!--
SPDX-License-Identifier: MIT OR Apache-2.0
SPDX-FileCopyrightText: 2026 XMV Solutions GmbH
SPDX-FileContributor: David Koller <david.koller@xmv.de>
-->

# PROJECT_SPECIFICS.md — OSS Project Template

Project-specific content for the OSS Project Template. Read after `AGENTS.md` per its reading order. Everything in here is specific to this repo; the generic agent rules live in `AGENTS.md` + `ENGINEERING_PRINCIPLES.md` + `PROJECT_MANAGEMENT_PRINCIPLES.md`.

## What this project is

**OSS Project Template** — a production-ready template for professional open source projects with AI-assisted development support, so that every repository created from it is ready for world-class open source development from day one.

This repo is itself a **template that other OSS repos derive from**. Most of the project-specific facts below describe the *template surface* rather than a running application. When you change something here, consider whether the change should also be back-ported to repos already derived from this template (see `ENGINEERING_PRINCIPLES.md` on doc-mirrors-repo and source-of-truth).

Full vision and scope in [`docs/app-concept.md`](docs/app-concept.md). Read it before changing anything that touches the public surface.

## Template-derivation guidance (load-bearing — do not drop)

This is a GitHub *template repository*. Consumers create a new repo from it and then customise. The canonical derivation/setup instructions live in:

- [`README.md`](README.md) — "Quick Start": `gh repo create … --template XMV-Solutions-GmbH/oss-project-template`, edit `repo.ini`, run the `gh-scripts` bootstrap, then write `docs/app-concept.md` and open the GitHub Project.
- [`docs/howto-oss.md`](docs/howto-oss.md) — the complete how-to for standing up an OSS project from this template.
- [`repo.ini`](repo.ini) — single configuration file (`ORG`, `REPO`, `PROJECT_NAME`, `PROJECT_DESCRIPTION`, …) consumed by the bootstrap scripts.
- [`.github/gh-scripts/`](.github/gh-scripts/) — one-shot bootstrap scripts (assign repo to team, set up branch protection) that read `repo.ini`.

When you derive a new repo from this template, the per-repo work is: replace the `<PLACEHOLDER>` values in this file and in `docs/app-concept.md`, fill in the real tech stack and overrides below, and remove this template-derivation section if the derived repo is an application rather than another template.

## Project-specific docs

| Doc | Purpose |
|---|---|
| [`docs/app-concept.md`](docs/app-concept.md) | Vision, MVP scope, public surface, Testability section, open questions |
| [`docs/howto-oss.md`](docs/howto-oss.md) | Complete guide to standing up an OSS project from this template |
| [`docs/testconcept.md`](docs/testconcept.md) | Per-project instantiation of the three test layers (unit / integration / harness) |
| [`docs/proposals/`](docs/proposals/) | RFCs / spike notes / architectural decisions too big for a single issue |
| [`docs/markdown-style.md`](docs/markdown-style.md) | Markdown linting rules — read only when producing or editing Markdown |
| [`README.md`](README.md) | Quickstart for end users deriving a project from this template |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution flow |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community standards |
| [`SECURITY.md`](SECURITY.md) | Vulnerability disclosure |
| [`CHANGELOG.md`](CHANGELOG.md) | Keep-a-changelog history |

## Tracker

**GitHub Issues + the repo-bound GitHub Project** at <https://github.com/XMV-Solutions-GmbH/oss-project-template/issues>. See `ENGINEERING_PRINCIPLES.md` § 2. No `docs/todo.md` or other markdown TODO files.

Recommended labels: `type:feat` / `type:fix` / `type:chore` / `type:docs` / `type:test`; `area:<component>`; `priority:p0` / `p1` / `p2`. Add `agent:<tool-name>` (e.g. `agent:claude`, `agent:codex`) when an AI agent is the executor.

Issue body convention: `## Context`, `## Acceptance criteria` (checkbox list), `## Out of scope`, `## Links`. Milestones map to releases (`v0.1.0 — MVP`, `v0.2.0`, …).

## Tech stack

| Component | Technology | Rationale |
|---|---|---|
| Scripts | Bash | Universal availability on dev machines |
| CI/CD | GitHub Actions | Native GitHub integration |
| Testing | bats-core | Established Bash testing framework |
| Linting | markdownlint | Consistent documentation |
| AI | Tool-agnostic (`AGENTS.md`) | Codex, Claude Code, Copilot, Cursor, Aider all read the same brief |

Non-functional requirements: idempotent scripts (safe to re-run), no external dependencies beyond standard Unix tools + the `gh` CLI, British English (en-GB) for all artefacts.

## Project-specific overrides of the engineering baseline

<!-- Document deviations from ENGINEERING_PRINCIPLES.md here, with the
     paragraph reference and a one-line justification. -->

- None at present. This repo follows the baseline as written.

## Licence

This project is dual-licensed **MIT OR Apache-2.0**, copyright **XMV Solutions GmbH** — chosen for maximum downstream compatibility. Full texts: [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE).

### Licence header for new source files

Generic SPDX rules in `ENGINEERING_PRINCIPLES.md` § 11; concrete examples for this project below. New source files in this repo carry `MIT OR Apache-2.0` headers, **not** the proprietary `LicenseRef-XMV-Proprietary` used by closed XMV repos.

For Python, Shell, YAML, TOML, and most languages with `#` line comments:

```text
# SPDX-License-Identifier: MIT OR Apache-2.0
# SPDX-FileCopyrightText: <year> XMV Solutions GmbH
# SPDX-FileContributor: <git user.name> <<git user.email>>
```

For languages with `//` line comments (Go, Rust, JS/TS, Java, …):

```text
// SPDX-License-Identifier: MIT OR Apache-2.0
// SPDX-FileCopyrightText: <year> XMV Solutions GmbH
// SPDX-FileContributor: <git user.name> <<git user.email>>
```

For HTML / Markdown:

```html
<!--
SPDX-License-Identifier: MIT OR Apache-2.0
SPDX-FileCopyrightText: <year> XMV Solutions GmbH
SPDX-FileContributor: <name> <<email>>
-->
```

The first `SPDX-FileContributor` line is set when the file is created and is **never overwritten** — this honours the German *Urheberrecht*. New substantial contributors append additional lines. The agent populates the line from the current `git config user.name` / `user.email`.

## Documentation scaling threshold

If `docs/app-concept.md` plus the relevant supporting docs exceed roughly **50k tokens (~200 KB combined)**, split into a two-level structure:

1. Keep `docs/app-concept.md` as an index — vision, summary, table of contents with links.
2. Move thematic deep-dives into `docs/app-concept/*.md` chapters (e.g. `architecture.md`, `security.md`, `api-design.md`).

Rationale: AI agents should use ≤1/3 of their context window for project instructions, leaving room for code and conversation.

## Tool-specific pointer files in this repo

The canonical brief is `AGENTS.md`. The following tool-specific files are one-line pointers back to it; keep them in sync if the pointer convention changes:

- [`CLAUDE.md`](CLAUDE.md) — Claude Code auto-discovery.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md) — GitHub Copilot auto-discovery.
- [`.cursor/rules/agents.mdc`](.cursor/rules/agents.mdc) — Cursor auto-discovery.
- [`CONVENTIONS.md`](CONVENTIONS.md) — Aider auto-discovery.

## Environments + URLs

<!-- Sandbox / harness / staging / production hostnames, dashboards,
     shared inboxes, mailbox addresses, cluster references. -->

- Repository: <https://github.com/XMV-Solutions-GmbH/oss-project-template>
- OSS contact inbox: <oss@xmv.de>
- OSS landing page: <https://xmv.de/en/oss/>

## Glossary

<!-- Domain terms specific to this project. -->

- **Template repository** — a GitHub repo marked as a template; `gh repo create --template` clones its tree without history into a new repo.
- **Derived repo** — a repo created from this template; it customises `repo.ini`, `docs/app-concept.md`, and the project-specific sections here.
- **Pointer file** — a one-line tool-specific file (`CLAUDE.md`, `.github/copilot-instructions.md`, `.cursor/rules/agents.mdc`, `CONVENTIONS.md`) that redirects to `AGENTS.md`.
