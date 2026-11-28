# Let Them Cultural Village — public site

Static site (one `index.html`), hosted free on GitHub Pages from `main` (root).
The back office is the private repo `matokipedo/ltvsmfbo`; both talk to one Supabase project.

Connect: put the Supabase Project URL and the **publishable** key in `config.js`. Until then the site runs in preview mode and forms are not sent.
Run locally: `python3 -m http.server 8080` in this folder, then open http://localhost:8080.
