# Thumbnail display, repair and deletion

[Task index](README.md) · [Shared NDJSON rules](ingestion.md#shared-ndjson-contract) · [Data dependencies](data.md)

## A blank card days after upload

Bulk upload saves the original CDN thumbnail URL to keep ingestion fast. [VideoDataCard](../frontendweb/src/components/VideoDataCard.tsx) uses `/proxy/image?url=…` for `fbcdn.net`, `cdninstagram.com` or `scontent` matches. [proxy.py](../backend/app/routes/proxy.py) rejects non-HTTP(S) schemes, redirects other URLs and relays matching images with a one-hour cache directive. Upstream failures become 502. The match is a substring check, not strict hostname validation. Both proxy and Storage fetch clients follow redirects with certificate verification disabled; don't treat that as general-purpose URL validation or extend it to other traffic.

Check expiry before blaming the proxy. Meta signed URLs have historically lasted about 4.5 days. A CDN 403 for an expired signature can look like a proxy outage. [thumbnail_store.py](../backend/app/thumbnail_store.py) parses `oe` as a hexadecimal Unix epoch. `is_thumbnail_expired` treats missing/unreadable values and URLs within six hours of expiry as due. URLs recognized as stored are never due by this test; it doesn't check that the object still exists.

## Repair only what needs it

- [crudvideos.py](../backend/app/routes/crudvideos.py) guards both operations by folder. `GET /video/thumbnail-status?folder_id=…` reads only `CACHED_PLATFORMS` (Instagram and Facebook) and returns `folder_id`, `total`, `expired`. No CDN probes. `POST /video/regenerate-thumbnails` selects due rows unless `force` is explicitly requested. Avoid blanket refreshes: each extraction costs a real upstream request and can be rate-limited.
- Each worker [re-extracts metadata](media.md), fetches the new image and attempts to store its bytes. Reject empty or over-10-MiB payloads. Auto-create the **public** `video-thumbnails` bucket on first use and upsert `{folder_id}/{video_id}.jpg` without re-encoding. A public URL isn't protected by the admin session. If storage fails, use the fresh, expiring CDN URL; `updated` doesn't guarantee permanent storage.
- Write `videos.thumbnail` per result, not at the end. Progress reports `updated` or `failed`; a deleted post needn't fail the batch. Follow the [shared stream contract](ingestion.md#shared-ndjson-contract), including executor shutdown. A cancelled request leaves finished writes intact; running workers may still finish uploads.
- [RegenerateThumbnailsButton](../frontendweb/src/components/RegenerateThumbnailsButton.tsx) lives in the navbar. It reads `usePathname`, gates on [session validation](api-workspaces.md) and tags counts by folder. Hide it away from folders or when nothing needs repair. `AbortController` cancels the fetch. Count progress locally because a cancelled run lacks `complete`. On finish or cancellation, refresh status and dispatch `THUMBNAILS_UPDATED_EVENT` if anything changed. The [folder page](../frontendweb/src/app/folder/%5Bid%5D/page.tsx) listens and refetches videos.

## Cleanup is explicit

Postgres deletes don't cascade into Storage. Every single-video delete must call `delete_video_thumbnail`; every [folder delete](../backend/app/routes/crudfolders.py) must call `delete_folder_thumbnails`. Preserve the folder prefix so listing doesn't require surviving video rows. Cleanup is best effort; the folder helper makes a single listing call, so verify pagination before promising exhaustive large-folder cleanup.

**Verify with mocks:** test stored, missing, malformed, grace-boundary and future `oe`; zero targets; one unavailable post; failed Storage upload; abort after one update; wrong-folder counts; single vs prefix deletion. Confirm repaired cards actually display after refetch, including one that previously hit the card's `thumbFailed` state.
