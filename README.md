# Rove Media — static marketing bundle

Static prototype of the public marketing site and its connected pages. No build step.

## Pages
- `index.html` — marketing site (home, advertisers, drivers, fleets, compliance)
- `app.html` — advertiser platform (guest campaign builder via `?view=build&guest=1`, login via `?view=login`)
- `store.html` — fleet purchase, rent-to-own, order tracking, payouts
- `support.html` — help centre & ticketing
- `support.js` — prototype runtime (required, same folder)

## Deploy
1. `npm i -g vercel` (or use vercel.com → Add New Project → drag this folder)
2. From this folder: `vercel deploy --prod`
   Framework preset: **Other** · no build command · output dir: `.`

Note: these are design prototypes (client-side state only — no real auth, payments or data).
