# Design: Remove the old game studio content

## Context

The site is a Hugo site on the PaperMod theme, deployed to Firebase Hosting by GitHub
Actions. All company-facing text lives in a small set of files: `hugo.toml` (menu, social
links, description, home page info), `content/` (About, Projects, the welcome post),
`data/en/projects.yml` (project cards), `archetypes/posts.md`, `AGENTS.md`, `WORKFLOW.md`,
`MULTILINGUAL.md`, and `static/images/`. The PaperMod theme is a git submodule at
`themes/paper-mod` and must not be modified.

## Decisions

### 1. About content moves into the home page info block

PaperMod renders `params.homeInfoParams.Content` (raw HTML) on the home page. The About
section is added there as an HTML block: the kept sailboat image
(`/images/posts/scc-sets-sail-cover.jpg`) and a short rewritten "Who we are" paragraph
describing Somerled Creative as an AI research and integrations company, plus links to
`/projects/` and `/archives/`.

The old `content/about.md` text is game-studio copy and cannot be carried over; the new
paragraph uses only facts established by the proposal (small family-run company, agentic
AI research and integrations, a blog about practical AI agent workflows, specs and
evaluations). The team grid with its game-era role descriptions is not ported; it can
return when the home page gets its proper design (out of scope).

### 2. Projects data holds exactly two entries

`data/en/projects.yml` becomes exactly:

- **Cadmus** - `status: development`, `url: https://cadmus.work/`
- **Project Sentinel** - `status: development`, no `url` key (the layout skips the link
  when the key is absent)

No cover images for either project; the layout already renders cards without an `image`
key. Descriptions stay minimal and factual, without inventing features.

### 3. Deletions

- `content/posts/2026-06-23-welcome-to-somerled-creative.md` (the welcome post)
- `content/about.md`
- `data/es/projects.yml`, `data/fr/projects.yml`, `data/pt/projects.yml`
- `MULTILINGUAL.md`
- `static/images/projects/project-cover-polliwog-hop.en.png` and
  `static/images/projects/project-cover-placeholder.png` (old game covers)

Kept: `static/images/posts/scc-sets-sail-cover.jpg` (reused by the home page),
`static/images/team/` (unused for now, but not a game cover).

### 4. hugo.toml edits

- Remove the `About` menu item (weights stay as-is; no renumbering needed).
- Remove the YouTube social icon and the commented-out Steam, App Store and Play Store
  blocks. Remaining: GitHub, LinkedIn, RSS.
- Rewrite `params.description` for an AI research and integrations company.
- Delete the commented-out `[languages.es]`, `[languages.pt]`, `[languages.fr]` blocks.
- Extend `params.homeInfoParams.Content` with the About section (decision 1).

### 5. Authoring guides rewritten, not patched

`archetypes/posts.md`, `AGENTS.md` and `WORKFLOW.md` are rewritten for a blog about
practical AI agent workflows, specs and evaluations: new description/category/tag
defaults, no Godot code examples, no gameplay asset placeholders. The PaperMod front
matter keys (showToc, TocOpen, draft, hidemeta, comments, disableHLJS, disableShare,
hideSummary, searchHidden, cover) are kept because the theme is unchanged. `AGENTS.md`
keeps its structure (role, workflow steps, structural constraints, formatting rules) and
its no-ghostwriting / no-truncation / protected-directories rules; only the game-studio
subject matter changes.

### 6. README

Line 3 calls the site "the internet's first impression of Somerled Creative as a game
development studio". Rewritten to describe the AI research and integrations company, so
the "no references outside openspec/changes/archive/" search scenario holds.

## Verification

- `grep -riE 'godot|polliwog|leaderboards'` (and a "game" sweep) over the repo must match
  only `openspec/changes/archive/` and this change's own proposal/spec files.
- Build with Hugo in Docker (no local binary): `docker run --rm -v "$PWD":/src -w /src
  klakegg/hugo:ext-alpine hugo --gc --minify`, after `git submodule update --init`.
  The build must succeed and `public/about/index.html` must not exist; the home page HTML
  must contain the GitHub/LinkedIn/RSS links and no YouTube link.

## Risks

- The live site's `/about/` and welcome-post URLs will 404 until the separate
  "Redirects for old website addresses" request lands. Accepted: that request is tracked
  separately and explicitly out of scope here.
