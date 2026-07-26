# sikkimgames.in — Public Awareness Site

Next.js project for a single-page awareness article warning people against
"Sikkim Game" style real-money color-prediction / betting apps. All content
lives on one page (`pages/index.js`) with hash-linked sections (`#about`,
`#legal`, `#risks`, `#addiction`, `#help`, `#faq`, etc.) so the whole ~3000
word article is reachable from one URL, with anchor navigation for SEO and
usability.

## Run locally

```
npm install
npm run dev
```

Then open http://localhost:3000

## Deploy

```
npm run build
npm run start
```

Or deploy directly to Vercel/Netlify and point the `sikkimgames.in` domain at
it.

## What's here

- `pages/index.js` — the full article, meta tags, and page structure.
- `styles/globals.css` — all styling (no external UI library needed).
- `public/robots.txt` — basic SEO file.

## Content policy note

This site intentionally does not link to, embed, or name any specific live
betting app/domain, and does not include any login form, deposit flow, or
game replica. It is written purely as a warning/awareness resource. Keep it
that way — do not add referral links, "play here" buttons, or affiliate
codes to any betting platform, as that would defeat the purpose and could
create legal/reputational risk.
