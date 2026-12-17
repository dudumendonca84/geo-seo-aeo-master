# Benchmarks: May 2026

Public studies with hard numbers and verifiable sources. Each entry: source / URL / date / sample / finding / caveat. Vendor-published data is flagged. **No fabricated statistics.** Where a number is widely circulated but the original methodology is missing, it is flagged in §11 ("stats not to cite").

---

## 1. Pew Research: click behaviour with AI Overviews

- **URL.** https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/
- **Date.** 22 July 2025.
- **Sample.** Browsing data from 900 US adults; 68,879 Google searches in March 2025.
- **Findings.**
  - Click rate on a traditional result = **8%** when an AI summary present vs **15%** without (~47% relative drop).
  - Click rate on a source **inside** the AI Overview = **1%**.
  - **58%** of users encountered at least one AIO-triggering query in March 2025.
  - 26% ended their session after seeing an AI summary vs 16% without.
- **Caveat.** US-only, single-month panel, browsing telemetry (not server-side). Google publicly disputed the methodology ([PPC.land coverage](https://ppc.land/google-disputes-pew-study-showing-ai-overviews-reduce-clicks-by-half/)).

## 2. Ahrefs: AI Overviews CTR impact

- **URL.** https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/
- **Date.** Updated Feb 2026 (original March 2025 at [ahrefs.com/blog/ai-overviews-reduce-clicks](https://ahrefs.com/blog/ai-overviews-reduce-clicks/)).
- **Sample.** 300,000 keywords (150k with AIO, 150k informational without); GSC aggregated CTR.
- **Finding.** Top-ranking page CTR is **58% lower** when an AIO is present (Feb 2026 update). The earlier March 2025 version reported **34.5%**: the methodology is similar; the gap reflects deeper AIO penetration.
- **Caveat.** GSC's May 2025 – April 2026 impression over-reporting affects the denominator. Ahrefs has not republished post-correction.

## 3. Ahrefs: brand mention vs backlink correlation

- **URL.** https://ahrefs.com/blog/llm-citations/
- **Date.** 2025.
- **Sample.** ~75,000 brands.
- **Finding.** Brand mentions correlate with AI Overview presence ~**3:1** over backlinks. Branded anchor text: **r = 0.527**. Branded search volume: **r = 0.334**. Both above domain rating.
- **Caveat.** Correlational. Ahrefs' products benefit commercially from "branded signal matters" narrative: read as directional.

## 4. Ahrefs: schema null result (May 2026)

- **URL.** https://ahrefs.com/blog/schema-ai-citations/
- **Date.** Published May 2026.
- **Sample.** 1,885 pages with newly-added schema vs 4,000 controls. Aug 2025 – Mar 2026.
- **Finding.** No meaningful citation uplift; **AI Overviews showed a small but statistically significant 4.6% decline** for schema-added pages.
- **Caveat.** Test pages were already heavily cited. Schema may still matter for cold-start pages and for Bing/Copilot (per Microsoft's own statements). Do not over-generalise to "schema doesn't work": see `frameworks.md` §3 for the nuance.

## 5. BrightEdge: AI Overview presence by vertical

- **URL.** https://www.brightedge.com/resources/weekly-ai-search-insights/ai-overviews-one-year-presence-size-citing (see also [ALM Corp coverage](https://almcorp.com/blog/google-ai-overviews-surge-9-industries/)).
- **Date.** Tracking mid-2025 to early 2026.
- **Sample.** BrightEdge Generative Parser proprietary tracking across "millions of queries" (exact n not disclosed).
- **Findings.**
  - AIO presence grew from ~30% to ~50% of queries over 12 months (+58% YoY).
  - Education: 18% → 83%.
  - **B2B Tech: 36% → 82%.**
  - Restaurants: 10% → 78%.
  - Healthcare: 72% → 88%.
- **Caveat.** BrightEdge query universe biased toward client industries; "presence" is binary, not weighted by query volume. Vendor data.

## 6. BrightEdge: citation source composition

- **URL.** https://www.brightedge.com/resources/weekly-ai-search-insights/rank-overlap-after-16-months-of-aio
- **Date.** Late 2025.
- **Finding.** **54%** of AI Overview citations come from URLs ranking in organic top-10 for the same query.
- **Caveat.** Vendor data, methodology summary only. Specific keyword set not published.
- **Use.** The single most important number in this file for client conversations. Classic SEO still feeds AIO. GEO is an *extension* of SEO, not a substitute.

## 7. Semrush: ChatGPT clickstream traffic

- **URL.** https://www.semrush.com/blog/chatgpt-search-insights/ (release: https://www.semrush.com/news/379285-new-semrush-study-reveals-chatgpt-search-trends-insights-from-80-million-clickstream-records/)
- **Date.** Updated Feb 2026 (covering Oct 2024 – Feb 2026).
- **Sample.** ~1 billion lines of US clickstream from a ~200M-user panel; 80M clickstream records in the original release.
- **Findings.**
  - ChatGPT referral traffic **+206% YoY** (Jan 2025 → Jan 2026).
  - **>30%** of ChatGPT referral traffic goes to just 10 domains.
  - **21.6%** of ChatGPT referral traffic goes to google.com.
  - ChatGPT enables web search on **34.5%** of queries (Feb 2026) vs 46% in late 2024.
- **Caveat.** US-only panel, clickstream under-counts mobile and signed-out users.

## 8. Similarweb: AI referral volumes (top 1000 sites)

- **URL.** https://techcrunch.com/2025/07/25/ai-referrals-to-top-websites-were-up-357-year-over-year-in-june-reaching-1-13b/ - Similarweb industry data
- **Date.** June 2025 data, published July 2025.
- **Finding.** AI platforms generated **1.13 billion** referral visits to the top 1,000 websites in June 2025, **+357% YoY**.
- **Context.** Google search referred ~191 billion in the same period: AI ≈ **0.6% of Google's volume**.
- **Caveat.** "Top 1,000 sites" is a long-tail blind spot. Volumes extrapolated from Similarweb's panel.

## 9. Similarweb: AI chatbot market share

- **URL.** https://www.similarweb.com/ (snapshot data, secondary coverage [Vertu](https://vertu.com/lifestyle/ai-chatbot-market-share-2026-chatgpt-drops-to-68-as-google-gemini-surges-to-18-2)).
- **Date.** 16 January 2026 snapshot.
- **Findings.**
  - ChatGPT global traffic share **64.6%**, down from **86.6%** a year earlier.
  - Gemini **22%**, up from 5.3%.
- **Caveat.** Traffic share ≠ active-user share. In-app usage not captured.

## 10. NetElixir: generative AI ecommerce traffic

- **URL.** https://www.netelixir.com/post/beyond-the-hype-the-real-roi-of-generative-ai-in-the-future-of-search ([Digital Commerce 360 coverage](https://www.digitalcommerce360.com/2026/01/13/generative-ai-online-holiday-shopping-traffic-2025/))
- **Date.** Holiday 2025 data, published Jan 2026.
- **Sample.** NetElixir's mid-market retail client portfolio (exact n not publicly disclosed).
- **Findings.**
  - AI-platform sessions **+796% YoY** (2024 → 2025).
  - AI-platform conversions **+6,432% YoY**.
  - AI-referred visitors convert ~**1.2× higher** than organic search.
  - Nov-Dec 2025 AI referrals **+693% YoY**.
- **Caveat.** Vendor data from a small client base; off a very low 2024 baseline, so percentages are dramatic but absolute volumes remain small relative to organic.

## 11. Aggarwal et al.: Princeton GEO paper (academic foundation)

- **URL.** https://arxiv.org/abs/2311.09735 - KDD 2024: https://dl.acm.org/doi/10.1145/3637528.3671900
- **Date.** First posted Nov 2023; KDD 2024; v3 revisions through 2024.
- **Sample.** GEO-bench, 10,000 queries across 8 domains.
- **Findings.** Best methods (Statistics Addition, Quotation Addition, Cite Sources) lifted **Position-Adjusted Word Count** by up to **40.6%** and **Subjective Impression** by **~28%** over baseline. Keyword Stuffing was neutral-to-negative.
- **Caveat.** Tested against late-2023 generative engine setup (including Bing Chat). The absolute lifts likely no longer reproduce on current systems; relative ordering of techniques is more durable.

See `frameworks.md` §6 for the full 9-method ranking and follow-up papers.

## 12. Pew Research: ChatGPT adoption

- **URL.** https://www.pewresearch.org/short-reads/2025/06/25/34-of-us-adults-have-used-chatgpt-about-double-the-share-in-2023/
- **Date.** 25 June 2025.
- **Findings.**
  - **34%** of US adults have ever used ChatGPT (≈2× the 2023 figure).
  - **58%** of US adults under 30.
  - Work use among employed adults: **28%** (up 20 points).
- **Caveat.** US-only; "ever used" is a low bar.

## 13. Seer Interactive: AIO CTR recovery study

- **URL.** https://searchengineland.com/google-ai-overviews-ctr-recovery-study-475566 (original: [Seer Interactive](https://www.seerinteractive.com/insights/how-ai-overviews-are-impacting-ctr-5-initial-takeaways))
- **Date.** Jan 2025 – Feb 2026.
- **Sample.** 53 brands, 5.47M queries, 2.43B impressions.
- **Findings.**
  - Brand-cited AIO CTR: 2.52% (Sep 2025) → 1.21% (Oct) → 1.3% (Dec) → 2.4% (Feb 2026 recovery).
  - Brands cited in AIO earned **~35% more organic clicks** and **~91% more paid clicks** vs uncited.
  - Being cited inside AIO: **+120% clicks per impression** vs same SERP uncited.
- **Caveat.** Seer is an agency selling related services. This is the strongest publicly available longitudinal dataset on AIO CTR effects but not third-party-audited.

## 14. Profound: citation patterns (680M citations)

- **URL.** https://www.tryprofound.com/blog/ai-platform-citation-patterns
- **Date.** Covers Aug 2024 – Oct 2025.
- **Sample.** 680 million LLM citations across ChatGPT, Perplexity, Google AI Overviews, Copilot, Gemini, Claude.
- **Findings.**
  - ChatGPT: ~7.9 citations/answer.
  - Perplexity: ~21.9 citations/answer.
  - Wikipedia ~47.9% of top citations on ChatGPT.
  - Reddit ~46.7% of top citations on Perplexity; ~14% YouTube.
  - **Only ~11% of cited domains appear in both ChatGPT and Perplexity**: cross-engine portability is poor.
  - Pages mentioning 15+ recognised entities are cited ~**4.8×** more often.
- **Caveat.** Vendor data. Profound benefits commercially from "AI visibility is measurable and complex" narrative.

## 15. Bing Webmaster Tools: AI Performance dashboard

- **URL.** https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- **Date launched.** 9 February 2026 (public preview).
- **What it exposes.**
  - Citation counts across Copilot and Bing AI summaries.
  - Cited-pages breakdown.
  - Grounding queries (Bing's reformulated query before retrieval).
  - Data back to ~Nov 2025.
- **Critical gap.** Shows citations, not clicks. Cannot directly measure traffic outcome from Copilot citations.
- **Value.** **Only first-party AI citation telemetry from a major engine, anywhere, as of May 2026.** Enable on every client account.

## 16. Newer GEO arXiv papers (2025-2026)

| Paper | Finding |
|---|---|
| [arXiv 2509.08919](https://arxiv.org/abs/2509.08919) - Chen, Wang et al., "Generative Engine Optimization: How to Dominate AI Search" (Sept 2025) | Systematic bias **toward earned media over brand-owned sources** in AI Search systems. |
| [arXiv 2604.25707](https://arxiv.org/html/2604.25707v2) - "From Citation Selection to Citation Absorption" | High-influence pages contain dense, structured "evidence containers" reusable across multiple answer segments. Distinguishes *being cited* from *being absorbed into the generated text*. |
| [arXiv 2510.11560](https://arxiv.org/html/2510.11560v1) - "Characterizing Web Search in The Age of Generative AI" | Organic Google results stable (~10 links/query); generative rankings fluctuate significantly across model and index updates. |
| [arXiv 2507.05301](https://arxiv.org/html/2507.05301v1) - "News Source Citing Patterns in AI Search Systems" | Comparative citation behavior across ChatGPT, Copilot, Perplexity, Google AI for news sources. |
| [arXiv 2602.06718](https://arxiv.org/abs/2602.06718) - "GhostCite" | Quantifies citation hallucination rates across 13 SOTA LLMs. |
| [arXiv 2607.14035](https://arxiv.org/html/2607.14035v1) - "Optimizing Visibility in Generative Engines: A Critical Survey of GEO (2023–2026)" (Jul 2026) | Reviews 45 studies; frames GEO as a multi-stage, partially-observable pipeline (activation, crawl/index, retrieval, rerank, citation, prominence, factual absorption, fidelity, user behaviour) rather than a single ranking task: the foundational GEO paper's gains are conditional on the source already being present in a fixed context, not universal. |

---

## B2B SaaS GEO: honest inventory of case studies

Public, controlled case studies are **scarce**. What exists is mostly vendor-published.

- **HubSpot.** Semrush's AI Visibility Index places HubSpot third in Business & Professional Services at **15.4% SoV**, behind Google (23.2%) and Zoho (16.7%) ([MarTech](https://martech.org/b2b-saas-leader-hubspot-wins-ai-visibility/)). Methodology disclosed; HubSpot did not commission. Observational, not a controlled intervention study.

- **Grow and Convert: survey software client.** Documents a "Topic-Based GEO" approach reaching "100+ high-buying-intent topics" surfaced in AI search ([source](https://www.growandconvert.com/ai/b2b-saas-ai-visibility-case-study/)). **No before/after metrics**, no third-party verification. Vendor self-publishing: conflict of interest.

- **Seer Interactive (above, §13).** The strongest publicly available dataset on AIO CTR effects. Seer is an agency selling related services.

### Conclusion to give clients

As of May 2026 there is **no canonical, third-party-audited B2B SaaS GEO case study with before/after metrics on revenue or pipeline**. State this plainly. Anyone presenting "guaranteed +X% pipeline from GEO" is selling marketing fiction, not evidence.

---

## 17. Portugal / PT-PT: documented evidence gap

There is no publicly available study with hard numbers for:
- AIO presence rates on PT-PT queries.
- ChatGPT Search behavior on Portuguese-language prompts.
- Citation source composition for PT-PT B2B verticals.
- Portuguese consumer behavior in AI Overviews vs classic SERP.

The closest proxies are Peec AI's published material (positioned as the European multilingual platform), Brazilian-Portuguese (PT-BR) academic benchmarks ([arXiv 2603.12872](https://arxiv.org/pdf/2603.12872)), and the multilingual quality-asymmetry paper ([arXiv 2506.03051](https://arxiv.org/pdf/2506.03051)).

**This is a research gap, not an unknown unknown.** Note it explicitly when quoting US-English benchmarks to Portuguese clients.

---

## 18. Stats commonly cited but NOT independently verified: DO NOT USE

These appear in vendor blogs and listicles without primary methodology. Do not cite them in client deliverables.

| Stat | Where it appears | Why to refuse |
|---|---|---|
| "AI Overviews market is US$365.4M in 2026 with 42.9% CAGR" | Multiple GEO listicles (e.g. [omnibound.ai](https://www.omnibound.ai/blog/generative-engine-optimization-statistics)) | No primary methodology, no sample, no commissioning body |
| "AI-referred visitors convert at 14.2% vs Google's 2.8%" | Secondary blogs (e.g. [aperitifagency](https://aperitifagency.com.au/blog/how-to-track-ai-referral-traffic-in-ga4/)) | Original measurement source unclear; ratio implausibly high without context |
| "BrightEdge: Google Search usage up 49% one year into AI Overviews" | [BrightEdge press release](https://www.brightedge.com/news/press-releases/one-year-google-ai-overviews-brightedge-data-reveals-google-search-usage) | PR release exists, methodology behind figure undisclosed: vendor claim |
| "FAQ schema gives 28-40% more citations" | Many "AEO 101" posts | No controlled study: extrapolated from Aggarwal et al. without disclosure |
| "ChatGPT will overtake Google in 2026" | Listicles | Counterfactual; Similarweb shows Google referring ~191B/mo vs AI's ~1.13B (~170× more) |

When confronted with such a stat by a client, the response is: *"That number circulates widely but lacks a primary methodology. Here is what we can verify instead: [cite §5, §7, §13 above]."*

---

## 19. Clovion: AI brand recommendation churn after a follow-up question

- **URL.** https://www.searchenginejournal.com/62-of-ai-brand-recommendations-vanish-after-one-buyer-question-new-clovion-data/581469/
- **Date.** Published ~9 Jul 2026.
- **Sample.** 69,120 multi-turn conversations across Claude, ChatGPT and Gemini, 36 B2B software/fintech categories. Opening question (e.g. "best CRM tools?") followed by one realistic buyer follow-up.
- **Findings.**
  - Repeating the exact same question keeps ~90% of the original brand list intact.
  - Adding one ordinary buyer detail ("for a small team") keeps only ~28%: **62% of the brands from the first answer are gone by the second answer**.
  - "For a large enterprise" produces near-identical churn (~72% either way) vs ~10% for a verbatim repeat.
- **Caveat.** Vendor-run study (Clovion sells AI visibility tracking); methodology not independently peer-reviewed. Directionally consistent with the general finding that single-prompt AI visibility snapshots are unstable (cf. §16 chunking/retrieval variance literature).
- **Use.** Concrete number to justify tracking methodology built around realistic follow-up questions, not single-prompt snapshots: relevant to how destaque.ai should design AI-visibility audits for B2B SaaS clients.

---

## 20. Perplexity WANDR: research-agent grounding benchmark

- **URL.** https://research.perplexity.ai/articles/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep
- **Date.** Published 14 Jul 2026. Open-sourced under Apache 2.0.
- **Sample.** 500 research tasks requiring 170,495 source-verified evidence records; graded by re-fetching each cited page rather than against a static gold set.
- **Findings.** The strongest system tested: Perplexity's own "Search as Code" agent (announced ~31 May 2026, see news-feed entry): scores only **0.363 soft-F1 / 0.133 hard-F1**: full credit on roughly 1 in 7 submitted evidence records.
- **Caveat.** Vendor-published (Perplexity benchmarking its own product), but notable for disclosing a weak result about itself rather than a favourable one; not independently peer-reviewed.
- **Use.** Concrete, source-disclosed number for how far current agentic research/grounding still is from reliable evidence-backed synthesis: useful to temper client expectations about "AI citation accuracy" and to reinforce continuous multi-run tracking over single-snapshot audits.

---

## 21. YouGov: trust gap between AI assistants and search engines

- **URL.** https://yougov.com/en-us/reports/55071-us-websearch-ai-report-2026 ("Searching for answers: how AI is changing online discovery in 2026"); SEO framing via [Search Engine Journal](https://www.searchenginejournal.com/only-28-of-americans-trust-ai-search-and-that-gap-is-your-seo-opening/581913/) (15 Jul 2026).
- **Date.** US fieldwork ~8 Jul 2026; part of a 19-market study with per-market cuts staggered through July 2026 (UK/India/Australia not yet reviewed here).
- **Sample.** n=2,000 US adults.
- **Findings.**
  - Only **28%** trust an AI assistant's answer, vs **70%** for a search engine and **76%** for a maps app.
  - Among respondents who do use AI in search, **22%** still click through to a supplied link vs **17%** who stop at the AI answer.
- **Caveat.** US cut only; do not extrapolate the exact percentages to PT/EU markets without the corresponding country cut.
- **Use.** Concrete trust-gap number showing the click-through behaviour has not disappeared even where AI answers are trusted less: supports selling "citation + click" presence rather than citation alone.

---

## 22. DeltaV Digital: citation patterns by page type and industry

- **URL.** https://www.deltavdigital.com/resources/reports/ai-citation-study/
- **Date.** Data window 14 Apr–13 Jul 2026; DeltaV's first original GEO research release.
- **Sample.** 21,075 AI engine responses tracked via Peec AI, yielding 25,337 citations across ChatGPT, Perplexity, Gemini and Google AI (Overviews + Mode), spanning 8 industries.
- **Findings.**
  - The page type that wins citations varies sharply by industry: listicles capture **61%** of citations for a B2B technology-services vertical, homepages **55%** for a local-services brand, program pages **53%** in higher education.
  - Comparison pages ("X vs Y") are cited **~45% more often per retrieval** than the dataset average, despite being rarely produced.
- **Caveat.** Single agency's client portfolio via a single tracking tool (Peec AI): not independently replicated, industry categories are the agency's own client mix, not a representative sample.
- **Use.** Concrete, per-vertical evidence against applying one generic GEO content template to every client: corroborates the existing comparison-content recommendation in `gap_action_mapping.md` (Dimensão 2) rather than changing it.

---

## 23. SE Ranking: Google AI Mode ad presence by commercial intent

- **URL.** https://seranking.com/blog/google-ai-mode-ads/; secondary coverage via [Search Engine Land](https://searchengineland.com/google-ai-mode-ads-reach-queries-study-482475) (17 Jul 2026).
- **Date.** Data collected 30 Jun 2026; published ~14 Jul 2026.
- **Sample.** 50,032 US commercial keywords across 20 niches (~2,500 keywords/niche); text ads only (product carousels excluded).
- **Findings.**
  - Text ads appeared on **29.45%** of commercial queries (14,733 of 50,032).
  - **71.1%** of ad-triggering responses showed two ads simultaneously; 28.9% showed one.
  - Ad presence scales with CPC: **24.33%** on sub-$2 keywords rising to **53.56%** at $10+.
  - Highest-ad vertical: Pets (**72.38%**); lowest: Healthcare (**2.64%**).
- **Caveat.** Single-vendor study (SE Ranking), US-only, single snapshot day (30 Jun): SE Ranking itself notes AI Mode results vary across sessions, so the true rate may be higher.
- **Use.** Concrete, recent evidence that Google is monetizing AI Mode aggressively in high-CPC commercial categories: reinforces selling "citation + paid" presence to B2B SaaS clients rather than treating GEO/AI Mode visibility as a free replacement for paid search.

---

## 24. CITETRACE (Seo, Jeong, Kim, Jang, Lee): structural citation failures in search-augmented LLMs

- **URL.** https://arxiv.org/abs/2605.28565
- **Date.** Submitted 27 May 2026 (arXiv 2605.28565): gap recovery, not captured by this routine until 20 Jul 2026.
- **Sample.** CITETRACE dataset: 11,200 real-world queries from 28 communities, paired with 112,000 responses from 10 models across 5 providers, yielding 761,495 evaluable citation pairs. Three-dimension scoring framework: intent-purpose alignment, source suitability, answer-source fidelity.
- **Findings.** Systematic pattern named "Verified Misguidance" (VM): models cite real, accessible sources yet fail along one or more dimensions, producing a fidelity-suitability trade-off (faithful models select inappropriate sources and vice versa). **30.6%** of citations distort their source; **27.1%** originate from domain-inappropriate sources; at the response level, up to **90%** of users encounter at least one such citation.
- **Caveat.** Pre-print, authors' own 3-dimension scoring methodology, no independent replication found yet.
- **Use.** Strong quantitative evidence that citation presence ≠ citation fidelity: reinforces (does not replace) the existing distinction between "being cited" and "being represented accurately" already built into destaque.ai's audit approach. Does not introduce a new auditable per-site dimension; no scorecard change triggered.

---

## 25. Capraro, Marcoccia & Quattrociocchi: AI advice suppresses willingness to say "I don't know"

- **URL.** https://arxiv.org/abs/2607.13562
- **Date.** Submitted 15 Jul 2026 (arXiv 2607.13562); covered by [The Register](https://www.theregister.com/ai-and-ml/2026/07/19/using-ai-makes-people-less-likely-to-admit-they-dont-know-something/5274567), 19 Jul 2026.
- **Sample.** 5 experiments, 3,132 participants (4 preregistered, 1 direct replication); questions engineered so AI advice given was wrong (e.g. film trivia), isolating AI *use* from AI *accuracy*.
- **Findings.** Mere access to AI advice: whether actively requested or just displayed: collapsed willingness to say "I don't know" from **44% to 3%**, dropped accuracy from **27% to 9%**, and raised confidence from **30% to 76%**. Monetary incentives for accuracy only partially recovered the effect (suspension of judgment: 3% → 8%; accuracy: 9% → 16%, still below the 27% baseline).
- **Caveat.** Lab experiment on trivia questions (film details); authors argue findings generalise across domains, but no field replication yet in a commercial AI-search context.
- **Use.** Reinforces (does not replace) the trust-vs-behaviour gap already logged in §21 (YouGov, 28% trust AI search): confidence in an AI answer rises sharply even when the answer is wrong, so "the AI said so" is not a reliable proxy for the user having verified anything. Useful to explain to clients why citation ≠ persuasion-with-scrutiny; no scorecard or pitch change triggered.

---

## 26. Semrush: topical authority and category ownership in AI search

- **URL.** https://searchengineland.com/topical-authority-ai-search-482875
- **Date.** Published 22 Jul 2026 (Search Engine Land, reporting Semrush data).
- **Sample.** 1,094 US categories, 5 prompts per category, monthly snapshots Jan–Jun 2026 in ChatGPT; 220k+ domains, 50k+ brands, 600k+ citations, 220k+ URLs tracked.
- **Findings.** Only **15.2%** of categories had a clear "owner" brand by Jun 2026; **53.7%** remained open fields with several contenders for the top spot. The largest-volume categories are the *least* likely to have a settled owner.
- **Caveat.** Vendor study (Semrush); ChatGPT-only, US-only categories: no confirmation the same consolidation pattern holds in Perplexity, AI Overviews, or PT-PT categories.
- **Use.** Quantifies the "open field" opportunity for B2B categories not yet consolidated in AI search: supports the destaque.ai first-mover pitch for clients entering categories before a competitor locks in citation dominance. No scorecard change triggered.

---

## 27. Grossman et al.: How Generative AI Disrupts Search: An Empirical Study of Google Search, Gemini, and AI Overviews

- **URL.** https://arxiv.org/abs/2604.27790
- **Date.** Submitted Apr 2026 (arXiv 2604.27790): gap recovery, not captured by this routine until formal publication at SIGIR '26 (Melbourne, 20–24 Jul 2026).
- **Sample.** Public benchmark of 11,500 real user queries (adapted/extended from prior query collections for broader localised-intent and syntactic-form coverage); paired retrieval from Google Search (SERP), Google AI Overviews, and Gemini. Dataset and scripts public on [GitHub](https://github.com/rag24/AIO).
- **Findings.** AI Overviews are generated for **51.5%** of representative real-user queries: but generation rate swings from **17.4%** (Amazon Retail-style queries) to **94.6%** (ELI5 queries). Each engine returns a similar *number* of sources per answer (Gemini 9.68, AIO 9.24, classic SERP 8.75), but the *overlap* between which sources each engine returns is low: attributed to differing retrieval methodology, not differing volume. Classic Google Search is significantly more likely to surface institutional/government/education domains; generative engines (AIO, Gemini) are significantly more likely to surface Google-owned content. **Actionable finding**: sites that disallow `Google-Extended` are significantly less likely to be retrieved by AI Overviews, despite the content being otherwise accessible. For debate/controversial queries, 33.4% of AIO summaries open with a direct affirmative or negative stance.
- **Caveat.** Preprint dates to Apr 2026 (only reached this routine via its SIGIR '26 formal publication in Jul 2026); single research group's crawl methodology; US/English query set, no confirmed PT-PT replication.
- **Use.** First empirical evidence tying a specific robots.txt directive (`Google-Extended`) to AIO retrieval odds: read at first as upgrading the `frameworks.md` §2 recommendation to measured effect for Google; that reading does not hold: Google documents that `Google-Extended` does not affect AI Overviews or AI Mode (see the 24 Nov 2026 contradiction note). Treat as correlation, not mechanism. Reinforces (does not change) the audit weight already given to robots.txt in the audit workflow (§7).
- **Contradicted by vendor documentation (24 Nov 2026).** Google's gen-ai-controls and Google-Extended pages state that `Google-Extended` does not affect inclusion in Search, and place AI Overviews and AI Mode under the Search Console generative AI control and snippet controls. Read the finding as a correlation, not as a reason to allow `Google-Extended` for AIO visibility. See `frameworks.md` §2.

---

## 28. Search Engine Land: AI retrievability audit of 71 local businesses

- **URL.** https://searchengineland.com/ai-search-cant-verify-business-fix-483376
- **Date.** Published 24 Jul 2026.
- **Sample.** 71 verified businesses across food & beverage, retail, professional services, technology, agriculture, health care, accommodation and golf (single-region audit; region not specified as US/CA in the piece beyond the sample composition).
- **Method.** Points-based diagnostic adapted from Google's E-E-A-T rater framework, retooled to score how AI retrieval systems (rather than classic Search) can verify and extract a business's identity.
- **Findings.** Average business in the sample had **84%** of its identity "leaked": i.e., unverifiable by AI systems despite being true. **17%** of the 71 businesses had no AI-retrievable digital presence at all (unreadable site, dead domain, or equivalent).
- **Caveat.** Single-author methodology, not independently replicated; small sample (71); scoring framework is proprietary to the piece, not a published academic instrument.
- **Use.** First concretely-scored "identity leak" framing found in the wild: useful as a diagnostic vocabulary for destaque.ai's own audit narrative (distinct from, but complementary to, the existing E-E-A-T § 4 discussion and the `sameAs`/entity gaps already tracked in `frameworks.md` §3 and §7). No scorecard change triggered: the underlying signals (schema, `sameAs`, NAP consistency, crawlable content) are already in the audit workflow; this is a new way to narrate the same gaps to prospects.

---

## 29. Iturra-Bocaz & Galuščáková: A Reproducibility Study of Metacognitive Retrieval-Augmented Generation

- **URL.** https://arxiv.org/abs/2604.19899
- **Date.** Submitted Apr 2026 (arXiv 2604.19899): gap recovery, not captured by this routine until formal publication at SIGIR '26 (Melbourne, 20–24 Jul 2026).
- **Authors.** Gabriel Iturra-Bocaz, Petra Galuščáková (IAI Group, University of Stavanger). Code: [github.com/iai-group/sigir2026-metarag](https://github.com/iai-group/sigir2026-metarag).
- **Method.** Independent reproduction of MetaRAG (a metacognitive RAG architecture that self-evaluates retrieval sufficiency across rounds) under its original experimental setup, extended with (i) PointWise vs. ListWise reranking after each retrieval round and (ii) a head-to-head comparison against SIM-RAG (lightweight critic model gates when retrieval stops).
- **Findings.** MetaRAG's *relative* improvement over standard RAG and reasoning-only baselines reproduces, and reranking (especially ListWise) adds a further substantial gain: but *absolute* scores come in lower than the original paper reported, which the authors attribute to closed-source LLM version drift, missing implementation details, and prompts the original authors did not release. MetaRAG also proved more robust than SIM-RAG once extended with the same retrieval features.
- **Caveat.** Single independent reproduction, not a multi-lab replication; the gap between relative and absolute reproducibility is itself the finding: no specific percentage-point figures are given in available coverage, so none are asserted here.
- **Use.** A concrete, dated caution against taking any single paper's *absolute* RAG/GEO benchmark numbers as durable ground truth: closed-source model drift alone can move them. Reinforces the sourcing discipline already applied throughout this file (caveats, sample sizes, "no independent replication" flags) rather than introducing a new claim to cite to clients. No scorecard or methodology change triggered.

---

## 30. DerivateX: The State of AI Visibility in B2B SaaS: 2026 Benchmark Report

- **URL.** https://derivatex.agency/report/ai-visibility-b2b-saas-2026/
- **Date.** Published ~17 Jun 2026 (absorbed here retroactively: was reported in `news-feed.md` 2026-06-17 but never carried into this file until now).
- **Sample.** 50 B2B SaaS companies, 1,400 buyer-intent prompts run across ChatGPT, Perplexity, Claude and Gemini.
- **Findings.**
  - Average "AI Presence Score" of **56.9/100**, with **44% of companies scoring below 50**.
  - AI search now accounts for **17% of B2B SaaS brand discovery**, up from ~4% in 2025.
  - Claude is the most selective engine: **88% mention rate** vs. **100% on both ChatGPT and Gemini** for the same brand set.
- **Caveat.** Vendor-run study (DerivateX sells AI-visibility services); methodology and scoring formula for "AI Presence Score" not independently audited. US/English-market sample: no confirmation the 17%/4% discovery-share trend generalizes to PT-PT or EU B2B SaaS (cf. §17, the Portugal evidence gap).
- **Use.** The clearest publicly available quantified argument for "you are already invisible in AI search and it is getting worse relative to classic discovery": pairs with §17's caveat that no PT-PT-specific version of this number exists yet, so cite as a US benchmark directionally, not as a Portugal-verified figure.

---

## 31. SparkToro/Similarweb: zero-click search share (US, 2026)

- **URL.** https://searchengineland.com/google-zero-click-searches-2026-study-479717
- **Date.** Published ~19 Jun 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-21, never carried into this file until now).
- **Sample.** Similarweb clickstream panel, desktop + mobile web, US Google searches Jan–Apr 2026.
- **Finding.** 68.01% of US Google searches produced zero clicks to any result: up from 60.45% in 2024 (+7.56pp in two years). AI Overviews present in >20% of searches; when present, CTR to organic results drops ~60%.
- **Caveat.** Clickstream-panel extrapolation (methodology not independently audited), US-only, no PT-PT equivalent published (cf. §17). Distinct from: and consistent with: the AIO-specific CTR drop in §1 (58% lower top-ranking CTR when an AIO is present, Feb 2026).
- **Use.** Headline "search without clicking is now the majority behavior" framing: complements §1's AIO-specific figure with an overall zero-click baseline.

---

## 32. WARP: Web Agent Retrieval Poisoning (Cornell Tech)

- **URL.** https://searchengineland.com/deep-research-ai-agents-poison-ugc-480952
- **Date.** ~24 Jun 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-25, never carried into this file until now).
- **Method.** A single injected comment planted on a public UGC page (no access to the underlying model, prompts, or search engine required) is enough to make deep-research AI agents cite fabricated entities in their generated reports.
- **Finding.** Fabricated-entity citation rate of **38-62%** across the deep-research agents tested.
- **Caveat.** Cornell Tech research, not independently replicated elsewhere yet; exact agent list and sample size not carried in available coverage: treat the range as directional, not a precise average.
- **Use.** Concrete evidence for the defensive posture already in `frameworks.md` §9 (indirect prompt injection): unsanitised UGC on a client's own pages is an attack surface for deep-research agents, not just for the site's own chatbot. See `frameworks.md` §9 for the mitigation checklist.

---

## 33. Walker Sands: B2B brands rank organically but are rarely cited in AI Overviews

- **URL.** https://searchengineland.com/b2b-brands-rank-google-appear-ai-overviews-480954
- **Date.** ~24 Jun 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-25, never carried into this file until now).
- **Sample.** 828 enterprise B2B companies, 45M+ queries, March 2026.
- **Finding.** AI Overviews appear in ~50% of queries where the tracked brands already rank organically, yet the **median brand is cited in only 3%** of those AIOs. Cybersecurity led the sample at 4.2% citation rate; professional services trailed at 2.1%.
- **Caveat.** Vendor-run study (Walker Sands); US/English B2B sample, no PT-PT equivalent (cf. §17).
- **Use.** The sharpest available number for the "ranking organically ≠ being cited" pitch argument specifically for B2B: pairs with §30 (DerivateX 17% AI discovery share) as two independent vendor studies converging on the same "B2B is under-cited relative to its organic footprint" conclusion.

---

## 34. Diagnosing and Repairing Citation Failures in GEO (arXiv 2603.09296)

- **URL.** https://arxiv.org/abs/2603.09296
- **Date.** Submitted March 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-25, never carried into this file until now).
- **Finding.** **43%** of topically relevant, already-indexed pages receive zero AI citations despite covering the right subject matter. The paper categorizes three citation-failure modes and proposes an automated repair system.
- **Caveat.** Academic paper, no independent replication found in later coverage; failure-mode taxonomy not reproduced here in full: treat the 43% figure as the citable headline, not the repair methodology (unverified at production scale).
- **Use.** Directly actionable framing for audits: a client's content can be well-indexed and on-topic and still be systematically uncited: the audit should check for the specific failure modes (structural, not just topical) rather than assuming coverage equals citability.

---

## 35. Similarweb: AI-recommended brands see 2.5x more site visits

- **URL.** https://www.searchenginejournal.com/ai-recommended-brands-saw-2-5x-more-site-visits-similarweb/580241/
- **Date.** ~24 Jun 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-25, never carried into this file until now).
- **Sample.** US desktop only; finance, travel and beauty verticals.
- **Finding.** Brands cited by ChatGPT are **2.5x more likely** to receive a site visit within 7 days. AI-influenced visitors view an average of 12 pages and spend 11.8 min on-site vs. 6.5 pages / 5.6 min for non-AI traffic. 55.9% of those visits arrive via a subsequent search, not a direct ChatGPT referral click.
- **Caveat.** US desktop, three verticals only: no B2B SaaS or PT-PT equivalent (cf. §17). The 55.9%-via-search detail matters: most of the downstream value shows up in search analytics, not in AI-referral traffic, so a client's "AI referral" line alone will understate this effect.
- **Use.** Complements `cited_brand_clicks` in the Deck Builder table below (35% more organic clicks for cited brands, Seer Interactive) with a second, independent vendor study pointing the same direction: cite together, not as duplicates.

---

## 36. Ahrefs: AI Overview citations: Top-10 share falls from 76% to 38%

- **URL.** https://ahrefs.com/blog/ai-overview-citations-top-10/
- **Date.** Published 2 Mar 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-26, never carried into this file until now; caught during the 2026-08-29 pre-truncate absorption pass).
- **Sample.** 863K SERPs, 4M AI Overview URLs analyzed (more than double Ahrefs' prior analysis of the same question).
- **Finding.** The share of AIO citations coming from Top-10 organic pages fell from **76%** (Jul 2025) to **38%** (current); 31.2% now come from positions 11-100, and 31% from entirely outside the top-100.
- **Caveat.** Ahrefs vendor study, single methodology, no independent replication carried in available coverage. Measures a different thing than §6 (BrightEdge, 54% top-10 citation share): different sample windows and methodology; cite separately, do not treat as contradictory.
- **Use.** Reinforces §6 and §33 (Walker Sands): organic rank alone is an increasingly weak predictor of AI citation: content structure and citability now outweigh rank position for AIO inclusion. Strengthens the GEO-vs-pure-SEO pitch.

---

## 37. Conductor: AEO/GEO Benchmarks Report 2026

- **URL.** https://www.conductor.com/academy/aeo-geo-benchmarks-report/
- **Date.** 2026 (absorbed retroactively: reported in `news-feed.md` 2026-06-26, never carried into this file until now; caught during the 2026-08-29 pre-truncate absorption pass).
- **Sample.** 21.9M Google searches, 17M AI-generated answers, 100M AI citations across 13,770 domains and 10 sectors.
- **Finding.** AI Overviews trigger on **25.11%** of queries overall. Health Care leads at 48.7% trigger rate; Real Estate lowest at 4.48%. Most-cited content types: blog posts, videos, articles, news, product pages.
- **Caveat.** Vendor study (Conductor); sample drawn from Conductor's own client base, which may skew toward already-SEO-mature sites. No PT-PT breakdown.
- **Use.** Calibrates the sales narrative: only ~1 in 4 queries triggers an AIO, so the pitch is "the quarter of searches relevant to your sector needs a distinct strategy," not "SEO is dead." Pair with §5 (BrightEdge presence by vertical) for sector-specific trigger rates when scoping a client audit.

---

## 38. Kumar: Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines

- **URL.** https://arxiv.org/abs/2606.20065
- **Date.** Mar–May 2026 fieldwork (absorbed retroactively: reported in `news-feed.md` 2026-07-02, never carried into this file; caught during the 2026-09-05 pre-truncate absorption pass, 64 days after first appearing).
- **Sample.** 100,000+ prompt responses across 100+ brands, multiple AI search engines.
- **Finding.** ~78% of citations go to the brand's own corporate site; YouTube is the leading non-corporate cited source; listicle/"best-of" content accounts for ~21% of cited formats.
- **Caveat.** Single-author arXiv preprint, not peer-reviewed; engine mix and exact date window not fully specified in the news-feed summary that carried it forward.
- **Use.** Corroborates the destaque.ai pitch that owned-domain content (not third-party PR) is still the dominant lever for citation: 78% corporate-site share means a client's own site quality matters more than earned mentions for most engines. Pair with §5 (BrightEdge presence) when explaining why the audit weights on-site content so heavily.

---

## 39. Semrush: AI-visibility and conversion by channel

- **URL.** https://searchengineland.com/semrush-is-bringing-ai-visibility-under-the-spotlight-487137
- **Date.** 4 Sep 2026.
- **Sample.** Semrush analysis of 500+ high-value marketing/SEO topics (1,094 categories analyzed for the ownership stat below); WebFetch to searchengineland.com blocked this session, cross-corroborated via WebSearch only: treat as moderate confidence pending direct read.
- **Finding.** Over a third of consumers now start a search in an AI tool rather than a traditional search engine; visitors arriving via AI-search channels convert 4.4x more often than organic-search visitors on the same sites. **Added 07 Sep 2026, same source article, found on a second pass:** only 15.2% of the 1,094 categories analyzed have a "clear owner" in AI search: 85% remain contestable, i.e. no single brand dominates the AI answer yet.
- **Caveat.** Vendor study (Semrush); "high-value" topic selection, conversion definition and "clear owner" threshold not independently verified; single-article source, no underlying methodology paper located.
- **Use.** The conversion multiple (4.4x) is a sharper sales argument than raw visibility share for clients who ask "why does AI-search traffic matter if the volume is still small": pairs with §30/§37 for the B2B-specific version of the same argument. The 85%-contestable figure is a distinct, separately usable argument: for most prospects, the category is not yet settled, which is a stronger opener than "you're behind": it supports a first-mover framing instead of a catch-up framing.

## 40. Ten Speed / Peec AI: content-type citation share at the B2B evaluation stage

- **URL.** https://www.searchenginejournal.com/product-pages-get-24-of-ai-citations-reddit-youtube-4/587560/
- **Date.** Reported early Sep 2026 (exact publish date not confirmed this session; WebFetch to searchenginejournal.com blocked).
- **Sample.** 7,000+ citations across 220 B2B evaluation-stage prompts, drawn from Peec AI's citation-monitoring data across ChatGPT, Perplexity, Claude and Gemini, for Ten Speed's own client base.
- **Finding.** Brand-controlled content (product pages, articles, homepage) accounts for 88% of citations at the evaluation stage of a B2B buying journey; product pages alone get roughly 6x the citation volume of Reddit; Reddit and YouTube combined account for only ~4% of citations at this stage, against a 24% share for product pages.
- **Caveat.** Explicitly disclosed by the study itself: the dataset is limited to Ten Speed's own B2B SaaS/professional-services client base, not a universal benchmark: funnel-stage-specific (evaluation, not awareness), so it should not be read as "UGC doesn't matter" across the whole journey.
- **Use.** Directly relevant to destaque.ai's B2B SaaS book: at the evaluation stage, the actionable lever for a client is their own product/comparison pages, not Reddit seeding: corrects a common client assumption that "getting into Reddit threads" is the fastest GEO win. Caveat the funnel-stage scope when citing to a client.

## 41. Fractl/Search Engine Land: 1 million keywords, redistributed not reduced demand

- **URL.** https://searchengineland.com/what-1-million-keywords-reveal-about-ais-impact-on-search-481474
- **Date.** 2 Jul 2026. Absorbed 07 Sep 2026 (daily-agent truncate-before-absorb pass: this study sat in `news-feed.md` unabsorbed for 67 days before today).
- **Sample.** Fractl/Search Engine Land analysis of 1,010,848 high-volume keywords (10k+ searches/month), 379 brands, 8 verticals.
- **Finding.** 29% of high-volume search demand is in decline, but a near-equivalent volume is growing in other categories: total demand is being redistributed across categories, not shrinking overall.
- **Caveat.** Aggregate, cross-vertical figure; the 29%/equivalent-growth split will not hold evenly per individual vertical or client category.
- **Use.** Reframes client reporting away from "total traffic" toward tracking which specific query categories are gaining vs. losing share: a client with declining total search volume may simply be in a shrinking category while demand grows elsewhere, which changes the recommended response (content pivot vs. technical fix).

## 42. Search Engine Journal / Bocconi University: AI search grows without displacing Google, except in query volume

- **URL.** https://www.searchenginejournal.com/google-chatgpt-audience-search-queries-clicks/588200/
- **Date.** 4 Sep 2026.
- **Sample.** Similarweb audience-overlap tracking (Sep 2025 → May 2026) plus a separate Bocconi University household-level study.
- **Finding.** 95% of ChatGPT users also show up in Google's audience: a figure that hasn't moved from Sep 2025 to May 2026: even as generative-AI platform visits grew 70% YoY (Similarweb). Separately, Bocconi University found a 9.4% drop in traditional search queries among households with ChatGPT Search access.
- **Caveat.** These are two different measures, not one contradicting the other: audience overlap (do the same people use both) stayed flat, while query volume per household (how often they search Google) fell for the subset with ChatGPT Search access. Read together they say people aren't leaving Google, but are searching it less per session once they have an AI alternative.
- **Use.** Corrects the client-facing narrative "Google traffic is being replaced": audience isn't leaving, query volume is softening at the margin. Supports pitching AI-search visibility as additive coverage, not a defensive replacement for SEO; the 9.4% query-volume figure is the one number worth watching over time as a leading indicator, not the overlap figure.

## 43. SE Ranking: paid ads in Google AI Mode don't buy organic citation or ranking

- **URL.** SE Ranking, "AI Mode shows ads on 1 in 3 queries" (via Search Engine Land summary; both WebFetch-blocked this session, found via WebSearch).
- **Date.** Data collected 30 Jun 2026; absorbed 08 Sep 2026.
- **Sample.** 50,032 commercial keywords across 20 niches, US Google AI Mode.
- **Finding.** Ads appeared on 29.45% of commercial queries in AI Mode. Of the domains running those ads, only 11.53% also appeared among AI Mode's cited (organic) sources for the same keyword, and only 2.32% of the advertised URLs also ranked organically: paid and organic visibility in AI Mode are close to statistically independent.
- **Caveat.** US-only dataset, single vendor methodology, not independently replicated; commercial-keyword sample may not generalize to informational queries.
- **Use.** Direct evidence for the "paid ≠ organic, buy both separately" pitch in `references/ai_ads.md` - a client running AI Mode ads should not expect that spend to lift their AI Overviews/AI Mode citation rate. Cite alongside the ai_ads.md "dois campos" framing when a client asks whether ad spend substitutes for GEO work in Google's surfaces.

## 44. Agarwal &amp; Sen (SSRN): AI Overviews cut clicks, but not because the lost clicks were lower quality

- **URL.** https://www.searchenginejournal.com/google-ai-overviews-study-finds-lost-clicks-werent-lower-quality/581298/ (SSRN working paper, authors Saharsh Agarwal and Ananya Sen).
- **Date.** Reported 2 Jul 2026; absorbed 08 Sep 2026 (daily-agent truncate-before-absorb pass: this study sat in `news-feed.md` unabsorbed for 65 days before today, since the 2026-07-05 entry).
- **Sample.** Randomized-attribution field experiment measuring organic click behavior on SERPs with vs. without an AI Overview present.
- **Finding.** AI Overviews cut organic clicks by 39.8% when present. No measurable difference in bounce rate, return-to-SERP rate, or time-on-site between the clicks that were "lost" to the AI Overview and the clicks that survived: i.e. the eliminated clicks were not disproportionately low-quality traffic.
- **Caveat.** SSRN working paper, not yet peer-reviewed at time of reporting; single study, not yet independently replicated.
- **Use.** Directly undercuts Google's public justification that clicks displaced by AI Overviews are mostly low-value: useful when a client cites that framing to downplay the traffic impact of AIO on their category. Pairs with §41 (Fractl/SEL redistributed demand) to argue clicks are being reduced in real terms, not merely reallocated to better-fit queries.


## 45. Search Engine Land / Peec AI: 83% of ChatGPT carousel products come from Google Shopping's top 40

- **URL.** https://searchengineland.com/new-finding-chatgpt-sources-83-of-its-carousel-products-from-google-shopping-via-shopping-query-fan-outs-470723
- **Date.** March 2026 (absorbed 10 Sep 2026: the number was cited on the destaque.ai site and in `prompts.md` §2.6 since August without a row here, which the rule "every statistic comes from benchmarks.md" does not allow).
- **Sample.** Peec AI data: 40,000+ ChatGPT carousel products matched against 200,000 organic Shopping results from each of Google and Bing; prompts diversified across branded/non-branded, with and without price, ten product verticals (apparel, baby, beauty, electronics, home improvement, home & kitchen, office, pets, sports, toys). Authors Tom Wells and Malte Landwehr (Peec AI).
- **Finding.** **83%** of ChatGPT carousel products appear in Google's top-40 organic Shopping results for the same query; only **11%** match Bing, almost all of those also present on Google. The mechanism the authors describe is shopping query fan-out: ChatGPT issues shopping queries and reads Google Shopping's organic results.
- **Caveat.** Vendor data (Peec AI), single study, US-centric queries; the pipe can be cut by Google at any time (later coverage in 2026 reports changes to what ChatGPT can read). Treat the mechanism as current and the percentage as directional.
- **Use.** Product visibility in ChatGPT carousels is a Google Merchant Center feed problem before it is a content problem: feed completeness, freshness and organic Shopping rank. Basis for `prompts.md` §2.6 (`transactional`), the site's /comercio-agentico page and the agentic-commerce playbook.

---

## 46. Ahrefs: self-promotional content only gets cited when the brand is already a plausible answer

- **URL.** https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/
- **Date.** 6 Jul 2026 (absorbed 11 Sep 2026, before falling out of the 60-day truncation window: reported in `news-feed.md` 2026-07-07, never carried into this file until now).
- **Sample.** Controlled experiment, Feb-May 2026, ChatGPT/Gemini/Perplexity/Copilot: Ahrefs launched its own conference, "Evolve," and tracked citation rate for two related query sets before/after.
- **Finding.** After launching "Evolve", Ahrefs is cited in **66.4%** of answers to "best SEO conferences 2026" but only **15.8%** of answers to "best marketing conferences 2026": self-promotional content only converts to citation when the brand is already a plausible answer for that specific category, not for an adjacent one.
- **Caveat.** Vendor's own experiment (Ahrefs), single brand, single case; no independent replication found.
- **Use.** Direct evidence against selling GEO content production as a substitute for category authority: a client without prior standing in a category should not expect a new content push alone to produce citation there. Pairs with §38 (Kumar: brand authority dominates citation share) and the destaque.ai pitch to prioritise topical authority before product-page content.

## 47. Varga: per-entity hallucinated-mention rate is highest for mid-tier brands

- **URL.** https://arxiv.org/abs/2606.21595
- **Date.** 19 Jun 2026 (absorbed 11 Sep 2026, before falling out of the 60-day truncation window: reported in `news-feed.md` 2026-07-07, never carried into this file until now).
- **Sample.** Per-entity bias mapping across brand tiers; single-author arXiv preprint, not peer-reviewed, exact sample size not carried forward in the original news-feed summary.
- **Finding.** Brands well-known enough for a model to "pattern-complete" but under-represented in training data have a higher fabricated-mention rate (**52.7%**) than very well-known brands (**37.9%**).
- **Caveat.** Single-author preprint, not peer-reviewed; treat the mechanism (mid-tier brands are the highest hallucination risk) as directional, the exact percentages as unverified pending a second source.
- **Use.** Concrete argument for structured-data upsell (Schema.org, Wikidata/knowledge-graph consistency) targeted specifically at mid-sized PT B2B brands: known enough to be pattern-completed, under-represented enough to be misdescribed. Awareness for now; evaluate as a named service line for clients in this exact tier.

---
## 48. Zatuchin: LLM brand citations concentrate in a small set of third-party domains

- **URL.** https://arxiv.org/abs/2606.25787
- **Date.** 25 Jun 2026 (absorbed 12 Sep 2026, before falling out of the 60-day truncation window: reported in `news-feed.md` 2026-07-08, never carried into this file until now).
- **Sample.** 167,551 LLM citations analysed across 128 brands, multiple languages/markets. Single-author arXiv preprint, not peer-reviewed.
- **Finding.** **85.7%** of citations point to third-party domains, not brand-owned properties; **80%** of all citations concentrate in just **18%** of the domains cited.
- **Caveat.** Single-author preprint, not peer-reviewed; multi-language/market sample composition not detailed in available coverage.
- **Use.** Reinforces the case for a "source-domain audit" as a discrete deliverable, not just owned-content GEO work: for a given client's sector/market, mapping which third-party domains carry the most citation weight is where most of the citation opportunity actually sits (pairs with §7 in `frameworks.md`, entity/third-party presence). Awareness for now; evaluate as a named audit line item.

---
## 49. Uberall: review volume beats star rating as a predictor of AI mentions across multi-location brands

- **URL.** https://www.searchenginejournal.com/ai-signals-multi-location-uberall-spa/587988/ (Search Engine Journal, reporting an Uberall study; `WebFetch` blocked this session, found via `WebSearch`)
- **Date.** Early Sep 2026 (exact publication day not confirmed by available coverage; absorbed 13 Sep 2026).
- **Sample.** 120,000+ AI mentions across 3,793 multi-location business listings, 5 AI models (incl. ChatGPT, Perplexity), 5 verticals.
- **Finding.** Review volume predicts a location's odds of being mentioned by an AI model better than star rating does, consistently across all verticals and all 5 models tested. Photo count is the single strongest predictor for restaurants, the strongest signal for dental practices, and the third-strongest for banks.
- **Caveat.** Vendor-authored study (Uberall sells multi-location listing management); exact publication date not pinned down from secondary coverage; methodology (how "mention" was counted per model) not detailed in available coverage.
- **Use.** For multi-location B2B/retail clients, directs review-generation effort ahead of rating-improvement effort as the GEO lever with the clearer signal, and flags photo count as a cheap, controllable lever worth testing per vertical. Awareness for now; not yet a named service line.

## 50. Search Engine Land (Green & Mohanadasan): ChatGPT citations shift when hidden retrieval pipelines switch

- **URL.** https://searchengineland.com/chatgpt-citations-change-hidden-search-pipelines-481843 (Search Engine Land)
- **Date.** Jul 2026 (absorvido 18 Set 2026, entrada original no news-feed a 14 Jul 2026, prestes a sair por truncate de 60 dias).
- **Amostra.** 1.000 prompts, até 10 execuções cada, 9.946 corridas completas.
- **Achado.** 11,6% dos prompts mudaram a fonte de pesquisa primária entre execuções repetidas da mesma pergunta. Identificaram 4 pipelines de retrieval distintos por trás das respostas do ChatGPT (rotulados Labrador, Bright, Oxylabs, SERP), invisíveis nos cartões de citação mostrados ao utilizador. "Labrador" viria a ser confirmado como nome interno da família de índices verticais do ChatGPT em leituras posteriores (ver `frameworks.md` §5, 11 Set 2026).
- **Caveat.** Nomes de pipeline são rótulos atribuídos pelos autores, não confirmados pela OpenAI; sem confirmação de que a distribuição entre pipelines é estável ao longo do tempo.
- **Uso.** Justifica vender monitorização contínua e multi-execução em vez de auditorias pontuais: a mesma query pode ser servida por pipelines diferentes (com fontes diferentes) em corridas sucessivas. O número (11,6% de instabilidade por prompt) é o dado concreto para justificar a cadência de tracking recomendada aos clientes.

## 51. Search Engine Land (Galinos): AI Overview traffic share and prominence swing, GA4 fragment tracking

- **URL.** https://searchengineland.com/ai-overview-data-51000-tracked-events-485080 (Search Engine Land, Alex Galinos)
- **Date.** 18 Ago 2026 (achado de recuperação de gap: nunca capturado por esta rotina, encontrado a 19 Set 2026 já a 32 dias de distância).
- **Amostra.** 51.200 eventos rastreados em 1.661 snippets citados, Set 2025 a Jun 2026 (9 meses), um site próprio do autor. Metodologia: dimensão personalizada no GA4 accionada quando a sessão chega com o fragmento `#:~:text=` que a Google acrescenta ao clicar numa citação dentro de uma AI Overview (proxy indirecto, não telemetria oficial da Google).
- **Achado.** AI Overviews geraram 7,53% das sessões orgânicas no período de 9 meses, mas de forma muito instável: pico de 16-17% em Fev-Mar 2026 (quase 1 em 6 visitas orgânicas via AIO), a descer para 2-4% mais recentemente. Erro de atribuição no GA4 (sessões AIO mal-atribuídas a "Direct"): 29,3% em Maio 2026, 16,8% em Abril 2026.
- **Caveat.** Site único do autor, não um painel multi-cliente; o fragmento `#:~:text=` é um proxy, não confirmado pela Google como sinal estável ou universal (nem todo clique AIO o gera).
- **Uso.** Reforça o argumento já usado com clientes de que a participação de tráfego via AI Overviews oscila de mês para mês (não é uma tendência monótona), e que o GA4 por omissão subestima o tráfego de AIO ao atribuí-lo erradamente a "Direct": argumento concreto para vender configuração de tracking dedicado, não um novo serviço.

## 52. Comscore: Q2 2026 AI Intelligence Report, engine share shift and AI Overviews reach

- **URL.** GlobeNewswire/ir.comscore.com press release (corroborado por Digiday, Search Engine Journal, Tubefilter); `WebFetch` a comscore.com/globenewswire.com não tentado directamente nesta sessão, achado via `WebSearch` com múltiplas fontes secundárias convergentes.
- **Data.** 22 Set 2026.
- **Amostra.** Painel Comscore de utilizadores desktop/mobile nos EUA, medição de Jan 2025 a Jun 2026 (metodologia proprietária Comscore, não divulgada em detalhe nas fontes secundárias consultadas).
- **Achado.** A fatia do ChatGPT no volume de prompts de IA caiu de 70% (Jan 2026) para 50% (Jun 2026); a do Gemini subiu de 17% para 30%; a do Claude subiu de 2% para 11%. As AI Overviews da Google apareceram em 39,4% das pesquisas desktop dos EUA em Jun 2026 (25,8% em Jul 2025). Uso de assistentes de IA: 35% dos utilizadores desktop e 29% dos móveis nos EUA em Jun 2026 (25%/12% em Jan 2025), crescimento móvel (25 pp) já a ultrapassar o desktop (12 pp) desde início de 2025. ChatGPT: 168M de conversas desktop em Jun 2026, visitação multiplataforma de 59M para 99M num ano. Mesma base de dados mede saturação de anúncios no ChatGPT por categoria (ver `references/ai_ads.md`, secção ChatGPT): 3%→47% em vídeojogos, 5%→24% em brinquedos/hobbies, 9%→22% em livros/música/vídeo (Mar→Jun 2026).
- **Caveat.** Metodologia proprietária Comscore não publicada em detalhe pelas fontes secundárias; EUA apenas, sem quebra por mercado europeu ou PT.
- **Uso.** Primeiro número público duro sobre a redistribuição de share entre motores de IA em 2026 (o ChatGPT a perder terreno relativo para Gemini e Claude): reforça o argumento de "não apostar tudo num motor só" no pitch. A subida da presença das AI Overviews (39,4% das pesquisas desktop) é o número mais recente para o bloco `google_aio` de `engine_playbooks.md`.

## 53. LinkedIn: Unlocking AI Search Visibility, The B2B Marketer's Guide to LinkedIn (2026)

- **URL.** LinkedIn marketing blog, AI Search Series. 36-page PDF supplied by the founder, 1 Oct 2026.
- **Date.** 2026 (undated inside the document; internal LinkedIn figures labelled 2026, third-party figures carry their own dates).
- **What it is.** **Vendor material, and the vendor is the channel being recommended.** LinkedIn arguing that LinkedIn is the strongest lever for AI search visibility. Read it for the third-party numbers it relays and for the tactics; treat every LinkedIn-internal figure as directional.

### The headline, and why it does NOT transfer to PT-PT as a priority

The document's central claim is that **LinkedIn is the #1 most-cited domain for professional queries in AI search** (attributed to Profound, 2026).

Measured against our own citation corpus on 1 Oct 2026 (60 days, `raw_citations` by domain, per client):

| Client | linkedin.com | total citations | share |
|---|---|---|---|
| Congruent (B2B IT services) | 447 | 22,204 | **2.0%** |
| destaque.ai (B2B SaaS/consultancy) | 551 | 40,175 | **1.4%** |
| K2 Medical Research | 32 | 2,620 | 1.2% |
| D&S Smart Housing | 13 | 1,931 | 0.7% |
| Continente (retail) | 10 | 3,454 | 0.3% |
| Rocha Automóveis | 3 | 1,933 | 0.2% |
| CUF / Lusíadas / Hospital da Luz | 1 each | 2,998 each | 0.0% |

Both statements can be true: "most-cited single domain among professional queries" is a different population from "share of all citations on a Portuguese buyer's prompt set". **The actionable reading is the ranking of effort, and there the document and our measurement disagree**: for a PT B2B client LinkedIn is worth a real but second-tier investment (2% of citations), and for retail, automotive and healthcare it is close to noise. Do not quote the "#1 most-cited domain" line to a Portuguese client without this table beside it.

### The numbers worth keeping (third-party, not LinkedIn's own)

- **Profound, agent-log behaviour (ChatGPT + Claude), Mar-May 2026, ~900 newly cited pages.** Time from publication to first citation: **median 6.81 days, P75 18.68 days, P90 37.10 days**. This is the best public answer we have to "when will I see a result", and it is the number to use when setting expectations in a proposal: 30 days is the floor for a verdict, not the moment to declare failure.
- **Meltwater, 2026.** **75% of LinkedIn citations come from individual member profiles, 25% from Company Pages.** CEOs 8.2% of cited content, founders 7.5%, but job title mattered less than demonstrated expertise. By account type: established members (10k+ followers) 40%, everyday members (<10k, consistent posters) 35%, Company Pages 25%.
- **Meltwater, 2026.** LinkedIn citation share grew **26% across models over four weeks**; LinkedIn ranks top-5 cited domain in most major B2B categories (#1 AI & Data Science, #1 Marketing, #2 Leadership, #3 Technology & SaaS, #4 Healthcare, #5 Energy).
- **Semrush, 2026.** LinkedIn content scores **0.57-0.60 semantic similarity** in AI answers: when a model cites LinkedIn it tends to preserve the original phrasing rather than dilute it.
- **Ahrefs, Jun 2026.** `linkedin.com/posts` draws ~**8 million weekly organic visits**.
- **6sense, 2025.** **94% of B2B buyers** use generative AI in research; average B2B buying cycle compressed from **11.3 months (2024) to 10.1 months (2025)**.
- **Forrester, 2026 State of Business Buying.** Average B2B buying group: **13 stakeholders and 9 external influencers**, often doubling when AI is in the process.
- **eMarketer, 2026.** **88% of VP/CMO-level leaders** are asking about AI visibility, while only **34% of B2B tech marketers** feel prepared and **51%** cite limited AEO knowledge as the barrier.

### LinkedIn-internal figures (directional, single-vendor, unaudited)

- Articles account for ~**60% of LinkedIn content citations**, posts for ~**40%**. **Checked against our own corpus on 17 Oct 2026, and it holds, more strongly** (see below).

### Our measurement: which LinkedIn pages the engines cite (17 Oct 2026)

`raw_citations` in `audit_responses`, last 60 days, every client and study, 8 engines (API and app surfaces). Only URLs on `linkedin.com`, classified by path. "Cited" = the URL appears in the answer, not only in the search panel.

| LinkedIn page type | Path | Cited | Share of cited |
|---|---|---|---|
| Article | `/pulse/` | 441 | **47%** |
| Company Page | `/company/` | 164 | **17%** |
| Feed post | `/posts/`, `/feed/update/` | 164 | **17%** |
| Job listing | `/jobs/` | 75 | 8% |
| Personal profile | `/in/` | 66 | 7% |
| Learning and other | | 37 | 4% |

- **Articles against posts: 73% to 27%** (441 to 164), against LinkedIn's own 60/40. Same direction, wider gap: the article is the format that carries a brand into an answer.
- **The Company Page is cited as often as feed posts.** This is not in the LinkedIn guide, which pushes people over Pages (Meltwater's 75/25). The two are compatible: Meltwater counts who AUTHORED the cited content, we count which URL was cited, and a Company Page URL is cited as a description of the company (services, sector, size), which is entity work (dimension 3) and not content cadence.
- **A feed post's URL carries its opening words**, or its first hashtags when it opens with them (`linkedin.com/posts/name_opening-words-activity-...`): verified on the cited URLs, e.g. `a-messina_seo-aeo-e-geo-não-são-a-mesma-coisa`. Opening a post with the question it answers puts that question in the URL the engine reads.
- **Population.** Portuguese B2B and consumer prompt sets (the clients and the Radar sectors). linkedin.com is 1.4-2.0% of all citations for B2B clients and under 0.5% elsewhere (table above): this is the split INSIDE that slice, not a reason to raise LinkedIn's priority for a retail client.
- LinkedIn's own marketing sites saw non-branded search traffic fall **up to 60%**.
- Six-fold engagement lift when employees were activated as creators.

### What it does NOT change

The measurement chapter proposes exactly the metric set this product already computes (prompt volume, share of voice, brand mentions, citations, citation rank, sentiment) and names Meltwater, Profound and Semrush as the tools. **Nothing in it revises a formula in `metrics.md`.** Its own closing caveat is the honest one and is worth repeating to clients: *"Don't fall for universal best practices. What works for one brand might not work for yours."*

---

## 54. Tráfego e conversão de IA vs Google orgânico: três estudos (22 Out 2026)

Fonte de agregação: [SE Roundtable, 22 Out 2026](https://www.seroundtable.com/ai-search-studies-42359.html) (secundária); estudos de terceiros, não auditados.

- **Marie Haynes, "GEO is a distraction"** ([link](https://www.mariehaynes.com/geo-is-a-distraction/)): 100 sites, 12 meses de GA4, mais de 145 milhões de sessões. Sessões do ChatGPT = 0,62% das do Google orgânico; conversão 13,8% vs 3,02%; o Google gerou 96,5% das conversões e 27x mais que todos os LLMs juntos.
- **SEO Works** ([link](https://www.seoworks.co.uk/downloads/ai-referral-traffic-benchmark/)): amostra não indicada. Orgânico entrega 39x mais tráfego que assistentes de IA; por cada 100 conversões orgânicas, 3,2 vêm de referrals de IA.
- **Kevin Indig, Growth Memo** ([link](https://www.growth-memo.com/p/does-ai-drive-more-direct-traffic)): 12 sites. Sem relação fiável entre visibilidade em IA e tráfego direto ou de marca; efeito em páginas long-tail "ainda não detetável".

Caveats: o GPT-6 abre links sem UTM nem referrer (ver metrics.md), pelo que o referral de IA está subestimado em GA4; a conclusão dos autores ("não investir") não decorre dos dados, que só dizem que o volume direto é pequeno.

## 55. Ahrefs: AI Overviews e CTR em França, três meses depois (26 Nov 2026)

Fonte: [Ahrefs, 26 Nov 2026](https://ahrefs.com/blog/ai-overviews-ctr-france/) (leitura direta, 27 Nov 2026).

- **Amostra.** 31 612 palavras-chave francesas, das quais 7 726 com AI Overview; Junho a Outubro de 2026. O AIO chegou a França a 22 Jul 2026, o que dá um antes e um depois no mesmo mercado.
- **Método.** As palavras-chave sem AIO servem de linha de base para estimar o CTR que as outras teriam tido; o efeito líquido é a diferença entre o observado e esse esperado, com impressões assumidas constantes.
- **Resultado.** Efeito líquido de **-24,4%** no CTR das palavras-chave com AIO (bruto -22,4%; o grupo sem AIO subiu 2,6%). Na posição 1: de 11,06% para 8,69% com AIO (-21,4% bruto), contra 11,78% sem AIO, **-26,2% líquido** (Junho a Setembro).
- **Porque interessa a Portugal.** É a medição mais próxima de um mercado europeu de língua não inglesa com data de chegada conhecida, e o número é menos de metade do -58% da Ahrefs para os EUA (§2), que mede outra coisa (CTR da página no topo, AIO maduro). Para estimar o efeito num cliente português, usar este intervalo e não o americano.
- **Caveats.** Os autores chamam-lhe "a rough estimate", pedem que se use "to prioritize, not to forecast"; não indicam número de cliques; a janela é de três meses depois da chegada, e o efeito nos EUA cresceu com a penetração do AIO.

## 56. GEOHunter: uma rede paga de GEO medida em nove motores (19 Nov 2026)

Fonte: Tang, Wang, Li, Shivakumar, Meng, Tian, *GEOHunter: Mapping a Generative Engine Optimization Network in the Wild*, [arXiv 2611.26564](https://arxiv.org/abs/2611.26564) (pré-publicação, não revista por pares).

- **O que mediram.** Uma operação que vende colocação em respostas de IA publicando artigos promocionais (listicles) em três grandes plataformas chinesas de conteúdo de utilizador: 1 985 contas, 466 357 colocações inferidas, campanhas coordenadas de vários meses.
- **Resultado.** Em nove motores dos EUA e da China, a rede responde por **4,5% a 20%** das páginas citadas recuperáveis, conforme o critério de atribuição; em oito motores os clientes da rede aparecem em 52% das respostas, contra 68% dos líderes de categoria.
- **O que explica.** Os motores leem conteúdo de utilizador e listicles como prova, e uma rede de contas consegue pôr-se na lista de fontes à escala; os autores concluem que defesas ao nível do conteúdo não chegam e que são precisos sinais de conta e de plataforma. Conjugado com a política de spam da Google desde Jun 2026 e com o §46 (auto-promoção), o risco de uma tática destas é o motor aprender a descontá-la.
- **Caveats.** Mercado chinês e plataformas chinesas; pré-publicação; o intervalo largo depende da definição de atribuição.

## 57. Google: cliques das funcionalidades de IA e Favoritos, números da própria Google (1 Dez 2026)

Fontes: [blog.google, 1 Dez 2026](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/) e [Search Central, 1 Dez 2026](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation) (leitura direta, 2 Dez 2026).

- **Novos visitantes.** "Nearly a third" dos cliques vindos das funcionalidades de IA da Pesquisa vão para um site que o utilizador não tinha visitado a partir da Pesquisa no último ano.
- **CTR.** Entre os sites com impressões diárias nas funcionalidades de IA, **50%** têm CTR mais alto nessas funcionalidades do que na Pesquisa em geral.
- **Favoritos.** O uso das Preferred Sources cresceu mais de **7x** em 2026 e os utilizadores têm **2x** mais probabilidade de clicar nesses sites.
- **Consultas.** A pesquisa média no AI Mode tem o triplo do comprimento de uma pesquisa tradicional; **1 em 5** pesquisas no AI Mode a nível global usa voz, imagens ou documentos.
- **Porque interessa.** São os primeiros números da Google sobre cliques das funcionalidades de IA, no mesmo dia em que o Search Console passa a mostrá-los (metrics.md §5). Com os dados de cada cliente, deixa de ser preciso citar estudos de terceiros para estimar o CTR do AIO num site concreto.
- **Caveats.** Números do fornecedor, sem amostra nem método publicados; "50% dos sites" não diz nada sobre o volume de cliques perdidos (ver §55, Ahrefs França, -24,4% líquido); servem para enquadrar, não para prometer.


## 58. Ahrefs: como se é citado pelo ChatGPT, páginas citadas contra ignoradas (8 Dez 2026)

Fonte: [Ahrefs, 8 Dez 2026](https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/) (Louise Linehan; leitura direta, 9 Dez 2026). Junta várias análises com amostras diferentes.

- **Citadas contra ignoradas.** ~760 perguntas, ~3 mil páginas, GPT-6 Luna, Out a Nov 2026: respondem à pergunta 54% das citadas contra 22% das ignoradas; melhor resposta da lista citada 71% das vezes contra 48% da página média; atualizadas nos últimos 12 meses 64% contra 50%; "2026" no título 86% contra 70% (sub-amostra de ~1 em 6 páginas).
- **Não separou.** Resposta no topo da página (25% contra 27% nos primeiros 10% do texto); schema (+2,2% de citações em 1 885 páginas, não significativo).
- **Marca.** Em 4 000 perguntas sobre marcas (Out 2026), 83% das respostas citam o site da própria marca e 70% citam-no em primeiro.
- **Páginas novas.** ~220 mil páginas em inglês seguidas 220 dias: 0,87% citadas pelo ChatGPT (mediana 76 dias) contra 6,26% no top 100 da Google (mediana 28 dias).
- **Volatilidade.** 59% das citações desaparecem no dia seguinte; ~75% das perdidas voltam em 20 dias.
- **Rastreio.** ~770 sites, Abr a Out 2026: Googlebot com ~10x os pedidos do OAI-SearchBot (862 M contra 83 M), ~2,9x os três robôs da OpenAI juntos; 5,54% de ~140 M sites bloqueiam o OAI-SearchBot; 97% dos llms.txt sem nenhum pedido num mês (137 210 sites).
- **Caveats.** Correlacional; mercado e língua quase nunca indicados (páginas novas só em inglês); a Ahrefs vende o Brand Radar que mede isto.

## 59. SparkToro: tráfego escuro no GA4, 22 plataformas (Dez 2026)

Fonte: Dark Traffic Study 2026 da SparkToro (Amanda Natividad, com Steve Lamar da Really Good Data), lido no original a 15 Dez 2026; resumo em [Search Engine Journal, 14 Dez 2026](https://www.searchenginejournal.com/dark-traffic-test-ga4-claude-slack-vimeo/601568/).

- **Desenho.** ~250 a 300 voluntários clicaram em links de 22 plataformas para URLs únicos de um só domínio de teste, sem UTM; o servidor registou 2 302 carregamentos e o GA4 1 861 sessões.
- **Resultado.** O GA4 atribuiu bem 1 465 sessões (78,7%); 396 (21,3%) ficaram em direto ou desconhecido. Claude: 0 de 63 sessões atribuídas. Perplexity: 57 de 62. ChatGPT: 78 de 87. Vimeo, Twitch e Slack: zero.
- **O que explica.** O clique vindo de uma resposta do Claude não leva referência que o GA4 reconheça: o tráfego desse motor aparece como direto, e um relatório de fontes do GA4 subestima-o por inteiro. Um segundo teste publicado no mesmo dia (Andre Alpar, [SEJ](https://www.searchenginejournal.com/the-tracking-gaps-and-pitfalls-of-geo-ga4-missed-18-of-24-clicks-from-ai-assistants/599199/)) contou 6 de 24 cliques de assistentes de IA como tráfego de IA e 18 como direto.
- **Caveats.** Amostra de voluntários, um só domínio, sem mercado nem dispositivo controlados; a SparkToro vende ferramentas de pesquisa de audiências. Os números por motor têm dezenas de sessões, não centenas.

## 60. Chrome: sites feitos em plataformas de vibe coding e Core Web Vitals (Set 2026)

Fonte: palestra de Annie Sullivan (engenheira do Chrome) na performance.now(), Amesterdão, Nov 2026, vídeo publicado a 11 Dez; resumo em [Search Engine Journal, 14 Dez 2026](https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/).

- **Amostra.** Dados CrUX de Android, Setembro de 2026: 51 863 sites feitos em Lovable, Base44, Manus, v0, Bolt e Replit contra 50 500 sites com tráfego comparável.
- **Resultado.** Passam os três limiares "good" 18,8% dos sites destas plataformas contra 52,1% dos outros. LCP médio (p75) 3 697 ms contra 2 415 ms; INP médio 228 ms contra 149 ms.
- **O que explica.** 52,3% destes sites montam a página no navegador (contra 15,0% dos outros) e 73% usam React, Tailwind e shadcn/ui ou Radix juntos. Os 933 que eram estáticos, com a imagem principal no HTML sem lazy load e menos de 300 KB de JavaScript na página inicial, tiveram LCP médio de 2 317 ms, melhor do que o grupo de comparação. Classificados pelo Gemini, 89% podiam ser HTML estático ou de várias páginas.
- **Caveats.** Só Android e só CrUX (sites com tráfego suficiente); o grupo das plataformas pode incluir sites que não foram gerados por IA.

## 61. Lily Ray: o que o AI Overviews liga em 64 pesquisas de software B2B (Jun contra Dez 2026)

Fonte: Lily Ray (Algorythmic) com dados da DataForSEO, publicado no X a 15 ou 16 Dez 2026; resumo em [Search Engine Journal, 16 Dez 2026](https://www.searchenginejournal.com/google-ai-overviews-linked-product-pages-ahead-of-lists-in-64-searches/601815/).

- **Desenho.** As mesmas 64 pesquisas "best ... software" nos EUA, todas com AI Overview em Junho e em Dezembro; 717 páginas ligadas em Junho, 794 em Dezembro, contadas uma vez por resposta.
- **Resultado.** Listas "melhores de" com o produto da própria editora: 37% em Junho, 2% em Dezembro. Páginas de produto e homepages do fornecedor: 12% para 45%, acima de todas as listas juntas.
- **O que explica.** O AIO passou a ligar o nome do produto diretamente ao site do fornecedor (ver frameworks.md §5). A Google (Rajan Patel) confirmou "lots of changes" ao longo do ano, sem comentar os números.
- **Caveats.** Amostra pequena, EUA e inglês, só software; metodologia num post e não num estudo; links por nome de produto contados como página de produto.

## 62. Cloudflare Radar 2026: robôs de pesquisa, treino e agentes (Jan a Nov 2026)

Fonte: [Cloudflare Radar 2026 Year in Review](https://blog.cloudflare.com/radar-2026-year-in-review/), lido no original a 17 Dez 2026.

- **Robôs e pessoas.** Cerca de três em cada cinco pedidos de HTML na rede da Cloudflare vieram de robôs em 2026; o tráfego humano também cresceu.
- **Por finalidade.** Os robôs de pesquisa triplicaram a fatia do tráfego de robôs verificados: cerca de 19% em Novembro, contra cerca de 18% dos robôs de treino de IA. Os de treino ultrapassaram o Googlebot em Fevereiro; em Novembro a pesquisa voltou à frente.
- **Por operador.** A Google continua a ser o maior, mas desceu de 37% em Janeiro para 26% em Novembro, com subida da Meta e da Anthropic. Nos agentes de IA (pedidos a mando de um utilizador), o Claude passou o ChatGPT em Setembro e fechou o ano com 50% dos pedidos em média no quarto trimestre.
- **Caveats.** Só robôs verificados pela Cloudflare e só a rede dela; o Googlebot conta como categoria própria por servir pesquisa e treino; a Cloudflare vende a gestão destes robôs.

## Deck Builder core stats

> **Cross-repo contract.** Consumido por `destaque-ai-deck-builder` (`src/lib/skill/benchmarks.ts` → `loadCoreBenchmarks`) pelos slides do deck público: o Slide 03 usa os 3 primeiros como headline; os Slides 05 (`aio_top10_share`) e 10b (`b2b_ai_answer`) procuram a linha por `key`. Mesma lógica do `## Deck Builder API mappings` em `models.md`: tabela parseável, fonte única. Princípio SINAL: nenhuma estatística sem fonte. Atualizar uma linha aqui propaga ao deck em ≤1h (cache TTL do loader), sem deploy. As `caption` são client-facing → PT-PT. Se a tabela faltar ou tiver menos de 3 linhas válidas, o deck-builder cai para o fallback hardcoded. Adicionar uma linha aqui é seguro; mudar o cabeçalho da tabela parte o parser: ver INTERFACES.md.

| key | value | caption | source | url | date |
|---|---|---|---|---|---|
| `b2b_ai_answer` | 82% | das pesquisas em tech B2B já acionam uma resposta de IA | BrightEdge, 2026 (36% → 82% em 12 meses) | https://www.brightedge.com/resources/weekly-ai-search-insights/ai-overviews-one-year-presence-size-citing | 2026-02-01 |
| `aio_click_share` | ~1% | dos utilizadores clica numa fonte dentro de uma AI Overview | Pew Research, Jul 2025 (CTR 8% vs 15%) | https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/ | 2025-07-22 |
| `cited_brand_clicks` | 35% | mais cliques orgânicos para marcas citadas em respostas de IA | Seer Interactive, 2026 (2,43 mil milhões de impressões) | https://www.seerinteractive.com/insights | 2026-01-01 |
| `aio_top10_share` | 38% | das citações em AI Overviews vêm de URLs no top-10 orgânico | Ahrefs, Mar 2026 (863 mil SERPs, 4 milhões de URLs) | https://ahrefs.com/blog/ai-overview-citations-top-10/ | 2026-03-02 |

Cada linha cruza com a secção detalhada acima: `b2b_ai_answer` → §5 (BrightEdge presence), `aio_click_share` → §1 (Pew click behaviour), `cited_brand_clicks` → §13 (Seer CTR recovery), `aio_top10_share` → §36 (Ahrefs, Mar 2026; até 10 Set 2026 apontava para §6, BrightEdge 2025, 54%: a amostra da Ahrefs é dez vezes maior e um ano mais recente, e o número é o que o deck diz hoje). Não adicionar stats da §18 (não verificados).

---

## Maintenance

Public benchmark studies are released monthly. The `daily-agent/news-feed.md` carries the running record. Update this file when:
- A new study with >50k sample published by Pew, Ahrefs, BrightEdge, Semrush, Similarweb, or peer-reviewed academic source.
- A previously-cited number is materially revised or retracted.
- A new first-party telemetry feature ships from a major engine (Bing AI Performance was the last one, Feb 2026).

Last refresh: 15 Dec 2026 (§59: SparkToro dark traffic in GA4, Claude 0 of 63 sessions attributed; §60: Chrome CrUX, vibe-coded sites pass Core Web Vitals 18.8% vs 52.1%). Previous: 9 Dec 2026 (§58: Ahrefs, ChatGPT cited vs skipped pages, 54% vs 22% answer the question, 59% of citations gone next day). Previous: 27 Nov 2026 (§55: Ahrefs France AIO CTR, net -24.4%; §56: GEOHunter paid GEO network, 4.5-20% of cited pages). Previous: 17 Oct 2026 (§53: our own split of cited LinkedIn URLs by page type, articles 73% against posts 27%, Company Pages as cited as posts). Previous: 1 Oct 2026 (added §53, LinkedIn's own B2B AI-search guide: kept for the Profound time-to-citation curve and the Meltwater profile-vs-Page split, and filed WITH our own measurement showing linkedin.com is 1.4-2.0% of citations for PT B2B clients and under 0.5% elsewhere, against the document's "#1 most-cited domain" headline). Previous: 13 Sep 2026 (added §49, Uberall multi-location AI-mentions study, review volume outpredicts star rating across verticals/models). Previous: 12 Sep 2026 (added §48, Zatuchin per-entity citation-concentration preprint, absorbed from the 2026-07-08 news-feed entry immediately before it fell out of the 60-day truncation window). Previous: 11 Sep 2026 (added §46, Ahrefs self-promotional-content experiment, and §47, Varga per-entity hallucination-rate preprint, both absorbed from the 2026-07-07 news-feed entry immediately before it fell out of the 60-day truncation window). Previous: 8 Sep 2026 (added §43, SE Ranking study on AI Mode ads not buying organic citation/ranking, absorbed from the 2026-09-08 news-feed entry; added §44, Agarwal &amp; Sen SSRN field study on AI Overviews click loss, absorbed from the 2026-07-05 news-feed entry before it fell out of the 60-day truncation window). Previous: 7 Sep 2026 (added §41, Fractl/SEL 1-million-keywords redistributed-demand study, absorbed from the 2026-07-04 news-feed entry before it fell out of the 60-day truncation window; added §42, SEJ/Bocconi study on AI search growing without displacing Google audience; extended §39 with the Semrush "85% of categories contestable" figure from the same source article). Previous: 6 Sep 2026 (added §39-40, Semrush AI-visibility/conversion study and Ten Speed/Peec AI B2B evaluation-stage citation study, both from the 2026-09-06 news-feed entry). Previous to that: 5 Sep 2026 (added §38, absorbed from the 2026-07-02 news-feed entry before it fell out of the 60-day truncation window). Previous to that: 29 Aug 2026 (added §36-37, absorbed from the 2026-06-26 news-feed entry).
