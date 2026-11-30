# Research: static pages and site theming for the `log` type

**Status:** Draft
**Date:** 2026-11-29
**Owner:** Project owner

## Problem Statement

A `log` site built today ships every page as prerendered HTML and then
hydrates the whole React app in the browser. The page already holds all of
its content, but each visit still downloads React, React Router, the Markdown
renderer and the full content index, **every post's body included**. Theming
is six custom properties for one colour scheme, so a site can't have a dark
mode or share styles with sibling sites. Pages also have no description,
canonical link or share metadata.

The driving use case is **blog.raindrop.blue**: product news and release
notes for a small Android app developer, scaffolded with `biblio-cli new
--type=log --mcp-enabled=false`. It sits beside two non-biblio sites (Hugo
and Astro) that share one design system and ship no client JavaScript. That
gives the "real driving use case" bar from
[003-post-ga-feature-backlog.md](003-post-ga-feature-backlog.md).

- **Goal:** a `log` site can ship static pages with no client JavaScript, take
  its colours (light and dark) from `site.yaml`, load one author-owned
  stylesheet, and give every page a description and canonical URL. All of it
  stays inside the `biblio-cli` lifecycle (`new`, `dev`, `build`, `update`).
- **In scope:**
  - A `site.yaml` switch for static output (no hydration) on the `log` type.
  - A static home page for `log` when hydration is off: the full entry list,
    plus prerendered tag and project pages in place of the JS filter form.
  - Colour overrides in `site.yaml`, light and optional dark, regenerated
    into `tokens.css` on `dev` and `build`. This follows quarterly's
    `typesetting:` pattern.
  - An author-owned stylesheet, `public/site.css`, linked after `tokens.css`
    and not tracked by `update`.
  - Page description, canonical URL and conditional share tags.
  - Drop the `text/markdown` alternate link when `mcp_enabled: false`.
  - Regenerate the `log` template's out-of-sync `package-lock.json`.
- **Out of scope:**
  - Other site types. They can adopt the same `site.yaml` keys later, each
    with its own driving need (Principle I).
  - Client-side search, comments and analytics.
  - Changing the MCP surface. With MCP on, nothing here changes `/mcp` or
    content negotiation.
  - The deploy workflow. Pinning is #218. Skipping the workflow for sites
    deployed through Cloudflare Workers Builds is an open question.
