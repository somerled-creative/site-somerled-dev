# Add the "Somerled Creative, a new journey" post as a draft

## Why

The relaunched somerled.dev needs an introductory post that explains the company's mission, its move into practical research on AI agent workflows, and the projects it is building. The old game studio welcome post has been deleted (request #7). This request adds the new introduction as a draft, so the owner can review it on a local build and publish it when the new site launches. It is also a test of the Cadmus pipeline on a one-file change.

In the requester's words:

> I would like to create a new blog post for my Somerled Creative website. The blog post should be an introductory blog post explaining the mission of Somerled Creative, the direction we are moving in, and the projects we are currently working on.
> Somerled is in my family tree so I feel a familial connection. Apart from that, Somerled represents what I want from this business in that Somerled means Summer Sailor or Summer Traveler (hence the nautical theme) and I hope that Somerled will eventually be a self-sustaining business entity that supports itself and the people who work for it.

## What Changes

- Add one file, `content/posts/2027-01-05-somerled-creative-a-new-journey.md`, with exactly the content below (front matter and body), with `draft: true`.
- The cover uses the existing image `static/images/posts/scc-sets-sail-cover.jpg`; no new images.
- Pin the Hugo version used by CI to `0.158.0` in both Firebase Hosting workflows (engineer follow-up after implementation; this is a pin, not a version upgrade). The `peaceiris/actions-hugo` action requires the plain version string without a `v` prefix.
- The post uses tags only (no categories) and leaves out the "Devlog #" title format and PaperMod-specific settings from the current post template, which the new theme (request #9) replaces.
- Out of scope: publishing the post, any theme or layout change, the post template itself, and the other planned posts.

The file content, exactly:

```markdown
---
title: "Somerled Creative, a new journey"
date: 2027-01-05T09:00:00-07:00
description: "Who we are, what we do and why we started: Somerled Creative's move into practical research on AI agent workflows, and the projects we're building."
slug: "somerled-creative-a-new-journey"
tags: ["Announcements", "Agentic workflows"]
author: ["Somerled Creative"]
draft: true
cover:
  image: "images/posts/scc-sets-sail-cover.jpg"
  alt: "A sailboat on calm water under an orange sunset sky"
  caption: "Photo via Pixabay"
---

Somerled Creative started in August 2023 as a small software company taking on
short development and infrastructure contracts. Today we have a different focus:
researching practical ways to bring AI agents into software, development and
business processes, and building the tools that come out of that research.

This first post explains where the name comes from, what we're working on and
what you can expect to read here.

## Why "Somerled"

Somerled appears in our founder's family tree. He was a twelfth-century
Lord of the Isles, and his name is usually translated as "summer sailor" or
"summer traveler". That's where our nautical look comes from.

The name also says what we want this business to become: a ship that can make
its own way. Our hope is that Somerled Creative grows into a self-sustaining
company that supports itself and the people who work for it.

## What we're working on

Getting an AI agent to do the work is easy. Getting what you actually wanted
is the hard part. An agent will build exactly what it's told, and most of us
describe less than we think we do.

So our research focuses on the steps around the code:

- **Describing the goal.** How the way you describe what you want shapes what
  an agent builds.
- **Reaching agreement before the build.** Using written specs so people and
  agents agree on the work before it starts.
- **Breaking work into small steps.** Sizing tasks so agents can finish them
  and people can check them.
- **Evaluating the result.** Measuring what was built against what was
  wanted, not only whether it runs.

We look at this for systems that already exist and for ones built from scratch,
because most businesses have both.

## What we're building

### Cadmus

Cadmus is our main project. It lets someone ask for a software change in plain
English, agree on what it means and watch it get built.

Cadmus interviews you about your idea to work out the details, writes it up as a
spec that AI agents and engineers can build from, and shows you where it stands
until you approve the result. Engineers answer any open questions, agents do the
building, and at least one person reviews the work before it ships.

Cadmus is still in development, and we already use it to make changes to this
website. This post reached the site the same way.

### Project Sentinel

Project Sentinel is a market research assistant we're building for our own use.
It gathers price data and writes short research notes. Every note is stored with
the data and the AI model behind it, and can't be edited afterwards, so any
conclusion can be traced back to where it came from.

## What you'll find here

This blog is where we share what we learn. The next posts cover:

- **Building with agents:** whether writing code by hand is still the productive
  way to make software, and why plain language is becoming the language of
  software development.
- **Building with constraints:** why your ability to describe what you want
  shapes what gets built.
- **Building with specs:** how we use OpenSpec to guide agentic work and break
  it into manageable pieces.
- **Evaluations:** how to check whether what was built is what you wanted.

If any of this is useful to you, or you'd like to talk about working together,
we'd be glad to hear from you. You can follow along through the RSS feed.
```

## Capabilities

### New Capabilities
- None.

### Modified Capabilities
- `blog-posts`: adds the introductory post as an unpublished draft.

## Impact

- The Somerled Creative website (somerled.dev): one new post file under `content/posts/`.
- CI: the Hugo version in `.github/workflows/firebase-hosting-pull-request.yml` and `.github/workflows/firebase-hosting-merge.yml` is pinned from `latest` to `0.158.0`.
- No visible change on the live site until the owner publishes the post.
