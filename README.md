# zscrape3

> **Development environment (agent context):** This repo was previously on the Windows Desktop and is now developed in Ubuntu under WSL 2 from `~/projects/other_websites/zscrape3`. Run local development commands from WSL.

Video URL manager: paste messy text containing links, an LLM (GPT-5.6 Luna via LangGraph) extracts the URLs, yt-dlp pulls metadata for each, and results are organized into folders backed by Supabase (Postgres). Videos can then be downloaded to disk with live progress tracking. A password-gated **admin workspace** provides a second, private set of folders that only the admin can see.

Two services — `backend` (FastAPI) and `frontendweb` (Next.js) — normally run together via `docker-compose.yml`. See [`AGENTS.md`](./AGENTS.md) for commands, environment setup, and a full architecture write-up (including the YouTube/Instagram anti-bot workarounds).

## Directory structure

```
zscrape3/
├── README.md                    — this file
├── AGENTS.md                    — architecture & command reference (start here for dev setup)
├── docker-compose.yml           — backend + frontend + PO-token provider services
├── zscrape3_database.sql        — Supabase schema (SQL)
├── quickdockerpush.md           — build/push Docker images; run the 3 local-dev servers
├── website_setup_guide(v-2).pdf
│
├── migrations/                  — hand-written SQL migrations, run manually in the
│   └── 001_add_folders_is_admin.sql    Supabase SQL editor (no migrations tooling here)
│
├── backend/                     — FastAPI service (Python 3.13, managed with uv)
│   ├── app/
│   │   ├── main.py                             — FastAPI app entrypoint, CORS, /health
│   │   ├── config.py                            — pydantic-settings, reads backend/.env
│   │   ├── supabase.py                          — Supabase client (service-role key)
│   │   ├── admin_auth.py                        — admin session tokens + folder/video
│   │   │                                            visibility guards (404, not 403)
│   │   ├── ytdlp_common.py                      — shared YouTube yt-dlp settings: JS runtime,
│   │   │                                            PO-token provider, cookie-based rate-limit fallback
│   │   ├── thumbnail_store.py                   — permanent Instagram/Facebook thumbnails in
│   │   │                                            Supabase Storage (their CDN URLs expire in ~4.5 days)
│   │   ├── routes/
│   │   │   ├── router.py                        — combines all route modules into api_router
│   │   │   ├── admin.py                         — /admin/*         — login / logout / session
│   │   │   ├── chatgpturlchecker.py             — POST /chatgpturlchecker — LangGraph + GPT-5.6 Luna URL extraction
│   │   │   ├── crudfolders.py                   — /folder/*        — folder CRUD
│   │   │   ├── crudvideos.py                    — /video/*         — video CRUD + bulk-upload (NDJSON stream)
│   │   │   ├── downloads.py                     — /download/*      — background video downloads; resolves Reddit/Google share links first
│   │   │   ├── failed_urls.py                   — /failed-urls/*   — failed-URL review/retry list
│   │   │   ├── proxy.py                         — /proxy/image     — thumbnail proxy (Meta CDN hotlink bypass)
│   │   │   ├── video_download_status.py         — /video-status/*  — persisted per-video download status
│   │   │   └── yt_dlpextractmetadataofvideo.py  — shared yt-dlp metadata extraction + Reddit/Google share-link resolution (not a route)
│   │   └── schemas/                             — Pydantic request/response models
│   │       ├── download.py
│   │       ├── failed_url.py
│   │       ├── folder.py
│   │       ├── url_checker.py
│   │       └── video.py
│   ├── downloads/                — scratch dir for in-progress downloads (Docker volume mount)
│   ├── cookies.txt                — Netscape-format cookies for Reddit + YouTube auth (gitignored)
│   ├── env.example                — template for backend/.env
│   ├── zscrape3database.dbml      — schema diagram source
│   ├── Dockerfile
│   ├── pyproject.toml             — dependencies (uv)
│   └── uv.lock
│
├── frontendweb/                 — Next.js 16 / React 19 app
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx                 — landing page (server component; animated bits
│   │   │   │                                are client islands from components/home/)
│   │   │   ├── layout.tsx               — root layout: Theme/Admin/DownloadQueue providers,
│   │   │   │                                ambient background, pre-paint theme script
│   │   │   ├── globals.css              — semantic color tokens (light/dark), CLS-safe
│   │   │   │                                utilities (skeleton, clamp-2, reveal, bg-grid)
│   │   │   └── folder/[id]/page.tsx     — per-folder video list/management
│   │   ├── lib/
│   │   │   ├── api.ts                   — apiFetch wrapper; attaches the admin token and
│   │   │   │                                turns "Failed to fetch" into an offline/server message
│   │   │   ├── useModal.ts              — shared Escape/scroll-lock/focus-trap for popups
│   │   │   ├── platforms.ts             — platform name/slug + react-icons brand logo + brand
│   │   │   │                                color, and getPlatform() to look one up by slug
│   │   │   └── version.ts               — single source of truth for APP_VERSION
│   │   └── components/
│   │       ├── DownloadQueueContext.tsx        — client-side download queue/orchestrator (app-wide)
│   │       ├── VideoDataCard.tsx               — single video list item
│   │       ├── RegenerateThumbnailsButton.tsx  — navbar action: restore expired Instagram/
│   │       │                                     Facebook thumbnails (hidden when none are)
│   │       ├── ChatgptUrlCheckerPopUpCard.tsx  — paste-text → extract URLs → bulk-upload flow
│   │       ├── FailedUrlShowPopUpCard.tsx      — failed-URL review/retry popup
│   │       ├── AdminContext.tsx                — admin session state (useAdmin hook)
│   │       ├── AdminAskPasswordPopUp.tsx       — admin login prompt
│   │       ├── ThemeProvider.tsx               — light/dark/system theme (useTheme hook)
│   │       ├── ThemeToggle.tsx                 — segmented theme switch, shown in the navbar
│   │       ├── Reveal.tsx                      — scroll-reveal wrapper (opacity/transform only)
│   │       ├── PlatformBadge.tsx               — circular brand-colored platform logo chip
│   │       │                                     (video cards' on-thumbnail badge + landing page)
│   │       ├── Sidebar.tsx                     — folder list/navigation
│   │       ├── Navbar.tsx
│   │       ├── Footer.tsx
│   │       ├── AlertMessagePopUp.tsx           — shared alert modal
│   │       ├── ConformationMessagePopUp.tsx    — shared confirm modal
│   │       └── home/                           — landing-page-only client islands
│   │           ├── HeroShowcase.tsx                — looping paste→extract→download mock
│   │           ├── CountUp.tsx                     — animated stat counters
│   │           └── SpotlightCard.tsx               — cursor-tracking glow on feature cards
│   ├── public/                   — static assets (svg icons)
│   ├── AGENTS.md                  — Next.js version notes for AI coding agents (auto-loaded)
│   ├── Dockerfile
│   ├── package.json              — deps: next/react/tailwind + react-icons (platform logos)
│   ├── next.config.ts
│   ├── eslint.config.mjs
│   └── tsconfig.json
│
└── bgutil-provider/              — local install of the YouTube PO-token provider
                                     (gitignored, not committed — see AGENTS.md for setup)
```

