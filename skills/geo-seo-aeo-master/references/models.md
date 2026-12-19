# LLM models tracker

> **Consumidores:**
> 1. **Skill** (audit workflow §7: prompt test multi-engine): usa coluna "Default in" para saber qual modelo testar em cada engine.
> 2. **Deck Builder** (`destaque-ai-deck-builder`): fetch via raw URL antes de cada audit para garantir que testa o modelo currently default de cada engine.
> 3. **Routine self-audit semanal**: refresh deste ficheiro se >7 dias desde Last refresh, antes de prosseguir.
>
> **Raw URL para Deck Builder:**
> `https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/models.md`

Tracks current LLM model versions, capabilities and defaults across the major vendors. Critical for GEO work because **which model a given AI product uses determines its citation behavior, recency window and grounding mechanism**.

This file evolves fast. The `daily-agent/news-feed.md` carries day-to-day announcements; this file is the **canonical "what is current"** synthesis, refreshed when material changes accumulate.

**Last refresh: 14 Dec 2026 (checked, no default-model change)**: weekly self-audit routine; 7 days since the 7 Dec entry, with daily-agent absorptions on 9 to 12 Dec in between (GPT-6.3 Astra 11 Dec, paid tiers in ChatGPT Work/Codex, not the Chat default; Gemini 4 cache writes paid from 12 Jan 2027; Nano Banana 3 in Search; Search Live visual responses; GPT-5/o3 API shutdown 11 Dec). Tier 1 read directly with `curl`: openai.com/news/rss.xml (200; latest 12 items 8 to 11 Dec, the only model is GPT-6.3 Astra), anthropic.com/news (200; latest dated item 10 Dec, no model), developers.google.com/search/blog (200), blogs.bing.com/search (308), deepmind.google/discover/blog (301), docs.perplexity.ai/changelog (308). Cross-checked against `daily-agent/news-feed.md` 13 and 14 Dec ("sem modelos novos nem mudanças de preço"). **No default changed** for the five mandatory engines (ChatGPT GPT-5.6 Sol paid / Luna Free-Go; Google AI Mode Gemini 4 Hydrogen; Perplexity Sonar Pro/Sonar; Claude Sonnet 5 Free/Pro; Bing Copilot GPT-5 via Azure OpenAI, no Microsoft note after the 11 Dec OpenAI API shutdown of `gpt-5`). No Deck Builder mapping change. Prior refresh below. **Last refresh: 07 Dec 2026 (checked, no default-model change)**: weekly self-audit routine; 7 days since the 30 Nov entry, with daily-agent absorptions on 2 and 4 Dec in between (Gemini 2.5 Pro/Flash deprecated 1 Dec; Gemini 4 Carbon/Argon off intro pricing; Claude Sonnet 4.5 retired from the API 30 Nov; Gemini 4 Neon selectable in AI Mode for AI Pro/Ultra, Hydrogen still default). Tier 1 read directly with `curl` (all 200): openai.com/news/rss.xml (latest 12 items 2 to 5 Dec, no model launch; latest is the joint cryptography statement), anthropic.com/news (items 2 to 5 Dec, no model), developers.google.com/search/blog, blogs.bing.com/search, deepmind.google/discover/blog, docs.perplexity.ai/changelog. Claude Sonnet 5 docs page now marked "Legacy" (news-feed 7 Dec) with no announced change to the claude.ai Free/Pro default, so the row stays. **No default changed** for the five mandatory engines (ChatGPT GPT-5.6 Sol paid / Luna Free-Go; Google AI Mode Gemini 4 Hydrogen; Perplexity Sonar Pro/Sonar; Claude Sonnet 5 Free/Pro; Bing Copilot GPT-5 via Azure OpenAI). No Deck Builder mapping change. Prior refresh below. **Last refresh: 30 Nov 2026 (checked, no default-model change)**: weekly self-audit routine; 10 days since the 20 Nov entry, so a refresh was due. Tier 1 read directly with `curl` (all 200): openai.com/news/rss.xml (latest items 24 Nov: protein design, Astra, customer stories; 23 Nov: Shirudo with Cisco; no model launch), anthropic.com/news (latest dated item 25 Nov, "Migrating our Messages API to Rust", research, no model), developers.google.com/search/blog, blogs.bing.com/search, deepmind.google/discover/blog, docs.perplexity.ai/changelog (Gemini 4 Neon/Hydrogen in the Orchestrator API, already in news-feed 25 Nov), blog.google/rss. Cross-checked against `daily-agent/news-feed.md` 24 to 29 Nov ("sem modelos novos nem mudanças de preço" every day; Claude Opus 4.5 deprecation 23 Nov, API retirement 22 Jan 2027, already absorbed). **No row changed**; defaults for the five mandatory engines stay as below (ChatGPT GPT-5.6 Sol paid / Luna Free-Go; Google AI Mode Gemini 4 Hydrogen; Perplexity Sonar Pro/Sonar; Claude Sonnet 5 Free/Pro; Bing Copilot GPT-5 via Azure OpenAI). No Deck Builder mapping change. Prior refresh below. **Last refresh: 20 Nov 2026 (partial)**: daily-agent absorption: **Gemini 4 Neon** (`gemini-4-neon`), announced 18 Nov 2026 on blog.google and read directly (not caught by the 19 Nov run). Middle tier of Gemini 4 between Carbon and Hydrogen; $3/$15 per MTok, cache $0.15; 1M context; paid API, Gemini app for AI Pro/Ultra; cutoff March 2026 on the model card. Not mentioned for AI Mode or AI Overviews (Hydrogen stays the default): no Deck Builder mapping change (`gemini` stays `gemini-4-hydrogen`/`gemini-3.5-flash-lite`). Google table updated. See `daily-agent/news-feed.md` 2026-11-20. Prior refresh below. **Last refresh: 18 Nov 2026 (partial)**: daily-agent absorption: **GPT-6.2 Astra** (`gpt-6.2-astra`) and **GPT-6.2 Sol** (`gpt-6.2-sol`), released 17 Nov 2026 (openai.com/index/introducing-gpt-6-2-astra-sol: 403 here, title and summary read in the OpenAI RSS; model pages on developers.openai.com read directly). Astra $8/$40 per MTok (GPT-6 Astra $10/$50, -20%), cutoff 18 May 2026; Sol $2/$10 (unchanged), cutoff 1 Jun 2026. ChatGPT Work and Codex for Plus/Pro/Enterprise/Edu (the-decoder, secondary); no default change in regular Chat announced, no disclosed change to ChatGPT Search mechanics: no Deck Builder mapping change (`chatgpt` stays `gpt-5.6-sol`/`gpt-5.6-luna`). See `daily-agent/news-feed.md` 2026-11-18. Prior refresh below. **Last refresh: 10 Nov 2026 (partial)**: daily-agent absorption: **Claude Fable 5.2** (`claude-fable-5-2`) and **Claude Mythos 5.2** (restricted), released 09 Nov 2026, read directly on platform.claude.com and anthropic.com. $8/$40 per MTok (Fable 5.1: $10/$50, -20%), cutoff Jun 2026. Anthropic table and Token prices updated; not a default in any AI-search product and not a model the Tracker calls: no Deck Builder mapping change (`claude` stays `claude-sonnet-5`/`claude-haiku-5-5`). See `daily-agent/news-feed.md` 2026-11-10. Prior refresh below. **Last refresh: 02 Nov 2026 (attempted, no confirmed default-model change)**: weekly self-audit routine; 14 days since the previous attempt, so a refresh was due. 3 targeted `WebSearch` queries (ChatGPT default, Google AI Mode default, Perplexity changelog); Tier 1 pages not read directly. Results secondary and partly contradictory, so **no row changed**. ChatGPT: GPT-5.5 retirement on 14 Oct 2026 is the most consistently reported item; andrew.ooo (GPT-6 default since 7 Oct) and SessionWatcher (GPT-6.1 Sol default in Codex CLI 0.161.0, a CLI catalog, not ChatGPT) still unconfirmed by an OpenAI post. Google AI Mode: sources agree on Gemini 3.5 Flash from 19 May 2026; Gemini 3.6 Flash (21 Jul) and Gemini 3.7 Flash (Pro/Ultra selectable, Aug) are single-source, no official Google page found; no October AI Mode model change found. Perplexity: Sonar chat-completions API retirement on 27 Sep 2026 (TrueFoundry, secondary); `sonar-pro` still reported as default search model (secondary). News-feed 27 Oct to 2 Nov: no new models or list-price changes. Verify at openai.com/news, blog.google, docs.perplexity.ai when primary access exists. Prior refresh below. **Last refresh: 19 Oct 2026 (attempted, no confirmed default-model change)**: weekly self-audit routine; 4 targeted `WebSearch` queries (OpenAI/ChatGPT, Google AI Mode, Anthropic, Perplexity). Tier 1 sources not reachable from this execution; results secondary and in part contradictory, so **no row changed**. Flagged, not incorporated: andrew.ooo claims GPT-6 became the ChatGPT default on 7 Oct (conflicts with this file; no official OpenAI note found); findskill.ai claims Gemini 3.6 Flash is the AI Mode default since July (single source); TrueFoundry says Perplexity retired the Sonar chat-completions API on 27 Sep in favour of its Agent API (secondary). Verify at openai.com/news, blog.google, docs.perplexity.ai in the next run with primary access. Prior refresh: **08 Oct 2026 (partial)**: daily-agent absorption: **Claude Haiku 5.5** (`claude-haiku-5-5`, 07 Oct 2026), $0.10/$0.50 per MTok, 1M context, cutoff Jun 2026, read directly on platform.claude.com. Deck Builder `claude` `cost_optimized` moved from `claude-haiku-4-5` (retirement not sooner than 15 Oct 2026) to `claude-haiku-5-5`; `production` unchanged. New tokenizer (~30% more tokens for the same text). Prior refresh: **05 Oct 2026 (partial)**: daily-agent: the DeepSeek routing recorded on 14 Sep is now confirmed by direct fetch of `api-docs.deepseek.com` (first primary read): `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` are "retired" and requests are served by DeepSeek-V4.1-Flash at Flash price; current IDs `deepseek-flash` (V4.1-Flash, 1M context, 384K max output) and `deepseek-v4-pro` (V4-Pro-0813). Pricing page: flash $0.15-$0.30 input (cache miss), $0.60-$1.20 output per MTok (off-peak/peak); no cutoff published. Also read directly: Claude models overview lists Haiku 4.5 retirement "not sooner than October 15, 2026". No Deck Builder mapping change. Prior refresh: **30 Sep 2026 (partial)**: daily-agent absorption: **GPT-6.1 Sol** (`gpt-6.1-sol`, DevDay 29 Sep 2026), $2/$10 per MTok, cutoff 30 Apr 2026, read directly on developers.openai.com; not a default anywhere yet, Deck Builder `chatgpt` mapping unchanged. Also announced (secondary: The Next Web, Neowin): Ultrafast speed tier, ChatGPT Pro 500 ($500/month), Pro 200 usage halved from 30 Oct. No disclosed change to ChatGPT Search mechanics. Prior refresh: **29 Sep 2026 (partial)**: daily-agent absorption: **Claude Sonnet 5.5** (28 Sep 2026), `claude-sonnet-5-5`, $2/$10 per MTok, cutoff Jun 2026, confirmed by direct fetch of platform.claude.com; Anthropic table and token prices updated, Deck Builder mapping unchanged (see news-feed 2026-09-29). Prior refresh: **23 Sep 2026 (partial)**: daily-agent absorption: **Anthropic launched Claude Opus 5.5** (22 Sep 2026), confirmed by direct fetch to `platform.claude.com/docs/en/models/opus-5-5/overview` (primary): API ID `claude-opus-5-5` (Bedrock `anthropic.claude-opus-5-5`, same string on Vertex AI/Microsoft Foundry), status "Active (latest)", **reliable knowledge cutoff: June 2026**. Pricing $4/$20 per million input/output tokens (vs. Opus 5's $5/$25: -20% on both, plus cache reads ~60% cheaper, which Anthropic frames as up to ~40% cheaper for typical agentic workloads). Neither `platform.claude.com/docs` nor `anthropic.com/claude-opus-5-5` (also fetched directly) states whether it becomes the new default anywhere (e.g. replacing Opus 5 as the Claude Max default): two low-authority secondary blogs (beevaults.com, juliangoldie.com) claim it is already default in Claude Code and the Claude app/Cowork, but this is not corroborated by Anthropic's own docs or by any Tier-1/Tier-2 press found: **treated as unconfirmed, not incorporated**. Anthropic table and Token prices table below updated; Deck Builder `claude` mapping (`claude-sonnet-5` production, tied to the claude.ai Free/Pro default, not to Max) left unchanged regardless of how the default question resolves. Also absorbed: **OpenAI launched GPT-6 Sol and GPT-6 Luna** same day (22 Sep 2026), the GPT-6-generation successors to the GPT-5.6 Sol/Luna tier (distinct from GPT-6 Astra, the frontier/cybersecurity-gated model from 3 Sep 2026): API IDs `gpt-6-sol`/`gpt-6-luna` (secondary confirmation only: `WebFetch` to openai.com blocked by this session's proxy; corroborated by TechCrunch, VentureBeat, MacRumors, 9to5Mac converging on the same launch and IDs; primary URL identified as `openai.com/index/introducing-gpt-6-sol-and-luna/` but not directly fetched). Rolled out to ChatGPT Work and Codex (Plus/Pro/Business/Enterprise/Edu); Free/Go gets Luna only in the desktop app; **not yet available in the main ChatGPT Chat surface**, where GPT-5.6 Sol remains default. Pricing: Sol $2/$10 per million tokens (vs. GPT-5.6 Sol's $4/$20, -50%), Luna $0.10/$0.50 (vs. GPT-5.6 Luna's $0.20/$1.20, -50%+): a price cut landing simultaneously with a generation bump. Not yet confirmed as a default anywhere → Deck Builder `chatgpt` mapping left unchanged (`gpt-5.6-sol`/`gpt-5.6-luna`). Separately: OpenAI announced **GPT-5.5 retirement effective 14 Oct 2026** (help.openai.com, secondary/help-center source): leaves ChatGPT/Work/Codex surfaces that date; API access unaffected. See `daily-agent/news-feed.md` 2026-09-23.

**Last refresh: 14 Sep 2026 (partial)**: daily-agent absorption: the DeepSeek migration flagged as a watch since 12 Sep executed on schedule. From 04:00 UTC 14 Sep 2026, `deepseek-v4-pro` requests route to DeepSeek-V4.1-Flash (`deepseek-flash`) at the Flash rate, "until V4.1-Pro launches" (DeepSeek's own wording, per aggregators quoting the changelog). Separately, and not previously flagged in this file: the older `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` IDs were already retired on 10 Sep 2026, temporarily routed to V4.1-Flash for compatibility. Net effect: three legacy IDs (`v4-pro`, `v4-flash`, `v4-flash-vision-exp`) now all serve V4.1-Flash under the hood; the canonical forward-facing ID is `deepseek-flash`. Not verified by direct fetch (`api-docs.deepseek.com/updates/` identified but `WebFetch` blocked this session); corroborated by 5+ independent secondary sources (developer changelogs/trackers on GitHub, apidog, benchlm.ai, shattered.io) converging on the same routing chain and dates. DeepSeek section and Deck Builder mapping below updated accordingly. See `daily-agent/news-feed.md` 2026-09-14.

**Last refresh: 07 Sep 2026 (partial, correction)**: daily-agent absorption: **correcting this file's own prior record.** The 04 Sep entry below and the DeepSeek section flagged "DeepSeek-V4-Flash-Vision-Exp" as an unconfirmed rumor from weak secondary sources: today's research found it is not a rumor: DeepSeek shipped the model, API live 21 Aug 2026, open weights (MIT license) published on Hugging Face 31 Aug 2026, 284B total/13B active MoE, 1M-token context. DeepSeek section below corrected accordingly. Also absorbed as radar-only context (no Deck Builder mapping change, since the tracked `llama` engine represents Meta's open-weights line, unaffected): Meta's frontier development appears to have moved to a new closed-weights line, "Muse Spark," under Meta Superintelligence Labs: "Muse Spark 1.3" (2 Sep 2026) and "Muse Voice Transcribe" (1 Sep 2026) are the reported current flagships, with an open-weights Muse Spark release promised but undated. Sourced via secondary tech press (VentureBeat, The New Stack): ai.meta.com not directly accessed this session; treat with more caution than a primary-source item. See `daily-agent/news-feed.md` 2026-09-07.

---

## How to use this file

- **Client says "I use [vendor] [model]"** → look up the entry below, confirm if current, advise upgrade path.
- **Recommending a tool stack** → check which models power the AI search products that matter for the client's vertical.
- **Audit context** → record the model used at time of audit (citation behavior in 2 months may differ if vendor updates default).

When citing capabilities, **always include the model version and the date observed**. "ChatGPT cites Wikipedia heavily" is wrong; "GPT-5 in ChatGPT Search cites Wikipedia ~47.9% of top citations as of Q1 2026 (Profound, 680M citations)" is right.

---

## OpenAI

### Current production models

| Model | Released | Context | Web search | Default in |
|---|---|---|---|---|
| **GPT-6 Astra** (`gpt-6-astra`) | 3 Sep 2026 (limited preview) | 1.05M tokens | Not disclosed | Gated rollout: Daybreak-program enterprise/cybersecurity customers first, then Plus/Pro/Business/Enterprise + API "over the coming days": **not yet the default anywhere**; `gpt-5.6-sol` remains the Plus/Pro/Business/Enterprise default as of this refresh |
| **GPT-6: Sol** (`gpt-6-sol`) | 22 Sep 2026 | not disclosed | Yes (with tool) | ChatGPT Work + Codex (Plus/Pro/Business/Enterprise/Edu); **not yet default in the main Chat surface** (`gpt-5.6-sol` still serves regular Chat as of this refresh) |
| **GPT-6: Luna** (`gpt-6-luna`) | 22 Sep 2026 | not disclosed | Yes (with tool) | ChatGPT Work + Codex; Free/Go gets it only in the desktop app, not in Chat |
| **GPT-6.3: Astra** (`gpt-6.3-astra`) | 11 Dec 2026 | 1.05M tokens (922K input) | Yes (with tool) | ChatGPT and Codex for Plus, Pro, Business, Edu and Enterprise (rolling out from 11 Dec); **not announced as default in the main Chat surface**. $8/$40 per MTok (unchanged vs GPT-6.2 Astra), cached input $0.40, cache writes $10; knowledge cutoff 18 May 2026 (same as 6.2 Astra), max output 128K; audio and video input in the Responses API; persistent reasoning (beta, up to 24 h per turn); Healthcare configuration whose web search reads a dedicated index of medical sources (developers.openai.com/api/docs/models/gpt-6.3-astra and the API changelog, read directly 12 Dec 2026; openai.com/index/introducing-gpt-6-3-astra). Not called by the Tracker or the Deck Builder |
| **GPT-6.2: Astra** (`gpt-6.2-astra`) | 17 Nov 2026 | 1.05M tokens (922K input) | Yes (with tool) | ChatGPT Work + Codex (Plus/Pro/Enterprise/Edu), not regular Chat. $8/$40 per MTok (GPT-6 Astra: $10/$50, -20%), cached input $0.40, cache writes $10; knowledge cutoff 18 May 2026, max output 128K (developers.openai.com/api/docs/models/gpt-6.2-astra, read directly 18 Nov 2026) |
| **GPT-6.2: Sol** (`gpt-6.2-sol`) | 17 Nov 2026 | 1.05M tokens (922K input) | Yes (with tool) | ChatGPT Work + Codex (Plus/Pro/Enterprise/Edu); **not announced as default in the main Chat surface**. $2/$10 per MTok (unchanged vs GPT-6.1 Sol), cached input $0.10, cache writes $2.50; knowledge cutoff 1 Jun 2026, max output 128K (developers.openai.com/api/docs/models/gpt-6.2-sol, read directly 18 Nov 2026) |
| **GPT-6.1: Sol** (`gpt-6.1-sol`) | 29 Sep 2026 (DevDay) | 1.05M tokens | Yes (with tool) | Rolling out in ChatGPT Work and Codex, starting with Pro; **not yet default in the main Chat surface**. $2/$10 per MTok, knowledge cutoff 30 Apr 2026, max output 128K (developers.openai.com/api/docs/models/gpt-6.1-sol, read directly 30 Sep 2026) |
| **GPT-5.6: Sol** (`gpt-5.6-sol`) | 9 Jul 2026 (GA) | 256k tokens | Yes (with tool) | ChatGPT Plus/Pro/Business/Enterprise default (regular chat) since 9 Jul 2026; gradual rollout, not yet on Free/Go |
| **GPT-5.6: Terra** (`gpt-5.6-terra`) | 9 Jul 2026 (GA) | 256k tokens | Yes (with tool) | ChatGPT Work default for Free/Go; selectable elsewhere. ~Sol performance at lower cost |
| **GPT-5.6: Luna** (`gpt-5.6-luna`) | 9 Jul 2026 (GA) | 256k tokens | Yes (with tool) | Lowest-cost GPT-5.6 variant; selectable in ChatGPT Work, API |
| **GPT-5.5 Instant** | May 2026 | 256k tokens | Yes (with tool) | ChatGPT Free/Go default (regular chat): remains the free-tier default after the GPT-5.6 launch; **retirement announced for 14 Oct 2026** (help.openai.com, secondary source), leaving ChatGPT/Work/Codex that date, API access unaffected |
| **GPT-5** | Aug 2025 | 256k tokens | Yes (with tool) | ChatGPT Search, API (explicit), some paid workflows; **API shutdown 11 Dec 2026** (with `gpt-5-pro`; replacement `gpt-6.2-sol`, per [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)) |
| **GPT-5 mini** | Oct 2025 | 256k | Yes (with tool) | Free ChatGPT fallback for some queries; **API shutdown 11 Dec 2026** (with `gpt-5-nano`; replacements `gpt-6.1-terra` and `gpt-6-luna`) |
| **GPT-4o** | May 2024 | 128k | Yes | Legacy in API, deprecation announced Q3 2026 |
| **GPT-4.5** | 2025 | 128k | Yes | **Retiring June 27 2026**: 30-day sunset announced |
| **o1 / o1-pro** | Sept 2024 | 128k | No (reasoning only) | "Think longer" mode |
| **o3 / o3-pro** | Jan 2026 | 200k | Yes | **API shutdown 11 Dec 2026** per [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) (replacement `gpt-6.2-sol`; the earlier 26 Aug 2026 date was superseded) |

**GPT-6 Astra launch (3 Sep 2026)**: OpenAI's first model explicitly framed as "AGI-era" and its first model rated "Critical" for cybersecurity risk under OpenAI's own preparedness framework, which is why access starts gated to Daybreak-program enterprise/cybersecurity partners before a broader Plus/Pro/Business/Enterprise/API rollout. 128K max output tokens, text+image input, knowledge cutoff 30 Apr 2026, pricing $10/$50 per million input/output tokens. Headline capability is autonomous "computer use" (browsing, file/code work, long-running agent tasks): reports 72.6% on an OSWorld 2.0 offline subset vs. 65.7% for GPT-5.6 Sol. **No disclosed change to ChatGPT Search's retrieval, source-ranking, or citation mechanics**: this is a capability/model release, not a confirmed GEO-mechanic change, and the Deck Builder `chatgpt` mapping is left unchanged (`gpt-5.6-sol` still what real users encounter by default) until the rollout actually displaces it. Minor credibility wrinkle worth noting: the official blog post published ~2h later than OpenAI's own stated time, and OpenAI revised some published benchmark numbers the following day. Source: [openai.com/index/gpt-6-astra](https://openai.com/index/gpt-6-astra/) (3 Sep 2026; `WebFetch` blocked by this session's proxy, corroborated via `WebSearch` - Bloomberg, CNBC, Fortune, VentureBeat).

### Products and which model

- **ChatGPT Search / SearchGPT**: since 9 Jul 2026, default is tier-dependent: GPT-5.6 Sol for Plus/Pro/Business/Enterprise, GPT-5.5 Instant unchanged for Free/Go (gradual rollout, not confirmed complete as of 11 Jul). Web search reads OpenAI's own index and cache, fed by `OAI-SearchBot`; third-party results (Bing, Google via intermediaries) mainly help discover and rank URLs (corrected 8 Nov 2026, was "Bing index + OpenAI crawl"; evidence in `como-os-motores-leem.md`). Source: [openai.com/index/gpt-5-6](https://openai.com/index/gpt-5-6/) (9 Jul 2026); publish-date and detail cross-confirmed via OpenAI Help Center, TechCrunch, CNBC (direct fetch of openai.com blocked by bot-protection at verification time).
- **ChatGPT Atlas browser**: GPT-5.5 Instant with browsing tools enabled by default (not yet confirmed migrated to GPT-5.6).
- **Custom GPTs**: pinned to model owner chose (often GPT-4o legacy still).
- **ChatGPT Voice (GPT-Live)**: since 8 Jul 2026, full-duplex voice models (GPT-Live-1 flagship for paid tiers, GPT-Live-1 mini default for free users) replace Advanced Voice Mode. Voice layer only: delegates web search/reasoning to the GPT-5.5 backend when a query needs it; underlying search/citation model unchanged. Source: [openai.com/index/introducing-gpt-live](https://openai.com/index/introducing-gpt-live/).
- **GPT-5.6 Sol API pricing cut (21 Aug 2026)**: promotional pricing through at least 21 Nov 2026: input $5.00→$4.00/1M tokens (-20%), cached input $0.50→$0.40/1M, output $30.00→$20.00/1M (-33%). Applies to the pay-as-you-go API, Codex credits and eligible ChatGPT Work plans; Plus/Pro/Business subscription prices unchanged. Now cheaper than Claude Opus 5 on both input and output: framed by OpenAI as a response to Anthropic/Chinese-lab price competition, not a model change. Source: [OpenAI Developer Community](https://community.openai.com/t/20-price-reduction-for-gpt-5-6-sol-api-codex-credits-and-chatgpt-work/1391726) (21 Aug 2026), corroborated by Reuters/Investing.com.

### GEO-relevant notes

- ChatGPT Search enables web search on only **~34.5% of queries** (Semrush clickstream Feb 2026). 65% of answers come from training-data recall: no live citation possible.
- UTM tagging in citation links since June 2025: `?utm_source=chatgpt.com`.
- Bot user-agents: `GPTBot` (training), `OAI-SearchBot` (search index: the agent that decides whether a page can appear in answers with search), `ChatGPT-User` (user-triggered fetch only; per OpenAI "not used to determine whether content may appear in Search"). See `frameworks.md` §2 and `como-os-motores-leem.md`.

---

## Anthropic

### Current production models

| Model | Released | Context | Web search | Default in |
|---|---|---|---|---|
| **Claude Sonnet 5.5** (`claude-sonnet-5-5`) | 28 Sep 2026 | 1M tokens, 128k max output | Yes | Not confirmed as a default anywhere (claude.ai Free/Pro default remains Sonnet 5 as far as Anthropic's docs say); API/Bedrock/Vertex/Foundry/Claude Platform on AWS |
| **Claude Opus 5.5** (`claude-opus-5-5`) | 22 Sep 2026 | 1M tokens | Yes | Not confirmed as a default anywhere in Anthropic's own docs; unconfirmed low-authority claims say it already replaced Opus 5 as default in Claude Code/Cowork (not incorporated, see prose below) |
| **Claude Fable 5.2** (`claude-fable-5-2`) | 09 Nov 2026 (GA) | 1M tokens, 128k max output | Yes | Anthropic's most capable widely-released model, superseding Fable 5.1; not a default anywhere (Anthropic recommends Opus 5.5 as the daily driver, Fable for the most demanding work); $8/$40 per MTok |
| **Claude Mythos 5.2** | 09 Nov 2026 (restricted: Cyber and Life Sciences Verification Programs) | 1M tokens, 128k max output | Yes | Same model as Fable 5.2 without certain cyber and biology safeguards; same specs and price; Claude Enterprise customers reach it through Claude Security |
| **Claude Fable 5.1** | 01 Sep 2026 (GA) | 1M tokens, 128k max output | Yes | Superseded by Fable 5.2 (09 Nov 2026); still available (legacy) |
| **Claude Mythos 5.1** | 01 Sep 2026 (restricted: trusted-access programs only) | 1M tokens, 128k max output | Yes | Superseded by Mythos 5.2 (09 Nov 2026); superseding Mythos 5; same capability profile as Fable 5.1 but access-gated, not a general product default |
| **Claude Fable 5** | Jun 2026 (export-restricted); access restored 01 Jul 2026 | 1M tokens, 128k max output | Yes | Superseded by Fable 5.1 (01 Sep 2026); was Anthropic's most capable widely-released model, opt-in for demanding agentic/reasoning work |
| **Claude Mythos 5** | Jun 2026 (limited release) | 1M tokens, 128k max output | Yes | Superseded by Mythos 5.1 (01 Sep 2026); limited release via "Project Glasswing", routed cyber/bio-chem/distillation-flagged requests to Opus 4.8 instead |
| **Claude Opus 5** | 24 Jul 2026 | 1M tokens | Yes | **New default on Claude Max** (superseding Opus 4.8); strongest selectable model on Claude Pro. Approaches Fable 5 on many benchmarks at half the price ($5/$25 per million input/output tokens, same as Opus 4.8) |
| **Claude Opus 4.8** | May 2026 | 1M tokens | Yes | Claude Code Fast mode; superseded by Opus 5 as Claude Max default (24 Jul 2026): still selectable |
| **Claude Sonnet 5** | 30 Jun 2026 | 1M tokens (default and max), 128k max output | Yes | **New default for Free and Pro plans on claude.ai** (since 30 Jun 2026); also available Max/Team/Enterprise and API (`claude-sonnet-5`) |
| **Claude Opus 4.7** | Apr 2026 | 1M tokens | Yes | Claude Pro / Max (previous default: being superseded) |
| **Claude Sonnet 4.6** | Mar 2026 | 1M tokens | Yes | Superseded as claude.ai/API default by Sonnet 5 (30 Jun 2026); still available in API |
| **Claude Haiku 5.5** | 07 Oct 2026 | 1M tokens, 128k max output | Yes | Speed tier for classification, routing, extraction and subagents; $0.10/$0.50 per MTok; not a default in any AI-search product |
| **Claude Haiku 4.5** | Oct 2025 | 200k | Yes | Speed tier, batch jobs; retirement "not sooner than 15 Oct 2026" |
| **Claude Sonnet 4.5** | Sept 2025 | 1M tokens | Yes | **Retired on the Claude API on 30 Nov 2026** (`claude-sonnet-4-5-20250929` and `claude-sonnet-4-5` now return an error; Anthropic recommends Sonnet 5.5; other platforms on their own dates). Source: [Claude Platform release notes](https://docs.claude.com/en/release-notes/api), read directly 2 Dec 2026 |

Claude Sonnet 5 pricing: $2/$10 per million input/output tokens, now the **permanent standard rate**, not introductory. Originally framed at launch (30 Jun 2026) as intro pricing through 31 Aug 2026 with a scheduled increase to $3/$15 on 1 Sept 2026: Anthropic cancelled that increase on **10 Aug 2026**, locking in $2/$10 indefinitely. **Correction (29 Aug 2026, daily-agent):** this file still showed the cancelled $3/$15 increase as pending until today: a 19-day gap (10-29 Aug) between the pricing announcement and this file being corrected; caught via the Tier 1b "any price change is always a news-feed item" rule, not via the weekly self-audit refresh above. Anthropic positions Sonnet 5 as close to Opus 4.8 performance at lower cost; safety card reports lower hallucination/sycophancy and improved agentic-safety (prompt-injection resistance) vs. Sonnet 4.6. Uses an updated tokenizer (same input maps to ~1.0–1.35x tokens vs. prior tokenizer). Sources: [anthropic.com/news/claude-sonnet-5](https://www.anthropic.com/news/claude-sonnet-5); pricing permanence per [platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing) (verified via WebSearch cross-corroboration, direct WebFetch to both domains blocked by this session's network proxy).

Claude Fable 5.2 / Mythos 5.2 (09 Nov 2026): pricing $8/$40 per million input/output tokens (Fable 5.1 was $10/$50: -20% on both legs); cache read $0.20 (2.5% of input), 5m cache write $10, 1h cache write $16, Batch -50%; fast mode $16/$80 (up to 2.5x faster generation). Context 1M, max output 128K, adaptive thinking always on (default effort `high`), reliable and training knowledge cutoff Jun 2026, retirement not sooner than 9 Nov 2027. Forced tool use returns 400; 30-day data retention required (no zero data retention unless authorised). Mythos 5.2 is limited to organisations verified through the Cyber and Life Sciences Verification Programs. Anthropic's headline numbers (own, Fable 5.2 vs Opus 5.5): FrontierSWE v2 69.9% vs 62.3%; Humanity's Last Exam with tools 74.2% vs 67.7%. The announcement names no default-model change in the Claude apps and no change to web-search/citation mechanics; Opus 5.5 is still the recommended daily driver. Sources: [platform.claude.com/docs/en/models/fable-5-2/overview](https://platform.claude.com/docs/en/models/fable-5-2/overview) and [anthropic.com/claude-fable-and-mythos-5-2](https://www.anthropic.com/claude-fable-and-mythos-5-2) (both read directly, 10 Nov 2026).

Claude Fable 5.1 / Mythos 5.1 pricing: $10/$50 per million input/output tokens: same nominal rate as Fable 5/Mythos 5: but cache reads are ~75% cheaper, making typical agentic workloads ~25% cheaper in practice (Anthropic's own framing). Fable 5.1 scores 52.6% on Terminal-Bench-Science; Mythos 5.1 access remains restricted to trusted-access programs (successor to "Project Glasswing"). Neither is a default in any AI-search product as of this refresh. Source: [anthropic.com/claude-fable-and-mythos-5-1](https://www.anthropic.com/claude-fable-and-mythos-5-1) (verified via WebSearch cross-corroboration: MarkTechPost, 9to5Mac, both 01 Sep 2026: direct WebFetch blocked by this session's proxy).

Claude Fable 5 / Mythos 5 pricing (superseded 01 Sep 2026): $10/$50 per million input/output tokens. Both were subject to US Department of Commerce export controls that suspended access; Anthropic began restoring Fable 5 on 01 Jul 2026 across Claude Platform, Claude.ai, Claude Code and Claude Cowork globally after the controls were lifted, with Pro/Max/Team/select-Enterprise users credited up to 50% of weekly usage limits through 07 Jul 2026 as compensation for the disruption. Source: [anthropic.com/news](https://www.anthropic.com/news).

Claude Opus 5 pricing: $5/$25 per million input/output tokens: identical to Opus 4.8, exactly half of Fable 5. Ships with an effort toggle (low/medium/high) letting users trade cost against capability per task. Anthropic's own benchmarks show Opus 5 ahead of Opus 4.8 on agentic coding, novel problem-solving, knowledge work, computer use and multidisciplinary reasoning; still behind Mythos 5 on cybersecurity tasks. Source: [anthropic.com/news/claude-opus-5](https://www.anthropic.com/news/claude-opus-5).

Claude Sonnet 5.5 (28 Sep 2026): mid-tier of the 5.5 family, positioned as faster and cheaper than Opus 5.5; Haiku 5.5 announced as coming "in the coming weeks" (secondary: Gizmodo, 28 Sep). Pricing $2/$10 per million input/output tokens (same as Sonnet 5), cache read $0.20, Batch -50%. Context 1M, max output 128k, adaptive thinking (default effort `high`), reliable and training knowledge cutoff Jun 2026. Five breaking changes vs Sonnet 5 (forced tool use errors, thinking blocks tied to model, `computer_20251124` rejected on Claude API/Google Cloud, advisor pairings, text between tool calls returned in `thinking` blocks). No documented change to Claude's web-search/citation mechanics. Deck Builder `claude` mapping left on `claude-sonnet-5` until Anthropic states a claude.ai default change. Source: [platform.claude.com/docs/en/models/sonnet-5-5/overview](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) (verified by direct fetch, 29 Sep 2026).

Claude Opus 4.5 deprecation (announced 23 Nov 2026): `claude-opus-4-5-20251101` and the `claude-opus-4-5` alias retire on the Claude API on 22 Jan 2027; Anthropic recommends migrating to Claude Opus 5.5. Not a model the Tracker calls and not a default in any AI-search product: no Deck Builder mapping change. Same release note: Enterprise Frontier Safeguards (beta, zero data retention with encrypted "Sealed Safety Data" kept in the customer's own cloud bucket). Source: [docs.claude.com/en/release-notes/api](https://docs.claude.com/en/release-notes/api) (read directly, 24 Nov 2026).

Claude Haiku 5.5 (07 Oct 2026): smallest tier of the 5.5 family, ID `claude-haiku-5-5` (Bedrock `anthropic.claude-haiku-5-5`). Pricing $0.10/$0.50 per million input/output tokens up to 100K-token prompts, $0.50/$2.50 above 100K; cache read $0.01 (<=100K), Batch -50%. Context 1M, max output 128K (300K on Batch with beta header), adaptive thinking (default effort `medium`), text and images in, text out, reliable and training knowledge cutoff Jun 2026, retirement not sooner than 7 Oct 2027. New tokenizer: same text counts ~30% more tokens than on Haiku 4.5, so the effective saving vs Haiku 4.5 ($1/$5) is smaller than the headline ~90%. Temperature/top_p/top_k non-default return 400. No documented change to Claude's web-search/citation mechanics. Source: [platform.claude.com/docs/en/models/haiku-5-5/overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview) (verified by direct fetch, 08 Oct 2026).

Claude Opus 5.5 (22 Sep 2026): pricing $4/$20 per million input/output tokens (-20% vs. Opus 5's $5/$25 on both legs; cache reads ~60% cheaper, which Anthropic frames as up to ~40% cheaper in practice for typical agentic workloads). Reliable knowledge cutoff June 2026. Available "on all platforms including AWS, Google Cloud, Microsoft Azure" per Anthropic's own announcement; that page does not state whether it becomes a new default anywhere. Sources: [platform.claude.com/docs/en/models/opus-5-5/overview](https://platform.claude.com/docs/en/models/opus-5-5/overview) (verified by direct fetch) and [anthropic.com/claude-opus-5-5](https://www.anthropic.com/claude-opus-5-5) (verified by direct fetch).

### Products and which model

- **claude.ai** (web): Sonnet 5 default for Free/Pro (since 30 Jun 2026); Opus 5 default for Max (since 24 Jul 2026, superseding Opus 4.8); Opus 5 also selectable on Pro as the strongest available option.
- **Claude Desktop**: same as claude.ai.
- **Claude Code (CLI + Web Routines)**: Sonnet 5 default; Opus 4.8 in Fast mode (released May 28 2026): not yet confirmed whether Fast mode moves to Opus 5.
- **API**: explicit model parameter required. IDs: `claude-opus-4-7`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001`.
- **Claude Tag**: Slack-native AI team member for Enterprise/Team customers, launched 23 Jun 2026 ([anthropic.com/news/introducing-claude-tag](https://www.anthropic.com/news/introducing-claude-tag)). Learns organizational context from channel history, executes multi-step tasks via @-mention, ambient mode proactively surfaces updates; no separate API. Anthropic disclosed 65% of its own product team's code is written by an internal version of it. No GEO/citation mechanic: internal productivity tool, not a search/retrieval surface; tracked here only for model-radar completeness.

### GEO-relevant notes

- Web search backend: **Brave Search**. Evidence: Brave on Anthropic's subprocessor list since 19 Mar 2025 (read via TechCrunch, 21 Mar 2025); in a canary-token experiment, Mar-Apr 2026, Claude's answers carried content served to Brave's crawler and to no Anthropic agent (Seiden et al., CCS 2026). Two further search subprocessors appeared in 2026 (TurboPuffer, Parallel Web Systems; secondary source, unconfirmed). Brave does not crawl what `Googlebot` may not crawl, so blocking `Googlebot` also removes a site from Claude's search answers. Conservative citation behavior: cites only when grounding specific claims.
- Bot user-agents: `ClaudeBot` (training), `Claude-User` (user-triggered fetch, e.g. the `web_fetch` tool, which caches by default and does not run JavaScript), `Claude-SearchBot` (search index, documented but nearly absent from logs and from the canary), `claude-code` (Claude Code CLI/SDK tool). Legacy `anthropic-ai` and `Claude-Web` superseded. See `frameworks.md` §2.
- API requires citations to be **shown to end users** when surfacing search results ([web search docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)).

---

## Google

### Current production models

| Model | Released | Context | Web grounding | Default in |
|---|---|---|---|---|
| **Gemini 3.5 Flash** | May 2026 (I/O) | 2M tokens | Yes | AI Mode (announced 23 May 2026), Gemini app free tier |
| **Gemini 3.5 Flash-Lite** | 21 Jul 2026 | 2M tokens | Yes | Routed for latency-sensitive Google Search queries (conversational intent, agentic search, document processing) and Gemini app; fastest/most cost-effective 3.5-class model (350 output tokens/sec) |
| **Gemini 3.7 Flash** | 13 Aug 2026 | not confirmed | Yes | Selectable in AI Mode via model picker for Google AI Pro/Ultra subscribers (English only) since 14 Aug 2026: built on Gemini 3.6 Flash, marketed as better instruction-following/intent understanding; opt-in, not yet the AI Mode default |
| **Gemini 3.8 Flash** | 02 Sep 2026 | not confirmed | Yes | Just released; not yet confirmed as default anywhere: AI Mode/AI Overviews remain on 3.5 Flash/Flash-Lite as of this refresh. Intro pricing $0.75/$3.75 per million input/output tokens through 31 Dec 2026 (same band as 3.7 Flash), rising to $1.50/$7.50 from 01 Jan 2027 |
| **Gemini 3.8 Flash Cyber** | 02 Sep 2026 | not confirmed | Yes | Companion release to 3.8 Flash; not yet confirmed as default anywhere. Same pricing schedule as 3.8 Flash |
| **Gemini 4 Argon** | 30 Sep 2026 (fonte secundária) | 1M output tokens (reportado) | Yes | Acesso faseado: parceiros de cibersegurança, depois clientes pagos/AI Ultra. Selecionável no AI Mode para AI Pro/Ultra a nível global desde 13 Out 2026 (SE Roundtable, secundária); opt-in, não é o default. Preço introdutório terminou a 30 Nov 2026; desde 1 Dez a tabela padrão é $4/$20 por milhão de tokens (pensamento incluído na saída), cache $0.20 ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), leitura direta 2 Dez 2026). **Descontinuado na API a 1 Dez 2026**: a partir de 15 Dez os pedidos a `gemini-4-argon` passam automaticamente para o `gemini-4-carbon`, ao mesmo preço ([changelog](https://aistudio.google.com/docs/changelog), leitura direta 4 Dez 2026). Não é chamado pelo Tracker |
| **Gemini 4 Carbon** | 28 Oct 2026 (anúncio); 10 Nov 2026 (acesso pago) | not confirmed | Yes | API paga (`gemini-4-carbon`, AI Studio, Gemini for business) e Gemini app/AI Mode só para Google AI Ultra desde 10 Nov 2026; opt-in no seletor, não é o default. Preço introdutório $2/$10 por milhão de tokens até 30 Nov 2026; **desde 1 Dez 2026 $4/$20** (pensamento incluído na saída), cache $0.20, confirmado no changelog da Gemini API (leitura direta 2 Dez 2026). Corte de conhecimento não publicado no post. Fonte: [blog.google, 10 Nov 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/), leitura direta |
| **Gemini 4 Hydrogen** | 12 Nov 2026 | 1M input, até 1M output (janela partilhada) | Yes | **Default no AI Mode desde 12 Nov 2026** e usado nas perguntas mais difíceis do AI Overviews (Robby Stein no X, via SE Roundtable, secundária); a Google escreve "Hydrogen is now available globally in Google Search for all users" e "across all supported AI Mode languages", com fan-out de consultas melhorado para "a broader range of helpful links" ([blog.google Search, 12 Nov 2026](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/), leitura direta). API para todos os tiers (`gemini-4-hydrogen`), Gemini app no seletor para todos e por seleção automática no free. $1.50/$7.50 por milhão de tokens, plano em toda a janela; cache implícita $0.075. Pensamento por defeito `high` (novo nível `xhigh`); ignora `temperature`/`top_p`/`top_k`; o output (com pensamento) partilha a janela, por isso tetos baixos de `max_output_tokens` cortam a resposta. Corte de conhecimento março 2026, no model card ([deepmind.google](https://deepmind.google/models/model-cards/gemini-4-hydrogen/), leitura direta 16 Nov; ver model_cutoffs.md). Fonte: [blog.google, 12 Nov 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) e [AI Studio, notas de migração](https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen), leitura direta |
| **Gemini 4 Neon** | 18 Nov 2026 | 1M tokens | Yes | Modelo do meio da família Gemini 4 ("Neon balances depth and efficiency": Carbon para o trabalho mais difícil e longo, Hydrogen para execução rápida). API paga (`gemini-4-neon`, AI Studio, a entrar em rollout), Gemini for business, Antigravity e Gemini app para Google AI Pro e Ultra. $3/$15 por milhão de tokens, cache $0.15 (-95%). Quatro níveis de pensamento, `high` por defeito, `xhigh` para o mais difícil. **Não é o default de nada**: o post não menciona AI Mode nem AI Overviews, que continuam no Hydrogen. Desde 3 Dez 2026 é selecionável no AI Mode para AI Pro e Ultra, ao lado do Hydrogen, que continua o default (Robby Stein no X, via [SE Roundtable](https://www.seroundtable.com/google-ai-mode-gemini-4-neon-42681.html), secundária; países não indicados). Corte de conhecimento março 2026, no model card ("adapted from Gemini 4 Carbon"; ver model_cutoffs.md). Fonte: [blog.google, 18 Nov 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) e [model card](https://deepmind.google/models/model-cards/gemini-4-neon/), leitura direta a 20 Nov |
| **Gemini Helium** | 18 Dec 2026 | 1M tokens (janela partilhada; 64K por pedido por defeito na API) | Yes | Sucessor do Hydrogen na gama rápida ("adapted from Gemini Hydrogen", model card). API para todos os tiers (`gemini-helium`, GA), AI Studio, Antigravity, Gemini for business, app Gemini (default do novo agente do Gemini) e **AI Mode só para assinantes Google AI Pro e Ultra**. $1.50/$7.50 por milhão de tokens, igual ao Hydrogen; a Google diz que iguala a inteligência do Hydrogen com mais de 40% menos fichas de saída no nível por defeito. Cinco níveis de pensamento (`minimal` volta). Corte de conhecimento março 2026 no model card. **Não é o default do AI Mode para todos nem do AI Overviews** segundo o post: o Tracker fica no `gemini-4-hydrogen` até a Google dizer o contrário. Fontes: [blog.google, 18 Dez 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [model card](https://deepmind.google/models/model-cards/gemini-helium/), leitura direta 19 Dez 2026 |
| **Gemini 3.5 Pro** | May 2026 (I/O) | 2M tokens | Yes | Gemini Advanced ($), Workspace integrations |
| **Gemini 2.5 Pro** | Dec 2025 | 1M tokens | Yes | **Descontinuado na Gemini API a 1 Dez 2026**: os pedidos a `gemini-2.5-pro` são reencaminhados automaticamente para `gemini-3.8-flash` e faturados ao preço do 3.8 Flash. Fonte: [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), leitura direta 2 Dez 2026 |
| **Gemini 2.5 Flash** | Dec 2025 | 1M tokens | Yes | **Descontinuado na Gemini API a 1 Dez 2026**: os pedidos a `gemini-2.5-flash` vão para `gemini-3.5-flash-lite`, faturados ao preço do Flash-Lite; o `gemini-2.5-flash-lite` continua disponível. Fonte: [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), leitura direta 2 Dez 2026 |
| **Gemini 2.0 Flash** | Feb 2025 | 1M tokens | Yes | **Deprecated path**: clients still on this should migrate |

### Products and which model

- **Google Search AI Overviews**: Gemini 3.5 Flash since I/O 2026 (replacing 2.5 Flash). Since 12 Nov 2026, **Gemini 4 Hydrogen** is used "for your hardest questions in AI Overviews" (Robby Stein on X, via SE Roundtable, secondary): a routing tier, not a confirmed full replacement. Uses **same Google index as classic Search** ([Search Central docs](https://developers.google.com/search/blog/2026/05/a-new-resource-for-optimizing)). Since 21 Jul 2026, Google routes some Search queries to **Gemini 3.5 Flash-Lite** instead, depending on the question: not yet confirmed whether this is a partial replacement or an additional latency tier ([blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)).
- **Google AI Mode**: **Gemini 4 Hydrogen is the default since 12 Nov 2026**, in all AI Mode languages, with an upgraded query fan-out that Google says connects users to "a broader range of helpful links than before" ([blog.google](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/), read directly; "new default model in AI Mode", Robby Stein on X via SE Roundtable, secondary). Before that: Gemini 3.5 Flash globally since I/O 2026; >1B monthly users declared at I/O (AI Overviews separately declared 2.5B monthly active users at the same I/O 2026 keynote: [blog.google](https://blog.google/products-and-platforms/products/search/search-io-2026/)). Flash-Lite routing (see above) also applies here for conversational/agentic queries. Since 14 Aug 2026, Google AI Pro/Ultra subscribers (English only) can opt into **Gemini 3.7 Flash** via the model picker: not a default change, but the first paid-tier model choice inside AI Mode itself ([Search Engine Land](https://searchengineland.com/gemini-3-7-flash-rolling-out-in-google-search-485058), 14 Aug 2026). **Gemini Helium (18 Dec 2026)**: rolling out in AI Mode for Google AI Pro and Ultra subscribers only ([blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), read directly 19 Dec); the post does not make it the default for other users, so Hydrogen remains the AI Mode default for the population the Tracker captures (logged out).
- **Gemini app / Gemini Advanced**: 3.5 Pro for paid tier.
- **Vertex AI / AI Studio**: exposes all current generation models with explicit selection.
- **Image creation and editing in Search, AI Mode and Lens (8 Dec 2026)**: **Nano Banana 3** powers image creation and editing in Search (ask for an image), in AI Mode and the search box (+ menu, upload and edit) and in Lens (Create), "in all supported AI Mode locations and languages", signed-in users 18+ ([blog.google](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/), read directly 9 Dec 2026). Same day `gemini-nano-banana-3` went GA on the Gemini API paid tier (no free tier), up to 8K output, layered SVG, with Google Web and Image Search grounding ([Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog)). Generative, not retrieval: no documented change to which pages AI Overviews or AI Mode cite.
- **Search Agents** (launched I/O 2026, 27 Jun): background information agent for AI Pro/Ultra subscribers; runs continuously and pushes notifications with source citations without an active query. See `frameworks.md` §5 "Passive discovery" for the GEO implication.

### GEO-relevant notes

- AI Overviews and AI Mode draw from **the same crawl, same index, same core ranking** as classic Search. Per Google, "no additional technical requirements beyond SEO best practices" to appear in either.
- **Query fan-out**: an AIO query is decomposed into multiple sub-queries; pages ranking outside top-3 of any single query can still cite if they rank well across the sub-query *set*.
- Bot user-agent: `Googlebot` for crawl; `Google-Extended` as control token to opt out of Gemini training/grounding without affecting Search ranking. See `frameworks.md` §2.
- AI Overview presence: ~50% of queries (BrightEdge avg early 2026); 82% in B2B Tech specifically.
- **Personalisation (23 Nov 2026)**: Google says users "will start seeing more personally relevant responses in AI Overviews and AI Mode, tailored to your recent search context", and Personal Intelligence in AI Mode can now read Google Wallet (rolling out), with Drive and the Gemini app "in the coming weeks", joining Gmail, Calendar and Photos; opt-in, settings in Search Personalization ([blog.google](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/), read directly). Practical consequence: a logged-out, history-free capture (what the Tracker records) is a baseline, and what a signed-in buyer mid-research sees can differ from it. Markets not stated.
- **Core updates now preannounced; ranking and AI-control docs (24 Nov 2026)**: the November 2026 core update finished on 24 Nov, and the same day Google preannounced a December 2026 core update on the Search Status Dashboard ("multiple improvements" to how systems understand and rank content, including for longer and more complex questions, and better personalized results for people with personalization on; all locations and languages; start date to be announced) ([status.search.google.com](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X), read directly). New Search Central ranking hub with a "stay informed" page that commits to pre-announcements, rollout starts and completion notices on the dashboard ([developers.google.com/search/docs/ranking/stay-informed](https://developers.google.com/search/docs/ranking/stay-informed)). Companion docs on AI attribution and on training vs grounding controls: see `frameworks.md` §2 (`Google-Extended`) and §5.
- **December 2026 spam update (8 Dec 2026)**: released 8 Dec 00:29 PST, global and all languages, rollout "may take up to a week"; runs alongside the December 2026 core update, still open since 24 Nov ([Search Status Dashboard](https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z), read directly 9 Dec 2026). Two overlapping rollouts: no ranking or AI-citation movement in December can be attributed to one of them until both close. Update: rollout complete as of 9 Dec 2026 ("The rollout was complete as of December 9, 2026", same incident page, read 10 Dec 2026), about 1 day 4 hours; the December core update remains open.
- **December 2026 core update start confirmed; January 2027 core update preannounced (16 Dec 2026)**: the Search Status Dashboard now says the December 2026 core update was released on 2 Dec 2026 ("may take up to 3 weeks"), posted on 16 Dec, two weeks after the start; the same day Google preannounced a January 2027 core update "which focuses on improving how our systems evaluate content, including freshness, especially when people ask longer, more complex questions", all locations and languages ([December incident](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X), [January incident](https://status.search.google.com/incidents/fU879N8NogSGvAqh2dqp), read directly 17 Dec 2026). Consequence for the Tracker: any AIO or ranking movement from 2 Dec onwards sits inside the December rollout, which had overlapped the 8 to 9 Dec spam update; the January update will start before the December window can be read clean. Update: "The rollout was complete as of December 18, 2026" (incident page, read 19 Dec 2026; the dashboard dates the incident from 24 Nov 07:02 to 18 Dec 02:10 PST, i.e. it counts from the preannouncement).
- **AI-free Search for schools and minors (16 Dec 2026)**: following an agreement with the US Federal Trade Commission, Google says that "in the coming months" K-12 school administrators globally can choose a version of Search without AI Overviews, AI Mode or Lens (Web, Images, Videos, News and Books tabs stay), and parents can do the same for their children's accounts through Family Link; Gemini stays off by default for schools, and Guided Learning in AIO and AI Mode is in pilot for schools that opt in ([blog.google](https://blog.google/products-and-platforms/products/education/ai-products-controls/), read directly 18 Dec). SE Roundtable reports a USD 1 billion settlement (secondary). Caveat: changes who sees AIO (students on managed or supervised accounts), not how sources are chosen; no effect on B2B audiences.
- **Signed-out results capped at 30 (16 Dec 2026)**: since about 00:25 UTC on 16 Dec, a signed-out Google search that asks for results beyond position 30 gets a "Sign in to continue" page; reported by Keyword.com, AccuRanker and DataForSEO from their own checks in the US, UK, Germany and Canada ([Search Engine Journal](https://www.searchenginejournal.com/google-rank-trackers-hit-a-sign-in-wall-after-30-results/601921/), secondary; no Google statement). Rank trackers now show the last seen position below 30. Positions 1 to 30 and the AI Overview are unaffected.
- **Gemini 4 cache writes become paid (from 12 Jan 2027)**: announced 11 Dec 2026 in the Gemini API changelog and caching docs (ai.google.dev/gemini-api/docs/caching, read directly 12 Dec). Before: implicit caching on Gemini 4 with no cache-write charge, reads at 0.05x. After: tokens written to the cache cost 1.25x the tier's base input rate, with a guaranteed minimum 5-minute TTL for the 0.05x read rate; `cache_control: {mode: off}` on a request pays 1.0x instead. Applies to `gemini-4-hydrogen` (the Tracker's Gemini model), Neon, Carbon and Argon; Gemini 3.x and earlier and the Batch API unchanged. Single-turn, non-repeating prompts above the 4,096-token caching floor are the workloads that pay more.
- **Search Live visual responses (10 Dec 2026)**: Search Live shows on-screen visuals with web links next to the spoken answer, powered by a new Gemini 4 Live model, in all AI Mode locations and languages ([blog.google](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)). Voice surface; no documented change to which sources are cited.

---

## Microsoft

### Current production models

| Model | Used in | Notes |
|---|---|---|
| **GPT-5** (via Azure OpenAI) | Bing Copilot | Microsoft partners with OpenAI for frontier model access |
| **GPT-5.6: Sol** (via Azure OpenAI) | Microsoft 365 Copilot (Word, Excel, PowerPoint, Chat, Cowork) | Preferred model since 9 Jul 2026; Copilot may auto-select it or expose it via a model picker depending on region/tenant |
| **GPT-4o** | Legacy Copilot fallback | Being phased out |
| **Phi-4** (Microsoft internal) | Edge Copilot sidebar, lightweight tasks | Open weights, ~14B params |

### Products

- **Bing Copilot**: GPT-5 with Bing index for retrieval and citation. No evidence found (as of 17 Jul 2026) that this AI-search-facing surface has moved to GPT-5.6: distinct from the Microsoft 365 Copilot productivity product below.
- **Microsoft 365 Copilot**: GPT-5.6 Sol (preferred model since 9 Jul 2026, replacing GPT-5) + customer's Graph data via Microsoft Search. Productivity assistant embedded in Office apps, not an AI search engine: tracked here for completeness, not part of the Deck Builder `copilot` engine (which represents Bing Copilot).
- **Bing Webmaster Tools AI Performance**: first-party telemetry of Copilot citations, public preview since 9 Feb 2026.

### GEO-relevant notes

- Bing is the underlying index for Copilot: Copilot sends a short generated query to the Bing service and composes the answer from what Bing returns (Microsoft Learn, 29 Oct 2026). Corrected 8 Nov 2026: this line used to say Bing is also the index for ChatGPT Search. ChatGPT's answer text comes from OpenAI's own index (`OAI-SearchBot`); Bing results may help ChatGPT discover URLs, weight unmeasured. Microsoft Web IQ (2 Jun 2026) has no primary source saying it powers ChatGPT. See `como-os-motores-leem.md`.
- Microsoft (Fabrice Canel, Mar 2025) publicly stated schema helps Copilot understand content. See `frameworks.md` §3.

---

## Perplexity

### Models

Perplexity uses a multi-model architecture: user can select per-query.

| Model | Source | Default for |
|---|---|---|
| **Sonar / Sonar Pro** | Perplexity-trained | Free tier default |
| **GPT-5** | OpenAI via API | Pro tier "best for advanced queries" |
| **Claude Sonnet 4.6** | Anthropic via API | Pro tier "best for writing" (note: secondary-sourced reports, TechCrunch via news-feed 2026-07-31, say Perplexity Search/Computer moved to **Claude Opus 5** the week of 24 Jul 2026: not yet confirmed against Perplexity's own docs/changelog; row left unchanged pending primary-source confirmation) |
| **Gemini 3.5 Pro** | Google via API | Pro tier "best for research" |
| **DeepSeek V3.5** | DeepSeek via API | Pro tier "best for math" |

### GEO-relevant notes

- Citation density: **~21.9 citations/answer** vs ChatGPT's ~7.9 (Profound). Highest in industry.
- Heavy Reddit (~46.7% of top citations) and YouTube (~14%) bias.
- Retrieval: own index of 200 billion+ URLs; an ML model decides whether and when to re-index each URL; documents are split into self-contained passages at indexing time and ranked hybrid (lexical + semantic, then cross-encoder) at query time ([Perplexity Research](https://www.perplexity.ai/hub/blog/architecting-and-evaluating-an-ai-first-search-api), 25 Sep 2025). The canary experiment (Seiden et al., CCS 2026) also saw content served to `Googlebot` in Perplexity answers.
- Bot user-agents: `PerplexityBot` (indexing: the agent that matters for inclusion), `Perplexity-User` (user-requested visits, **does not respect robots.txt** per Perplexity's own docs; not observed feeding answers in the canary). Cloudflare alleged undeclared crawlers Aug 2025 (disputed). See `frameworks.md` §2.

---

## Meta

### Current production models

| Model | Released | Open weights | Used in |
|---|---|---|---|
| **Llama 5** | Apr 2026 | Yes (405B, 70B, 8B) | Meta AI across FB/IG/WhatsApp/Threads |
| **Llama 4** | Jul 2025 | Yes | Still available |
| **Llama 4 Behemoth** | Aug 2025 | Yes (2T params, distilled) | Research use |

### GEO-relevant notes

- Meta AI is integrated into FB/IG/WA/Threads but does not return source citations the way Google AIO or Perplexity do: citation tracking on Meta surfaces is immature.
- Bot user-agent: `Meta-ExternalAgent` for training; `FacebookBot` historically for link previews now also training. `Meta-WebIndexer` is the crawler Meta names for citing and linking content in Meta AI answers (Meta Web Crawlers docs, updated 21 May 2026, read 23 Nov 2026).
- **Radar note (07 Sep 2026, secondary-sourced, not primary-confirmed):** Meta's frontier model development appears to have moved to a new closed-weights line, "Muse Spark," under a new Meta Superintelligence Labs unit: reported flagships "Muse Spark 1.3" (2 Sep 2026) and "Muse Voice Transcribe" (1 Sep 2026), via VentureBeat/The New Stack; ai.meta.com not directly accessed this session. An open-weights Muse Spark release is reportedly promised but undated. Llama 5 remains the current open-weights flagship and the `llama` Deck Builder mapping is unaffected: this is awareness only until an open-weights successor ships.

---

## xAI

| Model | Released | Context | Used in |
|---|---|---|---|
| **Grok 4.7** | 21 Sep 2026 | 500k | xAI API (`grok-4.7`), Grok Build, Cursor; phased rollout across GitHub Copilot (Pro/Pro+/Max/Business/Enterprise). New, larger base model than 4.6 with a longer RL run on harder, multi-hour tasks; same price as predecessor ($2/$6 per 1M tokens). Not directly confirmed (`WebFetch` to x.ai/docs.x.ai blocked this session); corroborated by 5+ independent tech aggregators (MarkTechPost, XenoSpectrum, kingy.ai, Superpower Daily, Android Headlines), none contradicting. **Not confirmed** whether grok.com's consumer default (what the Tracker measures) has switched to this model: Deck Builder `grok` row left on `grok-4.3` pending direct confirmation. |
| **Grok 4.6** | 12 Aug 2026 | not confirmed | X (Twitter) integrated, grok.com, xAI API; added to Perplexity's **Agent API** (developer/agent-building product, distinct from Perplexity's consumer Search) alongside DeepSeek V4 Flash and NVIDIA Nemotron models the same week ([Perplexity changelog](https://docs.perplexity.ai/docs/resources/changelog)) |
| **Grok 4** | Feb 2026 | 1M tokens | X (Twitter) integrated, grok.com |
| **Grok 3** | Aug 2025 | 256k | Legacy, still in API |

### GEO-relevant notes

- Grok citation behavior poorly documented publicly. Some tracking via Profound and Goodie (which monitor Grok among 9+ engines).
- Web search: xAI documents only that Grok searches and browses "in real time", with no crawler, IP list or search provider published. In the canary experiment (Seiden et al., CCS 2026) Grok used content served to `Googlebot` (Google results via an intermediary) and to generic Chrome/Safari agents, still served a week after the site went offline. X (Twitter) data is a separate source. See `como-os-motores-leem.md`.
- Grok 4.6's addition to third-party agent products (Perplexity Agent API, Cursor, OpenRouter) is a distribution/reach signal, not a citation-surface change: it does not alter how Grok itself sources or cites content in grok.com/X answers.
- **Naming caveat (22 Sep 2026):** several secondary sources covering the Grok 4.7 launch refer to the vendor as "SpaceXAI" rather than "xAI". No primary source (x.ai) was reached this session to confirm or deny a rebrand; treated as unconfirmed and not adopted in this file.
- **Correction (22 Sep 2026):** the 15 Sep 2026 entry in this file/news-feed recorded that Musk had "dropped" Grok 4.7 in favor of jumping straight to a 2.5T-parameter Grok 4.8 (X posts, 13-14 Sep, no Tier 1 source). Today's release shows that reading was wrong, or the plan changed again without announcement: a real Grok 4.7 shipped, documented by multiple independent tech outlets, and Grok 4.8 still has no dedicated page.

---

## DeepSeek

| Model | Released | Open weights | Notes |
|---|---|---|---|
| **DeepSeek V4.1-Flash** | 10 Sep 2026 | not confirmed | `deepseek-flash`, 552B MoE backbone, causal encoder-decoder architecture, up to 1M-token context. Confirmed executed: `deepseek-v4-pro` traffic routes to it from 04:00 UTC 14 Sep 2026 (Flash rate, "until V4.1-Pro launches"); `deepseek-v4-flash`/`deepseek-v4-flash-vision-exp` already routed to it since 10 Sep 2026. Not verified by direct fetch (`api-docs.deepseek.com/updates/` identified but `WebFetch` blocked this session); corroborated by 5+ independent secondary sources converging on the same routing chain and dates. Reflected in the Deck Builder mapping below as of 14 Sep 2026. **Snapshot update 14 Dec 2026 (read directly 16 Dec, [api-docs.deepseek.com/updates](https://api-docs.deepseek.com/updates)):** `deepseek-flash` now serves DeepSeek-V4.1-Flash-1214 across web, app and API, same call and same price; DeepSeek reports gains over the 1017 snapshot on agentic coding and computer use and fewer waits through parallel tool calls. No knowledge cutoff stated. The IDs routed to V4.1-Flash (including `deepseek-v4-flash`, the Tracker's call) now reach this snapshot: a new corpus for the measurement, so week-over-week DeepSeek movement around 14 Dec may be the model, not the client |
| **DeepSeek V4-Flash-Vision-Exp** | API live 21 Aug 2026; open weights (MIT) 31 Aug 2026 | Yes | Multimodal variant, 284B total/13B active MoE, 1M-token context; retired 10 Sep 2026, ID temporarily routed to V4.1-Flash |
| **DeepSeek V4-Pro** | 13 Aug 2026 | Yes | GA upgrade over V4; ID temporarily routed to V4.1-Flash from 14 Sep 2026 (see V4.1-Flash row) |
| **DeepSeek V4** | Mar 2026 | Yes | Frontier-tier reasoning at fraction of frontier cost |
| **DeepSeek V3.5** | Dec 2025 | Yes | Earlier reasoning model |
| **DeepSeek R1** | Jan 2025 | Yes | Pure reasoning, no tools |

### GEO-relevant notes

- Tracked by Profound, Goodie and Semrush AI Toolkit among monitored engines.
- China-based; geographic/regulatory considerations for some clients.
- **API web search (13 Nov 2026, read directly):** the DeepSeek API now exposes the app's capabilities: built-in web search with citations (`deepseek_web_search`, non-thinking mode), search during multi-step reasoning, URL reading (`deepseek_read_url`), plus standalone Search/Fetch APIs, on `deepseek-flash` across Messages, Responses and Chat Completions; tool calls run server-side; $0.75 per 1,000 search or fetch uses on top of tokens; public-facing apps must enable safety checks ([api-docs.deepseek.com/news/news261113](https://api-docs.deepseek.com/news/news261113), [pricing](https://api-docs.deepseek.com/quick_start/pricing)). Search provider and crawler not documented. For the Tracker, it makes an `augmented` DeepSeek reading possible through the API, where until now only `knowledge` was measurable.
- **Correction (07 Sep 2026, daily-agent):** this file previously listed "DeepSeek-V4-Flash-Vision-Exp" as an unconfirmed rumor from weak secondary sources (as of the 06 Sep 2026 refresh). It is confirmed: API live 21 Aug 2026, open weights (MIT license) published on Hugging Face 31 Aug 2026, 284B total/13B active parameters (MoE), 1M-token context. No disclosed change to citation/retrieval mechanics from the multimodal capability itself; flagged here as a radar correction, not a GEO-mechanic change.
- **Price change (10 Sep 2026, daily-agent, upgraded 12 Sep 2026):** DeepSeek-V4.1-Flash reported pricing $0.15/$0.60 per 1M input/output tokens off-peak, $0.30/$1.20 peak (peak windows 01:00-04:00 and 06:00-10:00 UTC weekdays, same schedule as the existing `deepseek-v4-flash` row in `## Token prices`); cache hits $0.003/$0.006. On the 11 Sep 2026 refresh this was flagged as an aggregator-only rumor, not carried into this file. Today's research found a primary-source URL (`api-docs.deepseek.com/news/news260910/`) matching the claim, plus 3+ independent secondary sources converging on identical specs: upgraded from "unconfirmed" to "release material, primary URL identified but not yet fetched directly." The `## Token prices` row for `deepseek-v4-flash` and the Deck Builder mapping are deliberately NOT changed yet: the reported migration (`deepseek-v4-pro` traffic to V4.1-Flash) takes effect 14 Sep 2026, and this file updates money/mapping rows only once a change is live, not before. Revisit after 14 Sep to confirm the exact API model ID and flip the mapping if it has in fact replaced `deepseek-v4-flash`.
- **Confirmation (13 Sep 2026, daily-agent):** two independent research passes today both located DeepSeek's own announcement page by name (`deepseek.com/en/news/deepseek-v4-1-flash/`), not just the `api-docs.deepseek.com` URL cited on 12 Sep; still not fetched directly this session (`WebFetch` blocked), but the official domain is now named consistently, not just inferred from aggregators. No change to specs/pricing already recorded above. The traffic migration remains scheduled for 04:00 UTC 14 Sep 2026 (tomorrow): confirm on the next refresh whether it actually occurred before flipping the Token Prices row or the Deck Builder mapping.

---

## Mistral

| Model | Released | Open weights | Notes |
|---|---|---|---|
| **Mistral Large 3** | Oct 2025 | No (API only) | Frontier European alternative |
| **Mistral Small 3** | Nov 2025 | Yes | 24B params |
| **Codestral 25** | Jan 2026 | Yes | Code-specialized |
| **Mistral 5 Flash / Mistral 5 Nano** | 17 Dec 2026 (preview público) | Yes | Flash: MoE de 422B (24B ativos), pré-treinado com a NVIDIA (Nemotron Coalition), 1M de contexto, saída até 256K, para agentes e código (`mistral-5-flash`). Nano no mesmo anúncio. Sem indicação de que passem a default do Le Chat; o Tracker continua no `mistral-large-latest`. Fonte: [changelog da Mistral](https://docs.mistral.ai/getting-started/changelog) e [página do modelo](https://docs.mistral.ai/models/mistral-5-flash), leitura direta 19 Dez 2026 |

### GEO-relevant notes

- Le Chat (Mistral's consumer product) has web search. Citation tracking thin in public studies: under-represented in Profound/Peec dashboards.
- European positioning relevant for EU clients with data residency concerns.
- **"Agentic Search" (20 Aug 2026)**: the API gained 5 tool operations (search/open/navigate/read/grep) that let the model actively open and verify documents instead of relying only on pre-cut retrieval chunks; FinanceBench accuracy rises from 26.7% to 86% with the mode active. **Corrects this file's prior standing claim** ("the API exposes no first-party search," last true as of Jun 2026): Mistral's API-level product now does expose active, verifiable search, not just training memory. Source: [mistral.ai/news/agentic-search](https://mistral.ai/news/agentic-search) (WebFetch blocked by this session's proxy; corroborated via WebSearch). See `daily-agent/news-feed.md` 2026-09-04 and `references/engine_playbooks.md` (block `mistral`, PT+EN).

---

## Cross-vendor patterns to know

### Web search ≠ training

A model with "web search" enabled retrieves and cites pages at query time. Without it, the model recalls from training data: no live citation. **Critical distinction for GEO**: only the web-search variant of a model can cite your site.

### Context window inflation

All major frontier models 2026 ship with ≥1M token contexts. This means a single answer can pull in many more candidate pages than was true in 2024-2025. Practical effect: **citation ceilings have not increased proportionally** (Perplexity still ~22 cit/answer, ChatGPT still ~8). The model has room to consider more, but answer surface area is bounded.

### Multimodal grounding

GPT-5, Claude 4.6+, Gemini 3.5 all accept image input and can cite image sources. Image SEO (alt text, surrounding context, image schema) becomes a citation surface. Limited public data on how often this is triggered in practice.

### Reasoning vs retrieval

Reasoning models (o1, o3, DeepSeek R1) typically do **not** browse the web. They reason from training-data knowledge. If a client query needs "what's the latest," reasoning models are the wrong choice: the user should explicitly enable web-search mode or switch to a retrieval-augmented model.

---

## Practical advice for clients

### "Should I upgrade from Gemini 2.x to 3.5?"

For most use cases, **yes: at least 2.5 → 3.5 Flash**. Concrete reasons:
- 2.0 Flash deprecation path announced; will lose support in Vertex AI by Q4 2026.
- 3.5 Flash matches 2.5 Pro on most benchmarks at lower cost.
- 3.5 series is what powers AI Mode and AI Overviews: testing against 2.x means testing against a model variant Google no longer uses for end users.

Exceptions: legacy integrations with custom prompts tuned to 2.0 output style may need re-tuning before migrating.

### "Which model should I use to test how my brand appears in AI search?"

Match the production target:
- Testing Google AI Mode → Gemini 3.5 Flash in Gemini app (not API directly: API has different prompts).
- Testing ChatGPT Search → GPT-5 in ChatGPT with web search enabled.
- Testing Perplexity → Perplexity Pro with all models selected (default mix).
- Testing Bing Copilot → Bing Copilot in Edge browser (not API).

Vendor monitoring tools (Profound, Peec, Otterly) automate this: see `tools.md`.

### "What's the cheapest way to test prompts at scale?"

DeepSeek V4 (open weights, ~$0.10 per million tokens vs $5 for GPT-5) for bulk evaluation. Validate hits with a small sample against the frontier model your client actually uses.

---

## What's NOT in this file (intentional)

- Detailed benchmark scores (MMLU, etc.): `benchmarks.md` doesn't track LLM capability benchmarks; that's vendor marketing terrain. We track GEO/AEO citation behavior, not raw model intelligence.
- Pricing: moves too fast. Check vendor pricing pages directly when quoting clients.
- Roadmap rumors: only released and shipping models. Speculation goes nowhere productive.

---

## Vendor behavior changes (not just model releases)

This file tracks **how each vendor works right now**, not only which model they ship. Behavior changes matter as much as model releases: sometimes more, because they directly affect citation outcomes without any new model being announced.

Examples of behavior changes that warrant updating this file (and `frameworks.md` §5):

- **Citation mechanics**: vendor changes how citations are surfaced (inline → footnote, density, source caps).
- **Crawler compliance**: new bot user-agent, change in `robots.txt` compliance posture, alleged stealth crawling reports (e.g., Cloudflare on Perplexity Aug 2025).
- **Query mechanics**: Google adding/removing query fan-out, reformulation logic, sub-query weighting in AI Mode.
- **Source weighting**: sudden shift in domain preferences (e.g., Perplexity boosting Reddit, ChatGPT increasing Wikipedia share).
- **Web search defaults**: vendor turning web search on/off by default per tier (ChatGPT free vs paid, Claude Pro vs API).
- **Index behavior**: Bing reindex frequency, Google AIO trigger threshold changes, what proportion of queries actually invoke web search.
- **API surface changes** affecting AI search products (e.g., schema requirement changes, prompt format updates).
- **Pricing/access changes** that bottleneck citations (rate limits, country restrictions).

When the daily agent detects such a change in primary sources (Tier 1 in `daily-agent/daily-prompt.md`), it updates the relevant vendor section here, not just the news-feed entry. The news-feed records the announcement; this file records the new state of the world.

---

## Maintenance

Update this file when:
- A major vendor releases a new flagship (any of the 8 above).
- A vendor changes the default model in one of its key products (especially AI Overviews / ChatGPT Search / Copilot: these affect GEO observations).
- A model's web-search / citation behavior changes materially.
- A vendor changes how its AI search product works in any of the dimensions listed in "Vendor behavior changes" above.

The `daily-agent/news-feed.md` carries the running record between refreshes: consult both when answering "what's current?" questions.

---

## Tracker buyer defaults

**Single source of truth for WHICH MODEL THE TRACKER CALLS**, and for which
product tier that model represents. Read at runtime by
`destaque-ai-tracker`; the Deck Builder does not read this section.

Why a section of its own, and not a third column on the mappings table
above (09 Sep 2026, founder: *"eu não vou ficar mudando no Vercel os
modelos na mão, tem que ser automático"*):

- `production` and `cost_optimized` are about **our** cost tiers. This is a
  different axis: **what the buyer actually meets**. Since GPT-5.6, a paid
  ChatGPT user and a free one get different models, so "the ChatGPT model"
  is no longer one thing.
- Until today the Tracker's ChatGPT model came from a Vercel env var
  (`TRACKER_MODEL_CHATGPT`), invisible to everyone: it ran `gpt-5.6-luna`
  while this file said `gpt-5.6-sol`, and `gpt-5.6-luna` is a cheap API
  variant that **no ChatGPT user of any tier ever meets**. A measurement
  decision was living in a place nobody reads.

| Engine | Buyer model | Plan measured | Tracker calls | Why different |
|---|---|---|---|---|
| `chatgpt` | `gpt-5.6-luna` | ChatGPT Free/Go default | `gpt-5.6-luna` |: (see the note below: this row said `gpt-5.5-instant` until 11 Sep 2026, and OpenAI no longer serves it) |
| `claude` | `claude-sonnet-5` | Claude Free/Pro default | `claude-sonnet-5` |: |
| `gemini` | `gemini-4-hydrogen` | AI Mode default (desde 12 Nov 2026) | `gemini-4-hydrogen` |: (era `gemini-3.5-flash` até 17 Nov 2026; o founder mandou trocar: é o que a aplicação Gemini e o AI Mode mostram esta semana. O Tracker sobe o tecto de saída para 16384 e o prazo para 240 s antes de ler esta linha) |
| `grok` | `grok-4.3` | grok.com default | `grok-4.3` |: |
| `deepseek` | `deepseek-v4-flash` | chat.deepseek.com default | `deepseek-v4-flash` |: |
| `perplexity` | `sonar-pro` | Perplexity default answer engine | `sonar-pro` |: |
| `mistral` | `mistral-large-latest` | Le Chat default | `mistral-large-latest` |: (see the note below: this row was the `small` from 28 Aug to 09 Sep 2026) |

### The `mistral` row went back to the large (09 Sep 2026)

Kept as a note rather than in the table's last column, because the two IDs
now match and the contract below reserves that column for a live exception.
Written down so the trade-off is not re-learnt from scratch.

**What was measured on 28 Aug 2026, and still stands.** `mistral-large-latest`
generates **9.2 output tokens/s**; every other engine we measure runs 77-92
(deepseek 91.7, claude 79.0, grok 78.8, gemini 78.1, chatgpt 78.0, perplexity
77.2). It is not writing more: DeepSeek writes 1,647 tokens in 18 s, the large
writes 1,807 in 195 s. Fifty prompts became hours, the search half averaged
137 s per call and never got past 12 of 50, and the Congruent audit of 27 Aug
failed **28 of 28 on timeout** while the other twelve engines had zero errors.
The `small` was the answer then (founder: *"50 small, segue"*).

**Why the founder reversed it (09 Sep 2026, *"vamos voltar o mistral para o
large"*).** The `small` is not what a Le Chat user meets, and this whole
section exists to measure what the buyer meets. A fast measurement of the
wrong model is not a measurement.

**What is different now, and what is not.** The per-call ceiling is 240 s,
chosen against calls that actually passed (175-192 s), and a timeout is now
retried with backoff instead of dying on the first attempt. A call that still
exceeds it lands in the row's `error` column, so a slow week shows up as
missing measurements rather than as silence, and the gap rerun can fill it
without paying for the rest. What has **not** changed is the 9.2 tokens/s: if
the audit starts leaving Mistral rows unmeasured, this is the cause, and the
choice is between the `small` and a longer ceiling, not between the `small`
and better luck.

### Reading contract

1. Locate `## Tracker buyer defaults`.
2. Read the table with header `| Engine | Buyer model | Plan measured | Tracker calls | Why different |`.
3. Strip backticks from the IDs. **`Tracker calls` is the ID to invoke**;
   `Buyer model` is what the client is told is being measured.
4. An engine missing from this table falls back to the `## Deck Builder API
   mappings` row for the audit tier. A missing section means the old
   behaviour applies whole.
5. Where `Tracker calls` differs from `Buyer model`, the difference is a
   deliberate operational exception and the reason belongs in the last
   column. A blank reason with different IDs is a bug in this file.

### Maintenance

Changing what the Tracker calls is a commit here, never an environment
variable. **There is no env override any more** (09 Sep 2026, second
revision of the day): `TRACKER_MODEL_<ENGINE>` used to be kept as an
"emergency hatch", and in the same day it was first mistaken for dead and
then silently ignored by the new table while the engine card still showed
an `env` badge. A hatch nobody can see, or that looks live and is not, is
worse than none. An ID that does not exist at the vendor is fixed here,
with a commit, which the Tracker picks up within the hour. The only other
state is "the skill was unreachable and the in-code fallback ran", and the
engine card shows a `recurso` badge when that is the case.

### The `chatgpt` row 404'd in production (11 Sep 2026)

**A tabela mandava chamar um modelo que a OpenAI já não serve.** A primeira
auditoria a correr depois de esta secção passar a decidir devolveu
`404 The model 'gpt-5.5-instant' does not exist or you do not have access to
it` em **32 de 32 chamadas** do ChatGPT (Congruent, semana de 14 Set). O
cartão do motor ia a zero e o custo da semana perdia o motor mais caro.

**A contradição estava dentro deste ficheiro, em três sítios:**

| Onde | O que dizia | Data |
|---|---|---|
| esta tabela | `gpt-5.5-instant` | 09 Set |
| o caveat da tabela de mappings | "free/Go still default to `gpt-5.5-instant`" | 11 Jul |
| o histórico de refreshes | "**GPT-5.6 Luna** the default for Free/Go users" | 10 Ago |

A 10 de Agosto a mudança foi registada no histórico e **nem a tabela nem o
caveat foram actualizados**. Ficaram os três a coexistir, e a tabela é a
única que o código lê.

**A LIÇÃO, e é para o daily-agent:** registar uma mudança de modelo no
histórico não é absorvê-la. Um default novo muda TRÊS sítios neste ficheiro,
e o que decide é a tabela. Uma nota de refresh que diz "o default passou a
X" e deixa a tabela em Y é uma contradição que só se descobre quando uma
auditoria paga devolve 404.

Não foi descoberta antes porque nenhuma auditoria correu entre 09 Set 18:18
(quando esta secção passou a mandar) e 11 Set 14:17. Antes disso, uma
variável de ambiente na Vercel punha `gpt-5.6-luna` e tapava o erro.

---

## Tracker product models

**Que modelo serve cada funcionalidade do Tracker que ESCREVE OU
RESPONDE** (18 Out 2026, founder: *"temos que realmente garantir que a
skill saiba escrever [...] com uma qualidade impecável"* e *"eu também
não quero nada rodando no Sonnet 5 mais"*). Lido em runtime pelo
`destaque-ai-tracker` (`src/lib/skill/escritor.ts`, contrato 17).

Esta secção existe porque o Estúdio, o agente do painel e a sugestão de
concorrentes do registo chamavam o modelo da MEDIÇÃO: a linha `claude`
dos buyer defaults, que é o Claude que o comprador encontra no plano
gratuito. Esse modelo é o certo para medir o que o comprador vê, e o
errado para um texto publicado com o nome do cliente ou uma resposta que
ele lê no produto. Medir e servir são papéis diferentes, e cada um tem a
sua linha. **A medição não vive aqui**: continua nos buyer defaults.

| Papel | Modelo | Porquê |
|---|---|---|
| `estudio` | `claude-opus-5-5` | o rascunho dos textos do Estúdio: o modelo de maior capacidade da Anthropic na API (secção Anthropic deste ficheiro) |
| `revisao` | `claude-opus-5-5` | a revisão do Estúdio (`escrita.md` § 10): lê o rascunho e reescreve o que falha |
| `agente` | `claude-opus-5-5` | o agente do painel: lê os factos da semana e responde ao cliente (ligado a 18 Out 2026 com o OK do founder ao custo) |
| `registo` | `claude-opus-5-5` | a sugestão de concorrentes no registo, com pesquisa na web: a primeira coisa que o cliente vê |
| `classificar` | `claude-haiku-5-5` | sugerir a categoria e a fase de uma pergunta: duas chaves validadas contra a taxonomia, uma tarefa de modelo rápido |
| `perguntas` | `claude-opus-5-5` | as primeiras perguntas de um cliente novo, escritas na hora a partir da voz do cliente (`prompts.md` §8.9): o catálogo que ele vai pagar para medir. Ligado a 18 Out 2026 com o OK do founder |

Um papel sem linha usa o modelo de recurso do Tracker (o de qualidade, ou o
rápido no `classificar`), com uma exceção: a `revisao` sem linha usa o
modelo do `estudio`.

**Custo, ESTIMADO** pelos preços da tabela seguinte (4,00 USD por milhão de
fichas de entrada, 20,00 de saída, o dobro do Sonnet 5); nenhum texto
correu ainda com estes modelos, e o Tracker grava as fichas de cada
passagem (`studio_texts.passes`) para estes números se corrigirem:
- **Estúdio**: o rascunho com ~12 000 fichas de entrada e ~3 000 de saída
  fica perto de 0,11 USD. A revisão lê mais (o contexto e o rascunho), mas
  o sistema e o contexto vêm da cache; conta-se 0,10 a 0,15 USD. Com o
  tecto de 20 textos por mês, 4 a 5 USD por cliente.
- **Agente**: a pergunta típica (5 410 fichas de entrada, 700 de saída)
  passa de 1,78 a cerca de 3,6 cêntimos.
- **Registo**: uma procura por conta nova, alguns cêntimos.
- **Perguntas**: uma vez por cliente novo. O sistema (§1, §2 e §8 de
  `prompts.md`) são ~6 000 fichas, o pedido com a voz do cliente e o site
  ~6 000 a 9 000, e a resposta com 30 perguntas ~4 500; perto de 0,15 USD,
  e o dobro no pior caso, com as duas voltas de reescrita do §8.8.

---

## Token prices

**Single source of truth for what a call COSTS**, in the same spirit as the
API mappings above: prose is for people, this table is for code.

PORQUÊ (4 Set 2026). O Visibility Tracker mede tudo sobre a visibilidade do
cliente e não media o próprio custo: a coluna `weekly_audits.total_cost_usd`
esteve sempre a `null` porque nunca houve preço para multiplicar pelos
tokens. Os preços existem neste ficheiro há meses, mas em prosa, espalhados
por secções, com datas e promoções à mistura. Um consumidor não consegue
ler prosa.

**Uma linha por ID de modelo da API**, o mesmo ID da tabela de mappings, e
os preços em dólares por milhão de tokens.

**`?` QUER DIZER QUE NÃO SABEMOS**, e é para ser lido assim: o consumidor
NÃO calcula custo para essa linha, e mostra o custo como indisponível em
vez de mostrar zero. Um zero seria uma afirmação falsa sobre dinheiro, que
é o pior tipo de número errado. Preencher estas linhas é trabalho do
daily-agent, que já tem a regra "qualquer mudança de preço é sempre item de
news-feed": passa a registá-la também aqui.

| API model ID | input USD/1M | output USD/1M | since | source |
|---|---|---|---|---|
| `claude-sonnet-5` | 2.00 | 10.00 | 2026-08-10 | platform.claude.com/docs/en/about-claude/pricing (taxa permanente; o aumento para 3/15 foi cancelado a 10 Ago 2026) |
| `claude-opus-5` | 5.00 | 25.00 | 2026-07-24 | anthropic.com/news/claude-opus-5 |
| `claude-opus-5-5` | 4.00 | 20.00 | 2026-09-22 | platform.claude.com/docs/en/models/opus-5-5/overview e anthropic.com/claude-opus-5-5 (leitura directa). Cache reads ~60% mais baratos |
| `claude-sonnet-5-5` | 2.00 | 10.00 | 2026-09-28 | platform.claude.com/docs/en/models/sonnet-5-5/overview (leitura direta). Cache read 0,20; Batch -50% |
| `claude-fable-5-2` | 8.00 | 40.00 | 2026-11-09 | platform.claude.com/docs/en/models/fable-5-2/overview (leitura direta). Cache read 0,20; Batch -50%; fast mode 16/80 |
| `claude-fable-5-1` | 10.00 | 50.00 | 2026-09-01 | anthropic.com/claude-fable-and-mythos-5-1 |
| `gpt-6-sol` | 2.00 | 10.00 | 2026-09-22 | TechCrunch/VentureBeat/MacRumors/9to5Mac a 22 Set 2026 (`WebFetch` a openai.com bloqueado); ainda não é o default no Chat principal, só Work/Codex |
| `gpt-6-luna` | 0.10 | 0.50 | 2026-09-22 | mesmas fontes que `gpt-6-sol`; Free/Go só na app desktop, não no Chat |
| `gpt-6.3-astra` | 8.00 | 40.00 | 2026-12-11 | developers.openai.com/api/docs/models/gpt-6.3-astra (leitura direta 12 Dez). Igual ao `gpt-6.2-astra`. Cache read 0,40; cache write 10,00 (30 min) |
| `gpt-6.2-astra` | 8.00 | 40.00 | 2026-11-17 | developers.openai.com/api/docs/models/gpt-6.2-astra (leitura direta 18 Nov). Antes: `gpt-6-astra` 10.00/50.00 (-20%). Cache read 0,40; cache write 10,00 (30 min) |
| `gpt-6.2-sol` | 2.00 | 10.00 | 2026-11-17 | developers.openai.com/api/docs/models/gpt-6.2-sol (leitura direta 18 Nov). Igual ao `gpt-6.1-sol`. Cache read 0,10; cache write 2,50 (30 min) |
| `gpt-6.1-sol` | 2.00 | 10.00 | 2026-09-29 | developers.openai.com/api/docs/models/gpt-6.1-sol (leitura directa). Cache a 5% do preço; 2x input / 1,5x output acima de 272K |
| `gpt-5.6-sol` | 4.00 | 20.00 | 2026-08-21 | OpenAI Developer Community, corte promocional até pelo menos 21 Nov 2026; a tabela base era 5.00/30.00 |
| `gemini-3.8-flash` | 0.75 | 3.75 | 2026-09-02 | blog.google, preço de lançamento até 31 Dez 2026; sobe para 1.50/7.50 a 1 Jan 2027 |
| `gemini-4-hydrogen` | 1.50 | 7.50 | 2026-11-12 | aistudio.google.com/docs/pricing e aistudio.google.com/docs/whats-new-gemini-4-hydrogen (leitura direta a 2026-11-13). Plano em toda a janela de 1M; cache implícita 0,075; o output inclui as fichas de pensamento |
| `gemini-helium` | 1.50 | 7.50 | 2026-12-18 | ai.google.dev/gemini-api/docs/pricing (secção Gemini Helium) e blog.google, leitura direta a 2026-12-19. Igual ao Hydrogen; cache implícita 0,075 (cache explícita não suportada); o output inclui pensamento. Não é chamado pelo Tracker |
| `gemini-4-neon` | 3.00 | 15.00 | 2026-11-18 | blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ e ai.google.dev/gemini-api/docs/pricing (secção Gemini 4 Neon), leitura direta a 2026-11-20. Cache 0,15 (-95%); só tier pago |
| `gemini-4-carbon` | 4.00 | 20.00 | 2026-12-01 | ai.google.dev/gemini-api/docs/changelog (leitura direta 2 Dez 2026): fim do preço introdutório 2.00/10.00 a 30 Nov; saída inclui pensamento; cache 0,20. O `gemini-4-argon` tem a mesma tabela. Não é chamado pelo Tracker |
| `claude-haiku-5-5` | 0.10 | 0.50 | 2026-10-07 | platform.claude.com/docs/en/models/haiku-5-5/overview (leitura direta). Valor para prompts até 100K tokens; acima disso 0,50/2,50. Cache read 0,01; Batch -50% |
| `claude-haiku-4-5` | 1.00 | 5.00 | 2025-10-15 | anthropic.com/news/claude-haiku-4-5 e platform.claude.com/docs/en/about-claude/pricing |
| `gpt-5.6-luna` | 0.20 | 1.20 | 2026-07-30 | corte de 80% face a 1.00/6.00; confirmado em OpenRouter, pricepertoken e getapipulse a 7 Set 2026 |
| `gemini-3.5-flash` | 1.50 | 9.00 | 2026-05-19 | preço de lançamento; confirmado em OpenRouter, devtk e pricepertoken a 7 Set 2026. Cache de entrada a 0.15 |
| `gemini-3.5-flash-lite` | 0.30 | 2.50 | | OpenRouter e eesel a 7 Set 2026. Houve subida de preço em 2026 e não se apurou a data: por isso `since` fica vazio |
| `grok-4.7` | 2.00 | 6.00 | 2026-09-21 | MarkTechPost, XenoSpectrum, kingy.ai a 21-22 Set 2026 (`WebFetch` a docs.x.ai bloqueado). Acima de 200K tokens de contexto sobe para 4.00/12.00. Ainda sem confirmação de que é este o ID que o Tracker chama (ver `grok-4.3` abaixo e a nota em `## Tracker buyer defaults`) |
| `grok-4.3` | 1.25 | 2.50 | | OpenRouter, requesty e pricepertoken a 7 Set 2026. A partir de 200K tokens de contexto passa a 2.50/5.00; medido a 11 Set 2026, nenhuma das nossas chamadas lá chega (máximo 70.440 de entrada em 363 chamadas), por isso este par é o que se paga |
| `grok-4.1-fast` | 0.20 | 0.50 | | pricepertoken e Artificial Analysis a 7 Set 2026 |
| `deepseek-v4-flash` | 0.44 | 1.32 | 2026-08-16 | PREÇO DE PICO. A DeepSeek passou a cobrar por hora a 16 Ago 2026: pico 0.44/1.32 (01:00-04:00 e 06:00-10:00 UTC), fora de pico 0.22/0.66. A auditoria semanal corre às 07:00 UTC, dentro do pico, por isso é o de pico que fica aqui; uma corrida fora dessas horas custa metade e esta tabela sobrestima-a |
| `mistral-large-4` | 1.36 | 4.18 | 2026-10-06 | Mistral Large 4 em preview público (docs.mistral.ai/models/mistral-large-4, lido a 12 Out 2026): preço de lista 1.36/4.18, a vender a 0.68/2.09 (promoção de lançamento, 50% durante 2 semanas segundo o changelog); cache 0.14 (0.07 em promoção); contexto 1M; MoE aberto (1,05T parâmetros, 52B ativos), pesos prometidos até ao fim de Out 2026. ID por confirmar (`mistral-large-4+1` na página, `mistral-large-4-0` no link). Ainda sem confirmação de que `mistral-large-latest` aponta para ele: o Tracker continua a chamar a alias, que pode mudar sem aviso |
| `mistral-large-latest` | 0.50 | 1.50 | | Mistral Large 3. pricepertoken e aipricing a 7 Set 2026 |
| `mistral-small-latest` | 0.15 | 0.60 | 2026-06 | Mistral Small 4. A MENOS FIRME DA TABELA: sem acesso à página do fornecedor, os agregadores dividem-se entre 0.15/0.60 (OpenRouter, tokencost, gate.ai) e 0.10/0.30 (outros). Fica o par mais citado, e a divergência é de 50% |
| `sonar-pro` | 3.00 | 15.00 | | pricepertoken, cloudzero e burnwise a 7 Set 2026. INCOMPLETO DE PROPÓSITO: há ainda uma taxa por pedido de 6 a 14 dólares por mil pedidos, consoante o tamanho do contexto de pesquisa, que estas duas colunas não sabem exprimir. Ver a nota sobre custo declarado abaixo |
| `sonar` | 1.00 | 1.00 | | mesmas fontes. A mesma taxa por pedido, aqui de 5 a 12 dólares por mil |
| `muse-spark-1.3` | 1.25 | 4.25 | 2026-10-21 | Meta Model API (`api.meta.ai`), página de preços lida a 21 Out 2026. É o modelo que responde no Meta AI. INCOMPLETO DE PROPÓSITO, como o `sonar`: a ferramenta `web_search` custa mais 2,50 dólares por mil pesquisas, que estas duas colunas não exprimem (está em `## Search prices`). O Tracker só o chama na primeira semana de um cliente e nos prospects |

### Contrato de leitura

1. Localizar a secção `## Token prices`.
2. Ler a tabela com o cabeçalho `| API model ID | input USD/1M | output USD/1M | since | source |`.
3. Tirar as crases do ID.
4. Uma linha com `?` em qualquer dos dois preços **não tem preço**: o
   consumidor ignora-a e trata o custo dessa chamada como desconhecido.
5. Sem tabela ou sem linha para o modelo, o custo é desconhecido. Nunca
   zero, nunca um valor por omissão.
6. **O custo declarado pelo fornecedor ganha a esta tabela.** Quando a
   resposta da API traz o custo da chamada, é esse que se grava, e esta
   tabela nem se lê. Hoje só o Perplexity o faz (`usage.cost.total_cost`,
   0,00975 dólares numa chamada medida a 5 Set 2026), e é exatamente
   onde a multiplicação falharia: as duas colunas de preço não conhecem
   a taxa por pedido de 6 a 14 dólares por mil, que na nossa utilização
   pesa mais do que os tokens. Medido vence calculado.
7. **A pesquisa na web paga-se à parte**, e a taxa vive na secção
   `## Search prices`, logo abaixo. Uma chamada com pesquisa custa as
   fichas desta tabela mais as pesquisas daquela.

### O que estas duas colunas não conseguem dizer

Três linhas da tabela têm um preço que depende de alguma coisa, e o
número que lá está é uma escolha declarada, não a verdade inteira:

- **`deepseek-v4-flash` depende da HORA.** Pico e fora de pico diferem
  para o dobro. Fica o de pico, porque é quando a auditoria corre.
- **`grok-4.3` depende do TAMANHO DO CONTEXTO.** Acima de 200K tokens
  duplica. **As nossas chamadas NÃO passam lá**, e isto esteve escrito ao
  contrário até 11 Set 2026: medidas as 363 chamadas das semanas de 7 e 14
  de Setembro, **zero** passam os 200K, a média das chamadas com pesquisa
  é de 26 mil tokens de entrada e o máximo visto são 70.440. A linha de
  cima é o custo, não um piso. Quem escreveu "já passaram os 200K" não
  mediu, e era uma afirmação sobre dinheiro (lição 2 do Tracker).
- **`sonar-pro` e `sonar` dependem do NÚMERO DE PEDIDOS.** Ver o ponto 6.

- **`gemini-3.5-flash` já não é o modelo que responde.** A página de
  descontinuações da Google (`aistudio.google.com/docs/deprecations`, lida
  a 8 Nov 2026) diz que o endpoint `gemini-3.5-flash` "automatically routes
  API requests to `gemini-3.6-flash`", que custa 0.75/3.75 até 31 Dez 2026
  (1.50/7.50 a partir de 1 Jan 2027). A página não diz a que tabela se
  fatura o pedido reencaminhado (para o `gemini-2.5-flash` diz-o por
  escrito; para este não), por isso a linha de cima fica como está e fica
  POR CONFIRMAR na fatura da Google. Se se faturar ao preço do 3.6, a linha
  de cima sobrestima as fichas do Gemini para o dobro.
- **O Gemini fatura as fichas de raciocínio como saída** ("Output price
  (including thinking tokens)", mesma página de preços). O que o Tracker
  grava como `tokens_out` do Gemini é o `candidatesTokenCount`, que não as
  inclui: o custo das fichas do Gemini fica por baixo na mesma proporção.
  Não está medido quanto.

Um consumidor que queira ser rigoroso mostra os três primeiros como piso e não
como custo. Nenhum deles deve aparecer a um cliente sem essa ressalva.

### Contrato de manutenção

Atualiza-se quando um fornecedor muda um preço, quando uma promoção
começa ou acaba, e quando um modelo novo entra na tabela de mappings. A
coluna `since` é a data a partir da qual o preço vale, e a `source` diz
onde foi lido: sem as duas, a linha não entra.

---

## Search prices

**O que uma chamada COM PESQUISA paga além das fichas.** Mesmo espírito da
tabela de cima: a prosa é para pessoas, esta tabela é para código.

PORQUÊ (8 Nov 2026). Até hoje o custo de uma chamada era fichas vezes o
preço de `## Token prices`, e nada mais. Mas a pesquisa na web paga-se à
parte, por pesquisa, em todos os fornecedores que o Tracker chama com
pesquisa, e a tabela de fichas não o sabe. Resultado: todo o
`audit_responses.cost_usd` da metade `augmented` estava por baixo, e no
ChatGPT e no Gemini a taxa de pesquisa pesa mais do que as fichas. O
founder recusou um custo por resposta do ChatGPT com pesquisa de 0,0023
dólares ("não é verdade"), e tinha razão: com a taxa, a mesma resposta
custa perto de dez vezes isso.

**Uma linha por ID de modelo da API**, o mesmo ID de `## Token prices`.
Os preços estão em dólares por mil unidades, e a unidade diz o que se
conta.

| API model ID | unit | USD per 1000 | free per month | free pool | since | source |
|---|---|---|---|---|---|---|
| `gpt-5.6-luna` | search | 10.00 | | | | developers.openai.com/api/docs/pricing, "Built-in tools", "Web search (all models): $10.00 / 1k calls + Search content tokens billed at model rates" (lido a 2026-11-08). O conteúdo da pesquisa já vem no `input_tokens` e paga-se pela tabela de cima |
| `gpt-5.6-sol` | search | 10.00 | | | | idem |
| `gpt-6-sol` | search | 10.00 | | | | idem |
| `gpt-6-luna` | search | 10.00 | | | | idem |
| `gpt-6.1-sol` | search | 10.00 | | | | idem |
| `gpt-6.2-sol` | search | 10.00 | | | | idem |
| `gpt-6.2-astra` | search | 10.00 | | | | idem |
| `gpt-6.3-astra` | search | 10.00 | | | | idem |
| `claude-sonnet-5` | search | 10.00 | | | | platform.claude.com/docs/en/about-claude/pricing, "Web search tool": "$10 USD per 1,000 searches, plus standard token costs"; "A web search that fails with an error is not billed" (lido a 2026-11-08). A web fetch não tem taxa |
| `claude-sonnet-5-5` | search | 10.00 | | | | idem |
| `claude-opus-5` | search | 10.00 | | | | idem |
| `claude-opus-5-5` | search | 10.00 | | | | idem |
| `claude-haiku-5-5` | search | 10.00 | | | | idem |
| `claude-haiku-4-5` | search | 10.00 | | | | idem |
| `claude-fable-5-2` | search | 10.00 | | | | platform.claude.com/docs/en/about-claude/pricing, taxa de pesquisa igual à dos outros modelos Claude (não relida para o 5.2 a 10 Nov 2026: por confirmar) |
| `claude-fable-5-1` | search | 10.00 | | | | idem |
| `gemini-3.5-flash` | search | 14.00 | 5000 | `gemini-3` | | aistudio.google.com/docs/pricing ("Pricing for tools" e a linha de cada modelo Gemini 3): "5,000 free search requests per month (shared across all Gemini 3 and newer models), then $14 per 1,000 requests"; "You will be charged for each individual search query performed" (lido a 2026-11-08). O tecto de 1500 pedidos por dia por projeto é limite de ritmo e não quota: não entra na conta. O endpoint reencaminha para o `gemini-3.6-flash`, que tem a mesma taxa |
| `gemini-3.8-flash` | search | 14.00 | 5000 | `gemini-3` | | idem |
| `gemini-4-hydrogen` | search | 14.00 | 5000 | `gemini-3` | 2026-11-12 | aistudio.google.com/docs/pricing, linha do Gemini 4 Hydrogen: "5,000 free search requests per month (shared across all Gemini 3 and newer models)", depois $14 por mil (lido a 2026-11-13) |
| `gemini-helium` | search | 14.00 | 5000 | `gemini-3` | 2026-12-18 | ai.google.dev/gemini-api/docs/pricing, linha do Gemini Helium: "5,000 free search requests per month (shared across all Gemini 3 and newer models), then $14 per 1,000 requests" (lido a 2026-12-19) |
| `gemini-3.5-flash-lite` | search | 14.00 | 5000 | `gemini-3` | | idem |
| `grok-4.3` | search | 5.00 | | | | docs.x.ai/docs/pricing, "Server-side tool pricing": "Web Search (`web_search`): $5" por mil chamadas (lido a 2026-11-08) |
| `grok-4.7` | search | 5.00 | | | | idem |
| `grok-4.1-fast` | search | 5.00 | | | | idem |
| `muse-spark-1.3` | search | 2.50 | | | | dev.meta.ai/docs/pricing-rate-limits.md: "$2.50 per 1,000 search queries, in addition to the request's token cost" (lido a 2026-11-08) |

**Sem linha de propósito:**

- **`sonar` e `sonar-pro`** (Perplexity): a resposta da API traz o custo
  da chamada com a taxa por pedido incluída (`usage.cost.total_cost`), e
  esse ganha às duas tabelas (ponto 6 do contrato de `## Token prices`).
  A taxa por pedido depende do tamanho do contexto de pesquisa e de o
  pedido ser classificado como Pro Search (6 a 22 dólares por mil), e não
  cabe numa linha. Sem custo declarado, a chamada conta como um pedido com
  pesquisa e sem taxa, e fica com custo desconhecido (ponto 5).
- **Mistral e DeepSeek**: o Tracker não os chama com pesquisa (só a metade
  `knowledge`). Se isso mudar, a taxa entra aqui antes da primeira
  corrida, senão o custo dessa chamada fica desconhecido (ponto 5 abaixo).

### Contrato de leitura

1. Localizar a secção `## Search prices` no início de uma linha.
2. Ler a tabela com o cabeçalho `| API model ID | unit | USD per 1000 | free allowance | since | source |`.
3. Tirar as crases do ID.
4. `unit` é `search` (paga-se cada pesquisa que a chamada fez, contada
   pela resposta do fornecedor) ou `request` (paga-se uma vez por chamada
   que pesquisou, como os Gemini 2.5 cobravam). Outro valor, ou `?` no
   preço: a linha não tem preço.
5. **Uma chamada que pesquisou sem preço de pesquisa tem custo
   desconhecido**, e não o custo das fichas sozinho. É a regra do `?` de
   cima aplicada à taxa: o custo das fichas sozinho era o número errado
   que esta tabela veio corrigir. Uma chamada sem pesquisa (ou com zero
   pesquisas) paga só as fichas.
6. O custo declarado pelo fornecedor continua a ganhar a esta tabela.
7. **A quota grátis desconta-se no mês civil, por grupo.** `free per month`
   é quantas unidades por mês não se pagam e `free pool` diz que modelos a
   partilham (no Gemini, `gemini-3`: todos os Gemini 3 e seguintes). As
   duas colunas vão juntas: uma quota sem grupo não se consegue contar e
   fica sem efeito. O consumidor soma o que as chamadas do mês (UTC) dos
   modelos do grupo já gastaram e só cobra a parte que já não cabe. Se não
   conseguir contar o mês, cobra o preço de lista. Um tecto de pedidos por
   dia é limite de ritmo, não quota, e não vai nestas colunas.
8. **O cabeçalho é contrato e lê-se por posição.** Mudar a ordem ou o nome
   de uma coluna deixa o consumidor sem taxas (com aviso), e então toda a
   chamada com pesquisa fica com custo desconhecido.

### O que conta como uma pesquisa (em cada fornecedor)

O preço é por pesquisa, e cada fornecedor diz quantas fez de maneira
diferente. O Tracker conta assim, e o número é o que a resposta da API
declara, nunca uma estimativa:

| Fornecedor | O que se conta | Nota |
|---|---|---|
| OpenAI (Responses API) | itens `web_search_call` com ação `search` | o guia da ferramenta diz "Search actions incur a tool call cost"; `open_page` e `find_in_page` não são pesquisas e não se contam |
| xAI (Responses API) | `usage.server_side_tool_usage_details.web_search_calls`, que é o número da xAI; só quando não vier, a mesma regra do OpenAI | a contagem pelos itens é um piso se a xAI cobrar também a abertura de páginas |
| Anthropic | `usage.server_tool_use.web_search_requests`, somado por todas as voltas | uma pesquisa que falha não se paga, e o contador da API já não a conta |
| Google (Gemini 3 e seguintes) | `groundingMetadata.webSearchQueries`, todas, sem tirar repetidas | "charged for each individual search query performed" |
| Meta Model API | itens `web_search_call` | a página diz "por consulta" e não separa ações |

### Contrato de manutenção

Igual ao de `## Token prices`: uma mudança de taxa, uma quota grátis nova
ou um modelo novo chamado com pesquisa entram aqui, com a fonte e a data
em que foi lida. O daily-agent já trata uma mudança de preço como item de
news-feed; uma taxa de pesquisa é um preço.

---

## Deck Builder API mappings

**Single source of truth for API model IDs** used programmatically by the Deck Builder (and any other consumer that needs to call vendor APIs). The per-vendor tables above are product-name-oriented (human-friendly); this table is the machine-readable contract that maps Deck Builder engine names to exact API IDs.

Two columns per engine:
- **`production`**: what real users currently encounter in default product usage (highest fidelity, highest cost). Use for **paid-tier audits** (diagnostic, premium) where credibility of the deliverable requires testing the same model real users see.
- **`cost_optimized`**: cheaper variant from the same vendor with sufficient quality for high-volume / lead-gen contexts. Use for **free-tier audits** where unit economics matter.

| Deck engine | Vendor | production | cost_optimized |
|---|---|---|---|
| `chatgpt` | OpenAI | `gpt-5.6-sol` | `gpt-5.6-luna` |
| `claude` | Anthropic | `claude-sonnet-5` | `claude-haiku-5-5` |
| `gemini` | Google | `gemini-4-hydrogen` | `gemini-3.5-flash-lite` |
| `perplexity` | Perplexity | `sonar-pro` | `sonar` |
| `copilot` | Microsoft (consumption surface via SerpApi; the Azure OpenAI IDs here are the model behind it, not what consumers call) | `gpt-5.5` | `gpt-5.5` |
| `mistral` | Mistral | `mistral-large-latest` | `mistral-small-latest` |
| `grok` | xAI | `grok-4.3` | `grok-4.1-fast` |
| `deepseek` | DeepSeek | `deepseek-flash` | `deepseek-flash` |
| `llama` | Meta (third-party hosts) | `llama-4-maverick-17b-128e-instruct` | `llama-4-scout-17b-16e-instruct` |

**Caveat: `llama` row (04 Aug 2026):** the engine key was `meta` with Llama 3.1 IDs; renamed to `llama` and moved to Llama 4, and the vendor column now says "third-party hosts" on purpose. Meta's own Llama API (llama.developer.meta.com) shut down on 6 Jul 2026, so the models are reachable only through Groq, Together, Fireworks, Bedrock and similar, all OpenAI-compatible. **This row is the MODEL, not the assistant.** Meta AI as a consumer surface (WhatsApp, Instagram, meta.ai) has no public API and no SERP provider exposes it, so it is not measurable today; a consumer must not label a Llama API call as "Meta AI", because the assistant carries its own system prompt, retrieval and guardrails and answers differently. Ungrounded: none of the third-party hosts expose a first-party web-search tool on the chat endpoint, so this engine runs training-memory only.

**Caveat: `gemini` row (13 Nov 2026):** `production` passou de `gemini-3.5-flash` para `gemini-4-hydrogen`, o default do AI Mode desde 12 Nov 2026 e usado nas perguntas mais difíceis do AI Overviews (ver secção Google). Não é troca só de ID: o Hydrogen pensa em `high` por defeito, ignora `temperature`, e o pensamento conta no `max_output_tokens`, por isso um consumidor com teto baixo de saída recebe respostas cortadas ou vazias; subir o teto para 65.536 ou retirá-lo (notas de migração do AI Studio). `cost_optimized` fica no `gemini-3.5-flash-lite`: a Google não disse que o encaminhamento de latência mudou. A tabela `## Tracker buyer defaults` NÃO mudou nesta corrida: trocar o modelo que o Tracker mede a meio do core update de Novembro parte a série semanal, e a mudança exige conferir o teto de saída no código; fica para decisão do founder.

**Caveat: `deepseek` row (14 Set 2026, aplicado):** o antigo ID `deepseek-v4-flash` foi retirado a 10 Set 2026 e o `deepseek-v4-pro` a 14 Set 2026: ambos passaram a ser encaminhados para o DeepSeek-V4.1-Flash, ao preço do Flash. As colunas `production`/`cost_optimized` acima mudaram de `deepseek-v4-flash` para `deepseek-flash`, o ID de encaminhamento actual, para não depender de um alias que a DeepSeek já descreve como retirado. Não confirmado por leitura direta (`WebFetch` bloqueado); corroborado por 5+ fontes secundárias independentes. Ver secção DeepSeek acima.

**Caveat: `chatgpt` row (11 Jul 2026):** with GPT-5.6's launch, ChatGPT's default is tier-dependent for the first time (previously a single model served all tiers). `gpt-5.6-sol` reflects the Plus/Pro/Business/Enterprise default. **O free/Go passou a `gpt-5.6-luna` a 6 Ago 2026** (ver o refresh de 10 Ago); esta frase dizia `gpt-5.5-instant` e ficou um mês por corrigir, o que levou a tabela `## Tracker buyer defaults` a mandar chamar um modelo que a OpenAI já não serve. The `production` value above is calibrated to the paid-diagnostic-audit rationale in the Tier assignment table below, not to the free-tier product experience.

### Tier assignment (Deck Builder)

| Audit tier | Column to use | Rationale |
|---|---|---|
| `free` | `cost_optimized` | Lead-gen volume; differences in answer quality immaterial for the 5 discovery-tier prompts |
| `diagnostic` | `production` | Paid deliverable; client pays for fidelity to what their atual prospects see |
| `premium` (future) | `production` + multimodal | Same as diagnostic plus image/video prompt tests where applicable |

### Parsing contract

For automated consumers (Deck Builder generator, future MCP servers, etc.):

1. Fetch this file via raw GitHub URL.
2. Locate the section beginning with `## Deck Builder API mappings`.
3. Parse the table under that section. Header is `| Deck engine | Vendor | production | cost_optimized |`.
4. For each row, the cells contain markdown-backtick-quoted API IDs: strip the backticks.
5. Map `<engine>` to `production` or `cost_optimized` depending on audit tier per the Tier assignment table above.

If the table is missing or fails to parse, fall back to in-code defaults (the consumer should ship sensible defaults aligned with the most recent known state of this file).

### Maintenance contract

This block is updated whenever:
- A vendor releases a new model that displaces the current `production` or `cost_optimized` for any engine.
- An API ID changes (e.g., versioned identifier becomes available, deprecation moves the canonical pointer).
- A new engine is added (e.g., a vendor newly material to AI search worth tracking).

The daily-agent (`daily-agent/daily-prompt.md`) is instructed to update this table when a release qualifies (see § Methodology evolution in `SKILL.md`). The Deck Builder picks up changes on its next fetch: zero code change required there for routine model updates.

**Last refresh of API mappings: 13 Nov 2026**: `gemini` `production` updated from `gemini-3.5-flash` to `gemini-4-hydrogen` following Google's 12 Nov 2026 launch, which made Hydrogen the AI Mode default globally and the model for the hardest AI Overviews questions (see caveat above and news-feed 2026-11-13). Previous refresh: 23 Jul 2026: `gemini` `cost_optimized` updated from `gemini-2.5-flash` to `gemini-3.5-flash-lite` following Google's 21 Jul 2026 launch and confirmation that Google Search now routes some queries to Flash-Lite (see news-feed 2026-07-23 and Google section above); `production` (`gemini-3.5-flash`) left unchanged: no evidence Flash-Lite has displaced 3.5 Flash as the primary AI Overviews/AI Mode model. Previous refresh: 11 Jul 2026: `chatgpt` production/cost_optimized updated from `gpt-5.5`/`gpt-5.5` to `gpt-5.6-sol`/`gpt-5.6-luna` following OpenAI's 9 Jul 2026 GPT-5.6 GA launch (Plus/Pro/Business/Enterprise default; free/Go tier unchanged on `gpt-5.5-instant` - see caveat above the table). Prior refresh: 02 Jul 2026: `claude` production ID updated from `claude-sonnet-4-6` to `claude-sonnet-5` following Anthropic's 30 Jun 2026 release (now default on claude.ai Free/Pro).

---

Last refresh: 09 Sep 2026 (`## Tracker buyer defaults`, env override removed, Mistral back to large). Vendor tables refreshed 07 Sep 2026 (see the entries at the top).

## Refresh history

The earlier "Last refresh" entries, newest first, moved here on 10 Sep 2026 so the top of the file states only what is current. Nothing was edited; the wording is what each refresh wrote at the time.

**Last refresh: 04 Sep 2026 (partial)**: daily-agent absorption: Google released **Gemini 3.8 Flash** and **Gemini 3.8 Flash Cyber** on 02 Sep 2026: added as new rows below (Google section). Introductory pricing $0.75/$3.75 per million input/output tokens (same band as 3.7 Flash) through 31 Dec 2026, rising to $1.50/$7.50 from 01 Jan 2027; cached input $0.075/million rising to $0.15/million in Jan 2027. Not confirmed as the default in AI Mode or AI Overviews as of this refresh: both surfaces remain on Gemini 3.5 Flash / Flash-Lite routing: so no Deck Builder API mapping change. Source: blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/ (WebFetch blocked by this session's proxy; corroborated via WebSearch: DataCamp, eesel.ai, tech-insider.org). Also absorbed: Mistral shipped **"Agentic Search"** on 20 Aug 2026 (never previously absorbed in this file): the API gains 5 tool operations (search/open/navigate/read/grep) letting the model actively open and verify documents instead of accepting only pre-cut retrieval chunks, lifting FinanceBench accuracy from 26.7% to 86% with the mode active. This **displaces** the Mistral section's standing claim that "the API exposes no first-party search": corrected in the Mistral section below. Source: mistral.ai/news/agentic-search (WebFetch blocked; corroborated via WebSearch). See `daily-agent/news-feed.md` 2026-09-04.

**Last refresh: 03 Sep 2026 (partial)**: daily-agent absorption: Anthropic released **Claude Fable 5.1** (GA) and **Claude Mythos 5.1** (restricted, trusted-access programs only) on 01 Sep 2026: added as new rows below, superseding Fable 5/Mythos 5. 1M-token context, 128K max output; Fable 5.1 scores 52.6% on Terminal-Bench-Science. Pricing unchanged in nominal terms ($10/$50 per million input/output tokens, same as Fable 5) but cache reads are ~75% cheaper, making typical agentic workloads ~25% cheaper in practice. Neither model is a default in any AI-search product yet (same status as Fable 5/Mythos 5 before them): no Deck Builder API mapping change. Source: [anthropic.com/claude-fable-and-mythos-5-1](https://www.anthropic.com/claude-fable-and-mythos-5-1) (WebFetch blocked by this session's proxy; corroborated via WebSearch: MarkTechPost, 9to5Mac, both 01 Sep 2026). See `daily-agent/news-feed.md` 2026-09-03.

**Last refresh: 24 Aug 2026 (attempted, no confirmed default-model change)**: Weekly self-audit routine refresh, 4 targeted `WebSearch` queries (OpenAI/ChatGPT, Google/Gemini AI Mode, Anthropic/Claude, Perplexity). Direct `WebFetch` to Tier 1 sources returned `EGRESS_BLOCKED` (this session's network proxy) for `www.destaque.ai` and, per this session's other fetch attempts, the same restriction applies to external domains generally: consistent with the pattern reported in every self-audit since mid-July. No new default-model change confirmed: GPT-5.6 Luna remains the Free/Go default (OpenAI's own reporting this week adds detail: internal testing showing factual-error rates down 62%/68% vs GPT-5.5-Instant for Luna/Sol respectively, and a "Think" button for Free/Go: a quality/product refinement, not a new default, already reflected in this file since the 10 Aug refresh); GPT-5.6 Sol unchanged as Plus/Pro/Business/Enterprise default. Gemini 3.7 Flash remains opt-in only for AI Pro/Ultra subscribers in AI Mode (confirmed again this week); Gemini 3.5 Flash remains the AI Mode default for everyone: no change since the 16 Aug refresh. One secondary-sourced, unconfirmed item found and **not** used to change any row: a third-party aggregator described a Perplexity "Model Council" default set (GPT-5.6 Sol w/ Thinking + Claude Opus 5 w/ Thinking + Gemini 3.1 Pro w/ Thinking) dated July 2026: not corroborated against Perplexity's own docs/changelog, and unclear whether it describes the consumer Search product or a distinct feature; left as a flag for next refresh rather than a row change. Claude: no new model since Opus 5 (24 Jul); Anthropic's August news is compliance-driven (EU AI Act Article 50 watermarking on all new-model output since 2 Aug 2026) and safety-tuning (biology-safeguard false-positive reduction), neither of which is a citation-mechanic change under this file's maintenance criteria. **No material default-model change confirmed this week: sixth consecutive refresh with the same result.** Primary-source access remains blocked for this routine's execution environment.

**Last refresh: 16 Aug 2026 (partial)**: Google section: added **Gemini 3.7 Flash** row (13 Aug 2026 launch, built on Gemini 3.6 Flash): selectable in AI Mode via model picker for Google AI Pro/Ultra subscribers, English only, since 14 Aug 2026 ([Search Engine Land](https://searchengineland.com/gemini-3-7-flash-rolling-out-in-google-search-485058)); opt-in only, does **not** change the AI Mode default (still Gemini 3.5 Flash, with Flash-Lite latency routing unchanged). xAI section: added **Grok 4.6** row (12 Aug 2026): added to Perplexity's Agent API (developer product, distinct from Perplexity's consumer Search/Pro tiers) alongside DeepSeek V4 Flash and NVIDIA Nemotron models; does not change Perplexity's consumer-facing citation surface, so the Perplexity "Models" table (consumer tiers) was left unchanged. No Deck Builder API mapping changes: neither addition displaces a `production`/`cost_optimized` default. `WebFetch` direct blocked by this session's network proxy (`EGRESS_BLOCKED`) for all Tier 1 sources; verified via `WebSearch` cross-corroboration (Search Engine Land, Search Engine Journal, Bloomberg for Gemini 3.7 Flash; Perplexity's own changelog for the Agent API additions).

**Last refresh: 10 Aug 2026 (attempted, no confirmed default-model change)**: Weekly self-audit routine attempted the refresh before running the prompt test. Direct `WebFetch` to Tier 1 primary sources returned `EGRESS_BLOCKED` (this execution environment's network proxy, not a vendor-side block) for `destaque.ai` and, per today's `daily-agent/news-feed.md` entry, for `developers.google.com`, `openai.com`, `anthropic.com`, `blogs.bing.com`, `perplexity.ai`. `WebSearch` was used as a fallback with 3 targeted queries (OpenAI/ChatGPT, Google/Gemini AI Mode, Anthropic/Claude). No new default-model change found: GPT-5.6 Sol remains default for ChatGPT Plus/Pro/Business/Enterprise; the one relevant announcement this week (6 Aug 2026, OpenAI) makes GPT-5.6 Luna the default for Free/Go users with unlimited text chats: this is a **quota/product change**, not a new default model, since GPT-5.6 Luna was already the Free/Go default row in this file as of the 03 Aug refresh. Gemini 3.5 Flash remains confirmed default for AI Mode (no change since the 21 Jul Flash-Lite routing note). Claude Opus 5 (24 Jul launch) remains the most recent Anthropic release; no new model since. **No material default-model change confirmed this week.** Primary-source access remains blocked for this routine's execution environment: see `destaque-ai-self/improvements-backlog.md`, item "GEO: Routine sem acesso ao teste multi-motor ao vivo" (the same network restriction affects both the model-refresh step and the live multi-engine prompt test).

**Last refresh: 03 Aug 2026 (attempted, no confirmed default-model change)**: Direct `WebFetch` to all 7 Tier 1 primary sources returned HTTP 403 (bot-protection) from this execution environment. `WebSearch` fallback returned only third-party aggregator sites with contradictory claims, none used to alter any row. One behavior change absorbed from a credible secondary source: Perplexity began using **Claude Opus 5** in Search and Computer during the week of 24 Jul 2026 (TechCrunch, via `daily-agent/news-feed.md` entry 2026-07-31): added as a note to the Perplexity table below; not used to change the Deck Builder `production`/`cost_optimized` mapping without primary-source confirmation.

**Last refresh: 25 Jul 2026 (partial)**: Anthropic section: added Claude Opus 5 row, absorbing Anthropic's 24 Jul 2026 launch (anthropic.com/news/claude-opus-5): new default on Claude Max (superseding Opus 4.8), strongest selectable model on Claude Pro; not yet confirmed whether it displaces Opus 4.8 in Claude Code Fast mode. No change to the Deck Builder `claude` production/cost_optimized mapping: Free/Pro default (what the `production` ID represents) remains Sonnet 5, unaffected by the Max-tier change (see news-feed 2026-07-25). Prior refresh 23 Jul 2026 (partial): Google section: added Gemini 3.5 Flash-Lite row, absorbing Google's 21 Jul 2026 launch (blog.google): Google confirmed Search queries are now routed to Flash-Lite depending on the question (conversational intent understanding, agentic search, document processing), alongside the existing 3.5 Flash default for AI Overviews/AI Mode; not yet clear whether Flash-Lite displaces 3.5 Flash as primary or is an additional latency-routing tier (see news-feed 2026-07-23). Deck Builder API mappings `gemini` `cost_optimized` updated accordingly. Prior refresh 17 Jul 2026 (partial): Microsoft section corrected: Microsoft 365 Copilot moved from GPT-5 to GPT-5.6 Sol (preferred model since 9 Jul 2026), absorbing an item missed by 8 days (see news-feed 2026-07-17 for the gap note). Bing Copilot row left unchanged: no evidence that surface moved off GPT-5. Prior refresh 11 Jul 2026 (partial): OpenAI section (GPT-5.6 Sol/Terra/Luna GA rows) and the Deck Builder API mappings `chatgpt` row updated, absorbing the 9 Jul 2026 GPT-5.6 launch. Prior refresh 04 Jul 2026: Claude Fable 5 / Mythos 5 rows added (Anthropic section), absorbing the 01 Jul 2026 export-control restoration. Interim vendor releases between 03 Jun and 01 Jul (e.g. Claude Tag, GPT-5.2 sunset) remain not absorbed. See `skills/geo-seo-aeo-master/daily-agent/news-feed.md` for the full running record.
