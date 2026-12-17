# Research website

A plain HTML/CSS site with no build step. Open `index.html` in a browser to preview it.

## Files

- `index.html`: home page with the three word-links
- `about.html`, `research.html`, `etc.html`: inner pages (lorem ipsum placeholders)
- `photos.html`: field-work photo gallery (linked from Etc.). Photos go in `assets/photos/`.
- `projects.html`: list of blog-style project posts (linked from Etc.). Each post is its own file in `projects/`; copy `projects/example-post.html` to start a new one.
- `styles.css`: all styling. Colors and fonts are at the top under `:root`.
- `assets/`: the word images

## Adding your "melted ice" PNGs

Replace these three files, keeping the same names:

- `assets/about.png`
- `assets/research.png`
- `assets/etc.png`

Tips for exporting:
- Transparent background, cropped tight to the letters.
- Export at about 300 px tall (they display at up to 140 px, so this keeps them sharp on retina screens).
- Export all three at the same height so the letters match in size.

The same images are reused as the title at the top of each inner page.

## Publishing on GitHub Pages (free)

1. Create a GitHub account if you don't have one.
2. Create a new **public** repository named exactly `YOURUSERNAME.github.io`.
3. Upload every file in this folder (including the `assets` folder and the hidden `.nojekyll` file) via "Add file > Upload files", then commit.
4. Go to Settings > Pages and make sure the source is "Deploy from a branch", branch `main`, folder `/ (root)`.
5. After a minute or two the site is live at `https://YOURUSERNAME.github.io`.

Optional: a custom domain (e.g. `yourname.com`, about $10 to $15 a year) can be added under Settings > Pages > Custom domain.

## Editing text

Search each HTML file for "Lorem" and replace with your own words.
To add a publication, copy one `<li>...</li>` block in `research.html`.
