---
type: Playbook
title: Seasonal peaks
description: Preparing for Black Friday, Christmas and other peaks — evergreen URLs with the year in title and H1, pages kept between seasons, publishing ~6 months ahead, branded promo intents, Merchant Center promotions, measurement around peaks, update rollouts that land in peak season, and real dated refreshes for AI rerankers that favour recent pages.
tags: [seo, seasonal, black-friday, christmas, merchant-center, promotions, measurement, core-update, freshness, chatgpt]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-15T08:56:00Z }
verified: { by: human:martin-aberastegue, at: 2026-12-15T08:57:00Z }
stale_after: 2027-04-28T00:00:00Z
sources:
  - id: sej-lovesac
    resource: "https://www.searchenginejournal.com/ai-assistants-told-shoppers-to-wait-for-a-sale-lovesac-says/601613/"
    title: "Search Engine Journal, AI assistants told shoppers to wait for a sale, Lovesac says (2026-12-15)"
  - id: lovesac-q3
    resource: "https://investor.lovesac.com/news-events/press-releases/detail/172/the-lovesac-company-reports-third-quarter-fiscal-2027"
    title: "Lovesac, third quarter fiscal 2027 results (press release, 2026-12-10)"
  - id: aim-lovesac
    resource: "https://aimmediahouse.com/retail/ai-assistants-told-lovesac-shoppers-to-wait-for-discounts-and-sales-fell-125"
    title: "AIM Media House (Deployed), AI assistants told Lovesac shoppers to wait for discounts (2026-12-11)"
  - id: pm-bf26
    resource: "https://prosperitymedia.com.au/black-friday-ai-search-study-2026/"
    title: "Prosperity Media, Black Friday 2026 in AI Search (Australia; 86-page white paper, Dec 2026, and summary post 2026-12-13)"
  - id: seasonal
    resource: "https://searchind.com/the-complete-guide-to-seasonal-e-commerce-seo/"
    title: "Searchind, The Complete Guide to Seasonal E-commerce SEO (Mar 2026)"
  - id: d2c
    resource: "https://searchind.com/the-complete-d2c-ecommerce-seo-guide-strategies-for-sustainable-growth/"
    title: "Searchind, The Complete D2C Ecommerce SEO Guide (Dec 2025)"
  - id: g-crawl-budget
    resource: "https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget"
    title: "Google Search Central, Large site owner's guide to managing crawl budget"
  - id: g-site-move
    resource: "https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes"
    title: "Google Search Central, Site moves with URL changes (updated 2026-08-20)"
  - id: brodie-loyalty
    resource: "https://brodieclark.com/loyalty-program-promotion-gmc/"
    title: "Brodie Clark, Loyalty programme and promotions in Merchant Center (2025-08-13)"
  - id: brodie-notes
    resource: "https://brodieclark.com/notes/"
    title: "Brodie Clark, Notes (dated SERP-test sightings with screenshots, Jun 2025 – Oct 2026; month anchors)"
  - id: gm-intents
    resource: "https://www.growth-memo.com/p/traditional-intents-can-no-longer"
    title: "Growth Memo, Traditional intents can no longer… (2026-06-01; ~846,000 US sessions; recommendations partly paywalled)"
  - id: status
    resource: "https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history"
    title: "Google Search Status Dashboard, Ranking history (42 entries since Nov 2021) and the per-incident pages, read 2026-10-27"
  - id: field-notes
    resource: "field notes"
    title: "Anonymised observations from one German-market ecommerce shop's GA4, Search Console and Google Ads data, 2024–2026"
  - id: mt-config
    resource: "https://metehan.ai/blog/chatgpt-5-search-configuration/"
    title: "Metehan Yeşilyurt, ChatGPT GPT-5 search configuration files (2025-08-20; page source of one Plus session)"
  - id: mt-recency
    resource: "https://metehan.ai/blog/i-found-it-in-the-code-science-proved-it-in-the-lab-the-recency-bias-thats-reshaping-ai-search/"
    title: "Metehan Yeşilyurt, Recency bias in AI search (2025-10-03; config + Fang et al. arXiv:2509.11353, 7 LLMs)"
  - id: dbb-ecom-seo
    resource: "https://www.debugbear.com/blog/ecommerce-website-seo"
    title: "DebugBear, The complete guide to ecommerce SEO in 2026 (2026-02-04, upd. 2026-04-24; practitioner guide)"
  - id: sp-skincare-bf
    resource: "https://sparktoro.com/blog/how-wed-market-a-400-skincare-device-before-black-friday/"
    title: "SparkToro, How we'd market a $400 skincare device before Black Friday (2026-08-25; worked example)"
