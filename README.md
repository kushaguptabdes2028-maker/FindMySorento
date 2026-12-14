# Find My Sorento

An interactive "find your match" page for the Kia Sorento: five questions (seating, where you drive, monthly distance, road conditions, budget) produce a ranked top 3 of powertrain, drive and seating options.

> **Concept project.** This is an academic digital-marketing campaign page (AIDA model, Campaign 2: Interest). It is not an official Kia page. Prices are introductory ex-showroom figures from September 2026 launch coverage, mileage figures are claimed on the Indian test cycle, and the quiz scoring is a simplified demo, not Kia guidance. The form sends no data anywhere.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: HTML, CSS and JavaScript in one file |
| `sorento.webp` | Sorento image used in the hero, background and progress bar |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run it locally

Open `index.html` in a browser. No build step or install is needed.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `find-my-sorento`) and keep it public.
2. Upload everything in this folder to the repository root, so `index.html` sits at the top level.
   - Website: **Add file > Upload files**, drag in `index.html`, `sorento.webp`, `.nojekyll`, `.gitignore` and `README.md`, then **Commit changes**.
   - Or with Git:
     ```bash
     git init
     git add .
     git commit -m "Add Find My Sorento page"
     git branch -M main
     git remote add origin https://github.com/<your-username>/find-my-sorento.git
     git push -u origin main
     ```
3. In the repository, open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
5. Wait one to two minutes. The site is then live at `https://<your-username>.github.io/find-my-sorento/`.

## Update the site

Edit `index.html` (or replace `sorento.webp` with a larger image, keeping the same name), commit and push. Pages redeploys automatically.

## Image credit

The Sorento image was supplied by the project author. Credit its original source here before publishing: `<add source>`.
