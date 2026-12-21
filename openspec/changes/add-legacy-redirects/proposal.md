# Redirects for old website addresses

## Why

somerled.dev is being rebuilt as the site of an AI research and integrations company. Several existing addresses go away in the process: the About page, the Archive page, the category pages and the old "Somerled Creative Sets Sail" welcome post. Visitors and search engines following old links would land on an error page. Permanent redirects send them to the right place and preserve search ranking.

In the requester's words:

> Go ahead and add the redirects as a Cadmus task.

## What Changes

- `/about/` redirects permanently to the About section of the home page (`/#about`). The About content now lives on the home page.
- `/archives/` redirects permanently to the blog list (`/posts/`).
- `/categories/` and every page under it redirect permanently to the blog list (`/posts/`). The new site groups posts by tags only.
- `/posts/somerled-creative-sets-sail/` redirects permanently to the blog list (`/posts/`). The post will not be republished.
- The redirects are permanent (HTTP 301) and are configured in Firebase Hosting, so they apply before any page is served.
- Out of scope: addresses that still exist on the new site (`/`, `/posts/`, `/projects/`, `/tags/`, `/search/`, `/index.xml`), the new theme and page designs, and removing the old pages' source files (a separate request).

## Capabilities

### New Capabilities
- `legacy-redirects`: where retired somerled.dev addresses send visitors.

### Modified Capabilities
- None.

## Impact

- The Somerled Creative website (somerled.dev): Firebase Hosting configuration.
- Visitors arriving from old links or search results, and search engines.
- Design reference: the "Site map" page of the website mockup lists these addresses under "Old addresses" with the same destinations.
