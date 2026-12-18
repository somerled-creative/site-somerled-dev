# Tidy up the home page while moving away from games

## Why

Somerled Creative is no longer working on games and wants to blog about the projects the company is working on. The home page still shows game-studio messaging (tagline "Developing Games for Fun and Profit", a welcome paragraph about creating games) and lists the only post, "Somerled Creative Sets Sail" (content/posts/2026-06-23-welcome-to-somerled-creative.md), which describes the game studio. As a quick interim step before a fuller refresh, the owner wants the old post unpublished and the front-page wording made neutral so visitors don't see game messaging.

In the requester's words:

> I'm not working on games anymore. I would like to blog about the projects that my company is working for. Well, just for now, lets remove the blog post so it doesn't display on the front page anymore.

## What Changes

- Unpublish the "Somerled Creative Sets Sail" post (e.g. mark it as a draft) so it no longer appears on the front page, Archive, Search, RSS feed, tag or category pages. Keep the file in the project; do not delete it.
- Change the home page tagline from "Developing Games for Fun and Profit" to "Software projects and the stories behind them".
- Change the home page welcome text to: "Ahoy! And welcome to Somerled Creative. We're documenting the projects we're working on here. Read on to get a behind-the-scenes look at what we're building."
- Keep the logo, site name, main menu and social links (YouTube, GitHub, LinkedIn, RSS) unchanged.
- Out of scope: the About page, the Projects page, and the site meta description (params.description, which still says "Godot game development technical documentation and devlog"). These will be follow-up requests. No new posts are added; the front page will list no posts until one is published.

## Capabilities

### New Capabilities
- `home-page`: what the site's front page shows to visitors.
- `blog-posts`: which posts are published on the site.

### Modified Capabilities
- None.

## Impact

- The Somerled Creative website (somerled.dev): front page wording (homeInfoParams in hugo.toml) and the publish state of the welcome post.
- All site visitors.
