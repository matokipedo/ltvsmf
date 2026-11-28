# Let Them Village — funder page and public site

GitHub Pages serves this repo from `main` (root):

- `index.html` (+ `data.js`, `vendor/`): the funder page for contributors, at https://matokipedo.github.io/ltvsmf/. Funder data comes from `data.js`, generated from `ltvsmfbo/supabase/seed/funders.json`. Remove `data-public` from the `<html>` tag to show the internal notes.
- `site/`: the public village site (contact form, visits, schools), parked at /ltvsmf/site/ until it becomes the home page again. Its `config.js` holds the Supabase URL and publishable key.

Run locally: `python3 -m http.server 8080` in this folder.
