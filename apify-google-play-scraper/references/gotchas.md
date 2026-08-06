# Gotchas: Google Play API (`johnvc/google-play-api`)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event, plus a platform fee of about $0.00001 per dataset row. Charge events:

- `app_returned`: about $0.00075 per app row in search mode (BRONZE tier at the time of writing).
- `app_detail_returned`: about $0.015 per app-detail lookup (BRONZE tier at the time of writing).
- `review_returned`: about $0.00075 per review row (BRONZE tier at the time of writing).

Confirm the live price before a large batch:

```bash
apify actors info "johnvc/google-play-api" --json \
  --user-agent apify-awesome-skills/apify-google-play-scraper \
  2>/dev/null
```

Worked estimates for this skill:

- Search and review rows: about $0.00075 each. 100 reviews are about $0.075.
- Listing lookups: about $0.015 per app.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Actor-specific notes

- `product_id` is the Android package name exactly as it appears in the Play URL (`id=` parameter). A wrong package finishes cleanly with one `errorMessage` row, and you are not charged for it.
- Search returns 20 apps per upstream page; reviews also page 20 at a time. `max_results` caps both and the run handles paging.
- `downloads` is the public band Google shows ("10,000,000+"), a string, not an exact count.
- Detail rows carry `dataSafety`, `containsAds`, and `hasInAppPurchases`; the booleans are null when the listing does not state them.
- `country` plus `language` change rankings, review mix, and sometimes availability; keep them fixed across runs you intend to compare.
- Detail lookups are priced per lookup; search and review rows are two orders of magnitude cheaper.

## Error recovery

- A failed run emits a single row whose `errorMessage` explains the failure in plain terms; rows that never arrived are not charged.
- Transient upstream failures: retry once before changing inputs.
- Input rejections happen before any charge; fix the named field and re-run.
- If a run stops early at your budget limit, rows already delivered are kept and billed; raise the limit or narrow the input.
