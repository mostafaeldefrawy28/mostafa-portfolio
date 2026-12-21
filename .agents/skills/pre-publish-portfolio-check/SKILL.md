---
name: pre-publish-portfolio-check
description: Pre-publish check for the single-page portfolio before a push to GitHub and a Vercel production deployment. Use when index.html or README.md changed, or when asked whether the page is ready to publish. Skip work that does not touch the page or its published content.
---

# Pre-publish check (single-page portfolio)

Read-only. Report findings; do not edit files unless asked. A push to `main` publishes the GitHub Pages mirror immediately and Vercel serves the primary copy, so this check replaces a staging step. After publishing, verify both copies and the CV PDF link return 200.

## Inputs

`git diff --stat main...HEAD` plus the diff, and the current `index.html`.

## Step 1: structure

- `python3 -m http.server 8000` and open the page. Confirm it renders, the layout holds at phone width, and the nav anchors move to the right sections.
- HTML parses without unclosed tags: `python3 -c "import html.parser; html.parser.HTMLParser().feed(open('index.html').read())"`
- `<html lang=...>`, `<meta name="viewport">`, `<title>` and a meta description are present.
- Headings run in order, and every section has a visible heading.

## Step 2: links and assets

- `grep -oE 'href="[^"]+"' index.html | sort -u` and check each one: internal anchors match an `id`, external links resolve, `mailto:` and `tel:` are the real ones.
- No `http://` link where `https://` exists.
- No request to any external host: no CDN, no font, no analytics, no image hotlink. Images are inline SVG or data URIs. The Open Graph image meta tag is the one allowed external URL.
- No `src` or `href` pointing at a file that is not in the repo.

## Step 3: content honesty

- Every metric, date, role and certificate on the page is one the user can defend. Numbers carry their source in the CV or the project repository.
- No leftover placeholder: `grep -nE 'YOUR_USERNAME|YOUR_REPO|lorem|TODO|example\.com|xxx' index.html`
- No claim of a deployment, certification or employer that the user has not confirmed.
- Contact details match what the user publishes elsewhere; nothing private (home address, ID, private alias) appears.

## Step 4: weight and behaviour

- `wc -c index.html` and confirm the page still loads fast on a phone; flag any single asset over roughly 200 KB.
- No console errors in the browser, and no JavaScript that runs on load unless it is needed for the page to work.
- Print and mobile views stay readable.

## Output

| Severity | Finding | Location in index.html | Why it matters | Suggested fix |

Then one line: `safe to publish: yes` or `no`.

Verdict rules: any Critical or High finding means `no`; a broken link, a placeholder, an unsourced metric or an external request is at least High. Otherwise `yes`, with what you checked in a browser and what you only checked in the file.
