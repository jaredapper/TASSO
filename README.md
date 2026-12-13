# Christopher Tasso photography

Portfolio site for photographer and filmmaker Christopher Tasso. Live at https://tassofilm.com

Christopher manages his photos in Notion. A GitHub Action checks Notion every hour, downloads new or changed photos into `images/`, and commits them, which republishes the site. He can also publish right away from a bookmark, which hits a small Cloudflare Worker that starts the same sync.

- `index.html`: the site, plain HTML, CSS and JavaScript
- `scripts/sync-from-notion.mjs`: the Notion sync
- `.github/workflows/sync-from-notion.yml`: runs the sync hourly or on demand
- `worker/`: the publish-now Worker
- `functions/_middleware.js`: password-protects the staging preview
- `docs/`: setup notes
