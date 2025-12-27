# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**Take Two** is a Hugo-based static website/blog documenting the Butler family's work in Papua New Guinea (PNG). The site is hosted at `taketwo.tylerbutler.com`.

## Technology Stack

- **Static Site Generator**: [Hugo](https://gohugo.io/)
- **Build Tools**: Gulp (for markdown linting/processing)
- **Theme**: Custom `taketwo` theme (git submodule at `themes/taketwo`)
- **Package Manager**: npm

## Repository Structure

```
taketwo/
├── archetypes/          # Hugo content templates
│   └── default.md       # Default archetype for new content
├── content/             # All site content (markdown files)
│   ├── _index.md        # Homepage content
│   ├── languages/       # Language taxonomy pages (e.g., Waran)
│   ├── people/          # Person taxonomy pages
│   ├── posts/           # Blog posts organized by year
│   │   └── YYYY/        # Year-based directories
│   └── storylines/      # Storyline taxonomy pages
├── data/                # Hugo data files
│   └── people.yaml      # Person aliases/shortcuts
├── layouts/             # Custom Hugo layouts
│   └── shortcodes/      # Custom shortcodes
├── static/              # Static assets (images, etc.)
├── themes/              # Hugo themes (git submodules)
├── config.yaml          # Hugo site configuration
├── gulpfile.js          # Gulp tasks for content processing
└── package.json         # npm dependencies
```

## Content Structure

### Posts
- Location: `content/posts/YYYY/YYYY-MM-DD.md`
- Frontmatter fields: `title`, `date`, `author`
- Example:
  ```yaml
  ---
  title: August 20, 2017
  date: 2017-08-20
  author: William Butler
  ---
  ```

### People Pages
- Location: `content/people/person-slug/_index.md`
- Frontmatter fields: `title`, `role`, `lang_group`, `weight`, `images`, `shortcuts`

### Language Pages
- Location: `content/languages/language-name/_index.md`
- Frontmatter fields: `title`, `province`

## Taxonomies

The site uses custom Hugo taxonomies:
- `languages` - Language groups
- `people` - People referenced in posts
- `places` - Locations mentioned
- `tags` - General tags
- `storylines` - Multi-post narratives

## Shortcodes

### `{{< person "Name" >}}`
Links to a person's taxonomy page. Supports aliases defined in `data/people.yaml`.

### `{{< language "Name" >}}`
Links to a language taxonomy page.

## Development Commands

### Prerequisites
```bash
npm install
```

### Gulp Tasks
```bash
# Run default task (linting)
gulp

# Lint markdown content
gulp lint

# Fix/format content files (date formatting, etc.)
gulp fix
```

### Hugo Commands
```bash
# Build the site
hugo

# Development server with live reload
hugo server

# Build with drafts included
hugo --buildDrafts
```

## Coding Conventions

### File Formatting
Per `.editorconfig`:
- **Default**: UTF-8, tabs, trailing whitespace trimmed, final newline
- **JSON, HTML, YAML, Markdown**: 2-space indentation

### Content Guidelines
- Posts are named with date format: `YYYY-MM-DD.md`
- Dates in frontmatter should be ISO format: `YYYY-MM-DD`
- Use proper Hugo shortcode syntax: `{{< shortcode "arg" >}}`

### Git
- Theme is a submodule at `themes/taketwo` (from `tylerbutler/taketwo_theme`)
- After cloning, initialize submodules: `git submodule update --init --recursive`

## Build Outputs

Generated files are in `.gitignore`:
- `public/` - Hugo build output
- `hugo/public/` - Alternative output directory
- `node_modules/` - npm dependencies

## Key Files for AI Reference

| File | Purpose |
|------|---------|
| `config.yaml` | Site configuration, taxonomies, permalinks |
| `data/people.yaml` | Person alias mappings |
| `gulpfile.js` | Content processing tasks |
| `archetypes/default.md` | Template for new content |
