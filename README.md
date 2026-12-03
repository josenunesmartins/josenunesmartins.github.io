# josenunesmartins.github.io

Personal website of José Martins, published with GitHub Pages at **https://josenunesmartins.github.io**.

## Structure

- `index.html` — all page content (based on the PM/Delivery CV)
- `style.css` — layout and colours (sage sidebar, same palette as the CV template)
- `assets/jose-martins.jpg` — profile photo

Plain HTML and CSS, no build step. Any push to `main` republishes the site within a minute or two.

## How GitHub Pages addresses this site

- A repository named exactly `<account>.github.io` is the account's user site, served at the root: `https://<account>.github.io`.
- Any other repository with Pages enabled is a project site, served under a path: `https://<account>.github.io/<repo>`.
- A custom domain can be added later in Settings → Pages; the `github.io` address then redirects to it.

## Vercel (main site, with the CV chatbot)

The same repository also deploys to Vercel, which is the main site. Every push to `main` publishes both:

- **Vercel**: static files + the serverless function `api/chat.js` (the CV chatbot). Needs the environment variable `ANTHROPIC_API_KEY` (workspace-scoped Claude API key). Optional: `ANTHROPIC_MODEL`, `ANTHROPIC_VERSION`, `ANTHROPIC_WORKSPACE_ID`.
- **GitHub Pages**: static files only. The chat button hides itself on `*.github.io`, so this version stays exactly as before. The files in `api/` are published here as plain text only; they hold no secrets.

The chatbot's only knowledge source is `api/_cv.js` (CV text, without phone or email). Change that file to change what the bot knows.
