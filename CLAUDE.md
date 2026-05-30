@AGENTS.md
<!-- Add anything Claude Code specific that other agents don't need -->

## gstack

Use the `/browse` skill for all web browsing — never `mcp__claude-in-chrome__*` tools. gstack is installed globally at `~/.claude/skills/gstack`, so all skills work here without per-repo setup.

> NOTE: career-ops auto-updates the system layer (`AGENTS.md`, scripts) via `node update-system.mjs apply`. This `CLAUDE.md` is also system-layer — if an update overwrites this section, re-add it. Personalization that must survive updates belongs in `modes/_profile.md` or `config/profile.yml`.

### career-ops gstack workflow (role: code health + docs for the ESM CLI)

- `/review` — review diffs before tagging a release (the repo gates `main` on `test-all.mjs`, 63+ checks).
- `/investigate` — root-cause pipeline bugs (scanner dedup, liveness checks, tracker merges).
- `/document-generate` / `/document-release` — keep docs current after feature work.
- `/browse` — manual verification of job postings when Playwright liveness checks are ambiguous.

Note: career-ops has its own offer-verification rule (use Playwright `browser_navigate`/`browser_snapshot`, not WebSearch) — that still applies for liveness checks; gstack `/browse` is for general browsing and QA.

Full skill list: /office-hours, /plan-ceo-review, /plan-eng-review, /plan-design-review, /design-consultation, /design-shotgun, /design-html, /review, /ship, /land-and-deploy, /canary, /benchmark, /browse, /connect-chrome, /qa, /qa-only, /design-review, /setup-browser-cookies, /setup-deploy, /setup-gbrain, /retro, /investigate, /document-release, /document-generate, /codex, /cso, /autoplan, /plan-devex-review, /devex-review, /careful, /freeze, /guard, /unfreeze, /gstack-upgrade, /learn.
