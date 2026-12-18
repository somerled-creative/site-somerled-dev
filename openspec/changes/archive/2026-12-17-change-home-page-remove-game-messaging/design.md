# Design: Tidy up the home page while moving away from games

## Context

The site is a Hugo site (PaperMod theme) deployed to Firebase Hosting. The front page
copy lives entirely in `params.homeInfoParams.Content` in `hugo.toml`: an HTML block
with the logo, site name and tagline, followed by a welcome paragraph. The only post,
"Somerled Creative Sets Sail" (`content/posts/2026-06-23-welcome-to-somerled-creative.md`),
is currently published (`draft: false`).

## Decisions

1. **Unpublish via `draft: true`.** Hugo's `buildDrafts = false` (already set in
   `hugo.toml`) means a draft post is excluded from the front page, Archive, Search
   index, RSS feed, and tag/category pages in one change, while the file stays in the
   project for later republishing. No deletion, no content move, no theme changes.

2. **Edit the copy in place in `hugo.toml`.** The tagline and welcome text are inside
   the triple-quoted `Content` value of `params.homeInfoParams`. Replace only the
   tagline `<p>` text and the welcome paragraph; keep the logo `<img>`, the site-name
   `<h1>`, and all surrounding HTML (inline styles, structure) byte-for-byte so the
   layout is unchanged.

3. **Exact wording from the proposal.** The spec requires the new strings verbatim:
   - Tagline: `Software projects and the stories behind them`
   - Welcome: `Ahoy! And welcome to Somerled Creative. We're documenting the projects we're working on here. Read on to get a behind-the-scenes look at what we're building.`

4. **Out of scope, untouched:** About page, Projects page, `params.description`,
   menus, social icons, and the post body (only its `draft` flag changes).

## Verification

- `hugo` build (Docker image if no local binary) must succeed with the draft excluded:
  no `index.xml` entry, no archive/search/tag/category page referencing the post.
- Grep the built front page for the new tagline and welcome text, and confirm no
  "Developing Games" / "creating games" wording remains on it.
