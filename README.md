# AOL Desktop Gold Help Guides — Jekyll site

This repository contains a GitHub Pages-compatible Jekyll site with 529 articles and four topic categories. It is an independent, unofficial informational resource and must not be presented as AOL's official support website.

## Publish with GitHub Pages
1. Create a repository named `aolglobalacknolwedges.github.io` under the intended GitHub account.
2. Upload the contents of this project to the repository root (not the enclosing folder).
3. In **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for the GitHub Pages build to finish.

The configured canonical site URL is `https://aolglobalacknolwedges.github.io`. Update `url` in `_config.yml` if the repository or domain changes.

## Local preview
Install Ruby and Bundler, then run `bundle install` and `bundle exec jekyll serve`.

## Included
- 529 source-based Markdown articles in `_posts/` grouped into four folders.
- Category source specifications in `_categories/` and published category pages in `category/<category>/index.md`.
- Responsive home page with client-side article search.
- Per-page canonical links, Bing verification meta tag, robots.txt, XML/HTML/RST/Atom sitemaps.
- An above-the-article official product-page CTA on every article.

## Content and identity
Article titles, categories, slugs, permalinks, and article text are retained from the supplied updated article archive. SEO descriptions are generated for each article. The site includes an independence disclaimer; keep it visible. Never collect AOL passwords or verification codes.
