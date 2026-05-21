# EnterpriseCore landing page

Astro + Tailwind. Static site. Cloudflare Pages.

## Dev

```bash
npm install
npm run dev   # → http://localhost:4321
```

## Build

```bash
npm run build
npm run preview
```

## Deploy

Pushed to `main` → Cloudflare Pages auto-deploys via the GitHub Action.

Required GitHub secrets:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

## Customize before launch

1. **Lemon Squeezy buy URL** in `src/components/Pricing.astro` — replace `PLACEHOLDER-VARIANT-ID` with your real variant
2. **Real screenshot** at `public/screenshot.png` — referenced by Hero
3. **Real OG image** at `public/og.png` — 1200×630, replace
4. **Legal pages** under `/legal/` — use templates from `F:\outputs\launch-kit\legal\`
5. **Brand colors** in `tailwind.config.mjs` if you want to deviate from the default
