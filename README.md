# Purandar Sahu — Digital Business Card

A minimal, interactive digital business card for Purandar Sahu and Pinku Digital Point.

**Website:** https://card.purandarsahu.in/ (subject to deployment and DNS activation)

## Features

- Navy blue and gold design with front and back faces.
- Tap or click to flip with a smooth 3D animation.
- Keyboard support and reduced-motion preference support.
- Fixed 340 × 194 CSS pixel design, with a smaller layout for narrow screens.
- No external libraries or tracking scripts.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Card layout, styling, interaction and metadata |
| `favicon.svg` | Browser icon |
| `robots.txt` | Crawler instructions |
| `sitemap.xml` | Search engine URL discovery |
| `CNAME` | Custom domain configuration |

## Deployment

1. In GitHub Pages settings, select Deploy from a branch, `main`, `/ (root)`.
2. Configure the DNS CNAME record `card` to `purandar-sahu.github.io` (DNS only).
3. Set the custom domain to `card.purandarsahu.in` and enable HTTPS when available.

## Search engine optimization

Includes page title, meta description, canonical URL, Open Graph metadata, Twitter card metadata, Person JSON-LD, robots.txt and sitemap.xml. Submit the sitemap in Google Search Console after deployment. Indexing is not guaranteed.

## Development

Pinku Digital Point team
