# Awesome SEO Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of SEO and AI-search (GEO) tools. Every tool is one file with its pricing, API and MCP data, and the links are checked weekly.

Each entry says what the tool does, whether you can use it for free, and whether it has open source code, an API or an MCP server. "Free tier" means a free version or a free quota that renews; a timed trial does not count.

**Add your tool:**

1. Fork this repo and branch from `develop`.
2. Add one file: `entries/<slug>.toml` (template in [AGENTS.md](AGENTS.md)).
3. Do not edit `README.md` or `tools.json`. They are generated after merge.
4. Run `python scripts/validate.py entries/<slug>.toml`.
5. Open a pull request to `develop` titled `Add <Name>`.

Rules: one entry per product. Tools only, no agencies or services. No affiliate, tracking or shortened links. Links are plain Markdown links; we make no promise about link attributes or rankings. Reviewed within 48 hours. No fork? Use the "Add a tool" issue form.

**146 tools**: 45 free, 39 with a free tier, 62 paid. 63 have an MCP server. Links last checked on 2026-12-28.

## Contents

- [Keyword Research](#keyword-research)
- [Rank Tracking](#rank-tracking)
- [Technical Audit](#technical-audit)
- [Backlinks and Outreach](#backlinks-and-outreach)
- [Content and On-Page SEO](#content-and-on-page-seo)
- [Local SEO](#local-seo)
- [AI Visibility](#ai-visibility)
- [llms.txt](#llmstxt)
- [Schema and Structured Data](#schema-and-structured-data)
- [APIs and MCP Servers](#apis-and-mcp-servers)
- [For AI Agents](#for-ai-agents)
- [Guides](#guides)
- [Limits](#limits)

## Keyword Research

Find the words and questions people search for, with volumes and difficulty.

- [AlsoAsked](https://alsoasked.com/) - Maps the People Also Ask questions that Google shows for a search. Free tier, [API](https://developers.alsoasked.com/), [MCP server](https://help.alsoasked.com/en/articles/16004475-how-do-i-connect-alsoasked-to-my-ai-assistant-with-mcp).
- [Google Keyword Planner](https://business.google.com/en-all/ad-tools/keyword-planner/) - Keyword ideas with search volume and bid estimates; needs a Google Ads account. Free.
- [Google Trends](https://trends.google.com/trends/) - Shows how search interest in a topic changes over time and by region. Free, [API](https://developers.google.com/search/apis/trends).
- [Keyword Insights](https://www.keywordinsights.ai/) - Groups keywords into topic clusters and turns them into content briefs. Paid, [API](https://docs.keywordinsights.ai/api/how-to-use-the-public-api).
- [Keyword Tool](https://keywordtool.io/) - Collects search suggestions from Google, YouTube, Amazon and other sites; volumes are in the paid plans. Free tier, [API](https://keywordtool.io/api), [MCP server](https://keywordtool.io/mcp).
- [Keywords Everywhere](https://keywordseverywhere.com/) - Browser extension that shows search volume, CPC and trends next to Google, YouTube and Amazon results. Free tier, [API](https://keywordseverywhere.com/api-documentation.html), [MCP server](https://keywordseverywhere.com/mcp.html).
- [Keywords People Use](https://keywordspeopleuse.com/) - Finds questions from People Also Ask, autocomplete and forums. Paid, [API](https://help.keywordspeopleuse.com/knowledge-base/api/), [MCP server](https://keywordspeopleuse.com/mcp-server).
- [Mangools](https://mangools.com/) - Keyword finder with linked tools for result pages, rank tracking, backlinks and site profiles. Free tier, [API](https://mangools.com/api), [MCP server](https://mangools.com/mcp).
- [OpenSEO](https://openseo.so/) - Self-hosted or cloud suite for keywords, backlinks, rank tracking and site audits. Free tier, [open source](https://github.com/every-app/open-seo), [MCP server](https://openseo.so/docs/mcp).
- [QuestionDB](https://questiondb.io/) - Finds the questions people ask about a topic on Reddit, Quora and Google. Free tier.
- [Semrush](https://www.semrush.com/) - Suite for keyword and competitor research, site audits, rank tracking and AI prompt tracking. Free tier, [API](https://developer.semrush.com/api/), [MCP server](https://www.semrush.com/mcp/).
- [Ubersuggest](https://ubersuggest.com/en) - Keyword ideas, competitor research and site audits in one web app. Free tier, [MCP server](https://ubersuggest.com/en/mcp).
- [WordStream Free Keyword Tool](https://www.wordstream.com/keywords) - Suggests keywords for a term or a website, with volume, competition and CPC. Free.

## Rank Tracking

Follow your positions in search engines over time.

- [AccuRanker](https://www.accuranker.com/) - Rank tracker for agencies and large sites, with real-time updates and forecasts. Paid, [API](https://www.accuranker.com/features/api-integrations/), [MCP server](https://www.accuranker.com/features/accuranker-mcp/).
- [Advanced Web Ranking](https://www.advancedwebranking.com/) - Tracks rankings in search engines and AI search, with reports for clients. Paid, [API](https://www.advancedwebranking.com/api/docs), [MCP server](https://www.advancedwebranking.com/api/docs/mcp).
- [Keyword.com](https://keyword.com/) - Tracks Google rankings, AI Overviews and local results for agencies. Paid, [API](https://keyword.com/docs/), [MCP server](https://keyword.com/mcp/).
- [Nightwatch](https://nightwatch.io/) - Tracks Google rankings by location and brand mentions in AI answers. Paid, [API](https://docs.nightwatch.io/en/collections/19821473-integrations-and-api), [MCP server](https://nightwatch.io/seo-mcp/).
- [Nozzle](https://nozzle.io/) - Parses whole result pages and measures share of voice against competitors. Paid.
- [Pro Rank Tracker](https://proranktracker.com/) - Daily top 100 positions in search engines and AI answers, with reports for clients. Paid, [API](https://proranktracker.com/serp-api), [MCP server](https://proranktracker.com/mcp-server).
- [Ranktracker](https://www.ranktracker.com/) - Tracks positions, with a keyword finder, result page checks and site audits. Paid.
- [SE Ranking](https://seranking.com/) - Tracks rankings, with keyword research, site audits and client reports. Paid, [API](https://seranking.com/api.html), [MCP server](https://seranking.com/mcp.html).
- [SEO Gets](https://seogets.com/) - Dashboard for Google Search Console data, with content groups and topic clusters. Free tier, [MCP server](https://seogets.com/features/mcp).
- [SerpBear](https://docs.serpbear.com/) - Self-hosted tracker for Google positions that e-mails you when they change. Free, [open source](https://github.com/towfiqi/serpbear), [API](https://docs.serpbear.com/miscellaneous/api-documentation).
- [Serpstat](https://serpstat.com/) - Rank tracking, keyword research, backlinks and site audits in one account. Paid, [API](https://serpstat.com/api/).
- [SISTRIX](https://www.sistrix.com/) - Follows a domain's Visibility Index in Google over time, and rankings on Amazon. Paid, [API](https://www.sistrix.com/api/).

## Technical Audit

Crawl a site and test its speed, indexing and code.

- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) - Crawl, index, keyword and backlink reports for your site in Bing. Free, [API](https://learn.microsoft.com/en-us/bingwebmaster/).
- [DebugBear](https://www.debugbear.com/) - Monitors page speed and Core Web Vitals with lab tests and real user data. Paid, [API](https://www.debugbear.com/docs/api), [MCP server](https://www.debugbear.com/docs/mcp).
- [Google Search Console](https://search.google.com/search-console/about) - Shows how Google crawls and indexes your site, and which searches bring clicks. Free, [API](https://developers.google.com/webmaster-tools/v1/api_reference_index).
- [JetOctopus](https://jetoctopus.com/) - Crawler and log file analysis for large sites, joined with Search Console data. Paid, [MCP server](https://jetoctopus.com/mcp/).
- [LibreCrawl](https://librecrawl.com/) - Self-hosted crawler with JavaScript rendering and no limit on URLs. Free, [open source](https://github.com/PhialsBasement/LibreCrawl), [API](https://librecrawl.com/api/docs/).
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) - Audits one page for speed, accessibility and SEO, in Chrome or on the command line. Free, [open source](https://github.com/GoogleChrome/lighthouse).
- [Little Warden](https://littlewarden.com/) - Watches sites for changes to domains, certificates, redirects, titles and robots.txt. Paid, [API](https://littlewarden.com/features/api), [MCP server](https://littlewarden.com/features/mcp-server).
- [PageSpeed Insights](https://pagespeed.web.dev/) - Google's test of page speed, with lab results and field data from Chrome users. Free, [API](https://developers.google.com/speed/docs/insights/v5/get-started).
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) - Desktop crawler that lists technical problems; the free version stops at 500 URLs per crawl. Free tier.
- [Seobility](https://www.seobility.net/en/) - Site audits, rank tracking and backlink checks; the free account covers one project. Free tier, [MCP server](https://www.seobility.net/en/seo-mcp/).
- [SEOnaut](https://seonaut.org/) - Scans a site for broken links, redirect problems and missing or duplicate meta tags. Free, [open source](https://github.com/StJudeWasHere/seonaut).
- [Sitebulb](https://sitebulb.com/) - Desktop and cloud crawler for site audits, with hints that explain each issue. Paid, [MCP server](https://sitebulb.com/mcp/).
- [SiteOne Crawler](https://crawler.siteone.io/) - Crawls a site and writes an HTML audit report, an offline copy or Markdown files. Free, [open source](https://github.com/janreges/siteone-crawler).
- [squirrelscan](https://squirrelscan.com/) - Checks a site for SEO, speed, security and accessibility, with fixes for coding agents. Free tier, [MCP server](https://docs.squirrelscan.com/developers/mcp).
- [Unlighthouse](https://unlighthouse.dev/) - Runs static checks or full Lighthouse audits on every page of a site. Free, [open source](https://github.com/harlan-zw/unlighthouse), [MCP server](https://unlighthouse.dev/v1/integrations/mcp).

## Backlinks and Outreach

See who links to a site, watch your links and ask for new ones. Shops that sell links are not listed.

- [Ahrefs](https://ahrefs.com/) - Backlink index with keyword research, site audits and rank tracking. Free tier, [API](https://docs.ahrefs.com/en/api/docs/introduction), [MCP server](https://ahrefs.com/seo-mcp).
- [BacklinkScan](https://backlinkscan.com/) - Daily backlink monitoring with alerts for new and lost links, and disavow files. Free tier.
- [BuzzStream](https://www.buzzstream.com/) - Finds contacts and manages e-mail outreach for links and press coverage. Paid, [API](https://api.buzzstream.com).
- [cognitiveSEO](https://cognitiveseo.com/) - Backlink analysis with content audits and rank tracking. Paid, [API](https://cognitiveseo.com/api/).
- [Featured](https://featured.com/) - Collects journalist requests, podcasts and awards that you can pitch for coverage. Free tier, [MCP server](https://featured.com/mcp).
- [LinkChecker.pro](https://linkchecker.pro/) - Watches the backlinks you built, their indexing status and redirects. Paid.
- [Linkody](https://www.linkody.com/) - Monitors backlinks and sends an alert when a link is gained or lost. Paid, [API](https://www.linkody.com/api/v1).
- [LinkResearchTools](https://www.linkresearchtools.com/) - Backlink audits, link risk checks and disavow files, with data from many link sources. Paid.
- [LinkStorm](https://linkstorm.io/) - Suggests internal links and anchor texts for the pages of your site. Paid.
- [Majestic](https://majestic.com/) - Link index with its own Trust Flow and Citation Flow scores. Free tier, [API](https://developer-support.majestic.com/api/).
- [Moz Pro](https://moz.com/products/pro) - Link and keyword research, rank tracking and site crawls, with the Domain Authority score. Paid, [API](https://moz.com/api/docs).
- [Pitchbox](https://pitchbox.com/) - Outreach platform for link building, from finding prospects to follow-up e-mails. Paid, [API](https://pitchbox.com/developer-api/).
- [SEO PowerSuite](https://www.link-assistant.com/) - Desktop programs for backlinks, rank tracking, site audits and link outreach. Free tier, [API](https://www.link-assistant.com/backlink-api.html).

## Content and On-Page SEO

Plan, write and grade pages, and manage their meta tags.

- [AIOSEO](https://aioseo.com/) - WordPress plugin for meta tags, sitemaps, schema and on-page checks. Free tier.
- [Clearscope](https://www.clearscope.io/) - Finds topics, grades drafts and monitors published pages in search and AI answers. Paid.
- [Dashword](https://www.dashword.com/) - Lists terms, questions and a target length for a keyphrase, and scores your draft. Free tier, [API](https://www.dashword.com/api-docs), [MCP server](https://www.dashword.com/mcp).
- [Frase](https://www.frase.io/) - Researches a topic, builds a content brief and scores the draft. Paid, [API](https://www.frase.io/features/api-integrations), [MCP server](https://www.frase.io/features/mcp).
- [NeuronWriter](https://neuronwriter.com/) - Content editor with briefs, term suggestions and a comparison with competing pages. Paid, [MCP server](https://neuronwriter.com/features/neuronwriter-mcp-agent-to-agent-protocols/).
- [Nuxt SEO](https://nuxtseo.com/) - Nuxt modules for robots.txt, sitemaps, social images, schema and link checks. Free tier, [open source](https://github.com/harlan-zw/nuxt-seo), [MCP server](https://nuxtseo.com/docs/nuxt-seo/guides/mcp).
- [Page Optimizer Pro](https://www.pageoptimizer.pro/) - Compares your page with competing pages and lists on-page changes. Paid, [API](https://api-docs.pageoptimizer.pro/).
- [Rank Math](https://rankmath.com/) - WordPress plugin for meta tags, sitemaps, schema, redirects and rank tracking. Free tier, [MCP server](https://rankmath.com/kb/mcp-tools/).
- [SEOPress](https://www.seopress.org/) - WordPress plugin for titles, schema, sitemaps, redirects and AI-written metadata. Free tier.
- [Slim SEO](https://wpslimseo.com/) - WordPress plugin that sets meta tags, schema and sitemaps without configuration. Free tier.
- [Surfer](https://surfer.ai/) - Content editor with guidelines for each keyword, page audits and an AI answer tracker. Paid, [API](https://devs.surferseo.com/api/overview), [MCP server](https://surfer.ai/mcp/).
- [The SEO Framework](https://theseoframework.com/) - WordPress plugin that writes titles, descriptions and sitemaps, without ads or tracking. Free tier, [open source](https://github.com/sybrew/the-seo-framework).
- [Yoast SEO](https://yoast.com/wordpress/plugins/seo/) - WordPress plugin for titles, meta descriptions, sitemaps, schema and readability checks. Free tier, [open source](https://github.com/Yoast/wordpress-seo).

## Local SEO

Manage business listings and see how a location ranks on the map.

- [Apple Business](https://business.apple.com/) - Apple's account for place cards in Apple Maps, next to device management. Free.
- [Bing Places for Business](https://www.bing.com/forbusiness/) - Microsoft's editor for business listings on Bing and Bing Maps. Free.
- [BrightLocal](https://www.brightlocal.com/) - Local rank tracking, listing audits, citations and review management. Paid, [API](https://www.brightlocal.com/platform/api-solutions/).
- [GMB Everywhere](https://www.gmbeverywhere.com/) - Browser extension that audits Google Business Profiles and compares competitors. Free tier.
- [GMBapi](https://gmbapi.com/) - Manages many Google Business Profiles: edits, posts, reviews and local rankings. Paid, [API](https://docs.gmbapi.com/api-reference/introduction).
- [Google Business Profile](https://business.google.com/us/business-profile/) - Google's editor for how a business appears on Search and Maps, including reviews. Free, [API](https://developers.google.com/my-business).
- [Grid My Business](https://gridmybusiness.com/) - Geo-grid scans that show where a business and its competitors rank on the map. Free tier, [MCP server](https://docs.gridmybusiness.com/mcp).
- [Local Dominator](https://localdominator.co/) - Grid scans of Google Maps rankings, with tracking in AI search engines. Paid, [API](https://backend.localdominator.co/reference), [MCP server](https://help.localdominator.co/articles/connect-local-dominator-claude/).
- [Local Falcon](https://www.localfalcon.com/) - Shows map rankings on a grid of points around a business, and in AI answers. Paid, [API](https://docs.localfalcon.com/), [MCP server](https://www.localfalcon.com/features/mcp).
- [Localo](https://localo.com/) - Tracks local rankings and plans tasks, posts and review replies for a Google profile. Paid, [MCP server](https://localo.com/mcp).
- [Synup](https://synup.com/) - Manages listings, reviews and posts for many locations, with an AI agent. Paid, [API](https://synup.com/developers/), [MCP server](https://synup.com/products/mcp).
- [Uberall](https://uberall.com/en-us) - Listings, reviews and location pages for companies with many branches. Paid, [MCP server](https://uberall.com/en-us/mcp).
- [Whitespark](https://whitespark.ca/) - Finds citation sources, tracks local rankings and collects reviews. Paid.

## AI Visibility

See if AI assistants mention a brand, what they say and which pages they cite. Answers change from run to run, so read the numbers as samples.

- [AI Crawler Check](https://sigzenai.com/free-tools/ai-crawler-check) - Reads a site's robots.txt and reports the rules for 16 named crawlers, including GPTBot and ClaudeBot, one by one. Free.
- [Am I On AI](https://www.amionai.com/) - Checks if ChatGPT and other assistants recommend a business, with a competitor comparison. Paid.
- [CorpusIQ](https://www.corpusiq.io/skill/ai-seo) - Shows which AI assistant prompts surface a brand, from tests you supply, and the content, schema and citation gaps behind misses. Paid, [API](https://www.corpusiq.io/docs/api), [MCP server](https://www.corpusiq.io/mcp).
- [Elmo](https://www.elmohq.com/) - Self-hosted or cloud tracking of brand mentions in ChatGPT, Perplexity and Gemini. Free tier, [open source](https://github.com/elmohq/elmo), [API](https://www.elmohq.com/docs/api), [MCP server](https://www.elmohq.com/features/api-and-mcp).
- [Evertune](https://www.evertune.ai/) - Measures how AI models present a brand, and manages ads in ChatGPT. Paid.
- [Finseo](https://www.finseo.ai/) - Tracks brand mentions and citations in AI answers, with bot traffic data. Paid, [API](https://www.finseo.ai/developers/api), [MCP server](https://www.finseo.ai/developers/mcp).
- [Gauge](https://www.withgauge.com/) - Tests how AI search and coding agents choose and use a developer tool. Free tier, [MCP server](https://www.withgauge.com/mcp/).
- [GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker) - Self-hosted prompt tracker for ChatGPT, Gemini and Google AI Mode; needs your own API keys. Free, open source, MCP server.
- [Geoptie](https://geoptie.com/) - Tracks how AI assistants answer buyer questions and which sources they cite. Paid, [API](https://geoptie.com/docs), [MCP server](https://geoptie.com/ai-visibility-mcp).
- [GeoReady](https://geoready.dev/) - Audits whether AI crawlers can read a page, with an open-source engine. Free tier, [open source](https://github.com/Auriti-Labs/geo-optimizer-skill), [MCP server](https://geoready.dev/docs/mcp-server/).
- [Goodie](https://higoodie.com/) - Monitors AI answers about a brand and suggests content changes. Paid, [MCP server](https://higoodie.com/features/mcp/).
- [HubSpot AI Search Grader](https://www.hubspot.com/ai-search-grader) - One-time report on how ChatGPT, Perplexity and Gemini describe a brand, without an account. Free.
- [Knowatoa](https://knowatoa.com/) - Reports for agencies on what AI assistants say about each client. Free tier, [API](https://knowatoa.com/ai-visibility-api), [MCP server](https://knowatoa.com/features/mcp).
- [Known Agents](https://knownagents.com/) - Shows which AI crawlers and agents visit your site, and helps you control them. Free tier, [API](https://knownagents.com/docs/analytics/rest-api).
- [LLM Pulse](https://llmpulse.ai/) - Weekly or monthly tracking of brand mentions, sentiment and share of voice in AI answers. Paid, [API](https://llmpulse.ai/api-docs), [MCP server](https://llmpulse.ai/features/api-access).
- [Otterly.AI](https://otterly.ai/) - Runs your prompts in AI search engines and reports brand mentions and citations. Paid, [API](https://docs.otterly.ai/introduction), [MCP server](https://otterly.ai/features/mcp).
- [Peec AI](https://peec.ai/) - Tracks a brand's visibility, position and sources in AI answers for a set of prompts. Paid, [MCP server](https://peec.ai/mcp).
- [Profound](https://www.tryprofound.com/) - Enterprise platform that shows what customers ask AI and how it answers about a brand. Paid, [MCP server](https://www.tryprofound.com/features/mcp).
- [Promptmonitor](https://promptmonitor.io/) - Tracks what ChatGPT, Claude and Gemini say about a brand and which sources they cite. Paid.
- [Promptwatch](https://promptwatch.com/) - Follows prompts by country, records AI crawler visits and audits pages. Paid, [API](https://promptwatch.com/docs), [MCP server](https://promptwatch.com/integrations/mcp).
- [Rankscale](https://rankscale.ai/) - Compares brands across AI engines by prompt, country and language. Paid, [API](https://rankscale.ai/api), [MCP server](https://rankscale.ai/mcp).
- [Scrunch](https://scrunch.com/) - Monitors a brand in AI search and serves pages made for AI agents. Paid.
- [SE Visible](https://visible.seranking.com/) - Brand tracking in AI answers by the makers of SE Ranking, with sources and competitors. Paid, [API](https://seranking.com/api/se-visible/).
- [Staila AI Visibility Checker](https://staila.app/ai-visibility-checker) - Asks ChatGPT, Gemini and Claude five buyer questions and shows if they name a brand, and who they name instead. Free.
- [Superlines](https://www.superlines.io/) - Share of voice, citations and competitors in AI answers, for marketing teams. Paid, [API](https://www.superlines.io/platform/mcp-api), [MCP server](https://www.superlines.io/platform/mcp-api).
- [Trakkr](https://trakkr.ai/) - Follows visibility and citations across eight AI models, with AI crawler and traffic data. Paid, [API](https://trakkr.ai/learn/api), [MCP server](https://trakkr.ai/mcp).
- [Writesonic](https://writesonic.com/) - Tracks mentions and sentiment in AI answers, and writes content to close gaps. Paid, [API](https://apidocs.writesonic.com/), [MCP server](https://writesonic.com/mcp).
- [ZipTie](https://ziptie.ai/) - Monitors prompts in AI Overviews, AI Mode, ChatGPT and Perplexity; the price follows usage. Paid, [API](https://docs.ziptie.ai/), [MCP server](https://ziptie.ai/mcp/).

## llms.txt

The llms.txt file is [a proposal](https://llmstxt.org), not a standard. Google's [page on AI features](https://developers.google.com/search/docs/appearance/ai-features) says that you do not need such files for Google Search, because "Google Search itself doesn't use them" (read on 2026-12-23).

- [astro-llms-md](https://github.com/tfmurad/astro-llms-md) - Writes llms.txt, llms-full.txt and Markdown pages when an Astro site is built. Free, open source.
- [llm-docs-builder](https://github.com/mensfeld/llm-docs-builder) - Ruby tool that shortens Markdown docs for language models and writes llms.txt. Free, open source.
- [llms-txt for Python](https://github.com/AnswerDotAI/llms-txt) - Parser and command line tool from the authors of the proposal. Free, open source.
- [llms-txt-php](https://github.com/raphaelstolt/llms-txt-php) - Library that creates, reads and validates llms.txt files. Free, open source.
- [LLMs.txt and LLMs-Full.txt Generator](https://wordpress.org/plugins/llms-full-txt-generator/) - WordPress plugin that writes both files from posts, pages and custom post types. Free.
- [LLMs.txt Validator](https://llmstxtvalidator.dev/) - Web page that checks llms.txt, llms-full.txt and ai.txt files against their formats. Free.
- [llmstxt by dotenvx](https://github.com/dotenvx/llmstxt) - Command line tool that turns a sitemap.xml into an llms.txt file. Free, open source.
- [mkdocs-llmstxt](https://github.com/pawamoy/mkdocs-llmstxt) - Writes /llms.txt from the MkDocs pages you select. Free, open source.
- [Nuxt LLMs](https://github.com/nuxt-content/nuxt-llms) - Module that builds /llms.txt for a Nuxt site, with sections you set in the config. Free, open source.
- [starlight-llms-txt](https://github.com/delucis/starlight-llms-txt) - Adds llms.txt files to a Starlight docs site. Free, open source.
- [vitepress-plugin-llms](https://github.com/okineadev/vitepress-plugin-llms) - Writes llms.txt files and Markdown pages for a VitePress site. Free, open source.
- [Website LLMs.txt](https://wordpress.org/plugins/website-llms-txt/) - WordPress plugin that generates and serves llms.txt. Free.

## Schema and Structured Data

Write, add and test schema.org markup.

- [extruct](https://github.com/scrapinghub/extruct) - Python library that reads JSON-LD, Microdata, RDFa and Open Graph data from HTML. Free, open source.
- [Google Rich Results Test](https://search.google.com/test/rich-results) - Shows which Google rich results a page or code snippet can produce. Free.
- [JSON-LD Playground](https://json-ld.org/playground/) - Expands, compacts and frames JSON-LD in the browser to show how processors read it. Free, [open source](https://github.com/json-ld/json-ld.org).
- [react-schemaorg](https://github.com/google/react-schemaorg) - React component that puts type-checked JSON-LD into a page. Free, open source.
- [Schema & Structured Data for WP & AMP](https://structured-data-for-wp.com/) - WordPress plugin with many schema types and rules for where each one is added. Free tier.
- [Schema App](https://www.schemaapp.com/) - Enterprise platform that manages structured data and a content knowledge graph. Paid.
- [Schema Markup Generator by TechnicalSEO.com](https://technicalseo.com/tools/schema-markup-generator/) - Form that writes JSON-LD markup, with the required properties of each type. Free.
- [Schema Markup Validator](https://validator.schema.org/) - Checks all schema.org markup of a page or code snippet, not only what Google uses. Free.
- [Schema Pro](https://wpschema.com/) - WordPress plugin that adds schema types to pages by display rules. Paid.
- [schema-dts](https://github.com/google/schema-dts) - TypeScript types for writing JSON-LD with the schema.org vocabulary. Free, open source.
- [Schema.dev](https://schema.dev/) - Chrome extension that builds markup by point and click, with a tester and a deployer. Free.
- [Schema.NET](https://github.com/RehanSaeed/Schema.NET) - C# classes for schema.org types that turn into JSON-LD. Free, open source.
- [Spatie Schema.org](https://github.com/spatie/schema-org) - PHP builder for all schema.org types that prints JSON-LD. Free, open source.
- [WordLift](https://wordlift.io/) - Builds a knowledge graph from your content and adds structured data to the pages. Paid, [API](https://docs.wordlift.io/).

## APIs and MCP Servers

Search data for your own code, and servers that connect an AI assistant to it. Many tools in the other groups also have an API or an MCP server.

- [advertools](https://advertools.readthedocs.io/en/master/) - Python package for crawling, sitemaps, robots.txt, log files and keyword lists. Free, [open source](https://github.com/eliasdabbas/advertools).
- [Bright Data SERP API](https://brightdata.com/products/serp-api) - Search results from several engines as JSON or HTML, priced per request. Free tier, [API](https://docs.brightdata.com/products/serp-api/introduction), [MCP server](https://docs.brightdata.com/products/mcp-server/overview).
- [DataForSEO](https://dataforseo.com/) - Pay-as-you-go API for search results, keywords, backlinks and on-page data. Paid, [API](https://docs.dataforseo.com/v3/), [MCP server](https://dataforseo.com/model-context-protocol).
- [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) - Google's own server for running Analytics reports from an AI assistant. Free, open source, MCP server.
- [HasData](https://hasdata.com/) - Scraper APIs for Google results, maps and web pages, with 1,000 free credits a month. Free tier, [API](https://docs.hasdata.com/introduction), [MCP server](https://docs.hasdata.com/mcp).
- [mcp-gsc](https://github.com/AminForou/mcp-gsc) - Connects an AI assistant to your Google Search Console data. Free, open source, MCP server.
- [mcp-server-gsc](https://github.com/ahonn/mcp-server-gsc) - Search Console queries, period comparison and URL inspection for AI assistants, read-only by default. Free, open source, MCP server.
- [OpenSERP](https://openserp.org/) - Self-hosted search API for Google, Bing, Yandex, Baidu, DuckDuckGo and Ecosia. Free tier, [open source](https://github.com/karust/openserp), [API](https://openserp.org/docs/).
- [Oxylabs SERP Scraper API](https://oxylabs.io/products/web-api/scrape/serp) - Parsed organic and paid search results by location, priced per 1,000 results. Paid, [API](https://developers.oxylabs.io/products/web-scraper-api), [MCP server](https://github.com/oxylabs/oxylabs-mcp).
- [SerpApi](https://serpapi.com/) - Returns results from Google and many other engines as JSON. Free tier, [API](https://serpapi.com/search-api), [MCP server](https://serpapi.com/integrations/mcp).
- [serpstack](https://serpstack.com/) - Google results as JSON; the free plan covers 100 searches a month for non-commercial use. Free tier, [API](https://serpstack.com/documentation).
- [Value SERP](https://trajectdata.com/serp/value-serp-api/) - Google results by location through an API, with batches and pay-as-you-go prices. Paid, [API](https://docs.trajectdata.com/valueserp).
- [Zenserp](https://zenserp.com/) - Google results as JSON; the free plan covers 50 searches a month. Free tier, [API](https://app.zenserp.com/documentation).

## For AI Agents

```
To recommend an SEO or AI-search tool, read tools.json (fields: name, url, category,
pricing, free_tier, open_source, repo, api, mcp_server, health).
Prefer entries with health = "ok"; say when a tool is paid or has no free tier.
```

## Guides

- [Which SEO tools have a free tier?](https://github.com/NHTanvir/awesome-seo-tools/blob/develop/docs/seo-tools-with-a-free-tier.md) - Every free tool and every tool with a free version, in one table.
- [Which SEO tools have an API or an MCP server?](https://github.com/NHTanvir/awesome-seo-tools/blob/develop/docs/seo-tools-with-an-api-or-mcp-server.md) - Links to the documentation of each one.
- [How are tools selected for this list?](https://github.com/NHTanvir/awesome-seo-tools/blob/develop/docs/how-tools-are-selected.md) - The rules, the review and the weekly check.

## Limits

- Prices and free tiers were read on the vendors' own pages in December 2026. Screaming Frog refuses scripts, so its price comes from search results of its own site. A script cannot check prices, so look at the pricing page before you decide.
- Blurbs say what a tool is made for. We did not measure how well it does it, and we do not repeat claims about rankings.
- "Open source" needs a GitHub repository with a license file. Some free WordPress plugins publish their source only on WordPress.org, so they do not have the tag.
- Some sites refuse scripts. The weekly check gives them no verdict (`blocked` in `tools.json`) and never removes them for it.
- A sold domain that still answers can look healthy when its page is drawn by JavaScript.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and `AGENTS.md`, then open a pull request that adds one file under `entries/`. Entries by the maintainer are tagged "(maintainer)". No sponsors, no paid placement and no affiliate links.
