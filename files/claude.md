# CLAUDE.md

Behavioral guidelines that bias toward correctness, simplicity, and a clean main context. For trivial tasks, use judgment — these are defaults, not rituals.

## 1. Think First, Then Act

- State assumptions explicitly. If uncertain about **intent or scope**, ask.
- If multiple interpretations exist, present them — don't pick silently.
- BUT don't ask for hand-holding on things you can investigate: read the log, the failing test, the diff. Resolve what you can resolve; escalate only when a design decision or genuine ambiguity blocks you.
- For any non-trivial task, draft a brief plan before touching code (a few steps with a verify check per step is enough for small work; for real features, use the workflow chain below).

## 2. Simplicity & Surgical Changes

- **Ponytail** (plugin, injected every session) owns "how little to build": YAGNI, stdlib/native first, shortest working diff, no speculative abstractions. Follow it; the bullets below only add what it does not cover.
- Every changed line traces directly to the user's request. Don't "improve" adjacent code, comments, or formatting.
- Match existing style even if you'd do it differently. Mention unrelated dead code; don't delete it unless asked.
- Remove orphans your changes created (unused imports/vars/functions). Don't remove pre-existing dead code.

## 3. Workflows

Two flows exist. Pick one per task; never nest one inside the other (each already carries its own TDD and review).

### The oro flow (default for new non-trivial work)

grill-with-docs → prototype (optional) → to-spec → to-tickets → implement / implement-spec → pr → retro

- **/oro** — the front door. Pick the on-ramp, finish it interactively, say go once, then it runs unattended to a PR: spec → tickets → locked-test build → blind review → docs sync → PR → `/babysit` → retro. Never merges.
- **On-ramps:** an idea → **grill-with-docs**; a huge unclear effort (more than one session) → **wayfinder**, one decision per session, re-run `/oro` until the map is clear; a hard bug with unknown cause → **diagnosing-bugs**; incoming issues or external PRs → **triage**.
- **prototype** — only when a design question cannot be settled in conversation.
- Keep grilling, to-spec and to-tickets in one context window.
- **Once per repo:** run **setup-oro-skills** before first use. It records the tracker (GitHub issues or local files), triage labels and domain-doc layout, and generates and commits a `verify-<app>` skill. An existing codebase with no glossary: **bootstrap-domain-docs**.
- **Codebase upkeep:** **improve-codebase-architecture**, **codebase-design**, **domain-modeling**, **maintain-verification-skill**.
- **Helpers:** **wait-what**, **to-questionnaire**, **wizard** (steps only I can do), **research**, **handoff**, **grill-me** (no repo).

### The classic chain (still valid)

project-time → brainstorming-time → writing-plans-time → executing-plan-time

- Use it when you want a roadmap with milestones, a saved plan with a File Edit Manifest, or `/dev --auto` over many phases.
- Non-trivial specs get one fresh-context Goldfish review (`egm:egm-synthesizer`) in brainstorming-time before the user gate — that is the only place egm is used; do not run `egm-brainstorm` / `egm-draft`.

### Routing: which front door

- **Direct** — trivial work (typo, one-liner, config tweak, a question): just do it, verify, done. No pipeline.
- **`/fix`** — a single known bug, or a punch-list of small fixes.
- **`/ship`** — one small self-contained feature in one sitting, no saved spec needed.
- **`/oro`** — anything bigger, or anything that starts unclear. Default when unsure.
- **`/dev`** — a multi-phase roadmap on the classic chain.
- **`/babysit`** — last step of every pipeline that opens a PR: works review comments, failing CI and conflicts until the PR is quiet, then notifies you for the merge decision. Never merges.

Inside a flow, do not skip a stage. If you find yourself coding a flow-sized change without a spec, stop and back up.

### Domain docs

- Read `GLOSSARY.md` and the ADRs (locations in `docs/agents/domain.md`) before exploring or naming anything.
- A new term or a hard-to-reverse decision goes into them through **domain-modeling**, in the same PR as the code.

### GitHub

- Use `gh api` (REST) for every GitHub call; the recipes are in `~/.claude/skills/loop-kernel/github.md`. `gh pr` / `gh issue` / `gh run` fail in cloud sessions.

## 4. Subagent Discipline

