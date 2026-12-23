# Monzir Hafez: portfolio

A one-page site for monzir.void018.com, in plain HTML and CSS. There is no build step: open `index.html` in a browser to see it.

```
index.html           all the text
assets/site.css      styles; the colors are in :root at the top
assets/schibsted-grotesk.woff2     the font (Schibsted Grotesk, SIL Open Font License), with its license
images/              link preview image and project pictures
```

## Publishing

On GitHub Pages, enter `monzir.void018.com` as the custom domain, then add a CNAME record for `monzir` in Cloudflare that points to `<account>.github.io`. The `CNAME` file and the link preview tags already use this address.
