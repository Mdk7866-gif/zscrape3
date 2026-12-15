# zscrape3

Paste text, review the links extracted by an LLM, and save video metadata in a project folder. Review failed URLs, repair expired thumbnails and queue downloads with live progress. The default workspace is public; an optional password opens a separate admin folder list. This is a personal tool, not a multi-tenant access control system.

**Working on the code?** Start with [AGENTS.md](AGENTS.md) and the [task index](context/README.md). The commands below assume the repository root in WSL, not the historical Windows paths in the runbooks.

## Prepare either setup

1. Use an existing, provisioned Supabase project. Check the [schema prerequisites and manual migrations](context/data.md) first. This checkout does **not** include a runnable empty-database bootstrap.
2. Create the backend settings without overwriting an existing file:

   ```bash
   cp -n backend/env.example backend/.env
   ```

   Edit `backend/.env` privately. Compare the [template](backend/env.example) with [Settings](backend/app/config.py):

   | Setting | What to supply |
   | --- | --- |
   | `SUPABASE_URL`, `SUPABASE_SECRET_KEY` | Required at import. Keep the privileged key on the backend. |
   | `CHATGPT_PAID_API_KEY` | Required for pasted-text extraction. `OPENAI_MODEL` does **not** select the [route's model](context/ingestion.md). |
   | `ADMIN_PASSWORD` | Replace the example value or explicitly leave it empty to disable login. The placeholder is nonempty. |
   | `ALLOWED_ORIGINS` | Comma-separated frontend origins including scheme and port. Defaults cover localhost and 127.0.0.1 on port 3000. |
   | `MAX_BULK_URLS` | Server batch limit, default 200. The upload dialog has separate limits. |

   `DATABASE_NAME` and `SUPABASE_PUBLISHABLE_KEY` don't configure the active client. `DOWNLOADS_DIR` doesn't select the [worker scratch space or browser destination](context/downloads.md).
3. For authenticated media requests, supply a private, writable Netscape-format `backend/cookies.txt` with your own signed-in sessions. See [media troubleshooting](context/media.md) for when it is used. Restart the backend after adding the file. Never include these local files in images, commits or shared logs.
4. The browser needs a reachable backend URL, **not** an internal Compose hostname. If overriding `NEXT_PUBLIC_API_URL`, set it before starting Next dev or building the frontend. Match the browser's frontend origin in `ALLOWED_ORIGINS`.

## Option A — Docker Compose

With Docker running, use the [repository Compose file](docker-compose.yml). It builds both apps and starts the matching token provider on the internal network. Create the downloads mount and ensure the cookie bind source is a **regular file** before starting; otherwise Docker may create a directory. If not using a session, a new header-only file is sufficient for the mount:

```bash
mkdir -p backend/downloads
if [ ! -e backend/cookies.txt ]; then
  (umask 077; printf '%s\n' '# Netscape HTTP Cookie File' > backend/cookies.txt)
fi
test -f backend/cookies.txt && docker compose up -d --build
docker compose ps
```

The Compose frontend build defaults to `http://localhost:8000`. Export a different `NEXT_PUBLIC_API_URL` in the shell before building if needed; changing a running container's environment won't rewrite the client bundle. Stop with `docker compose down` from the root.

## Option B — Local development

Install Python 3.13 with uv, Node and npm (Node 22+ also covers the YouTube JS runtime), and FFmpeg including ffprobe on PATH. Set up the [local token provider](context/operations.md#local-token-provider) once. Install dependencies:

```bash
(cd backend && uv sync --frozen)
(cd frontendweb && npm ci)
```

Run each line in a separate terminal from the root; stop each with Ctrl+C:

```bash
node bgutil-provider/build/main.js
cd backend && uv run dev
cd frontendweb && npm run dev
```

Local [API client](frontendweb/src/lib/api.ts) default: `http://127.0.0.1:8000`. The backend starts [app.main](backend/app/main.py) with reload; the direct equivalent from `backend/` is `uv run uvicorn app.main:app --host 0.0.0.0 --reload --port 8000`.

## Check the installation

Open `http://localhost:3000` and check `http://localhost:8000/health` for `{"success":true,"status":"ok"}`. This only checks the API process. For provider, Supabase and tool diagnostics, offline tests, CI and publishing, see [operations](context/operations.md). For the original Windows installation PDF and image-push checklist, see [runbook caveats](context/operations.md#existing-runbooks).
