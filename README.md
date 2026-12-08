# countingbeans

The source for [countingbeans.co.za](https://countingbeans.co.za): "Notes from a small life."

## What this is

A deliberately sparse personal blog built with Hugo and the Bear Blog theme. Slow, reflective, personal writing. By design there are no tags, categories, or descriptions, and front matter is kept minimal.

## Build and deploy

The site is served by Cloudflare Pages, which builds and deploys on every push to `main`.

- Build command: `hugo --minify`
- Hugo version: 0.161.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages
- Theme: Bear Blog (Hugo port), included as a git submodule under `themes/`
- Domain registered via xneelo

To build locally, clone with submodules and run Hugo:

```bash
git clone --recurse-submodules git@github.com:terrancebrown/countingbeans.git
cd countingbeans
hugo --minify
hugo server
```

## Adding a post

Posts live in `content/blog/`, as flat `.md` files with no date prefix on the slug:

```bash
hugo new content/blog/slug.md
```

Front matter is minimal by design:

```yaml
date: 'YYYY-MM-DD'
draft: true
title: Post Title
```
