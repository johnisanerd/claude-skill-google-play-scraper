# Actor index: Google Play API

The primary Actor for this skill, plus the Actors worth chaining for adjacent intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Play API | google play scraper | `johnvc/google-play-api` | community | Pay per event: `app_returned` about $0.00075 per app row in search mode; `app_detail_returned` about $0.015 per app-detail lookup; `review_returned` about $0.00075 per review row. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| The iOS side of the same app | `johnvc/apple-app-store-reviews-api` | Apple App Store reviews for cross-platform sentiment. |
| iOS keyword rankings | `johnvc/apple-app-store-search` | App Store search positions for the same keywords. |
| iOS listing metadata | `johnvc/apple-app-store-product-api` | Version, price, and listing details on iOS. |

## How to extend

1. Fetch the input schema: `apify actors info "johnvc/google-play-api" --input --json --user-agent apify-awesome-skills/apify-google-play-scraper 2>/dev/null`
2. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
