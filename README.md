# Khata book

A mobile-friendly ledger for a small garment business: fabric and lace imports in meters, supply to wholesale shops, money received, worker accounts and wages, and item categories with rupee rates.

It is a single file, `index.html`, with no build step.

## Deploy on GitHub Pages

1. Sign in at github.com and create a new repository named `khata-book`. Set it to Public (GitHub Pages on free accounts needs a public repository).
2. In the new repository choose Add file, then Upload files, drop in `index.html`, and commit it to the `main` branch.
3. Open the repository's Settings, then Pages. Under Build and deployment, set Source to "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/khata-book/`.

## Using it on a phone

Open the site address in your phone's browser. Use the browser's "Add to Home Screen" option to put it on your home screen like an app.

## Where the data lives

On GitHub Pages the app keeps all entries in the browser's local storage on that one device.

- Entries are not shared between your phone and your computer.
- Clearing the browser's site data or switching browsers erases them.
- The site address is public, but each visitor sees only an empty ledger of their own, because nothing is stored on GitHub.

To keep one ledger across devices you need a small online database with a login (for example Firebase or Supabase) added to the app.
