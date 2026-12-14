# jimwhitbeck.com

Static personal site for Jim Whitbeck. Plain HTML and CSS, no build step.

- `index.html`: all content
- `style.css`: layout and colors (light and dark mode)
- `images/`: web-sized headshots (metadata stripped)

## Publishing on GitHub Pages

1. Push these files to the root of a public repository.
2. Repository Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repo>/`.

## Custom domain (last step, after the site looks right)

1. Add a file named `CNAME` containing `jimwhitbeck.com`, or set the domain under Settings > Pages.
2. At the domain registrar, point the domain at GitHub Pages:
   - `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www`: `<username>.github.io`
3. Once DNS resolves, tick "Enforce HTTPS" in Settings > Pages.
4. Then cancel the Squarespace site plan. If the domain itself is registered through Squarespace, keep or transfer the domain registration; only the site plan goes.
