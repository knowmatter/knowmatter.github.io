# knowmatter.github.io

The website for [bigbang](https://github.com/knowmatter/bigbang): https://knowmatter.dev

- `index.html`, `style.css`, `assets/`: the product page. Plain HTML and CSS with a little JavaScript for the tabs and copy buttons, no build step. The font is Roboto Mono (`assets/fonts/`, SIL Open Font License).
- `demo/online-boutique/`: the HTML knowledge base bigbang generated from Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo), copied unchanged from its `html/` output. The markdown version is in [knowmatter/demo-online-boutique](https://github.com/knowmatter/demo-online-boutique).

To preview locally: `python -m http.server --bind 127.0.0.1` in this folder, then open http://127.0.0.1:8000.

`llms.txt`, `robots.txt`, `sitemap.xml` and the metadata at the top of `index.html` describe the site to search engines and AI tools. Update them together with the page. All four contain the site's address.
