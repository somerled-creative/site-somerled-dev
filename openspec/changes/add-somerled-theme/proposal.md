# New Somerled theme to replace PaperMod

## Why

somerled.dev is being relaunched as the site of an AI research and integrations company, with a new look designed in a mockup and recorded as the "Somerled Creative" design system. PaperMod cannot carry that look. This request builds the shared foundation every page uses: the theme itself, fonts, colours, header, footer, menus and the Not found page. The front page, blog pages, projects page and contact form are separate requests that follow this one.

In the requester's words:

> Replacing PaperMod makes sense. Let's go for it.
> The header navigation should include links to navigate the front page but those links should not be present when viewing a blog post or the blog post archive.
> Also in the header, let's get rid of the "Get in touch" button as it only makes sense on the front page. Then slide the navigation over to the right.
> Let's include loading fonts from the site rather than Google in the spec.
> A designed "Not found" page does need to be created ... with matching branding and a list of "Not found" phrases that lightly hint at the Celtic nautical theme of the brand. A phrase is selected from the list at render time of the 404 page.

## What Changes

- Replace PaperMod with a theme of our own (in `themes/` or `layouts/`), and remove the PaperMod submodule and its `.gitmodules` entry. The site keeps its RSS and search index outputs.
- Visual foundation, one dark theme ("Night"):
  - Background: a vertical gradient `#081423` to `#0b1c31` to `#081423`, with a soft, still orange sunset glow (radial, `#de7034` to transparent) low in the window behind the content on every page. The moving wave background is front page only (separate request).
  - Text: headings `#eaf1f7`, body `#d3dfea`, secondary `#bccbda`, captions `#a9bccf`.
  - Containers: glass cards `rgba(20,42,70,0.72)` with a 1px `rgba(190,212,235,0.18)` border and 24px corners; feature cards `#1b365d` with a `#3d608f` border; inset panels `#081423` with 14px corners.
  - Actions: primary pill buttons `#bd5320` with white text (hover `#a94816`); secondary pill buttons outlined 2px `#8fb0d0`; links `#f3a274` (hover `#ffc7a6`). Pills have 50px corners and are at least 44px tall.
  - Keyboard focus: a 3px `#f3a274` outline, offset 3px, on every link, button and field.
  - Layout: content column at most 1152px wide with 24px side margins; sections have 92px above and 44px below.
- Type: Archivo (variable width and weight) for everything; headings use `font-stretch` 112% to 116%. JetBrains Mono for code. Both are served from the site itself (WOFF2 files with their SIL Open Font License texts), not from Google Fonts.
- Header (sticky, translucent `rgba(8,20,35,0.82)` with blur): the logo and "Somerled Creative" on the left, the menu on the right. No "Get in touch" button.
  - On the home page the menu links to the home page sections: Blog (#blog), What we're building (#building), Our projects (/projects/), About (#about) and Contact (#contact). "About" here is a link to the home page section, not a page.
  - On every other page the menu has only Blog (/posts/) and Our projects (/projects/). The current one is marked with a 2px `#f3a274` underline and `aria-current="page"`. Blog is current on the blog list, tag pages, search and every post.
  - On narrow screens the menu sits on its own row and scrolls sideways.
- Footer: "© <current year> Somerled Creative LLC"; links to Home, Blog, Our projects, Search and Privacy; and LinkedIn, GitHub and RSS.
- Not found page (`404.html`): the logo, a small "Page not found" label, a large heading phrase, the line "The page you asked for isn't here. It may have moved, or the address may be mistyped.", and two buttons: "Go to the home page" (primary) and "Search the blog" (secondary). Because the site is static, a small script picks one phrase at random from the list each time the page loads; with scripts off, the first phrase shows. The phrases:
  1. This page has drifted past the horizon.
  2. Our charts show only open water here.
  3. The tide has taken this page out.
  4. This page sailed for the western isles and never came back.
  5. Nothing here but sea mist.
  6. Even the Lord of the Isles couldn't find this one.
  7. This page has run aground somewhere off Skye.
  8. The selkies must have carried this page away.
  9. The longship left without this page.
  10. You've sailed off the edge of the map.
- Turn off the comments setting; the site has no comment system.
- Respect reduced motion: no animation plays when the visitor asks for less motion.
- Copy rules for anything the theme writes: sentence case, no all-caps labels, no em dashes.
- Out of scope: the content of the front page, blog pages, projects page, contact form, privacy page and link previews (each its own request).

## Capabilities

### New Capabilities
- `site-theme`: the look, fonts, header, footer, menus and Not found page shared by every page.

### Modified Capabilities
- None. Note: request #7 says the main menu has no About item. That still holds for the old About page; the home page menu's "About" here only scrolls to the About section of the home page.

## Impact

- The Somerled Creative website (somerled.dev): theme, layouts, static fonts, `hugo.toml` menus and settings.
- All visitors.
- Design references (private to the owner; everything needed is described above): the website mockup (https://claude.ai/artifact/WNyrpknGTiJzFM4Rdb7qFQ), pages "Front page", "Blog", "Blog post", "Our projects", "Not found", "Privacy notice" and "Site map"; and the "Somerled Creative" design system (https://claude.ai/artifact/9WY9tk4xfKHzLMN6Hiua82) with the tokens and components listed above.
