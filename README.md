# hark_resume

The resume of Felipe E. Harker, served at **https://resume.felipeharker.org/**:
one static page that also prints as a clean sheet. Linked from the
portfolio, [felipeharker.org](https://felipeharker.org/).

One of four sites built to the same standard, each in its own repository:

| Site | Address | Repository |
|---|---|---|
| Portfolio, and the standards | https://felipeharker.org/ | [`hark_web`](https://github.com/felipeharker/hark_web) |
| Academic | https://academic.felipeharker.org/ | [`hark_academic`](https://github.com/felipeharker/hark_academic) |
| Birding | https://birds.felipeharker.org/ | [`hark_birding`](https://github.com/felipeharker/hark_birding) |
| Resume | https://resume.felipeharker.org/ | `hark_resume`, this one |

The design standard — the one shared stylesheet, its docs and its specimen
page — lives in `hark_web` and is served at
https://felipeharker.org/standards/. The page links
`https://felipeharker.org/standards/hark.css`, then its own
`assets/site.css`; there is no copy of the standard here. Then it links the
standard's one script, `https://felipeharker.org/standards/hark.js`, which
sets the page in the design — sans or serif — the reader chose on
felipeharker.org's front page; the print sheet holds in either.

## Layout

```
hark_resume/
  README.md
  AGENTS.md                   rules for coding agents (CLAUDE.md points here)
  wrangler.jsonc              the Cloudflare Worker that publishes site/
  render.yaml                 the Render service, recorded
  resume.md                   a reference copy of the text; not published, not read by anything
  archive/                    earlier versions of resume.md, one file each; not published
  tools/
    site.mjs                  this site's address, and its running head's links
    serve.mjs                 serve site/ locally
    check.mjs                 check the page, its links and the published files
  site/                       published, and nothing else
    index.html                the resume: the source of truth for its text
    _redirects                read by Cloudflare, not served: a folder's index page
    assets/site.css           its print sheet
    assets/og.jpg             its share card, 1200 x 630
    robots.txt                allow all; names the sitemap
    sitemap.xml               the page's address
```

## Editing

| Want to change | Edit |
|---|---|
| Any text: contact line, education, experience, skills, references | `site/index.html` |
| A section | its `<section>` in `site/index.html`, and its entry in the contents list near the top |
| The print layout | `site/assets/site.css`, which holds only the print sheet |
| The title or description | the `<title>` and `<meta name="description">` in `site/index.html`, and the `og:title` and `og:description` under them, which repeat them for the share card |
| The share card | `site/assets/og.jpg`: plain type, 1200 x 630 — the kicker, the name and a line under it on white, in the standard's type |
| Anything shared — type, colour, entries, the footer | the standard, in `hark_web` |

Each job or school is one `<div class="entry">`: title, organisation, a line
with place and dates, then a list of what was done. A new section is a
`<section class="section" id="sec-<name>">` and its entry in the contents
list near the top, with the same name.

When `site/index.html` and `resume.md` disagree, the page is right.

## Archive

When the resume changes, the old `resume.md` moves to `archive/`, named
`resume_<date>.md` for the day that version was made, and a new
`resume.md` takes its place; the page itself is replaced in place, and its
earlier versions are in the history. `archive/resume_2026-10-20.md` is the
text the site showed from 2026-10-20 to 2026-12-16.

The PDF of the resume carries the street address, the phone number and the
referees' email addresses, so it is never committed (`*.pdf` is ignored).
It is kept on disk, in the local clone's `source/`, with earlier PDFs in
`source/archive/`.

## Running and checking

Node 20.9 or newer, nothing else.

```bash
node tools/serve.mjs
node tools/check.mjs
```

The first serves the page at http://localhost:8000/; the second runs before
every commit. Use the browser's print preview to check the printed sheet
(Letter, default margins, headers and footers off). The print sheet hides
the running head, the contents list, the rule under the masthead and the
footer, darkens the text, and keeps each entry on one page.

## Privacy

The repository is public. Never add a street address, a phone number or a
referee's email address. The address `resume.md` used to carry, the phone
number and the referees' email addresses were taken out on 2026-10-19; the
references are names and roles only. The employer's name is a decision still
open (`hark_web`, `planning/roadmap.md`) — leave it as it is unless you are
deciding it.

## Deploying

Cloudflare publishes `site/` as it is, from `main`: the Worker `hark-resume`,
static files with no script, set up in [`wrangler.jsonc`](wrangler.jsonc).
Workers Builds runs `node tools/check.mjs` on every push to `main`, and
deploys with `npx wrangler deploy` only if the check passes. Every file
answers at its own path; `site/_redirects`, which Cloudflare reads and does
not serve, has a folder's `index.html` answer at the folder.

The site is moving from Render. Until resume.felipeharker.org is pointed at the
Worker, Render still publishes the same folder and answers at that
address, as the rest of this section describes; `render.yaml` goes when the
Render service does.

A Render static site, `hark-resume`, deployed from `main` on every push: no
build step, publish directory `site`. The settings are recorded in
[`render.yaml`](render.yaml).

Its address is resume.felipeharker.org, the service's custom domain: a
Porkbun CNAME to hark-resume.onrender.com, an address Render no longer
serves (Render Subdomain: Disabled), so the site has one address. The old address, felipeharker.org/resume/, redirects
here from `hark-site`, the portfolio's Render service.
