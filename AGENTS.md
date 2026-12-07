# AGENTS.md — orientation for agents working in this repo

Vintage Web Hugo Theme: a nostalgic late-90s/early-2000s Hugo theme with
modern functionality (window chrome, retro palette, Konami easter egg,
galleries, taxonomy support). Published theme — the README is the product
page; the live demo is the `exampleSite` build.

## Build / test / deploy

- Hugo Extended **0.163.0** (pinned in `.github/workflows/hugo.yml`).
- Local preview:
  ```sh
  cd exampleSite && hugo server --themesDir ../..
  ```
- Deploy: push to `master` → Actions builds `exampleSite/` with
  `--minify --cleanDestinationDir --printI18nWarnings --printPathWarnings
  --printUnusedTemplates --panicOnWarning` and deploys to GitHub Pages at
  `madebydia.com/vintage-web-hugo-theme/` (subpath of the user domain).
- **`--panicOnWarning` means ANY Hugo warning fails the build.** Partials
  only count as "used" when reached from the base template, so an "unused
  template" panic can mean a partial isn't wired into baseof, not that it's
  dead — check before deleting.

## Directory map

- `layouts/` — theme templates (`baseof.html`, `single.html`, `list.html`,
  `partials/sidebar.html`, shortcodes incl. `badge.html`).
- `assets/` — theme CSS/JS processed by Hugo.
- `images/screenshot.png` — theme screenshot + og:image default.
- `exampleSite/` — demo content and `exampleSite/hugo.toml` (demo config,
  incl. demo-only params).
- `config.toml` — theme minimum Hugo version (`module.hugoVersion`).
- `theme.toml` — theme gallery metadata.

## Conventions and gotchas (these caused real outages before — keep them)

- **Subpath safety**: the demo deploys under `/vintage-web-hugo-theme/`, and
  `relLangURL`/`relURL` do NOT prepend that subpath. Always build links with
  `.Page.RelPermalink` or concatenate the site base URL. Never hardcode
  root-relative paths in templates or JS (JS gets paths via data attributes).
  Root-relative links 404 on the subpath demo.
- **Taxonomy gotcha**: inside `range` over taxonomies, `.Site.Taxonomies` is
  shadowed — use lowercase `site.Taxonomies` / the taxonomy page's
  `.RelPermalink` (get the taxonomy page via `(index site.Taxonomies ...).Page`).
- **TOML tables**: demo-only params go in `exampleSite/hugo.toml` under their
  own `[params]` table; a param accidentally nested under `[pagination]`
  silently does nothing. Parse the TOML after editing.
- Demo content links must use `{{< ref >}}` or RelPermalink, not root-relative
  markdown links.
- og:image: posts use featured image, everything else falls back to
  `images/screenshot.png`. Footer 88x31 badges are local PNGs generated via
  the badge shortcode — never reintroduce third-party placeholder services.
- Default branch is `master`.
