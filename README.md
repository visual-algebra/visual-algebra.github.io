# Visual Algebra gallery

Open `index.html` in a browser to preview the gallery. The site uses plain HTML and CSS and works directly from the folder.

## Adding an app

1. Save a screenshot cropped around the app’s visualization in `assets/`. The cards use an 8:5 aspect ratio (960 × 600 pixels).
2. Duplicate one `<article class="app-card">` in `index.html`. Update the heading and its ID, the matching ARIA references, the screenshot and alt text, the description, and the launch URL.
3. Update the GitHub URL for a public repository. Omit the source link if the repository is private. The grid wraps automatically.

## App links

The gallery uses the collection titles. The live app headings are “Euclid’s trap,” “Dedekind-Hasse arrangements,” “Dedekind–Hasse algorithm,” and “Small Groups Explorer.” The preview images are captures of those apps.

## GitHub Pages

The organization site uses the repository `visual-algebra/visual-algebra.github.io`. Place the gallery files in the root of its default branch and configure Pages to deploy from that branch and root. The `.nojekyll` file enables static serving without Jekyll processing.
