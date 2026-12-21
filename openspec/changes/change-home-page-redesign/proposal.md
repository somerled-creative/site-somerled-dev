# New front page

## Why

The front page is where somerled.dev introduces Somerled Creative as an AI research and integrations company and leads visitors to the blog. The design is done in the mockup; this request builds it on the new theme (request #9).

In the requester's words:

> For the Somerled Creative website I would like to focus on the ideas of getting good results when working with agentic workflows. I am beginning to envision the direction of Somerled Creative being a research company that investigates practical approaches to integrating AI workflows into software, development, and business workflows both existing and greenfield.
> I like your battery use improvement and other recommendations.

## What Changes

Sections, top to bottom (anchors match the home page menu from request #9):

- **Hero** (`#top`, centred): the logo (up to 168px), then the heading "Somerled" followed by a changing word. The word cycles every 2.8 seconds through Creative, Research, Intelligence, Systems, Labs, Engineering, Workflows, Studio, Insight. The new word slides in from the right while the old one leans out to the left and fades; the space for the word grows or shrinks to fit each word, so the heading stays centred. The change is visual only: the heading's accessible name is always "Somerled Creative". With reduced motion it shows "Somerled Creative" and does not change. Under it: "Building practical integrations with agents." and "Getting an AI agent to do the work is easy. Getting what you actually wanted is the hard part. We build feedback loops that make checking the result as easy as asking for it." Buttons: "Read the blog" (primary, to #blog) and "About us" (secondary, to #about).
- **Recent Blog Posts** (`#blog`): the newest post featured large (cover image or a default graphic, date, title, description), then the next two as rows (date, title, description). A "See all posts" link goes to /posts/. Newest first. With no posts published, the section shows a short line saying posts are coming.
- **What we are investigating**: four items, each a heading and one line: "Describing the goal" (How the way you describe what you want shapes what an agent builds.), "Reaching agreement before the build" (Using written specs so people and agents agree on the work before it starts.), "Breaking work into small steps" (Sizing tasks so agents can finish them and people can check them.), "Evaluating the result" (Measuring what was built against what was wanted, not only whether it runs.).
- **What we're building** (`#building`): a navy feature card for Cadmus: "Ask for a software change in plain English. Agree what it means. Watch it get built." and "Cadmus interviews you about your idea to work out the details, writes it up so AI agents and engineers can build from it, and shows you where it stands until you approve the result. It is in development, and we already use it to make changes to this website." Beside it, a short sample conversation in chat bubbles. A link "See all our projects" goes to /projects/.
- **About Somerled Creative** (`#about`): the sailboat sunset image (`static/images/posts/scc-sets-sail-cover.jpg`, with its Pixabay credit) beside "Somerled Creative is a software company, founded in August 2023 to take on short development and infrastructure contracts." and "Today, we are researching practical ways to bring agentic workflows into software and business processes, and we build tools and integrations that put that research to work."
- **Say hello** (`#contact`): the heading and invitation, with the address support@somerled.dev taken from `hugo.toml`, and the contact form's fields (name, email, message, Send message button). Sending the form is request "Contact form and privacy notice"; until then the form shows the email address instead of sending.
- **Moving sea background** (home page only): a field of dots rolling toward a sunset path, drawn on a canvas behind the page, calming as the visitor scrolls. To save battery it stops when the tab is hidden and when the hero is off-screen, and starts again when it returns. With reduced motion it draws one still frame.
- Out of scope: the header, footer and theme (request #9), the blog pages, the projects page, and sending the contact form.

## Capabilities

### New Capabilities
- None.

### Modified Capabilities
- `home-page`: replaces the interim tagline and welcome text with the new front page.

## Impact

- The Somerled Creative website (somerled.dev): the home page layout and its scripts.
- All visitors.
- Design reference (private to the owner; described above): the "Front page" of the website mockup, https://claude.ai/artifact/WNyrpknGTiJzFM4Rdb7qFQ.
