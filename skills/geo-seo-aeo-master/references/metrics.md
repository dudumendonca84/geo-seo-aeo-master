# Metrics and measurement: May 2026

Reference for `geo-seo-aeo-master`. Definitions, formulas, measurement methods and **honest caveats** for the metrics that actually matter in GEO/AEO/SEO work. Methodology disputes are noted in line: different tools measure these metrics differently and the absolute numbers are not directly comparable across vendors.

---

## Per-response why (`why`): required in analyze_response

Every analysed response carries a 1-2 sentence explanation, in the
client's language, of why the engine cited whom it cited. One rule:
**only evidence present in that row**: the cited sources (who appears
in them, who does not), the mode (knowledge = model memory; augmented =
what live search returned), who is mentioned, and what the text says.
Never guess the model's internal mechanism; when the row has no
evidence that explains the choice, the `why` says exactly that. This is
what separates an explanation from a horoscope: and it is the honest
version of the "ask the AI why" features the market sells.

**When the `why` gives a number of sources, it counts distinct sites, not
links** («o seu site está entre os 10 sites citados», never «entre as 19
fontes» when those 19 links come from 10 sites). The report shows the
same row with the count of distinct sites next to it, so a links count
reads as a contradiction (Hospital da Luz report, 11 Nov 2026: «19
fontes» beside «1 de 10»). Subdomains of one brand are one site.

## 1. Citation rate / share of citations

**Definition.** Percentage of LLM responses, for a defined prompt set, that include a citation (clickable source link or footnote) pointing to the target domain. Distinct from "mention": a citation requires an explicit source reference.

**Measurement.** Run a fixed prompt set against target engines (ChatGPT, Perplexity, Google AIO/AI Mode, Copilot, Gemini, Claude) on a recurring schedule; parse response objects for citation arrays; compute `cited_responses / total_responses`. Tools: Profound, Peec AI, Otterly, Ahrefs Brand Radar, Semrush AI Toolkit.

