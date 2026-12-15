# Operations and verification

[Task index](README.md) · [First run, ports and configuration](../README.md) · [Media symptoms](media.md)

## Local token provider

Compose already runs `bgutil-provider` on `zscrape3-network` and injects `POT_PROVIDER_URL=http://bgutil-provider:4416` into the backend. Port 4416 is not published to the host. [ytdlp_common.py](../backend/app/ytdlp_common.py) reads the process environment at import, not a Pydantic setting. For non-Compose development the plugin defaults to IPv4 loopback.

1. Match the [Compose image tag](../docker-compose.yml) to the **resolved** `bgutil-ytdlp-pot-provider` in [uv.lock](../backend/uv.lock) (currently 1.3.1). [pyproject.toml](../backend/pyproject.toml) specifies a range, not an exact pin. Keep all three compatible on upgrades.
2. For a local install, clone the corresponding [upstream provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider) release separately. Run `npm install && npx tsc` in its `server/` directory. Copy `build/`, `node_modules/` and `package.json` from there into the repository root's ignored `bgutil-provider/`. This local install is not part of a fresh clone.
3. Start it as in [local development](../README.md#option-b--local-development). With permission for a local probe, expect HTTP 200 from `curl -i http://127.0.0.1:4416/ping`. A startup banner mentioning `0.0.0.0` has masked an IPv6-only listener or stale process. Confirm reachability from the backend's environment, not just the log.

The provider runs on Node. Separately, yt-dlp needs Deno or Node ≥22 on the backend PATH for YouTube JS challenges. The frontend image's Node isn't a backend runtime.

## Choose checks by scope

**Offline after dependency installation.** The following match the backend regression/lint steps without syncing dependencies. From `backend/`:

```bash
uv run --offline --no-sync python -m unittest discover -s tests -v
uv run --offline --no-sync ruff check app tests
```

[Regression suite](../backend/tests/test_reliability.py) sets dummy process credentials before imports and mocks database and media work. It covers platform matching, TLS/plugin initialization, YouTube retry, bulk limits/worker errors, missing FFmpeg, cancellation, cleanup and final output selection. It doesn't establish live access or browser behavior. Broader local checks: `uv run ruff check .` and `uv run mypy .` (not both CI gates).

From `frontendweb/` with dependencies installed, use `npm run lint` and `./node_modules/.bin/tsc --noEmit` for local checks. [package.json](../frontendweb/package.json) defines no test script. Use the relevant guide's interaction cases; lint and types don't exercise the UI.

**Live diagnostics and publication.** Follow the [pre-publish checklist](../quickdockerpush.md#before-publishing) before publishing, including `uv run python -m app.checkup` from `backend/`. [checkup.py](../backend/app/checkup.py) inspects FFmpeg/ffprobe, JS runtime, Chrome TLS/plugins and local Reddit cookie expiry, **pings the provider and reads Supabase**. No DB writes or video downloads; warnings can still exit zero. Local expiry doesn't verify a session. Don't run it as an offline test. Dependency installs, audit and builds can contact external services; [layout.tsx](../frontendweb/src/app/layout.tsx) uses Google fonts. `npm run start` serves an already-built frontend.

[GitHub Actions](../.github/workflows/checks.yml) runs on pull requests and pushes to `main`: Python 3.13, uv 0.9.16, frozen sync, Ruff and unittest; Node 20, `npm ci`, `npm audit --audit-level=high`, lint, production build, then `npx tsc --noEmit`. It doesn't run live checkup. Keep Next.js and eslint-config-next pins aligned (16.4.3); rerun audit and build after dependency updates.

## Build pitfalls

- [Backend image](../backend/Dockerfile): installs FFmpeg and pinned Deno (x86_64 Linux archive), then uv 0.9.16 with `uv sync --frozen --no-dev --no-install-project`. Keep `uv.lock` committed. [Build exclusions](../backend/.dockerignore) keep runtime credentials and downloads out. Compose mounts cookies writable so yt-dlp can update the jar.
- [Frontend image](../frontendweb/Dockerfile): two `node:20-alpine` stages. `npm ci` requires [package-lock.json](../frontendweb/package-lock.json) in sync. For `EUSAGE`/missing `@emnapi/runtime` or `@emnapi/core` after changing npm versions, regenerate only when authorized to update dependencies, in the build image from the repository root:

  ```bash
  docker run --rm -v "$PWD/frontendweb":/app -w /app node:20-alpine npm install --package-lock-only
  ```

  Verify `npm ci` in that image with a disposable copy. On Windows Git Bash prefix the Docker command with `MSYS_NO_PATHCONV=1` to prevent `/app` path rewriting.

## Existing runbooks

- [quickdockerpush.md](../quickdockerpush.md) owns the image tags, build/push commands and historical three-terminal recipe. Translate Windows paths and `curl.exe` for WSL. Its standalone build uses the Dockerfile API default unless a browser-visible build argument is supplied. Publishing is separate from verification.
- [Windows setup PDF](../website_setup_guide%28v-2%29.pdf) covers Docker Desktop, manual/ZIP setup, start/stop and pulling prebuilt images. Its older two-container example omits today's provider and cookie mount and treats the browser URL as runtime configuration. Use current [setup](../README.md) instead of copying old Compose/env blocks. Regional network advice in the PDF isn't a software prerequisite. Don't redistribute configuration or screenshots containing credentials.
