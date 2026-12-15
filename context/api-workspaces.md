# API and workspaces

[Task index](README.md) · [Data ownership](data.md) · [UI composition](frontend.md)

## Trace a request

[api.ts](../frontendweb/src/lib/api.ts) builds the browser request. [app/main.py](../backend/app/main.py) installs CORS using [Settings](../backend/app/config.py) and mounts [routes/router.py](../backend/app/routes/router.py). Register new routers there. Look at the handler's imports and decorators for the live contract: some models are in [schemas](../backend/app/schemas), others inline. The server uses a privileged Supabase client; CORS and hidden buttons aren't access checks.

| Route family | Implementation and contract |
| --- | --- |
| `/admin`, `/folder` | [Session endpoints](../backend/app/routes/admin.py), [folder CRUD/search](../backend/app/routes/crudfolders.py) — rules below. |
| `/chatgpturlchecker/`, `/failed-urls`, `/video` | [Ingestion](ingestion.md) covers extraction, bulk save and failures. [crudvideos.py](../backend/app/routes/crudvideos.py) also lists/deletes videos and runs [thumbnail repair](thumbnails.md). |
| `/proxy/image` | [Thumbnail proxy](../backend/app/routes/proxy.py) for image URLs, not a folder lookup. |
| `/download`, `/video-status` | [Jobs and delivery](downloads.md) vs [persisted status](../backend/app/routes/video_download_status.py). |

## Guard each resource

1. [admin_auth.py](../backend/app/admin_auth.py) rejects unconfigured passwords and uses `secrets.compare_digest`. `POST /admin/login` returns a random token on success, 401 otherwise. Tokens expire after 12 hours, live in one process and disappear on restart. `POST /admin/logout` revokes; `GET /admin/session` returns `{admin}`.
2. `AdminFlag` derives from a live `X-Admin-Token`. Missing, invalid or expired means **public**, not a global 401. `/folder/create` sets `is_admin` from that flag, never from input. `/folder/fetchall` and `/folder/fetch` filter to that exact workspace. The list orders by creation time, not activity.
3. For every new folder/video operation call `assert_folder_visible` or `assert_video_visible` before work or streaming. For indirect IDs resolve ownership first, as in [failed URL deletion](../backend/app/routes/failed_urls.py). Preserve **404**, not 403, for missing resources and public callers targeting private data. There is no global visibility middleware. Unlike list filtering, the ID guards allow an admin to access a public resource.
4. `/download/start` guards the video. Progress, cancel and file requests use the opaque job UUID alone; treat it as sensitive. Don't extend that exception to new catalog routes. Admin visibility also doesn't make [public Storage URLs](thumbnails.md) private.

## Client boundary

[AdminContext.tsx](../frontendweb/src/components/AdminContext.tsx) exchanges the password without persisting it. `apiFetch` attaches the tab's `sessionStorage` token. Startup revalidates it and clears invalid/unverifiable sessions; logout drops it even if the request fails. Use `apiUrl` for URLs like images and file links, not as a substitute for authenticated fetches.

Scoped reads must wait for `useAdmin().checking` to finish and depend on `isAdmin` and the relevant folder ID. Preserve the keyed remounts in [Sidebar](../frontendweb/src/components/Sidebar.tsx), the [folder screen](../frontendweb/src/app/folder/%5Bid%5D/page.tsx) and [failure dialog](../frontendweb/src/components/FailedUrlShowPopUpCard.tsx) so old lists, filters and pagination don't persist across switches. Don't remount the app-wide queue with the page.

Check `res.ok` for HTTP failures. `apiFetch` maps transport failures to `NetworkError` (browser offline vs backend unreachable, including possible DNS/CORS issues). Use `asFriendlyError` around body reads too; they can fail after headers arrive. Preserve deliberate `AbortError` rather than blaming connectivity.

**Verify with mocked sessions:** disabled/incorrect login, valid reload, stale token, logout with an admin folder open, public access to private IDs including child deletes and start, and workspace-specific create/list/search. Confirm no protected mutation runs after a failed guard and no initial public fetch flashes during validation.