**Caveats.**
- Engines surface citations inconsistently. ChatGPT enables web search on only **~34.5%** of queries (Semrush clickstream, Feb 2026, [link](https://www.semrush.com/blog/chatgpt-search-insights/)). A brand can be referenced via training-data recall with no citation at all.
- Methodology variations: per-response vs. per-citation-slot, deduplication of domain vs. URL, whether internal "thinking" citations count.
- Citation density varies by engine (ChatGPT ~7.9 cit/answer vs Perplexity ~21.9, Profound). Citation **rate** is not citation **count**.

---

## 2. Brand mention rate

**Definition.** Percentage of responses where the brand name (or a defined alias list) appears in the answer text, regardless of whether the source is cited.

**Measurement.** Regex / NER pass on the response body, normalised for case and aliases. Profound, Peec, Otterly and Ahrefs Brand Radar all distinguish "mentioned" from "cited".

**Caveats.**
- Ambiguous brand names (common dictionary words) inflate counts.
- Ahrefs' ~75,000-brand analysis found brand mentions correlate with AI Overview presence ~3× more strongly than backlinks ([Ahrefs](https://ahrefs.com/blog/llm-citations/)). Correlational. Ahrefs benefits commercially from "branded signal matters" narrative: read as directional.

---

## 3. Share of Voice (SoV) in LLMs

**Definition.** Brand mentions (or citations) as a share of the total competitor set's mentions across a defined prompt universe.

**Formula.**
```
SoV = brand_mentions / Σ(brand_mentions + competitor_mentions)
```
across the prompt set. Some tools weight by response position (à la Princeton's PAWC, see §10).

**Convenção destaque.ai.** Nos produtos destaque.ai, o conjunto de marcas do denominador restringe-se ao **cliente + concorrentes diretos (peers)**: marcas adjacentes (seguradoras, plataformas, consultoras de outra categoria) ficam fora. A conta é a **contagem comum**, a fórmula acima tal como está escrita:

```
SoV(marca) = menções da marca / Σ menções das marcas seguidas (cliente + peers)
```

sobre as respostas mensuráveis e não branded, com **cada marca contada no máximo uma vez por resposta**. Uma resposta que não nomeia nenhuma marca do conjunto não soma nada a nenhum dos lados. As partilhas de todas as marcas somam 100%. Presença do cliente pela flag `cited` do analisador, presença dos peers por `competitors_mentioned` normalizado (sem acentos). Implementação oficial: `contagemComum` e `computeShareOfVoice(rows, clientName, peerNames)` no Tracker; a partilha de cada concorrente sai de `sovPorMarca`, pela mesma contagem. Um SoV sobre todas as marcas extraídas é outra métrica e deve ser rotulado como tal.

**Caveats.**
- **Highly sensitive to prompt-list choice.** Two tools with different default prompts produce different SoV for the same brand.
- Profound publishes pre-defined per-industry prompt sets; Peec and Otterly require user-defined prompts.
- For a Portuguese B2B SaaS context the competitor list must cover both Portuguese-named and English-named entities for the same product category, since LLMs often default to English-language sources.

---

## 3b. Share of Recommendation (SoR)

**Definition (destaque.ai, 31 Aug 2026).** Of the CHOICES the engines make in a category, how many are the brand's. A mention can be one name in a list of ten; a recommendation is the engine singling the brand out above the others it names.

**What counts as a choice** (fixed in writing before re-reading 616 answers in "Um mapa das empresas de Portugal"; full text in `destaque-ai-tracker/routines/tracker-brain.md`): a place in an order, a verdict on a single named criterion, or the closing sentence. Belonging to a set ("os três grandes") is not a choice; a niche superlative ("líder mundial em cortiça") is not either. In doubt, it is not.

**Formula.** Same convention as SoV, on purpose: the pooled count. `SoR(brand) = choices of the brand / Σ choices of the tracked brands (client + peers)`, over judged, non-branded answers, each brand counted at most once per answer. An answer that chooses nobody adds nothing to either side and does not lower anyone's number. Judged answers with nobody chosen → `null`, not zero.

Companion metric, **recommendation rate** = brand's choices / answers that NAME the brand: "when I appear, am I the answer or the scenery". A brand can have a low SoR from being rarely named and convert very well; the action that asks for is a different one.

**`null` is not zero.** Everything measured before 31 Aug 2026 has no choice judgement and stays `null`. Implementation: `computeShareOfRecommendation` and `computeRecommendationRate` in the Tracker; per-competitor counts live on the same `competitor_sov` row (migration 0095).

---

## 4. Position 0 / featured snippet rate

**Definition.** Share of queries where the brand wins the classic featured snippet box (still tracked in Search Console as position 1.0 in the "Web" search type).

**Relevance in 2026.** Diminished but not dead. AI Overviews now appear on ~50% of queries (BrightEdge, [link](https://www.brightedge.com/resources/weekly-ai-search-insights/ai-overviews-one-year-presence-size-citing)); the remaining ~50% still resolve to classic SERP where featured snippets matter. Snippet eligibility also correlates with AIO citation, since AIO pulls 54% of citations from organic top-10 (BrightEdge, [link](https://www.brightedge.com/resources/weekly-ai-search-insights/rank-overlap-after-16-months-of-aio)).

**Caveat.** Google does not separate snippet impressions from regular position-1 impressions in GSC.

---

## 5. AI Overview impression rate (Google)

**Definition.** Share of impressions in Search Console attributable to the brand appearing as a cited source inside an AI Overview / AI Mode response.

**Measurement (May 2026).** GSC does **not** allow filtering by AI Overview / AI Mode. AIO and AI Mode clicks/impressions are folded into the "Web" search type aggregate ([Search Engine Land](https://searchengineland.com/google-ai-mode-traffic-data-search-console-457076)). The only practical proxy: compare impression deltas pre/post AIO rollout per keyword (noisy).

**Update (Jun 2026).** Google launched a dedicated "Search Generative AI performance" report in Search Console ([Google Search Central Blog](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports), 3 Jun 2026), giving a real filtered view: impressions by page/country/device/date inside AI Overviews, AI Mode and generative Discover. Still no click, CTR or query data, and rollout expanded from an initial UK-only subset through June to more markets (US, India, Switzerland reported by late Jun). Applies to AIO/AI Mode only: Gemini standalone still has no equivalent report ([Search Engine Land](https://searchengineland.com/measure-brand-visibility-gemini-484116), 3 Aug 2026). The pre/post impression-delta proxy above remains the fallback for click-level or Gemini-standalone estimates.

December 2025: GSC added natural-language report configuration ([Google blog](https://developers.google.com/search/blog/2025/12/ai-powered-configuration)). UI improvement, no new metric.

**Known data quality issue.** Google disclosed in a changelog (3 April 2026) that GSC over-reported impressions from **13 May 2025** through early April 2026. Any YoY analysis crossing that window is contaminated. Annotate dashboards.

**Known data quality issue (2).** A second, separate bug hit the "Search Generative AI performance" report specifically: impressions under-reported for data from **13 Aug 2026** onward. John Mueller confirmed it as a logging-only issue, not a real AI-visibility drop ([Search Engine Land](https://searchengineland.com/google-search-console-generative-ai-performance-report-in-search-data-bug-485215), [Search Engine Roundtable](https://www.seroundtable.com/google-search-console-performance-reports-drop-41884.html), ~17-20 Aug 2026: verified via `WebSearch` cross-corroboration, `WebFetch` to the primary sources blocked by this session's network proxy). Any client showing a sudden AI-citation-impression drop starting mid-Aug 2026 should be checked against this before being read as a real change; no fix-confirmed date found yet.

**Update (31 Aug 2026): global rollout complete.** The phased rollout that began in June reached all sites worldwide: both the "Search Generative AI performance" report and the paired "Search generative AI control" (the property-level opt-out, see also `models.md` § Google Search Console) are now available in every Search Console property, not just the earlier UK/US/India/Switzerland subset ([Search Engine Land](https://searchengineland.com/google-search-console-ai-performance-reports-and-search-generative-ai-control-rolling-out-globally-486269), [Search Engine Journal](https://www.searchenginejournal.com/google-search-console-ai-reports-rolled-out-worldwide/587836/)). No change to the report's scope (still impressions only, no clicks/CTR/query data, still no equivalent for Gemini standalone). Practical effect for audits: every client property, including PT-only ones, now has this baseline available: stop treating its absence as a reason to skip the AI-impressions check in onboarding.

**Update (1 Dec 2026): clicks, CTR and query groups.** Google added four things to Search Console ([Google Search Central Blog](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), 1 Dec 2026, read directly): (1) **clicks and average CTR** in the Search generative AI performance reports (Search results, which covers AI Overviews and AI Mode, and Discover), live for sites globally from 1 Dec; (2) a **generative AI features card** in the Insights report with semantically grouped query groups (top, trending up, trending down), each with impressions and **impression share**, defined as the percentage of generative AI responses for that query group that included at least one link to the property, shown only as a five-step band (0-20% ... 80-100%) and only for groups above 100 impressions; individual AI queries are not exposed, for privacy; rolling out gradually to "a global subset of properties"; (3) the same AI reports for verified platform properties (YouTube, Instagram, TikTok, X); (4) **property groups**, an automatic cross-property overview for accounts with at least two related verified properties including one platform property, also a gradual rollout. Google's own figures in the companion post ([blog.google](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/), 1 Dec 2026): nearly a third of clicks from Search AI features go to a site the user had not visited from Search in the past year; among sites with daily AI-feature impressions, 50% see a higher CTR from those features than from Search overall (vendor-reported, no methodology). The post does not mention the Search Analytics API, so assume the AI metrics are UI-only until the API documentation says otherwise. Practical effect: the AIO/AI Mode click baseline is now first-party for every client property, including PT-only ones; impression share by query group is the first first-party share-of-voice number Google publishes, but its bands are coarse (20 points) and its groups are Google's, not the client's prompt set, so it complements a prompt-level tracker rather than replacing it. The third-party workaround below stays for query-level detail and for Gemini standalone, which still has no report.

**Update (9 Dec 2026): AI data in the Search Analytics API.** `searchanalytics.query` accepts an optional `scope` parameter; `scope: generativeAi` returns clicks, impressions and CTR from generative AI features (AI Overviews and AI Mode in Search, generative Discover) for the `web`, `webMultimodal` and `discover` search types, with history back to 18 May 2026 and the same dimensions and filters as the UI reports (e.g. `page`); no average position and no query-level breakdown; a property with no AI impressions in the period returns no rows; existing integrations keep working unchanged. Platform properties (YouTube, Instagram, TikTok, X) become readable through the API (`sc-creator-profile:` prefix, `platformProperty` object) and enter the BigQuery bulk export ([Google Search Central Blog](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms), 9 Dec 2026, read directly). The post does not mention query groups or impression share, so treat those as UI-only. Practical effect: the AIO/AI Mode click baseline can now be pulled automatically per page, without manual exports; the third-party workaround below stays for query-level detail and Gemini standalone.

**Update (10 Dec 2026): the same AI data in Google Analytics.** With a linked Search Console property, GA4 shows the generative AI performance metrics (impressions, clicks, CTR for AI Overviews and AI Mode) in the Search Console collection, with page, country and device as dimensions and data from 18 May 2026; the AI metrics stay separate from GA metrics such as sessions or active users and are not joined to them; rollout may still be in progress ([Google Analytics Help, release notes](https://support.google.com/analytics/answer/9164320#12102026) and [setup](https://support.google.com/analytics/answer/19061024), 10 Dec 2026; via Search Engine Roundtable). Practical effect: a client without API work can see the AI click baseline next to its analytics, but the AI click still cannot be followed into a session or conversion in GA.

**Practical workaround.** Pair GSC keyword-level impressions with a third-party AIO presence checker (Profound, SerpAPI) to derive an indicative AIO impression share.

---

## 6. AI-attributed traffic

**Definition.** Sessions originating from an LLM interface: chatgpt.com, perplexity.ai, copilot.microsoft.com, gemini.google.com, claude.ai, you.com.

**Measurement (GA4).** Captures these as referral traffic when the Referer header survives. As of June 2025, ChatGPT began appending `utm_source=chatgpt.com` to citation links ([MarTech](https://martech.org/how-ga4-records-traffic-from-perplexity-comet-and-chatgpt-atlas/)).

**Recommended GA4 setup.** Custom channel group "AI" with regex:
```
^(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|you\.com|atlas\.openai\.com)
```

**Significant attribution loss (all under-counts):**
1. Copy-paste of URLs from chat → direct traffic.
2. Mobile app referrals strip Referer.
3. ChatGPT Atlas and some agentic browsers mask origin.
4. UTM tagging in ChatGPT only began June 2025 and only on cited links.
5. From ~Oct 9 2026 (GPT-6), ChatGPT links reportedly open without `utm_source=chatgpt.com` and without a referrer: Adobe's Cedric Huesler measured ~500 pages (ChatGPT ≥5% of visits, Oct 9–13 vs prior week): ChatGPT visits -31k/day, direct +26k/day; unclear if intentional ([SE Roundtable, 14 Oct 2026](https://www.seroundtable.com/utm-parameters-missing-chatgpt-42299.html), secondary). Treat a ChatGPT drop with a direct rise as misattribution before concluding lost visibility. **Resolved (checked 15 Nov 2026):** it was a bug; links carry `utm_source=chatgpt.com` again since ~16 Oct 2026 ([Search Engine Land](https://searchengineland.com/chatgpt-appears-to-drop-utm-tracking-making-ai-referral-traffic-harder-to-measure-496552), secondary). The 9 to 16 Oct window stays misattributed in GA4: annotate it, and read ChatGPT and Direct together for those days.
6. Edge's Copilot sidebar navigates without producing a conventional Referer (handled inside browser chrome).
7. Google AI Overviews and AI Mode clicks land in GA4 as `google / organic` and in Search Console under the "Web" search type, mixed with classic results; since 1 Dec 2026 the Search Console generative AI report shows their clicks, impressions and CTR (by page, country, device and date, no queries), in the UI and, since 9 Dec 2026, in the Search Analytics API (`scope: generativeAi`, no queries, no position; [Search Central](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)). In GA4 they still cannot be separated from organic search. Exceção só no Reino Unido: a Google acrescenta `googsrc=ai-uk` ao URL dos links orgânicos clicados nas funcionalidades de IA generativa, o que os separa em GA4 e nos registos; não se aplica a Portugal nem a anúncios, e a própria Google diz que é só parte desse tráfego ([Identify Google Search traffic, atualizado 1 Dez 2026](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic), leitura direta 4 Dez 2026).
8. A mention without a link (the answer names the brand but does not cite its site) can only convert through a later branded search or a typed URL, which GA4 files as organic branded or direct, never as AI.
9. Claude clicks arrive as direct: in SparkToro's controlled Dark Traffic Study 2026 (22 platforms, unique URLs, no UTM; 1,861 GA4 sessions), GA4 credited Claude for 0 of 63 sessions, against Perplexity 57 of 62 and ChatGPT 78 of 87 (see benchmarks.md §59; [SEJ, 14 Dec 2026](https://www.searchenginejournal.com/dark-traffic-test-ga4-claude-slack-vimeo/601568/)). A GA4 report showing no Claude traffic says nothing about Claude visibility; read Claude through citation measurement and server logs (`Claude-User`).

**Net effect.** GA4 AI-referral counts are a **lower bound**. Expect 30-60% under-reporting relative to true AI-driven visits (no rigorous public measurement of the gap; this is order-of-magnitude vendor consensus, treat with appropriate scepticism).

---

## 7. Sentiment in LLM responses

**Definition.** Polarity (positive / neutral / negative) of statements about the brand inside LLM outputs.

**Measurement.** A secondary LLM ("judge") scores response excerpts surrounding the brand mention. Profound, Peec and Otterly expose sentiment fields; methodologies are proprietary and not independently audited.

**Caveats.**
- Sentiment classifiers disagree across vendors; small wording differences flip labels.
- No public inter-rater reliability data exists.
- Treat as directional, not absolute. Useful for catching negative drift; not useful as a precise KPI.

**Convenção destaque.ai: o que conta e o que NÃO conta como sentimento (30 Ago 2026).** Escrita depois de o founder olhar para uma resposta marcada `negative` e perguntar porquê. O motor tinha dito da marca, textualmente, "oferece soluções flexíveis que vão desde o Staff Augmentation puro a modelos híbridos"; nem uma palavra desfavorável. A razão gravada era: "apareces em décimo primeiro lugar entre 14 empresas, na categoria secundária e com uma entrada de uma linha".

Isso é **proeminência**, não portrayal, e já está medido ao lado na mesma linha (`position`) e no share of voice. Rotulá-lo `negative` conta o mesmo problema duas vezes e conta-o com a palavra errada: o cliente lê "a IA falou mal de nós" quando o que aconteceu foi "a IA quase não falou de nós". São diagnósticos diferentes, com ações diferentes.

Quatro regras, por ordem de precedência:

1. **Sem menção não há sentimento.** Se a marca não aparece no texto, o valor é `unknown`, nunca `negative`. Não existe frase para avaliar. Ausência é taxa de citação, e já tem coluna. (Medido a 30 Ago 2026: 16 respostas em toda a base estavam `negative` com a marca ausente, uma delas com o `why` a dizer literalmente "Marca não mencionada".)
2. **`negative` exige uma frase citável que avalie a marca.** Preço acima da concorrência, queixas, nota baixa, valência em falta, ressalva explícita ("se X não tiver vaga"). Se não se consegue colar a frase no `context_snippet`, não é `negative`.
3. **`positive` exige uma frase citável que avalie a marca favoravelmente** [2026-10-06, decisão do founder]. É o espelho exato da regra 2: "destaca-se pela variedade", "o mais barato do cabaz", "boa avaliação dos clientes", "a opção mais completa". Não é preciso a resposta recomendar a marca: uma frase favorável chega. Uma descrição seca ("tem 300 lojas", "vende online") continua `neutral`, porque não avalia nada. Até esta data, a Routine só marcava `positive` quando a resposta recomendava; as semanas anteriores a 5 Out 2026 estão nessa régua mais estreita, e quem comparar a série tem de o saber.
4. **Lugar, ordem e espaço não são sentimento.** Aparecer em décimo, fechar a lista sem descrição, ficar numa secção secundária ou ser nomeado sem números: tudo isto é `neutral` no sentimento e vive no `position`, no SoV e no `why`. O `why` deve e pode explicar a proeminência com todo o detalhe: é o campo certo para isso.

Corolário para quem lê: uma marca pode ter 100% de sentimento neutro e uma posição média péssima. É um retrato coerente, e é o retrato mais comum de uma marca pequena numa categoria dominada.

**Per-competitor net sentiment (Perception Map y-axis).** Same polarity, but computed for **each brand** in the category: client *and* competitors: as a net score in **-1..1**: `(positive − negative) / responses_mentioning_the_brand`. Plotted against presence (x-axis) it produces the presence × narrative quadrant (Leaders / Niche / Laggers / Controversial) that Peec and Profound expose. **Minimum base:** with few mentions (< ~5) the read is noise: **omit it** (mark "not yet measured") rather than assert a value. Directional only, subject to the caveats above.

---

## 8. Prompt coverage

**Definition.** Of a defined set of category-relevant prompts (informational, comparative, transactional), the share where the brand appears at least once.

**Formula.** `coverage = prompts_with_brand / total_prompts_in_set`

**Caveat.** Most meaningful when the prompt set is exhaustive and audited. Profound's "Prompt Volumes" feature attempts to weight prompts by atual search demand; other tools weight equally, which over-represents long-tail prompts that no real user issues.

---

## 9. Competitor share

**Definition.** Direct comparative SoV between target brand and a user-defined competitor set.

**Measurement.** Same pipeline as SoV (§3); difference is denominator restricted to a known competitor list rather than "all mentions".

**Caveat.** Excluding "unknown" mentions hides long-tail entrants. For PT-PT B2B SaaS, the competitor list must include both Portuguese and English variants.

---

## 10. Princeton GEO metrics (foundational)

Aggarwal et al., KDD 2024 ([arXiv 2311.09735](https://arxiv.org/abs/2311.09735)) introduced two metrics now widely cited:

- **Position-Adjusted Word Count (PAWC).** Weights citation contribution by an exponentially decaying function of position in the LLM response. Conceptually: "how much of the answer text is your source actually responsible for, with earlier appearances mattering more."
- **Subjective Impression.** LLM-judged composite of relevance, influence, uniqueness.

**Headline results (against late-2023 Bing-Chat emulation, on GEO-bench 10,000 queries):**
- Best methods (Statistics Addition, Quotation Addition, Cite Sources) improved PAWC by **up to ~40.6%** and Subjective Impression by **~28%**.
- The absolute lifts likely do not reproduce on 2025-2026 engines; the relative ordering is more durable ([Sandbox SEO replication](https://sandboxseo.com/generative-engine-optimization-experiment/)).

**Use in client work.** PAWC is not exposed by any vendor tool, but the underlying intuition (first mentions matter more, attribution density matters) maps onto how Profound/Peec rank "share of voice" with position weighting. When citing the 40% number, always pair it with the 2023 caveat.

---

## 11. Knowledge graph presence

**Definition.** Presence of structured entity data in: Google Knowledge Graph (Knowledge Panel), Wikidata (Q-identifier), Wikipedia article.

**Measurable signals.**
1. Wikidata QID exists and is populated.
2. Wikipedia article exists in target language(s).
3. Google returns a Knowledge Panel for `[brand]` queries.
4. `schema.org/Organization` JSON-LD validated via Rich Results Test.
5. `Organization.sameAs` populated with LinkedIn, GitHub, X, Crunchbase URLs.

**Caveat.** No public causal study links Knowledge Graph presence to LLM citation rate. Ahrefs' 75k-brand correlation work shows branded search volume (r=0.334) and branded anchor text (r=0.527) outperform domain rating as predictors. Knowledge graph is plausibly an instance of the same "entity strength" latent factor: directionally supported, not causally proven.

---

## 12. IAB "4 P's of AI Visibility" (industry standard, Aug 2026)

**Definition.** IAB's cross-vendor measurement standard, "Measuring Visibility in the AI Era" (released 3-4 Aug 2026, [IAB](https://www.iab.com/guidelines/measuring-visibility-in-the-ai-era/)). First attempt at a shared vocabulary across the 20+ commercial AI-visibility tools, organised as a causal hierarchy:

1. **Presence**: does the brand/publisher appear in an AI response at all.
2. **Prominence**: where and how prominently it appears (position, citation vs. mention, density).
3. **Portrayal**: in what context and with what accuracy (sentiment, factual correctness: overlaps with §7 above).
4. **Persuasion**: downstream effect on user behaviour/trust (least measurable of the four; mostly aspirational as of this release).

**Two-tier data-quality classification.** IAB distinguishes "decision-grade" data (methodology disclosed, reproducible, suitable for budget/strategy decisions) from "directional" data (useful for spotting trends, not for hard decisions). No named vendor has yet been independently certified against this bar; treat it as a standard to evaluate vendors against, not a certification any tool currently holds.

**Why it matters.** Prior to this release there was no shared framework: every vendor's "visibility score" bundled different combinations of §1-§9 above under one number, making cross-vendor comparison meaningless. Only 16% of brands formally track AI visibility at all ([ppc.land](https://ppc.land/only-16-of-brands-track-ai-visibility-as-iab-sets-measurement-standard/), citing IAB data), so the standard is arriving early in the category's maturity curve.

**Use in client work.** Map destaque.ai reporting sections to Presence/Prominence/Portrayal/Persuasion where practical: it gives clients an industry-recognised vocabulary instead of an in-house one. Persuasion has no reliable measurement method yet (see §6 AI-attributed traffic caveats); do not claim to measure it directly.

**Caveat.** Released 3-4 Aug 2026: too early for independent scrutiny of the methodology itself or for vendor adoption data. Revisit in Q4 2026.

---

## Measurement tools: current state (May 2026)

### Google Search Console

- Performance report (Web) **aggregates** AIO and AI Mode impressions/clicks into standard totals. No filter for AIO/AI Mode.
- Dec 2025: added "AI-powered configuration": natural-language report setup. UI improvement only.
- **Jun 2026: dedicated "Search Generative AI performance" report** launched: filtered impressions (page/country/device/date) for AIO, AI Mode and generative Discover, no clicks/CTR/query data yet. Rolled out beyond initial UK-only subset through the month. No equivalent exists for Gemini standalone as of Aug 2026.
- **31 Aug 2026: rollout complete worldwide**: see full note with sources further up this section (§ "Update (31 Aug 2026): global rollout complete"). Report + opt-out control both live on every property globally, not a market subset.
- **AI features opt-out toggle: effective 4 days after being set.** Google made the existing per-site opt-out control (disables AI Overviews, AI Mode and generative Discover surfacing for that property) actually binding from **17 Jun 2026** ([Google Search Central](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports)); settings made before that date had no effect. Does not touch classic organic rankings: it only removes the property from AI-surface eligibility. Audit implication: confirm the toggle is **off** for clients whose transactional queries convert better via AI Mode than classic organic (vendor data, e.g. ConvertMate GEO Benchmark 2026, reports ~4.4×: treat as directional, not verified independently) before recommending any other GEO work; flipping it on is a one-line way to opt a site out of the whole citation surface.
- **16 Nov 2026: Search Analytics API gains branded/non-branded split** (`brandedClassification` as dimension or filter; only eligible properties return data), `type: webMultimodal` (Google Lens, Circle to Search, image uploads; also in BigQuery bulk export) and `filterLists` for several countries or devices in one request ([Google Search Central](https://developers.google.com/search/blog/2026/11/search-analytics-api-update)). Practical use: the branded-search share can now be pulled programmatically as the downstream proxy for unlinked AI mentions (see caveat 8 above). No AIO/AI Mode dimension in the API.
- **5 Dec 2026: break in the branded series.** Search Console made "precision improvements in branded query classification"; branded-filtered clicks and impressions may drop from 5 Dec 2026, internal to Search Console, no effect on Search ([data anomalies](https://support.google.com/webmasters/answer/6211453), read 8 Dec 2026). Any branded-share trend (UI or `brandedClassification` in the API) that spans 5 Dec compares two classifiers: annotate the date and do not read the drop as lost brand demand.
- **1 Dec 2026: clicks and CTR from AI features, AI query groups with impression share** (banded 0-20% ... 80-100%, groups above 100 impressions, gradual rollout), AI reports for platform properties and property groups ([Google Search Central](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)); see § 5 "Update (1 Dec 2026)". UI only: no API mention.
- **9 Dec 2026: generative AI data in the Search Analytics API** (`scope: generativeAi`: clicks, impressions, CTR for AIO, AI Mode and generative Discover, history from 18 May 2026, no position or queries) and platform properties in the API and BigQuery export ([Google Search Central](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)). See full note further up.
- **10 Dec 2026: generative AI metrics in Google Analytics** (impressions, clicks, CTR by page, country and device, from 18 May 2026, not joined to sessions) ([Google Analytics Help](https://support.google.com/analytics/answer/9164320#12102026)).
- Data quality issue: over-reported impressions 13 May 2025 → early April 2026.
- Practical use: still essential for keyword-level impression and CTR baselines; complement with vendor AIO checkers.

### GA4

- Default Channel Group still treats LLM domains as **Referral**: no native "AI" channel.
- Recommended custom channel group ("AI" with regex covering LLM domains).
- Attribution is systematically incomplete; treat as a lower bound.

### Bing Webmaster Tools: AI Performance

Public preview launched **9 February 2026** ([Bing blog](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)).

Exposes:
- Citation counts across Copilot and Bing AI summaries.
- Cited-pages breakdown.
- **Grounding queries**: Bing's reformulated query before retrieval (rare first-party signal of how the engine internally rewrites user queries).

Data goes back ~3 months (to Nov 2025).

**June 2026 expansion: four new capabilities** ([Bing Search Blog](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare), 16 Jun 2026: live worldwide in preview; gap recovery, missed during this routine's 5 Jun–1 Jul execution gap):
- **Citation Share**: the site's share of total citations for a specific grounding query (e.g. 3 of 10 citations = 30% share). Observational only; does not show competitor domains or traffic share.
- **Intents**: grounding queries classified into broader categories (Informational, Commercial, Navigational, Learn and Solve, Research, Creation, Local, etc.).
- **Topics**: citations grouped by subject area.
- **Compare**: track how citation patterns change over time, to measure the impact of content updates, new structured data, or editorial changes on AI visibility.

**Critical gap.** Shows citations, not clicks. Cannot measure traffic outcome from Copilot citations directly. **This is currently the only first-party AI citation telemetry from a major engine.** Recommend enabling for every client. The Compare feature (above) is the closest first-party equivalent to a before/after audit-impact measurement currently available from any engine.

### Browser referrer behavior

- Chromium browsers ship `strict-origin-when-cross-origin` as default Referrer-Policy since Chrome 85 (2020); incognito mode does **not** change this: referrer info (origin only) is still sent on cross-site navigations.
- Many LLM interfaces use `noreferrer` link rels or open in new windows that strip Referer entirely. This is the dominant attribution loss, not browser mode.

### Vendor visibility platforms

See `references/tools.md` for full vendor comparison. For measurement specifically: Peec / Otterly / Profound / Ahrefs Brand Radar / Semrush AI Toolkit all produce some flavour of citation rate + SoV + brand mention. Choose one and stick with it for trend analysis; do not switch mid-quarter and compare absolute numbers.

---

## What to actually instrument in a client engagement

A working measurement stack for a B2B SaaS PT-PT engagement:

1. **GSC** for organic Google keyword/impression baseline and YoY (with the May 2025–Apr 2026 over-reporting caveat annotated).
2. **GA4 with custom AI channel group** for lower-bound AI-attributed traffic.
3. **Bing Webmaster Tools AI Performance** for first-party Copilot citation telemetry.
4. **One monitoring tool** (Peec AI recommended for EU/PT context) for citation rate, SoV, brand mention rate across major engines.
5. **Monthly manual prompt audit**: fixed list of 20-50 category-defining prompts run against ChatGPT, Claude, Perplexity, Google AI Mode by hand. Document who appears, ranking, sentiment. This catches things vendor tools miss.
6. **Wikidata + Knowledge Panel monitoring**: quarterly check that the brand's Wikidata item is populated and Google Knowledge Panel renders.

---

## Honest summary of uncertainty

1. The "57% click reduction", "58% click reduction" and "46.7% click reduction" figures describe similar phenomena measured differently. They are **not interchangeable**. Name the source and date when citing.
2. All current AI-referral traffic measurements are **lower bounds** due to Referer-header loss.
3. No major engine (Google, OpenAI, Anthropic, Perplexity) publishes server-side citation data. Bing is the exception, since 9 Feb 2026.
4. All vendor "visibility" platforms infer citation share from sampled prompting: selection bias toward whatever prompts the tool's defaults include.
5. **PT-PT-specific evidence is thin.** Most public benchmarks are US-English. Peec AI is currently the most credible vendor for non-English tracking; expect to triangulate.
6. The "click era is over" narrative is partly true (AIO collapses CTR where it appears) and partly hype (the remaining ~50% of Google queries still trigger no AIO per BrightEdge). For B2B Tech specifically, AIO presence is ~82%: the impact is upper-bound for destaque.ai's likely vertical.

Last refresh: 09 Sep 2026 (§3b Share of Recommendation added; Visibility Score 03 Sep; sentiment convention 30 Aug).

## Custo de Entrada (prompt / business-line difficulty)

Founder's concept, 23 Aug 2026: the LLM analogue of SEO keyword
difficulty, computable from data the Tracker already measures. Answers
the executive question "which line do I attack first, and why".

Computed per prompt and aggregated per business line, from four drivers:

1. **Incumbent concentration.** Distinct brands cited in the prompt's
   answers and the leader's share of them. One brand in 80% of answers
   = entrenched; ten brands scattered = open.
2. **Source anchoring.** Do the answers rest on 2-3 strong recurring
   sources (hard: you must enter THOSE sources) or on weak, scattered
   ones (soft: good content enters)?
3. **Knowledge route.** Memory-dominated prompts move in months (entity
   work); search-dominated prompts move in weeks (source work). Route
   comes from the knowledge/augmented split already measured.
4. **Weekly stability.** Same answer every week = locked in; volatile
   answers = contested, window open.

**Output contract:** a band: `baixo | médio | alto` - plus the drivers
written out with the evidence ("alto: a CUF aparece em 82% das
respostas desta linha, ancorada em 3 fontes que se repetem, maioria em
modo memória"). NEVER a decimal score: false precision on four ordinal
drivers is fabrication. Directionality over exactness.

Used by: the weekly narrative (line-level read), opportunity
prioritisation (low-cost lines first unless strategy says otherwise),
and prospect reports (which line is winnable now). Honest limitation to
declare when shown: bands are relative to the client's measured
category, not comparable across categories.


## Tendências de procura em LLMs (o "Google Trends" que não existe)

Pergunta do founder (23 Ago 2026). Estado honesto: nenhum vendor
publica volume de prompts por tema; não há firehose. Quem vender
"prompt volume" exato está a extrapolar painel: usar, rotulado
direccional. Os proxies reais, por ordem de utilidade:

1. **Google Trends**: o melhor proxy de procura por tema (a procura
   transfere-se para os assistentes com cauda mais conversacional).
2. **Clickstream panels**: Semrush (estudo de 17 meses/mil milhões de
   linhas US, Abr 2026) e Similarweb: tendências agregadas de uso e
   referrals; datasets à venda. Painel ≠ censo; EUA ≠ PT.
3. **GSC do cliente**: impressões em AI Overviews por query: procura
   real da marca nas superfícies de IA, primária e gratuita.
4. **Estudos de uso dos vendors** (OpenAI, Anthropic Economic Index): categorias agregadas, contexto apenas.

**O ativo próprio ("Tendências da camada de decisão"):** o Trends mede
o que se pergunta; nós medimos o que se RESPONDE, semana a semana: perguntas que ganham/perdem carrossel, fontes que sobem, marcas que
entram, e as perguntas emergentes nas comunidades do cliente (as
perguntas de hoje nos fóruns são os prompts de amanhã; a recolha de
comunidade já as apanha). Quatro sinais juntos: procura (Trends),
procura da marca (GSC/AIO), oferta das respostas (a nossa série),
perguntas emergentes (comunidade). Fonte de camada 2 para o Onde Focar.

**Consolidador da procura (founder, 24 Ago: "precisamos ver o que se
pergunta, nem que sejamos os consolidadores de todas as fontes").**
Estado honesto: os ingredientes existem, o prato não: construir. Task
mensal do cérebro, por categoria de cliente ("O que se pergunta"):

1. Queries reais do GSC do cliente (tabela `gsc_queries`), com
   impressões AI Overviews: a procura que a marca já apanha.
2. Perguntas emergentes na comunidade recolhida (fóruns, reviews): os
   prompts de amanhã, com citação e data.
3. Google Trends por termos da categoria + números de painel públicos
   (Semrush/Similarweb), sempre rotulados direccionais.

Saída: as ~10 perguntas em crescimento na categoria, a fonte de cada
uma, e quais já têm dono nas respostas medidas. Alimenta a rotação de
prompts (perguntas novas entram no catálogo) e o Onde Focar. Fase 2
(código): séries de procura via DataForSEO Trends/keywords numa tabela
própria + vista no produto: e só então vai ao site como capacidade.


## Visibility Score

**Convenção destaque.ai (3 Set 2026).** O número de uma linha que abre o
relatório do cliente: 0 a 100, "num número, como estou?". Existia desde
sempre no código do relatório e **não estava aqui**, que é o problema que
esta secção fecha. Uma métrica client-facing cuja definição vive só num
consumidor não pode ser explicada pelo cérebro, não entra na leitura da
semana, e muda sem que ninguém saiba: os pesos já foram alterados uma vez
sem deixar rasto fora do repo do produto.

**Fórmula.**

```
parcelas medidas   = { citation, relative_sov } ∪
                     { net_sentiment  se  sentiment_base >= 5 }

Visibility Score = 100 × ( Σ  w_i × valor_i  )  /  ( Σ  w_i )
                            i ∈ medidas            i ∈ medidas

    valor_citation      = citation_rate
    valor_relative_sov  = relative_sov
    valor_net_sentiment = (net_sentiment + 1) / 2
```

A divisão pelos pesos que entraram é o que mantém a escala em 0..100
quando uma parcela fica de fora. Com o sentimento fora, a citação vale
0,5/0,8 = 62,5% e a quota 0,3/0,8 = 37,5%.

**Pesos (contrato parseável).**

| component | weight |
|---|---|
| `citation` | 0.5 |
| `relative_sov` | 0.3 |
| `net_sentiment` | 0.2 |

**As três parcelas, e porque são estas.**

1. **`citation_rate`** (§1), metade do peso. Aparecer é a condição de
   tudo o resto: sem menção não há quota nem retrato.
2. **`relative_sov`**, e não o SoV absoluto: a quota do cliente a dividir
   pela quota do líder da categoria, com a mesma contagem do §3 (a
   contagem comum). Lidera = parcela cheia.
3. **`net_sentiment`** (§7, mesma convenção do eixo do mapa de perceção),
   mapeado de -1..1 para 0..1. Só o negativo desconta.

**Uma marca sem visibilidade nenhuma NÃO TEM score, e devolve `null`**
(28 Set 2026). A terceira parcela é o sentimento numa escala de -1 a +1
convertida para 0..1, portanto "sem sentimento nenhum" vale metade dela:
`0,2 × 0,5 = 0,1`. Uma marca com zero citações, zero quota e zero
sentimento recebia **10 em 100**, medido nesse dia no estudo do Barómetro
de marcas. Dez pontos de brinde a quem nunca é nomeado não é um número
que o cliente consiga explicar a ninguém.

A guarda é sobre a VISIBILIDADE e não sobre o sentimento: `citation <= 0`
e `sov <= 0` ao mesmo tempo. Uma marca nomeada com o sentimento por ler
continua a ter score, porque a citação e a quota estão medidas. É a mesma
saída, e quer dizer o mesmo, que o `null` de quando nada foi analisado:
não há número a dar. O piso NÃO foi baixado dentro da conta
(`max(0, net_sentiment)`), porque isso mudava o número de todas as marcas
e de todas as semanas já gravadas; verificado nos nove clientes com
medição, oito ficam ao dígito e só o Barómetro deixa de ter número.

**UMA PARCELA SEM MEDIÇÃO NÃO ENTRA, E OS PESOS RENORMALIZAM** (1 Out
2026). A guarda de cima fechava o caso extremo e deixava passar o caso
comum, que é o mesmo piso com outra roupa: a parcela do sentimento não
conhecia a BASE sobre que foi lida, portanto uma marca citada **uma vez**,
positivamente, recebia a parcela inteira.

Medido na base do Tracker antes de se corrigir, destaque.ai na semana de
29 Jun 2026:

| | |
|---|---|
| citação | 1 resposta em 416 (0,24%) |
| pontos de citação | 0,1 |
| pontos de sentimento | **20,0 de 20** |

Uma leitura valia duzentas vezes a citação medida sobre 416 respostas. O
mesmo nas semanas de 22 Jun (base 2) e de 6 e 13 Jul (base 4).

A regra já existia e vivia no §7: abaixo de ~5 menções a leitura de
narrativa é ruído e **omite-se em vez de se afirmar**. O produto inteiro
obedecia (o mapa de perceção mostra um traço, a narrativa cala-se) e esta
fórmula era o único sítio que a ignorava. Fica assim:

- `net_sentiment` abaixo da base mínima é `null`, e `null` **não é zero
  nem é meio**: não entra na conta. Deixá-lo entrar a zero dizia "falam
  mal de si" a quem ninguém leu; deixá-lo entrar a meio é o brinde de dez
  pontos.
- O score passa a ser a **média ponderada do que foi medido**, com os
  pesos a renormalizar sobre as parcelas presentes.
- **Quem mostra a composição mostra os pesos APLICADOS**, nunca os da
  tabela. Imprimir "sentimento, peso 20%" numa parcela que não entrou é
  uma legenda a descrever outra conta, que é o defeito que a tabela de
  pesos existe para evitar.
- A base mínima vale para o NÚMERO DE CAPA e não para o ecrã: "2 de 2
  respostas são positivas" é uma frase verdadeira com a base à vista. O
  que não se faz é transformar essas duas num compósito.

Efeito na série, medido antes de se mexer: **quatro semanas**, todas da
destaque.ai e todas de Junho e Julho, todas com base de sentimento abaixo
de cinco. Nenhuma semana de nenhum cliente com base ≥ 5 se move, e isso
inclui todas as de Agosto em diante.

**Os pesos foram trocados a 28 Set 2026 e repostos no mesmo dia, e o erro
foi de leitura minha.** O founder olhava para o cartão do painel, que
mostrava "APARECES 50%" e "FACE AO LÍDER 30%" ao lado de duas
percentagens medidas, e escreveu *"esse apareces 30%"* e *"lideras 50%"*.
Eu li isso como uma régua nova; ele estava a apontar para os rótulos que
queria fora do ecrã (*"eu nao quero ver o percentual em cima, porque
confunde"*). Ficam os 0,5 / 0,3 / 0,2 de sempre. O que ficou da troca foi
o que ele de facto pediu, e é no produto: o peso saiu do rótulo de cada
parcela. Nota para quem ler uma série: as semanas medidas entre os dois
commits desse dia saíram com a régua trocada.

**Porque não é o SoV absoluto, com o caso que o obrigou.** A versão
anterior era 0,4 citação + 0,4 SoV absoluto + 0,2 percentagem de
positivas, e dava **55 ("médio") a uma marca com 87% de citação e posição
média 1,7**, líder declarada da sua categoria. Dois defeitos somados: o
SoV absoluto trata 100% como alcançável, e numa categoria com dez marcas
nomeadas não é, portanto castigava o líder pelo tamanho do bolo; e a
percentagem de positivas fazia o neutro contar contra, quando a maioria
das menções informativas é neutra (ver a convenção do §7: lugar, ordem e
espaço não são sentimento).

**Limitações a declarar sempre que o número for mostrado.**

- É um **compósito**, e a IAB (§12) diz exatamente porquê é que compósitos
  não se comparam entre fornecedores: cada um embrulha parcelas
  diferentes debaixo de um nome igual. O número compara-se com o próprio
  histórico da marca, nunca com o "visibility score" de outra ferramenta.
- Herda todas as ressalvas das parcelas. Em particular, a parcela de
  sentimento é direcional (§7) e a de quota é sensível à lista de
  perguntas (§3).
- **Mostra-se sempre decomposto.** Um veredicto de três dígitos sem as
  três parcelas à vista é uma nota de escola, não um diagnóstico: o
  cliente tem de ver qual das três o está a puxar para baixo, porque as
  ações são diferentes em cada caso.
- Uma semana sem análise não tem score. `null` não é zero: zero diz "não
  aparece", e a verdade é "ainda ninguém leu".

- Uma parcela que não foi medida **não ajuda nem prejudica**: sai da conta
  e os pesos renormalizam. Quem compara duas semanas tem de saber se a
  repartição foi a mesma nas duas, e por isso os pesos aplicados vão com
  o número.

**Consumido por:** o relatório do prospect e o PDF (número de capa e a
frase "como se compõe"). **NÃO está no painel do Tracker desde 28 Set
2026**, por decisão do founder: aí quem abre é a taxa de citação, que se
entende sem legenda. Implementação oficial no Tracker, com fallback para
estes pesos quando a skill não responde.
