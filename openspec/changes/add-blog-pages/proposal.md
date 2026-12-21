# Blog list and post pages

## Why

The blog is the heart of the new somerled.dev. Posts need a list page with search and topics, and a post page that reads well and can carry a title image and any number of images in the text.

In the requester's words:

> The blog post page should be able to accommodate images within the text too. I want to make sure the hugo post template allows for a title image and then 0 or more images to break up the text.
> For the blog post page, let's remove the undulating sea animation but keep the orange glow behind the content as it is now.

## What Changes

- **Blog list** at `/posts/` (title "Blog", line "Notes from our research into getting good results from AI agents."):
  - A search box that searches posts in the page, using the search index Hugo already builds (replacing PaperMod's search script). `/search/` keeps working and shows the same search.
  - Topic filters from post tags ("All posts" plus each tag); each topic opens `/tags/<tag>/`, which shows the same list filtered.
  - An RSS link.
  - Posts newest first as rows: date, title, description and tag pills, on a dark panel. Ten per page, with Older and Newer page links when there are more.
- **Post page** at `/posts/<slug>/`:
  - A "Blog" link back to the list, the title, the description as a lead line, then author, date, reading time and tag pills.
  - **Title image (optional)**: from front matter `cover.image`, `cover.alt` and `cover.caption` (the fields the post template already uses). Shown full width with 24px corners. Without a cover, the page goes straight from the title to the text.
  - **Images in the text (none or many)**: standard Markdown, `![alt text](path "Caption")`. A Hugo image render hook turns each into a figure with its caption (from the title), filling the text column with 14px corners and its own aspect ratio. Hugo generates smaller sizes for narrow screens. A missing alt text produces a build warning.
  - The text sits on a solid dark panel about 70 characters wide: headings, lists, quotes (sunset left rule), inline code, and code blocks in JetBrains Mono with an optional file name and a Copy button that changes to "Copied".
  - An "On this page" list of the post's headings follows the reader down the side on wide screens; it is hidden below 980px.
  - After the text: an author line (logo, "Rick Macdonald", one-line bio), an RSS link, and cards linking the older and newer posts.
  - No moving sea; only the still sunset glow from the theme.
- Update the post template (`archetypes/posts.md`) so new posts include the `cover` fields (left empty) and a `description`.
- Out of scope: the theme, header and footer (request #9) and writing the posts themselves.

## Capabilities

### New Capabilities
- None.

### Modified Capabilities
- `blog-posts`: adds the blog list, topic pages, search and the post page layout.

## Impact

- The Somerled Creative website (somerled.dev): list, taxonomy, search and single post templates, image render hook, post template.
- Readers, and anyone writing posts.
- Design reference (private to the owner; described above): the "Blog" and "Blog post" pages of the website mockup, https://claude.ai/artifact/WNyrpknGTiJzFM4Rdb7qFQ.