`node_modules/`, `.venv/`, `.next/`, `__pycache__/`, and other generated/dependency directories are omitted above — they're gitignored and rebuilt by `npm install` / `uv sync`.

## Reddit extraction

Reddit metadata requests and downloads use Chrome TLS impersonation through
`curl_cffi`, alongside `backend/cookies.txt` when available. A User-Agent header
alone can receive an HTML 403 even with unexpired Reddit session cookies.
yt-dlp construction is serialized to prevent duplicate plugin registration
during the first parallel bulk upload; network extraction remains concurrent.
Deleted posts and unavailable externally hosted videos can still fail extraction.
Metadata can also remain available on a crosspost after its original video is
deleted or restricted. If Reddit's media CDN refuses the file with HTTP 403,
the download card explains that distinction and asks the user to check playback
on the original post; loading metadata does not prove the media is accessible.

## Download-folder persistence

When supported by the browser, a user can choose an optional download folder for an individual project. Its File System Access handle is saved in that browser's IndexedDB under the project folder UUID; a project with no override uses the browser's default Downloads folder. On a later visit, the app restores the matching project folder without exposing its local path to the backend or Supabase. Browser permission is still authoritative: if access was revoked or the folder no longer exists, the stale handle is removed during restoration, immediately after the user grants access, or before a completed download is written. The UI explains what happened, and downloads safely fall back to the browser's default Downloads folder. Deleting a project through the app also removes its local override.

## Folder activity timestamps

Folder creation time is immutable. The latest meaningful project activity is stored in UTC in `folders.updated_at` and `folders.last_activity`: video added, add failed, downloaded, download failed, or cancelled. The folder header renders this timestamp in UTC with the activity note. Apply `migrations/002_add_folder_activity.sql` manually in Supabase before deploying this behavior.


## Reliability checks

GitHub Actions runs backend regression/lint checks and frontend security audit,
lint, type, and production-build checks on pushes to `main` and on pull requests.
The frontend pins Next.js and eslint-config-next to 16.4.3; dependency updates
must pass the audit and build again before publishing.

Run from `backend/`:

```powershell
uv run python -m unittest discover -s tests -v
uv run ruff check app tests
uv run python -m app.checkup
```

The regression suite runs offline with test credentials and mocked database/media
calls. It covers platform hostnames, Reddit TLS, plugin initialization, the
YouTube cookie fallback, worker failures, cancellation, temporary-file cleanup,
missing FFmpeg, partial outputs, and bulk limits. `app.checkup` separately checks
installed media tools, Node/Deno, browser TLS support, cookie expiry, the token
provider, and Supabase read access. It never writes database rows or prints
credentials. A locally unexpired cookie does not prove the session still works.

Run `npm run lint`, `npx tsc --noEmit`, and `npm run build` from `frontendweb/`
before publishing. Upload and thumbnail streams require an explicit completion
event; an interrupted connection reports partial work instead of claiming success.
Changing folders or workspaces resets their UI state, including pagination.

Bulk uploads enforce `MAX_BULK_URLS` on the backend, isolate extraction-worker
failures, and cancel queued work when their stream is closed. Downloads report
setup failures instead of remaining queued, require FFmpeg before extraction,
and never substitute a leftover unmerged stream for the final MP4. Backend
Docker builds use `uv.lock` with `uv sync --frozen` so rebuilding does not
silently change yt-dlp or other dependencies. No schema change is required.
