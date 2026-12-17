---
type: Guide
title: How shopping surfaces pick products
description: Where AI product cards and grids come from (ChatGPT, AI Mode, Google Shopping), shortlist behaviour, ads in grids and in ChatGPT answers, checkout on Google and agent readiness (native controls, offer accuracy, standing conditions), the 2026 EEA free-listings removal, how Google reads product lines, Chrome's shopping classifier and AI Mode layout tags, Google's personal agent and its paths to the merchant (Tasks, AI Mode agents, Wallet, Gemini's merchant list), what Chrome's agent needs to finish a checkout, and agent tasks that complete once and safely (approval, rechecks, idempotency, back-office proof).
tags: [geo, shopping, feeds, merchant-center, agentic-commerce, chatgpt, ai-mode, eea, dma, product-lines, chrome, checkout, webmcp, gemini]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-17T14:05:00Z }
verified: { by: human:martin-aberastegue, at: 2026-12-17T14:05:00Z }
stale_after: 2027-04-28T00:00:00Z
sources:
  - id: ma-chatgpt-anatomy
    resource: "https://www.linkedin.com/feed/update/urn:li:activity:7539311003579150336/"
    title: "Martín Aberastegue, Inside a ChatGPT search answer (LinkedIn post with 16 slides, 2026-12-17; network capture and web-app code)"
  - id: seofomo-agentic
    resource: "https://checklists.seofomo.co/agentic/"
    title: "Aleyda Solis (Orainti, SEOFOMO), Agentic Findability & Experience Checklist v6.1 (2026-12-09; 58 checks with sources, read in full in a browser)"
  - id: rs-agent-2027
    resource: "https://think.resoneo.com/google-agent-2027/"
    title: "Resoneo, Google's 2027 agent is already in the code (Dec 2026; Google and Chrome code findings, Business Insider memo relayed; references as of 2026-12-04)"
  - id: rs-shopping
    resource: "https://think.resoneo.com/google-shopping-ai-mode/"
    title: "Resoneo, Google Shopping and AI Mode (Nov 2026; internal schema names, Merchant Center docs, constructed examples)"
  - id: ignite-news
    resource: "https://ignitevisibility.com/digital-marketing-news/"
    title: "Ignite Visibility, weekly digital marketing news recap (Jan – Oct 2026; relays third-party studies)"
  - id: ignite-ai-mode
    resource: "https://ignitevisibility.com/google-ai-mode/"
    title: "Ignite Visibility, Google AI Mode (2026-09-30)"
  - id: aleyda-ucp
    resource: "https://www.aleydasolis.com/en/search-engine-optimization/ugc-agentic-commerce-seo/"
    title: "Aleyda Solis, UCP and agentic commerce (~2026-10-10; search extracts)"
  - id: aleyda-global
    resource: "https://www.aleydasolis.com/en/ai-search/global-ai-search-strategy/"
    title: "Aleyda Solis, Global AI search strategy (Mar–Apr 2026; Similarweb, 10 markets, ~87.6M AI visits; search extracts)"
  - id: ipr-openai-feed
    resource: "https://ipullrank.com/ecommerce-chatgpt-product-feeds"
    title: "iPullRank, Ecommerce ChatGPT product feeds (2025-10-20; on OpenAI's product feed spec)"
  - id: ipr-aimode-study
    resource: "https://ipullrank.com/ai-mode-ecommerce-study"
    title: "iPullRank (Francine Monahan), AI Mode ecommerce study (2025-09-17; 100 survey participants + 23 interviews, one task)"
  - id: brodie-notes
    resource: "https://brodieclark.com/notes/"
    title: "Brodie Clark, Notes (dated SERP-test sightings with screenshots, Jun 2025 – Oct 2026; month anchors)"
  - id: gm-grids
    resource: "https://www.growth-memo.com/p/organic-rankings-vs-product-grids"
    title: "Growth Memo, Organic rankings vs product grids (2026-03-09; 4K+ keywords, 40K product grids; body paywalled)"
  - id: gm-highstakes
    resource: "https://www.growth-memo.com/p/how-consumers-navigate-high-stakes"
    title: "Growth Memo, How consumers navigate high-stakes purchases (2026-04-07; usability study, 185 purchase tasks)"
  - id: gm-2027
    resource: "https://www.growth-memo.com/p/organic-growth-in-e-commerce-in-2027"
    title: "Growth Memo, Organic growth in e-commerce in 2027 (2026-10-12)"
  - id: mh-lighthouse
    resource: "https://www.mariehaynes.com/lighthouse-report-for-agents/"
    title: "Marie Haynes, Lighthouse report for agents (2026-05-29)"
  - id: chatgpt-retrieval
    resource: "https://think.resoneo.com/chatgpt-retrieval/"
    title: "Resoneo × Oncrawl, What ChatGPT pulls, shows and cites (Jul–Aug 2026)"
  - id: chatgpt-53
    resource: "https://think.resoneo.com/chatgpt/5.3-5.4/"
    title: "Resoneo, ChatGPT Search on GPT-5.3/5.4 (Mar–Apr 2026)"
  - id: chatgpt-shopping
    resource: "https://think.resoneo.com/scrap-chatgpt-plugin/chatgpt-shopping.html"
    title: "Resoneo, ChatGPT Shopping stream and system prompt (Nov 2025; one session)"
  - id: aio-aim
    resource: "https://think.resoneo.com/aio-aim-deepdive/"
    title: "Resoneo, AI Overviews / AI Mode deep dive (Feb 2026)"
  - id: intent-engine
    resource: "https://think.resoneo.com/google-intent-engine/"
    title: "Resoneo, What Google is building (Jun 2026)"
  - id: ucp
    resource: "https://searchind.com/ucp-agentic-ecommerce-seo/"
    title: "Searchind, Google's shift to Agentic Commerce (May 2026)"
  - id: eea
    resource: "https://searchind.com/googles-eea-search-changes-are-reshaping-product-visibility/"
    title: "Searchind, Google's EEA Search Changes are reshaping Product Visibility (Sep 2026)"
  - id: eea-press
    resource: "https://www.seroundtable.com/google-drops-free-product-listings-eea-42113.html"
    title: "Search Engine Roundtable and trade press on the EEA free-listings removal, read 2026-10-27"
  - id: ai-visible
    resource: "https://searchind.com/ecommerce-visibile-in-ai-search/"
    title: "Searchind, How to make your e-commerce visible in AI search (Sep 2025)"
  - id: field-notes
    resource: "field notes"
    title: "Anonymised observations from one German-market ecommerce shop, 2026 (Search Console by search appearance and country; feed export)"
  - id: sbs-productlines
    resource: "https://www.seobythesea.com/2020/01/new-product-lines"
    title: "SEO by the Sea, Google Product Search and new product lines (2020-01-27; patent US 10,394,816, filed 2012-12-27)"
  - id: dj-shopclf
    resource: "https://dejan.ai/blog/google-shopping-classifier/"
    title: "DEJAN, Chrome's shopping classifier (2026-04-03; extracted TFLite models)"
  - id: dj-tags
    resource: "https://dejan.ai/blog/ai-mode-tags/"
    title: "DEJAN, AI Mode layout tags (2026-09-20; prompt-leak content, unverified)"
  - id: seer-chatgpt-ads
    resource: "https://www.seerinteractive.com/insights/chatgpt-ads-insights"
    title: "Seer Interactive, Early view of ChatGPT ads (2026-07-15, updated 2026-07-28; ~2 weeks, 97 tracking workspaces, 3,697 ads)"
  - id: ja-condition
    resource: "https://www.jonoalderson.com/conjecture/query-to-condition/"
    title: "Jono Alderson, From query to condition (2026-09-27; argument)"
  - id: gn-html
    resource: "https://www.seoforgooglenews.com/p/why-semantic-html-matters-for-seo"
    title: "Barry Adams, Why semantic HTML matters for SEO and AI (2025-08-06; practitioner)"
  - id: st-how-ai-search-works
    resource: "https://stevetoth.ai/how-ai-search-works"
    title: "Steve Toth, How AI search works (2026-10-06; 277 HAR recordings of 3-turn B2B vendor-comparison conversations, 8 platforms, recorded 2026-09-25, US; vendor data)"
  - id: st-ai-mode
    resource: "https://stevetoth.ai/how-google-ai-mode-works"
    title: "Steve Toth, How Google AI Mode works (undated; 30 conversations; vendor data)"
  - id: st-gemini
    resource: "https://stevetoth.ai/how-gemini-search-works"
    title: "Steve Toth, How Gemini search works (undated; 47 conversations; vendor data)"
  - id: st-perplexity
    resource: "https://stevetoth.ai/how-perplexity-search-works"
    title: "Steve Toth, How Perplexity search works (undated; 48 conversations; vendor data)"
