# claude-skill-google-play-scraper

A [Claude and agent skill](https://agentskills.io/specification) for google play scraper, powered by the [Google Play API](https://apify.com/johnvc/google-play-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Search returns ranked apps with title, developer, rating, downloads band, and package name; product mode returns the full listing with version, update dates, content rating, ads and IAP flags, and data safety declarations; reviews mode returns text with rating, likes, and dates. Per-country storefronts, pay per result.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-play-scraper
```

The skill lives in the `apify-google-play-scraper/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Play API](https://apify.com/johnvc/google-play-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-play-store-rankings](https://github.com/johnisanerd/claude-skill-play-store-rankings)

## License

MIT
