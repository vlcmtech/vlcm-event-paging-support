# CLAUDE.md

Developer notes for AI agents and new developers working in this repo.

## What this is

A tiny static website that GitHub Pages publishes as the public **Support** and **Privacy Policy**
pages for the VLCM Event Paging iPhone/iPad app. The App Store requires both URLs for the app.
There is no application code, build, test suite, dependency or data here.

- Support: `https://vlcmtech.github.io/vlcm-event-paging-support/` (`index.html`)
- Privacy: `https://vlcmtech.github.io/vlcm-event-paging-support/privacy/` (`privacy/index.html`)

Business context: see the _vlcm-event-paging-support Knowledge Base_ doc in ClickUp
(DEV space > folder "vlcm-event-paging-support"). The app itself lives in the private repo
`vlcmtech/vlcm-event-paging`; its knowledge base is in the "vlcm-event-paging" folder.

## Commands

Nothing to install, build, lint or test in this repo.

```bash
# Preview locally (serving the folder keeps relative links working like Pages)
python3 -m http.server 8000   # open http://localhost:8000/ and http://localhost:8000/privacy/
```

- **Deploy:** merging (pushing) to `main` runs `.github/workflows/pages.yml` ("Publish support
  pages"), which publishes the repo root to GitHub Pages. It can also be re-run by hand from the
  Actions tab (`workflow_dispatch`).
- **Tests:** none here. The page-text checks live in the private repo:
  `python -m pytest tests/release -q` in `vlcmtech/vlcm-event-paging`, run against its
  `app-store-site/` copy.
- **Rollback:** revert the commit on `main`; the workflow republishes the previous content.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Support page: how to get help (`contacts@vlcm.com`), about the app, link to `privacy/` |
| `privacy/index.html` | Privacy policy: connection and identity, event information, demo mode, tracking and sharing, questions |
| `styles.css` | The one shared stylesheet (system font stack, light scheme, VLCM blue `#0077c8`) |
| `.github/workflows/pages.yml` | Pages deploy: checkout → configure-pages → upload-pages-artifact (`path: .`) → deploy-pages |
| `CLAUDE.md` | These notes |

No README, `.gitignore`, `CNAME` or `.nojekyll`. The Actions artifact flow serves files as
uploaded (no Jekyll build).

## Conventions

- Plain HTML5 and one CSS file. No JavaScript, frameworks, build tools, analytics, trackers,
  external fonts or CDNs. The privacy page promises "no tracking", so keep it true.
- Two-space indentation, lowercase tags, `<!doctype html>`, `lang="en"`, UTF-8 and viewport metas.
- Page structure (keep it for accessibility): `<main>` → `<header>` (`.eyebrow` "VLCM", `<h1>`,
  `.lede`) → one `<section aria-labelledby="…-heading">` per topic with a matching `<h2 id>` →
  `<nav aria-label>` with the cross-link → `<footer>` "Last updated: <Month D, YYYY>".
- Update the "Last updated" footer on any page whose text changes.
- Workflow actions are official GitHub actions pinned to major versions, with least-privilege
  `permissions` (`contents: read`, `pages: write`, `id-token: write`).

## Gotchas / don't touch

- **Every push to `main` publishes to the public Internet.** Treat a merge as a release of the
  App Store support and privacy pages. Changes go through a PR and human review.
- **The whole repo root is uploaded.** Any file you add (this one included) is served publicly
  under the Pages URL. Never commit secrets, `.env` files, notes, drafts or app source here.
- **Source of truth is the private repo.** Edit `app-store-site/` in `vlcmtech/vlcm-event-paging`
  first, keep its release test passing, then copy `index.html`, `privacy/index.html` and
  `styles.css` here byte for byte. Check with a plain `diff` of the three files.
- **The privacy text is a legal / App Store statement.** It must match what the app does and
  what was declared to Apple (private repo `docs/app-store/privacy-worksheet.md`). Adding or
  removing a data-handling claim needs a human's approval, not just a code change.
- **Public contact is the role address `contacts@vlcm.com` only.** Never put personal emails,
  GitHub handles, IP or server addresses, pairing codes or tokens on the pages.
- **URLs are pinned elsewhere.** The App Store Connect listing and the private repo's
  `docs/app-store/metadata.md` and release test hard-code the two URLs. Don't rename the repo,
  move `privacy/`, or change the file names.
- **Relative paths:** `privacy/index.html` loads `../styles.css` and links to `../`. Moving files
  breaks styling and navigation; check both pages after any change.
- **Known drift:** this repo's privacy page still says "Review Demo" and "Last updated:
  August 29, 2026"; the private repo's source copy says "Demo & Training" and
  "September 3, 2026". Fix by copying the private repo's `privacy/index.html`, not by editing here.
- **Don't run the private repo's `app-store-pages.yml`.** It would publish a second public copy
  from that repo.
- No environment variables or secrets are used. The Pages settings (source "GitHub Actions",
  `github-pages` environment allowing `main`) live in the GitHub repo settings, not in code.
