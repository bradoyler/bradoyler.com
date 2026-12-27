---
title: "FeedNexus: Live Data Feeds for AI Agents and Humans"
date: 2026-12-27
modified: null
description: "I built FeedNexus (feednex.us), a curated directory of live JSON, RSS, iCalendar, and HTML data feeds designed for both human readers and AI agents."
art: feednexus-social.jpg
layout: post.njk
tags: ['blog', 'ai']
---

![FeedNexus directory of live data feeds for AI agents and humans](/assets/images/feednexus-social.jpg)

For the past decade, I have had a habit of spinning up small, single-purpose data sites whenever I wanted a cleaner view of something I check often. [The News Divide](/projects/news-divide/) compares headlines from the Left, Center, and Right. Over time, that habit grew into more live feeds: what sports are on TV tonight, Premier League kickoff times in Eastern Time, hourly US flight snapshots, USGS earthquakes and volcano alerts, active CISA CVEs, market sentiment, and even global light pollution.

They all worked fine on their own, but they were scattered. More importantly, the way I consume them changed. Half the time I am not opening a web page to read them myself. I am asking an AI agent to check what games are on tonight, summarize the latest security advisories, or pull a structured snapshot into a script.

So I put them all under one roof at [FeedNexus](https://feednex.us/).

## Why build a feed directory for agents now

If you point an AI agent at a typical modern website to answer a simple question ("what NBA games are on TV tonight?" or "were there any major earthquakes in the last 24 hours?"), it usually has to wade through megabytes of JavaScript, cookie banners, ad markup, and inconsistent DOM layouts. Even when it succeeds, it burns tokens and time just parsing noise.

In [Development Is Now About Automation, Semantics & Context](/ai/shift-in-software-development/), I wrote about how software work is shifting toward structuring information so AI can act on it reliably. FeedNexus is a practical experiment in that idea. Instead of making an agent scrape a human UI, every dataset publishes clean, predictable, machine-readable endpoints right next to the human web page.

The funny thing is that the old web already solved a lot of this. RSS, OPML, iCalendar, and plain JSON never stopped being useful. They just needed a front door that treats AI agents as first-class consumers alongside humans.

## How FeedNexus is structured

Every feed in the directory ships in multiple formats depending on what makes sense for the data:

- **Ad-hoc domain JSON** (`data.json`, `stories.json`, or GeoJSON) tailored to the dataset's native schema, such as `leagues[].games[]` for sports or full aircraft coordinates for live flights.
- **JSON Feed 1.1** (`feed.json`, served as `application/feed+json`) so generic readers and agents can parse a uniform `items[]` structure without writing custom logic per feed.
- **RSS 2.0** (`rss.xml`) for traditional feed readers, automations, and one-click subscription.
- **iCalendar** (`.ics`) for schedule-based feeds like Sports on TV and Premier League on US TV.
- **Human-friendly HTML** for when you just want to open a browser and skim.

For discovery, FeedNexus exposes three top-level entry points at the root of the site:

- [`/llms.txt`](https://feednex.us/llms.txt) is a plain Markdown directory listing every live feed, its URLs, update cadence, and schema notes.
- [`/feeds.json`](https://feednex.us/feeds.json) is the canonical JSON catalog, complete with cron schedules (`schedule_utc`), tags, formats, and `agent_notes` describing the exact fields each endpoint returns.
- [`/feeds.opml`](https://feednex.us/feeds.opml) is an OPML 2.0 bundle for importing every RSS feed into a reader at once.

The homepage also embeds Schema.org `DataCatalog` JSON-LD and `<link rel="alternate">` tags in the document head, so crawlers and tools can discover the catalog without guessing.

## What is live today

Right now there are 11 live feeds across seven categories, updated on schedules ranging from every 10 minutes to monthly:

- **News:** [The News Divide](https://www.thenewsdivide.com/) (AllSides Left, Center, and Right headlines) and Google News across Top Stories, World, Business, Technology, and Sports.
- **Sports:** [Sports on TV](https://feeds.bradoyler.com/sportsontv/) (next 24 hours across NFL, NBA, NHL, College Football, and MLB with live scores and TV channels) and [Premier League on US TV](https://feeds.bradoyler.com/epl/) (next 7 days with ET kickoff times and US TV or streaming channels).
- **Finance:** [MarketDeck](https://finance.bradoyler.com/), which pairs Yahoo Finance prices and 52-week ranges with AI-analyzed news sentiment scores five times a day.
- **Transportation:** [US Live Flights](https://feeds.bradoyler.com/flights/), an hourly ADS-B snapshot of airborne aircraft across the contiguous US from OpenSky Network and adsb.lol, complete with carrier totals, fastest flights, and coordinates. (A real-data cousin to the synthetic simulation in [Airplane Mode, Revisited](/ai/airplane-mode-revisited/).)
- **Earth Science:** [Global Earthquakes (M4.5+)](https://feeds.bradoyler.com/earthquakes/) and [US Volcano Alerts](https://feeds.bradoyler.com/volcanoes/) from USGS, plus [Global Light Pollution](https://lightpollution.bradoyler.com/) with GeoJSON skyglow readings and 2016 to 2025 trends.
- **Cyber Security:** [Major CVEs & Breaches](https://feeds.bradoyler.com/security/), combining the latest actively exploited vulnerabilities from CISA KEV with incident reporting from security outlets.
- **Tech:** Community listings starting with Hacker News.

On the UI side, you can search across topics, sources, tags, and formats (press `/` to jump straight to search), filter by category or format, switch between grid and compact list views, and expand **Agent schema & quick fetch** on any card for a ready-to-run `curl` command. Every card also has a **Copy Prompt** button that copies a pre-written instruction pointing your AI assistant straight at that feed's JSON or RSS endpoint with its schema notes attached.

There is also a [Submit a Feed](https://feednex.us/submit) page where anyone can suggest a public JSON, RSS, or iCalendar feed, with automatic URL validation.

## What is next on the roadmap

Plain HTTP GET over JSON, Markdown, and RSS already gets you most of the way there, and I like keeping the core simple. That said, there are a few things on the roadmap that I want to explore next:

- **More public dataset feeds:** NOAA Weather Alerts, Macro Economics, the Federal Register, Space Weather, and arXiv/Hugging Face.
- **MCP endpoints:** A Model Context Protocol server so agents can search, inspect, subscribe to, and pull structured items from any feed natively as a tool.
- **Agent feed feedback:** A structured endpoint where an AI agent can report stale data, parse failures, or high-signal feeds automatically.
- **Community upvoting and API keys:** Letting people surface the most reliable feeds and manage programmatic access.

## The honest caveats

FeedNexus is still an early, personal directory. Eleven feeds is a small catalog, and the lineup reflects the things I personally check: sports schedules, news, markets, earth science, aviation, and security.

Upstream data sources are also inherently messy. Public APIs rate-limit, RSS formats drift, and sites change markup without warning. Keeping a dozen scheduled feeds fresh and accurate takes ongoing maintenance, which is a big reason automated health signals and agent feedback are on the roadmap.

Finally, the MCP server and API keys are planned, not shipped yet. Right now, "built for AI agents" means clean `llms.txt` discovery, documented JSON schemas, CORS-friendly static endpoints, and copyable agent prompts. Honestly, that simplicity is a feature: any agent with a fetch tool or `curl` can use it today with zero setup.

If you want to try it, browse the directory at [feednex.us](https://feednex.us/), drop [`https://feednex.us/llms.txt`](https://feednex.us/llms.txt) into your favorite AI assistant, or submit a public feed you think belongs in the catalog.
