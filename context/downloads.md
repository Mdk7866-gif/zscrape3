# Queue, worker and local saves

[Task index](README.md) · [Media options](media.md) · [Activity and status storage](data.md)

## Three different lifetimes

| Owner | State and recovery |
| --- | --- |
| [DownloadQueueContext.tsx](../frontendweb/src/components/DownloadQueueContext.tsx) | App-wide `jobs` keyed by video ID; survive client navigation, not a browser reload. Each job captures `folderId`. `dbStatuses` is a separate cache loaded for a folder. |
| [downloads.py](../backend/app/routes/downloads.py) | Process-local `jobs` keyed by opaque job UUID, one daemon thread per new job. Restart loses jobs; polling a missing job yields 404 and the UI marks it cancelled. No shared multi-worker store. |
| [video_download_status.py](../backend/app/routes/video_download_status.py) | Client posts best-effort `/video-status/update` writes: `pending` at start, then `downloaded`, `failed` or `cancelled`. No row means `fresh`. No job ID, percentage or resumable transfer is persisted. |

[VideoDataCard](../frontendweb/src/components/VideoDataCard.tsx) favors a live job over the DB status. Orphaned `pending` is actionable like fresh. Server `completed` triggers file delivery and a `downloaded` update independently; that label doesn't prove a disk write succeeded.

## Execution and file lifetime

1. [Folder page](../frontendweb/src/app/folder/%5Bid%5D/page.tsx) queues **the current filtered page** round-robin by platform. Download All excludes queued, downloading and completed in-memory jobs, not DB-only downloaded rows. Cancel All acts on the whole provider. Sidebar navigation prompts while active; navigation must not retarget a job.
2. The runner starts one transfer at a time **per provider**, not globally. Preserve start/poll/save deduplication refs. `POST /download/start` accepts `video_id`, checks [visibility](api-workspaces.md), reuses an active job if found, otherwise reads URL/title and launches `_download_sync`. The route defines its own request model; [schemas/download.py](../backend/app/schemas/download.py) isn't the wire contract.
3. Keep share resolution and setup inside worker error handling. `tempfile.mkdtemp` creates `zscrape_dl_…` in the system temp area, not necessarily the Compose downloads mount. Check FFmpeg before yt-dlp. **Use `FFmpegVideoRemuxer`, never `FFmpegVideoConvertor`**: wrap/merge without re-encoding. Prefer yt-dlp's reported filepath; fallback only to the expected sanitized-title MP4, never the largest leftover stream. Record actual file size on the job and best-effort on the video row.
4. Poll `GET /download/progress/{job_id}` every 500 ms. Follow phases `starting`, `video`, `audio`, `merging`, `done` as applicable. A stream finishing isn't a completed job. `POST /download/cancel/{job_id}` signals an event checked by the worker and hooks. Preserve already terminal results on late cancellation. Failure/cancellation cleans temporary paths; timestamps use aware UTC.
5. `GET /download/file/{job_id}` returns 425 if not ready, 422 failed, 410 cancelled, 404 missing. On success `FileResponse` schedules `BackgroundTask` cleanup of file, directory and job. Treat delivery as **one-shot**. Don't assume automatic expiry for unclaimed completed files or failed job entries.

## Browser-owned directory overrides

Only the browser holds File System Access handles. IndexedDB `zscrape-download-directory` v2 stores them in `project-directories` by project UUID, discarding the old global `settings` store. Never send local paths/handles to FastAPI or Supabase. [Sidebar](../frontendweb/src/components/Sidebar.tsx) removes the local override after successful folder deletion.

- `loadDownloadDirectory` resets the displayed choice, checks support and ignores stale folder results. Query read/write permission. A remembered handle needing permission is not necessarily missing. Prompt from a user gesture in `pickDownloadDir`; denial can leave the saved record intact. A failed IndexedDB save can still allow session-only use.
- Verify granted handles by reading the directory on restoration and immediately after regrant. On a failed write, distinguish a missing directory from revoked permission or another failure. Remove confirmed unavailable handles from memory and IndexedDB, explain fallback, and keep the active project's display separate.
- `triggerSave` uses the **job's** folder ID, rechecks permission and writes the fetched blob. With no usable override, use the browser's default `<a download>` flow. Reuse an already-fetched blob URL after a write error: fetching the one-shot endpoint twice can lose the file.

**Verify:** [DownloadTests](../backend/tests/test_reliability.py) exercises setup errors, FFmpeg, partial outputs, size, cancellation, cleanup and 403s. With mocked jobs and handles, test reload, two projects during one transfer, unsupported picker, denied/regranted permission, deleted directory, write failure after fetch, and successful vs failed project deletion.
