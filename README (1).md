# Devfolio — Jai
my name is jai

A single-page, responsive personal portfolio built with semantic HTML, CSS custom properties,
Flexbox, and CSS Grid.

## What's inside

- `index.html` — semantic structure (`header` + `nav`, `main` with `about` and `projects`
  sections, `footer#contact`)
- `styles.css` — colour + type system (CSS variables), Flexbox header/nav, CSS Grid project
  layout, responsive breakpoints
- `README.md` — this file





## Run locally

No build step required — it's plain HTML/CSS.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/devfolio.git
   cd devfolio
   ```
2. Open `index.html` directly in a browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000`.

## Deploy (GitHub Pages)

1. Push this project to a public GitHub repo named `devfolio`, with `index.html` at the repo root.
2. Go to **Settings → Pages → Source → Deploy from a branch**, select `main` and `/ (root)`,
   then save.
3. Wait about a minute, then visit the live URL below to confirm it loads.

## Live URL

`https://<your-username>.github.io/devfolio/`

*(Replace `<your-username>` with your actual GitHub username after deploying, both here and in
the contact section of `index.html`.)*

## Before you submit

- [ ] Fill in your real bio, quick facts, and project details in `index.html`
- [ ] Replace the email, LinkedIn, and GitHub links in the footer with your real details
- [ ] Swap the placeholder project links (`#`) for real repo/live links
- [ ] Confirm the repo is **public**
- [ ] Confirm the live URL loads in an incognito window
- [ ] Open a PR with the repo URL, live URL, and the checklist ticked in the description
