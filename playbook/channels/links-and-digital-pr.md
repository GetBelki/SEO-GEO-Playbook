---
type: Guide
title: Links and digital PR
description: What links still do and what Domain Rating doesn't, ecommerce link tactics without paid links, original statistics pages, data-led and regional PR, pitching the publishers and URLs AI assistants cite, unlinked mentions as implied links, why not to disavow tool-flagged "toxic" links, monthly link reclamation and a quarterly mention audit, and how link authority and topical relevance line up with AI recommendations.
tags: [seo, geo, links, digital-pr, link-building, disavow, link-reclamation, brand-mentions, implied-links, statistics-pages, anchor-text, ecommerce]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-10T08:39:00Z }
verified: { by: human:martin-aberastegue, at: 2026-12-10T08:41:00Z }
stale_after: 2027-04-28T00:00:00Z
sources:
  - id: oppalerts-avi
    resource: "https://oppalerts.com/AI-Visibility-Index/"
    title: "OppAlerts, AI Visibility Index, December 9, 2026 edition (73 API LLMs, 4 AI search interfaces and Google, 100 industries; vendor sells backlink data)"
  - id: ah-dr
    resource: "https://ahrefs.com/blog/what-is-a-good-domain-rating/"
    title: "Ahrefs, What is a good Domain Rating (2026-06-02)"
  - id: ah-mentions-links
    resource: "https://ahrefs.com/blog/ai-citations-vs-impressions-study/"
    title: "Ahrefs, AI citations vs impressions (2025-11-26; one brand, 31,000+ mentions)"
  - id: ah-overopt
    resource: "https://ahrefs.com/blog/over-optimization/"
    title: "Ahrefs, Over-optimization (updated 2024-03-28)"
  - id: ah-ecom-links
    resource: "https://ahrefs.com/blog/ecommerce-link-building/"
    title: "Ahrefs, Ecommerce link building (2022-07-12) and link-building strategies roundup (2024-09-30)"
  - id: ah-tabloid
    resource: "https://ahrefs.com/blog/tabloid-technique/"
    title: "Ahrefs, The tabloid technique (2024-11-12; 3 campaigns)"
  - id: ah-pr-chatgpt
    resource: "https://ahrefs.com/blog/pr-pitching-opportunities-chatgpt/"
    title: "Ahrefs, PR pitching opportunities in ChatGPT citations (2025-09-25; 9.6M ChatGPT queries, top 1,000 domains reviewed)"
  - id: ah-toxic
    resource: "https://ahrefs.com/blog/toxic-backlinks/"
    title: "Ahrefs, Toxic backlinks (2024-02-28; Google statements, poll, anecdotes)"
  - id: ah-reclamation
    resource: "https://ahrefs.com/blog/link-reclamation/"
    title: "Ahrefs, Link reclamation (2024-07-31; one domain, 30 days)"
  - id: ah-mention-audit
    resource: "https://ahrefs.com/blog/audit-brand-mentions/"
    title: "Ahrefs, Audit brand mentions (2025-10-03)"
  - id: mt-stats
    resource: "https://metehan.ai/blog/publish-stats-get-cited-the-tactic-that-put-my-data-all-over-the-web/"
    title: "Metehan Yeşilyurt, Publish stats, get cited (2026-10-07; case, one site)"
  - id: dj-outreach
    resource: "https://dejan.ai/blog/outreach/"
    title: "DEJAN, Link building and outreach for AI search (2026-10-06; practitioner)"
  - id: sbs-panda
    resource: "https://www.seobythesea.com/2014/03/googles-panda-granted-patent-on-ranking-search-results/"
    title: "SEO by the Sea, Google's Panda granted a patent on ranking search results (2014-03-25; patent US 8,682,892, filed 2012-09-28)"
---

# Links and digital PR

