# Somerled Creative - Content Workflow

## Creating a New Blog Post

### Option 1: Using Hugo Archetype (Recommended)
```bash
hugo new posts/YYYY-MM-DD-your-post-title.md
```

This will create a new post in `content/posts/` with the correct frontmatter template from `archetypes/posts.md`.

### Option 2: Manual Creation
Create a new file in `content/posts/` following the naming pattern: `YYYY-MM-DD-title-in-kebab-case.md`

## Frontmatter Template

Every post should use this YAML frontmatter structure:

```yaml
---
title: "Devlog #X: [Punchy, Action-Oriented Title]"
date: YYYY-MM-DDTHH:MM:SSZ
description: "A highly concise, technical summary of the Godot implementation or architecture for SEO and preview text."
slug: "devlog-x-descriptive-slug"
categories: ["Devlog", "Godot Architecture", "Technical Documentation"]
tags: ["Godot", "GDScript", "GDExtension", "Cpp", "GitHub"]
author: ["Somerled Creative"]
# PaperMod Theme Optimization
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
cover:
  image: "images/devlog-x-cover.png"
  alt: "Technical breakdown, editor screenshot, or gameplay capture"
  caption: "Somerled Creative Devlog Visual"
  relative: false
---
```

## Image Management

- Store all post images in `static/images/`
- Reference them in markdown as: `![alt text](images/your-image.png)`
- Cover images should follow the naming pattern: `devlog-X-cover.png`

## Local Development

### Start Hugo Development Server
```bash
hugo server --buildDrafts
```

Access the site at: `http://localhost:1313/`

### Build for Production
```bash
hugo --gc --minify --environment prod
```

Output directory: `public/`

## Publishing Workflow

1. Create your post with `draft: true`
2. Test locally with `hugo server --buildDrafts`
3. When ready to publish, change `draft: false`
4. Commit and push to `main` branch
5. GitHub Actions will automatically build and deploy to Firebase

## Code Block Syntax Highlighting

Use fenced code blocks with language identifiers:

- `gdscript` for GDScript code
- `cpp` for C++ code
- `bash` for terminal commands
- `json` for JSON configuration

Example:
\`\`\`gdscript
extends Node2D

func _ready():
    print("Hello from Godot!")
\`\`\`

## Markdown Structure

- Never use H1 (`#`) in post body - the title is handled by frontmatter
- Use H2 (`##`) for major sections
- Use H3 (`###`) for subsections

## Asset Placeholders

When you need to add screenshots/videos later:

```markdown
<!-- ASSET: Insert [Gameplay Video / Editor GIF] here to demonstrate X mechanism -->
```

## Troubleshooting

### Build fails locally
```bash
hugo --verbose
```

### Check configuration
```bash
hugo config
```

### Clear cache and rebuild
```bash
hugo --gc --minify
```
