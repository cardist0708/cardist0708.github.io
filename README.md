# Snacky Uncle

A friendly English blog about Korean convenience store snacks, cold beer, and everyday local eats.
Published with GitHub Pages (Jekyll) at **https://cardist0708.github.io**

## Adding a new post

Create a Markdown file in `_posts/` named:

```
_posts/YYYY-MM-DD-your-post-slug.md
```

with front matter like this:

```yaml
---
layout: post
title: "Your English title here"
date: 2026-12-30 09:00:00 +0900
categories: [Snacks]        # one of: Snacks, Beer, Local Eats
description: "One sentence summary shown on the home page and search results."
---
```

Then write the post body in Markdown below the second `---` and push to `main`.
GitHub Pages rebuilds the site automatically in about a minute.

- Categories in use: `Snacks`, `Beer`, `Local Eats` (each has a page under `/categories/`).
- URLs look like `/2026/12/28/korean-convenience-store-snacks/` and come from the file name.
- Keep the author as **Snacky Uncle** only — no personal details.
- Do not add a Korean summary to the English posts.

## Files

- `_config.yml` — site settings, plugins (seo-tag, feed, sitemap)
- `_layouts/` — `default`, `home`, `post`, `page`, `category`
- `_includes/` — head (SEO/meta), header, footer, post card
- `assets/css/style.css` — theme
- `index.html` — home page
- `about.md` — about page (`/about/`)
- `categories/` — Snacks, Beer, Local Eats category pages
- `robots.txt`, `404.html`
