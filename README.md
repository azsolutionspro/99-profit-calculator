<div align="center">

<img src="./99ruleslogo.png" alt="99 Profit Calculator logo" width="120" />

# 99 Profit Calculator

**Smart pricing for Pakistani online sellers. Free forever.**

Enter a product price, get a clean selling price ending in 99 and the real profit you keep.

[![Live Demo](https://img.shields.io/badge/demo-live-ff6a00?style=for-the-badge)](https://99profitcalculator.pages.dev)
[![License: MIT](https://img.shields.io/badge/license-MIT-black?style=for-the-badge)](LICENSE)
![No dependencies](https://img.shields.io/badge/dependencies-none-ff6a00?style=for-the-badge)
![PKR](https://img.shields.io/badge/currency-PKR-black?style=for-the-badge)

[**Live demo**](https://99profitcalculator.pages.dev) · [How it works](#how-the-price-is-calculated) · [Customize](#configuration) · [Deploy](#deploy) · [Contribute](#contributing)

</div>

---

## What is 99 Profit Calculator?

A single-page web app that prices a product the way Pakistani COD sellers actually do it: product cost, plus delivery, plus a fixed profit for that price range, rounded up to a price ending in **99**.

Most calculators online are built around marketplace fees in dollars or percentage margins. This one is built around **PKR, delivery charges and slab-based profit**, with an interface that mixes English and Roman Urdu so it feels natural to use.

> **Built for Pakistan.** The currency, default slabs and delivery charge reflect typical Pakistani cash-on-delivery selling. The code is MIT licensed, so anyone can fork it and adapt the currency, slabs and language for another market.

## Free forever, the promise

- **No signup.** Open the page and use it.
- **No ads.** Nothing is sold to you or about you.
- **No tracking.** Your numbers never leave your browser.
- **Open source.** MIT licensed, read it, fork it, host your own copy.

## Features

**Pricing**

| | |
|---|---|
| **Slab-based profit** | Set how much you want to earn on each price range instead of a flat percentage |
| **Delivery charges** | Default PKR 100, adjustable up to PKR 500 |
| **99 ending** | Total is rounded up to the next price ending in 99, and the rounding adjustment is shown separately |
| **Real profit** | Shows what you keep after rounding, not just the target |

**Workflow**

| | |
|---|---|
| **Quick presets** | One-tap sample prices, plus a slider for fast what-if checks |
| **Copy summary** | One click copies base price, delivery, selling price and profit |
| **PNG export** | Download the summary as an image to send on WhatsApp |
| **Saved settings** | Custom slabs and delivery are stored in your browser |

**Quality**

| | |
|---|---|
| **Responsive** | Works on phones, tablets and desktops |
| **Accessible** | Keyboard navigation, dialog focus handling, reduced-motion support |
| **Zero dependencies** | One HTML file, no build step |
| **SEO ready** | Meta tags, Open Graph, JSON-LD structured data, sitemap |

## Who is it for?

- Facebook and Instagram page owners selling with cash on delivery
- Resellers and COD dropshippers
- Small shop owners who list products on a website or WhatsApp
- Marketplace sellers who want a quick floor price before adding platform fees

## Quick start

There is no build step and no dependencies.

```bash
git clone https://github.com/YOUR-USERNAME/99-profit-calculator.git
cd 99-profit-calculator
```

Then open `index.html` in your browser. That is all.

## How the price is calculated

```text
Exact Total  = Base Price + Delivery + Slab Profit
Final Price  = Exact Total rounded up to the next number ending in 99
Your Profit  = Final Price - (Base Price + Delivery)
```

Example with the default settings (delivery PKR 100):

| Base price | Slab profit | Exact total | Final price | Your profit |
|---|---|---|---|---|
| PKR 700 | PKR 250 | PKR 1,050 | PKR 1,099 | PKR 299 |
| PKR 1,740 | PKR 1,000 | PKR 2,840 | PKR 2,899 | PKR 1,059 |
| PKR 6,500 | PKR 2,000 | PKR 8,600 | PKR 8,699 | PKR 2,099 |

### Default profit slabs

| Product price range | Profit |
|---|---|
| PKR 500 – 999 | PKR 250 |
| PKR 1,000 – 5,000 | PKR 1,000 |
| PKR 5,001 – 10,000 | PKR 2,000 |
| PKR 10,001 – 20,000 | PKR 2,500 |
| PKR 20,001 – 50,000 | PKR 5,000 |
| PKR 50,001 – 100,000 | PKR 8,000 |

Prices outside these ranges use the nearest slab, and the app tells you when that happens.

### What is not included

Marketplace commission (for example Daraz), payment gateway fees and taxes are **not** added automatically. If you sell through a marketplace or accept card payments, add the expected fee to your slab profit so it is covered. Results are estimates for pricing guidance, so please check them against your own costs.

## Configuration

**In the app:** open **Settings**, switch to **Custom**, then edit delivery charges and your own price ranges. Overlapping or incomplete ranges are flagged, and valid changes save automatically.

| Setting | Limit |
|---|---|
| Delivery charges | PKR 0 – 500 |
| Price ranges | Any number of ranges, must not overlap |
| Profit per range | Any amount from PKR 0 |

**In the code:** to change the defaults for everyone (for example in a fork), edit `DEFAULT_CONFIG` near the top of the script in `index.html`:

```js
const DEFAULT_CONFIG = {
  delivery: 100,
  slabs: [
    { from: 500, to: 999, profit: 250 },
    { from: 1000, to: 5000, profit: 1000 }
    // ...
  ]
};
```

## Deploy

It is a static site, so it runs on any static host.

**Cloudflare Pages (recommended, free)**

1. Push the repository to GitHub.
2. In Cloudflare go to **Workers & Pages → Create → Pages → Connect to Git** and select the repository.
3. Framework preset **None**, build command empty, output directory empty.
4. Save and deploy. Every `git push` redeploys automatically.

**GitHub Pages, Netlify or Vercel**

Point the host at the repository root. No build command is needed.

> If you fork the project, replace the live URL in `index.html` (canonical, Open Graph and structured data), `robots.txt` and `sitemap.xml` with your own.

## Privacy

All calculations run in your browser. Custom settings are saved in `localStorage` on your own device and are never sent anywhere. The only external request is Google Fonts.

## Project structure

```text
.
├── index.html          # The whole app: markup, styles and script
├── robots.txt          # Crawler rules
├── sitemap.xml         # Sitemap
├── _headers            # Security and cache headers (Cloudflare Pages)
├── site.webmanifest    # Web app manifest
├── og-image.png        # Social sharing image
├── docs/
│   └── logo.png        # README logo
├── LICENSE
└── README.md
```

## Roadmap

- [ ] Marketplace and payment-gateway fee percentage
- [ ] Return / refusal (RTO) buffer for COD orders
- [ ] Urdu script interface
- [ ] Unit tests for slab and 99-rounding logic

## Contributing

Issues and pull requests are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Commit and push your changes
4. Open a pull request

If you change the default slabs, please update the tables in this README too.

## License

Released under the [MIT License](LICENSE). © 2026 Azsolutionspro

Developed by [Azsolutionspro](https://azsolutionspro.pages.dev/)
