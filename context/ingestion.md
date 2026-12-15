# Paste, extract, save and retry

[Task index](README.md) · [Media extraction](media.md) · [Database assumptions](data.md)

## Two requests, two limits

1. [ChatgptUrlCheckerPopUpCard.tsx](../frontendweb/src/components/ChatgptUrlCheckerPopUpCard.tsx) limits pasted text to 100 lines and 20,000 characters. It sends `{query}` to `POST /chatgpturlchecker/`. Pasted text goes to an external model; use synthetic examples for testing.
2. [chatgpturlchecker.py](../backend/app/routes/chatgpturlchecker.py) runs a single LangGraph node with structured output. `ChatOpenAI` currently hardcodes `gpt-5.6-luna` at temperature zero. The [chat models](../backend/app/schemas/url_checker.py) are `ChatRequest` and `ChatResponse`, not the older URL validation types. Preserve malformed/unknown, adjacent and Reddit share links while stripping chat prefixes, wrappers and safe tracking noise. This is extraction, not validation.
3. The handler trims blanks, deduplicates in insertion order, groups by platform (unknowns by netloc when possible) and round-robins groups. This spreads work across sites but doesn't guarantee completion order. The dialog previews up to 70 URLs and offers overflow for copying, not automatic follow-up batches.
4. The second request is `POST /video/bulk-upload` with `{folder_id, urls}`. [BulkVideoUploadRequest](../backend/app/schemas/video.py) requires a nonempty list. [crudvideos.py](../backend/app/routes/crudvideos.py) checks [folder visibility](api-workspaces.md) and `MAX_BULK_URLS` **before** opening the stream or deduplicating. Oversized requests get HTTP 422. The server limit is independent of the dialog.

## Per-result writes

Deduplicate exact submitted strings, preload existing failed URLs once, and number titles from the folder's video count plus one, incrementing on saved rows in completion order. Store the submitted URL, not the redirect target. Save extracted metadata, falling back to today's date for absent upload dates. Keep thumbnail caching off this path.

- Missing metadata or a worker exception: attempt a failure-list insert only if not already known. Count `failed` and continue.
- Saved: attempt a separate `fresh` status insert. A status write failure doesn't invalidate the video. Saved and duplicate (`duplicate`/`23505`) both clear a known failed URL in that folder, best effort.
- Other video insert errors count as `failed` but don't necessarily create a failure row. Don't assume the failed count equals the review list. See [activity rules](data.md).

## Review and retry

[FailedUrlShowPopUpCard.tsx](../frontendweb/src/components/FailedUrlShowPopUpCard.tsx) supports review, copy and delete (All/TikTok/Other). Retry by pasting copied URLs back into the upload flow. Its TikTok tab uses a text match, not the backend platform classifier.

[failed_urls.py](../backend/app/routes/failed_urls.py) serves `/failed-urls/fetchall`, single and all deletes, plus `/save-bulk`. See [failed_url.py](../backend/app/schemas/failed_url.py) for row and single-delete responses. Tab deletion fans out single deletes; check every HTTP result before dropping local rows. Partial server deletes can require a refresh.

## Shared NDJSON contract

Both bulk upload and [thumbnail regeneration](thumbnails.md) use `application/x-ndjson` in `crudvideos.py`, not a JSON array, SSE, or the unused bulk response model. Keep the upload reader and [repair reader](../frontendweb/src/components/RegenerateThumbnailsButton.tsx) aligned:

- One JSON object per line: `start` with `total`, `progress` with `processed`, `total`, `status`, then `complete`. Upload statuses are `saved`, `duplicate`, `failed`; summary fields are `saved`, `duplicates`, `failed`. Surface in-stream `error` messages separately from HTTP errors.
- Each generator submits to five workers, consumes `as_completed`, isolates per-item failures and writes incrementally. In `finally` use `shutdown(wait=False, cancel_futures=True)`. A `with` executor waits for queued work on disconnect. Already running calls can finish; closing a stream isn't rollback.
- Decode incrementally, retain partial lines, flush the decoder and parse the last buffered line at EOF even without a newline. **Only `complete` means success.** Report interrupted work honestly; use [shared transport handling](api-workspaces.md). The dialog suppresses Escape while busy, unlike repair's explicit cancel.

**Verify:** run [offline checks](operations.md) (`BulkTests` covers worker crashes and pre-stream limits). With mocked data, test repeated URLs, success/duplicate on retry, non-duplicate DB failure, split chunks, missing trailing newline, premature EOF and disconnect with work queued. Check that saved rows survive interruption.
