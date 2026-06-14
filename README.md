# Cayworks Consulting Website

A fast, static marketing site for Cayworks — business & technology consulting.
No build step: plain HTML + CSS, ready to deploy on Netlify.

## Structure

| File          | Purpose                                            |
| ------------- | -------------------------------------------------- |
| `index.html`  | Single-page site: hero, services, about, contact   |
| `styles.css`  | All styling (responsive, no framework)             |
| `netlify.toml`| Netlify deploy config + security headers           |

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Netlify)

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

## AI tooling (Claude Code)

This repo is wired for the [21st.dev Magic](https://21st.dev/magic) MCP
server via `.mcp.json` (project scope). Magic generates and refines UI
components from natural language and pairs with the bundled
`ui-ux-pro-max` skill in `.claude/skills/`.

To enable it:

1. Get an API key at <https://21st.dev/magic/console>.
2. Provide the key as `MAGIC_API_KEY` — either `cp .env.example .env` and
   fill it in, or export it in your shell / environment config. The key is
   **never** committed (`.env` is gitignored; `.mcp.json` only references
   `${MAGIC_API_KEY}`).
3. Open the project in Claude Code and approve the `magic` server when
   prompted; check status with `/mcp`. Invoke it with `/ui` (e.g.
   `/ui a glassmorphic pricing card`).
