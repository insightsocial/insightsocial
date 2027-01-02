# InsightSocial — review and social media data: Chrome extension, API and MCP server

> Public review and social media data two ways, under one account. A free
> [Chrome extension](https://chromewebstore.google.com/detail/insightsocial-free-review/cddgiejchlkeedmhjeodlcjdiddlcdld)
> exports the reviews, comments, posts and profiles on the page you have open, on 28 sites
> (Google Maps, Amazon, Trustpilot, the app stores, Yelp, TripAdvisor, TikTok, X, LinkedIn,
> YouTube, Reddit and more), to Excel, CSV or Google Sheets, no code required. A
> [REST API](https://www.insightsocial.app/social-media-api) and
> [hosted MCP server](https://www.insightsocial.app/mcp) return public data from 106
> platforms to scripts and AI agents.

[**Install from Chrome Web Store →**](https://chromewebstore.google.com/detail/insightsocial-free-review/cddgiejchlkeedmhjeodlcjdiddlcdld)
&nbsp;·&nbsp; [Website](https://www.insightsocial.app)
&nbsp;·&nbsp; [Pricing](https://www.insightsocial.app/pricing)
&nbsp;·&nbsp; [API docs](https://www.insightsocial.app/docs)
&nbsp;·&nbsp; [What's new](https://www.insightsocial.app/whats-new)

<sub>**Last verified 2026-12-19:** extension v4.20.0 (the Chrome Web Store build) · API catalogue (106 platforms, 1,236 public endpoints) · pricing. Full capability matrix, plan limits and known-stale claims: **[FACTS.md](FACTS.md)**. The live version of the same facts is [insightsocial.app/facts](https://www.insightsocial.app/facts).</sub>

---

## What it does

The extension reads the page you already have open, in your own Chrome, with the session
you already have, then hands you the results as rows. Your password and cookies never
leave the browser, and there is nothing to configure beyond installing it. Rows sync to
your own account as a run progresses, so they are waiting in the web dashboard when it
finishes.

### Social platforms

| Platform | Pages it works on | What a run collects |
|---|---|---|
| **X (Twitter)** | Home Feed · Explore · Single Post · Profile · Followers list · Following list · Your Likes · Search · Hashtag · List · Community | Posts, replies, followers, following, liked posts |
| **LinkedIn** | Home Feed · Profile · Company · Single Post | Posts, a profile, a post's reactions and comments |
| **TikTok** | Single Video · Profile · Hashtag · Search | Videos, video transcripts, followers, following, users from a search |
| **YouTube** | Video · Shorts · Channel · Playlist · Search Results · Home Feed | Comments and replies, video transcripts (one video, a channel or a playlist), the videos on a channel, search or home feed |
| **Reddit** | Single Post · Subreddit · User Profile | Posts and their full comment trees, a user's comments |
| **Pinterest** | Search Results | Pins and profiles |

Runs keep going when you switch to another tab or app. A few pages still need their tab
in front (X search and hashtags, some LinkedIn single posts, Google Maps reviews), and the
side panel says so before you start.

### Review, discussion and search sites

| Site | What a run collects |
|---|---|
| **Google Maps** | A place's reviews and the owner's replies; the businesses in a search (name, phone, website, rating), up to about 2,000 with *Whole map area* |
| **Amazon** | A product's reviews (sign in to Amazon first); the products in a search or a Best Sellers list, with rank, ASIN, price and rating |
| **Trustpilot** | A company's reviews, with stars, dates, verified flags and the company's replies |
| **Google Play** · **App Store** | An app's reviews, newest first, with the developer's replies |
| **Yelp** | A business's reviews, with the owner's replies |
| **TripAdvisor** | A hotel's, restaurant's or attraction's reviews, every language, with owner responses |
| **Etsy** | Reviews of a listing or a whole shop, with the seller's replies |
| **Steam** | A game's reviews, newest first, recommended or not |
| **Product Hunt** | A product's reviews and a launch's comments |
| **Hacker News** | A whole comment thread, however deep |
| **Quora** | The answers to a question, with their comments |
| **Blind** | The comments on a post |
| **Notion** | Public Notion pages and databases |
| **Google Search** | The results of one search on www.google.com, up to 10 pages: rank, title, URL, snippet, ads, "People also ask" |
| **Indeed** | The jobs in a search, with company, salary range, location and date |
| **Telegram** | A channel's or group's messages (views, forwards, reactions) and a group's member list |
| **Discord** | A server channel's messages and its member list |

One page per run, no bulk list of URLs. Very large pages stop at a row or time limit, and
the side panel says where it stopped; everything collected up to then is kept. Each site
asks Chrome for access the first time you use it; nothing extra is requested at install.
The extension only reads: it never posts, rates, votes, replies or messages. Overview:
[insightsocial.app/scraper/reviews](https://www.insightsocial.app/scraper/reviews).

### API platforms

The [API](https://www.insightsocial.app/docs) reads 106 platforms, 1,236 public endpoints in
all, with one key, priced per endpoint in credits. The live list, with every path,
parameter and price, is the public catalogue at
[api.insightsocial.app/v1/endpoints](https://api.insightsocial.app/v1/endpoints) (no key
needed).

| Group | Platforms |
|---|---|
| **Social and video** | TikTok · LinkedIn · X (Twitter) · YouTube · Reddit · Pinterest · Bluesky · Truth Social · Snapchat · Telegram · Twitch · Kick · Rumble · Kwai · Douyin · Xiaohongshu (RedNote) · Quora · TikTok Shop · Weibo · Zhihu · Substack · Nextdoor · Mastodon · Lemmy · Discord |
| **Reviews, shops and travel (beta)** | Amazon · Google Play · App Store · Trustpilot · G2 · Yelp · Tripadvisor · Airbnb · Booking.com · Etsy · Walmart · eBay · AliExpress · Target · Best Buy · Wayfair · The Home Depot · Kohl's · Sephora · H&M · IKEA · Kroger · Google Shopping · Shopify · and more |
| **Everything else (beta)** | GitHub · Hacker News · Product Hunt · Stack Overflow · Hugging Face · npm · PyPI · Wikipedia · Google News · Google Trends · Yahoo Finance · Polymarket · Zillow · Redfin · job boards · Apple Maps · Bing · Spotify · Steam · and more |

185 endpoints on 24 platforms are **stable** and return one unified schema (TikTok 31,
LinkedIn 31, X 22, YouTube 19, Reddit 15 among them). The other 1,051 are **beta**: live and
priced like the rest, but they return each source's own fields under our naming rules, and
those fields may change ([what beta means](https://www.insightsocial.app/docs/schema/conventions)).

## How it works

1. **Install** the extension from the Chrome Web Store and sign in with Google.
2. **Open** a supported page: a Google Maps search, an Amazon product, a TikTok profile, a subreddit.
3. **Open the InsightSocial side panel** and pick what to collect. Rows sync to your account as the run goes.
4. **Open the [dashboard](https://www.insightsocial.app/portal/history)** to filter the results and export them: Google Sheets, CSV, Excel, JSON or Markdown, a share link, or **Open in ChatGPT or Claude**.

Export happens in the dashboard, not the side panel. The extension collects; the dashboard
stores and exports.

## Use cases

- **[Competitor analysis](https://www.insightsocial.app/use-cases/competitor-analysis)** — export a rival's Trustpilot, Google Maps or app store reviews and sort by one and two stars.
- **[Lead lists](https://www.insightsocial.app/scraper/google-maps-scraper)** — the businesses in a Google Maps search, with phone, website and rating.
- **[Audience research](https://www.insightsocial.app/use-cases/audience-research)** — followers of TikTok and X profiles, reactions and comments on LinkedIn posts.
- **[Content research](https://www.insightsocial.app/use-cases/content-research)** — top TikToks for a hashtag, a YouTube channel's videos and transcripts, viral X posts.

## Pricing

Scraping and reading your results in the dashboard are unlimited on every plan. The
extension meters only **rows you export**, and only on Free. API calls are priced per
endpoint in credits.

| | Free | Pro | 30-day pass |
|---|---|---|---|
| **Price** | $0 forever | **$9.99/mo**, or **$7.99/mo** billed yearly ($95.88/yr) | **$19** once, no renewal |
| Extension exports | 200 rows a month | **Unlimited**: no row limit, no per-row fees | Unlimited for 30 days |
| API credits | The same 200 a month, shared with exports | 10,000 a month, separate from exports | 10,000 for the 30 days |
| Scraping + dashboard | Unlimited | Unlimited | Unlimited |
| Sites | All 28 | All 28 | All 28 |
| Export formats | All | All | All |
| Scheduled scrapes | Yes | Yes | Yes |
| Data history | Unlimited | Unlimited | Unlimited |
| Contact enrichment | 50 websites a month | Unlimited | 50 websites a month |
| Ask your data · priority support | — | Yes | — |

Only need a few more rows on Free? One-time packs of **1,000 for $5** or **2,500 for $8**
never expire. API credits top up with one-time packs of **5,000 for $13**, **10,000 for
$20** or **25,000 for $39**, which never expire and stack on any plan. No credit card for
the free plan.

[Full pricing →](https://www.insightsocial.app/pricing)

## FAQ

**Is this safe for my account?**
The extension runs inside your normal browser session and reads what the page itself
loads. No cloud worker signs in as you, and we never receive your password or cookies.
Collected rows sync to your own account so you can use the dashboard, and contact
enrichment visits the websites already in your rows from our server; neither one touches
the platform on your behalf. All automated reading carries some risk: sites such as
LinkedIn, Telegram and Discord may restrict accounts that automate, so keep volumes modest
or use a secondary account.

**How do I export data?**
Open the [dashboard](https://www.insightsocial.app/portal/history), pick a run, and export:
Google Sheets, CSV, Excel (.xlsx), JSON or Markdown, a share link, or Open in ChatGPT or
Claude. Every format works on the free plan. Re-exporting a row you already paid for is free.

**What counts against my limit?**
On Free, only exported rows: 200 a month. You can scrape as much as you want and read all of
it in the dashboard for free. Pro and the 30-day pass export without a limit.

**Do scheduled scrapes work when my browser is closed?**
No. Schedules fire from Chrome itself (Chrome alarms), so Chrome has to be running; a turn
missed by more than an hour is skipped rather than run late. The API is server-side and
needs no browser.

**Where is my data stored?**
Rows are buffered in your browser and synced to your own account as a run progresses.
Synced data is readable only by your account, and is never deleted on any plan.

**What can't it do?**
Private messages; LinkedIn search, hashtag and group pages; TikTok's For You feed; Reddit
search; Pinterest profiles, boards and single pins (Pinterest works from search results);
anything behind a login you don't have; and bulk lists of URLs in one run. The full list is in
[FACTS.md](FACTS.md#not-supported-extension).

**Is there an API?**
Yes, since 2026-09-22. `https://api.insightsocial.app/v1` returns public data from 106
platforms as JSON (1,236 public endpoints), authenticated with an `x-api-key` header and
priced per endpoint in credits. The first 10 qualifying calls are free, and failed or empty
calls cost nothing. Start with the [Quickstart](https://www.insightsocial.app/docs/quickstart),
or set up a coding agent with `npx -y insightsocial init`
([CLI + MCP server](https://github.com/insightsocial/cli)). Claude, ChatGPT and other AI apps
connect to the hosted MCP server at `https://api.insightsocial.app/mcp` with one URL and a
sign-in ([setup](https://www.insightsocial.app/mcp)). API facts are in [FACTS.md](FACTS.md#api).

**Which browsers?**
Chrome and Chromium-based browsers, version 114+. No Firefox or Safari build.

## Roadmap

- More sites and more pages per site — ongoing
- Zapier and Make integrations — not shipped
- Language SDKs (Python, Node) — not shipped; use the REST API, the CLI or the OpenAPI spec

[See the public changelog →](https://www.insightsocial.app/whats-new)

## Support

- Email: **support@insightsocial.app**
- Dashboard: **https://www.insightsocial.app/portal/history**

## About

InsightSocial is built by independent makers shipping in public. Follow along:
- Twitter/X: [@dovy_dev](https://x.com/dovy_dev)
- Blog: [insightsocial.app/blog](https://www.insightsocial.app/blog)

---

*InsightSocial is not affiliated with any platform, review, discussion or search site it
reads, including ByteDance, X Corp, Microsoft, Google, Amazon, Reddit and Pinterest. All
platform and site names are trademarks of their respective owners.*
