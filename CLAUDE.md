# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal website and portfolio for Ashvala Vinay, built with SvelteKit and deployed to GitHub Pages at ashva.la.

## Commands

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run deploy       # Build and deploy to GitHub Pages (gh-pages branch)
npm run lint         # Check formatting and linting
npm run format       # Auto-format code with Prettier
```

## Architecture

**SvelteKit Static Site** using `@sveltejs/adapter-static`. Output goes to `build/` directory.

### Content System

- **Markdown Processing**: `src/lib/markdown.js` uses unified/remark/rehype pipeline to process markdown files with YAML frontmatter
- **MDSvex**: Configured in `mdsvex.config.js` to support `.svelte.md`, `.md`, and `.svx` extensions
- **Blog Posts**: Stored in `src/blog_posts/`, served via dynamic route `src/routes/blog/[slug].svelte`
- **Portfolio Items**: Stored in `src/portfolio/`, served via `src/routes/portfolio/[portfolioslug].svelte`

### Route Structure

- `/` - Homepage with bio and publications list
- `/blog` - Blog listing and individual posts
- `/portfolio` - Portfolio listing and individual items
- `/cv` - Resume/CV page
- `/publications` - Publications page

### Key Dependencies

- **sveltestrap**: Bootstrap components for Svelte
- **pdfjs-dist**: PDF rendering for publication previews
- **dayjs**: Date formatting
- **rehype-highlight**: Syntax highlighting in markdown

### Static Assets

Located in `static/` - includes profile images and PDF publications in `static/pdfs/`.

## Deployment

Deploy script builds the site, creates `CNAME` file for custom domain (ashva.la), adds `.nojekyll` to prevent Jekyll processing, and pushes to `gh-pages` branch.
