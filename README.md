# InsightSocial — social media data API, MCP server and Chrome extension

> Public social media data two ways, under one account. A
> [REST API](https://www.insightsocial.app/social-media-api) and
> [hosted MCP server](https://www.insightsocial.app/mcp) return profiles, posts, comments,
> followers and search from 61 platforms (TikTok, LinkedIn, X, YouTube, Reddit, Pinterest,
> Bluesky, Telegram, Twitch, GitHub, Wikipedia, Steam and more) for scripts and AI agents.
> A free Chrome extension exports the same kinds of data from 6 of them to Excel, no code
> required.

[**Install from Chrome Web Store →**](https://chromewebstore.google.com/detail/insightsocial-free-social/cddgiejchlkeedmhjeodlcjdiddlcdld)
&nbsp;·&nbsp; [Website](https://www.insightsocial.app)
&nbsp;·&nbsp; [Use cases](https://www.insightsocial.app/use-cases)
&nbsp;·&nbsp; [API docs](https://www.insightsocial.app/docs)
&nbsp;·&nbsp; [What's new](https://www.insightsocial.app/whats-new)

<sub>**Last verified: extension 2026-10-17 (v4.6.1 on the Chrome Web Store; v4.7.0 additions marked "from v4.7.0") · API 2026-11-16 · pricing 2026-12-17.** Full capability matrix, plan
limits and known-stale claims: **[FACTS.md](FACTS.md)**.</sub>

---

## What it does

InsightSocial scrapes the social platforms you're already logged into — directly from your browser — then hands you the results as a spreadsheet. The scraping never routes through a third-party server, your password and cookies are never shared with us, and there's nothing to configure beyond installing the extension. Rows sync to your own account as a run progresses, so results are already waiting in the web portal when it finishes.

### Supported platforms & sources

6 social platforms. A "source" is a page type the extension recognizes.

| Platform | Sources |
|---|---|
| **X (Twitter)** | Home Feed · Explore · Single Post · Profile · Followers list · Following list · Your Likes · Search · Hashtag · List · Community |
| **LinkedIn** | Home Feed · Profile · Company · Single Post |
| **TikTok** | Single Video · Profile · Hashtag · Search |
| **Reddit** | Single Post · Search Results · Subreddit · User Profile comments (from v4.7.0) |
| **YouTube** | Video · Shorts · Channel (Videos or Shorts tab) · Search Results · Home Feed |
| **Pinterest** | Search Results |

Runs keep going when you switch to another tab or app (since v4.5.0). A few pages
still need their tab in front, such as X search and hashtags, and the side panel says
so before you start.

### Review and discussion sites (from v4.7.0)

Extension v4.7.0 adds ten review and discussion sites. Version 4.6.1, the build on the
Chrome Web Store until 4.7.0 clears review, cannot read them; installed extensions
update themselves once it is published.

| Site | What a run collects |
|---|---|
| **Trustpilot** | A company's reviews, with stars, dates, verified flags and the company's replies |
| **Google Maps** | A place's reviews and the owner's replies (sign in to Google first; keep the tab in front) |
| **Amazon** | A product's reviews on Amazon's storefronts (sign in to Amazon to see more than the few shown signed out) |
| **Etsy** | Reviews of a listing or a whole shop, with the seller's replies |
| **Steam** | A game's reviews, newest first, recommended or not |
| **Product Hunt** | A product's reviews and a launch's comments |
| **Hacker News** | A whole comment thread, however deep |
| **Quora** | The answers to a question, with their comments |
| **Blind** | The comments on a post |
| **Notion** | Public Notion pages and databases |

One page per run. Each site asks Chrome for access the first time you use it; nothing
extra is requested at install. Rows export from the same portal, in the same four
formats. Overview: [insightsocial.app/scraper/reviews](https://www.insightsocial.app/scraper/reviews).

What each one actually captures — and what it deliberately doesn't — is in
[FACTS.md](FACTS.md).

### API platforms

The [API](https://www.insightsocial.app/docs) reads 61 platforms, 937 endpoints in all,
with one key, paid in API credits. Each platform's endpoints and prices:
[insightsocial.app/docs](https://www.insightsocial.app/docs/endpoint-pricing).

| Group | Platforms |
|---|---|
| **Social and video** | TikTok · LinkedIn · X (Twitter) · YouTube · Reddit · Pinterest · Bluesky · Truth Social · Snapchat · Telegram · Twitch · Kick · Rumble · Kwai · Douyin · Xiaohongshu (RedNote) · Quora · TikTok Shop · Weibo · Zhihu · Substack · Nextdoor |
| **More platforms (beta)** | Amazon creator storefronts · App Store · Apple Music · Behance · Dailymotion · Deezer · DEV Community · Discord · Dribbble · Fandom · Flickr · GitHub · Google Ads Transparency · Google News · Google Trends · Gumroad · Hacker News · Hugging Face · Ko-fi · Lemmy · Letterboxd · Linktree · Lnk.Bio · Mastodon · Medium · MyAnimeList · npm · Polymarket · Product Hunt · Shopify stores · SoundCloud · Spotify · Stack Overflow · Stan Store · Steam · Vimeo · Wikipedia · Yahoo Finance · Yelp |

Posts, profiles, comments and transcripts come back in one shared shape on every
platform. Endpoints marked beta, which include everything in the second row, return the
source's own structure with snake_case keys, string ids and ISO times, and their fields
may change ([what beta means](https://www.insightsocial.app/docs/schema/conventions)).

## How it works

1. **Install** the extension from the Chrome Web Store and sign in with Google.
2. **Open** a supported page (e.g. a TikTok profile, a LinkedIn company page, a subreddit).
3. **Click the InsightSocial side panel** and pick what to scrape. The extension scrolls + collects in the background, syncing rows to your account as it goes.
4. **Open the [web portal](https://www.insightsocial.app/portal/history)** to filter the results and export them — Google Sheets, CSV, Excel or JSON.

Export happens in the portal, not the side panel. The extension collects; the portal
stores and exports.

## Use cases

- **[Audience research](https://www.insightsocial.app/use-cases/audience-research)** — pull followers from TikTok profiles, engaged audiences from LinkedIn company pages, creators behind a hashtag.
- **[Competitor analysis](https://www.insightsocial.app/use-cases/competitor-analysis)** — track what competitor accounts post, who engages, what hashtags they ride.
- **[Content research](https://www.insightsocial.app/use-cases/content-research)** — pull top-performing TikToks for a hashtag, viral X posts, YouTube search results.

## Pricing

Scraping and browsing your results are unlimited on every plan. On Free, the extension
meters only **rows you export**: 1 credit per row, 500 a month. Pro exports without any
limit. API calls are priced per endpoint in credits.

| | Free | Pro | 30-Day Pass |
|---|---|---|---|
| **Price** | $0 forever | **$9.99/mo**, or **$7.99/mo** billed yearly ($95.88/yr) | **$19** once, no renewal |
| Extension exports | 500 rows a month | **Unlimited**: no row limit, no per-row fees | Unlimited for 30 days |
| API credits / month | The same 500, shared with exports | 10,000, separate from exports | Not included |
| Scraping + dashboard | Unlimited | Unlimited | Unlimited |
| Platforms | All 6 | All 6 | All 6 |
| Formats | Sheets · CSV · Excel · JSON | Sheets · CSV · Excel · JSON | Sheets · CSV · Excel · JSON |
| Scheduled scrapes | Yes | Yes | Yes |
| Data history | Unlimited | Unlimited | Unlimited |
| Ask AI · unlimited contact enrichment · priority support | — | Yes | — |

Only need a few more rows on Free? One-time packs of **1,000 for $5** or **2,500 for $8**
never expire. Larger packs (5,000 for $13, 10,000 for $20, 25,000 for $39) top up API
credits. No credit card for the free plan.

[Full pricing →](https://www.insightsocial.app/pricing)

## FAQ

**Is this safe for my account?**
The extension runs inside your normal browser session and mimics human scrolling. Nothing sits between you and the platform — no cloud worker signs in as you, and we never receive your password or cookies. Collected rows do sync to your own account so you can use the portal, and contact enrichment (Pro) visits bio-link pages server-side; neither one touches the platform on your behalf. That said, all scraping carries some risk — use a secondary account if you're doing high volume.

**How do I export data?**
Open the [web portal](https://www.insightsocial.app/portal/history), pick a session, and export — Google Sheets, CSV, Excel (.xlsx) or JSON, with per-platform column sets. All four formats work on the free plan. The side panel doesn't produce files; it shows your remaining credits and links through.

**What counts against my limit?**
On Free, only exported rows. You can scrape as much as you want and read all of it in the dashboard for free — the meter moves when you take rows out. Pro and the 30-Day Pass export without a limit.

**Do scheduled scrapes work when my browser is closed?**
No. Schedules fire from Chrome itself (Chrome alarms), so Chrome has to be running; a turn missed by more than an hour while the browser was closed is skipped rather than run late. A run that starts in a background window keeps going on every social platform (since v4.5.0).

**Where is my data stored?**
Rows are buffered in your browser (IndexedDB) and synced to your own account as a run progresses, so they're waiting for you in the web portal. Synced data is readable only by your account, and is never deleted on any plan.

**What can't it do?**
Private accounts you don't follow, anything behind a login you don't have, LinkedIn search, TikTok's For You feed, Pinterest profiles, boards and single pins (Pinterest works from search results), and bulk lists of URLs in one run. YouTube channels, searches and the home feed have been supported since v4.6.0. The full list is in [FACTS.md](FACTS.md).

**Is there an API?**
Yes, since 2026-09-22. `https://api.insightsocial.app/v1` returns public data from 61
platforms as JSON (937 endpoints, most of them beta), authenticated with an `x-api-key` header and paid in credits (Pro includes
10,000 API credits a month, separate from its unlimited exports; Free shares its 500). Failed calls and empty results are free. Start with the
[Quickstart](https://www.insightsocial.app/docs/quickstart), or set up a coding agent
with `npx -y insightsocial init` ([CLI + MCP server](https://github.com/insightsocial/cli)).
Claude, ChatGPT and other AI apps can connect to the hosted MCP server at
`https://api.insightsocial.app/mcp` with one URL and a sign-in ([setup](https://www.insightsocial.app/mcp)).
API facts are in [FACTS.md](FACTS.md#api).

**Which browsers?**
Chrome and Chromium-based browsers, version 114+. No Firefox or Safari build.

## Roadmap

- More platforms and more sources per platform — ongoing
- Zapier integration — exploring, nothing shipped
- Deeper contact enrichment — in progress

[See the public changelog →](https://www.insightsocial.app/whats-new)

## Support

- Email: **support@insightsocial.app**
- Web portal: **https://www.insightsocial.app/portal/history**

## About

InsightSocial is built by independent makers shipping in public. Follow along:
- Twitter/X: [@dovy_dev](https://x.com/dovy_dev)
- Blog: [insightsocial.app/blog](https://www.insightsocial.app/blog)

---

*InsightSocial is not affiliated with ByteDance, X Corp, Microsoft, Google, Reddit or Pinterest, or with any other platform, review or discussion site it reads. All platform and site names are trademarks of their respective owners.*
