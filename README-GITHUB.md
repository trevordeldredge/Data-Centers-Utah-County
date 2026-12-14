# Utah County Data Center Guide

This is an eight-page static website. Keep every file in this folder together in the root of the GitHub Pages repository so the relative page links, map script, and stylesheet work.

## Put the site on GitHub Pages

1. Download and unzip this package.
2. Open your GitHub repository. If you already have the site there, replace the old site files with the files in this folder.
3. Choose **Add file → Upload files** and upload all eight `.html` files, `site.css`, `map.js`, `site.js`, and this README. Keep them at the repository root, beside `index.html`.
4. Commit the uploaded files to your main branch.
5. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. If Pages is already set up, the new commit should trigger an update automatically.
6. Open the Pages URL shown in Settings → Pages after GitHub finishes deploying.

The landing page is `index.html`. Its links use relative paths, so the site can also be opened locally by opening that file in a browser.

## Phone layout

On narrow screens the navigation becomes a Menu button. Page columns and cards stack vertically. The map information panel appears below the map, and the legend becomes a single column. The project list remains available as large tap targets if selecting map markers is awkward on a small screen.

## Current revision scope

This revision sets the eight page headings and navigation order. The new County Ordinance page links to the adopted ordinance and is ready for its content revision. The County Proposal page now identifies its content as the earlier draft. The other page copy is retained for the section-by-section revision.
