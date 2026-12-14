# Utah County Data Center Guide

This is a seven-page static website. Keep the HTML pages, `site.css`, `map.js`, and `site.js` together in the root of the GitHub Pages repository so the relative page links, map, and mobile menu work.

## Pages

Home, Map, Basics, County Ordinance, Costs & Benefits, Smart Design, and Sources.

## Put the site on GitHub Pages

1. Download and unzip this package.
2. Open your GitHub repository. If the earlier version is there, upload these files into the repository root beside `index.html` and allow the same-named files to be replaced.
3. Upload the seven `.html` files, `site.css`, `map.js`, and `site.js`. Do not upload the ZIP itself or place the files inside an extra folder.
4. If your repository still contains the old `proposal.html`, delete it: open that file on GitHub, open the top-right menu, choose **Delete file**, then commit the deletion. Uploading the new package does not automatically delete a file it leaves out.
5. Optionally upload this README. Your existing `README.md` can stay; it does not affect the website.
6. Commit the changes to your main branch. If GitHub Pages is not set up, open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, and save.

The landing page is `index.html`. The links use relative paths, so it can also be opened locally in a browser.

## Phone layout

On narrow screens the navigation collapses into a Menu button. Page columns and cards stack vertically. The map information panel appears below the map, the legend becomes a single column, and the project list remains available as tap targets.

## Current revision scope

This revision sets the seven requested page headings and navigation order. The County Ordinance page links to the adopted county text and is ready for its content revision. Other section copy is retained for the section-by-section updates.
