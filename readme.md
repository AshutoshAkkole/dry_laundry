# Dry Laundry

A marketing website for a friend's dry-cleaning and laundry business: services, pricing highlights, customer reviews, cleaning tips and contact details. Built with plain JavaScript components, no framework.

## Sections

Header · Home · Services · About us · Tips · Media · Customer reviews (with pagination) · Footer

## Stack

HTML · CSS · JavaScript (ES modules) · Webpack

## Run it

Needs Node 20 or newer.

```bash
npm install
npm run dev      # dev server, opens in the browser
npm run build    # production build into dist/
```

After a build, open `dist/index.html`.

## Layout

```
src/
├── components/   # header, home, services, aboutUs, reviewCard, footer, ...
├── constants.js  # page content
└── index.js
assets/           # images and icons
fonts/
mocks/            # HTML mockups
```
