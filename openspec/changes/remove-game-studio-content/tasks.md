# Tasks: Remove the old game studio content

- [ ] 1. Delete the welcome post `content/posts/2026-06-23-welcome-to-somerled-creative.md` (keep `static/images/posts/scc-sets-sail-cover.jpg`)
- [ ] 2. Remove the About page: delete `content/about.md`, remove the About item from the main menu in `hugo.toml`, and add an About section to `params.homeInfoParams.Content` that reuses the sailboat image and describes the AI research and integrations company
- [ ] 3. Rewrite `data/en/projects.yml` to exactly Cadmus (development, https://cadmus.work/) and Project Sentinel (development, no link); rewrite the `content/projects.md` intro with no games or Godot
- [ ] 4. Remove unused translations: delete `data/es`, `data/fr`, `data/pt` and `MULTILINGUAL.md`, and remove the commented-out language blocks from `hugo.toml`
- [ ] 5. Delete old game cover images `static/images/projects/project-cover-polliwog-hop.en.png` and `static/images/projects/project-cover-placeholder.png`
- [ ] 6. Rewrite `params.description` in `hugo.toml` for an AI research and integrations company; remove the YouTube social icon and the commented-out Steam, App Store and Play Store blocks (keep GitHub, LinkedIn, RSS)
- [ ] 7. Rewrite `archetypes/posts.md`, `AGENTS.md` and `WORKFLOW.md` for a blog about practical AI agent workflows, specs and evaluations, with no Godot or game development front matter, categories, tags, examples or wording; fix the game-studio line in `README.md`
- [ ] 8. Verify: no "Godot"/"game"/"Polliwog"/"Leaderboards" references outside `openspec/changes/archive/` and this change's own files; Hugo build (Docker) succeeds with no `/about/` page, the home page shows only GitHub/LinkedIn/RSS social links, and the Projects page lists only Cadmus and Project Sentinel
