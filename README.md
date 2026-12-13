# Cayworks Consulting Website

A fast, static marketing site for Cayworks — business & technology consulting.
No build step: plain HTML + CSS, ready to deploy on Netlify.

## Structure

| File          | Purpose                                            |
| ------------- | -------------------------------------------------- |
| `index.html`  | Single-page site: hero, services, about, contact   |
| `styles.css`  | All styling (responsive, no framework)             |
| `netlify.toml`| Netlify deploy config + security headers           |
| `privacy.html`| Privacy policy (also the policy URL our YouTube API app points at) |
| `screens/`    | Cayworks Media screens offer page + rate card PDFs  |
| `receptionist/`| AI receptionist one-pager page + PDF               |

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Netlify)

> **Keep this repo in step with production.** This site is git-linked to Netlify
> (branch `main`, no build command, publish dir `.`), so a push here republishes
> the whole site. In December 2026 the repo had fallen behind: `/screens/`,
> `/receptionist/` and `/privacy` existed live but were never committed, having
> been put up by manual CLI deploys. A git deploy at that point would have
> rebuilt the site from four files and deleted them. If you ever deploy by hand,
> commit the same files here afterwards.


1. Connect this repo to a Netlify site.
2. Build command: _(none)_ — publish directory: `.`
3. The contact form uses **Netlify Forms** (`data-netlify="true"`).
   Submissions appear in the Netlify dashboard under **Forms**; add a
   notification to forward them to `info@cayworks.com`.

## Domain

Point your domain (e.g. via GoDaddy) at the Netlify site once deployed.

## Editing

Content lives in `index.html`. Update copy in the hero, services cards,
about points, and contact section as the offering evolves.
