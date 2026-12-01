# puleen.ca

My personal blog, published free with GitHub Pages at https://www.puleen.ca.

## Writing a post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, e.g. `2026-12-05-why-i-blog.md`.
2. Start it with:

   ```markdown
   ---
   title: Why I blog
   tags: [writing]
   ---

   Your post, in Markdown.
   ```

3. Commit and push to `main`. GitHub builds and publishes it in a minute or two.

The post's address comes from its title: `https://www.puleen.ca/why-i-blog/`.
Put images in `assets/images/` and use `![description](/assets/images/photo.jpg)`.
Unfinished posts go in `_drafts/` (never published).

## What's where

| Path | What it is |
| --- | --- |
| `_posts/` | Blog posts |
| `index.html` | Home page (intro + 5 most recent posts) |
| `blog.html` | List of all posts |
| `_layouts/` | Page templates |
| `assets/style.css` | The look (Bear Blog style, matching puleen.com) |
| `_config.yml` | Site title, description, links |
| `CNAME` | Custom domain (`www.puleen.ca`) |

Automatic extras: RSS feed at `/feed.xml`, `sitemap.xml`, and SEO/social tags.

## One-time setup

1. GitHub → this repo → **Settings → Pages** → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. At your DNS provider for puleen.ca:
   - `CNAME` record: `www` → `puleen.github.io`
   - `A` records for `@` (apex): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - If DNS is on Cloudflare, set these to **DNS only** (grey cloud) until GitHub issues the HTTPS certificate.
3. Back in **Settings → Pages**, confirm the custom domain shows `www.puleen.ca` and tick **Enforce HTTPS** once it's available.

## Preview locally (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
