# Luma Event Scraper — JavaScript (apify-client) examples

Call the hosted **[Luma Event Scraper](https://apify.com/logiover/luma-event-scraper)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client).

## Install

```bash
npm install apify-client
```

## Run and read results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/luma-event-scraper').call({
  searchUrls: ['https://lu.ma/sf', 'https://lu.ma/london'],
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const ev of items) {
  console.log(`${ev.name} — ${ev.startAt} — ${ev.city} — host: ${ev.hostName}`);
}
```

## Build an event-host lead list (organizer + socials)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/luma-event-scraper').call({
  searchUrls: ['https://lu.ma/sf', 'https://lu.ma/nyc'],
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const leads = items
  .filter((e) => e.hostName)
  .map((e) => ({
    host: e.hostName,
    website: e.hostWebsite,
    twitter: e.hostTwitter,
    linkedin: e.hostLinkedin,
    instagram: e.hostInstagram,
    event: e.name,
    guests: e.guestCount,
    url: e.url,
  }));

console.table(leads);
```

## Filter to high-value in-person events

```javascript
const { items } = await client.dataset(run.defaultDatasetId).listItems();
const bigInPerson = items.filter((e) => !e.isOnline && (e.guestCount ?? 0) >= 100);
console.log(`${bigInPerson.length} large in-person events`);
```

➡️ Full docs & pricing: https://apify.com/logiover/luma-event-scraper
