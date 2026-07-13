# Luma Event Scraper — REST API & curl examples

Call the hosted **[Luma Event Scraper](https://apify.com/logiover/luma-event-scraper)** over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from the Apify Console → **Settings → Integrations**.

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~luma-event-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchUrls": ["https://lu.ma/sf", "https://lu.ma/nyc"],
    "maxResults": 1000
  }'
```

## City dropdown, CSV output

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~luma-event-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "city": "london", "maxResults": 300 }' \
  -o luma-events.csv
```

## Async run for a large multi-city map

```bash
# 1) start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~luma-event-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "searchUrls": ["https://lu.ma/sf", "https://lu.ma/nyc", "https://lu.ma/london", "https://lu.ma/berlin"], "maxResults": 5000 }'

# 2) poll status with the returned run id
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) fetch items when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Notes

- `format` can be `json`, `csv`, `xlsx`, `html`, `xml` or `jsonl`.
- `maxResults: 0` = no limit (busy cities can have hundreds of upcoming events).
- No Luma credentials are ever required.

➡️ Full docs & pricing: https://apify.com/logiover/luma-event-scraper
