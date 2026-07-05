# Ignite n Watch — Site

Marketing landing page + privacy policy for [Ignite n Watch](https://www.etsy.com/shop/IgniteNWatch),
a print-on-demand apparel brand. Static HTML/CSS, no build step, no framework.

## Structure

| File | Purpose |
|---|---|
| `index.html` | Landing page — logo, tagline, links to Etsy shop and socials |
| `privacy-policy.html` | Required for Pinterest API app registration (Trial/Standard access) |
| `logo.png` | Brand mark, copied from `pod-store/branding/ignite-n-watch-logo.png` |

## Deploy

This repo is connected to Cloudflare Pages via Git integration — every push to `main`
auto-deploys. No manual upload step.

## Updating

Keep `logo.png` in sync manually if the brand asset in `pod-store/branding/` changes;
this is a copy, not a symlink, so it won't update itself.
