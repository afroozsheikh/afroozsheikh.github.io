# afroozsheikh.github.io

Personal website of Afrouz Sheikholeslami: one static page with no build step, no tracking and no animation. Live at https://afroozsheikh.github.io

The previous al-folio site is kept in the `al-folio-backup` branch.

## Files
- `index.html`: the whole site
- `assets/img/afrouz.webp`: portrait
- `assets/img/floorplan-to-graph.webp`: Domain knowledge-graph figure
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Updating
Open `index.html` in any text editor:
- News: add a `<li>` to the list under `<h2>News</h2>`.
- Papers: copy one `<div class="pub">…</div>` block in the Research section and edit it.
- Experience: copy one `<li>` in the Experience list.

GitHub Pages currently serves the `gh-pages` branch. To make edits on `master` go live directly, open Settings → Pages and set the branch to `master`, folder `/ (root)`.
