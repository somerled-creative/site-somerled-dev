# Link previews and search descriptions

## Why

When somerled.dev pages are shared on LinkedIn or elsewhere, they should show a clear title, description and image, and search engines should get accurate descriptions and addresses. Today the share image is a small logo badge and PaperMod provided these tags; the new theme needs its own.

In the requester's words:

> I like your battery use improvement and other recommendations. They may also be created as Cadmus tasks.

## What Changes

- Every page sets its title, a description and a canonical address on www.somerled.dev.
- Every page sets Open Graph and Twitter card tags: title, description, address, site name "Somerled Creative" and an image.
  - Posts use their cover image when they have one, and their description.
  - Other pages, and posts without a cover, use a new default share image: 1200 by 630 pixels, the logo and "Somerled Creative" on the deep-sea background (`#081423`) with the sunset glow.
- Posts also mark their publish and update dates and author for search engines.
- The search engine site map (`/sitemap.xml`) and `robots.txt` keep being generated, and include the new privacy page.
- Out of scope: the theme (request #9), analytics, and writing post descriptions.

## Capabilities

### New Capabilities
- `site-metadata`: titles, descriptions, link previews and search engine files for every page.

### Modified Capabilities
- None.

## Impact

- The Somerled Creative website (somerled.dev): the page head template and a new default share image.
- Anyone who shares or finds the site's pages through LinkedIn or search engines.
