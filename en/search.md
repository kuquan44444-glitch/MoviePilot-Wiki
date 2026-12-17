---
title: Search
description: How to search media information and resources
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Search, English
editor: markdown
dateCreated: 2024-05-30T09:50:20.987Z
---

# Searching Media Information

On the web management page, click the search icon or press `ctrl+K`/`command+k` to open the combined search window; after entering keywords you can choose to search media information or people.

`Settings -> Search -> Media Data Source` can set the media information sources shown when searching, ordered by the sequence selected in settings.

# Searching Resources

1. Through `Settings -> Search -> Search Sites`, set the site scope used for movie/TV and subtitle search; the more sites selected, the slower the search.

2. Through `Settings -> Search -> Filter Rules`, globally set resource types to filter out, avoiding unwanted data. For example, if I have no Dolby playback device, in `Default Filter Rules` I can set the exclusion: `Dolby[\s.]+Vision|DOVI|[\s.]+DV[\s.]+|杜比视界`, so Dolby Vision resources do not appear in any search scenario. It can be combined with search priority.

3. V3 prefers the streaming search results page: after search starts, the page continuously shows search progress, the current keyword and real-time result previews, rather than a blank page waiting for all sites to return.

## Music Search

V3 adds a "Music" entry point to combined search, supporting MusicBrainz metadata search by song, album or artist. After choosing a music result, you can continue searching site resources, submit a download or create a music subscription.

Music search sites can be set separately. On the web, open `Settings → Search → Music Search Sites`; in the iOS, Android and HarmonyOS apps, open `Subscriptions and Search → Music Search Sites`. The backend and corresponding client need updating together.

When nothing is checked, by default all enabled music-supporting sites are searched. Temporarily specifying sites before searching only takes effect for that search. Changing the music search scope does not change movie/TV, subtitle or subscription site settings.

Music resource search sends the music category to selected sites. Some sites are aggregated movie sites but have lossless music, disc or concert branches; V3 chooses the corresponding branch by the music category in the site index; the site does not need separate maintenance as a music-only site.

Music search uses the same site Cookie, User-Agent, proxy and rate limit configuration as movies and TV shows. For site configuration see [Sites](/en/site).

> MoviePilot's music flow handles search, downloading and organizing, and does not build an independent music library. The iOS app can search and play single tracks indexed by a configured media server; for web playback use the media server's own player.
{.is-info}

## Media Library Search in the iOS App

A "Media Library" category is added to global search in the iOS app. After entering keywords and choosing this category, the search overlay closes and opens the media library results page, with the keyword carried into the results page search box; filter controls can switch all, TV shows or music. After choosing a TV show, first choose a season and episode already in the media server library, then it plays in the app's native player; movies and single tracks can play directly. This feature depends on the accompanying backend version providing media library search and media stream interfaces.

### Exact Search
After searching media information, click the search icon on the card, or enter the media detail page and click search; this is `exact match` search, and results only include resources for the corresponding media information.

Before exact search, media information must be recognized first. If the currently set media recognition source is inconsistent with the media information source currently being browsed, a matching conversion occurs; **sometimes because name, year and other data differ between TheMoiveDb and Douban, Bangumi and other channels, conversion may be inconsistent and nothing is found.** If this happens, searching media information again and choosing a data source consistent with the recognition source for browsing is recommended.


### Fuzzy Search
In the combined search window, choose searching `site resources`; this gives `fuzzy search` results, directly showing data returned by site search without filter rules, priority rules and other processing.

# Streaming Search Experience

V3's resource search page keeps the page interactive during search and updates search status in real time:

- The top shows current progress text, not just an empty loading frame
- While searching, result previews and counts are shown in real time
- After search finishes, it switches back to full results, the filter bar and result statistics
- If the browser environment or proxy does not support streaming connections, it automatically falls back to normal request search

> If you enable a reverse proxy, allowing longer proxy timeouts and enabling `http2` is recommended, avoiding streaming search or log requests being cut early by the proxy.
{.is-info}

# AI Smart Recommendations

When the system has an intelligent assistant configured and `AI_RECOMMEND_ENABLED` enabled, the resource search results page supports `AI Smart Recommendations`.

Usage:

- First complete a normal resource search
- Narrow the scope with filters as needed
- Then run `AI Smart Recommendations` to let the intelligent assistant further filter and sort current results

Current behavior characteristics:

- Recommendations are based on current search results and do not replace original site search
- When switching from `Original Results` to `AI Recommendation Results`, current filter conditions are saved automatically
- Switching back to `Original Results` automatically restores the original filter conditions

For intelligent assistant configuration see [Intelligent Assistant](/en/agent) and [Configuration Reference](/en/configuration).
