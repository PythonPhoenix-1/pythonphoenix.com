# pythonphoenix.com

This repository is the public marketing website for [pythonphoenix.com](https://pythonphoenix.com). It describes **Phoenix Sort**, a Windows desktop app from Phoenix Rocketworks that watches folders and sorts files into category folders.

The site is plain HTML and CSS. There is no build step, no npm install, and no paid hosting. After the owner merges to `main`, GitHub Pages can publish the files for free.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `pricing.html` | Pricing and Polar Buy button |
| `download.html` | Download and install |
| `privacy.html` | Privacy policy template |
| `terms.html` | Terms of service template |
| `refunds.html` | Refund policy template |
| `404.html` | Not-found page |
| `CNAME` | Custom domain: `pythonphoenix.com` |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |
| `robots.txt` | Allows crawlers and points to the sitemap |
| `sitemap.xml` | Lists the public pages |
| `assets/style.css` | Site styles |
| `assets/img/logo.png`, `assets/img/logo-256.png` | Detailed Phoenix Rocketworks logo for the home-page hero (512 and 256 PNG) |
| `assets/img/icon-128.png` | Flat phoenix-and-rocket icon used in the header at 44 px |
| `favicon.ico, assets/img/favicon-32.png, assets/img/favicon-16.png` | Browser tab icons, made from the flat icon |
| `apple-touch-icon.png` | Home-screen icon for iPhone/iPad, made from the flat icon |
| `assets/img/og-image.png` | Preview image shown when a link is shared (Open Graph / Twitter) |
| `assets/brand/` | Source logo, icon, and X avatar files |
| `assets/screenshots/` | Folder for product screenshots later |
| `README.md` | This guide |

## Confirmed values already filled in

| Value | Where it appears |
| --- | --- |
| Price: `$19.99` | `pricing.html` |
| Price note: one-time purchase for 2 PCs, all 1.x updates, 14-day free trial, no card required | `pricing.html` |
| Polar Checkout Link | Buy button `href` on `pricing.html` |
| Contact email: `support@phoenixrocketworks.com` | All pages (footer), plus FAQ and legal pages |
| Refund window: 14 days | `refunds.html` |
| Refund processing time: 5-10 business days | `refunds.html` |

## Placeholders the owner must fill in

Unknown values are written as double-brace tokens. To find every one, search the repository for `{{`.

Do not put secrets, API keys, Polar organization IDs, benefit IDs, license keys, or customer data in this repository.

| Placeholder | Used on | What to put there |
| --- | --- | --- |
| `{{DOWNLOAD_URL}}` | `download.html` | The installer download URL. Until this is replaced, the page shows “Download coming soon” |
| `{{APP_VERSION}}` | `download.html` | The current Phoenix Sort version |
| `{{SYSTEM_REQUIREMENTS}}` | `download.html` | Extra requirements, such as the minimum Windows version. Do not guess |
| `{{BUSINESS_ADDRESS}}` | `privacy.html` | Optional business address, or a short note that none is published |
| `{{LEGAL_LAST_UPDATED}}` | `privacy.html`, `terms.html`, `refunds.html` | The date the legal pages were last reviewed |
| `{{LICENSE_TERMS}}` | `terms.html` | License grant details: number of devices, personal and/or commercial use |
| `{{LIABILITY_NOTE}}` | `terms.html` | Warranty disclaimer and limitation of liability, after legal review |
| `{{GOVERNING_LAW}}` | `terms.html` | Governing law and venue, after legal review |
| `{{PRIVACY_RIGHTS_NOTE}}` | `privacy.html` | Privacy rights that apply to visitors and customers |

`CNAME`, `robots.txt`, and `sitemap.xml` must not contain placeholders.

## Preview locally

1. Open `index.html` in a browser, or
2. In a terminal, go to this repository folder and run:

```bash
python -m http.server
```

Then visit `http://localhost:8000/`.

Internal links use relative paths so the same files work at `https://pythonphoenix-1.github.io/pythonphoenix.com/` and later at `https://pythonphoenix.com/`. The `404.html` page uses root-relative links such as `/index.html`, which work on the custom domain.

## Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to **main** and the folder to **/ (root)**.
5. Click **Save**.
6. Under **Custom domain**, enter `pythonphoenix.com` and click **Save**. The `CNAME` file already in this repository sets the same domain.
7. After DNS is set and the certificate is issued, tick **Enforce HTTPS**. That checkbox can take up to 24 hours to become available.

## Polar checkout overlay

The Buy button on `pricing.html` can open Polar’s checkout overlay. In the Polar dashboard, add `pythonphoenix.com` (and `www.pythonphoenix.com`) to the allowed embed hosts. If those hosts are missing, the overlay will not open and the button still works as a normal link to Polar’s hosted checkout.

## Legal pages

`privacy.html`, `terms.html`, and `refunds.html` are **templates**. Each page shows a visible draft banner. Review them, ideally with a lawyer, before launch. They are not legal advice.

## How changes are made

Changes go through a branch and a pull request into `main`. The owner reviews and merges. Do not push directly to `main`.
