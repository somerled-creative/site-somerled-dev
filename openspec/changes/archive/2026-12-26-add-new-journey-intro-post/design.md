# Design

## Context

The Somerled Creative website uses Hugo with PaperMod theme. The `content/posts/` directory does not yet exist. The cover image `static/images/posts/scc-sets-sail-cover.jpg` already exists in the repository.

## Goals / Non-Goals

**Goals:**
- Create the directory `content/posts/` and the new post file with exact content from the proposal.
- The post is marked `draft: true` so it does not appear on the live site.

**Non-Goals:**
- Publishing the post or upgrading the Hugo version used by CI.
- Adding new images or modifying the cover image.
- Theme or layout changes.

## Decisions

1. **File path: `content/posts/2027-01-05-somerled-creative-a-new-journey.md`**
   - Matches Hugo's date-prefixed filename convention.
   - The slug `somerled-creative-a-new-journey` is set explicitly in front matter.

2. **Front matter uses only tags, no categories**
   - The proposal explicitly requests tags only (`Announcements`, `Agentic workflows`) and no categories, unlike the current post template.

3. **Cover image references existing asset**
   - Uses `images/posts/scc-sets-sail-cover.jpg` which already exists in `static/images/posts/`. No new image is created or copied.

4. **No PaperMod-specific settings**
   - The proposal states the new theme replaces the current post template, so settings like `showToc`, `disableHLJS`, `disableShare`, `hidemeta`, `searchHidden`, `hideSummary`, `TocOpen`, `comments` are omitted. Only the fields needed for the new theme are included.

5. **Pin Hugo 0.158.0 in CI (engineer follow-up)**
   - Both Firebase Hosting workflows used `hugo-version: "latest"`, a floating tag that can change the build between preview and production. The engineer asked to pin it to Hugo 0.158.0 after the post was implemented.
   - The `peaceiris/actions-hugo` action rejects a `v`-prefixed version string (CI failed on `hugo-version: "v0.158.0"`), so the workflows use the plain value `"0.158.0"`.
   - This is a pin, not an upgrade: no newer Hugo version is adopted, and no other CI step changes. Upgrading the blog to a newer Hugo version is a follow-up change.

## Risks / Trade-offs

- **None identified.** This is a single-file addition with no dependencies or complex logic.

## Open Questions

None.