---

# Seasonal peaks

Use this page when planning a recurring peak — Black Friday or Black Week, Christmas, back-to-school, a sale event — and when reading its numbers afterwards.

## Rules
- **Give every seasonal page one evergreen URL with no year in the slug**; the year goes in title and H1 ([section 1](#1-one-url-that-lives-all-year)). *Practitioner; Measured, one AI-answer study ([section 7](#7-seasonal-pages-in-ai-answers)).*
- **Keep seasonal pages live between seasons and update them each year** — never delete them after the campaign ([section 1](#1-one-url-that-lives-all-year)). *Practitioner; official on 404s.*
- **Publish or refresh about six months before the peak** — for Black Friday, indexed by summer — and plan from at least 16 months of data ([section 1](#1-one-url-that-lives-all-year), [section 6](#6-indexed-before-interest-rises)). *Practitioner.*
- **Give branded promo questions their own answer pages** — discount codes, student discounts, sale dates ([section 2](#2-branded-promo-intents-and-merchant-center)). *Practitioner.*
- **Run long-lived promotions through Merchant Center**, not only on the site ([section 2](#2-branded-promo-intents-and-merchant-center)). *Practitioner how-to.*
- **Compare peaks with the same weeks of last year, aligned by week**, after listing breaks like a paused feed ([section 3](#3-measuring-around-a-peak)). *Practitioner; field notes.*
- **Check the update calendar before reading a peak:** core updates have landed in November and December ([section 4](#4-updates-that-hit-peak-season)). *Official dates.*
- **Refresh seasonal guides with real changes and a visible updated date before the peak; never fake a date** ([section 5](#5-fresh-dates-for-ai-answers)). *From code; Measured, peer study.*
- **Have seasonal hubs and category pages cited by mid-October:** in one Black Friday study AI answers settled on their sources by mid-November, before search demand peaked ([section 7](#7-seasonal-pages-in-ai-answers)). *Measured, one agency study.*

## Steps
1. **~6 months ahead:** review the last 16+ months of Search Console for seasonal queries and pages; list which seasonal pages exist, which 404 and which carry a year in the slug.
2. **Fix URLs:** move dated pages to one evergreen path with single-hop 301s; restore deleted pages that still earn impressions ([migration](migration.md)).
3. **By mid-summer for Black Friday:** seasonal hub and comparison pages live and indexed ([section 6](#6-indexed-before-interest-rises)).
4. **Refresh content:** update title, H1 (with the year), dates, the factual opening and the offer; keep internal links from navigation and category pages ([category pages](../page-types/category-pages.md)). Show a visible updated date that matches the real edit ([section 5](#5-fresh-dates-for-ai-answers)).
5. **Brand intents:** check where "[brand] discount code", "[brand] Black Friday" and similar queries land; build a policy page if they land on a form ([homepage and brand](../page-types/homepage-and-brand.md)).
6. **Feeds:** set up Merchant Center promotions and sale prices; check feed links and that no feed pause is planned ([feeds and Merchant Center](../channels/feeds-and-merchant-center.md)).
7. **Before the peak:** write down every planned tracking, checkout or feed change and check the [update timeline](../reference/google-updates-timeline.md#updates).
8. **After the peak:** compare the same weeks year on year; keep the page live and note what to change next year.

## 1. One URL that lives all year
- **Evergreen slugs** (`/black-friday/`, not `/black-friday-2024/`). Keep the page between seasons and update content and metadata each year; the year goes in title and H1, where searchers use it. Publish ~6 months before the peak; analyse ≥ 16 months of data. *Practitioner.*[^seasonal]
- **Don't delete after the campaign.** In one shop a Black Week page with ~15,000 impressions in 16 months had been deleted after the campaign and returned 404.[^field-notes] A 404 is "a strong signal not to crawl that URL again".[^g-crawl-budget] Whatever history the URL had is gone next season.
- **Years in slugs force a migration every year.** The same shop had moved its dated Christmas hubs to one evergreen path with single-hop 301s, but its biggest seasonal page still carried the year in the new slug, so each year needed another URL and redirect.[^field-notes] Moves follow the official rules: map old to new, permanent redirects kept "generally at least 1 year".[^g-site-move]

## 2. Branded promo intents and Merchant Center
- **Branded intent pages.** Cover discount codes, prices and reviews with dedicated pages; a "[brand] discount code" page stating the voucher policy captures searches even for small brands. *Practitioner.*[^d2c]
- **Example.** "[brand] discount code" searches (~3,000 impressions a year, position 1–2) landed on the newsletter sign-up page; "[brand] student discount" landed on a store page.[^field-notes] The searcher wanted a policy and got a form.
- **Brand queries aren't a sure click.** With an AI Overview, 45.8 % of navigational searchers were still on the results page after 21 s (12 % without).[^gm-intents] Merchant knowledge panels show deals and loyalty benefits from Merchant Center and the business profile.[^brodie-notes]
- **Promotions in Merchant Center** can show on free listings and in the merchant knowledge panel; long-running promotions (maximum 6 months) help the store-quality promotions metric; Merchant Center data "takes precedence over structured data". *Practitioner how-to.*[^brodie-loyalty]
- **Price history.** Product results can show a typical / low / high price insight "based on the last 90 days";[^brodie-notes] a long-inflated "was" price before a sale can surface as "high".

## 3. Measuring around a peak
- **Same weeks, aligned.** Where seasonality is strong, compare with the same weeks of the previous year and keep week boundaries aligned.[^status]
- **List the breaks first.** A paused feed removes sale prices and products from Shopping and Performance Max; paid AOV and revenue in that window are no baseline.[^field-notes] See [analytics](../measure/analytics.md) and [Search Console](../measure/search-console.md) for the other breaks.
- If the peak underperforms, work through [traffic drop](traffic-drop.md) before changing the page.

## 4. Updates that hit peak season
From the dashboard's ranking history:[^status]
- **November / December:** core updates ran 2–28 Nov 2023, 11 Nov – 5 Dec 2024, 12–18 Dec 2024 (followed by a spam update 19–26 Dec 2024) and 11–29 Dec 2025; a reviews update ran 8 Nov – 7 Dec 2023.
- **March:** there has been a core update in March every year from 2023 to 2026 — relevant to spring and Easter peaks.
- Core rollouts take about 12–19 days. A peak that falls inside one can't be compared cleanly; mark the rollout on the chart and read [core update recovery](core-update-recovery.md) if the season went badly.

## 5. Fresh dates for AI answers

> **Conflict:** cited pages are mostly recently updated (vendor studies) vs year-old seasonal pages out-citing new ones, with almost no `dateModified` exposed (Black Friday 2026 study) — [details](../reference/conflicts.md#do-fresh-pages-win-ai-citations)

- ChatGPT's search config (Aug 2025) sets `use_freshness_scoring_profile: true`. *From code.*[^mt-config] In a peer study, LLM rerankers shifted their top 10 toward newer dates by +0.82 to +4.78 years from injected dates alone, with up to 95-rank jumps and 8.25–25.23 % preference reversals. *Measured, 7 LLMs.*[^mt-recency]
- **Do:** before each peak, refresh gift guides and seasonal hubs with real changes (this year's range, prices, dates) and show the updated date visibly; never change a date without changing the content ([comparison pages and guides](../page-types/comparison-and-guides.md#4-one-topic-in-depth-dated-honestly)). How assistants weigh freshness: [AI assistants](../how-it-works/ai-assistants.md#8-assistants-cite-fresher-content-than-search).

## 6. Indexed before interest rises
- **Black Friday starts in summer.** Search interest in Black Friday rises from summer, so the pages must be indexed before then. *Practitioner.*[^dbb-ecom-seo] (DebugBear sells performance monitoring.) That fits the six-month lead time in [section 1](#1-one-url-that-lives-all-year).
- **A phased plan.** SparkToro (which sells audience research) laid out a worked example for a premium device: August–September evidence content and seeding with editors and reviewers; September–October borrowed trust (editorial, YouTube, experts); October to early November comparison pages against the main competitor and monitoring of the questions asked in AI assistants and on Reddit; Black Friday itself only paid, email and affiliates to close. *Practitioner; vendor's worked example.*[^sp-skincare-bf]
- **Do:** have the seasonal hub and its comparison pages live and indexed by mid-summer; schedule evidence and comparison content in the months before, not in Black Friday week ([comparison pages and guides](../page-types/comparison-and-guides.md)).

## 7. Seasonal pages in AI answers
One study tracked how ChatGPT, Gemini, Google AI Mode and Claude answered 180 Australian Black Friday questions from 1 October to Cyber Monday 2026 (30,862 answers), then crawled the cited pages. *Measured, one agency study, Australia, associations only.*[^pm-bf26]
- **Answers settle before the sale.** Plain deal questions raised Black Friday in 19 % of answers on 1 October and 80 % by 22 November, while search interest was still building; pages already cited by 16 November still took 83 % of retailer citations on Cyber Monday.
- **Established pages win.** Black Friday pages cited since 1 October drew 46 citations each in Black Friday week, November newcomers 13; 58 % of citations to the 144 most-cited Black Friday pages went to the 61 that were Black Friday pages a year earlier. New pages were still picked up within days (one was archived on 20 Nov and first cited on 22 Nov).
- **Evergreen URLs, dated headlines.** 95.8 % of citations to retailer Black Friday URLs went to URLs without a year, though almost every cited URL had none; the six 2025-dated retailer URLs drew nothing. Pages with 2026 in the H1 drew a median 49 citations against 11 without (the gap held without the largest template user). Engines stopped citing last year's dated URLs by mid-November whether they redirected, returned an error or stayed live.
- **Hub plus category pages, not a standing sale page.** Black Friday hubs and category pages took 39.4 % of retailer citations, standing sale hubs 14.9 %, homepages 28.0 %, ordinary collection pages 9.9 % (19.7 % on 1 October) and product pages 2.1 %. Retailers with three or more Black Friday category pages drew a median 182 citations against 71 for a hub only, also within size tiers (344 vs 112 among the largest).
- **The offer as text.** Within the same retailer, pages stating the offer in the server HTML were cited 28 % of the time against 8 %, and pages with a question-form subheading ("When does the sale end?") 31 % against 16 % (10 of 11 retailers). Only 5 of 103 readable Black Friday pages exposed `dateModified`, none used Event or SaleEvent schema, and 73 % of Gemini's quotes from retailer pages held a price or discount but only 6 % held dates.
- **After the sale.** On 1 December, Black Friday URLs still took 61.7 % of retailer citations on Black Friday questions, while ChatGPT raised Black Friday in 50 % of generic deal answers, down from 86.7 % the day before.
- **Past sales teach assistants when to wait.** A US furniture retailer cut list prices and ran fewer sitewide sales in autumn 2026; its executives said AI assistants still advised shoppers to wait for its "historical 40% off events" before Black Friday, and order value made up about 75 % of the quarter's sales decline. Total net sales fell 12.5 % and online sales 22.2 %.[^lovesac-q3] *Company statement on an earnings call, relayed; one case, no evidence shown of what the assistants said.*[^sej-lovesac][^aim-lovesac] Pricing and a more promotional market were named as causes too.
- **Do:** ask the main assistants "when is the best time to buy [brand / product]?" before and during a peak and note which sales they predict; if your promotion policy changed, say so as text on a sale-terms or promotions page the assistants can cite ([branded promo intents](#2-branded-promo-intents-and-merchant-center)). *Inference.*
- **Do:** keep one year-less hub and one page per category with real demand, live all year and linked from the homepage; put the year in title, H1 and meta description; state offer, prices, dates, delivery cut-offs and an FAQ as server-rendered text under question subheadings; have it all live by mid-October; pitch the roundups already cited on your category questions before November ([third-party presence](../channels/third-party-presence.md#2-most-citations-are-third-party)); say on the page the moment the sale ends and keep it live.

Related: [page types: comparison and guides](../page-types/comparison-and-guides.md), [Google updates timeline](../reference/google-updates-timeline.md).

[^seasonal]: Searchind, seasonal SEO, read 2026-10-27: evergreen URLs, keep pages between seasons, ~6 months ahead, ≥ 16 months of data.
[^field-notes]: Anonymised shop, 2024–2026: every "Example" on this page. The shop's own caveat list records dates and sizes; they are omitted here so the shop can't be identified.
[^g-crawl-budget]: Google, crawl budget guide, read 2026-10-27.
[^g-site-move]: Google, site moves with URL changes, read 2026-10-27.
[^d2c]: Searchind, D2C guide, read 2026-10-27: branded intent pages incl. discount codes; brand / non-brand split.
[^gm-intents]: Growth Memo, 2026-06-01: share still active at 21 s by intent with and without AIO; schema recommendations are opinion, no test shown.
[^brodie-notes]: Brodie Clark notes, Jul 2025 – Sep 2026 (month anchors #jul-2025, #oct-2025, #nov-2025, #mar-2026, #apr-2026, #may-2026, #jun-2026, #jul-2026, #aug-2026, #sep-2026): screenshots, some backed by Google or OpenAI posts and Digiday.
[^brodie-loyalty]: Brodie Clark, 2025-08-13: promotions add-on, 6-month maximum, promotions rejection rate, loyalty markets, Merchant Center over structured data, no organic loyalty reporting.
[^status]: Google Search Status Dashboard, Ranking history and incident pages (`https://status.search.google.com/incidents/<id>`), read 2026-10-27. Durations are rounded to whole days except under one day. End of the Oct 2023 spam update is logged 19 Oct 22:15 PT; its note says complete as of 20 Oct.
[^mt-config]: Metehan Yeşilyurt, 2025-08-20: ChatGPT search configuration from the page source of one Plus session; may be stale. Author works at Peec AI.
[^mt-recency]: Metehan Yeşilyurt, 2025-10-03, citing Fang et al. (arXiv:2509.11353): 7 LLM rerankers, injected dates shift top-10 by +0.82 to +4.78 years, up to 95-rank jumps, 8.25–25.23 % preference reversals.
[^dbb-ecom-seo]: DebugBear, 2026-02-04 (upd. 2026-04-24): practitioner guide; restrictive facets only, sort parameters rarely rank, crawlable pagination (rel next/prev dropped by Google 2019, used by Bing); out-of-stock handling; Black Friday interest rises from summer.
[^sp-skincare-bf]: SparkToro, 2026-08-25: worked example for a $469.99 LED mask using SparkToro's own audience data; phases Aug–Sep, Sep–Oct, Oct–early Nov, Black Friday. Vendor sells audience research.
[^pm-bf26]: Prosperity Media (an SEO agency), Black Friday 2026 in AI Search, white paper (86 pp., Dec 2026, read in full via the PDF the user supplied) and summary post 2026-12-13. Australia; 180 core prompts (90 pairs: naming Black Friday / plain deal question) plus 12 discount-code and 30 research prompts; ChatGPT, Gemini and Google AI Mode as fresh, signed-out searches set to Australia, Claude with web search and no location; three answers per prompt per engine on 15 runs, 1 Oct – 1 Dec 2026: 30,862 answers, 134,796 citations, 98 tracked retailers. Gemini citation lists missing for 1,550 of 7,698 answers. Pages crawled on 1 Dec, after the sale (120 of 314 blocked by bot protection); 728 pages from 20 retailers compared within retailer on 2–3 Dec. Associations only; no comparison with 2025. Figures used: pp. 3–5, 12–18 (pages, age, URLs), 19 (timing), 27 (third-party share), 32–39 (speed, JavaScript, headings, firewalls, markdown), 40–41 (feeds, measurement), 42–44 (claims tested), 46 (engines vs Google top 10).
[^sej-lovesac]: Search Engine Journal, 2026-12-15, read in full: quotes from Lovesac's Q3 fiscal 2027 earnings call (2026-12-10). The company did not name the assistants or say how it knew what they told shoppers; the quarter ended 1 Nov 2026, before Black Friday. Quotes: assistants "advised shoppers to wait for our historical 40% off events"; site content "significantly revised to amplify lifestyle and optimize for AI search"; online conversion and order value both fell by double digits.
[^lovesac-q3]: Lovesac Q3 fiscal 2027 press release, 2026-12-10, read: total net sales $131.5M (−12.5 %), internet $29.0M (−22.2 %), showrooms $94.1M (−8.3 %), omni-channel comparable net sales −17.4 %. The release lists generative AI and agentic search as a forecast risk.
[^aim-lovesac]: AIM Media House (Deployed), 2026-12-11, read in full: average order value about 75 % of the decline (CEO prepared remarks); AI raised only in prepared remarks, no analyst asked; price cuts and fewer sitewide promotions from September, reverted end of October.
