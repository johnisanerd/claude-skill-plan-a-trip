# claude-skill-plan-a-trip

A [Claude and agent skill](https://agentskills.io/specification) that plans an entire trip end to end: it verifies the anchor event date, prices flights, reasons about drive times and where to sleep each night, prices lodging at each stop, catches sold-out towns and re-bases them, and produces an itinerary with a total-cost table. Powered by the [Google Flights Data Scraper](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) and [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it an origin, an anchor event or destination, rough dates, party size, a budget, and optional airline and hotel rewards programs. It ties the plan to the fixed date, prices the flights and the lodging for each night, works out the driving, totals per-person and overall cost, and outputs a Markdown and an email-ready HTML plan with booking links.

## Install

```bash
npx skills add johnisanerd/claude-skill-plan-a-trip
```

The skill lives in the `apify-plan-a-trip/` folder.

## Powered by

- Actors: [Google Flights Data Scraper](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) and [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo)
- Companion skills: [claude-skill-plan-hotel-stays](https://github.com/johnisanerd/claude-skill-plan-hotel-stays), [claude-skill-plan-flights](https://github.com/johnisanerd/claude-skill-plan-flights)
