# Luma Event Scraper — Python (apify-client) examples

Call the hosted **[Luma Event Scraper](https://apify.com/logiover/luma-event-scraper)** from Python with the official [`apify-client`](https://pypi.org/project/apify-client/).

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/luma-event-scraper").call(run_input={
    "searchUrls": ["https://lu.ma/sf", "https://lu.ma/london"],
    "maxResults": 1000,
})

for ev in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(ev["name"], "—", ev.get("startAt"), "—", ev.get("city"), "— host:", ev.get("hostName"))
```

## Host lead list into pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/luma-event-scraper").call(run_input={
    "searchUrls": ["https://lu.ma/sf", "https://lu.ma/nyc"],
    "maxResults": 1000,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)

leads = df[df["hostName"].notna()][
    ["hostName", "hostWebsite", "hostTwitter", "hostLinkedin", "hostInstagram", "name", "guestCount", "url"]
].drop_duplicates(subset="hostName")

print(leads.head(25))
leads.to_csv("luma-host-leads.csv", index=False)
```

## City dropdown, quick run

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/luma-event-scraper").call(run_input={
    "city": "nyc",
    "maxResults": 300,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Scraped {len(items)} New York events")
```

➡️ Full docs & pricing: https://apify.com/logiover/luma-event-scraper
