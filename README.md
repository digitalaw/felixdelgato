# Felix Delgato — Author Site

Static author site for Felix Delgato, author of *The Final Veil* (and the forthcoming *Refugio Protocol* and *Dark Opus*).

- `index.html` — home (hero, The Final Veil, Also By, About, Connect)
- `cricket.html` — Cricket's page
- Image assets referenced directly by the HTML

No build step — plain static HTML/CSS with Google Fonts. Deploys to Vercel as a static site.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Pushed to GitHub and deployed on Vercel (static, no framework).
