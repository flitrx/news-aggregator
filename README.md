# News Aggregator

A free, fast, no-sign-up news front page — seven sections of live headlines,
plus a Top Headlines front page, in one static page. No server, no database,
no API keys, no account.

**Live site: https://flitrx.github.io/news-aggregator/**

## What it is

One page that pulls the latest headlines from across tech, crypto, world news,
energy, markets, maker/DIY, and biotech, and refreshes itself every 15 minutes.
A fresh snapshot of headlines is baked into the page, so it shows content the
moment it opens — even before the live fetch lands, and even if a feed is
temporarily unreachable.

## Sections

| Section | What you get |
|---|---|
| **Top Headlines** | The newest stories across all sections, right at the top |
| **Tech** | Hacker News + TechCrunch |
| **Crypto** | Cointelegraph, Decrypt, plus a DexScreener movers strip |
| **World** | Google News, BBC, Guardian, Al Jazeera |
| **Energy** | EIA Today in Energy, OilPrice, Electrek |
| **Investing** | Yahoo Finance, MarketWatch, Seeking Alpha |
| **Maker** | Hackaday, Arduino Blog, Adafruit, SparkFun |
| **Biotech** | PubMed papers + ScienceDaily |

Headlines are de-duplicated, newest first, and cached locally for one hour.

## How it works

Plain HTML/CSS/JS — no build step, no server code. Headlines come from:

- **Called directly, no key:** Hacker News API (tech), DexScreener API
  (crypto movers), PubMed E-utilities (biotech papers)
- **RSS feeds, fetched through a relay:** TechCrunch, Cointelegraph, Decrypt,
  Google News, BBC, Guardian, Al Jazeera, EIA Today in Energy, OilPrice,
  Electrek, Yahoo Finance, MarketWatch, Seeking Alpha, Hackaday, Arduino Blog,
  Adafruit, SparkFun, ScienceDaily — via the rss2json relay, with
  allorigins.win and cors.dev as fallbacks (most publisher RSS feeds don't send
  CORS headers, so a browser can't fetch them directly)

The page auto-refreshes every 15 minutes. A snapshot of headlines is baked in
at build time so the page is never empty.

## Run it yourself

It's a static site — no install, no keys:

- **Easiest:** open `index.html` in any browser.
- **Or serve it:** any static host works — `python3 -m http.server`, Netlify,
  Vercel, Cloudflare Pages, or GitHub Pages (Settings → Pages → deploy from
  the `main` branch). A custom domain can be added in Pages settings.

## Cost

Free. There is nothing to pay for: no API keys, no hosted backend, no
analytics, no ads, no tracking. The RSS relay services used (rss2json,
allorigins.win, cors.dev) are free third-party relays.

## Files

- `index.html` — the whole site: layout, styles, feed list, fetch logic, and
  the baked-in headline snapshot
- `sitemap.xml`, `robots.txt` — search-engine discoverability
- `README.md` — this file
