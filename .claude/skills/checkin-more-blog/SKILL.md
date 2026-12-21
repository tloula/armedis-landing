---
name: checkin-more-blog
description: Write and publish a new CheckIn More marketing blog post (MDX + Pixabay hero image via lens) then merge it to publish. Use when asked to add, draft, or publish a blog post on checkinmore.com.
---

# CheckIn More blog post

Posts live in `src/markdown/blog/<slug>.mdx` and deploy to `https://checkinmore.com/blog/<slug>` when merged to `main` (GitHub Pages, `.github/workflows/nextjs.yml`).

## 1. Pick a topic

- Read the frontmatter of every post in `src/markdown/blog/` and list open PRs on `tloula/armedis-landing`, so you don't repeat a slug, keyword, or angle.
- Choose one search keyword CheckIn More can credibly rank for that no post targets yet: an audience ("check-in service for …"), a situation (travel, dating, night shifts), or an "<app> alternative" comparison.
- For product facts use the `checkinmore-product` skill if it's available; otherwise use only what existing posts already say. Never invent features, prices, or stats.

## 2. Write the post

Copy the shape of the most recent posts (highest `date`):

```yaml
---
title: "…"                    # contains the keyword, under ~65 chars
description: "…"              # 140–160 chars, contains the keyword
date: "YYYY-MM-DD"            # today
author: "CheckIn More Team"
tags: ["<keyword>", "…"]      # 4–6 keyword-style tags
image: "/images/<slug>.jpg"
---
```

- Slug is the keyword in kebab-case. 900–1,400 words of body (not counting the FAQ), plain warm tone, short paragraphs, `##`/`###` headings, `---` between major sections, bold the keyword once early.
- Check the body length before building: `awk '/^---$/{n++;next} n>=2' src/markdown/blog/<slug>.mdx | sed '/^## Frequently Asked Questions/,$d' | wc -w` (body after frontmatter, up to the FAQ; aim for ~1,300 so markdown syntax doesn't push it over).
- Link to the homepage (`[… →](/)`) and to 1–2 related existing posts (`/blog/<slug>`).
- End with a "Getting Started" section, `<DownloadButtons slug="<slug>" />`, and a short "Frequently Asked Questions" section.
- Only use MDX components already used in other posts. Any `<Icon name="…" />` must exist in `iconMap` in `src/components/Blog/MdxComponents.tsx`.

## 3. Hero image with lens

lens (`github.com/tloula/lens`) reads `PIXABAY_API_KEY` / `LENS_PIXABAY_API_KEY` from the environment. Never print or commit the key.

```sh
command -v lens || uv tool install git+https://github.com/tloula/lens
lens search "<concrete visual subject>" --orientation landscape --limit 8   # JSON: .photos[].{id,preview_url,alt}
# ids are JSON strings (jq: .photos[] | select(.id=="123")); preview_urls expire, so fetch them right after the search.
# curl 3-4 preview_url candidates one at a time, a few seconds apart (Pixabay returns 429 on bursts),
# with a browser User-Agent into a fresh scratch subfolder, and look at them;
# pick one whose subject is obvious at a glance
lens download <id> --output "$SCRATCH/<slug>.jpg"   # any scratch dir outside the repo
cp "$SCRATCH/<slug>.jpg" public/images/<slug>.jpg
```

Search for a scene, not the keyword (e.g. "woman hiking alone mountain trail", not "check-in service"). Avoid images with visible logos or text. Don't commit the `.photo.json` sidecar; instead take the `credit_markdown` field inside the sidecar's top-level `photo` object (jq: `.photo.credit_markdown` on the `.photo.json` file) and add it as the post's last line, in italics: `*<credit_markdown>*` (it already starts with "Photo by").

On HTTP 429, wait 30 seconds and retry (a few times at most). If lens still can't reach Pixabay, stop and report the blocker; don't ship a post without an image or reuse an unrelated one.

## 4. Build

```sh
npm ci
npm run build   # regenerates src/libs/blogData.js and public/sitemap.xml, then next build
```

The build must pass. Commit the regenerated `src/libs/blogData.js` and `public/sitemap.xml` with the post.

## 5. Open the PR and publish

- Branch: the session's designated branch if one is given, otherwise `blog/<slug>`.
- One commit: `Blog: <Title>` containing the `.mdx`, the image, and the regenerated files.
- Open a PR to `main` with `gh api repos/tloula/armedis-landing/pulls -f title=... -f head=<branch> -f base=main -F body=@<file>` (REST only: `gh pr` and other GraphQL-based porcelain are refused, and the GitHub MCP tools are retired) titled `Blog: <Title>`. Body: target keyword, one-line summary, image credit, and the future URL `https://checkinmore.com/blog/<slug>`.
- Merge it right away with `gh api -X PUT repos/tloula/armedis-landing/pulls/<n>/merge -f merge_method=merge` to publish; don't wait for review. The push to `main` triggers the Pages deploy. Report the live URL.
