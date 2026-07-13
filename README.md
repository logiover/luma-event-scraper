# Luma Event Scraper — Scrape lu.ma Events, Dates, Venues & Host Leads (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/luma-event-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/luma-event-scraper)
[![No login](https://img.shields.io/badge/No%20login-required-2ea44f)](https://apify.com/logiover/luma-event-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/luma-event-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/luma-event-scraper)

> ### ▶️ [Run Luma Event Scraper on Apify →](https://apify.com/logiover/luma-event-scraper)
> Open the Actor, click **Try for free**, pick a city, and get structured event data + host leads in seconds.

**Scrape events from Luma (lu.ma) — the events platform behind the AI, crypto, startup and design scenes — by city, category or community page, with no login, no API key and no token.** The **Luma Event Scraper** returns the event name, date/time, timezone, venue and GPS coordinates (or an online flag), price/free status and guest count — plus every host's name, website and social handles (Twitter/X, Instagram, LinkedIn, YouTube, TikTok) — in clean structured JSON, read straight from the site's own public event data.

It's two tools in one: an **event dataset** for trend tracking and calendars, and an **event-host lead engine** where every row becomes a targeted outreach contact. Pick a city from the dropdown or paste any public Luma URL, pull thousands of events per run, and export to CSV, JSON or Excel. A practical **lu.ma API alternative** for event intelligence and organizer lead generation. This repository is the **documentation and usage guide**; the Actor runs on the Apify platform.

---

## 🏆 Why this Luma Scraper?

- **50+ fields per event** — full event, venue, geo, pricing and host detail.
- **Thousands of events per run** — city and place pages paginate the full upcoming set.
- **Host lead engine** — organizer name, website, verified flag and 5 social handles per row.
- **City quick-pick or any URL** — 20 built-in cities, or paste any public Luma page.
- **Venue + latitude/longitude** — map events precisely, or flag online ones cleanly.
- **Pay per result** — predictable pricing, free tier to try.

## ✅ What you get (output fields)

One clean row per event, read from lu.ma's public data:

| Field | Description |
|-------|-------------|
| `id` | Luma event ID |
| `name` / `url` | Event name and public lu.ma URL |
| `startAt` / `endAt` / `timezone` | Start time, end time and IANA timezone |
| `eventType` / `locationType` / `isOnline` | Event type, offline/online/hybrid location, online flag |
| `venueName` / `venueAddress` | Venue name and full street address (in-person events) |
| `city` / `region` / `country` / `countryCode` | Location breakdown |
| `latitude` / `longitude` | GPS coordinates (in-person events) |
| `isFree` / `priceValue` / `priceCurrency` | Free flag, ticket price and ISO currency |
| `requiresApproval` / `isSoldOut` / `spotsRemaining` | Registration flags and remaining capacity |
| `guestCount` / `ticketCount` | Registered guests and tickets issued |
| `coverImage` | Event cover image URL |
| `hostName` / `hostUsername` / `hostUrl` | Host name, username and profile URL |
| `hostWebsite` / `hostBio` / `hostIsVerified` | Host website, bio and verified flag |
| `hostTwitter` / `hostInstagram` / `hostLinkedin` / `hostYoutube` / `hostTiktok` | Host social handles |
| `allHosts` | Names of every co-host/organizer |
| `calendarName` / `calendarSlug` / `calendarUrl` | Community/calendar name, slug and URL |
| `calendarTwitter` / `calendarInstagram` / `calendarLinkedin` | Calendar social handles |
| `sourceUrl` | The Luma page this event was collected from |
| `scrapedAt` | ISO 8601 scrape timestamp |

## 💡 Use cases

- **Event-host lead gen** — build outreach lists of organizers and communities (website + socials) by city or niche, for sponsors, venues and sponsorship sales.
- **Event & market intelligence** — track which cities, communities and topics (AI, crypto, startups) are heating up week over week using guest counts and dates.
- **Aggregators & calendars** — power a curated city or topic event calendar or newsletter from a scheduled run.
- **Community & BD prospecting** — find active hosts and recurring meetups (via `calendarName`/`calendarSlug`) to partner, sponsor or speak at.
- **Sponsorship targeting** — filter by `guestCount`, `isFree` and location to find high-value events worth sponsoring.
- **Research & ML** — feed dates, geo, guest counts and pricing into trend models and dashboards.

## 🚀 Quick start

### 1. Apify Console (no code)

1. Open **[Luma Event Scraper](https://apify.com/logiover/luma-event-scraper)** and click **Try for free**.
2. Pick a **City** from the dropdown (e.g. San Francisco) — no URL needed — or paste any public Luma page under **Luma URLs**.
3. Click **Start**, then export from the **Output / Dataset** tab.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/luma-event-scraper \
  --input '{ "city": "sf", "maxResults": 200 }'
```

### 3. API / curl

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~luma-event-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchUrls": ["https://lu.ma/sf", "https://lu.ma/nyc"],
    "maxResults": 1000
  }'
```

### 4. apify-client (JavaScript)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/luma-event-scraper').call({
  searchUrls: ['https://lu.ma/sf', 'https://lu.ma/london'],
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. apify-client (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/luma-event-scraper").call(run_input={
    "city": "nyc",
    "maxResults": 500,
})

for ev in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(ev["name"], "—", ev.get("startAt"), "—", ev.get("hostName"))
```

More detailed examples live in [`examples/`](./examples).

## ⚙️ Input

Pick a city from the dropdown **or** supply Luma URLs. Everything else is optional.

| Field | Type | Description |
|-------|------|-------------|
| `city` | select | Quick-pick a city to scrape its upcoming events — no URL needed. 20 options: `sf`, `nyc`, `la`, `london`, `paris`, `berlin`, `amsterdam`, `lisbon`, `toronto`, `austin`, `miami`, `chicago`, `seattle`, `denver`, `boston`, `singapore`, `bengaluru`, `dubai`, `tokyo`, `sydney`. Ignored if you supply Luma URLs. |
| `searchUrls` | array | Optional. Luma page URLs copied from the site — a city page (`lu.ma/london`), a discover category, or any public calendar/community page. Overrides the city quick-pick. City & place pages paginate the full upcoming set. |
| `maxResults` | integer | Global cap across all URLs. `0` = no limit (a busy city can have hundreds of upcoming events). Default `200`. |
| `maxResultsPerSearch` | integer | Per-URL cap. `0` = no per-URL cap. |
| `useProxy` | boolean | Route requests through Apify Proxy (auto IP rotation). Recommended on (default). |
| `proxyConfiguration` | object | Apify Proxy settings. The default group works well against Luma; select RESIDENTIAL if you hit persistent blocks. |
| `maxConcurrency` | integer | How many Luma URLs to process in parallel (1–10). Default `3`. |

> **Finding a page URL:** browse [lu.ma](https://lu.ma), open a city like `lu.ma/sf` or a discover category, or any public community calendar, and copy the URL into `searchUrls`. City and place pages paginate through every upcoming event automatically.

## 📤 Output

One JSON object per event — **50+ fields**. Trimmed sample record:

```json
{
  "id": "evt-8DRVhINH9LTM7T4",
  "name": "AI Builders Meetup: Agents in Production",
  "url": "https://lu.ma/example-event",
  "startAt": "2026-07-18T18:00:00.000Z",
  "endAt": "2026-07-18T21:00:00.000Z",
  "timezone": "America/Los_Angeles",
  "eventType": "in-person",
  "locationType": "offline",
  "isOnline": false,
  "venueName": "SPUR Urban Center",
  "venueAddress": "654 Mission St, San Francisco, CA 94105, USA",
  "city": "San Francisco",
  "region": "California",
  "country": "United States",
  "countryCode": "US",
  "latitude": 37.7885,
  "longitude": -122.3996,
  "isFree": true,
  "priceValue": null,
  "priceCurrency": null,
  "requiresApproval": true,
  "isSoldOut": false,
  "spotsRemaining": 34,
  "guestCount": 266,
  "ticketCount": 300,
  "coverImage": "https://images.lumacdn.com/uploads/v3/.../cover.jpg",
  "hostName": "Bay Area AI",
  "hostUsername": "bayareaai",
  "hostUrl": "https://lu.ma/user/bayareaai",
  "hostWebsite": "https://example.com",
  "hostIsVerified": true,
  "hostTwitter": "bayareaai",
  "hostInstagram": "bayareaai",
  "hostLinkedin": "/company/bay-area-ai",
  "hostYoutube": "bayareaai",
  "hostTiktok": null,
  "allHosts": ["Bay Area AI"],
  "calendarName": "Bay Area AI",
  "calendarSlug": "bayareaai",
  "calendarUrl": "https://lu.ma/bayareaai",
  "sourceUrl": "https://lu.ma/sf",
  "scrapedAt": "2026-07-12T16:20:00.000Z"
}
```

Fields the host or calendar leaves blank are returned as `null`.

## 🔌 Integrations & automation

- **Schedules** — refresh your event map and host lead list daily or weekly.
- **Webhooks** — trigger a downstream workflow the moment a run finishes.
- **Google Sheets / Airtable** — push new events or host leads straight into a spreadsheet.
- **CRM / database / BI** — store the raw dataset for outreach, warehousing and dashboards.
- **Zapier / Make / n8n / Pipedream** — build automated event-tracking and outreach pipelines via the Apify API.

## 📦 Export formats

Every run's dataset exports to **CSV, JSON, JSONL, Excel (XLSX), HTML and XML** — from the Console **Output / Dataset** tab or via the Apify API.

## ❓ FAQ

### Do I need a Luma account or API key?
No. The Actor reads public lu.ma event data — no login, no token, no API key required, only an Apify account.

### Is this a lu.ma unofficial API or Luma API alternative?
Effectively, yes. Luma has no open public events API, so this Actor works as an unofficial **lu.ma API / Luma API alternative** — it reads the site's own public event data and returns clean, structured rows.

### Which pages can I scrape?
Any public Luma page that lists events: city pages (`lu.ma/sf`, `lu.ma/nyc`, `lu.ma/london`, `lu.ma/paris`…), discover category pages, and public calendar/community pages. Or just pick a city from the dropdown — no URL needed.

### How do I get event host contact details from Luma?
Each event row carries the organizer name, website and social handles (Twitter/X, Instagram, LinkedIn, YouTube, TikTok), so a single city run becomes a targeted event-host outreach list for sponsors and venues.

### Does it get online (virtual) events too?
Yes. Each event has a `locationType` and an `isOnline` flag; in-person events also include the full venue address plus latitude and longitude.

### How many events can I scrape per run?
Thousands. City and place pages paginate the full upcoming set; use `maxResults` to cap large runs, and pass several cities in one run to build a wide event map.

### How do I export Luma events to CSV or JSON?
Run the Actor on any public lu.ma page or city, then open the **Output / Dataset** tab and export to CSV, JSON or Excel — ready for your spreadsheet, CRM or BI tool.

### Can I scrape multiple cities in one run?
Yes — put several city URLs in `searchUrls` (e.g. `lu.ma/sf`, `lu.ma/nyc`, `lu.ma/london`) and raise `maxResults` to build a multi-city event map in a single job.

### Do I need a proxy?
Apify Proxy is recommended and enabled by default for the highest success rate; adjust `proxyConfiguration` (e.g. RESIDENTIAL) if you hit persistent blocks.

### Is it free?
There's a free tier to try it, then simple pay-per-result pricing. See the **Pricing** tab on the [Actor page](https://apify.com/logiover/luma-event-scraper).

## 🔗 Related actors by logiover

- **[Meetup Scraper](https://apify.com/logiover/meetup-scraper)** — Meetup.com events, groups and member counts.
- **[LinkedIn Company Scraper](https://apify.com/logiover/linkedin-company-scraper)** — enrich host companies with full firmographics.
- **[LinkedIn Profile Scraper](https://apify.com/logiover/linkedin-profile-scraper)** — research organizers with public profile data.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)** — 180+ actors across real estate, jobs, crypto, social media and B2B data.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/luma-event-scraper

Licensed under the [MIT License](./LICENSE) · © 2026 logiover · Not affiliated with or endorsed by Luma. "Luma" and "lu.ma" are trademarks of their respective owner.
