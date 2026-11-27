# Odd Lot Studio: product source

Version 1.0 · 2026-11-27

Source and build scripts for the six Odd Lot Studio experiments. Scheduled Claude runs download oddlot-source.zip from this repo, work on a copy, and upload a new zip when they change something.

| Folder | What |
|---|---|
| cryptobook | KDP puzzle book: build.py (interior), cover.py, proverbs.txt |
| pod | Redbubble designs: make_designs.py, svg, png, redbubble-listings.csv |
| site-src, listinglimits-site | Counter tool site (Cloudflare Pages project listinglimits) |
| puzzle-api, api-pages | Puzzle API source and the bundled _worker.js (Pages project oddlot-puzzle-api) |
| listing-limits, cws | Chrome extension and Web Store assets |
| notion-kit | Seller Launch Kit (Notion) |
| brand | Logo, fonts, brand images |

Fonts are Fraunces and Inter (SIL Open Font License).
pod/png is regenerated from pod/svg with: rsvg-convert -w 4500 -h 5400 svg/NAME.svg -o png/NAME.png
