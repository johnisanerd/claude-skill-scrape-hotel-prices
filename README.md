# claude-skill-scrape-hotel-prices

A [Claude and agent skill](https://agentskills.io/specification) that scrapes hotel prices from Google Hotels into structured JSON, powered by the [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a destination query plus check-in and check-out dates and it returns every listed property with nightly and total rates (display string plus numeric value), rating, review count, amenities, coordinates, images, and a property token you can chain into reviews or photo pulls. Export to JSON or CSV, or feed the rows straight into a pipeline.

## Install

```bash
npx skills add johnisanerd/claude-skill-scrape-hotel-prices
```

The skill lives in the `apify-scrape-hotel-prices/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-hotel-price-monitoring](https://github.com/johnisanerd/claude-skill-hotel-price-monitoring)
