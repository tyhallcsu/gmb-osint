# Handoff

Newest section first. Each section records the repo state on that date and what
is left to do.

## 2026-12-05: first handoff

### State
- `main` is at `73269bb` (2026-10-29, #2 gitignores `token.sh` and env
  files).
- Tampermonkey/Violentmonkey userscript that turns a Google Business Profile
  Knowledge Panel into a research workbench and exports JSON, CSV or
  Markdown. The current script is `Extract Google Business Data (v13).js`
  (version 13.2). v12 is kept for reference. `CHANGELOG.md` has the history.
- No open PRs or issues.

### Next steps
1. Bump `@version` and `CHANGELOG.md` together on the next script change.
2. Keep tokens and env files local (they are gitignored).
