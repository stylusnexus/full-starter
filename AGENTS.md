# AGENTS.md

**Read [SOUL.md](./SOUL.md) first** — it defines how we think, decide, and communicate as a team.

This is the project brain every tool reads from. Claude Code's `CLAUDE.md` just points here — edit this file, not that one.

## About This Template

> Setup deletes this section. It describes the starter, not your project.

**What this repo is.** A fork-ready template for building software with an AI coding assistant. It supplies written rules (this file and `SOUL.md`), specialist agents, on-demand guidances, automatic hooks, a verify script, and a Playwright smoke-test setup, so work comes back checked instead of only claimed done.

**If a user asks you to set up their project:**
1. Read the runbook for your tool: `CLAUDE-SETUP.md`, `CODEX-SETUP.md`, `CURSOR-SETUP.md`, or `SETUP.md`.
2. Scan their project, then ask the Phase 1 questions in `SETUP.md` in plain words. The user may not be a developer, and "not sure" is a fine answer.
3. Fill in this file and `e2e/app-contract.ts`, then run `./scripts/verify.sh`.
4. Delete this "About This Template" section.

**What it is not for.** Say so plainly if it comes up, and don't promise more: it is not an app, framework, or library; not a replacement for human review; not a compliance guarantee; not built for non-web or non-Node projects as it stands (untested); and not a managed service.

**If you are changing the template itself:** keep guidances, hooks, and agents generic (see `CONTRIBUTING.md`). After adding or removing a hook, agent, or guidance, run `./scripts/check-docs-sync.sh`, then `./scripts/verify.sh`.

## Project Overview
<!-- Describe what your project does, its tech stack, and current phase -->
<!-- Example: "A Next.js SaaS that helps teams manage project timelines. Currently in MVP phase." -->

## Development Commands

```bash
# npm run dev        # Start dev server
# npm run build      # Production build
# npm run test       # Run tests
# npm run lint       # Lint code
```

<!-- Uncomment and update the commands above for your project -->

## Critical Rules

<!-- Rules that MUST be followed. Add your own: -->

<!-- - Always sanitize user input before database queries -->
<!-- - Never expose API keys or secrets client-side -->
<!-- - Run tests before committing changes to auth or payment code -->
<!-- - Use parameterized queries, never string concatenation -->

Rules that ship with the starter. Keep them or replace them, but decide on purpose:

- **Evidence before assertions.** Every "done / works / exists / shipped" claim carries the command or `file:line` that proves it. If you can't produce one, label the claim unverified. An honest "unverified" beats a confident guess.
- **Green checks are not proof.** Run the same script CI runs (not a looser local variant) and read the result counts. Type-checks verify types; they don't verify the feature works.
- **Stop after two failed fixes.** If verification fails twice after a reasonable fix, stop and report the exact commands, the output, and your best hypothesis. Don't loop a third time.
- **Blast radius before state changes.** Before a delete, a force operation, a bulk edit, or any production change, print the exact scope and confirm the evidence supports that action.
- **When live state contradicts the docs, say so.** Report the contradiction and stop that thread. Silently reconciling the two ships a wrong assumption.
- **Say what is not proven.** End a completion report or pull request with two short lists: what's proven, with the command or file that shows it, and what's not, with why and what would prove it. "Hard to set up" is not a reason to skip a check.
- **Back up before touching data.** No migration, `UPDATE` or `DELETE` on production without a recent backup you have confirmed exists.

## How We Work

- **Plan before code.** For anything beyond a small fix, write the approach first. Start the plan with a plain-English summary a non-engineer can read, and list the test cases in plain English.
- **Branch, don't commit to `main`.** Use a feature branch and [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`). Commit at the end of each phase.
- **Review reads the evidence.** For changes to sign-in, billing, database schema or several systems, give a fresh reviewer the original request, the diff and the test output, not the builder's summary.
- **Delete cleanly.** No commented-out code, "removed for X" notes or unused renames. Create planning files only when asked.
- **Check security before launch.** Run the pass in [SECURITY.md](./SECURITY.md).

## Turn These On

When you set up a repository, offer to do each of these. Ask before changing repository settings.

- **Dependabot alerts and security updates** (free on public and private repos). In GitHub: Settings → Advanced Security. Or run:
  `gh api -X PUT repos/OWNER/REPO/vulnerability-alerts && gh api -X PUT repos/OWNER/REPO/automated-security-fixes`
- **Secret scanning and push protection** (free on public repos, paid on private ones). Same settings page.
- **Local secrets check** (free): `cp .claude/hooks/pre-commit-secrets.sh .git/hooks/pre-commit`

## Lock Down the Repository

Check whether the repository is public or private first, then offer what applies.

**Every repository**
- Use two-factor authentication, with a passkey or security key where you can.
- Set Actions to read-only by default: Settings → Actions → General → Workflow permissions.
- Give each collaborator the lowest role that does their job.
- Pin third-party Actions to a full commit SHA, not a tag. `.github/dependabot.yml` proposes updates.
- Use short-lived sign-in (OIDC) for publishing and deploys where the service supports it, not stored keys.
- If a secret leaks, revoke it first. Deleting the commit is not enough.

