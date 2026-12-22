# CellBurn — Landing Page

Static landing page for **CellBurn** (metabolism / weight-management supplement), with
BuyGoods checkout. Dark/orange premium theme, scroll animations, testimonial videos
(loop + mute toggle), 2/6/3 pricing kits, FAQ accordion.

## Structure

```
index.html          # entry (root → "/" resolves, no 404)
assets/css          # fonts, bootstrap-icons, aos, site styles
assets/js           # aos
assets/img          # product, kits (2/3/6), badges, payment cards
videos              # testimonial clips (mp4)
vercel.json         # { "cleanUrls": true, "trailingSlash": false }
```

## Deploy (Vercel)

Import the repository in Vercel using the **Other** preset (no build, Output Directory `./`).
Since `index.html` is at the root, `/` resolves directly — no 404.
