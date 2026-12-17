# 2027 Creator Fee & Net Profit Calculator

A single-file, dependency-free web tool for GitHub Pages. It compares what a creator
actually keeps on **Gumroad**, **Buy Me a Coffee**, **Lemon Squeezy** and **Etsy**, and
tells you the price you need to charge to hit a monthly income target.

Zero cost to host: one static HTML file, no CDN, no fonts, no analytics, no backend.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (HTML + CSS + JS, ~48 KB, no external requests) |
| `preview.png` | Desktop screenshot (1280 px wide, 2× scale) |
| `preview-mobile.png` | Mobile screenshot (390 px wide, 2× scale) |
| `preview-dark.png` | Dark-theme screenshot (1280 px wide) |
| `verify.py` | Headless Playwright check: console errors, number accuracy, layout |

## Before launch: two links to swap

The bottom CTA uses placeholder anchors on purpose:

```html
<a class="btn btn-primary" href="#gumroad-product-url" ...>
<a class="btn btn-ghost"   href="#bmac-url" ...>
```

Replace them with the real Gumroad product URL and Buy Me a Coffee page when they exist:

```html
<a class="btn btn-primary" href="https://yourname.gumroad.com/l/budget2027" ...>
<a class="btn btn-ghost"   href="https://buymeacoffee.com/yourname" ...>
```

Nothing else has to change. The page works as a tool before the product is live.

## Fees modelled (edit in the `PLATFORMS` array in `index.html`)

| Platform | Fee |
| --- | --- |
| Gumroad — direct link | 10% + $0.50 platform, plus 2.9% + $0.30 card |
| Gumroad — Discover | 30% flat (processing included) |
| Buy Me a Coffee | 5% platform, 2.9% + $0.30 card, 0.5% payout on the withdrawn balance |
| Lemon Squeezy | 5% + $0.50 (tax handling included) |
| Etsy digital | 6.5% transaction, 3% + $0.25 payment, $0.20 listing per sale |

Excluded: sales tax/VAT, refunds, chargebacks, FX conversion, ad spend, shop subscriptions.
Re-check each platform's published pricing before promoting the tool — the numbers are
modelled from their published rates and can change.

## Publish to GitHub Pages (when approved)

```bash
mkdir -p webtool && cp index.html webtool/        # or push this folder as the repo root
cd webtool && git init && git add index.html README.md
git commit -m "2027 creator fee calculator"
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

Then: repository **Settings → Pages → Source: Deploy from a branch → `main` / root**.
The tool appears at `https://<user>.github.io/<repo>/` about a minute later.

## Re-running the check

```bash
PLAYWRIGHT_SKIP_VALIDATE_HOST_REQUIREMENTS=1 \
LD_LIBRARY_PATH=/workspace/.sysroot/root/usr/lib/x86_64-linux-gnu \
TMPDIR=/workspace/.tmp python3 verify.py
```

Expected output: `none` for console messages, page errors and failed requests, then
`ALL CHECKS PASSED`. The script rewrites the three screenshot files.

## Built-in niceties

- Light/dark themes: follows the OS by default, click the top-right button to cycle Auto → Light → Dark.
- Shareable scenarios: `?p=9.99&s=120&t=1000` pre-fills price, monthly sales and target.
- Rows re-sort live, so the ranking always reflects the current numbers.
- Works offline, keyboard-friendly, respects `prefers-reduced-motion`.
