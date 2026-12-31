# Awesome GEO [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of Generative Engine Optimization resources for AI search, answer engines, citations, and brand visibility.

A starting point for measuring AI visibility, checking crawler access, and evaluating claims about what earns citations. Start with the reading path below, then use the full index for deeper work.

Maintained by Trakkr, an AI visibility platform. Trakkr is listed first in commercial tools because it maintains this repository; remaining commercial entries are alphabetical.

Machine-readable index: [`resources.json`](resources.json). Selection criteria: [Contributing](CONTRIBUTING.md). Listing a resource is not an endorsement of its marketing claims.

## Start here

Read these in order if you are new to GEO.

1. **Understand the search surface.** [Google's AI search guidance](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) explains eligibility and content practices for Google's AI features. Do not assume every provider works the same way.
2. **Measure variation before claiming a win.** [Don't Measure Once](https://arxiv.org/abs/2604.07585) studies repeated AI visibility measurements. Keep the prompts, engine, locale, dates, and number of runs alongside any reported score.
3. **Inspect the sources behind an answer.** [Trakkr's citation source index](https://trakkr.ai/trakkr-research/citation-sources) provides a public domain explorer. It describes a monitored panel, not the whole web or each provider separately.
4. **Check access separately from visibility.** [Mydentify's crawler checker](https://mydentify.com/tools/ai-crawler-access-checker) distinguishes search, user retrieval, and training bots. User-agent probes cannot reproduce requests from verified provider IPs.
5. **Test a proposed fix before rolling it out.** [Trakkr's llms.txt study](https://trakkr.ai/trakkr-research/llmstxt-effect) explains why an observational association does not establish the effect of adding a file.

## Measure the right outcome

| Question | Evidence to keep | What it does not establish |
| --- | --- | --- |
| Can a crawler retrieve the page? | HTTP response, robots rules, page directives, and relevant server logs | That the page was indexed or cited |
| Does the answer mention the brand? | Full answers, prompt set, engine, locale, run dates, and repeated samples | That the answer links to your site or sends traffic |
| Does the answer cite the page? | Source URLs and citation counts over the same prompt set | That a page change caused those citations |
| Does this help the business? | Referral visits, signups, and conversions with attribution limits | That all AI-assisted discovery is visible in analytics |

Read proprietary readiness scores as tool-specific checks. They are not observed citation rates or comparable rankings across vendors. Treat before-and-after changes as tentative when prompts, models, or sampling also changed.

## Contents

- [Start here](#start-here)
- [Measure the right outcome](#measure-the-right-outcome)
- [What is GEO](#what-is-geo)
- [Trakkr Research and Data](#trakkr-research-and-data)
- [Tools (Commercial)](#tools-commercial)
- [Tools (Open Source and Free)](#tools-open-source-and-free)
- [Free Checkers](#free-checkers)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [llms.txt](#llmstxt)
- [Schema and Structured Data for AI](#schema-and-structured-data-for-ai)
- [Research Papers](#research-papers)
- [Blog Posts and Guides](#blog-posts-and-guides)
- [Podcasts and Videos](#podcasts-and-videos)
- [Newsletters](#newsletters)
- [Communities](#communities)
- [Conferences and Events](#conferences-and-events)
- [Glossary](#glossary)

## What is GEO

Generative Engine Optimization (GEO), sometimes called Answer Engine Optimization (AEO), is the practice of improving whether a brand, source, product, or entity is mentioned, cited, and accurately represented by AI answer systems such as ChatGPT, Perplexity, Gemini, Claude, Copilot, and Google AI Overviews. It overlaps with SEO, but shifts measurement from ranked pages to cited sources, answer inclusion, entity understanding, and share of voice inside generated responses. For a longer overview, read [Generative engine optimization](https://en.wikipedia.org/wiki/Generative_engine_optimization).

## Trakkr Research and Data

These resources are published by this repository's maintainer. Each addresses a different measurement question; read the method, observation window, and limits before using a finding. The broader index below includes independent research and competing tools.

- [Citation Source Index](https://trakkr.ai/trakkr-research/citation-sources) - Public domain explorer with panel, attribution, and classification limits; useful for inspecting cited sources.
- [Do AI Crawlers Prefer Markdown?](https://trakkr.ai/trakkr-research/markdown-crawler-experiment) - Randomized format experiment measuring crawler coverage, which is a different outcome from citations or sales.
- [How AI Translates Your Questions](https://trakkr.ai/trakkr-research/query-translation) - Aggregate study of prompt-to-search rewrites; useful for understanding retrieval queries, with individual rows withheld.
- [The Half-Life of AI Citations](https://trakkr.ai/trakkr-research/citation-decay) - Citation persistence study with observation-window and peak-selection caveats; useful for planning repeated measurement.
- [The llms.txt Effect](https://trakkr.ai/trakkr-research/llmstxt-effect) - Observational adoption and citation study separating full-sample and subset results; neither establishes a causal effect.
- [Trakkr Data](https://trakkr.ai/data) - Public AI visibility benchmarks and rankings with links to underlying datasets and methods.

For downloadable brand rankings, see [AI 500](https://github.com/trakkr-aisearch/ai-500). Browse the [research library](https://trakkr.ai/trakkr-research) for further studies.

## Tools (Commercial)

A selected reference set, not an exhaustive vendor directory. Additional tools need a clear use case or inspectable evidence beyond features already represented here.

- [Trakkr](https://trakkr.ai/) - AI visibility platform; maintains the AI 500 public ranking.
- [AEO Engine](https://aeoengine.ai/) - Platform for tracking and improving brand visibility across AI answer engines.
- [AEOVisor](https://www.aeovisor.com/) - Platform for AEO audits, monitoring, and optimization workflows.
- [Ahrefs Brand Radar](https://ahrefs.com/brand-radar) - Ahrefs product for tracking brand mentions, citations, and competitors across AI search surfaces.
- [AirOps](https://www.airops.com/) - Content operations platform with workflows for AI search and SEO teams.
- [Alhena AI Visibility](https://alhena.ai/products/ai-visibility) - Ecommerce-oriented tool for measuring product and brand visibility in AI search.
- [AthenaHQ](https://athenahq.ai/) - Platform for monitoring, diagnosing, and acting on brand visibility across AI search systems.
- [Bluefish AI](https://www.bluefishai.com/) - Platform for measuring brand presence and recommendations in AI-generated answers.
- [Brandlight](https://www.brandlight.ai/) - AI visibility platform for brand monitoring, competitor comparison, and response analysis.
- [Evertune](https://www.evertune.ai/) - Platform for AI brand monitoring, prompt analysis, and GEO workflows.
- [Gauge](https://www.withgauge.com/) - AI search analytics platform for tracking brand and competitor visibility.
- [GetMint](https://getmint.ai/) - Platform for monitoring and improving how brands appear in AI search responses.
- [Goodie](https://higoodie.com/) - AI search visibility platform for answer monitoring and action planning.
- [Hall](https://usehall.com/) - AI visibility tool for tracking brand mentions, sentiment, and citations.
- [Knowatoa](https://knowatoa.com/) - AI visibility platform for prompt tracking and competitive monitoring.
- [LLMrefs](https://llmrefs.com/) - Tool for monitoring which pages and domains LLMs reference across prompts.
- [Lumar AI Visibility](https://www.lumar.io/ai-visibility-tracking-lumar/) - Lumar product for tracking AI brand visibility, citations, sentiment, and technical content gaps.
- [Meev](https://meev.ai/) - AI visibility monitoring platform for brand, competitor, and citation tracking.
- [Otterly.AI](https://otterly.ai/) - AI search monitoring tool for brand mentions and website citations across major answer engines.
- [Peec AI](https://peec.ai/) - AI search analytics platform for visibility, sentiment, position, and source tracking.
- [Profound](https://www.tryprofound.com/) - Platform for measuring and improving brand visibility in AI-generated answers.
- [Rankscale](https://rankscale.ai/) - AI visibility platform for prompt tracking, source monitoring, and competitor comparison.
- [Scrunch](https://scrunch.com/) - AI customer experience platform with monitoring, citation, agent traffic, and AI search insight features.
- [Semrush AI Visibility](https://www.semrush.com/features/) - Semrush toolkit for tracking AI visibility, prompts, citations, and related SEO metrics.
- [Similarweb AI Brand Visibility](https://aisearch.similarweb.com/ai-brand-visibility/) - Similarweb tool for checking how brands appear in AI-generated answers.
- [Writesonic GEO](https://writesonic.com/) - Content and AI search platform with GEO tracking and optimization workflows.
- [ZipTie](https://ziptie.dev/) - Platform for AI search visibility, citation tracking, and technical readiness checks.

## Tools (Open Source and Free)

- [Ansvisor](https://github.com/ansvisor/ansvisor) - Open-source answer engine visibility tracker for monitoring brand mentions across prompts.
- [BridgeToAgent llms.txt Validator](https://github.com/BridgeToAgent/llms-txt-validator) - Open-source validator for checking llms.txt files from the command line or web.
- [GeoStorm](https://github.com/geostorm-ai/geostorm) - Open-source GEO tracker for running prompts and analyzing AI answer visibility.
- [OneGlanse](https://github.com/aryamantodkar/oneglanse) - Self-hostable AI visibility tracker for ChatGPT, Gemini, Claude, Perplexity, and Google AI Overview.
- [OpenCite](https://github.com/smartaces/opencite) - Open-source project for logging and analyzing citations returned by LLMs.
- [Prerender Buddy MCP](https://github.com/kopachlager/prerenderbuddy-mcp) - Open-source MCP tools for comparing HTTP user-agent responses and inspecting crawler-facing HTML; does not execute JavaScript.
- [Prompt Clarity](https://github.com/promptclarity/promptclarity) - Open-source tool for tracking brand visibility in LLM responses with user-supplied API keys.
- [Schema Markup Validator](https://validator.schema.org/) - Free validator for checking schema.org structured data.
- [TechnicalSEO Robots.txt Tester](https://technicalseo.com/tools/robots-txt/) - Free browser tool for testing robots.txt rules against user agents.

## Free Checkers

A technical audit, a sampled AI answer, and a visibility score measure different things. Check each tool's method and access requirements before interpreting its result.

- [AEOProof AEO Checker](https://aeoproof.com/tools/ai-search-visibility-checker) - Free scan for AI-search readiness across structure, entities, schema, and trust signals.
- [AIclicks GEO Visibility Checker](https://aiclicks.io/tools/ai-visibility-checker) - Free GEO audit for checking brand and domain visibility signals.
- [Can AI Bots Read My Site?](https://mydentify.com/tools/ai-crawler-access-checker) - Free crawler-access checker separating search, user retrieval, and training; reports robots rules, directives, and user-agent probes.
- [Forzeo AI Visibility Checker](https://forzeo.com/tools/ai-visibility-checker) - Free checker for crawler access, structured data, llms.txt, and AI readability.
- [GrowRanko AI Search Visibility Checker](https://growranko.com/tools/ai-search-visibility) - Free URL checker for AI crawler access, llms.txt, schema, and content structure.
- [Loamly AI Visibility Checker](https://www.loamly.ai/check) - Free report that checks brand visibility across ChatGPT, Claude, Perplexity, and Gemini.
- [OES DIGITAL AI Bot Access Checker](https://oesalgo.com/ai-bot-access-checker-hk.html) - Free, no-signup checker testing robots.txt directives and live access for major AI search and training crawlers; no paid APIs required.
- [PromptRush AI Visibility Checker](https://www.promptrush.ai/free-ai-visibility-checker/) - Free checker for brand or domain visibility across AI answer engines.
- [Scrunch Brand Audit](https://scrunch.com/brand-audit) - Free brand audit for AI visibility metrics and competitive analysis.
- [SearchScore](https://searchscore.io/) - Free AI search, SEO, and conversion audit for a domain.
- [Semrush AI Search Visibility Checker](https://www.semrush.com/free-tools/ai-search-visibility-checker/) - Free checker for brand visibility across ChatGPT, Gemini, and Google AI surfaces.
- [SiteTest AI Visibility Checker](https://sitetest.ai/) - Free page audit for AI citation readiness, structured data, and crawler access.

## Datasets and Benchmarks

- [AI 500](https://github.com/trakkr-aisearch/ai-500) - Public monthly dataset of the top 500 brands in Trakkr global AI visibility rankings. Latest JSON: [raw snapshot](https://raw.githubusercontent.com/trakkr-aisearch/ai-500/main/latest.json).
- [ALCE](https://github.com/princeton-nlp/ALCE) - Benchmark and evaluation toolkit for LLM text generation with citations.
- [ASQA](https://github.com/google-research/language/tree/master/language/asqa) - Ambiguous question answering dataset used in attributed and citation-aware answer generation research.
- [AttributionBench](https://github.com/OSU-NLP-Group/AttributionBench) - Benchmark for evaluating automatic attribution methods in generative search.
- [BEIR](https://github.com/beir-cellar/beir) - Heterogeneous information retrieval benchmark used for retrieval and ranking evaluation.
- [HAGRID](https://github.com/project-miracl/hagrid) - Dataset for generative information seeking with source attribution.
- [HotpotQA](https://hotpotqa.github.io/) - Multi-hop question answering benchmark for retrieval and reasoning evaluation.
- [KILT](https://github.com/facebookresearch/KILT) - Knowledge-intensive language task benchmark for retrieval-grounded NLP systems.
- [MIRACL](https://project-miracl.github.io/) - Multilingual information retrieval benchmark that underpins HAGRID.
- [MS MARCO](https://microsoft.github.io/msmarco/) - Large-scale Microsoft dataset for passage ranking and question answering.
- [Natural Questions](https://ai.google.com/research/NaturalQuestions) - Google dataset of real search queries and answers used in retrieval and QA research.
- [QAMPARI](https://samsam3232.github.io/qampari/) - Open-domain QA benchmark for list answers and citation-aware generation.
- [RAGTruth](https://github.com/ParticleMedia/RAGTruth) - Hallucination corpus for evaluating retrieval-augmented generation responses.
- [TREC Deep Learning Track](https://microsoft.github.io/msmarco/TREC-Deep-Learning) - Shared task benchmark for passage and document ranking.
- [TruthfulQA](https://github.com/sylinrl/TruthfulQA) - Benchmark for measuring whether language models produce truthful answers.

## llms.txt

A proposed format for making selected content available to LLM tools. A valid file does not establish that a search provider uses it or that it changes citations. See [the observational evidence and its limits](https://trakkr.ai/trakkr-research/llmstxt-effect).

- [Answer.AI llms.txt Spec](https://github.com/AnswerDotAI/llms-txt) - Reference proposal for placing curated Markdown guidance for LLMs at `/llms.txt`.
- [Anthropic llms-full.txt](https://platform.claude.com/llms-full.txt) - Full llms.txt example for Claude platform documentation.
- [Anthropic llms.txt](https://platform.claude.com/llms.txt) - Short llms.txt example for Claude platform documentation.
- [Cloudflare Docs llms.txt](https://developers.cloudflare.com/llms.txt) - Example llms.txt file from Cloudflare developer documentation.
- [Firecrawl Docs llms.txt](https://docs.firecrawl.dev/llms.txt) - Example llms.txt file from Firecrawl developer documentation.
- [llms.txt Directory](https://llmstxt.org/) - Directory and reference site for websites publishing llms.txt files.
- [llms.txt Generator and Validator](https://llms-txt.io/) - Web tool for generating and validating llms.txt files.
- [llmstxtvalidator.dev](https://llmstxtvalidator.dev/) - Free online validator for llms.txt and related AI-readable files.
- [Mintlify Docs llms.txt](https://www.mintlify.com/docs/llms.txt) - Example llms.txt file from Mintlify documentation.
- [Next.js Docs llms.txt](https://nextjs.org/docs/llms.txt) - Example llms.txt file from Next.js documentation.
- [OES DIGITAL Bilingual HK llms.txt Generator](https://oesalgo.com/llms-txt-generator-hk.html) - Free, no-signup browser generator for bilingual Traditional Chinese and English llms.txt files.
- [Stripe Docs llms.txt](https://docs.stripe.com/llms.txt) - Example llms.txt file from Stripe developer documentation.
- [Vercel Docs llms.txt](https://vercel.com/llms.txt) - Example llms.txt file from Vercel documentation.

## Schema and Structured Data for AI

- [Anthropic Crawler Controls](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Anthropic support page for ClaudeBot crawling and robots.txt blocking.
- [Article Schema](https://schema.org/Article) - Schema.org vocabulary for articles and editorial pages.
- [Breadcrumb Schema](https://schema.org/BreadcrumbList) - Schema.org vocabulary for breadcrumb navigation.
- [Google Common Crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) - Google documentation for Googlebot, Google-Extended, and related crawlers.
- [Google Generative AI Search Optimization](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) - Google Search Central guidance for generative AI features in Google Search.
- [Google Rich Results Test](https://search.google.com/test/rich-results) - Google tool for testing structured data eligibility for rich results.
- [Google Structured Data Intro](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Google documentation on structured data for Search.
- [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) - W3C recommendation for JSON-LD linked data serialization.
- [Microsoft Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) - Microsoft guidelines for Bing search, AI-generated experiences, and webmaster controls.
- [Open Graph Protocol](https://ogp.me/) - Metadata protocol often used alongside structured data for page summaries.
- [OpenAI Crawlers and User Agents](https://developers.openai.com/api/docs/bots) - OpenAI documentation for GPTBot, OAI-SearchBot, ChatGPT-User, and related crawlers.
- [Organization Schema](https://schema.org/Organization) - Schema.org vocabulary for organizations and brands.
- [Perplexity Crawling and Robots](https://www.perplexity.ai/help-center/en/articles/10354969-how-does-perplexity-follow-robots-txt) - Perplexity help page about robots.txt behavior.
- [Product Schema](https://schema.org/Product) - Schema.org vocabulary for product pages and offers.
- [Robots Exclusion Protocol](https://datatracker.ietf.org/doc/html/rfc9309) - IETF specification for robots.txt.
- [schema.org](https://schema.org/) - Shared vocabulary for structured data on the web.

## Research Papers

- [AgenticGEO: A Self-Evolving Agentic System for Generative Engine Optimization](https://arxiv.org/abs/2603.20213) - Jiaqi Yuan, Jialu Wang, Zihan Wang, Qingyun Sun, Ruijie Wang, Jianxin Li, 2026.
- [AttributionBench: How Hard is Automatic Attribution Evaluation?](https://arxiv.org/abs/2402.15089) - Yifei Li, Xiang Yue, Zeyi Liao, Huan Sun, 2024.
- [Don't Measure Once: Measuring Visibility in AI Search (GEO)](https://arxiv.org/abs/2604.07585) - Julius Schulte, Malte Bleeker, Philipp Kaufmann, 2026.
- [Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Tianyu Gao, Howard Yen, Jiatong Yu, Danqi Chen, 2023.
- [From Citation Selection to Citation Absorption: A Measurement Framework for Generative Engine Optimization Across AI Search Platforms](https://arxiv.org/abs/2604.25707) - Zhang Kai, He Xinyue, Yao Jingang, 2026.
- [From Experience to Skill: Multi-Agent Generative Engine Optimization via Reusable Strategy Learning](https://arxiv.org/abs/2604.19516) - Beining Wu, Fuyou Mao, Jiong Lin, Cheng Yang, Jiaxuan Lu, Yifu Guo, Siyu Zhang, Yifan Wu, Ying Huang, Fu Li, 2026.
- [Generative Engine Optimization: A VLM and Agent Framework for Pinterest Acquisition Growth](https://arxiv.org/abs/2602.02961) - Faye Zhang, Qianyu Cheng, Jasmine Wan, Vishwakarma Singh, Jinfeng Rao, Kofi Boakye, 2026.
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) - Mahe Chen, Xiaoxuan Wang, Kaiwen Chen, Nick Koudas, 2025.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan, Ameet Deshpande, 2023.
- [HAGRID: A Human-LLM Collaborative Dataset for Generative Information-Seeking with Attribution](https://arxiv.org/abs/2307.16883) - Ehsan Kamalloo, Aref Jafari, Xinyu Zhang, Nandan Thakur, Jimmy Lin, 2023.
- [How Generative AI Disrupts Search: An Empirical Study of Google Search, Gemini, and AI Overviews](https://arxiv.org/abs/2604.27790) - Riley Grossman, Songjiang Liu, Michael K. Chen, Mike Smith, Cristian Borcea, Yi Chen, 2026.
- [Quantifying Uncertainty in AI Visibility: A Statistical Framework for Generative Search Measurement](https://arxiv.org/abs/2603.08924) - Ronald Sielinski, 2026.
- [RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models](https://arxiv.org/abs/2401.00396) - Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, Kashun Shum, Randy Zhong, Juntong Song, Tong Zhang, 2024.
- [Role-Augmented Intent-Driven Generative Search Engine Optimization](https://arxiv.org/abs/2508.11158) - Xiaolu Chen, Haojie Wu, Jie Bao, Zhen Chen, Yong Liao, Hu Huang, 2025.
- [SAGEO Arena: A Realistic Environment for Evaluating Search-Augmented Generative Engine Optimization](https://arxiv.org/abs/2602.12187) - Sunghwan Kim, Wooseok Jeong, Serin Kim, Sangam Lee, Dongha Lee, 2026.
- [Search Engines Post-ChatGPT: How Generative Artificial Intelligence Could Make Search Less Reliable](https://arxiv.org/abs/2402.11707) - Shahan Ali Memon, Jevin D. West, 2024.
- [The Discovery Gap: How Product Hunt Startups Vanish in LLM Organic Discovery Queries](https://arxiv.org/abs/2601.00912) - Amit Prakash Sharma, 2026.
- [Think Before Writing: Feature-Level Multi-Objective Optimization for Generative Citation Visibility](https://arxiv.org/abs/2604.19113) - Zikang Liu, Peilan Xu, 2026.
- [What Gets Cited: Competitive GEO in AI Answer Engines](https://arxiv.org/abs/2605.25517) - Rahul Vishwakarma, Shushant Kumar, Ratnesh Jamidar, 2026.

## Blog Posts and Guides

- [AI Bot Traffic Questions, Answered](https://scrunch.com/blog/ai-bot-traffic-questions-answered) - Scrunch guide to identifying and interpreting AI bot traffic.
- [AI Search Guide](https://scrunch.com/guides/ai-search-guide) - Scrunch guide to AEO and GEO concepts, monitoring, insights, and actions.
- [AI Search Monitoring Questions, Answered](https://scrunch.com/blog/ai-search-monitoring-questions-answered) - Scrunch guide to prompt tracking, competitive benchmarking, and monitoring workflows.
- [AI Search Visibility for PR](https://www.shadow.inc/resources/ai-search-visibility-pr) - Shadow guide to brand visibility, PR, and source strategy for AI answer systems.
- [AI Visibility](https://www.semrush.com/blog/ai-visibility/) - Semrush guide to AI visibility metrics and measurement workflows.
- [AI Visibility in 2026](https://dupple.com/learn/ai-search-visibility-chatgpt-perplexity) - Dupple guide to AI search visibility, source selection, and measurement.
- [Bing Adds GEO to Official Guidelines](https://www.searchenginejournal.com/bing-adds-geo-to-official-guidelines-expands-ai-abuse-definitions/568442/) - Search Engine Journal report on Bing webmaster guidance for AI-generated experiences.
- [Brand Visibility in AI Search](https://www.digitalapplied.com/blog/brand-visibility-ai-search-branded-queries-seo-moat-2026) - Digital Applied guide to branded queries and AI search visibility.
- [Generative Engine Optimization](https://ahrefs.com/blog/geo-generative-engine-optimization/) - Ahrefs guide to GEO strategy, metrics, and AI search growth.
- [Generative Engine Optimization (GEO): How to Win in AI Search](https://backlinko.com/generative-engine-optimization-geo) - Backlinko guide to content, citations, and brand signals for AI search.
- [Generative Engine Optimization (GEO): How to Win AI Mentions](https://searchengineland.com/guide/what-is-geo) - Search Engine Land guide to GEO strategy, structure, metrics, and visibility.
- [Generative Engine Optimization: What We Know So Far](https://blog.hubspot.com/marketing/generative-engine-optimization) - HubSpot overview of GEO concepts and content strategy.
- [Good GEO is Good SEO](https://searchengineland.com/guide/good-geo-is-good-seo) - Search Engine Land article on the relationship between SEO foundations and GEO visibility.
- [Google Publishes Guide to Optimizing for Generative AI Search](https://www.semrush.com/blog/google-publishes-generative-ai-search-guide/) - Semrush summary of Google's generative AI search guidance.
- [Google's New AI Search Guide Calls AEO and GEO "Still SEO"](https://www.searchenginejournal.com/googles-new-ai-search-guide-calls-aeo-and-geo-still-seo/575026/) - Search Engine Journal report on Google's AI search guidance.
- [How Customers Are Using AI Search](https://www.bain.com/insights/how-customers-are-using-ai-search/) - Bain research on consumer and B2B use of AI search.
- [How to Measure AI Search Visibility and Revenue](https://peec.ai/blog/how-to-measure-ai-search-visibility-and-revenue-the-kpis-that-actually-matter) - Peec AI guide to AI search KPIs and revenue measurement.
- [How to Track Your Brand Visibility in AI Search With Profound](https://www.tryprofound.com/blog/how-to-track-your-visibility-in-ai-search) - Profound guide to prompt selection, baselines, and AI visibility metrics.
- [How to Win in Generative Engine Optimization](https://www.searchenginejournal.com/win-generative-engine-optimization-peecai-spa/550612/) - Search Engine Journal article by Peec AI on setting up GEO campaigns.
- [llms.txt and .md Files](https://peec.ai/blog/llms-txt-md-files-important-ai-visibility-helper-or-hoax) - Peec AI article on llms.txt, Markdown files, and AI visibility claims.
- [Mastering Generative Engine Optimization in 2026](https://searchengineland.com/mastering-generative-engine-optimization-in-2026-full-guide-469142) - Search Engine Land guide to building and measuring a GEO strategy.
- [Microsoft's Guide to Winning in AEO and GEO](https://www.searchenginejournal.com/a-breakdown-of-microsofts-guide-to-aeo-geo/565651/) - Search Engine Journal breakdown of Microsoft's AI search guidance.
- [Patterns We See in ChatGPT Query Fanouts](https://peec.ai/blog/patterns-we-see-in-chatgpt-query-fanouts) - Peec AI analysis of how ChatGPT expands prompts into searches.
- [Search Is Changing](https://www.bain.com/insights/goodbye-clicks-hello-ai-zero-click-search-redefines-marketing/) - Bain article on zero-click AI search and marketing strategy.
- [Self-Promotional Listicles Analysis](https://peec.ai/blog/self-promotional-listicles-analysis-from-232k-citations) - Peec AI analysis of self-promotional listicles across AI citations.
- [The Competition for Brand Visibility Has Moved to AI Search](https://martech.org/the-competition-for-brand-visibility-has-moved-to-ai-search/) - MarTech article on AI search visibility metrics and planning.
- [The State of AI Search 2026](https://www.muratulusoy.de/en/research/state-of-ai-search-2026.html) - Independent report on brand visibility across six generative systems.
- [What Is AI Visibility?](https://www.similarweb.com/blog/marketing/geo/what-is-ai-visibility/) - Similarweb guide to AI visibility dimensions, measurement, and citation quality.
- [What Does a Good Citation Rate Look Like?](https://peec.ai/blog/citation-rate-benckmarks-from-over-1-million-citations) - Peec AI benchmark analysis of citation rates across AI search responses.
- [Your AI Search Citation Questions, Answered](https://scrunch.com/blog/ai-search-citation-questions-answered) - Scrunch guide to AI search citation tracking and citation strategy.

## Podcasts and Videos

- [AI + a16z](https://a16z.com/podcasts/ai-a16z/) - Podcast feed covering AI companies, search, agents, infrastructure, and market shifts.
- [Answer Engine Optimization: The AI Search Podcast](https://podcasts.apple.com/us/podcast/answer-engine-optimization-aeo-the-ai-search-podcast/id1884409947) - Podcast focused on AEO, GEO, AI search changes, and brand visibility tactics.
- [From SEO to GEO: The New AI Search Playbook](https://aeoengine.ai/podcast/from-seo-to-geo-the-new-ai-search-playbook) - AEO Engine podcast episode about AI search visibility strategy.
- [Generative Engine Optimization and AI Search Visibility](https://thedeeepdive.com/podcast/generative-engine-optimization-geo-and-ai-search-visibility/) - Podcast episode introducing GEO and AI search visibility concepts.
- [Generative Engine Optimization: Dominate AI Search](https://www.colaberry.ai/resources/podcasts/generative-engine-optimization-dominate-ai-search-12th-nov-2025) - Colaberry AI podcast episode about GEO and AI search.
- [Google Search Central YouTube](https://www.youtube.com/@GoogleSearchCentral) - Official Google Search Central channel with videos on Search, AI features, crawling, and structured data.
- [How to Rank in AI](https://www.iheart.com/podcast/1333-how-to-rank-in-ai-sqseo-p-313630996/) - Podcast about AI SEO, GEO, and answer engine visibility.
- [Lumar: AI Search, E-E-A-T, and Structured Data](https://www.lumar.io/blog/podcast/podcast-ai-search-eeat-structured-data-with-dan-taylor-head-of-technical-seo/) - Podcast episode on structured data and AI search.
- [Search Engine Journal Show](https://podcasts.apple.com/us/podcast/search-engine-journal-show/id922993934) - Search marketing podcast that covers SEO, AI search, paid media, and content topics.
- [SERP's Up](https://www.wix.com/seo/learn/podcast) - Wix SEO podcast covering search, AI, SERPs, and technical SEO.
- [The Race for AI: Search, National Infrastructure, and On-Device AI](https://a16z.com/podcast/the-race-for-ai-search-national-infrastructure-on-device-ai/) - a16z podcast episode on AI search and related infrastructure.
- [Whiteboard Friday](https://moz.com/blog/category/whiteboard-friday) - Moz video series with recurring episodes on SEO, AI search, and content strategy.

## Newsletters

- [Ahrefs Digest](https://ahrefs.com/newsletter) - Newsletter from Ahrefs covering SEO, AI search, content, and analytics research.
- [Growth Memo](https://www.growth-memo.com/) - Kevin Indig's newsletter on organic growth, search, and AI-mediated discovery.
- [Marketing Brew](https://www.marketingbrew.com/subscribe) - Newsletter covering marketing strategy, media, search, and AI trends.
- [Search Engine Land Newsletter](https://searchengineland.com/newsletter) - Newsletter covering search marketing, SEO, paid search, and AI search updates.
- [Search Engine Roundtable](https://www.seroundtable.com/) - Daily search news site with coverage of Google, Bing, and AI search changes.
- [SEOFOMO](https://seofomo.co/) - Newsletter for SEO news, resources, jobs, and events.
- [The Batch](https://www.deeplearning.ai/the-batch/) - AI newsletter from DeepLearning.AI covering model, search, and agent developments.
- [The Keyword](https://blog.google/) - Google blog covering Search, AI Overviews, Gemini, and product updates.
- [TL;DR Marketing](https://tldrmarketing.com/) - Search and digital marketing newsletter with SEO, content, and platform updates.

## Communities

- [/r/SEO](https://www.reddit.com/r/SEO/) - Reddit community for SEO strategy, technical SEO, content, and AI search discussions.
- [/r/bigseo](https://www.reddit.com/r/bigseo/) - Reddit community for experienced SEO practitioners and search industry news.
- [/r/content_marketing](https://www.reddit.com/r/content_marketing/) - Reddit community for content marketing, distribution, and measurement.
- [/r/GEO_optimization](https://www.reddit.com/r/GEO_optimization/) - Reddit community focused on GEO and AI search optimization.
- [/r/marketing](https://www.reddit.com/r/marketing/) - Reddit community for marketing strategy, analytics, and channel shifts.
- [/r/SaaS](https://www.reddit.com/r/SaaS/) - Reddit community where founders discuss AI visibility, discovery, and go-to-market tactics.
- [/r/TechSEO](https://www.reddit.com/r/TechSEO/) - Reddit community for technical SEO, crawling, rendering, and structured data.
- [Indie Hackers](https://www.indiehackers.com/) - Founder community where AI search, product discovery, and distribution tactics are discussed.
- [Online Geniuses](https://onlinegeniuses.com/) - Digital marketing Slack community with SEO, content, and analytics channels.
- [Product Marketing Alliance](https://www.productmarketingalliance.com/join-slack/) - Product marketing community with positioning, category, and go-to-market discussions.
- [Traffic Think Tank](https://trafficthinktank.com/) - SEO community with training, Slack discussion, and practitioner resources.
- [Women in Tech SEO](https://www.womenintechseo.com/) - Community for technical SEO practitioners with events, resources, and peer discussion.

## Conferences and Events

- [Ahrefs Evolve](https://ahrefsevolve.com/) - Ahrefs conference for SEO, content, analytics, and search visibility practitioners.
- [brightonSEO](https://brightonseo.com/) - Search marketing conference with sessions on SEO, content, technical search, and AI search.
- [Chiang Mai SEO Conference](https://chiangmaiseoconference.com/) - SEO conference focused on search strategy, affiliate SEO, and digital growth.
- [Content Marketing World](https://www.contentmarketingworld.com/) - Content marketing conference covering editorial strategy, distribution, measurement, and AI.
- [Digital Marketing World Forum](https://www.digitalmarketing-conference.com/) - Digital marketing event series covering SEO, content, data, and AI topics.
- [INBOUND](https://www.inbound.com/) - HubSpot event covering marketing, sales, customer growth, AI, and content.
- [MozCon](https://moz.com/mozcon) - Search marketing conference covering SEO, analytics, content, and emerging search behavior.
- [Pubcon](https://www.pubcon.com/) - Search and digital marketing conference with SEO, PPC, social, and AI sessions.
- [Search Central Live](https://developers.google.com/search/events/search-central-live) - Google event series for Search documentation, crawling, indexing, and site visibility.
- [Search Marketing Expo](https://searchengineland.com/smx) - SMX event series for SEO, paid search, analytics, and AI search topics.
- [SEO Week](https://www.seoweek.com/) - iPullRank event focused on search, technical SEO, content, and AI-era visibility.
- [State of Search](https://www.stateofsearch.org/) - Search marketing conference for SEO, PPC, local search, analytics, and content.

## Glossary

**AEO** - Answer Engine Optimization; improving whether a source is selected or cited by answer-oriented search systems.

**AI Overviews** - Google's AI-generated summaries that appear for some Search queries and cite supporting sources.

**Answer engine** - A search or assistant interface that generates a direct answer instead of only returning ranked links.

**Brand visibility** - The rate and context in which a brand appears across relevant generated answers.

**Citation share** - The share of cited URLs or domains in an answer set that belong to a brand or source.

**Entity consistency** - Consistent use of names, descriptions, facts, and relationships across owned and third-party sources.

**Fan-out** - A retrieval pattern where an AI system expands one user prompt into multiple subqueries or searches.

**GEO** - Generative Engine Optimization; improving visibility, citations, and accurate representation in generative answer systems.

**Grounding** - Connecting a generated answer to retrieved evidence, structured data, tools, or external sources.

**Hallucination** - A generated claim that is unsupported, incorrect, or not grounded in the cited evidence.

**llms.txt** - A proposed Markdown file at `/llms.txt` that gives LLMs a curated map of important site resources.

**Mention** - A direct reference to a brand, product, person, or source inside an AI-generated response.

**Prompt** - The natural-language query or instruction sent to an AI system.

**Query intent** - The underlying need behind a prompt, such as research, comparison, transaction, or support.

**RAG** - Retrieval-Augmented Generation; generating answers with information retrieved from external sources.

**Robots.txt** - A site-level file used to communicate crawler permissions and disallow rules.

**Schema.org** - Shared vocabulary for structured data that helps systems understand entities and page content.

**Share of voice (SoV)** - A brand's share of mentions or visibility compared with competitors for a prompt set.

**Source attribution** - Linking answer claims to the sources that support them.

**Structured data** - Machine-readable metadata, often JSON-LD, that describes page entities, products, articles, and organizations.

**Zero-click search** - A search interaction where the user gets enough information from the result or answer without clicking through.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

Released under [CC0 1.0 Universal](LICENSE). Maintained by Trakkr. AI 500 context is available at [Trakkr rankings](https://trakkr.ai/data/rankings).
