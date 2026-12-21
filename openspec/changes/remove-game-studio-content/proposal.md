# Remove the old game studio content

## Why

Somerled Creative is now an AI research and integrations company. The website project still describes a game studio in many places: the About page, the Projects page and its data, the search description, the new-post template, the agent and writing guides, the old welcome post and unused translations. Visitors would see the wrong business, and agents editing the site follow the old guides and keep writing in the old direction.

In the requester's words:

> A Cadmus task should be created to remove all references to Godot, game development, Polliwog Hop, the leaderboards application, and whatever else may remain from before making this transition to agentic AI research.

## What Changes

- Delete the About page (`content/about.md`) and remove "About" from the main menu. The About content now lives in a section of the home page.
- The projects list (`data/en/projects.yml`) holds only two projects: Cadmus (in development; links to https://cadmus.work/) and Project Sentinel (in development; no link). Polliwog Hop, SCC Leaderboards and the commented-out game examples are removed. The Projects page intro (`content/projects.md`) no longer mentions games or Godot.
- Remove the unused Spanish, French and Portuguese project lists (`data/es`, `data/fr`, `data/pt`) and the multilingual guide (`MULTILINGUAL.md`), along with the commented-out language blocks in `hugo.toml`.
- Delete the old "Somerled Creative Sets Sail" welcome post. Keep its sailboat image (`static/images/posts/scc-sets-sail-cover.jpg`), which the new home page About section reuses.
- Remove the old game cover images (`static/images/projects/project-cover-polliwog-hop.en.png` and any other game covers).
- Rewrite the site search description (`params.description` in `hugo.toml`) for an AI research and integrations company.
- Rewrite the new-post template (`archetypes/posts.md`) and the agent and writing guides (`AGENTS.md`, `WORKFLOW.md`) for a blog about practical AI agent workflows, specs and evaluations. Remove Godot-specific front matter, categories, tags, code examples and wording.
- Remove the YouTube link and the commented-out Steam, App Store and Play Store links. The remaining social links are GitHub, LinkedIn and RSS.
- Out of scope: the new theme and page designs (later requests), and the records of past changes under `openspec/changes/archive/`, which stay as history.

## Capabilities

### New Capabilities
- `site-content`: what the website's content and authoring guides say about the company.

### Modified Capabilities
- `blog-posts`: the old welcome post is deleted instead of kept unpublished.
- `home-page`: the menu no longer includes About, and the social links no longer include YouTube.

## Impact

- The Somerled Creative website (somerled.dev): content pages, project data, site settings, the post template and the repo's agent and writing guides.
- All visitors, and anyone (person or agent) writing posts for the site.
- Related: the request "Redirects for old website addresses" sends the retired About page and welcome post addresses to their new places.
