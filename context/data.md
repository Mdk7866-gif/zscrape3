# Supabase data and folder activity

[Task index](README.md) · [Access checks](api-workspaces.md)

## Schema and rollout

[zscrape3_database.sql](../zscrape3_database.sql) is a **context snapshot, not executable setup SQL**. It contains a `USER-DEFINED` status type, not the enum definition. The migrations modify existing tables; they do not bootstrap an empty project. No `backend/zscrape3database.dbml` is present in this checkout despite older references.

For an authorized rollout, compare the target schema with the snapshot and route requirements. Apply applicable hand-written SQL manually in the Supabase SQL editor, in order, **before** dependent code runs (including automatic dev reloads):

1. [001](../migrations/001_add_folders_is_admin.sql) adds the workspace flag, defaulting existing folders to public, and the workspace/creation-time index.
2. [002](../migrations/002_add_folder_activity.sql) adds `last_activity` with a creation default and fills nulls. It assumes `updated_at` already exists; it doesn't reconstruct prior activity.

There is no ORM or automatic migration runner. For schema changes, keep the migration, final SQL snapshot, affected models/routes and this guide aligned in the same task. Mirror the final schema in the DBML source if available; flag missing sources rather than inventing constraints. Browser-only state belongs in [downloads](downloads.md), never in new SQL columns.

## What the code relies on

- `folders`: UUID project, globally unique name. A duplicate-name error can reveal a name collision across workspaces. Don't silently relax uniqueness. See [folder CRUD](../backend/app/routes/crudfolders.py) and [FolderOut](../backend/app/schemas/folder.py).
- `videos`: folder FK, submitted URL, numbered title, platform, duration, thumbnail, upload date, optional size and timestamps. [Bulk insert](../backend/app/routes/crudvideos.py) expects a database duplicate error for repeated `(folder_id, url)` across uploads. `failed_save_urls` belongs to the folder separately; retries use [application cleanup](ingestion.md).
- `video_download_status`: video FK. [Status routes](../backend/app/routes/video_download_status.py) upsert with `on_conflict="video_id"`, requiring a matching unique key. Folder reads join `videos!inner` and return a map of video ID to `{status, updated_at}`. See [status semantics](downloads.md).

**Verify, don't infer:** the snapshot shows neither the two expected unique keys on videos/status nor `ON DELETE CASCADE` for statuses. Neither migration supplies them. Check the deployed enum, constraints, indexes and delete behavior before relying on them. No live schema is implied by these files.

## Deletes span three stores

[Folder deletion](../backend/app/routes/crudfolders.py) attempts Storage cleanup first, then deletes failed URLs, videos and the folder. [Single-video deletion](../backend/app/routes/crudvideos.py) uses the deleted row for Storage cleanup. Neither route explicitly removes download statuses; a restrictive FK could block deletion. These calls aren't one transaction. Preserve [both Storage paths](thumbnails.md) and [local handle removal](downloads.md) on successful folder deletion.

## Activity is not an event log

Keep `created_at` immutable. [folder_activity.py](../backend/app/folder_activity.py) best-effort writes a timezone-aware UTC `updated_at` and concise `last_activity`. Creation initializes the note. Bulk saves and add failures record activity, duplicates do not. Status updates record only **changed** terminal states (downloaded, failed or cancelled), not repeated reports, pending or fresh. A failed activity write logs a warning rather than undoing the main action.

The [folder header](../frontendweb/src/app/folder/%5Bid%5D/page.tsx) finds its row in `/folder/fetchall` and formats in UTC. Upload success refreshes videos and header; [queue status sync](../frontendweb/src/components/DownloadQueueContext.tsx) dispatches `FOLDER_ACTIVITY_UPDATED_EVENT` with the returned folder ID for terminal outcomes. Refresh only the matching header.

**Verify:** mock duplicate insert, missing status, repeated terminal update, denied delete and telemetry failure. For intermittent Windows `WinError 10035` across unrelated routes, inspect [supabase.py](../backend/app/supabase.py) first: `httpx.Client(http2=False)` avoids stale pooled sync HTTP/2 connections. Don't add per-route retries to mask this transport issue.
