# Platform detection, metadata and yt-dlp

[Task index](README.md) · [Runtime and provider setup](operations.md) · [Download worker](downloads.md)

## Shared path

- [platforms.py](../backend/app/platforms.py) classifies HTTP(S) hostnames and subdomains, not arbitrary URL text. It normalizes case and trailing dots. Keep URL grouping, retry decisions and both yt-dlp callers aligned. Unknown downloads use `other`; metadata starts at `unknown` then uses the lowercased extractor key if available. A [brand badge](frontend.md) doesn't imply a special backend branch.
- [yt_dlpextractmetadataofvideo.py](../backend/app/routes/yt_dlpextractmetadataofvideo.py) is a helper, not a mounted route. Both `extract_video_metadata` and [downloads.py](../backend/app/routes/downloads.py) must call `resolve_share_url` before choosing final platform options. The database keeps the submitted link, so resolving only at ingestion breaks later downloads.
- Reddit resolution looks for an `s` path segment, not query text, and follows HEAD redirects. `share.google` uses `curl_cffi` Chrome 124 GET redirects, optionally extracting `imgrefurl` from Google Images. Preserve the original on failure; never substitute empty or non-HTTP targets. **Gap:** Reddit explicitly checks the final scheme; the Google branch doesn't apply the same check to the result. Don't assume both validate it.
- In both option builders call [apply_youtube_opts](../backend/app/ytdlp_common.py) **last** to merge, not overwrite, existing `extractor_args`. Use `extract_with_youtube_fallback` for `download=False` and `True`. Construct every `YoutubeDL` via `_create_ytdlp`: its lock prevents concurrent lazy plugin registration (`PoTokenProvider … already registered`). Serialize construction only, never network extraction.

## Diagnose by symptom

**YouTube missing formats, 360p, or 403 around 10 MB.** Check the JS runtime and [provider ping/version](operations.md#local-token-provider) before changing format selectors. The primary `tv_simply`/`android_vr` clients need a cookie-free attempt; setting a cookie jar can make yt-dlp skip them. Lack of JS challenge support can lose formats, and missing GVS tokens can reduce quality. Symptoms are historical observations, not guaranteed limits.

**YouTube sign-in, age/bot checks or 429.** Only a YouTube hostname, a matching error marker and an existing cookie file trigger one retry with `web_embedded`, `web_safari`, `web`, `mweb`. Keep other extractor options intact. `HAS_COOKIES` is determined at import; file presence (including an empty jar) doesn't imply authentication. Guest cookies aren't a signed-in session.

**Reddit HTML 403 vs media 403.** Both callers pass available cookies directly; the shared wrapper adds Chrome 124 TLS impersonation. A User-Agent alone has failed even with unexpired cookies. Leave metadata `format` unset for DASH-only posts; `best` can require a premerged stream. Downloads prefer AVC MP4 plus audio. If metadata loads but `v.redd.it` denies transfer, check whether the original post still plays. Crossposts can outlive deleted/restricted media; preserve the worker's actionable 403 message rather than blindly retrying.

**Instagram / Facebook blocked.** Keep `curl_cffi` within yt-dlp's supported range (see [pyproject.toml](../backend/pyproject.toml)); Instagram depends on browser TLS support. `CERTIFICATE_VERIFY_FAILED` can indicate interception. FortiGuard, “URL is banned” or network-administrator HTML points to a network policy block, historically seen at NIT Warangal. Existing Meta options use `nocheckcertificate`; [image clients](thumbnails.md) also relax verification. Don't broaden those exceptions. Certificate settings can't fix policy blocks; check on a permitted network. Regional availability also varies for TikTok.

**No audio / wrong format.** Don't copy metadata selectors into the worker. Instagram and Twitter/X metadata request `best`; Instagram suppresses highlights. TikTok downloads prefer an already merged MP4 to retain audio, while other sites can require separate streams. Keep the [remux invariant](downloads.md).

## Metadata fallbacks

Choose the largest thumbnail by width × height when available, prefer `filesize` over `filesize_approx`, and convert the eight-character upload date to ISO form. For duration, try top-level `duration`, then the longest per-format sum of fragment durations, then `_probe_duration_with_ffprobe` (media URL or requested format, 25-second subprocess timeout). Some Reels omit `video_duration` and use SegmentBase DASH without enumerated fragments. The final container probe costs an extra request; skip it when duration is known. Missing ffprobe or a failed probe leaves unknown duration. Round seconds; [VideoDataCard](../frontendweb/src/components/VideoDataCard.tsx) displays nonpositive/nonfinite values as `--:--`. Existing zero rows need re-extraction, not just a reload.

**Verify:** [PlatformTests and ExtractorTests](../backend/tests/test_reliability.py) cover misleading hostnames, retry options, Reddit TLS and constructor serialization. Mock redirect chains, invalid targets, missing durations and probe failure separately. Exercise metadata and download options together without fetching live media.
