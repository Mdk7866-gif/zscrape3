# Working in zscrape3

This is a folder-based video catalog and downloader. Next.js calls FastAPI for URL extraction, yt-dlp metadata and downloads; Supabase holds the catalog. The browser controls local saves.

## Start a fresh task

1. Work from Ubuntu on WSL 2, `~/projects/other_websites/zscrape3`, not the old Windows Desktop checkout. Check `git status --short` and staged/unstaged diffs first. Preserve unrelated work; compare with `--ignore-cr-at-eol` if necessary. Don't normalize the tree.
2. Read the [context index](context/README.md), then **only the guides relevant to the task**, including both sides of changed contracts. Use the [README](README.md) for setup. Verify against working files, not just HEAD or old instructions.
3. Follow nested instructions too. Before writing frontend code, read [frontendweb/AGENTS.md](frontendweb/AGENTS.md) and the relevant installed Next.js guide it specifies.

## Guardrails and completion

- Never print or commit keys, passwords, tokens, signed URLs, `.env` or cookie contents. Don't assume permission for live services, schema changes, publishing or deployment.
- For scoped routes consult [workspace guards](context/api-workspaces.md); for deletes also check [data ownership](context/data.md). Apply required SQL manually before dependent code goes live. Don't model browser-only state in SQL.
- **Update affected context in the same task** as changes to behavior, architecture, contracts, setup, schema, checks or important pitfalls. Keep one home per fact; link instead of copying. Use the index's update triggers, register new or moved guides there, and fix inbound links. Don't churn unrelated docs or keep session logs.
- Run the applicable [checks](context/operations.md) and guide-specific cases within scope. Review diffs, links and source references. Report changes, checks, skips and unresolved assumptions; distinguish observed behavior from proposed fixes.
