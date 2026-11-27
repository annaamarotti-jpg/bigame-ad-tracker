# Big Game Ad Tracker (static dashboard)

- `index.html` is the page. It loads `data.json` at runtime (`fetch('data.json',{cache:'no-store'})`).
- `data.json` is the only file the daily refresh changes. Never edit `index.html` in a refresh.
- `_headers` sets a 5-minute cache and CORS on `data.json`, and allows framing from meltwater.com.
- `netlify.toml` = no build step.

## Deploy
Netlify > Add new site > Import from Git > pick this repo. Build command: empty. Publish directory: `.`.

## Daily refresh with review
1. Scheduled task pushes the new `data.json` to branch `staging` (Netlify builds a branch preview URL).
2. Analyst reviews the preview.
3. Merge `staging` into `main` to publish.

