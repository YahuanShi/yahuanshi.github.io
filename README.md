# Yahuan Shi | Personal Homepage
## Repository Structure

- index.html --> Home page
- cv.html --> Curriculum Vitae page
- styles.css --> Global styles
- img/ --> Images (face.png, YS.png)
- resources/ --> (Future) Publications & Presentations data

## Blog and local preview

The site uses Jekyll, the static site generator supported by GitHub Pages. The home page remains hand-written HTML; blog articles are written as Markdown and rendered with a shared layout.

- `_articles/` contains Markdown article sources.
- `_layouts/article.html` is the common article layout.
- `blog/index.html` generates the article list from the collection.
- `blog/blog.css` contains the shared blog styles.
- `_legacy/` preserves the previous hand-written article; it is not rendered by Jekyll.

To preview, install a compatible Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://127.0.0.1:4000/`. Opening source files directly with `file://` does not render Liquid templates or Markdown. GitHub Pages must be configured to build the repository with Jekyll; a raw static deployment would expose unrendered templates instead.

### Add an article

Create `_articles/my-article.md` with front matter and Markdown body:

```markdown
---
title: "My article title"
subtitle: "A short introduction."
summary: "A short summary for the blog list."
category: "Robot learning · Technical note"
order: 2
# date: 2026-12-01  # Add only when the publication date is confirmed.
---

## Introduction

Write the article here.
```

The article is generated at `/blog/my-article.html` and appears automatically in the blog list. Use a unique, higher `order` for a newer article. Leave `date` out until it is confirmed. Review images, data, code and employer-related details for permission to publish. Do not add private drafts or secrets to this public repository; `_articles/` content is built into the public site.