---

# How shopping surfaces pick products

This page answers where AI product cards, product grids and shopping agents get their products from, and what a shop must have in place to appear and be bought from there.

**In short.** For products, AI visibility is a feed problem, not a page problem. ChatGPT's product cards, Google AI Mode's product units and Google's shopping agents all draw on merchant feeds and shopping graphs. Attribute completeness and correct price and availability decide whether a product is *eligible* at all. Confidence labels follow the [scale](../reference/sources-and-confidence.md). How to fix the feed itself: [feeds and Merchant Center](../channels/feeds-and-merchant-center.md).

## Rules

- Get Merchant Center data and Google Shopping rank right first, because ChatGPT's carousels mostly mirror Google Shopping. *Measured* [why](#1-where-ai-product-cards-come-from)
- Keep price, availability and promotions error-free in the feed, because feed errors take a product out of the AI layer. *Practitioner* [why](#1-where-ai-product-cards-come-from)
- Aim for the top of the AI shortlist, since shoppers mostly accept it as given. *Measured* [why](#1-where-ai-product-cards-come-from)
- Apply to the merchant programmes of the assistants that serve your market. *Practitioner* [why](#1-where-ai-product-cards-come-from)
- Fill Merchant Center's return, support and policy attributes and align on-page markup with the feed before agent checkout reaches you. *Practitioner* [why](#2-checkout-on-google-and-agent-readiness)
- Build add-to-cart, variant pickers and checkout steps from native `<button>` and `<form>` elements with clear labels in the accessibility tree, because that is what an agent operates; structured data can't tell it which button to press. *Practitioner* [why](#2-checkout-on-google-and-agent-readiness)
- Keep the offer (total price incl. fees, delivery, returns) identical on your site, feeds and third-party listings, because agents may re-check it before buying. *Inference* [why](#2-checkout-on-google-and-agent-readiness)
- Check your branded prompts in ChatGPT weekly for competitors' ads. *Measured, early, mostly B2B* [why](#1-where-ai-product-cards-come-from)
- Treat organic Shopping clicks in EEA countries after mid-September 2026 as a structural break. *Measured* [why](#3-eea-free-product-listings-removed-september-2026)
- Name brand product lines the same way in titles, feeds and filters, and give each line a filterable, linkable facet. *Patent* [why](#4-how-google-reads-product-lines-and-product-pages)
- Put product comparisons in plain HTML tables, because Gemini lifts them into its answers. *Measured, vendor data, small sample* [why](#5-shopping-signals-in-assistant-answers)

## 1. Where AI product cards come from
- **ChatGPT.** Shopping cards come from OpenAI's own catalogue, fed by merchant feeds; Google still supplies best price, part of the product data and reviews. Cards are cached for weeks and identical for all users. *Measured.*[^chatgpt-retrieval] Since GPT-5.4 a shopping answer shows about 10 products instead of 1–2.[^chatgpt-53]
- ChatGPT's shopping quiz asked for budget first, then attributes, then use. *One session.*[^chatgpt-shopping]
- **Google.** AI Mode anchors products in the Shopping Graph.[^aio-aim] In Google's agent plans (UCP, AP2 protocols; US-first), the Merchant Center feed *is* the catalogue the agent reads, compares and checks out from. *From code.*[^intent-engine]
- **Eligibility over rank.** Feed errors in price, availability or promotions take a product out of the AI layer altogether. *Practitioner, unsourced to Google docs.*[^ucp]
- **Product grids sit above the blue links.** "96 % of SERPs show product grids above the blue links" (4K+ keywords, 40K grids); the gap between blue-link and grid winners is "enormous". *Measured; body paywalled.*[^gm-grids] For shopping queries, the feed decides visibility more than organic rank.
- **People accept the AI shortlist.** In 185 purchase tasks, 88 % took AI Mode's shortlist as given and 74 % picked the top product; products at rank 3 and below got about 10 %. Only 5 % built their own shortlist in AI Mode, against 56 % in classic search. Brand recognition was the trust cue in 34 % of AI Mode sessions. *Measured, usability study.*[^gm-highstakes][^gm-2027] Being first in the shortlist is what counts.
- **Google writes the product copy.** AI Mode free listings carry AI-generated "pros, cons" and "what to know" summaries; the AI Mode grid shows availability and the top seller's name.[^brodie-notes] Attribute completeness, not your marketing copy, decides what is said.
- **Ads now sit inside the grids** that used to be organic-only: AI Mode (two to four ads), the Shopping tab, and main search ("up to four").[^brodie-notes] If free-listing clicks fall, check whether paid units were added before blaming the feed.
- **ChatGPT takes paid product feeds too.** Product-feed ads uploaded to OpenAI's campaign manager carry star ratings; a five-ad unit is the default (Jul–Aug 2026).[^brodie-notes] Organic cards and ads now sit side by side.
- **ChatGPT ads spread fast.** In an early US tracking sample (~2 weeks, 97 workspaces, 3,697 ads, mostly B2B), ads appeared in 77 % of tracked responses, up from 7.1 % in the first pull; a brand's own ad showed on 7.3 % of its branded prompts; the advertiser was also mentioned in the answer 5.4 % of the time; 38 % of ads were on-topic. No CTR or CPC data yet. *Measured, early, agency data.*[^seer-chatgpt-ads] **Do:** check branded prompts weekly for competitors' ads.
- **ChatGPT's carousels mostly mirror Google Shopping.** Of 43,000+ ChatGPT carousel products across 10 verticals, 83 %+ appeared in Google's top 40 organic Shopping results (about 60 % in the top 10, nearly 84 % in the top 20); Bing accounted for 11 %. *Measured, relayed, author not named.*[^ignite-news] So Merchant Center quality and Google Shopping rank drive ChatGPT shopping visibility too — fix those before building a separate OpenAI feed.
- **Marketplaces are the AI shopping destinations.** Across ~87.6M AI visits in 10 markets (March 2026), amazon.com took 28.0 % of US AI ecommerce clicks and the top 10 domains 73.4 %; Amazon.it took 46.2 % in Italy; local champions led elsewhere (bol.com in the Netherlands, Mercado Livre in Brazil). *Measured, Similarweb, one month; search extracts.*[^aleyda-global] Treat each market's leading marketplace as a citation and corroboration channel ([third-party presence](../channels/third-party-presence.md)).
- **OpenAI's feed is a second catalogue path.** Its product feed spec puts inventory, regional pricing, reviews and Q&A in one record, supports updates every 15 minutes (Merchant Center's default is daily), and adds per-product flags `enable_search` and `enable_checkout`, plus product relationships and 3D model links. *Official spec, as summarised by iPullRank; "freshness decides eligibility" is its opinion.*[^ipr-openai-feed]
- **Adoption was low in 2025.** In one AI Mode shopping study, 33 % of participants were shown AI Mode and 2 % used it; it showed only 5 product cards, low on the page. *100 participants, one task.*[^ipr-aimode-study] Compare with the 2026 shortlist acceptance above: the surface matters once used, but usage was still small then.
- **Do:** apply to the merchant programmes of the assistants that serve your market (OpenAI's; Perplexity's was US/CA-only in 2026).[^ai-visible]
- **Entities resolve to records, not pages.** The model writes an entity with a category and a one-line description; the server then matches it to a record: a catalogue product (price, merchants, offers, rating, variants), a place from a listing feed (rating, hours, photos, a "claimed" flag) or a stored business profile (description, website, delivery and returns policy). In one answer comparing three shops, one resolved to a business profile and two did not. *Measured, one capture (network traffic and app code, Dec 2026); not yet reproduced.*[^ma-chatgpt-anatomy] The answer is layout code with 30+ components (ProductCard, Rating, map, availability…); each is a slot a feed record can fill without your page being cited.
- **ChatGPT ads bypass the model.** The ad unit is decided when the stream opens, fetched by a separate request and placed under the answer, one per answer (image card, five product cards or a multi-advertiser unit, some with an "Ask the brand" button). Product-card ad clicks passed through a Criteo redirect first, so part of the inventory comes through an ad network. *Measured, one capture (network traffic and app code, Dec 2026); not yet reproduced.*[^ma-chatgpt-anatomy]

## 2. Checkout on Google and agent readiness
- **Buy-now on Google is spreading.** UCP checkout reached main search results (May 2026) and more merchants (Jun 2026); add-to-cart returned on free listings "where Merchant Center enables it" (Aug 2026).[^brodie-notes] Orders completed on Google never reach your analytics: reconcile them separately ([analytics](../measure/analytics.md)).
- **UCP runs on Merchant Center.** Merchants publish a JSON manifest at `/.well-known/ucp`; return policies and customer-support data must be in Merchant Center; markup that disagrees with the feed can block agent-made purchases. No attribution guidance exists yet. *Practitioner reading of Google's announcement; search extracts.*[^aleyda-ucp] **Do:** fill Merchant Center's return, support and policy attributes, align on-page markup with the feed, and check whether your shop platform supports the manifest.
- **Search Console's AI opt-out and Merchant Center.** Ignite claims the generative-AI "Exclude" setting keeps text and links out of AI results while "maintaining standard search results, ads, and Merchant Center appearances". *Unsourced; confirm in Google's docs before relying on it.*[^ignite-ai-mode]
- **Agent audits exist.** Lighthouse in Chrome Canary has an "Agentic Browsing" category (agent discoverability, WebMCP, llms.txt). Google's Search docs say llms.txt isn't needed for AI features in Search. *Official tool, early.*[^mh-lighthouse]
- **Do:** label buttons, variant pickers and add-to-cart properly in the accessibility tree — that is what an agent operates. Run the Lighthouse agent audit on product and cart templates. *Practitioner.*[^mh-lighthouse]
- **Native controls, not schema.** Structured data can't tell an agent which button adds a product to the cart; use native `<button>` and `<form>` elements with clear labels rather than clickable `<div>`s. *Practitioner.*[^gn-html]
- **Agents check standing conditions.** An agent may hold a standing instruction ("buy when under X with free returns") and re-check offers repeatedly; whether a shop is eligible then hinges on offer accuracy across sources — total price including fees, policies, third-party listings. Repeated agent re-checks are not new demand. *Inference, argument without data.*[^ja-condition] **Do:** keep price, fees, delivery and return terms identical on the site, in feeds and on marketplaces, and exclude agent re-checks from demand counts ([analytics](../measure/analytics.md)).
- Local-inventory results in Shopping: see [local](../channels/local.md).

## 3. EEA: free product listings removed (September 2026)
- **What changed.** Google redesigned its results page in the EEA; free product listings and "Popular products" units disappeared around 15–18 Sep 2026. A "comparison sites" unit lists aggregators, with Google as one row — two clicks from search to the shop instead of one. Trade press links it to the Digital Markets Act (Commission decision 23 July, 60-day window). Paid Shopping ads, CSS and feeds are unchanged. *Several outside sources, no primary source.*[^eea][^eea-press]
- **Example.** In Search Console's "Merchant listings" appearance, a German shop lost 67 % of clicks and 88 % of impressions in Germany from the week of 14 Sep 2026, while Switzerland (outside the EEA) held. "Product snippets" on normal results did not fall.[^field-notes]
- **Do:**
  - Treat organic Shopping clicks in EEA countries after mid-September 2026 as a structural break ([Search Console](../measure/search-console.md), [traffic drop](../situations/traffic-drop.md)).
  - Read Merchant Center's own free-listing clicks for the same weeks.
  - Check whether comparison sites in the new unit list your products, and what a CSS listing would cost.
  - Paid Shopping / Performance Max now cover the product grid alone in the EEA; account for it in budget plans.

## 4. How Google reads product lines and product pages
- **Product lines.** A Google product-search patent detects brand product lines from the pattern [brand][line][attribute] and adds them to the category's attribute dictionaries. *Patent (US 10,394,816, filed 2012; status not verified).*[^sbs-productlines] **Do:** name each line consistently in titles, feeds and filter labels, and give it a filterable, linkable facet ([feeds and Merchant Center](../channels/feeds-and-merchant-center.md), [category pages](../page-types/category-pages.md)).
- **Chrome's shopping classifier is not a ranking input.** The extracted model takes `float32[1,1536]`: a 768-dimension embedding of title + URL plus the 768-dimension mean of passage embeddings. Content comes from AnnotatedPageContent 5 seconds after load: at most 10 passages of up to 100 words, each truncated to 64 tokens, with items under 5 words merged — an effective view of ~400–450 words. It feeds History Journeys and a "shopping user" segment, not rankings. *From code (extracted TFLite models).*[^dj-shopclf] It matches the 10 × ~100-word reading described in [AI assistants](ai-assistants.md#1-the-opening-of-the-page-carries-it). **Do:** use descriptive, product-specific titles and URLs, and put product text above boilerplate ([product pages](../page-types/product-pages.md)).
- **AI Mode layout tags.** Leaked prompt content suggests `<ShoppingOffers>` is used only for "single, concrete product iterations" (SkuLevelProduct, GTIN), and `<Carousel>` or `<ImageGrid>` need at least 3 validated children of one entity type. *Inference — hypothesis from unverified prompt-leak content.*[^dj-tags] If true, exact GTINs and SKU-level product data decide whether an offer unit can show at all.

## 5. Shopping signals in assistant answers
Steve Toth sells a paid research membership; his recorded sessions (vendor data, 2026-09-25, US) were B2B vendor comparisons, not product shopping, so shopping coverage is thin and samples are small.
- **Ads inside answers.** Ads appeared inside the answer only in ChatGPT signed out (an `assistant-ads` slot) and in Google AI Mode (a Sponsored block); none were seen in Gemini, Claude or Perplexity. *Measured, vendor data, small sample.*[^st-how-ai-search-works][^st-ai-mode] Compare the ChatGPT ad figures in [section 1](#1-where-ai-product-cards-come-from).
- **Gemini lifts comparison tables.** Gemini showed a `ProductComparisonTable` for product comparisons, seen only signed out; comparison tables were lifted from source pages for 5 citations signed in and 12 signed out. `EntityCard` (Google's own records) was rare. *Measured, vendor data, small sample.*[^st-gemini] **Do:** put product comparisons in plain HTML tables on the page, which Gemini can reuse. *Inference.*
- **Perplexity classifies shopping intent.** A named `shopping_intent` classifier appears in its traffic; no figures on what it changes. *Measured, vendor data.*[^st-perplexity]

## 6. How Google Shopping ranks and filters offers
- **Four catalog scores:** text relevance, salient-term similarity, measured clicks and predicted click-through (which lets new products rank before they have clicks). *From the leak (schema names, interpretation not verified).*[^rs-shopping]
- **82 filters before ranking**, including offer truthfulness, price confidence, merchant risk and deal validation: an offer whose price or stock disagrees between feed, markup and page can be dropped. *From the leak.*[^rs-shopping]
- **AI answers read five fact sheets** per product: product (27 fields), offer (30 fields, including price history, return policy, merchant rating, Q&A and agentic-checkout eligibility), reviews, brand and store. *From the leak.*[^rs-shopping]
- **Checkout inside Google.** The universal cart has been open in the US since 15 October 2026 and agentic checkout runs in the US and Australia, so some sales close without a site visit; Google-Agent uses published IP ranges and may ignore robots.txt. *Official announcements, relayed.*[^rs-shopping]
- **Do:** keep price and stock identical in feed, markup and page; fill return, shipping, review and Q&A attributes; verify Google-Agent by IP rather than blocking it; track orders placed inside Google separately ([analytics](../measure/analytics.md)).

## 7. Google's personal agent and the merchant
- **The plan.** In October 2026 the head of Google Search shared a roadmap for a "personal knowledge agent" that knows the user and acts for them, moving "from primarily finding to also doing", with 2027 as the target. *Reported by Business Insider, relayed.*[^rs-agent-2027]
- **Three agents, not one.**
  - Tasks in the Gemini app (formerly Gemini Spark) runs background jobs: emails, calls, purchases, monitoring. It works in the user's Chrome, in a remote browser or in phone apps. Free since 17 Nov 2026 in six countries; calls to businesses are US only.
  - AI Mode agents track a question and report back ("keep me updated on…"), open to everyone since 28 Sep 2026. A browsing agent with payment is with trusted testers.
  - Gemini in Chrome and Android fills forms and signs in, and places orders in some phone apps (beta on Pixel 10 and Galaxy S26, US and Korea).

  *Official announcements plus code, relayed.*[^rs-agent-2027]
- **Four paths to the merchant:** the rendered page in a browser, phone apps, integrations (connected apps in AI Mode, UCP cart and checkout, Wallet) and calls or messages. A site an agent can read covers one path of four; the others reach the same catalogue, price, stock, cart, account and order services. *From code; the framing is the source's.*[^rs-agent-2027]
- **Six levels to plug in:**
  1. Pages.
  2. The Merchant Center catalogue.
  3. Cart transfer through UCP (Google's universal cart, US since 15 Oct 2026).
  4. UCP checkout with Google Pay.
  5. A linked customer account: in code, rights to apply the merchant's offers, show loyalty benefits and view orders, receipts and reviews.
  6. A connected app in AI Mode: 42 in AI Mode settings by 30 Nov 2026, up from 6 in July; 9 listed in Google's help pages.

  *Live where stated; the rest from code.*[^rs-agent-2027]
- **Buying within a budget from authorised merchants.** In code since October 2026 (US): the user sets a maximum budget and the merchants where Gemini may buy, then confirms from a notification or lets it buy alone. Name, address and payment come from Wallet, which plans an "Agents" screen, a card issued for the agent and purchases by third-party agents connected to Wallet. The merchant's email stays the receipt. *From code.*[^rs-agent-2027]
- **Gemini's merchant list is almost all outside the EU.** Gemini recognises merchant sites and product pages from a Google list: a few dozen domains in July 2026, 17,715 on 29 Nov 2026, nearly half of them Shopify stores; 1,045 .uk and 344 EU-extension domains. *From code, as counted by the source.*[^rs-agent-2027] An EU shop is unlikely to be on it yet.
- **Newsletters lead into Google's cart.** In Gmail's Promotions tab, Google matches a newsletter's product image to the Merchant Center offer and suggests adding it to the universal cart: the sale closes on Google, without the campaign's UTMs. *From code.*[^rs-agent-2027] **Do:** link each product image in a newsletter straight to the page of an active feed offer, one merchant per image, and count those sales in the back office rather than by UTM.
- **Fewer Search ads when an agent searches.** Since late October 2026, Google's code plans to limit Search ads when an agent runs the search. *From code.*[^rs-agent-2027]
- **Triggers beyond the query.** In code (September–November 2026), tasks start from an email, a place, a notification or the phone's context; the Daily brief (US, free since September) works from Gmail, Calendar and past chats. *From code.*[^rs-agent-2027] Shopping moments then come from life events, replenishment and follow-on purchases, not only from searches. *Inference.*
- **Do:** treat the website as one interface of several: keep catalogue, price, stock, cart and loyalty usable from the site, the feed, UCP and apps, and check which of the six levels your shop platform supports. These features are US-first; read them as direction, not as current EU traffic ([sources and confidence](../reference/sources-and-confidence.md)).

## 8. A checkout Chrome's agent can finish
Findings from Chrome's code, cross-checked by the source against Google, Chrome, Shopify and OpenAI documentation (as of 4 Dec 2026). "Chrome's agent" is Gemini acting in the shopper's own tab; hosted agents (Google-Agent, ChatGPT's agent, Claude-Agent) browse from their vendor's servers. The advice is the source's unless labelled otherwise.
- **The agent reads the rendered page, not your markup.** It receives the displayed text, the clickable elements and up to 32 meta name tags; no product JSON-LD (only paywall markup), no Open Graph tags, no ads. Text in `display:none` and below-the-fold sections in `content-visibility:auto` are missing when the page first loads; a closed `<details>` accordion is read. *From code.*[^rs-agent-2027] This matches what AI fetchers do on live fetches ([AI assistants](ai-assistants.md)). **Do:** keep JSON-LD for Shopping and write price, variants, stock, delivery time, shipping cost and reviews as visible text.
- **A covered button makes the click fail.** Before clicking, the agent checks the element under the pointer; a cookie banner, sticky bar or chat bubble that hides "Add to cart" makes the click fail. It can pick an option only in a native `<select>`. *From code.*[^rs-agent-2027] **Do:** use `<button>`, `<a href>` and `<select>` with explicit labels and an `aria-label` on every icon, and keep overlays off buy buttons.
- **Site search.** The agent uses an OpenSearch description declared on the home page; without one, it types `site:yourshop.example` into the default search engine and starts from that results page, without your filters or sorting. *From code.*[^rs-agent-2027] **Do:** declare it with `<link rel="search">` and keep a GET search form with the query in the URL.
- **One origin for cart and checkout.** Every change of origin during a task, even to a `checkout.` subdomain, triggers a confirmation prompt and the agent waits for the shopper. It fills a payment iframe on another domain only if that domain is on a Google list. *From code.*[^rs-agent-2027] **Do:** keep the funnel on one origin with a mainstream payment provider.
- **Autofill.** The agent fills address, contact and card fields through autofill, section by section. An invented `autocomplete` value (`nope`, a random string) switches filling off for that field; Chrome overrides `autocomplete="off"`. Promo-code fields are detected in English only (`name="promo_code"`). *From code.*[^rs-agent-2027] **Do:** use the standard tokens: `street-address`, `postal-code`, `email`, `tel`, `cc-number`, `cc-exp`, `cc-csc`, `one-time-code`.
- **Custom dropdowns.** Country and region lists built in JavaScript stall autofill and the agent; Google writes a script per site for some checkouts (the first shipped in December 2026). *From code.*[^rs-agent-2027] **Do:** use a native `<select>`.
- **Sign-in.** The agent signs in with passwords saved in Chrome and with Sign in with Google (FedCM); other social logins stop it. Gemini's personal agent has its own address of the form `name+gemini@gmail.com`. *From code.*[^rs-agent-2027] **Do:** allow guest checkout, keep a standard username and password form (`username`, `current-password`) and accept "+" in email fields.
- **Payment.** On the site, the agent types a real card or a card token issued for it into the card fields; the browser's Payment Request sheet is no use to it. *From code.*[^rs-agent-2027] **Do:** let fraud rules accept virtual and tokenised cards, and check that 3-D Secure hands control back to the shopper.
- **CAPTCHAs are reported to Google.** Chrome reports every CAPTCHA that loads (reCAPTCHA, hCaptcha, Cloudflare Turnstile), page by page, and whether its agent was acting in the tab. *From code.*[^rs-agent-2027] **Do:** keep CAPTCHAs out of cart and checkout, except for sessions your bot protection flags as risky.
- **Checkout words are English.** Chrome classifies checkout and confirmation pages by English words in the URL or title (`/checkout`, `/payment`, `/shipping`, `/place-order`, `/thank-you`, `/receipt`), with no French, German or Spanish words; the feature using the list is off by default. *From code.*[^rs-agent-2027] On a non-English shop, an English path segment or a bilingual title is enough.
- **WebMCP tools.** Declare five to ten tools (search, filters, variant, add to cart, order tracking); Shopify has exposed ten tools on every store since 5 Aug 2026. Leave payment without auto-submit so the shopper confirms the order. *Practitioner; Shopify fact relayed.*[^rs-agent-2027] Status of WebMCP: [AI crawlers and controls](../technical/ai-crawlers-and-controls.md#agents-in-the-browser-webmcp-and-wafs).
- **Google's cart rejects incomplete offers:** offers it can't find, without a merchant ID, out of stock or incomplete. *From code.*[^rs-agent-2027] **Do:** keep price and stock aligned across feed, page and markup, and fill GTINs, variants, return policy, customer-service contact, Q&A and product documents (`question_and_answer`, `document_link`) ([feeds and Merchant Center](../channels/feeds-and-merchant-center.md)).
- **Selling inside AI Mode and Gemini (US)** needs the `/.well-known/ucp` profile (often handled by the shop platform) and Business Agent set up in Merchant Center; Copilot Checkout needs a Microsoft Merchant Center feed, ChatGPT OpenAI's product feed. *Official docs, relayed.*[^rs-agent-2027]
- **Test:** run Lighthouse's "Agentic browsing" category (Chrome 150 and later), then a full purchase with an agent (ChatGPT's agent, Claude in Chrome, Comet) through tracking and returns, counting blockers and human interventions. *Practitioner.*[^rs-agent-2027]

## 9. Agent tasks that complete once and safely
Checks from a practitioner checklist built for agent journeys; each has a stated basis (web standard, protocol spec or practice) and sources, but no measured effect on sales. *Practitioner unless labelled.*[^seofomo-agentic]
- **Preparing is not approving.** Browsing, filling a cart or comparing must never be able to place an order, book or change an account; the final action needs an explicit approval step. *Protocol specs, where implemented.*
- **Recheck price, stock and terms right before the final step,** because they change between preparing a task and finishing it; completing on stale conditions creates disputes and refunds. *Protocol specs, where implemented.*
- **No duplicates under retries.** Agents and networks retry after timeouts; without idempotency a retry creates a second order or payment. *Protocol specs, where implemented.*
- **A confirmation page is not proof.** Count a task as done only when a matching order, booking or lead exists in the back office; separate "request received" from "change completed" for cancellations and edits.
- **Enforce permissions on the server.** Agents act with delegated access; never trust the client or the model to restrict what an account can read or change. *Security practice.*
- **Treat text agents read as untrusted.** Reviews, product descriptions, uploaded files and tool outputs can carry instructions that try to hijack an agent; integrations must stay safe when the model is fooled. *Security practice.*
- **Keep the interface steady and explicit:** layout that doesn't shift while an agent acts on a screenshot taken moments earlier (a shift can turn "Add to cart" into a click on a promo); clear task states (pending, failed, done); filters that combine and a zero-results page with a way forward; progress that survives a reload or a hand-back to the person; click or typed alternatives to drag sliders and hover-only menus. *Web standards (WCAG) and platform guidance.*
- **Interruptions shouldn't block silently.** Cookie banners, login walls and bot challenges are among the most common reasons agent tasks stop; keep the legitimate ones, but let a person step in and the task resume ([section 8](#8-a-checkout-chromes-agent-can-finish) on CAPTCHAs). *Platform guidance.*
- **Test it:** the checklist's ecommerce scenario and task tests (find a product under constraints, add the right variant, reach the final step, cancel) give a repeatable run ([test 37](../measure/diagnostic-tests.md#37-agent-readiness-audit-with-task-tests)).

Related: [feeds and Merchant Center](../channels/feeds-and-merchant-center.md), [AI assistants](ai-assistants.md), [Google AI features](google-ai-features.md), [product pages](../page-types/product-pages.md), [Google updates timeline](../reference/google-updates-timeline.md).

[^chatgpt-retrieval]: Resoneo × Oncrawl, read 2026-10-27: shopping catalogue, Google data inputs, card caching.
[^chatgpt-53]: Resoneo, ChatGPT 5.3/5.4: ~10 products per shopping answer in 5.4.
[^chatgpt-shopping]: Resoneo, ChatGPT Shopping capture, 2025-11-26: quiz order. One session.
[^aio-aim]: Resoneo, AIO / AI Mode deep dive, Feb 2026: Shopping Graph anchoring.
[^intent-engine]: Resoneo, "What Google is building", Jun 2026: UCP/AP2, Merchant Center as agent catalogue.
[^ucp]: Searchind, agentic commerce, read 2026-10-27: eligibility over rank, constraint-based copy. No Google sources cited.
[^eea]: Searchind, EEA changes, read 2026-10-27: redesign, comparison-sites unit, paid Shopping unchanged.
[^eea-press]: Trade press, read 2026-10-27: removal ~15–18 Sep, Commission decision 23 Jul, 21 Sep deadline; sources disagree on some dates.
[^ai-visible]: Searchind, AI visibility, read 2026-10-27: OpenAI and Perplexity merchant programmes.
[^ignite-news]: Ignite Visibility weekly recap, week of 2026-03-01: ChatGPT carousel study (via Search Engine Land); primary study not checked.
[^ignite-ai-mode]: Ignite Visibility, 2026-09-30: claim about the Search Console opt-out, no source cited.
[^aleyda-ucp]: Aleyda Solis, ~2026-10-10, via search extracts (direct fetch blocked); date unconfirmed.
[^aleyda-global]: Aleyda Solis, Mar–Apr 2026, via search extracts: Similarweb, 10 markets, 39.3M of the AI visits ecommerce.
[^ipr-openai-feed]: iPullRank, 2025-10-20: OpenAI feed spec fields (enable_search, enable_checkout, relationships, q_and_a, model_3d_link), 15-minute updates.
[^ipr-aimode-study]: iPullRank (Monahan), 2025-09-17: 33 % shown, 2 % used; 5 product cards.
[^brodie-notes]: Brodie Clark notes, Jul 2025 – Sep 2026 (month anchors #jul-2025, #oct-2025, #nov-2025, #mar-2026, #apr-2026, #may-2026, #jun-2026, #jul-2026, #aug-2026, #sep-2026): screenshots, some backed by Google or OpenAI posts and Digiday.
[^gm-grids]: Growth Memo, 2026-03-09: sample and headline figure only; method paywalled.
[^gm-highstakes]: Growth Memo, 2026-04-07 (cut off after the 74 % figure) and 2026-10-12 (restates the rest).
[^gm-2027]: Growth Memo, 2026-10-12: shortlist figures restated; feed and PDP advice is opinion.
[^mh-lighthouse]: Marie Haynes, 2026-05-29: Lighthouse Agentic Browsing category; accessibility-tree advice is her opinion.
[^field-notes]: Anonymised shop: feed export of 2026-10-27; Search Console by search appearance and country, 17 Aug – 13 Sep vs 28 Sep – 25 Oct 2026.
[^sbs-productlines]: SEO by the Sea, 2020-01-27: patent US 10,394,816, filed 2012-12-27; product-line detection and category attribute dictionaries. Blog inactive since 2022.
[^dj-shopclf]: DEJAN, 2026-04-03: extracted Chrome TFLite models; input shape, AnnotatedPageContent timing and passage limits; uses (History Journeys, shopping-user segment).
[^dj-tags]: DEJAN, 2026-09-20: AI Mode layout tags from prompt-leak content; unverified.
[^seer-chatgpt-ads]: Seer Interactive, 2026-07-15 (updated 2026-07-28): ~2 weeks, 97 tracking workspaces, 3,697 ads, US, mostly B2B; 7.1 % → 77 % of responses with ads; own ad on 7.3 % of branded prompts; advertiser mentioned 5.4 %; 38 % on-topic; no CTR/CPC.
[^ja-condition]: Jono Alderson, 2026-09-27: argument that agents act on standing conditions and re-check; eligibility depends on offer accuracy across sources. No data.
[^gn-html]: Barry Adams, 2025-08-06: practitioner advice on semantic HTML; structured data can't identify the add-to-cart control, native buttons and forms can.
[^st-how-ai-search-works]: Steve Toth (sells a paid membership), 2026-10-06: 277 browser HAR recordings of 3-turn conversations (opening question, vendor comparison, final decision; B2B, not shopping), 8 platforms, 13 signed-in/out modes, all 2026-09-25, Chrome on Mac, US; HAR shows browser traffic only, label meanings are the author's inference; per-platform samples are smaller than 277.
[^st-ai-mode]: Steve Toth, undated guide, read 2026-10-29: 30 AI Mode conversations, 280 cited sources; pool size inferred from `srcId`; relays Google's AI Mode announcement (UK, 2025-07-28) and Search Central; vendor data.
[^st-gemini]: Steve Toth, undated guide, read 2026-10-29: 47 Gemini conversations (32 signed in, 15 signed out); 389 citation spans; vendor data.
[^st-perplexity]: Steve Toth, undated guide, read 2026-10-29 (first ~100k characters): 48 Perplexity conversations (33 signed in, 15 incognito); vendor data.
[^rs-shopping]: Resoneo, Nov 2026: internal schema names (interpretation not verified) plus Merchant Center rules: Shopping Graph >60 billion listings; 4 catalog scores (relevance, salient-term similarity, NavBoost clicks, predicted CTR for new products); 82 filters in ten groups (offer truthfulness, price confidence, merchant risk, deal validation…); image score reads background, framing and quality (Merchant Center: product fills 75–90 % of the frame); strikethrough prices need a reference price in force 30 of the last 200 days and a 5–90 % discount; AI answers read five fact sheets (product 27 fields, offer 30 incl. price history, return policy, merchant rating, Q&A, agentic-checkout eligibility); universal cart open in the US since 2026-10-15, agentic checkout in the US and Australia; Google-Agent uses published IP ranges and may ignore robots.txt.
[^rs-agent-2027]: Resoneo, Dec 2026, read in full 2026-12-09. Relays Business Insider (2026-11-30) on the October 2026 Search roadmap memo. Code findings (strings, settings and lists in Google apps and Chrome; interpretation not verified): 13 agent capabilities with status (5 live, 1 announced, 2 testing, 5 in code); AI Mode connected apps 6 (Jul) to 42 (30 Nov 2026), 9 in help pages; 129 personalisation sources, 65 consumer (39 sources, 26 derived profiles); Magic Cue record types from its model instructions; Wallet "Agents" screen; Search ads limited when an agent searches (late Oct 2026); Gmail Promotions newsletter-to-cart matching; Gemini merchant list 17,715 domains on 2026-11-29 (1,045 .uk, 344 EU extensions); Chrome off-limits lists (~53,000 sensitive sites; 2,144 age-restricted, Sept 2026, in force late Nov); Chrome agent page input (displayed text, up to 32 meta name tags, no JSON-LD except paywall, no Open Graph); covered-button check, native select, OpenSearch or site: fallback, origin-change prompts, English checkout word list, autofill tokens, per-site dropdown scripts (first Dec 2026), FedCM, name+gemini address, CAPTCHA reporting. Vendor-doc items cross-checked by the source: Google-Agent IP ranges, Web Bot Auth test, Signature-Agent header, Claude-Agent IPs, Shopify WebMCP tools since 2026-08-05, Lighthouse Agentic browsing (Chrome 150+), UCP and Business Agent. Advice to merchants is the source's.
[^seofomo-agentic]: Aleyda Solis (Orainti, SEOFOMO), Agentic Findability & Experience Checklist v6.1, updated 2026-12-09, read in full in a browser 2026-12-10: 58 checks in 9 layers (21 P0, 6 conditional), 32 task tests, failure types, a common-claims table, scenarios by site type; each check carries a requirement basis (platform requirement 5, platform guidance 18, web standard 5, protocol spec if implemented 7, the rest practitioner practice, security practice or experimental) and dated source IDs. Free Excel workbook and Claude skill. It states it is a reference, not a score, and guarantees no visibility.
[^ma-chatgpt-anatomy]: Martín Aberastegue, LinkedIn post and attached 16-slide PDF, 2026-12-17, read in full. One capture of ChatGPT web traffic (22 everyday questions; 10 answers counted for retrieved vs cited) plus 9,173 code files of the web app, December 2026, Germany. The slides mark findings "confirmed" (matching published work by DEJAN, Seer Interactive, Resoneo/Oncrawl, Steve Toth, Metehan Yeşilyurt, Natzir Turrado) or "new" (this capture alone; the author asks readers to test them). Small samples; the author maintains this playbook.
