# Armaan's Personal Blog

A Jekyll-powered personal blog deployed to GitHub Pages.

## Write and publish

1. Create a Markdown file in `_drafts/` while writing. This directory is intentionally ignored by Git and never reaches the public repository.
2. Preview drafts locally with `bundle exec jekyll serve --drafts`.
3. When a draft is ready, move it to `_posts/` and name it `YYYY-MM-DD-title.md`.
4. Add front matter with at least a `title`, then push to `main`. GitHub Actions deploys the site.

Example post:

```markdown
---
title: A Thought Worth Keeping
---

Write here.
```

## Local development

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

The project site is configured for `https://armaan-io.github.io/blog/`.

## Future prospects

- Private, cookie-free visit analytics with a minimal dashboard.