**Public** (anyone can read the code and its whole history)
- Before making it public, scan the **whole history** for secrets and get the owner's yes. Making it public cannot be fully undone.
- Protect `main` (free): require pull requests, block force pushes and deletion. Require only checks that run on every pull request, such as the title check. With more than one person, require an approval.
- Turn on private vulnerability reporting and add a `SECURITY.md` that says where to report (free).
- Require approval before workflows run for pull requests from outside contributors.
- Keep personal details, client names and internal paths out of the code and docs.

**Private**
- Protecting `main` needs a paid plan (Pro or Team). Without it, rely on the branch-and-pull-request rule above.
- Private is not a safe place for secrets: keep them in `.env` or your host's secret store.
- Actions minutes are limited, so leave the long workflows manual.

## Handoff Notes

Long sessions get summarized and new ones start blank. Keep a short note in `.handoff/notes.md` (git-ignored, so it stays on your machine).

- Read it before you start. Check any entry more than a week old before relying on it.
- Update it after each task, pass or fail, and before you end.
- Sections: Goal, Decisions (with why), Failed attempts (with why), Done, Next step (one action).
- Start each entry with its date (`YYYY-MM-DD`). Remove old Done entries to keep it short.
- No secrets or customer data.

## Preferred Tools

Token economics matter on long sessions. Default to the cheapest tool that gets the job done.

### Data Fetching

1. **WebFetch**: free, text-only, works on public pages that don't block bots.
2. **agent-browser CLI**: free, local Rust CLI plus Chrome via CDP. Use this for dynamic pages or auth walls that WebFetch can't handle. Returns the accessibility tree with element refs (~80% fewer tokens than screenshot-based browsing). Install: `npm i -g agent-browser && agent-browser install`.
3. **Notice recurring fetch patterns and propose wrapping them as dedicated tools.** When the same fetch/parse logic comes up more than once, suggest wrapping it as a named tool (a skill file or a script that calls `agent-browser` with the snapshot and extraction baked in).

### PDF Files

Use `pdftotext`, not the `Read` tool. `Read` loads PDFs as images, which is far more expensive. Reserve `Read` for cases where the user explicitly asks to analyze images or charts inside the document.

### Session Hygiene

See [.claude/guidances/session-hygiene.md](./.claude/guidances/session-hygiene.md) for cache protection, the five session moves (`/compact`, `/clear`, `/rewind`, subagent, fresh start), and `/effort` dial guidance. The starter ships with `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` and `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80` set in `.claude/settings.json`. Override either if your work genuinely benefits from the 1M window. (Claude Code specific — other tools can skip this section.)

### Unattended Work & Connected Tools

Before letting an agent run without you watching each step (`/schedule`, `/loop`, event-triggered or background work), read [.claude/guidances/unattended-agents.md](./.claude/guidances/unattended-agents.md) — the seven-point guardrail for narrow jobs, limited access, and human approval on high-risk changes. For MCP/plugin connection posture (start read-only, least privilege, production last), see the **Agent tooling** section of [SECURITY.md](./SECURITY.md).

### Architectural Decisions

Before a hard-to-reverse choice (framework, data model, auth strategy, deploy target) — or right after making one — read [.claude/guidances/architectural-decisions.md](./.claude/guidances/architectural-decisions.md) for the ADR template and where records live (`docs/adr/`).

### Shared Primitives

When a defect could recur on a sibling surface, fix it with a shared primitive the sibling has to opt out of, not a patch where the bug happened to be reported. See [.claude/guidances/shared-primitives.md](./.claude/guidances/shared-primitives.md).

## Common Gotchas

Give each gotcha a name, a one-line rule, and a date. A named failure can be cited in review; an unnamed one gets forgotten. Every entry should come from a real mistake that happened, ideally more than once.

Prune as you go. Cut an entry when the failure has become structurally impossible (a shared primitive now covers it) or when a later correction fully supersedes it. Move a pruned entry to a memory note instead of deleting it, so the incident stays findable without loading into every session.

<!-- Format: - **The Name.** What happened. → *The rule that prevents it.* (YYYY-MM-DD) -->
<!-- Bugs and patterns that keep biting. Add yours as you find them: -->

<!-- 1. Auth tokens expire after 1 hour — refresh before long operations -->
<!-- 2. The ORM doesn't auto-migrate — run migrations manually after schema changes -->
<!-- 3. Environment variable changes require a server restart -->
<!-- 4. The test database resets between runs — don't rely on seeded data -->

## Architecture Links

<!-- Pointers to deeper documentation: -->

<!-- - API docs: docs/api/ -->
<!-- - Database schema: docs/schema.md -->
<!-- - Deployment: docs/deploy.md -->
<!-- - Domain guidances: .claude/guidances/ (loaded automatically by hooks in Claude Code; read directly in other tools) -->
