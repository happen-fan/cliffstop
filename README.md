# CliffStop project page

Static page for GitHub Pages. No build step.

    index.html              the page (CSS and the hero chart are inline)
    static/images/          figures cropped from the paper
    .nojekyll               tells GitHub Pages to serve files as-is

## Deploy

1. Create a public repository, e.g. `cliffstop`, and push these files to `main`.
2. Settings -> Pages -> Source: "Deploy from a branch" -> `main` / `(root)`.
3. The page appears at `https://<username>.github.io/cliffstop/`.

## Before going public

Search `index.html` for `TODO`:

- author homepages (optional) and what the * after the last author marks
- Paper / arXiv / Code links (currently greyed-out placeholders)
- BibTeX entry
- `og:image` preview URL
- optional rollout videos in `static/videos/`