- **Success criteria:**
  - With hydration off, every prerendered page has **zero `<script>` and
    `modulepreload` tags**, and `dist/client` holds no JavaScript.
  - Each post body appears only in its own page's HTML, not in any shared
    asset.
  - With hydration on (the default), output is unchanged from today.
  - `tokens.css` carries the `site.yaml` colours, with a
    `prefers-color-scheme: dark` block when dark values are given. With no
    overrides it is unchanged.
  - Every page has a unique `<title>` (already true since #215), a
    `<meta name="description">` and an absolute canonical link.
  - `npm ci` succeeds on a fresh `log` scaffold.
- **Non-goals:** a CSS framework, a theme marketplace, MDX, a general
  "theme from any file" feature, or configuration beyond these keys.

## Background & Context

- **Relevant prior work:**
  - #215 (shipped): every page gets a title from the site name and entry
    title, via React Router `meta` exports.
  - [004-quarterly-site-type.md](004-quarterly-site-type.md): preset defaults
    plus `site.yaml` overrides, `tokens.css` regenerated on `dev`/`build`,
    and a template-owned stylesheet (`public/quarterly.css`) linked after
    `tokens.css` that reads tokens only. Theming logic stays in Go.
  - `internal/theme/typesetting.go`: the override-resolution pattern to
    reuse.
- **Domain assumptions:** one author per site. A blog post is a `log` entry,
  and the entry's `project` field names the product it's about.
- **Stakeholders:** the project owner (biblio and the raindrop.blue sites).

### Measurements (biblio-cli v0.7.1, `log`, MCP off, three seed posts)

| Asset | Raw | Gzipped |
| --- | --- | --- |
| `entry.client` | 191 KB | 60 KB |
| `detail` (route + `react-markdown` + `remark-gfm`) | 158 KB | 48 KB |
| `jsx-runtime` (React) | 130 KB | 44 KB |
| `load` (content index, **all post bodies**) | 1 KB with 3 posts, growing per post | |
| **Preloaded by each post page** | **about 480 KB** | **about 153 KB** |

Prerendered HTML is 0.7–1.6 KB per page.

### Prototype (scratch copy, not committed)

1. Removing `<Scripts/>` and `<ScrollRestoration/>` from `root.tsx` with
   `ssr: false`: every page prerenders with zero scripts and its full
   content. React Router then **fails the build**: "SPA Mode: Did you forget
   to include `<Scripts/>` in your root route?" SPA mode's fallback page
   requires hydration.
2. The same with **`ssr: true`** (prerender list unchanged): the build
   **succeeds**, `biblio-cli build`'s completeness check passes, and all
   pages have **0 scripts and 0 preloads**. React Router still writes its
   client chunks to `dist/client/assets`, unreferenced, and a server bundle
   to `dist/server`, which nothing deploys because `wrangler.jsonc` serves
   only `dist/client`.

## Libraries & Stack

| Candidate | Purpose | License | Maturity | Maintenance | Fit | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| React Router v7 `ssr: true` + `prerender`, no `<Scripts/>` | Static pages | MIT | Stable | Active | Good | Proven in the prototype. No new dependency. |
| Post-build strip of scripts from HTML (Go) | Static pages | n/a | n/a | n/a | Fallback | Works with `ssr: false`, but edits generated HTML after the fact. |
| Separate static renderer (`react-dom/server` script) | Static pages | MIT | Stable | Active | Poor | A second rendering path beside React Router. Rejected (Principle II). |
| `internal/theme` override resolver | Colour overrides | n/a | Shipped (quarterly) | Owned | Good | Reuse the `typesetting` pattern. |

- **Selected (proposed):** `ssr: true` + `prerender` with `<Scripts/>`
  rendered only when hydration is on. `biblio-cli build` then prunes
  `dist/client/assets/*.js` that no prerendered page references.
- **Rejected (with reason):** a separate renderer (two pipelines). Stripping
  HTML after the fact (fragile; it fights the framework instead of
  configuring it).
- **Open questions:** whether `wrangler.jsonc` or the build should also skip
  writing `dist/server` when hydration is off. It's harmless but unused.

## Architecture Patterns

- **Candidate patterns:** progressive enhancement (static HTML first, opt-in
  hydration); build-time page generation for filters (tag and project pages)
  instead of client state.
- **Selected pattern(s) (proposed):**
  - **`site.yaml`: `hydrate: false`** (default `true`, so existing sites
    don't change). `root.tsx` reads it from `content-index.json`. The index's
    `site` object (`internal/index`, `SiteMeta`) carries `name` and
    `description` today and gains `hydrate`. It omits `<Scripts/>` and
    `<ScrollRestoration/>` when false. The React Router config switches to
    `ssr: true` for prerendering. `biblio-cli build` prunes unreferenced
    client JS.
  - **Static `log` home:** with `hydrate: false`, the home route renders the
    full list, newest first, with no form. `prerender()` adds `/tags/<tag>/`
    and `/projects/<project>/` pages, derived from the index (no
    registration step, as today). The filter logic stays in
    `app/content/filters.ts`, shared with the MCP tools.
  - **`site.yaml`: `colors:` block** (proposed name): `bg`, `fg`, `accent`,
    `muted`, each a hex value, plus an optional `dark:` sub-block with the
    same keys. Go resolves it over the preset, as `typesetting.Resolve`
    does, and writes `:root { … }` plus
    `@media (prefers-color-scheme: dark) { :root { … } }`. Validation (hex
    format, the same keys in both modes) happens in Go at `site.yaml`
    validation.
  - **`public/site.css`:** linked from `root.tsx` after `tokens.css`.
    Created empty by `new`, **not** in the scaffold manifest, so `update`
    never touches it. For blog.raindrop.blue, its own build writes the shared
    design-system CSS there.
  - **Page metadata:** `meta` exports add `description` (entry
    `description`, falling back to the first paragraph's plain text, then
    the site description) and a canonical link built from the site's origin
    and the route. The origin isn't in the index today: `new --domain` writes
    it only to `wrangler.jsonc`. `SiteMeta` gains it, read from `site.yaml`
    (new `url` key, pre-filled by `new`) or from `wrangler.jsonc` (see Open
    Questions). `og:*` tags are written only when an entry declares an
    image.
- **Tradeoffs:**
  - `hydrate: false` gives up client-side navigation and the live filter
    form. Plain links are full page loads, which are fast at about 1 KB of
    HTML.
  - A `colors:` block covers the colour tokens. Fonts already exist as
    preset tokens; a font override can follow quarterly's keys if needed.
- **Integration points:** `internal/content` (`site.yaml` schema and
  validation), `internal/theme` (resolver and `tokens.css` writer),
  `internal/cli/build.go` and `dev.go` (regenerate `tokens.css`; prune JS),
  `internal/scaffold` (create `public/site.css`; manifest exclusion),
  `templates/site/log/app/root.tsx`, `routes/home.tsx`, `routes/detail.tsx`
  and `react-router.config.ts`.
- **Data model implications:** `site.yaml` gains `hydrate` (bool),
  `colors` (map, optional `dark`) and possibly `url` (site origin). Entries gain an optional `description`
  (string) and `image` (path) for metadata. `content-index.json` carries the
  new site fields through.

## Existing Codebase Evaluation

- **Relevant modules:** `internal/theme` (`presets.go`, `tokens.go`,
  `typesetting.go`), `internal/content` (`site.yaml`),
  `internal/cli/build.go`, `internal/scaffold/manifest.go`,
  `templates/site/log/*`.
- **Reuse opportunities:** the `typesetting` override resolver and its
  "overrides from content/site.yaml" header comment; quarterly's
  stylesheet-after-tokens wiring; #215's `pageTitle` helper for `meta`.
- **Refactor candidates:** `GenerateTokensCSS` grows an optional dark block.
  `log`'s `react-router.config.ts` becomes conditional on `hydrate`.
- **Replacements required:** none.
- **Code health signals:** full Go unit and integration suite and template
  Vitest suites exist. `log`'s `package-lock.json` fails `npm ci` (out of
  sync on `@emnapi/*`).
- **Conventions to follow:** test-first (Principle VI). Go owns parsing,
  validation and theming (Principle II). Everything goes through
  `biblio-cli` (Principle III). New keys are flat and optional, and the
  defaults keep current behaviour.

## Security & Compliance

- **Threat surface:** smaller with `hydrate: false`: no client JS, and post
  bodies are no longer bundled into a shared asset. `site.css` is
  author-owned static CSS.
- **Data classification:** public site content only.
- **Compliance regimes:** none.
- **Mitigations:** validate `colors` values as hex in Go before they reach
  `tokens.css`, so no CSS injection through `site.yaml`.

## Performance, Reliability & Operations

- **Expected load:** static assets. Per-page weight drops from about 153 KB
  gzipped of JS plus HTML to the HTML alone (about 1 KB) plus CSS.
- **SLOs / SLIs:** none new. A build-time check asserts zero scripts per page
  when `hydrate: false`.
- **Observability:** `biblio-cli build` reports pages prerendered, JS files
  pruned, and whether `tokens.css` overrides were applied.
- **Rollout / migration plan:** the defaults (`hydrate: true`, no `colors`)
  keep existing sites byte-identical. Sites opt in through `site.yaml` and
  pick up template changes with `biblio-cli update`.
- **Rollback plan:** remove the keys from `site.yaml` and rebuild.

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| A future React Router version starts requiring `<Scripts/>` with `ssr: true` + prerender | Low | High | Integration test builds a `hydrate: false` site and asserts zero scripts; pin React Router in the template | Project owner |
| `ssr: true` leaves server output that someone deploys by mistake | Low | Low | `wrangler.jsonc` already serves only `dist/client`; the build may skip or delete `dist/server` | Project owner |
| `update` conflicts on `root.tsx` for sites that customised it | Medium | Medium | The point of `site.css` and `site.yaml` keys is that sites no longer need to customise tracked files | Project owner |
| Colour overrides that fail contrast | Medium | Medium | Out of scope for biblio. The raindrop.blue brand build enforces WCAG AA before writing values. A contrast check in Go is an open question. | Project owner |

## Open Questions

- [ ] Key names: `hydrate` vs `static`; `colors` vs a `theme:` block. — owner
- [ ] Should `biblio-cli build` check contrast for `colors` overrides (WCAG AA), or leave that to the author? — owner
- [ ] Tag and project page URLs: `/tags/<tag>/` and `/projects/<project>/`, or query-free list sections on the home page only? — owner
- [ ] For sites deployed through Cloudflare Workers Builds (Git-connected), should `new` offer to skip `.github/workflows/deploy.yml`? Related to #218. — owner
- [ ] Canonical origin: a new `site.yaml` `url` key (pre-filled by `new --domain`), or derived in Go from `wrangler.jsonc`'s custom-domain route? — owner
- [ ] Do `profile` and `docs` adopt `hydrate` and `colors` in the same release, or only when a site needs them? — owner

## Decision Log

- **2026-11-29** — *Proposed:* add a `hydrate` switch (default on) to the
  `log` type; off means prerendered pages with no client JS. — The pages are
  already complete without hydration (prototype). The driving site needs
  zero JS. — Awaiting project owner
- **2026-11-29** — *Proposed:* implement it with React Router `ssr: true` +
  `prerender`, `<Scripts/>` rendered only when hydrating, and the build
  pruning unreferenced client JS. — Configures the framework rather than
  rewriting its output; the `ssr: false` route fails the build (prototype). —
  Awaiting project owner
- **2026-11-29** — *Proposed:* colour overrides (light and optional dark) in
  `site.yaml`, resolved in Go and written to `tokens.css` on `dev`/`build`.
  — Follows quarterly's typesetting pattern; keeps theming in Go
  (Principle II). — Awaiting project owner
- **2026-11-29** — *Proposed:* an untracked, author-owned `public/site.css`
  linked after `tokens.css`. — Lets a site add styles without editing
  tracked files, so `update` stays conflict-free. — Awaiting project owner
- **2026-11-29** — *Proposed:* page description, canonical link and
  image-gated share tags through `meta` exports. — Completes #215's metadata
  work. — Awaiting project owner
- **2026-11-29** — *Proposed:* drop the `text/markdown` alternate link when
  `mcp_enabled: false`, and regenerate `log`'s `package-lock.json`. — Bug
  fixes found while measuring. — Awaiting project owner

## References

- [003-post-ga-feature-backlog.md](003-post-ga-feature-backlog.md) — bar for new work
- [004-quarterly-site-type.md](004-quarterly-site-type.md) — `site.yaml` overrides and template stylesheet precedent
- Issue #215 — page titles (shipped)
- Issue #218 — deploy workflow pinning (open)
- [React Router: pre-rendering](https://reactrouter.com/how-to/pre-rendering) — `prerender` with and without `ssr`

## Appendix

**Prototype steps** (on a copy of a fresh `log` scaffold, biblio-cli v0.7.1):

```sh
# in app/root.tsx: remove <ScrollRestoration /> and <Scripts /> from <body>
# in react-router.config.ts: ssr: false -> ssr: true
biblio-cli build
grep -c '<script' dist/client/index.html dist/client/posts/*/index.html   # 0 each
```

With `ssr: false` the same edit fails at the SPA fallback step:
`[react-router] SPA Mode: Did you forget to include <Scripts/> in your root
route? Your pre-rendered HTML cannot hydrate without <Scripts />.`