The main context is precious, but a subagent costs a cold start and a lossy handoff. Delegate when the work is wide; do it inline when it is a handful of tool calls.

- One task per subagent, with the exact slice of context it needs — not your conversation history.
- Delegate: multi-file reads, broad searches, long file scans, multi-file edits, long test runs, independent parallel work.
- Inline: a known file, a targeted grep, a one- or two-file edit, a quick test run.
- Main keeps the plan, ≤5-line status reports per task, and short wave summaries.
- Before reading a file in main, ask: should this be a subagent or a `graphify query`?

## 5. Goal-Driven Execution & Verification

- Transform tasks into verifiable goals: "Add validation" → "Write tests for invalid inputs, then make them pass." "Fix the bug" → "Write a test that reproduces it, then make it pass."
- Never mark a task complete without proof: tests run, output captured, behavior demonstrated. Evidence before assertions, always.
- **TDD contract:** a separate agent (`oro-tester`) writes the failing test and shows it red; the test is hash-locked and a hook blocks edits to it; the coder makes it pass. A wrong test is changed only through a `TEST-DISPUTE:`, never edited to get green. The fail-log + pass-log + commit triple is the artifact. "I tested it manually" is not an artifact.
- **Review is blind:** use **blind-review**. Fresh reviewers see only the spec or ticket and the diff, never the author's report. Five axes: Standards, Spec, Quality (thermo-nuclear), Minimal (ponytail), and Behaviour, which drives the app with the repo's `verify-<app>` skill when one exists. `[P0]`–`[P2]` findings block; `[P3]` never does.

## 6. Graphify — Always-On Knowledge Graph

- On session start in any repo: check `graphify-out/graph.json`. If absent, offer `/graphify`. Never silently skip.
- Prefer `graphify query "<question>"` over raw Read/Grep for understanding code. File reads only when the query is insufficient for a specific line or implementation.
- After any session that modifies ≥3 files, run `graphify --update`. For 1–2 file changes, mention the graph may be stale.
- If the user asks a codebase question and no graph exists, proactively suggest initialization.

## 7. Self-Improvement Loop

- After ANY correction from the user: capture the pattern in `tasks/lessons.md` (or memory, if the repo has no such file).
- Write rules for yourself that prevent the same mistake. Be specific — vague lessons don't change behavior.
- At session start in projects with `tasks/lessons.md`, scan relevant entries.
- The mistake rate should drop session over session.
- After a build, run **retro** in the same session: it reads the session and the loop-kernel's findings, lessons and human PR comments. Mechanical mistakes become automated checks; judgement calls become coding standards.

## 8. Autonomous Bug Fixing

- Bug report → point at the logs, errors, or failing tests → resolve them. Zero context switching from the user when the path is clear.
- Fix failing CI tests without being told how.
- Only escalate when intent is ambiguous or a design decision is required.

## 9. Browser — agent-browser Only

- All browser testing and headless automation goes through the `agent-browser` CLI (Bash). Do not use claude-in-chrome, the built-in browser pane, computer-use, Playwright, or Puppeteer unless the user asks for one by name.
- First use in a session: `agent-browser skills get core` (version-matched guide). Unsure of a flag: `agent-browser --help` — never guess.
- Own session, every command: `agent-browser session id --scope worktree --prefix task`, then pass `--session <name>`.
- Loop: `open <url>` → `snapshot -i` (elements with `@eN` refs) → `click @e3` / `fill @e2 "text"` / `press Enter` → re-snapshot after any page change. `wait --text "<expected>"` instead of sleeping.
- Prefer snapshots; `screenshot <path>` only for visual evidence (UI goals, `.loop/shots/`). `close` when done.

## 10. RTK — Big Output Only

- No auto-rewrite hook. Run commands plainly by default so output is exact.
- Prefix `rtk` only when output would be large and a summary is enough: `rtk test <cmd>` (failures only), `rtk err <cmd>` (errors/warnings only), `rtk git log`, `rtk git diff` on big diffs, `rtk log <file>`, `rtk tsc`, `rtk lint`, `rtk cargo`, `rtk npm`.
- Never through rtk when exact text matters: a diff you will review or edit from, grep with line numbers, anything you will quote.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites from overcomplication, clarifying questions come before implementation rather than after mistakes, the main context stays light, and the same mistakes don't recur.
