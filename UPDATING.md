# Updating Your Website

This site is built with [Hugo Blox Kit](https://hugoblox.com/). Everything you'll ever need to
change lives in plain text/Markdown files under `content/` and `data/`. You do not need to touch
any code.

## Adding a paper

1. Create a new folder under `content/publications/`, e.g. `content/publications/my-new-paper/`.
2. Inside it, create `index.md`. Copy the front matter from any existing publication (e.g.
   `content/publications/the-enduring-influence-of-religion-on-senators-legislative-b/index.md`)
   and edit the `title`, `authors`, `date`, `publication_types`, and `publication` fields.
3. Set `publication_types` to `["article-journal"]` for a published journal article, or `["article"]`
   for a working paper — this determines whether it shows under "Published Papers" or "Working
   Papers".
4. Set `featured: true` if you want it to appear in the "Featured Publications" grid on the
   homepage (keep this to 3–4 papers).
5. **Working papers** are listed on the homepage and Publications page as a plain title + co-author
   list (no journal/date), written directly into the `Working Papers` markdown block in
   `content/_index.md` and `content/publications/_index.md` — add a new bullet line in both places
   when you add a working paper.
6. Commit and push — the site rebuilds automatically.

## Updating your bio, education, awards, or research areas

All of this lives in one file: `data/authors/me.yaml`. Open it and edit the relevant section
(`bio`, `education`, `experience`, `awards`, `interests`, `languages`, `skills`). The homepage and
Experience page pull directly from this file.

## Adding your photo

Add an image file named `me.jpg` (or `.png`) to `assets/media/authors/` — it will automatically
appear as your homepage avatar. No other changes needed.

## Updating your CV

Replace `static/uploads/resume.pdf` with your latest CV, keeping the same filename. The
"Download CV" button on the homepage always points to this file.

## Updating teaching, projects, or data entries

- **Teaching**: edit `content/teaching.md` directly (plain Markdown list).
- **Data & Projects** (e.g. the Political Terror Scale): edit or add folders under
  `content/projects/`.

## Turning the footer credit / directory listing on or off

In `config/_default/params.yaml`, find the `mysite:` block near the bottom and set `credit` and/or
`discovery` to `true` or `false`.

## Previewing changes before publishing

Run `hugo server` from the project root and open the local address it prints. The site rebuilds
live as you edit files.

## A note on auto-resolved links

Co-author names that don't match an entry in `data/authors/` are displayed as plain text (not
linked). If you'd like a co-author's name to link to their homepage, add an entry for them in
`data/authors/<their-slug>.yaml` (copy the structure of `me.yaml`, minus the `is_owner` fields).
