<p align="center"><img src="assets/icon.png" width="120" alt="SponsorRate icon"></p>

<h1 align="center">SponsorRate</h1>

<p align="center">A sponsorship price calculator and deal toolkit for content creators in Indonesia.</p>

<p align="center"><a href="https://sponsorrater.vercel.app"><b>Open the live app → sponsorrater.vercel.app</b></a></p>

<p align="center"><img src="assets/promo.gif" width="800" alt="SponsorRate promo"></p>

## What it does

Creators enter their platform, audience metrics and what the brand wants, and SponsorRate suggests what to charge.

- **Calculator** – four steps (platform, metrics, deliverables and usage rights, production and rush) that end in a floor, recommended, target and premium price plus a suggested opening quote.
- **Engagement four ways** – by followers, by reach, by views and per 1,000 views, with a benchmark comparison and a creator score.
- **Rate card and media kit** generators.
- **Brand deal check** – compare a brand's offer with the estimate.
- **What-if simulation** – see how followers, engagement, audience location, niche, paid ads and exclusivity change the price.
- **Quotes, clients and history**, with a small deal pipeline on the dashboard.
- **Invoices** with Indonesian tax options (PPh 23, PPF UMKM 0.5%).
- **Contract checklist** for payment, content, rights and legal points.

Everything is stored in the browser; there is no account or server.

## Screenshots

| | |
|---|---|
| ![Calculator](assets/previews/preview-1.png) | ![Result](assets/previews/preview-2.png) |
| ![Rate card](assets/previews/preview-3.png) | ![Dashboard](assets/previews/preview-4.png) |
| ![Simulation](assets/previews/preview-5.png) | ![Invoice](assets/previews/preview-6.png) |

The calculator result and rate card use sample numbers ("Sample Creator", 50,000 followers, 4.2% engagement). A short video is in [`assets/promo.mp4`](assets/promo.mp4).

## Tech stack

TypeScript monorepo (Turborepo, npm workspaces) · shared pricing engine (`core`) · Next.js 16 + React 19 + Tailwind CSS 4, exported as a static site · Expo / React Native app reusing the same engine · Vercel

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a private repository. This screenshot of it on GitHub shows that it exists and who owns it:

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private source repository on GitHub"></p>

## Author

**Alvin Ahmad** · [github.com/qalvinahmad](https://github.com/qalvinahmad)

All screenshots and previews show the project as it currently is.
