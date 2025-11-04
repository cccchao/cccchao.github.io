# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **compiled output directory** for a Hexo static blog, deployed to GitHub Pages at https://cccchao.github.io/.

**Important:** This repository contains pre-generated HTML, CSS, and JavaScript files. The Hexo source files (markdown posts, configuration, themes) are maintained separately and not included in this repository.

## Technology Stack

- **Hexo 5.4.0** - Static site generator
- **NexT Theme 7.8.0** - Using "Gemini" scheme variant
- **Languages:** Traditional Chinese (zh-TW)
- **Deployment:** GitHub Pages (direct HTML serving)

## Hexo Workflow

Since this is the output directory, the typical workflow is:

1. **Edit source** (in separate Hexo source repository)
2. **Generate site:** `hexo generate` or `hexo g`
3. **Deploy:** `hexo deploy` or manually push generated files to this repository

If you need to regenerate the site, you must work with the Hexo source directory (which contains `_config.yml`, `source/` folder with markdown posts, and theme files).

## Repository Structure

```
/
├── index.html              # Homepage
├── 2021/04/23/.../         # Blog posts organized by date (YYYY/MM/DD/slug/)
├── css/main.css            # Theme styles (2,558 lines, uses CSS variables)
├── js/                     # Frontend JavaScript modules
│   ├── next-boot.js        # Theme initialization
│   ├── motion.js           # Animation engine
│   ├── utils.js            # DOM utilities
│   ├── local-search.js     # Client-side search
│   └── algolia-search.js   # Algolia integration
├── lib/                    # External libraries (Velocity.js, Anime.js, Font Awesome)
├── images/                 # Assets (avatar, logos, icons)
├── tags/                   # Tag archive pages
├── categories/             # Category archive pages
└── archives/               # Time-based archives
```

## Key Architecture Points

### Configuration

Site configuration is embedded in each HTML page as inline JavaScript:

```javascript
var CONFIG = {
  scheme: "Gemini",
  version: "7.8.0",
  sidebar: { position: "right", display: "post" },
  motion: { enable: true },
  // ... more settings
};
```

To modify these settings, edit the Hexo source `_config.yml` and theme configuration files, then regenerate.

### NexT Theme System

- **Schemes:** Supports Muse, Pisces, Gemini (currently active)
- **Scheme files:** `/js/schemes/muse.js` and `/js/schemes/pisces.js` handle scheme-specific JavaScript
- **Theme switching:** Changes require regeneration from source

### Animation System

The site uses two animation libraries:
- **Velocity.js** (`/lib/velocity/`) - For smooth DOM animations
- **Anime.js** (`/lib/anime.min.js`) - For timeline-based animations
- Controlled via `motion.js` module with transitions configured in CONFIG

### Search Implementation

Dual search support (configured but may not be fully active):
- **Local search:** XML-based, client-side (`local-search.js`)
- **Algolia:** Cloud-based search service (`algolia-search.js`)

## Common Operations

### Making Content Changes

1. Edit markdown files in Hexo source directory
2. Run `hexo generate` to rebuild
3. Push updated files to this repository

### Changing Theme Settings

1. Edit `_config.yml` (site config) or `themes/next/_config.yml` (theme config) in source
2. Run `hexo generate`
3. Deploy updated files

### Adding New Features

Since this is compiled output, JavaScript/CSS modifications should be made to theme source files in the Hexo source repository, not directly to these generated files.

## Deployment Branch

Current feature branch: `claude/init-project-011CUn1z8tiq5t8zpi1qbRir`

When pushing changes:
- Use `git push -u origin <branch-name>`
- Branch names must start with `claude/` and match the session ID

## Blog Content Structure

- **Date-based URLs:** Posts are organized as `/YYYY/MM/DD/post-slug/index.html`
- **Tags:** 資安 (Information Security), PHP
- **Categories:** PHP
- **Language:** Traditional Chinese throughout
