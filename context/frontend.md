# Frontend structure and interaction rules

[Task index](README.md) · Follow [frontendweb/AGENTS.md](../frontendweb/AGENTS.md) first. Read the relevant installed Next.js docs before writing code; don't rely on older App Router conventions. [TypeScript config](../frontendweb/tsconfig.json) maps `@/*` to `src/*`.

## Page and state boundaries

- [layout.tsx](../frontendweb/src/app/layout.tsx) wraps the app in `ThemeProvider` → `AdminProvider` → `DownloadQueueProvider`. Keep the ambient grid/blobs fixed, behind content and pointer-inert. The shell uses dynamic viewport height, [Navbar](../frontendweb/src/components/Navbar.tsx), desktop [Sidebar](../frontendweb/src/components/Sidebar.tsx), scrollable main and [Footer](../frontendweb/src/components/Footer.tsx). The mobile drawer reuses the sidebar.
- [Folder page](../frontendweb/src/app/folder/%5Bid%5D/page.tsx) is a client screen. It loads newest-first videos, folder info, statuses and a local save preference. Preserve [workspace reset and network handling](api-workspaces.md). Filter title/URL/platform before slicing pages of 50. Clamp the page after filtering, group by `created_at` date, window the page buttons and scroll the page's own container, not `window`.
- Copy URLs applies to the displayed page. See [downloads](downloads.md) for queue selection vs global cancellation and [ingestion](ingestion.md) for the paste and failed-URL dialogs. Header activity and image updates are separate signals owned by [data](data.md) and [thumbnails](thumbnails.md).
- Reuse [AlertMessagePopUp](../frontendweb/src/components/AlertMessagePopUp.tsx) and [ConformationMessagePopUp](../frontendweb/src/components/ConformationMessagePopUp.tsx) (actual spelling). New dialogs should use [useModal](../frontendweb/src/lib/useModal.ts) like the [admin prompt](../frontendweb/src/components/AdminAskPasswordPopUp.tsx): Escape dismissal, focus trap/restore and reference-counted scroll locking for stacked popups. Don't hand-roll competing keyboard listeners.

## Theme and layout stability

[ThemeProvider](../frontendweb/src/components/ThemeProvider.tsx) persists light/dark/system under `zscrape_theme` in localStorage. [ThemeToggle](../frontendweb/src/components/ThemeToggle.tsx) changes it. Keep the inline `THEME_SCRIPT` in the layout head consistent with the provider: set `.dark` on `<html>` before paint so a manual choice overrides OS preferences without flashing.

[globals.css](../frontendweb/src/app/globals.css) owns semantic variables, `.dark` overrides, Tailwind v4 `@theme inline` and the class-based `@custom-variant dark`. Use `bg-surface`, `text-muted`, `border-line`, `bg-accent-soft` and semantic status tokens, **not** raw palette classes like `zinc-200` or `blue-600`.

Target zero layout shift. Keep `scrollbar-gutter: stable`, dimension-matched `skeleton` placeholders and reserved action heights. [VideoDataCard](../frontendweb/src/components/VideoDataCard.tsx) uses `aspect-video` before image load and minimum heights across states. Animate progress via `transform: scaleX(...)`, never width. Reveal via opacity/transform only. Respect reduced motion.

## Landing and branding

Keep [app/page.tsx](../frontendweb/src/app/page.tsx) a server component. Put effects in small client components: [Reveal](../frontendweb/src/components/Reveal.tsx), [CountUp](../frontendweb/src/components/home/CountUp.tsx), [SpotlightCard](../frontendweb/src/components/home/SpotlightCard.tsx) (CSS variables rather than rerenders on mousemove) and [HeroShowcase](../frontendweb/src/components/home/HeroShowcase.tsx) (fixed-height paste/extract/download demo, not live traffic).

[platforms.ts](../frontendweb/src/lib/platforms.ts) owns names, backend slugs, `react-icons` marks and brand colors. Keep the solid [PlatformBadge](../frontendweb/src/components/PlatformBadge.tsx) legible on photos and in both themes. Check card slug lookup (`x` aliases `twitter`), marquee and hero name lookup when renaming platforms. [version.ts](../frontendweb/src/lib/version.ts) alone owns `APP_VERSION` for navbar and landing badges.

**Verify:** run relevant [frontend checks](operations.md). With fixtures, switch workspace and folder on a later page, shrink results, test mobile navigation, keyboard focus and nested confirms, reload each theme, enable reduced motion and watch card sizes through loading, failed images and progress changes.
