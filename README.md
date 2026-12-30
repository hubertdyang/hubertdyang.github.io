# Hubert Yang’s homepage

Open [index.html](index.html) in a browser to preview the page. The site uses plain HTML and CSS with local fonts and images. There is no build step.

## Editing the page

Edit the text and links in [index.html](index.html).

- **Profile** — The bio and email link are in `#about`. Keep the visible email address and the `mailto:` destination in sync.
- **Research** — Copy a list item in `.papers`. Update the heading’s unique `id`, title, URL, authors, and status. The title link covers the entry, with separate links for coauthors.
- **Teaching** — Edit the introductory paragraph in `#teaching` and the terms and course titles in `.courses`.

In [styles.css](styles.css), `:root` controls the colors, fonts, page scale, and name size. The `body` rule sets the page width. The responsive and print rules are at the end.

## Publishing to GitHub Pages

Upload `index.html`, `styles.css`, and `assets/` to the repository root. Keep the folder structure and both font licenses intact.

Keep `references/` local. It contains the original portrait with location metadata. Git ignores this folder, but manual uploads bypass Git’s ignore rules. The page uses `assets/portrait-light.webp`.
