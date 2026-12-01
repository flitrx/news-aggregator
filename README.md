# News Aggregator

A static news aggregator with seven sections — tech, crypto, world news, energy,
investing, Arduino/maker, and biotech — that pulls fresh headlines on open and
refreshes every 15 minutes.

## How it works

Plain HTML/CSS/JS, no server code, no database, no API keys. Headlines come from:

- Hacker News API (tech) and DexScreener API (crypto movers), called directly
- PubMed E-utilities (biotech papers), called directly
- RSS feeds (TechCrunch, Cointelegraph, Decrypt, Google News, BBC, Guardian,
  Al Jazeera, EIA Today in Energy, OilPrice, Electrek, Yahoo Finance,
  MarketWatch, Seeking Alpha, Hackaday, Arduino Blog, Adafruit, SparkFun,
  ScienceDaily) fetched through the rss2json relay, with allorigins.win and
  cors.dev as fallbacks

A fresh snapshot of headlines is baked into the page, so it shows content even
before the live fetch lands. Headlines are cached locally for one hour.

## Run it

Open `index.html` in a browser, or serve the folder with any static host.

## Hosting

This is a static site, so it runs on any static host. GitHub Pages works:
Settings → Pages → deploy from the `main` branch. A custom domain can be
added there too.
