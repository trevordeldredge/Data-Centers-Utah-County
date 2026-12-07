# Utah County Data Center Guide

This folder contains seven linked HTML pages and shared assets for a static website:

- `index.html` — landing page
- `map.html` — interactive map
- `basics.html` — what data centers do and Utah State survey results
- `costs-benefits.html` — potential benefits and community considerations
- `smart-design.html` — cooling, power, and water design choices
- `proposal.html` — Utah County proposal and state laws
- `sources.html` — complete linked source list
- `site.css` — shared styling and responsive layout
- `map.js` — map interactions

## Publish with GitHub Pages

1. Download and unzip this package on your computer.
2. On GitHub, create or open the repository you want to use for this site.
3. Upload **all seven HTML files, `site.css`, and `map.js` into the repository root** (the top level, not a nested folder). You may also upload this README.
4. Commit the upload to the `main` branch.
5. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
6. After GitHub Pages finishes publishing, open the URL shown in that Pages screen. It will usually look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
7. Share that published URL with usability-test participants. The GitHub repository’s file preview is not the same as the working website.

`index.html` is the landing page, so it opens automatically at the site URL. Navigation between pages uses relative links, which work when these files stay together in one folder.

## Notes

- Project details use the source snapshot reviewed through November 23, 2026.
- Map locations are schematic and approximate.
- Source 3 links to Meta’s 2025 Environmental Data Index. If a browser cannot open the PDF directly, the source page includes Meta’s resource-library fallback.
- The pages use Google Fonts when a network connection is available and fall back to system fonts otherwise.