What links still do for an ecommerce site, which link tactics work without buying links, and how PR and mention work feed AI visibility. Mentions, forums and the third-party sites AI answers cite are on [third-party presence](third-party-presence.md). Confidence labels follow the [scale](../reference/sources-and-confidence.md). Most sources here are Ahrefs, a link-data vendor; sections 2, 4 and 8 add a practitioner case, a practitioner method and a Google patent.

## Rules
- **Benchmark referring domains and authority against the sites ranking for your target SERPs**, not against an absolute Domain Rating; DR isn't a Google factor. *Vendor data* — [evidence](#1-what-links-do-and-what-dr-doesnt)
- **Vary anchor text; don't build exact-match anchor patterns.** *Practitioner* — [evidence](#1-what-links-do-and-what-dr-doesnt)
- **Earn ecommerce links from roundups, the brands you stock and statistics pages** built on original, sourced data, never by paying for followed links. *Practitioner, dated 2022; one 2026 case* — [evidence](#2-ecommerce-link-tactics)
- **Run data-led PR: public data turned into a regional comparison, pitched to local journalists.** *Practitioner, 3 campaigns* — [evidence](#3-data-led-and-regional-pr)
- **Build pitch lists from the publishers and URLs AI assistants cite in your vertical, and pitch at publisher-group level.** *Measured, vendor data; Practitioner* — [evidence](#4-pitch-the-publishers-ai-assistants-cite)
- **Don't disavow links because a tool calls them "toxic"**; disavow only against a manual action risk from many artificial links. *Official (Google statements), relayed* — [evidence](#5-dont-disavow-tool-flagged-toxic-links)
- **Monthly, 301 the most-linked 404 URLs to their closest live equivalent.** *Practitioner, one domain* — [evidence](#6-link-reclamation)
- **Audit brand mentions quarterly**: lost or weak mentions, pages naming competitors but not you, outdated listings. *Practitioner, vendor promo* — [evidence](#7-mention-audit)
- **Count unlinked brand mentions and brand-query growth alongside links**, especially in a quality recovery. *Patent* — [evidence](#8-unlinked-mentions-as-implied-links)
- **Earn links and mentions on pages about your exact market,** not generic placements; topical relevance and authority both line up with AI recommendations. *Measured, vendor data, correlational* — [section 9](#9-link-authority-and-ai-recommendations)

## 1. What links do and what DR doesn't
- Domain Rating correlated with rankings at 0.131 in a 2025 Ahrefs study whose method isn't described. DR is Ahrefs' metric, not a Google factor. Its published benchmarks cover SaaS only (600 sites, median 62, top quartile 77). *Vendor data.*[^ah-dr]
- **Do:** compare yourself with the DR and referring domains of the sites that rank for your target SERPs, and grow referring domains rather than chasing a DR number.[^ah-dr]
- **Links vs mentions in AI answers.** For one brand's 31,000+ AI mentions, the mention carried a link in 10.7 % of AI Overview answers, 16.8 % Gemini, 26.9 % ChatGPT, 36.8 % AI Mode and 51.6 % Perplexity (~28 % overall). *Measured, single brand.*[^ah-mentions-links] Most AI visibility arrives without a link, and brand-mention correlations with AI visibility are stronger than link correlations ([third-party presence](third-party-presence.md#2-most-citations-are-third-party)).
- **Anchor text.** Exact-match anchor patterns and keyword stuffing still risk manual actions; Ahrefs ranks #1 for "canonical tagging" without the phrase on the page. *Practitioner.*[^ah-overopt] Google's link spam policy: [technical foundations](../technical/technical-foundations.md#11-links-and-spam-policies).

## 2. Ecommerce link tactics
*Practitioner, dated 2022 with a 2024 roundup.*[^ah-ecom-links]
- **"Best X" listicles.** Offer a product sample to the author for feedback, not in exchange for a link.
- **Stockist pages.** Ask the brands you stock to list you on their "where to buy" or stockist pages.
- **Unlinked brand mentions.** Ask sites that already name you to add the link (find them in the [mention audit](#7-mention-audit)).
- **Statistics pages.** One agency reports an average of 102 referring domains per statistics page (its own research); Ahrefs' own statistics page had 37 backlinks.
- **Statistics pages also get cited by AI.** LLMs add "statistics" and the current year to research fan-out queries. In one case, a statistics site with no verified data got ~72,000 ChatGPT-User requests out of 600k+ bot hits in 30 days, 10k+ ChatGPT sessions and 330+ referring domains, despite a Google demotion. *Practitioner, one site; the author works at an AI-visibility vendor (Peec AI).*[^mt-stats] The case shows the demand, not a method to copy: **do** publish genuinely original, sourced data (for example a yearly "[category] statistics" page) with the source and year next to each number.
- Paid links must carry `rel="sponsored"` or `rel="nofollow"` ([technical foundations](../technical/technical-foundations.md#11-links-and-spam-policies)).

## 3. Data-led and regional PR
- The "tabloid technique": take public or freedom-of-information data, turn it into a regional comparison (city A vs city B), and pitch each region's result to local journalists.[^ah-tabloid]
- Three cases: 58 or 59 referring domains (the article gives both), 188 sites, and 72 referring domains. No success rate is given, and the author says "No technique works every time." *Practitioner, 3 campaigns.*[^ah-tabloid]
- For ecommerce, the data can come from your own sales or search trends, anonymised and aggregated — the same proprietary data that earns links and citations ([third-party presence](third-party-presence.md#5-link-assets)). *Inference.*

## 4. Pitch the publishers AI assistants cite
- Of the 100 domains ChatGPT cited most (9.6M queries), 54 % accept pitches. Among the top 50 pitchable ones, 16 belong to one publisher group; parent-group shares of the top 50: People Inc 43 %, Condé Nast 16 %, Future plc 11 %, News Corp 11 %, Hearst 8 %. *Measured, vendor data, US-weighted.*[^ah-pr-chatgpt]
- **Do:** build the pitch list from the publishers AI assistants cite for your category prompts ([AI visibility tracking](../measure/ai-visibility-tracking.md)), and pitch at publisher-group level, because groups syndicate across titles.[^ah-pr-chatgpt]
- **Pitch the URLs, not only the publishers.** Mine the specific URLs AI engines cite repeatedly for your prompts, and pitch or correct those pages; aim for natural links with plain anchors. Planted mentions are probably devalued — a forecast, not a measurement. *Practitioner.*[^dj-outreach]

## 5. Don't disavow tool-flagged toxic links
- Google has "no notion" of toxic links (Mueller). Disavow only when you have "a considerable number of spammy, artificial, or low-quality links" that caused or will likely cause a manual action. Illyes found no case where negative SEO really caused a drop. *Official statements, relayed by a vendor.*[^ah-toxic]
- In a poll, 38 % of SEOs still disavow. Anecdotes: one site lost 60 % after a tool-driven disavow; Ahrefs' own test disavow caused a dip that reversed. *Anecdotes.*[^ah-toxic]

## 6. Link reclamation
- Ahrefs' domain lost 6,285 links in 30 days; 594 passed a "best links" filter. A third-party outreach case reclaimed 31 of 166 emailed links (18.67 %). Lost links from linking pages that now redirect are "rarely worth pursuing". *Practitioner, one domain.*[^ah-reclamation]
- **Do:** monthly, list your 404 URLs with the most referring domains and 301 each to its closest live equivalent; ask for corrections only on the best lost links.[^ah-reclamation] Retired products: see [product pages](../page-types/product-pages.md).

## 7. Mention audit
- Set a baseline of brand mentions and track lost or weakened ones quarterly; find pages that mention several competitors but not you; fix outdated directory listings that AI answers misread. *Practitioner, vendor promotion.*[^ah-mention-audit]
- Pages that mention you without linking feed [section 2](#2-ecommerce-link-tactics); listings and cited third parties are covered in [third-party presence](third-party-presence.md#6-what-to-do).

## 8. Unlinked mentions as implied links
- A Google patent (the "Panda" patent) computes, per group of pages (a site, subdomain or directory), the ratio of independent links — express links plus *implied* links, i.e. references to the site without a hyperlink — to reference queries (searches that refer to the site). The ratio becomes a modification factor applied to every page in the group. *Patent; how much of this runs today is unknown.*[^sbs-panda]
- **Do:** in a quality recovery, compare growth in unlinked brand mentions and in brand queries, not only in links ([core-update recovery](../situations/core-update-recovery.md)). The [mention audit](#7-mention-audit) finds the mentions; asking for the link ([section 2](#2-ecommerce-link-tactics)) is optional on top. *Inference.*

## 9. Link authority and AI recommendations
From a link-data vendor's monthly index: 1,000 buying questions in 100 industries, put to 73 models through the API without web search (asked for a ranked top-25 list of brand sites) and to ChatGPT, Gemini, AI Mode and AI Overviews (US, English, logged out). Authority is the vendor's own PageRank score from the Common Crawl link graph. *Measured, vendor data, correlational.*[^oppalerts-avi]
- **High-authority sites take the top of the lists.** Sites with a score of 30 or more were 8.7 % of the sites named but took 67.4 % of top-3 and 73.2 % of first places; the median score fell from 38 at position 1 to 20 at position 25, a steeper slope than in Google's organic top 25 (34 to 21). The pattern held in 99 of 100 industries and in every model. *Measured, vendor data.*[^oppalerts-avi]
- **It takes years.** Today's first-placed brands already had a median score of 35 in July 2017, against 20 for those placed 11–25; the lines never crossed in nine years. *Measured, vendor data.*[^oppalerts-avi]
- **Topical relevance of the linking page.** In the vendor's companion study, links and mentions from pages closest in topic to the industry scored higher than those from the least related pages in all 21,600 tests (18 models and channels × 4 taxonomies × 100 industries × 3 link and mention types). *Measured, vendor data; companion study not read here.*[^oppalerts-avi]
- **How to read it.** Big, old brands have both links and the training-data presence that models learn from, so this doesn't show that adding links moves a brand up; the forced top-25 list is not how shoppers ask, and position in AI answers is noisy ([AI visibility tracking](../measure/ai-visibility-tracking.md#16-runs-phrasings-and-margin-of-error)). *Inference.*
- **Do:** earn links and mentions on pages written about your exact market and buyer (category publications, hubs, comparison pages), and benchmark against the authority of the brands that lead your category, not an absolute score ([section 1](#1-what-links-do-and-what-dr-doesnt), [section 4](#4-pitch-the-publishers-ai-assistants-cite)).

> **Conflict:** link authority tops AI recommendation lists (OppAlerts) vs mentions far ahead of Domain Rating and backlinks (Ahrefs) — [details](../reference/conflicts.md#do-backlinks-drive-ai-recommendations)

Related: [third-party presence](third-party-presence.md), [comparison and guides](../page-types/comparison-and-guides.md), [homepage and brand](../page-types/homepage-and-brand.md), [technical foundations](../technical/technical-foundations.md#11-links-and-spam-policies), [internal linking](../technical/internal-linking.md), [AI visibility tracking](../measure/ai-visibility-tracking.md).

[^ah-dr]: Ahrefs, 2026-06-02: DR–rankings correlation 0.131 (2025 study, method not described); DR not a Google factor; SaaS benchmarks only (600 sites, median 62, top quartile 77).
[^ah-mentions-links]: Ahrefs, 2025-11-26: its own brand, 31,000+ AI mentions; share linked per surface 10.7–51.6 %, ~28 % overall. Single brand.
[^ah-overopt]: Ahrefs, updated 2024-03-28: exact-match anchors and stuffing still risk manual actions; ranks #1 for "canonical tagging" without the phrase.
[^ah-ecom-links]: Ahrefs, 2022-07-12 and 2024-09-30: listicle inclusion via samples, stockist pages, unlinked mentions, statistics pages (102 referring domains average from one agency's own research; Ahrefs' page 37 backlinks).
[^ah-tabloid]: Ahrefs, 2024-11-12: three regional data-PR campaigns (58/59, 188 sites, 72 referring domains); no success rate.
[^ah-pr-chatgpt]: Ahrefs, 2025-09-25: 9.6M ChatGPT queries, top 1,000 cited domains reviewed; 54 % of the top 100 accept pitches; publisher-group shares of the top 50 pitchable.
[^ah-toxic]: Ahrefs, 2024-02-28: Mueller and Illyes statements, Google's disavow wording, a 38 % poll, anecdotes (−60 % after a tool-driven disavow; Ahrefs' reversed dip).
[^ah-reclamation]: Ahrefs, 2024-07-31: one domain over 30 days (6,285 lost, 594 kept by filter); third-party case 31 of 166 (18.67 %).
[^ah-mention-audit]: Ahrefs, 2025-10-03: quarterly mention audit steps; promotes Ahrefs Brand Radar.
[^mt-stats]: Metehan Yeşilyurt, 2026-10-07: one statistics site, 30 days of logs (~72,000 ChatGPT-User requests of 600k+ bot hits; 10k+ ChatGPT sessions; 330+ referring domains despite a Google demotion); fan-outs adding "statistics" and the year. Author works at Peec AI.
[^dj-outreach]: DEJAN, 2026-10-06: practitioner method — mine repeatedly cited URLs, pitch or correct them, natural links and plain anchors; forecast that planted mentions get devalued.
[^sbs-panda]: SEO by the Sea (Bill Slawski), 2014-03-25: patent US 8,682,892 (filed 2012-09-28); ratio of independent links (express + implied) to reference queries per group, applied as a group-wide modification factor. Patent analysis; blog inactive since 2022.
[^oppalerts-avi]: OppAlerts (sells backlink and link-prospect data), AI Visibility Index, 2026-12-09 edition, overview page read in full 2026-12-10. Method: 1,000 buying questions (10 per industry, 100 industries); 73 API models at the lowest reasoning setting with no web search, prompted for a ranked top-25 list of brand hostnames excluding review and directory sites; ChatGPT web, Gemini web, AI Mode and AI Overviews via DataForSEO (US, English, logged out; AI Overview positions = cited sources in display order); Google top-25 organic; collection 2026-11-24 to 2026-12-03; 1,776,821 positions. Authority = the vendor's own 0–100 PageRank from the Common Crawl web graph (2026-11, history from 2017-07). Results: median PR 38 at position 1 vs 20 at position 25 (Google organic 34 → 21); PR 30+ sites are 8.7 % of named sites, 67.4 % of top-3 and 73.2 % of #1 spots; sites under PR 20 or outside the graph are 84.1 % of named sites with 7.1 % of #1 spots; 99 of 100 industries; today's #1 brands had median PR 35 vs 20 for positions 11–25 in July 2017. Persona test: one hotel prompt in 3 versions ("It is a Civic.", no car, "It is a Ferrari."), 2,643 answers from 72 models: luxury hotels 25.8 % → 69.1 %, upscale 55.4 % → 1.2 %; 1.6 of 10 hotels shared (0.1 of 10 on models costing $10+ per 1M output tokens). Companion study (Oct 2026, not read here): links and mentions from topically closer pages scored higher in 21,600 of 21,600 tests. Price vs consensus: Spearman +0.64; flagship 6.9 vs budget 6.3 of 10 top sites shared with the consensus; 4.5 % of flagship models' sites at positions 21–25 not in the web graph vs up to 38 % for one budget model. Correlational; brand size is not controlled.
