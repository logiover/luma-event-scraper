# Luma Event Scraper — Apify CLI examples

Run the hosted **[Luma Event Scraper](https://apify.com/logiover/luma-event-scraper)** from your terminal. No Luma login, no API key — just an Apify account.

## Install & log in

```bash
npm install -g apify-cli
apify login
```

## Single city via the dropdown

```bash
apify call logiover/luma-event-scraper --input '{ "city": "sf", "maxResults": 200 }'
```

## Multiple cities in one run (event map) from a file

Create `input.json`:

```json
{
  "searchUrls": [
    "https://lu.ma/sf",
    "https://lu.ma/nyc",
    "https://lu.ma/london"
  ],
  "maxResults": 2000,
  "maxConcurrency": 3
}
```

Then:

```bash
apify call logiover/luma-event-scraper --input-file input.json
```

## Host lead generation (organizer + socials)

```bash
apify call logiover/luma-event-scraper --input '{
  "searchUrls": ["https://lu.ma/sf", "https://lu.ma/nyc"],
  "maxResults": 1000,
  "proxyConfiguration": { "useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"] }
}'
```

## Export the resulting dataset

```bash
apify datasets get-items <DATASET_ID> --format csv > luma-events.csv
apify datasets get-items <DATASET_ID> --format json > luma-events.json
```

➡️ Full docs & pricing: https://apify.com/logiover/luma-event-scraper
