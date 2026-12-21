# AGENTS.md

## What this repository is

Mostafa's personal portfolio: one self-contained `index.html` (inline CSS, no build step, no external dependencies), plus this README. The primary live site is on Vercel; GitHub Pages serves the same `index.html` from `main` as a mirror. The downloadable CV PDF is hosted on Vercel and linked with an absolute URL so the button works from either copy. It presents a Cloud & DevOps profile, a skills matrix, five projects with metrics, experience, education and contact links.

The primary live site is https://mostafa-portfolio-defo3.vercel.app/ and the repository is public. Keep the canonical URL and Open Graph URL pointing at the Vercel site.

## Hard rules

- One file. `index.html` stays self-contained: inline CSS and JS only, no CDN, no external font, no build step. Adding a bundler or a dependency changes what this repository is.
- No invented content. Every number, date, employer and project claim must match what the user actually did and can defend in an interview. If a metric changes, it changes here and in the CV together.
- No placeholder left behind: `YOUR_USERNAME`, `example.com`, `lorem`, `TODO`, dummy phone numbers. A visitor reads the page, so a leftover stub is a defect.
- No tracking, analytics, cookies or third-party requests. The page loads nothing from outside its own origin; the Open Graph image meta tag is the only external URL, and it is fetched by link scrapers, not by the page.
- Contact details stay the real ones already on the page. Do not add a new email, phone or social link without the user asking.
- A push to `main` publishes the GitHub Pages mirror directly, and the Vercel production deployment must be updated with the same `index.html` (plus the CV PDF) so the two copies do not drift.

## Commands

- Preview locally: `python3 -m http.server 8000` in the repo root, then open `http://127.0.0.1:8000/`
- Structure and content sanity: `python3 -c "import html.parser,sys; html.parser.HTMLParser().feed(open('index.html').read())"`
- Link inventory: `grep -oE 'href="[^"]+"' index.html | sort -u`
- Size check: `wc -c index.html` (it is one page; keep it lean enough to load on a phone)

## Code Review Rules

- Every `href` and `id` resolves: no anchor without a matching `id`, no external asset, no dead project link.
- Project metrics on the page match the evidence behind them. A number with no source is a finding.
- Accessibility basics hold: `lang`, `<meta name="viewport">`, alt text on images, headings in order, focusable links.
- Contact and project links stay `mailto:`, `tel:`, GitHub, GitLab, LinkedIn, Upwork and the Vercel-hosted CV PDF, unchanged unless the user asks. Every DevOps project card links to its GitLab repository.
- No personal data beyond what the user already publishes: no address, no ID numbers, no private email aliases.
- Keep the README and the page consistent: if the description changes, both change.

## Before publishing

Run `$pre-publish-portfolio-check`.
