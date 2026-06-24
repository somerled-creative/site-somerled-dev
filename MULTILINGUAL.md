# Multi-Lingual Setup Guide

Your site now supports **4 languages**: English, Spanish, Portuguese, and French.

## How It Works

Hugo automatically serves the correct language version based on the URL path:

- **English (default):** `https://www.somerled.dev/`
- **Spanish:** `https://www.somerled.dev/es/`
- **Portuguese:** `https://www.somerled.dev/pt/`
- **French:** `https://www.somerled.dev/fr/`

## Data Files Structure

Projects data is now organized by language:

```
data/
├── en/
│   └── projects.yml    ← English projects
├── es/
│   └── projects.yml    ← Spanish projects (Español)
├── pt/
│   └── projects.yml    ← Portuguese projects (Português)
└── fr/
    └── projects.yml    ← French projects (Français)
```

Hugo automatically serves the correct file based on the current language. You access it the same way in templates: `.Site.Data.projects`

## Managing Projects in Multiple Languages

### Adding a New Project

Add the same project to all 4 language files with translated content:

**English** (`data/en/projects.yml`):
```yaml
- name: My Awesome Game
  description: An exciting 2D platformer with unique mechanics.
  status: published
  tech:
    - Godot 4.3
    - GDScript
  image: /images/projects/my-game-cover.png
  url: https://mygame.com
```

**Spanish** (`data/es/projects.yml`):
```yaml
- name: Mi Juego Increíble
  description: Un emocionante juego de plataformas 2D con mecánicas únicas.
  status: published
  tech:
    - Godot 4.3
    - GDScript
  image: /images/projects/my-game-cover.png
  url: https://mygame.com
```

**Portuguese** (`data/pt/projects.yml`):
```yaml
- name: Meu Jogo Incrível
  description: Um emocionante jogo de plataforma 2D com mecânicas únicas.
  status: published
  tech:
    - Godot 4.3
    - GDScript
  image: /images/projects/my-game-cover.png
  url: https://mygame.com
```

**French** (`data/fr/projects.yml`):
```yaml
- name: Mon Jeu Génial
  description: Un jeu de plateforme 2D passionnant avec des mécaniques uniques.
  status: published
  tech:
    - Godot 4.3
    - GDScript
  image: /images/projects/my-game-cover.png
  url: https://mygame.com
```

### What to Translate

✅ **Always translate:**
- Project `name`
- Project `description`

❌ **Don't translate:**
- `status` (keep as: `published`, `development`, `beta`, `archived`)
- `tech` (keep technical terms in English)
- `image` (same image path for all languages)
- `url` (use the official project URL)

## Content Pages (Posts, About, etc.)

To create multi-lingual content pages, use language suffixes:

```
content/
├── about.md           ← English version
├── about.es.md        ← Spanish version
├── about.pt.md        ← Portuguese version
├── about.fr.md        ← French version
├── posts/
│   ├── 2026-06-23-post.md     ← English
│   ├── 2026-06-23-post.es.md  ← Spanish
│   ├── 2026-06-23-post.pt.md  ← Portuguese
│   └── 2026-06-23-post.fr.md  ← French
```

## Language Switcher

PaperMod automatically adds a language switcher to the header menu. Users can click to switch between languages.

## Testing Locally

Test each language version:

```bash
hugo server --buildDrafts

# Then visit:
# http://localhost:1313/       (English)
# http://localhost:1313/es/    (Spanish)
# http://localhost:1313/pt/    (Portuguese)
# http://localhost:1313/fr/    (French)
```

## Status Badge Translations

The status badges automatically display in the correct language based on the Hugo template's `{{ .status | title }}` function:

- **English:** Published, Development, Beta, Archived
- **Spanish:** Published, Development, Beta, Archived (badges stay in English for consistency)
- **Portuguese:** Published, Development, Beta, Archived
- **French:** Published, Development, Beta, Archived

If you want to translate the status badges themselves, you would need to create an i18n translation file.

## Notes

- English is the default language (no `/en/` prefix in URLs)
- All other languages use subdirectory URLs (`/es/`, `/pt/`, `/fr/`)
- Images and static assets are shared across all languages
- Each language has its own navigation menu with translated labels
