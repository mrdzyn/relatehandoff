# RH-LOCAL-SUBMISSION — Final Devpost README Compliance

- **Status:** In progress (`docs/rh-local-submission-readme` from `main@ed72cb1ccf040a9b21546f81245a3dbb9aedd656`)
- **Owner/orchestrator:** project owner (`mrdzyn`)
- **Implementation agent:** Antigravity
- **Primary branch:** `main`
- **Working branch:** `docs/rh-local-submission-readme`

## Objective
Reconcile `README.md` on `main` (`ed72cb1ccf040a9b21546f81245a3dbb9aedd656`) with the explicit Devpost / Relate Hackathon README structure (`# RelateHandoff` Markdown H1, `## Use case`, `## How it uses Relate` with Mode / Why this mode / What the graph models, `## Setup and run`, and dedicated `## Where the data lives` pointing to `examples/example-store/`) while preserving all existing showcase GIF/PNG media, Mermaid diagrams, compatibility table, licensing, provenance notices, runtime code, tests, security boundaries, and hosted `RH-P5` hold status.

## Context
Following squash-merge of PR #22 (`RH-LOCAL-SHOWCASE`, `ed72cb1ccf040a9b21546f81245a3dbb9aedd656`), final hackathon submission compliance requires exact required README headings, explicit Relate usage metadata (`Directory` mode, rationale, modeled nodes/edges), a dedicated `## Where the data lives` section documenting committed synthetic `examples/example-store/` and read-only MCP retrieval across fresh processes, plus verification of repository visibility, `relate` topic, setup commands, and GitHub README rendering.

## Delivery mode / UI design gate
- **Material user-facing UI:** No (documentation and governance metadata only).
- **UI design gate:** Not applicable (`capabilities.design=false`).

## Agent context and delegation (when applicable)
- **Primary write owner:** Antigravity (isolated git worktree on branch `docs/rh-local-submission-readme`)
- **Subagent decision:** None (bounded documentation compliance task).
- **Context budget:** Focused (`docs/AGENT-ORCHESTRATION.md`).

## Allowed scope
- `tasks/RH-LOCAL-SUBMISSION-readme.md`
- `scripts/test_bootstrap.py` (append `"tasks/RH-LOCAL-SUBMISSION-readme.md"` to `active_task_path` allowlist while keeping all prior entries and fail-closed checks intact)
- `README.md`
- `docs/STATUS.md`
- `docs/HANDOFFS.md` (append-only `## Handoff: RH-LOCAL-SUBMISSION-1` immediately before `<!-- HANDOFF_ENTRIES_END -->`)

## Forbidden scope
- Any modifications to `src/`, `test/`, `spike/`, `examples/`, `assets/`, `package.json`, `package-lock.json`, `config/project-profile.json`, `docs/PRODUCT.md`, or `docs/ARCHITECTURE.md`.
- Any hosted `RH-P5` / `cloud/` work, deployment, package publishing, video upload, Devpost submission, or autonomous PR merge.
- Any real secrets, credentials, personal home-directory paths, or unverified claims.

## Acceptance criteria
- [x] `README.md` opens with Markdown H1 `# RelateHandoff`, retains tagline `"One Context. Every Agent."` and existing one-line pitch, and updates top navigation anchors cleanly.
- [x] `Why It Matters` renamed to `## Use case` (preserving the comparison table and explaining graph relationships); `How It Works` renamed to `## How it uses Relate` with explicit `Mode`, `Why this mode`, and `What the graph models` bullets, edge clarification (`L-2`), and preserved security boundaries; `Quickstart` renamed to `## Setup and run`.
- [x] Dedicated `## Where the data lives` section specifies `` `examples/example-store/` `` with clickable relative repository link, states `npm run generate:example` is content-reproducible (not byte-for-byte, rewriting tracked files) (`L-1`), distinguishes committed synthetic fixtures from private live stores, and documents read-only MCP retrieval across fresh processes.
- [x] `README.md` states RelateHandoff requires no LLM API key for core local functionality (`I-1`), preserves animated GIF/PNG assets, Mermaid diagrams (`Architecture` and `Handoff Lifecycle`), compatibility table, provenance disclosures, and Apache-2.0 / Neo4j Labs notices.
- [x] GitHub public visibility & `relate` topic verified; genuine Relate data & fresh cross-process read-only MCP retrieval demonstrated on `examples/example-store/`; documented `Setup and run` commands and canonical validations pass at exact `HEAD`; GitHub Markdown HTML API & branch asset rendering inspected visually (`github.com` web UI pending final visual check).
- [ ] Follow-up independent COMMENT-only exact-HEAD audit PASS on PR #23 corrective commit and explicit owner merge authorization (keep PR #23 Draft until owner approves merge).

## Required validation
- `gh repo view mrdzyn/relatehandoff --json visibility,isPrivate,repositoryTopics,defaultBranchRef`
- Fresh cross-process read-only MCP retrieval check on `examples/example-store/` (`git status --short examples/example-store/` empty)
- `node src/cli.mjs doctor --repo . --store examples/example-store`
- `npm run build && npm run test:security && RELATE_REQUIRE_CLI=1 npm test && npm run demo`
- `node src/cli.mjs resume --store examples/example-store --repo . --repo-id mrdzyn/relatehandoff --task RH-P1 --format markdown`
- `node src/cli.mjs list --store examples/example-store --repo . --repo-id mrdzyn/relatehandoff --format markdown`
- `git diff --check origin/main...HEAD`
- `python3 scripts/test_bootstrap.py`
- `python3 scripts/test_entrypoints.py`
- `python3 scripts/check_secret_tracking.py`
- `python3 scripts/validate_project_profile.py --repository mrdzyn/relatehandoff`
- `python3 scripts/validate.py --repository mrdzyn/relatehandoff`
- Markdown link/anchor verification + visual inspection of the rendered GitHub Draft PR README.

## Security / privacy considerations
Documentation and governance metadata only. Committed fixture `examples/example-store/` remains untouched and synthetic; zero secrets, private transcripts, or workstation paths introduced.
