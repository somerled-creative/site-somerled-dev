# Tasks: Tidy up the home page while moving away from games

## 1. Unpublish the "Somerled Creative Sets Sail" post
- [x] Set `draft: true` in `content/posts/2026-06-23-welcome-to-somerled-creative.md` frontmatter (keep the file; change nothing else in it)

## 2. Neutral front-page tagline
- [x] In `hugo.toml` under `[params.homeInfoParams]`, replace the tagline text "Developing Games for Fun and Profit" with "Software projects and the stories behind them", keeping the surrounding HTML intact

## 3. Neutral welcome text
- [x] In `hugo.toml` under `[params.homeInfoParams]`, replace the welcome paragraph with exactly: "Ahoy! And welcome to Somerled Creative. We're documenting the projects we're working on here. Read on to get a behind-the-scenes look at what we're building."

## 4. Verify
- [ ] Build the site (hugo, via Docker if no local binary) and confirm: build succeeds; the post is absent from the front page, index.xml, archive, search index, tag and category pages; the new tagline and welcome text appear on the front page; no game messaging remains on the home page
