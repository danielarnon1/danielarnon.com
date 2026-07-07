# Architecture Notes (for future maintainers, human or AI)

## What this is

An academic personal website for Daniel Arnon, built on
[Hugo Blox Kit](https://github.com/HugoBlox/hugo-blox-builder) (the actively-maintained successor
to the older "Wowchemy"/"Academic" Hugo themes), starting from the official `academic-cv` template.
Content model, config schema, and blocks all come from that upstream kit — this repo customizes
content and a few config values, not the framework itself.

## Stack

- Hugo Extended (Go static site generator) + Hugo Modules (the theme is pulled in as a Go module
  dependency declared in `go.mod` / `go.sum`, not vendored or git-submoduled)
- Tailwind CSS v4 (via the `@tailwindcss/cli`, invoked by Hugo's `css.TailwindCSS` function —
  requires the `tailwindcss` binary reachable on `PATH`, which `npm install` provides in
  `node_modules/.bin`)
- Pagefind for full-text search indexing (built after Hugo, into `public/pagefind/`)
- GitHub Actions → GitHub Pages for CI/CD (`.github/workflows/deploy.yml`)

## Content model

- `content/_index.md` — homepage, built from reusable "blocks" (`resume-biography-3`, `markdown`,
  `collection`). This is the single source for the hero bio and publications.
- `data/authors/me.yaml` — the one file holding bio, education, experience, awards, languages,
  skills, and profile links. The homepage and `content/experience.md` both read from this file via
  the author-profile blocks — don't duplicate this data elsewhere.
- `content/publications/<slug>/index.md` — one folder per publication. `publication_types` must be
  one of the CSL-ish vocabulary the theme recognizes: `article-journal`, `chapter`, `book`,
  `report`, `article` (used here for preprints/working papers), `paper-conference`, `thesis`,
  `patent`. See `modules/blox/i18n/en.yaml` (`pub_*` ids) for the authoritative list if extending.
  **Published vs. working papers**: the homepage and `content/publications/_index.md` filter a
  `collection` block on `publication_type: article-journal` for "Published Papers" (only journal
  articles), and hand-list "Working Papers" as a plain title + co-author markdown list (no journal,
  no date — these are unpublished manuscripts, so a citation-style date would be misleading). Book
  chapters, technical reports, and the book-in-progress exist as pages but are intentionally not
  surfaced in either homepage list — only reachable via their direct URL or a future dedicated
  section.
- `content/projects/<slug>/index.md` — data projects and software (e.g. the Political Terror
  Scale, where Daniel Arnon is co-Executive Director).
- `content/teaching.md`, `content/experience.md` — plain landing pages with hand-written Markdown
  or resume blocks; not auto-generated.
- There is no talks/events section — it was removed at the owner's request. If reintroduced, the
  `events` content type ships with the upstream kit (`content/events/<slug>/index.md`) and a
  `collection` block with `filters.folders: [events]` can surface it again.

## Design system

Rather than hand-rolled CSS, this site uses the theme's built-in **"Coffee" theme pack**
(`config/_default/params.yaml` → `hugoblox.theme.pack: coffee`), a warm mocha/cream (light) and
espresso (dark) palette that ships with the kit and supports the built-in dark-mode toggle. There
is deliberately no custom `assets/css/custom.css` override — the stock pack already satisfies the
"warm, non-clinical, accessible" brief. If you need to adjust colors, prefer overriding
`hugoblox.theme.colors` / `colors_light` / `colors_dark` in `params.yaml` over writing new CSS.

## The GaryKing.org/mysite integration

Two small, optional, user-toggleable features live outside the normal theme config, since they
aren't part of upstream Hugo Blox Kit:

- `layouts/_partials/hooks/head-end/mysite-discovery.html` — an invisible `<meta name="generator">`
  tag plus a homepage-only `schema.org` Person JSON-LD block, gated by `params.mysite.discovery`.
- `layouts/_partials/hooks/footer-start/mysite-credit.html` — a small right-aligned "Created using
  GaryKing.org/mysite" footer line, gated by `params.mysite.credit`.

Both read booleans from a top-level `mysite:` block at the bottom of
`config/_default/params.yaml`. These hook directories (`head-end`, `footer-start`) are read
directly off disk by the theme's `get_hook` function (`os.ReadDir`), so files placed there are
picked up automatically without any module-mount configuration.

## Known simplifications / things NOT done

- **No forced light-mode.** An earlier draft spec called for disabling the dark-mode toggle
  entirely; this build keeps it, since the Coffee pack's dark variant is well-designed and the
  toggle is a first-class, well-tested feature of the current theme.
- **No bespoke tab-filtered publications JS or "See Also" auto-linking.** These were described in
  an early architecture brief written against an older, since-superseded theme generation. The
  current kit's `collection` block (with `featured_only`, `folders`, and `view: citation`) covers
  the same need — filtering/grouping publications — without hand-written JavaScript to maintain.
- **Co-author names are plain text unless they have a `data/authors/<slug>.yaml` entry.** No
  automated web lookup was performed to resolve co-author homepages (see `UPDATING.md`).
- **No profile photo yet.** `data/authors/me.yaml` has no `avatar`; the biography block gracefully
  omits the avatar image when none is found at `assets/media/authors/me.*`. Add one and it appears
  automatically — no template changes needed.
