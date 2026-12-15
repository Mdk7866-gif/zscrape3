# Task index

Start with [repository rules](../AGENTS.md). Pick by the behavior you're changing, not by file extension. Each guide covers a workflow across services and links to its implementation. Read the matching rows before editing; update their owners **in the same task** if the described facts change. There's no need to load the whole directory.

| Owner | Read when… | Update when… |
| --- | --- | --- |
| [Setup](../README.md) | Starting from a checkout, configuring credentials or CORS, choosing Compose vs local dev, checking ports or health. | Prerequisites, env consumers/defaults, launch steps, mounts, browser build URL or initial verification change. |
| [API and workspaces](api-workspaces.md) | Adding a route or data fetch, debugging auth, wrong folders after reload, 404s, admin visibility or fetch errors. | Router wiring, session lifetime/storage, header handling, visibility rules, workspace resets or shared error handling change. |
| [Data and activity](data.md) | Touching Supabase, migrations, relationships, duplicate detection, status upserts, deletes or the folder timestamp. | Schema assumptions, manual rollout order, client transport, cleanup responsibilities, activity triggers or UTC rendering change. |
| [Ingestion and streams](ingestion.md) | Following pasted text through AI, review, bulk metadata saves, failed URL recovery, or either NDJSON reader. | Model/prompt, limits, ordering, deduplication, failure semantics, event framing, worker shutdown or EOF handling change. |
| [Media extraction](media.md) | Adding a platform, fixing share redirects, missing duration, TLS/403, cookies, YouTube quality or plugin errors in metadata **or** downloads. | Host classification, resolver, format choices, fallback clients, yt-dlp initialization, probe logic or diagnostic evidence change. |
| [Downloads and local folders](downloads.md) | Tracing Download All, progress, cancellation, stale statuses, missing MP4/audio, save permissions or wrong destinations. | Page selection, queue concurrency, job/DB mapping, temporary files, one-shot delivery, IndexedDB or fallback behavior change. |
| [Thumbnails](thumbnails.md) | Debugging blank cards, proxy errors, repair visibility, cancelled regeneration, Storage objects or deletion. | CDN handling, expiry math, target selection, cache paths/access, fallback, refresh signals or cleanup change. |
| [Frontend](frontend.md) | Editing App Router screens, providers, navigation, search, pagination, dialogs, theme, animation, brand icons or version labels. | Component boundaries, state ownership, interaction/accessibility rules, design tokens, layout stability or landing conventions change. |
| [Operations and checks](operations.md) | Installing bgutil, diagnosing setup, choosing offline vs live checks, changing dependencies, images, CI or release steps. | Runtime/provider pairing, locks, build inputs, regression coverage, workflow commands or runbook applicability change. |

## Tasks that cross boundaries

- **New platform:** start with media, then check ingestion grouping and frontend branding. Read thumbnails only if image storage/proxy behavior changes.
- **Delete a folder:** API guards → data dependencies → thumbnail prefix → browser override in downloads. A database delete alone is insufficient.
- **A stream stops early:** start with the shared reader and executor rules in ingestion, then inspect thumbnails for repair-specific cancellation. Download jobs use polling instead.
- **New persistent state:** establish its owner in data or downloads first. Check the actual schema and route consumers, not just a model with a similar name.

## Maintaining this map

Keep global instructions in [AGENTS.md](../AGENTS.md); [CLAUDE.md](../CLAUDE.md) imports them. Keep [frontend-specific rules](../frontendweb/AGENTS.md) local. Keep setup runnable and link to the [specialized runbooks](operations.md#existing-runbooks) rather than cloning them. Put detailed contracts in the owning guide, not in this table. If no guide fits a durable workflow, add a focused Markdown file with source links, invariants, pitfalls and verification, then add its read/update triggers here. Check links and references against the working tree, and label unverified deployment details explicitly.
