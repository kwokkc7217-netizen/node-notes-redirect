# node-notes-redirect

Static redirect: https://node-notes-8n65.onrender.com → https://notes.hkdailyplaces.win

Same pattern as `hk-daily-places-redirect` and `articles-redirect`: a single
`index.html` with a meta refresh + JS `location.replace` (preserves path,
query and hash). Deployed as the `node-notes` static site on Render.
