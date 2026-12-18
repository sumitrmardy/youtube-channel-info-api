# YouTube Channel Info Scraper

> **This repository holds usage examples only.** The scraper itself runs on Apify:
> **[https://apify.com/sumitr_mardy/youtube-channel-info](https://apify.com/sumitr_mardy/youtube-channel-info)** (no install, no server, pay per result).
>
> Examples here: [Python](examples/run.py) · [Node.js](examples/run.mjs) · [cURL](examples/run.sh) · [input.json](examples/input.json)

Export public YouTube channel subscribers, lifetime views, country, joined dates and external links. Discover creators by keyword and compare their recent long-form upload activity. Not affiliated with YouTube or Google.

**No email addresses.** hasBusinessEmail only records whether YouTube presents the sign-in-for-business-email prompt. It does not reveal or verify an address. This Actor never signs in or attempts the email CAPTCHA; email-like addresses in public description text are redacted and mailto/email-containing links are omitted.

## Quick start

```json
{
  "channels": ["@MrBeast", "@veritasium"],
  "includeRecentStats": true
}
```

Discovery:
```json
{
  "searchQueries": ["home workout"],
  "maxChannelsPerSearch": 40,
  "minSubscribers": 10000,
  "includeRecentStats": true
}
```

For video listings, search, Shorts and video details use [YouTube Scraper](https://apify.com/sumitr_mardy/youtube-scraper). For threads and replies use [YouTube Comments Scraper](https://apify.com/sumitr_mardy/youtube-comments-scraper). This Actor focuses on channel profiles and activity.

## Input

| Field | Default | Meaning |
|---|---|---|
| channels | [] | Public @handles, youtube.com/@handle, /channel/UC…, /c/…, /user/… or video URLs. Unicode handles accepted. Bare video IDs are not accepted. |
| searchQueries | [] | Keywords searched with the Channels type filter, up to 20 queries. |
| maxChannelsPerSearch | 20 | 1–500 new saved channels per query after subscriber filtering and global dedupe. |
| includeRecentStats | true | Read first Videos-tab page, up to 30 public long-form uploads. No extra event price. |
| minSubscribers | 0 | Filter using the rounded subscriber count from About. Lower channels omitted and not charged. |
| language | en | Search locale. About/date/count and Videos requests use English for stable parsing. |
| country | US | Client/search country, not a filter on creator country. |

Provide channels or searchQueries; at most 1,000 combined input entries. HTTP and HTTPS YouTube URLs are normalized; credentials, non-YouTube hosts and unsupported URL forms produce free invalid_input rows. Video URLs resolve through public next → video owner data, never /player.

Channel IDs deduplicate globally across handles, URLs, videos and search queries within the running process. Direct inputs run first; subsequent searches do not save or charge those same channels again. Search position counts saved qualifying rows. A search inspects at most max(100, 5×maxChannelsPerSearch), capped at 2,500 candidates; filters or exhausted results can produce fewer than the requested maximum.

## Output

One row per unique successfully saved channel. Every success/failure row always has these same **35 keys**, never null. Missing text is empty, numeric values 0 and arrays [].

| Field | Type |
|---|---|
| inputIndex | number |
| input | string |
| source | string |
| query | string |
| channelId | string |
| handle | string |
| url | string |
| title | string |
| description | string |
| subscribers | number |
| subscribersText | string |
| views | number |
| viewsText | string |
| videos | number |
| videosText | string |
| joinedDate | string |
| country | string |
| links | array |
| linkDomains | array |
| hasBusinessEmail | boolean |
| keywords | array |
| avatar | string |
| banner | string |
| isVerified | boolean |
| recentVideosCount | number |
| avgViewsRecent | number |
| medianViewsRecent | number |
| lastUploadText | string |
| daysSinceLastUpload | number |
| recentStatsIncluded | boolean |
| position | number |
| status | string |
| subStatus | string |
| error | string |
| scrapedAt | string |

links contains objects with title and url; linkDomains are unique external hostnames. Country is the creator-declared country and may be absent. Empty links or country are normal. Joined date is ISO YYYY-MM-DD when supplied. Subscriber counts are rounded as YouTube displays them; lifetime views come from the full About view-count text and are exact as reported there, not a real-time independent measurement. Raw text remains in subscribersText, viewsText and videosText. Hidden/missing counts become 0; inspect raw text before treating 0 as a confirmed zero.

recentVideosCount is the size of the first public Videos-tab page, at most 30. avgViewsRecent and medianViewsRecent use displayed video counts, which may be rounded. Shorts are excluded. Live-only/Shorts-only channels or an absent Videos tab can have zero recent long-form rows. With includeRecentStats=false, recent fields stay empty/zero and recentStatsIncluded=false. With the option enabled, recentStatsIncluded=true even if the channel has no available Videos tab. If an available recent-stat request fails, the channel becomes a free failure rather than silently selling incomplete enrichment.

lastUploadText preserves wording such as 3 days ago. daysSinceLastUpload is approximate: weeks×7, months×30.4375, years×365.25; hours/minutes become fractional days. A value 0 can mean today or unavailable, so inspect lastUploadText. This is not a full upload-history or engagement-rate analysis. Avatar/banner and verification reflect available public metadata.

## Status and pricing

| status / subStatus | Meaning | Channel event |
|---|---|---|
| ok / channel | Unique profile saved, optional recent stats included | Charged |
| no_results / no_results | A search produced no new qualifying channels | Free |
| failed / invalid_input | Unsupported input or configuration | Free |
| failed / not_found, terminated | Channel unavailable | Free |
| failed / http_NNN, blocked, parse_error, network_error | Public data could not be fetched/extracted | Free |
| failed / free_work_limit, cost_limit_reached | Work or spending cap stopped remaining work | Free |

Per saved channel: FREE **$0.002**, BRONZE $0.0015, SILVER $0.0012, GOLD and higher **$0.001**. Recent stats are included at the same rate. Default Actor start is $0.00005 per GB, minimum one event. Failed, empty, duplicate and filtered channels have no channel event; the start fee still applies. Platform usage is included, with no separate URL fee or dataset-item event.

## Reliability and limits

The measured 256 MB spike completed 115/115 About checks over 110 distinct channel IDs: 50 handles, 5 direct-ID rechecks and 60 keyword discoveries. Country filled 87/115, links 79/115 and joined date 115/115; optional missing fields were retained correctly. Discovery used 4 pages. One expected fake-handle HTTP404; no challenge, proxy or retry. Conservative recent-mode cost bound $0.036943/1,000 by assigning all run costs to just the 65 recent-stat rows; see published launch records for product validation. This sample is not a guaranteed success rate or evidence of superiority over a competitor.

Public YouTube JSON can change. About continuation is taken only from the header engagement-panel endpoint; discovery continuation only from the last continuation item. No cookies, API key, sign-in, business email reveal, CAPTCHA solving, residential proxy or player endpoint. At most 3 channels concurrently; each channel's requests are sequential. Ordinary transient failures have bounded retries and one default datacenter fallback. A real bot/consent challenge stops the host immediately with no IP rotation around it. Independent deadlines and a free-work loss guard bound unsuccessful searches.

Deduplication state is in memory. Restart/migration can reprocess work; use channelId for downstream dedupe and prefer moderate batches when exact restart behavior matters. It is not a transactional exactly-once service. Public description/link redaction can remove email-like strings; no contact-address product is provided.

## Public presets

- [YouTube Channel Info Scraper - Subscribers, Views and Links](https://apify.com/sumitr_mardy/youtube-channel-info/examples/youtube-channel-info-scraper-subscribers-views-and-links)
- [Find YouTube Channels by Keyword - Influencer Discovery](https://apify.com/sumitr_mardy/youtube-channel-info/examples/find-youtube-channels-by-keyword-influencer-discovery)
- [YouTube Channel Activity Check - Last Upload and Average Views](https://apify.com/sumitr_mardy/youtube-channel-info/examples/youtube-channel-activity-check-last-upload-and-average-views)

The profile preset disables recent stats for quicker metadata-only exports; the activity/discovery presets enable them. To schedule repeated monitoring, duplicate a task, save your channels/keywords, then create an Apify Console schedule for that saved task and timezone. This Actor does not create schedules automatically.

## API examples

```bash
curl -X POST "https://api.apify.com/v2/acts/sumitr_mardy~youtube-channel-info/run-sync-get-dataset-items?format=json" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"channels":["@MrBeast","@veritasium"],"includeRecentStats":true}'
```

```python
import os
from apify_client import ApifyClient
client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("sumitr_mardy/youtube-channel-info").call(
    run_input={"searchQueries": ["home workout"], "maxChannelsPerSearch": 40,
               "minSubscribers": 10000, "includeRecentStats": True}
)
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row["title"], row["subscribers"], row["avgViewsRecent"], row["status"])
```

Use asynchronous runs for large batches/searches and download the dataset after completion.


<!-- seo:start -->
## What can you do with YouTube channels data?

- Find YouTube creators in a niche for influencer outreach
- Compare subscribers, views and upload activity across channels
- Collect channel links (website, socials) for lead lists

## How to scrape YouTube channels

1. Open the actor and click **Try for free** (an Apify account is free, no card needed).
2. Fill in **Channels** (URLs or @handles) or **Search keywords** to discover channels.
3. Click **Start** and wait for the run to finish.
4. Download the results as JSON, CSV, Excel or HTML, or get them through the API, Zapier, Make, n8n or MCP.

## How much does it cost to scrape YouTube channels?

It costs **$2 per 1,000 channels** on the free plan, less on paid Apify plans, and failed inputs cost nothing. Apify's free plan includes $5 of monthly credit, which covers about **2,500 channels** every month.

## Is it legal to scrape YouTube channels?

This actor only reads publicly available data and does not log in. Scraping public data is generally lawful, but results can include personal data protected by GDPR, CCPA and similar laws, and each website has its own terms. Use the data for legitimate purposes and ask a lawyer if you are unsure.

## Related scrapers

- [YouTube Scraper](https://apify.com/sumitr_mardy/youtube-scraper)
- [YouTube Comments Scraper](https://apify.com/sumitr_mardy/youtube-comments-scraper)

<!-- seo:end -->

## Use it from AI agents (MCP)

Hosted OAuth:
```json
{"mcpServers":{"channels":{"url":"https://mcp.apify.com/?tools=sumitr_mardy/youtube-channel-info"}}}
```

Hosted Bearer alternative:
```json
{"mcpServers":{"channels":{"url":"https://mcp.apify.com/?tools=sumitr_mardy/youtube-channel-info","headers":{"Authorization":"Bearer YOUR_APIFY_TOKEN"}}}}
```

Stdio:
```json
{"mcpServers":{"channels":{"command":"npx","args":["-y","@apify/actors-mcp-server","--tools","sumitr_mardy/youtube-channel-info"],"env":{"APIFY_TOKEN":"YOUR_APIFY_TOKEN"}}}}
```

Ask for public channels or a niche keyword, a subscriber threshold and whether recent long-form activity matters. Inspect status, raw count text and optional-field absence. Do not request email addresses or interpret the business-email prompt as a revealed contact. Combine with [YouTube Scraper](https://apify.com/sumitr_mardy/youtube-scraper) and [YouTube Comments Scraper](https://apify.com/sumitr_mardy/youtube-comments-scraper) for public videos and discussions.


## Node.js

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("sumitr_mardy/youtube-channel-info").call({
  "channels": [
    "@MrBeast",
    "@veritasium"
  ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```
