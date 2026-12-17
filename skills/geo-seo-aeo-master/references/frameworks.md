# Frameworks, standards and mechanics: May 2026

Reference for `geo-seo-aeo-master`. Every non-trivial claim cites a primary source. Where evidence is contested or thin, this is stated. Field is moving fast: see `daily-agent/news-feed.md` for updates after the maintenance date of this file.

---

## 1. `llms.txt`

### Origin and spec

Jeremy Howard (Answer.AI) proposed `/llms.txt` on 3 September 2024 ([Answer.AI](https://www.answer.ai/posts/2024-09-03-llmstxt.html), [llmstxt.org](https://llmstxt.org/)). A markdown file at the **site root** (`/llms.txt`, not `/.well-known/`) that gives LLMs a curated map of a site's content.

Required structure:
- H1 with project name.
- Optional blockquote summary.
- Optional H2 sections, each with a markdown list of `[Title](URL): description`.
- Optional `## Optional` section for content that can be skipped under tight context budgets.

Companion file `llms-full.txt` concatenates atual content (not just links). Used by Cloudflare, Vercel, Anthropic for their developer docs ([Cloudflare](https://developers.cloudflare.com/llms.txt), [Anthropic](https://docs.anthropic.com/llms.txt), [Vercel](https://vercel.com/docs/llms-full.txt)).

### Adoption status (Jul 2026)

**Publishers.** Cloudflare, Vercel, Anthropic, Mintlify and hundreds of dev-tool / SaaS docs sites publish `llms.txt` and/or `llms-full.txt`. Cloudflare reports agents pointed at their `llms.txt`-served docs use ~31% fewer tokens and reach correct answers ~66% faster than against unrefined sites ([Cloudflare](https://blog.cloudflare.com/agent-readiness/)). Originality.ai's year-long tracking study (3M+ sites monitored, updated Jun 2026) found `llms.txt` instances grew **8.8x**, from 4,088 (Jun 2025) to 36,120 (May 2026); including the companion `llms-full.txt`/`ai.txt` formats, 38,980 sites had adopted at least one variant ([Originality.ai via ppc.land](https://ppc.land/llms-txt-adoption-rises-8-8x-but-97-of-files-get-zero-ai-requests/)).

**Consumers.** No major LLM provider has publicly confirmed using `llms.txt` for inference or training.
- **Google.** Gary Illyes (Search Central Live, Jul 2025) and John Mueller publicly stated Google does not support `llms.txt` and has no plans to ([Search Engine Land](https://searchengineland.com/google-says-normal-seo-works-for-ranking-in-ai-overviews-and-llms-txt-wont-be-used-459422), [Search Engine Roundtable](https://www.seroundtable.com/google-does-not-endorse-llms-txt-40789.html)). Mueller compared it to the deprecated `keywords` meta tag; reconfirmed 2 Jul 2026 after Lily Ray flagged unrelated markdown-rendering artifacts in AI Overviews citation snippets ([Search Engine Roundtable](https://www.seroundtable.com/google-ai-overview-markdown-files-41595.html)).
- **OpenAI / Anthropic.** Anthropic publishes the file but has not stated Claude or ClaudeBot consume it. OpenAI has not announced support.
- **Server-log studies.** Otterly, Reboot Online and SE Ranking (~300k domains, Nov 2025) find AI crawlers requesting `/llms.txt` at near-zero rates with no measurable lift in AI citation ([Otterly](https://otterly.ai/blog/the-llms-txt-experiment/), [aeoengine summary](https://aeoengine.ai/blog/llms-txt-zero-usage-ai-bots-ignore)). Originality.ai's Jun 2026 update corroborates this at larger scale: despite the adoption growth, **97% of `llms.txt` files logged zero requests from AI crawlers** (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot, Google-Extended all overwhelmingly crawl HTML directly instead).

### Honest assessment

A community-maintained convention with growing publisher adoption but **no confirmed consumption by frontier LLMs in inference paths**. Useful as documentation hygiene and for agent-tool ecosystems that explicitly fetch it (some IDE agents). Not a substitute for structured data, server-rendered HTML, and classical SEO for visibility in ChatGPT Search, Perplexity, Google AI Overviews or Copilot.

Practical posture for destaque.ai clients: **publish it, do not promise inference impact.** A complete `llms.txt` plus `llms-full.txt` is a low-cost signal of technical hygiene that pays off if any inference-path consumption materialises. Make sure the URL count matches the sitemap: a `llms.txt` declaring 20 URLs while the sitemap holds 182 is worse than nothing (in-house audit of congruent.pt, 22 May 2026).

---

## 2. AI crawlers: `robots.txt` matrix (May 2026)

Each vendor distinguishes three kinds of agent. **Training crawls** are asynchronous and bulk, and can be blocked without removing the brand from the answer engine. **Search-index crawls** (`OAI-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`) build the stored copy that answers with search actually read; blocking these is what removes the brand from the answer engine. **User-triggered fetches** (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) are documented for actions a person asks for, such as pasting a URL or an agent browsing, and do not decide whether the site appears in search answers.

Correction, 8 Nov 2026: earlier versions of this section said the opposite, that blocking the real-time agents removes the brand. The vendors' own pages say otherwise (OpenAI: `ChatGPT-User` is "not used to determine whether content may appear in Search"), and a canary-token experiment over 20 sites (Seiden et al., CCS 2026, queries Mar-Apr 2026, mostly by API) found none of the three user agents feeding an answer. Claude adds a twist: its search reads Brave's index, and Brave does not crawl what `Googlebot` may not crawl, so **blocking `Googlebot` also removes a site from Claude's search answers**. Full evidence, per engine, in `como-os-motores-leem.md`.

### OpenAI ([developers.openai.com/api/docs/bots](https://developers.openai.com/api/docs/bots))

| User-agent | Purpose | Block effect |
|---|---|---|
| `GPTBot` | Training corpus collection | Excludes content from future foundation-model training |
| `OAI-SearchBot` | Indexing for ChatGPT Search: builds the OpenAI copy that search answers read | Removes from ChatGPT Search citation pool |
| `ChatGPT-User` | User-triggered fetch (a person asks ChatGPT to open a page, Custom GPT actions); per OpenAI, "not used for automatic crawling" and "not used to determine whether content may appear in Search" | Stops those user-requested visits; does not by itself remove the site from search answers |

If `OAI-SearchBot` and `GPTBot` are both allowed, OpenAI may use one crawl for both purposes (OpenAI bots page). Common B2B pattern: allow `OAI-SearchBot` (the one that decides inclusion) and `ChatGPT-User`, decide separately on `GPTBot`.

### Anthropic ([docs.anthropic.com](https://docs.anthropic.com); see [Search Engine Land](https://searchengineland.com/anthropic-claude-bots-470171))

| User-agent | Purpose |
|---|---|
| `ClaudeBot` | Training-data collection |
| `Claude-User` | User-triggered fetch (Claude reads a URL on demand) |
| `Claude-SearchBot` | Indexing to power Claude search results |
| `claude-code` | Claude Code CLI / SDK web-fetch tool (developer-driven) |

Legacy `anthropic-ai` and `Claude-Web` appear in older guides but have been superseded. All four current agents honour `robots.txt`.

What the agent list does not show: Claude's search answers are read from **Brave's index**, not from an Anthropic crawl. Brave has been on Anthropic's subprocessor list since 19 Mar 2025 (TechCrunch, 21 Mar 2025), and in the canary experiment (Seiden et al., CCS 2026) Claude's answers carried values served to Brave's crawler and to no Anthropic agent. `Claude-SearchBot` is documented but nearly absent from logs: on destaque.ai, Jun-Nov 2026, 1 `Claude-SearchBot` visit and 0 `Claude-User` against 126 measured Claude answers citing the site.

### Brave (the index behind Claude's search)

Brave says it does not announce a user agent of its own; the canary identified it by ASN 24940 and saw `Bravebot/1.0`. Brave **does not crawl what `Googlebot` is not allowed to crawl** ([Brave Search crawler](https://search.brave.com/help/brave-search-crawler)), so a `Disallow` for `Googlebot` also takes the page out of Brave and, through it, out of Claude. Brave offers a submission form to request a fresh read of changed pages.

### Google ([developers.google.com/crawling/docs/crawlers-fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers))

| Token | Type | Purpose |
|---|---|---|
| `Googlebot` | Crawler | Drives Search **and** AI Overviews + AI Mode (same index) |
| `Google-Extended` | **Control token, not crawler** | Opts out of using Googlebot-crawled content for Gemini training / grounding, without affecting Search ranking or AI Overview eligibility |
| `GoogleOther` | Crawler | Generic R&D fetches, blockable separately |

Critical implication: there is no separate AI-Overviews crawler. **Blocking `Googlebot` removes a site from AI Overviews entirely.**

### Perplexity ([docs.perplexity.ai](https://docs.perplexity.ai/docs/resources/perplexity-crawlers))

| User-agent | Purpose | robots.txt compliance |
|---|---|---|
| `PerplexityBot` | Indexing crawler | Yes |
| `Perplexity-User` | Real-time user-triggered fetch | Perplexity docs state this agent **does not follow robots.txt** because it is tied to a live user action |

Answers read Perplexity's own index (200 billion+ URLs), where a machine-learning model decides whether and when to re-index each URL and documents are split into passages at indexing time ([Perplexity Research](https://www.perplexity.ai/hub/blog/architecting-and-evaluating-an-ai-first-search-api), 25 Sep 2025). `PerplexityBot` is the agent that matters for inclusion; `Perplexity-User` was not observed feeding any answer in the canary experiment, which did see content served to `Googlebot` reaching Perplexity answers (Seiden et al., CCS 2026).

Two further pieces of the pipeline were described by Perplexity on 12 Nov 2026 ([Perplexity Decider](https://www.perplexity.ai/hub/blog/perplexity-decider)): every user query passes a multi-head classifier, and one head decides whether the query triggers web search at all; and Perplexity says it uses its Decider model to judge page quality as pages are crawled. What this explains: a page can be excluded before any answer is generated (a query that does not trigger search cites nothing; a page judged low quality at crawl time may never be retrievable). Perplexity does not say Decider runs the production query classifier (it is benchmarked against it), nor what counts as quality. Caveat: vendor blog, no published criteria. On 16 Nov 2026 Perplexity named the criteria Decider applies to search results in its Monitor API: relevance, source legitimacy, new information and freshness, each with a threshold ([Monitor API](https://www.perplexity.ai/hub/blog/introducing-perplexitys-monitor-api)). That is a different product from answer generation, so it shows what Decider can score, not that the answer engine weights the same four.

On 17 Nov 2026 Perplexity described how it turns a page from its index into text, in its Context API ([Context API](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page)): the page is split into blocks and "a model scores each block as main content or boilerplate", only content blocks are kept; query-specific passages are selected from the page "rather than generating a summary"; by default the copy used is one fetched within the last two days, otherwise a live fetch; metadata read includes title, description, language, author, published date and Open Graph tags. What this explains: text placed in navigation, footers, sidebars or repeated templates is likely discarded before any passage is ranked, and a self-contained passage that answers a question can be lifted as is. Caveat: this is an API product on the same index; Perplexity does not say the answer engine uses the same extractor, and nothing is said about JavaScript rendering, tables or structured data beyond Open Graph.

Cloudflare published a report (4 Aug 2025) alleging Perplexity used undeclared/rotating crawlers to bypass no-crawl directives ([Cloudflare](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/)). Perplexity disputed the framing. Compliance posture is contested.

### Other AI crawlers

| User-agent | Operator | Purpose | Notes |
|---|---|---|---|
| `Meta-ExternalAgent` | Meta | Training (Llama, Meta AI across FB/IG/WA/Threads) | |
| `Meta-WebIndexer` | Meta | Crawls to improve Meta AI search results; Meta: allowing it "helps us cite and link to your content in Meta AI's responses" | Answer-side crawler, independent of `Meta-ExternalAgent` ([Meta Web Crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/), updated 21 May 2026, read 23 Nov 2026) |
| `Meta-ExternalFetcher` | Meta | Fetches individual links at a user's request, including agentic tasks | Meta says it "may bypass robots.txt rules" |
| `Meta-ExternalAds` | Meta | Advertising and other business products | |
| `Amazonbot` | Amazon | Product improvement; "may be used to train Amazon AI models" | IP list at developer.amazon.com/amazonbot/ip-addresses/ ([Amazon](https://developer.amazon.com/amazonbot), read 23 Nov 2026) |
| `Amzn-SearchBot` | Amazon | Search experiences such as Alexa; "does not crawl content for generative AI model training" | Follows the rules given to other search bots when not named in robots.txt |
| `Amzn-User` | Amazon | Live fetch for user actions (e.g. Alexa questions); not used for training | May not follow all robots.txt directives |
| `FacebookBot` | Meta | Historically link previews; per Meta docs also training | |
| `Bytespider` | ByteDance | Training for TikTok / ByteDance AI products | History of ignoring `robots.txt` in past reports; current posture uncertain |
| `Applebot-Extended` | Apple | Control token: opt-out of Apple Intelligence training | Apple's equivalent of Google-Extended |
| `CCBot` | Common Crawl | Open crawl whose corpus feeds many third-party training pipelines (GPT-3 ancestry, LLaMA, etc.) | Blocking CCBot is the closest one-line opt-out of "the open web training pool" |
| `cohere-ai` | Cohere | Training |
| `Diffbot` | Diffbot | Knowledge-graph crawl |

### Crawl-to-refer ratios and training-vs-search split (TechnologyChecker.io, Sep 2026 update)

TechnologyChecker.io's recurring robots.txt/crawler report (methodology: Cloudflare Radar API telemetry across 330 cities in 125+ countries, cross-referenced against a robots.txt sample of 4,000+ files parsed quarterly) published its September 2026 update: `GPTBot` is the most-blocked AI crawler in robots.txt; `ClaudeBot` crawls an estimated 20,583 pages for every one referral it sends back to a site; and 89.4% of all AI-crawler traffic serves training or mixed purposes rather than real-time search/answer grounding. Not a primary-source Cloudflare publication (`WebFetch` to technologychecker.io not attempted this session; found via `WebSearch` summary only, single secondary source, no independent corroboration found), so treat the exact ratios as directional, not confirmed fact. It reinforces, with a number, the training/answer-engine split already documented in "Practical pattern for B2B SaaS" below: crawlers with a very high crawl-to-refer ratio are the ones for which blocking training and allowing answer-engine bots costs a site the least.

### Cloudflare "Content Signals" robots.txt extension: no effect confirmed (Jul 2026)

Cloudflare's "Content Signals" policy extends `robots.txt` with three declarable preferences (`search`, `ai-input`, `ai-train`) letting site owners state intent for how crawled content may be used. John Mueller (Google) confirmed on-record, 6 Jul 2026, that the directive has "no effect whatsoever" on any crawler: including Google's own: and that Google does not consume it, nor `llms.txt` / `llms-author.txt`, for crawling or ranking decisions ([Search Engine Roundtable](https://www.seroundtable.com/google-cloudflare-content-signals-41631.html)). Same posture as §1: an unenforced declaration of intent, not a technical control.

### Sinal partilhado de preferência de treino de IA (IETF AIPREF): intenção anunciada, ainda sem efeito (30 Out 2026)

A 30 Out 2026 a Google anunciou que pretende adotar o rascunho do grupo AIPREF do IETF: o dono do site declara uma só vez, no `robots.txt`, a preferência de treino de IA (`user-agent: __usage_ai-training`), em vez de listar cada fornecedor. A Google aponta o início de 2027 (a página de crawlers comuns menciona "early 2027") e, segundo a cobertura, trataria o token partilhado como um `Google-Extended` disallow quando este não estiver declarado. Bing, OpenAI ("nos próximos meses", sem data) e Anthropic anunciaram o mesmo tipo de intenção. É um rascunho individual, não uma norma adotada, e algumas áreas continuam em disputa. Fontes: [Search Engine Roundtable, 30 Out 2026](https://seroundtable.com/google-ai-training-control-42430.html) (secundária, cita a documentação da Google; o post original do Search Central não foi lido); [rohitai.com sobre o anúncio da OpenAI](https://rohitai.com/blog/openai-shared-website-ai-training-preferences) (secundária). O que explica: a preferência de treino é um eixo separado do acesso de pesquisa. Os `robots.txt` atuais com `Google-Extended`, `GPTBot` e `ClaudeBot` mantêm-se; `OAI-SearchBot` e a presença no AI Overviews/AI Mode (controlo próprio no Search Console, Settings > Search generative AI) não mudam por causa deste token. Sem ação técnica agora: rever a política de treino por fornecedor quando os tokens forem suportados. Atualização 25 Nov 2026: a página [gen-ai-controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) (atualizada a 24 Nov, leitura direta) confirma em fonte primária que a Google "intends to support" o sinal `user-agent: __usage_ai-training` "in early 2027", descrito como sinal de treino.

### Bing separa a preferência de treino da de grounding (30 Out 2026; em vigor a 1 Fev 2027)

A Microsoft publicou a 30 Out 2026 dois eixos de preferência distintos, lidos diretamente a 11 Nov em [blogs.bing.com](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/). **Treino**: `User-Agent: __usage_ai-training` + `Disallow` no `robots.txt` (o token AIPREF da secção anterior, já suportado pela Bing), ou ao nível da página `<meta name="Bingbot" content="ai-training:disallow">` / `X-Robots-Tag: Bingbot: ai-training:disallow`, que se sobrepõe ao `robots.txt`. **Grounding** (o texto usado para compor respostas): só ao nível da página, com três valores: permitido (defeito), `ai-grounding:disallowextended` (só experiências da Microsoft, como Copilot e Microsoft 365; fica fora do Web IQ e da API de grounding do Foundry) e `ai-grounding:disallow` (fora de todas as respostas, Copilot incluído). Não há preferência de grounding no `robots.txt`. Calendário: a Bing honra as novas preferências a partir de 1 Fev 2027, à medida que recolhe cada página; `NoArchive` e `NoCache` deixam de ser lidos como preferência de IA a 1 Mar 2027; desde 15 Dez 2026 o Bing Webmaster Tools aceita uma preferência de grounding temporária para quem usa essas etiquetas (até nova recolha ou 30 Set 2027). Lançada nesse dia (Krishna Madhavan, Microsoft, no LinkedIn, via [SE Roundtable](https://www.seroundtable.com/bing-webmaster-tools-temporary-ai-preferences-42774.html), 15 Dez 2026): só para sites onde a Bing tinha detetado `NoArchive` ou `NoCache` a 15 Dez; em Configuration > Temporary AI preferences escolhe-se Allow, DisallowExtended ou Disallow, a escolha fica fechada ao fim de 24 horas (uma alteração permitida nesse prazo), não cobre treino, e a Microsoft avisa que manter só as etiquetas antigas não chega para conservar a restrição. Nada disto muda a elegibilidade na pesquisa Bing nem o acesso do Bingbot. O que explica: ao contrário do AIPREF da Google (só treino), a Bing dá ao dono do site um botão que tira a página das respostas do Copilot sem a tirar do índice, o que é mais uma razão para uma queda de citação no Copilot sem queda de indexação (ver §5, "Evolving role of the index"). Na auditoria: procurar `NoArchive`/`NoCache` (que hoje podem estar a excluir páginas do grounding sem intenção) e qualquer `ai-grounding:disallow` em páginas que o cliente quer ver citadas.

### Confirmed by cross-corroboration: Cloudflare default-blocks AI crawlers on ad-supported pages from 15 Sep 2026 (methodology trigger, 14 Set 2026)

Upgraded from watch to confirmed on 14 Set 2026. Direct fetch to `blog.cloudflare.com/content-independence-day-ai-options/` remains blocked (`EGRESS_BLOCKED`, this session), so this is still not a primary-source read: but the corroboration bar is now met by volume and quality of independent sources, not a single fetch: 9+ independent outlets, including two mainstream tech-press outlets that covered Cloudflare's original announcement directly (TechCrunch, Engadget, both 1-2 Jul 2026) alongside specialist trackers (chudi.dev, crawl-lab.com, fastcrw.com, novaproxy.io, theaiinsider.tech, technology.org, Help Net Security), all describing the identical mechanism with matching specifics and no contradicting source found in any search: from **15 Sep 2026**, new Cloudflare domains, new customers and all existing Free-tier customers get **Training** and **Agent** crawlers blocked by default on any page that shows ads, while **Search** crawlers stay allowed by default; a multi-purpose crawler (Googlebot, Bingbot, Applebot) is blocked too if the site blocks Training, even though those same crawlers also do search indexing. Site owners can opt out via Security settings before the deadline. Announced by Cloudflare in early Jul 2026, taking effect 15 Sep 2026.

This is a real technical block at the CDN layer, in front of any site's own `robots.txt`, not a declared-intent flag like Content Signals above. **Methodology trigger, per `SKILL.md` § Methodology evolution**: any client audit that checks `robots.txt` for AI-crawler access is now incomplete if the client sits behind Cloudflare, on the Free tier or a domain onboarded after the cutover, and monetizes the page with ads: the CDN can silently override a permissive `robots.txt`. Audit workflow needs a Cloudflare AI-crawler-category check (Security → Bots → AI Crawl Control, or equivalent) wherever a client's DNS/CDN is Cloudflare, in addition to the existing `robots.txt` read. See `methodology-changelog.md` for the trigger record; the `SKILL.md` § Audit workflow prose itself is still pending (a routine commit touching `SKILL.md` breaks the `routine-automerge` allowed-path check, so this reference file carries the applied rule until a session with a mandate to edit `SKILL.md` directly runs). See `daily-agent/news-feed.md` 2026-09-14 for the founder alert (opt-out window closes 15 Set, one day after this entry).

**Effective date confirmed (15 Set 2026), no measured impact yet:** the cutover happened as scheduled today; direct fetch to `blog.cloudflare.com` still blocked (`EGRESS_BLOCKED`, this session), corroboration held again across a fresh batch of independent trackers publishing on the day itself, none contradicting the mechanism above. No dated report of an actual citation-traffic or crawl-access loss tied to today's specific cutover was found, and no statement from Google, Bing, OpenAI or Anthropic about their own crawlers' behaviour changing in response. **Distinct from an older, separate Cloudflare default** some secondary sources conflate with this one: a "Block AI bots" toggle reported as on-by-default for new domains since Jul 2025, which blocks training and retrieval crawlers indiscriminately, with no ads/tier condition. That older toggle is not the Training/Agent-on-ad-pages category split documented above; auditors should not treat coverage of one as evidence about the other. Audit action from here is standing, not a one-off: check AI Crawl Control on every Cloudflare client, not just at today's cutover.

### Cloudflare passa a dizer aos motores que páginas existem (anúncio 8 Dez 2026; em vigor a 15 Jan 2027)

Lido diretamente a 16 Dez 2026 em [blog.cloudflare.com/ai-discovery](https://blog.cloudflare.com/ai-discovery/). Nova definição "Share site and page insights", ligada por defeito em todos os planos: sites novos desde 8 Dez 2026, todos os outros a partir de 15 Jan 2027. Para cada página pública, a Cloudflare passa a serviços de pesquisa e IA que a página existe, se carrega, que tipo de recurso é (página, RSS, API), se mudou desde a última vez e quanto interesse recebe (agregado, por país); não partilha o conteúdo nem nada sobre visitantes, e só partilha com serviços cujos robôs seguem os princípios de robôs da Cloudflare. As regras de WAF, gestão de robôs e AI Crawl Control mantêm-se por cima. Desliga-se por domínio em Agent Readiness > Overview, e desligar não bloqueia nenhum robô. Num piloto com cerca de 1% da rede, a OpenAI descobriu e indexou "centenas de milhões" de páginas que não tinha visto (número da Cloudflare, sem método publicado); em Novembro mais de 30% dos pedidos de robôs identificados eram redundantes, e a Cloudflare avisa que alguns sites podem ver mais rastreio no início.

O que explica: um motor só cita o que encontrou, e os robôs encontram páginas seguindo links. Uma página de produto, preço ou documentação com poucos links a apontar para ela pode nunca ser descoberta; atrás da Cloudflare, depois de 15 Jan, passa a ser anunciada pelo tráfego que já recebe. Na auditoria: perguntar se o cliente está na Cloudflare e se a definição está ligada; uma subida de rastreio por robôs de IA a partir de meados de Janeiro, sem mudança no site, pode vir daqui e não de uma mudança do motor.

### Google: o que acontece quando o robots.txt falha (correção da documentação, 2 Dez 2026)

A Google corrigiu a secção "Handling of errors and HTTP status codes" da sua interpretação do robots.txt para bater com o comportamento real do Googlebot e com o RFC 9309; diz que o robô não mudou, só a página ([changelog dos robôs, 2 Dez 2026](https://developers.google.com/crawling/docs/changelog), leitura direta 4 Dez; [especificação](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec#http-status-codes)). O que a página passa a dizer: um `429` é tratado como um `5xx`; um `5xx` ou `429` pode recorrer à última cópia em cache do robots.txt; uma falha de DNS ou de rede é um caso à parte, sem recurso à cache, e em geral o Google pára de rastrear o site até o problema se resolver; os outros `4xx` não mexem no ritmo de rastreio. A leitura de [SE Roundtable](https://www.seroundtable.com/googlebot-interprets-robots-txt-specifications-42670.html) (secundária): um site cujo robots.txt nunca foi lido com sucesso e responde `5xx` ou `429` tem menos probabilidade de ser rastreado sem restrições do que a versão antiga sugeria.

O que explica: um robots.txt atrás de uma CDN ou firewall que desafia robôs (`429`, `503`) ou um DNS instável não deixam o site "aberto por omissão"; travam o rastreio, e o que não é rastreado não chega à Pesquisa nem às respostas de IA que assentam nela. Na auditoria técnica, o estado HTTP do `/robots.txt` pedido como Googlebot verificado entra na mesma verificação que a da CDN (ver `como-os-motores-leem.md` §5.3).

### Practical pattern for B2B SaaS

Allow the **search-index** crawlers (they decide whether the site can appear in answers with search) and the **user-triggered** agents (they serve requests a person makes):
```
User-agent: Googlebot
User-agent: Bingbot
User-agent: OAI-SearchBot
User-agent: PerplexityBot
User-agent: Claude-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-User
User-agent: Perplexity-User
Allow: /
```

`Googlebot` carries three engines here (AI Overviews and AI Mode, Gemini grounding, and Claude through Brave), and `Bingbot` carries Copilot. Check the firewall and CDN as well as `robots.txt`: a WAF rule that challenges `OAI-SearchBot` removes the site from ChatGPT answers just as a `Disallow` does.

Decide deliberately on **training** crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `Meta-ExternalAgent`, `Bytespider`, `CCBot`). The training/answer distinction is the GEO-relevant decision. A B2B SaaS that wants discovery should normally allow both; a publisher that wants payment for training data should block training while allowing the search-index crawlers.

The Congruent case (in-house audit, 22 May 2026) is illustrative: explicit `Allow: /` for `GPTBot`, `Claude-Web`, `anthropic-ai`, `PerplexityBot`, but missing the modern `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot` and `Bytespider` - leaving silent gaps.

**`Google-Extended` and AIO retrieval: a correlation study, later contradicted (SIGIR '26, Jul 2026; see the note that follows).** Grossman et al., "How Generative AI Disrupts Search" ([arXiv:2604.27790](https://arxiv.org/abs/2604.27790), formally published at SIGIR '26, Melbourne, 20–24 Jul 2026; see `benchmarks.md` §27), find that sites disallowing `Google-Extended` are significantly less likely to be retrieved by Google AI Overviews, even when the content is otherwise crawlable and accessible. This is the first controlled empirical evidence: not just vendor guidance: that the training/answer-engine distinction above has a measurable, engine-specific effect for Google: blocking `Google-Extended` is not a neutral "opt out of training only" choice, it carries a real AIO-visibility cost.

**Google contradicts the causal reading (24 Nov 2026).** Two Search Central pages updated on 24 Nov 2026 and read directly on 25 Nov say the opposite of the causal reading above. [gen-ai-controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls): "Google-Extended status is not used as a ranking signal in Search and doesn't affect a site's inclusion in Search", and its table gives "Stay on Google Search (including AI Overviews and AI Mode), but limit AI model training and grounding on other Google generative AI products" → "Disallow Google-Extended in robots.txt." [Google-Extended](https://developers.google.com/crawling/docs/google-extended): the token covers grounding "aside from Search and other Search services"; presence in AI Overviews and AI Mode is governed by the Search generative AI control in Search Console, plus `nosnippet`/`max-snippet`/`noindex`. What this means: the Grossman association is a correlation (sites that block `Google-Extended` may differ in other ways, for example blocking more bots or restricting snippets) and no longer supports advising clients to allow `Google-Extended` for AIO visibility. The decision on `Google-Extended` is a training and Gemini-products decision. The `google_aio` playbook item was rewritten on 25 Nov 2026 (see `methodology-changelog.md`).

---

## 3. Schema.org and structured data for AI

JSON-LD remains the format recommended by Google and the one major AI engines (Bing/Copilot, Perplexity, ChatGPT Search) parse most reliably as of 2026 ([schema.org](https://schema.org), [Google structured-data docs](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)). Microdata and RDFa are still valid but JSON-LD is the practical default.

### Types that matter most

| Type | Why it matters | Common gaps in B2B sites |
|---|---|---|
| `Article` / `NewsArticle` / `BlogPosting` | Author, `datePublished`, `dateModified`, `publisher`. Freshness signal for ChatGPT Search and Perplexity. | Missing `Person` author with credentials |
| `FAQPage` | Atomic Q-A pairs map cleanly onto generative answer extraction. Google deprecated FAQ rich results in classic SERPs (Aug 2023), but markup is still parsed as a structural signal by AI engines. | Used decoratively without real questions |
| `HowTo` | Step structure aligns with procedural answers. | Step images missing |
| `Product` / `Offer` / `AggregateRating` | Pricing, features, review signals for entity-resolution. | `Offer.priceCurrency` missing, ratings inflated |
| `Course` / `CourseInstance` / `educationalCredentialAwarded` | Required for Google Courses rich results and for LLMs to extract modality / certification. | Entire catalogues without `Course` (Congruent: 169 cursos sem schema) |
| `JobPosting` | Required for Google Jobs and for LLMs to surface vacancies. | `validThrough`, `hiringOrganization.sameAs` missing |
| `Event` | Date, location, recurrence. | `eventStatus` and `eventAttendanceMode` post-pandemic |
| `Organization` + `sameAs` | Entity disambiguation; `sameAs` links to Wikidata, LinkedIn, Crunchbase, GitHub feed knowledge-graph linking. | `sameAs` empty: the single most common B2B gap. Without `sameAs` no Knowledge Panel. |
| `WebSite` + `potentialAction` (SearchAction) | Sitelinks search box rich result. | `potentialAction` missing |
| `Person` | `jobTitle`, `worksFor`, `sameAs` → supports E-E-A-T author signals. | No author pages at all |
| `BreadcrumbList` | Site structure signal. | Missing in templated pages |
| `ClaimReview` / `Claim` | Fact-check markup; high-trust signal for verification queries. | Only used by news orgs |

### Review/AggregateRating: fake and incentivized reviews prohibited (Jul 2026)

Google updated the Review snippet structured-data documentation (24 Jul 2026) with an explicit guideline: "Don't include fake or undisclosed incentivized reviews on your page or in your structured data markup" ([developers.google.com](https://developers.google.com/search/docs/appearance/structured-data/review-snippet), reported by [Search Engine Land](https://searchengineland.com/google-says-dont-include-fake-or-undisclosed-incentivized-reviews-in-review-snippet-structured-data-483456)). Examples given: reviews not based on a genuine experience, and reviews exchanged for money/discounts/vouchers/free products without clear, prominent disclosure of the incentive. This tightens (does not replace) the existing `AggregateRating` guidance in the table above: clients with testimonial/review sections should confirm their markup and underlying review-collection process comply before the next technical audit; not yet clear whether this is enforced by automated re-crawls or by manual action only.

### NLWeb: open protocol for natural-language site queries (Jun 2026)

Announced at Microsoft Build 2026 and led by R.V. Guha (co-creator of Schema.org), **NLWeb** is an open protocol letting any site accept natural-language queries: from humans or AI agents: without custom development, built on top of existing structured data ([Microsoft Source](https://news.microsoft.com/source/features/company-news/introducing-nlweb-bringing-conversational-interfaces-directly-to-the-web/)). It is early-stage (no adoption or citation-impact data yet, unlike the `llms.txt` null results above) but directionally significant: it treats well-formed Schema.org markup as the substrate for conversational retrieval rather than just rich-result eligibility. Track for adoption signals before recommending implementation; the types-table above (`Organization`, `Product`, `FAQPage`, etc.) is the same foundation NLWeb consumes, so clients with clean schema are already positioned to adopt it cheaply if it gains traction.

### The Ahrefs schema null result (May 2026)

Ahrefs' May 2026 study compared 1,885 pages with newly-added schema against 4,000 controls (Aug 2025 – Mar 2026) ([Ahrefs](https://ahrefs.com/blog/schema-ai-citations/)). Result: no meaningful citation uplift; AI Overviews showed a small but statistically significant 4.6% **decline** for schema-added pages.

Caveats: test pages were already heavily cited. Schema may still matter for:
- Cold-start pages without established citation history.
- Bing / Copilot (Microsoft's Fabrice Canel, Mar 2025, publicly stated schema helps Copilot understand content).
- Rich-result-eligible queries on Google (Courses, Jobs, Events, Products) where rich results are an organic-CTR lever independent of AI Overviews.

The strong-form claim "schema gives +X% citations" is unsupported. The weak-form claim "schema reduces ambiguity for retrieval and rich-results eligibility" remains correct.

### Schema.org v30.1: JSON-LD context lost implicit `@type` coercion (15 Sep 2026)

Release `schemaorg/schemaorg#4854` ("Fixed bugs and documentation issues") removed the `@type` coercion keywords from the JSON-LD `@context` file for 126 terms: 80 lost `@type: @id` coercion, 46 lost `@type: Date` coercion, including widely-used properties like `mainEntityOfPage`, `dateModified`, `usageInfo` and `documentation` (rationale in upstream issue `#4852`). No new types or deprecated terms: this is a context/data-typing fix, not a vocabulary addition. Practical effect: JSON-LD that relied on the context file to *implicitly* coerce a plain string into an `@id` reference or an ISO date now needs that typing to be explicit in the markup itself (`{"@type": "@id", "@value": "..."}` style, or an explicit `Date` wrapper) to parse the same way against the updated context. Not yet verified against the official changelog page (`schema.org/docs/releases.html` blocked to direct fetch this session); sourced via a third-party GitHub issue analysis (`netwerk-digitaal-erfgoed/dataset-register#2378`) that cites the PR and upstream issue directly. **Not yet confirmed to cause any real-world parsing breakage** in a major consumer (Google Rich Results Test, an AI engine's structured-data parser): flagged here as a watch item, not an audit-methodology change, pending either a first-hand breakage report or direct read of the official changelog. Source: [github.com/netwerk-digitaal-erfgoed/dataset-register/issues/2378](https://github.com/netwerk-digitaal-erfgoed/dataset-register/issues/2378) (15-16 Sep 2026, secondary analysis of primary PR/issue).

---

## 4. E-E-A-T (May 2026)

Source: Google Search Quality Rater Guidelines, latest version 10 December 2026 (previous: 11 September 2025) ([raterhub PDF](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), [overview](https://services.google.com/fh/files/misc/hsw-sqrg.pdf)).

Framework remains Experience, Expertise, Authoritativeness, Trustworthiness, with **Trust** as central ("the most important member of the E-E-A-T family"). Sept 2025 revision:

- Renamed YMYL category "Society" → "Government, Civics & Society".
- Added an explicit chapter on how raters should evaluate AI Overviews (the rated unit can now be an AI-synthesised answer, not just a page). First time AI-generated SERP features are formally part of the rater workflow.
- Tightened guidance on scaled content abuse, expired-domain abuse and site-reputation abuse: all now explicitly cover AI-generated mass content.

**December 2026 revision (10 Dec 2026, 189 pages, read directly from the change log in Appendix 2).** Clarified guidance on query interpretation and intent; added Needs Met guidance for **multi-part queries** (does a result satisfy every part of a question with more than one requirement) and a Highly Meets+ rating for results that nearly fully meet a query with two strong intents; simplified parts of the Needs Met guideline; added Page Quality guidance for **outdated content** (historical content can still rate High if clearly labelled as historical; outdated advice presented as current, e.g. medical, can rate Low or Lowest) and for **mildly misleading** main content ([raterhub PDF](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf); summary by [Search Engine Roundtable](https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html)). Why it matters for GEO: multi-part questions are exactly the shape of conversational prompts, so the rubric now rewards a page that answers every requirement of a compound question, and visibly dated pages presented as current become a quality liability rather than neutral. The change log does not mention AI Overviews.

### Relevance to GEO

E-E-A-T is not directly a ranking signal: it is a rubric raters use to evaluate quality, which informs Google's quality-signal training data. Because Google AI Overviews and AI Mode draw from the same Search index and quality signals as classical Search, E-E-A-T pressures (named authors, declared experience, verifiable credentials, transparent publishing entity, accurate citations) propagate into which pages are *eligible* to be cited in AI Overviews.

For Perplexity, ChatGPT Search and Copilot, "E-E-A-T" is not their stated rubric, but they all use overlapping proxies: domain authority, citation graph, freshness, named authorship and entity recognition. Treat E-E-A-T as a useful umbrella concept that maps approximately onto how every major answer engine ranks source trustworthiness.

---

## 5. Retrieval and citation mechanics by engine

All five systems below use a variant of **retrieve → rank → generate → cite**, and almost none of them visits the site at answer time: they read a stored copy, built earlier by an index crawler and split into passages. Differences are in retrieval backend, citation density, and how aggressively the model is allowed to synthesise without attribution. Per-engine evidence (documented, measured, inferred, unknown), recrawl latency and how to accelerate it: `como-os-motores-leem.md`.

| Engine | Retrieval backend | Citation density | Notable bias |
|---|---|---|---|
| **ChatGPT Search** | OpenAI's own index and cache, fed by `OAI-SearchBot` (internal name "Labrador", Peec AI, Sep 2026); third-party results (Bing, Google via intermediaries) mainly to discover and rank URLs, weight unmeasured. In the canary experiment the answer text came only from `OAI-SearchBot` (Seiden et al., CCS 2026) | ~7.9 cit/answer (Profound, 118k answers) | Wikipedia ~47.9% of top citations; Reddit prominent. Web search enabled on only ~34.5% of queries (Semrush clickstream, Feb 2026, [link](https://www.semrush.com/blog/chatgpt-search-insights/)) |
| **Perplexity** | Own index (`PerplexityBot`), re-indexing scheduled by an ML model, passages ranked hybrid lexical + semantic; content served to `Googlebot` also observed in answers (canary). `Perplexity-User` is for user-requested visits | ~21.9 cit/answer | Reddit ~46.7% of top citations; ~14% YouTube; G2/review platforms |
| **Google AI Overviews / AI Mode** | Google index | Median cited page ~14 months old (recency not strongly predictive) | YouTube now most-cited domain; **query fan-out**: a single AIO is decomposed into sub-queries, so pages outside top-3 of any one query can still cite. Since 12 Nov 2026 AI Mode runs on Gemini 4 Hydrogen by default, and Google says the upgraded fan-out issues simultaneous queries "across all the relevant subtopics" and surfaces "a broader range of helpful links than before" ([blog.google, 12 Nov 2026](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/)): what this explains is why subtopic coverage, not rank on the head query, decides more of the citation pool |
| **Claude (web search)** | Brave Search index (subprocessor since Mar 2025; confirmed by canary, Mar-Apr 2026); Brave follows `Googlebot` permissions | Lower citation count; conservative: claims sourced when uncertain, others left uncited | API requires citations to be shown to end users when surfacing search results ([Anthropic web-search docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)) |
| **Bing Copilot** | Bing index | Format similar to ChatGPT Search | First-party citation telemetry now exposed via Bing Webmaster Tools "AI Performance" dashboard (public preview 9 Feb 2026, [Bing blog](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)) |
| **Gemini (Gemini Advanced + AI Mode)** | Google index, Gemini reasoning | Verbose; cites less densely than Perplexity | Strong YouTube/Reddit pull |

### Web IQ (Jun 2026): Bing grounding for agents, and what it does not prove about ChatGPT

Microsoft's **Web IQ**, launched 2 Jun 2026, is a grounding-API suite built on the Bing index but designed for AI agents rather than human searchers: it returns "passages and structured evidence objects" and prioritises fast information extraction over classic result ranking ([Bing Search Blog](https://blogs.bing.com/search/June-2026/Announcing-Microsoft-Web-IQ), Knut Risvik, 2 Jun 2026; [Search Engine Land](https://searchengineland.com/microsoft-releases-web-iq-powered-by-bing-but-designed-for-how-ai-agents-search-479194)).

**Correction, 8 Nov 2026.** This section used to say Web IQ "currently powers both Microsoft Copilot and OpenAI's ChatGPT Search". Neither Microsoft's blog post nor the product page ([webiq.microsoft.ai](https://webiq.microsoft.ai/)) names ChatGPT, or any other customer product; the claim came from secondary coverage and has no primary source. What is documented about ChatGPT points elsewhere: OpenAI's own index fed by `OAI-SearchBot` holds the text that enters the answer, and in the canary experiment (Seiden et al., CCS 2026) sites that were in Bing returned Bing-served values through Copilot but only `OAI-SearchBot`-served values through ChatGPT. Practical implication: Bing indexing hygiene stays a Copilot lever and a plausible discovery path for ChatGPT, but it is not the lever that puts a page's text into a ChatGPT answer; that is `OAI-SearchBot` access plus server-rendered HTML. See `como-os-motores-leem.md` §2.

**Update, 07 Sep 2026: ChatGPT also grounds against Google, not only Bing.** (Read with the 8 Nov 2026 correction above: Google and Bing results most likely decide *which URL* ChatGPT considers, while the text comes from OpenAI's stored copy.) A controlled test (Malte Landwehr, via [Peec.ai](https://peec.ai/blog/chatgpt-built-its-own-search-index), 4 Sep 2026) found a zero-traffic site received a Google Search Console referral spike specifically on days ChatGPT queried it: direct behavioral evidence that ChatGPT still queries Google to ground some answers, alongside the Bing/Web IQ path above. The same post reports Bing turning up inside ChatGPT Deep Research's SSE event stream. Single-source, informal methodology (one site, not peer-reviewed): treat as a lead, not a settled fact, but it changes the practical advice: Bing indexing hygiene is necessary but this suggests it is not sufficient on its own for ChatGPT visibility: classic Google indexing health is worth checking too, not assuming it's irrelevant because ChatGPT "uses Bing."

**Deeper read, 11 Sep 2026 (same Peec.ai post, not a new source): the internal index has a name and fan-out grew under GPT-5.6.** A second pass over the same 4 Sep Peec.ai article (this time via `WebSearch` summary only, direct fetch still blocked, so treat the specific numbers below as approximate, not verified against the original text) names the internal retrieval system "Labrador": a family of vertical indexes (web, PDF, YouTube, news across three recency tiers, arXiv, Wikipedia, local, finance, legal, medical, shopping, images) that runs alongside the Bing/Google paths above, with live production experiments (e.g. `prefer-index-over-serp-v3`) testing own-index results against SERP-sourced ones for shopping queries. The same reading reports that fan-out behaviour shifted materially when GPT-5.6 became the default model: single-query (no fan-out) share reportedly dropped from ~94% to ~43%, average sources retrieved roughly doubled, and multi-round fan-out (a second round of sub-queries) rose from ~5% to ~33%. Amplified on X by Lily Ray (~4-5 Sep). Practical implication, held provisionally given the sourcing: a page's odds of being read now depend less on ranking for one query and more on surviving a wider net of sub-queries and internal-index candidates; do not rewrite the "Faz:" guidance in `engine_playbooks.md` on this alone, revisit once the article itself has been read directly.

### Cross-engine domain overlap is low

Only **~11%** of cited domains appear in both ChatGPT and Perplexity (Profound, 680M citations Aug 2024 – Oct 2025, [link](https://www.tryprofound.com/blog/ai-platform-citation-patterns)). Optimising for one engine does not transfer cleanly to another. Budget accordingly.

### Claude and Claude Code are distinct answer engines (Sep 2026)

Same vendor, same brand name, very different citation behavior. Claude (claude.ai) uses web search in **93%** of answers; Claude Code, the developer-tooling product, only in **13%**. Brands cited for the identical prompt overlap only **~20%** between the two ([Profound](https://www.tryprofound.com/blog/claude-and-claude-code-are-distinct-answer-engines), 24 Aug 2026, corroborated by [Search Engine Journal](https://www.searchenginejournal.com/claude-code-rarely-searches-web-compared-claude-data/587584/), 31 Aug 2026). Practical implication: "we're visible in Claude" and "we're visible in Claude Code" are two different, largely uncorrelated claims: a client asking specifically about developer-tooling visibility needs a separate measurement, not an assumption that consumer-Claude presence transfers. This is the same lesson as the low cross-engine overlap above, but inside a single vendor's own product family: the boundary that matters is not always "which company," it can be "which product."

### Literal phrasing matters as much as topic coverage: surface-form bias in retrieval (Sep 2026)

A structural-retrieval study found that embedders used in retrieval pipelines can fail hard when content is semantically correct but phrased differently from the query: Hit@1 drops to **0%** at the most disguised phrasing level tested, even with the correct item ranked in the semantic top 10 ([arXiv:2609.01556](https://arxiv.org/abs/2609.01556v1), Sep 2026). Directional, not GEO-specific research (the benchmark spans math and agent trajectories), but the mechanism is the same one retrieval-augmented answer engines run on. Practical implication: mirroring the likely literal phrasing of user questions on the page (not just covering the topic conceptually) is a retrieval-stage lever, separate from and additive to the citation-stage levers already in this file (statistics, named quotes, question-answer structure).

### Passive discovery: background agents that cite without an active query (Jun 2026)

At I/O 2026 (27 Jun), Google launched **Search Agents** for AI Pro/Ultra subscribers: an agent that runs in the background 24/7 and pushes a notification with source citations when it finds something relevant, without the user issuing a query at that moment ([blog.google](https://blog.google/products-and-platforms/products/search/search-io-2026/)). This is a distinct discovery mode from query-time retrieval: visibility depends on being *continuously* citable and monitorable, not on ranking well for a one-off search. Practical implication: being crawlable/citable is now a condition for passive discovery too: a brand can be surfaced to a user who never searched for it that day. Still early (US rollout, Pro/Ultra only); revisit as it reaches more markets and tiers.

### Citation counts undercount real exposure (Jul 2026, absorbed retroactively Sep 2026)

Log-level analysis of ChatGPT Deep Research (~1,240 source records) found the agent reads far more pages than it ends up citing: it follows internal links and reads image alt text, and typically only the top 2-3 Bing results per sub-query make it into the read set at all ([Peec AI](https://peec.ai/blog/how-chatgpt-deep-research-reads-your-site-what-the-logs-reveal), Jun 2026; caveat: small sample, informal methodology, not peer-reviewed). Practical implication: "share of citation" as reported to clients is a floor, not a ceiling, on real model exposure: worth a methodological caveat in reports, not (yet) a metric change, given the sample size.

A separate position paper on GEO governance ([Wen et al., arXiv:2606.12439](https://arxiv.org/abs/2606.12439)) argues the same low-contestability dynamic creates two risks worth naming to clients: influence concentration (a handful of sources feed most answers on a topic) and undisclosed commercial influence in the evidence an engine cites. Argumentative, not empirical: flagged here as context for the "why GEO governance matters" conversation, not as an audit input.

### Canonicalization fixes can take up to two weeks to re-evaluate (Google, Jul 2026)

Google updated its canonicalization troubleshooting documentation to specify that, even after a duplicate-content issue is fixed, a page can stay clustered as a duplicate for up to two weeks before Google re-evaluates it; separation from the cluster is faster when the content difference between the pages is clear and significant ([Search Engine Land](https://searchengineland.com/google-clarifys-canonicalization-fixes-can-take-up-to-two-weeks-to-resolve-481998), 10 Jul 2026, corroborated by Search Engine Journal and Search Engine Roundtable). Practical implication for audits: after a technical fix (canonical tags, duplicate-content cleanup), do not read a still-duplicate signal in a follow-up check inside two weeks as the fix having failed; this sets client expectations and avoids premature reindexing requests. Absorbed 17 Sep 2026, retroactively, from the 10 Jul 2026 news-feed entry (moved out of the daily feed on truncation).

### Simple chunking beats semantic chunking in RAGAS tests (Jul 2026)

A controlled comparison of chunking strategies for retrieval-augmented generation over long, structured documents found that semantic (cluster-based) chunking did not outperform simpler fixed/recursive chunking, tested with the RAGAS framework ([Kreileder, Reisinger, Fischer, arXiv:2607.01852](https://arxiv.org/abs/2607.01852), 2 Jul 2026). Practical implication: an argument against over-engineering the indexing pipelines used by internal AEO audit tooling: a simpler chunking strategy is a reasonable default, not a shortcut that costs accuracy. Absorbed 17 Sep 2026, retroactively, from the 2 Jul 2026 news-feed entry (moved out of the daily feed on truncation).

### Attribution accuracy trades off against answer quality under context compression (Sep 2026)

A paper studying RAG pipelines that compress retrieved context before generation finds a measurable frontier: more aggressive compression improves answer fluency/relevance but degrades the model's ability to correctly attribute claims to the right source document ([arXiv:2609.14245](https://arxiv.org/abs/2609.14245), submitted 13 Sep 2026). Practical implication: an AI search product that compresses context to control token cost is not free of a citation cost, and a brand's citation showing up in the *retrieved* set is not evidence it survives into the compressed context the model sees when writing the answer. Single paper, no cross-engine measurement of which production systems compress how aggressively: treat as a hypothesis worth revisiting, not a confirmed mechanism, until independent replication or vendor disclosure narrows it. Absorbed 21 Sep 2026 from the same day's news-feed entry.

### AI Overviews gained a dynamic "Top Stories" layer (Jul 2026)

Google's mobile AI Overviews (US) now show a fully-live "Top Stories" carousel for developing-news topics: static AI-generated summary alongside dynamically-updating reporting from outlets Google labels "Preferred Sources" (e.g. NYT, Yahoo), rolled out after testing since May ([Search Engine Land](https://searchengineland.com/top-stories-roll-out-in-google-ai-overviews-482615), confirmed by a Google spokesperson, 17 Jul 2026). Practical implication: for news-adjacent B2B queries, AI Overviews is not a single static generation any more; it can blend in a continuously-refreshed source layer with its own (undisclosed) source-preference list, separate from the citations in the static summary. No EU/PT rollout confirmed as of this refresh. Absorbed 19 Sep 2026, retroactively, from the 17 Jul 2026 news-feed entry (moved out of the daily feed on truncation).

### AI Mode gained third-party app integrations: "Connected Apps" (Jul 2026)

Google AI Mode (US, English) lets users connect third-party accounts so the model can act inside them: launch partners Instacart (add items from a generated shopping list to cart), YouTube Music (save a curated playlist) and Canva (fetch templates), with more integrations promised ([blog.google](https://blog.google/products-and-platforms/products/search/connected-apps/), 16 Jul 2026). Practical implication: AI Mode is moving from answer-and-cite toward answer-and-act inside partner surfaces; a brand's exposure there increasingly depends on being an integration partner, not just a cited source. Early and US-only; revisit if it reaches the EU/PT or adds partners relevant to B2B SaaS. Absorbed 19 Sep 2026, retroactively, from the 17 Jul 2026 news-feed entry (moved out of the daily feed on truncation).

### Structured presentation causally concentrates citation credit (Sep 2026)

A causal audit of agentic search finds that how a source is *presented*, not just what it says, shifts which source gets cited when several sources equally support the same claim. The design: 113 same-call document pairs drawn from 129 everyday-query transcripts, each pair independently verified to support an identical, pre-specified fact (103 pairs confirmed by blinded human review); a hash-verified 2×2 replay crossed pair order with structured-vs-prose rendering of one target document, holding the rest of the transcript fixed ([Selvam & Ghosh, arXiv:2609.15164](https://arxiv.org/abs/2609.15164), submitted 14 Sep 2026). Result: structuring a source increases the target's citation credit by **+0.50 citations/answer** (95% CI [+0.20, +0.84], Holm-adjusted p=0.033), with no increase in total citations and no measurable loss for competing sources: structure *redistributes* credit among sources that already support the fact, it does not manufacture new citations from nothing. Practical implication: this is the first causal (not merely correlational) evidence for a lever already recommended across several `engine_playbooks.md` blocks (discrete steps, self-contained citable passages, named-entity density): do not rewrite those blocks on this alone since the underlying advice is unchanged, but the confidence behind "structure it, don't just say it" is now causal, not just observational. Absorbed 24 Sep 2026 from the same day's news-feed entry.

### RAG citations are often post-rationalized, not evidence-driven (Sep 2026)

A controlled reproduction of citation faithfulness in RAG pipelines, run against Wikipedia-grounded questions, finds that roughly **1 in 7 citations** is "unfaithful": the model writes the answer first and attaches a plausible-looking citation afterward, rather than the citation having driven the claim. Training with RLVR (reinforcement learning from verifiable rewards) does not reduce this rate; the RLVR-trained model in the study post-rationalizes at the same rate as the base model, slightly worse on one slice ([arXiv:2609.23053](https://arxiv.org/abs/2609.23053), submitted 19 Sep 2026). Practical implication: a citation appearing next to a brand's claim is not proof the model retrieved and checked that specific page before writing; it can be a citation bolted on after the fact to a claim the model already intended to make. This does not change what to optimize for (the citable-passage levers already in this file), but it is a caveat worth keeping when interpreting *why* a given citation appeared, and it strengthens the case (with `frameworks.md`'s existing "structured presentation" and "attribution accuracy" entries above) that citation presence and citation faithfulness are two different things to measure.

### Content patterns that get cited (cross-engine consensus)

From Aggarwal et al. plus vendor follow-ups (Profound, Ahrefs, Semrush, Qwairy):

1. **Strong organic ranking on the underlying index**: Bing for Copilot; Google for AIO/AI Mode and Gemini; Brave for Claude (Brave crawls only what `Googlebot` may crawl); OpenAI's own index for ChatGPT, where Bing and Google results most likely help discovery (see `como-os-motores-leem.md`). BrightEdge: **54%** of AIO citations come from URLs ranking in organic top-10 for the same query ([BrightEdge](https://www.brightedge.com/resources/weekly-ai-search-insights/rank-overlap-after-16-months-of-aio)).
2. **Original statistics**: replace qualitative claims with numbers. Largest single intervention in Aggarwal et al.
3. **Named-source quotations**: direct quotes attributed to recognized authorities.
4. **Dense entity coverage**: pages mentioning 15+ recognized entities are cited ~4.8× more often (Profound; vendor data, directional).
5. **Clear question-answer structure**: matching headings, atomic answer blocks of ~40-80 words. A retrieval-side study (GeoRAG, Zhang/Jia/Zhu, [arXiv:2606.29328](https://arxiv.org/abs/2606.29328), Jun 2026; single-author preprint, not peer-reviewed, absorbed 11 Sep 2026 before falling out of the 60-day news-feed window) found standard top-k retrieval covers one facet of a multi-hop query well but tends to miss the others: content that explicitly answers several of a topic's sub-questions on the same page, not just the primary one, is more likely to be retrieved for complex queries. Directional, not yet vendor-corroborated.
6. **Recent `dateModified`**: directionally helpful but **not** a primary lever (median cited age ~14 months).
7. **Declared author with credentials, recognised publishing entity.**
8. **Server-rendered HTML**: content must be in the initial HTML, not hydrated by JavaScript.

What does **not** predict citation strongly (vendor and academic studies):
- Domain Rating / Authority (Ahrefs).
- Reading-grade level (Ahrefs).
- Page-load speed (Ahrefs): though it predicts ranking, which predicts citation indirectly.
- Schema markup added retroactively to heavily-cited pages (Ahrefs May 2026).
- Keyword stuffing (Aggarwal: neutral-to-negative).

### Google starts paying publishers for content that "shapes" an AI answer, not for citations (Sep 2026, gap-recovery)

Google is running an invite-only **"AI Contribution" pilot**, administered through Search Console, that pays selected publishers when their content *materially shapes* a generative answer inside AI Overviews, AI Mode or the Gemini app: a monthly earnings figure appears in Search Console, and sites can opt out at any time ([Search Engine Land](https://searchengineland.com/google-tests-paying-publishers-for-using-its-content-in-ai-mode-ai-overviews-and-gemini-488382), [9to5Google](https://9to5google.com/2026/09/17/google-ai-contribution-pilot-tests-paying-websites-when-theyre-used-in-ai-results/), [Search Engine Journal](https://www.searchenginejournal.com/google-tests-paying-publishers-for-ai-answers-via-search-console/589414/), all 17 Sep 2026; first spotted as an unnamed pilot in Apr 2026, described by Google in Jun 2026, this is its clearest public description to date). The stated distinction matters: **citations and links in an AI answer do not, by themselves, qualify for payment**, only content Google judges to have meaningfully contributed to what the model wrote. Only a limited set of invited sites can join; reporting suggests small/mid publishers outside news have shown more interest than large ones. No PT-PT sites confirmed as participants, no payout figures disclosed. Gap-recovery: found 28 Sep 2026, 11 days after the event, never captured by a previous session of this routine (confirmed by grep before writing). **Practical implication.** This is a new axis Google is starting to measure, distinct from citation count or click-through: if it expands past the pilot, "does our content shape the answer, not just get linked" becomes a separate thing to optimise for and to ask a client's Google rep about. Too early and too narrow (invite-only) to change the audit workflow or scorecard today; revisit if the pilot opens beyond invitation or a PT/EU publisher confirms participation.

### Google documents how AI Overviews and AI Mode pick and show links (24 Nov 2026)

Source: [Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality), Search Central, last updated 24 Nov 2026, read directly on 25 Nov. First vendor-written description of the pipeline. (1) Selection starts from the classic ranked results: "the first step is to examine the ranked results returned to make sure they're relevant to the user's search query"; the model "may also run one or more related searches" (query fan-out) to cover parts of the question. (2) Eligibility gate: only pages that are indexed and eligible to be shown in Search with a snippet can be supporting links, so `nosnippet`, a restrictive `max-snippet` or `noindex` remove a page from the candidate set. (3) Display: inline link icons, grouped source cards and expandable carousels, chosen by weighing relevance and quality signals from Search ranking against layout and "a diverse set of helpful sources". (4) Automated evaluations check whether individual claims in a response are supported by the cited material. What it explains: why classic indexability and snippet eligibility remain the precondition for AIO/AI Mode citation, why a page can be cited for a subtopic without ranking for the head query (fan-out), and why source diversity can displace a second page from the same domain. Caveat: describes design, not weights; it does not say how much rank position matters versus passage fit. Companion page [gen-ai-controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) (same date) separates training from grounding and maps each control to what it affects (see §2, `Google-Extended`).

### Favorites: a user-level source preference that feeds AI Overviews and AI Mode (1 Dec 2026)

On 1 Dec 2026 Google merged Preferred Sources (Search) and Follows (Discover) into **Favorites**, and the preference now applies across Top Stories, AI Overviews and AI Mode in every language where those features exist ([Search Central documentation](https://developers.google.com/search/docs/appearance/favorites), [blog.google](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/), both read directly 2 Dec 2026). In AI features, a favorited site's content "is more likely to appear as a supporting link", with a "Favorite" badge, for that user only. Eligibility: domain or subdomain level (not subfolders), and the site must be included in Search generative AI features in Search Console. Google's numbers: Preferred Sources usage grew more than 7x in 2026 and users are 2x more likely to click through to those sites (vendor-reported, no methodology).

What it explains: source selection in Google's AI features now has a per-user layer on top of the ranked results and fan-out described above. Two people asking the same question can see different supporting links because one of them favorited a publisher, which is another reason a single tracker capture is a sample of one session, not "the" answer. It also gives brands a direct, documented lever that does not depend on ranking: a reader base that clicks "Add to favorites". Google's companion post the same day ([How to be heard within the AI search conversation](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation)) restates that AI Overviews and AI Mode are "built on our core Search ranking and quality systems, so the SEO guidance we've given over the years remains valid", says the average AI Mode query is three times the length of a traditional one and that one in five AI Mode searches globally use voice, images or documents, and names GEO, AEO and "AI SEO" without preferring a term.

### Unidades do DMA dentro das respostas de IA da Google, só no EEE (3 e 4 Dez 2026)

As unidades que a Google criou na Europa por causa do Digital Markets Act passaram a aparecer dentro das respostas de IA para utilizadores do Espaço Económico Europeu, Portugal incluído. O **aggregator feature** e o **supplier feature** (resultados de serviços de pesquisa vertical: agências de viagens, comparadores de produtos, metapesquisas, diretórios; e de fornecedores diretos) chegam ao AI Mode e ao AI Overviews; o **ecosystem carousel** (respostas com dados interativos: bolsa, tempo, desporto) chega ao AI Mode ([registo de atualizações da Search Central, 3 e 4 Dez 2026](https://developers.google.com/search/updates), leitura direta 4 Dez; [aggregator feature](https://developers.google.com/search/docs/appearance/aggregator-feature); [ecosystem carousel](https://developers.google.com/search/docs/appearance/ecosystem-carousel)). No EEE, o aggregator cobre hotéis, voos, comboios e autocarros de longo curso, produtos, negócios locais e atividades; a entrada faz-se por formulário (ou pelas regras de CSS, para produtos) e por feeds ou APIs. Condição para a versão de IA: o site tem de estar incluído nas funcionalidades de IA generativa no controlo do Search Console (Settings > Search generative AI), que é o valor por omissão.

O que explica: no EEE, uma parte dos resultados dentro de uma resposta de IA da Google não vem do ranking orgânico mas destas unidades reguladas, com elegibilidade própria. Para um cliente B2B SaaS raramente se aplica (não são verticais de software); para um cliente de viagens, alojamento, retalho ou negócio local em Portugal, é uma via de presença no AIO e no AI Mode que fica fora do conteúdo e do schema, e mais um motivo para nunca recomendar a exclusão das funcionalidades de IA generativa sem pesar o que se perde.


### O que separa a página citada da ignorada no ChatGPT (Ahrefs, 8 Dez 2026)

A Ahrefs comparou cerca de 3 mil páginas que o ChatGPT encontrou para cerca de 760 perguntas (GPT-6 Luna, Outubro e Novembro de 2026) e separou as que citou das que leu e deixou cair ([Ahrefs, 8 Dez 2026](https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/), leitura direta a 9 Dez 2026). Responder à pergunta separa: 54% das citadas respondem, contra 22% das ignoradas; das ignoradas, 61% tratam o tema sem responder e 17% nem são do tema. Numa lista de resultados, a melhor resposta é citada 71% das vezes, contra 48% da página média da mesma lista. A recência pesa (64% das citadas atualizadas nos últimos 12 meses, contra 50%), e os URLs citados são em média 458 dias mais recentes do que os resultados da Google para a mesma pergunta. O que NÃO separou: a resposta no topo da página (25% contra 27% das correspondências nos primeiros 10% do texto) e o schema (+2,2% de citações, sem significância estatística).

O que explica: depois de recuperar, o ChatGPT escolhe pela correspondência entre a pergunta e uma resposta explícita, não pela posição da resposta na página nem pela marcação. A instabilidade é a outra metade: 59% das citações desaparecem no dia seguinte e cerca de 75% das perdidas voltam em 20 dias, por isso uma captura isolada do Tracker é uma amostra e a leitura útil é a frequência ao longo de semanas. Páginas novas: só 0,87% foram citadas pelo ChatGPT, com mediana de 76 dias, contra 28 dias até ao top 100 da Google. Caveats: correlação, não causa (páginas recentes podem simplesmente cobrir melhor o tema); mercado e língua não indicados na maior parte das análises; a diferença do ano no título assenta em cerca de 1 em 6 páginas. Números em benchmarks.md §58.


### O AI Overviews passou a ligar o nome do produto ao site do fornecedor (Jun a Dez 2026)

Lily Ray (Algorythmic) comparou, com dados da DataForSEO, as mesmas 64 pesquisas de software B2B nos EUA ("best CRM for small business", "best payroll software") em Junho e em Dezembro de 2026, com AI Overview nos dois meses: 717 e 794 páginas ligadas, contadas uma vez por resposta ([Search Engine Journal, 16 Dez 2026](https://www.searchenginejournal.com/google-ai-overviews-linked-product-pages-ahead-of-lists-in-64-searches/601815/)). As listas "melhores de" em que a editora inclui o próprio produto caíram de 37% para 2% das páginas ligadas; as páginas de produto e homepages do fornecedor subiram de 12% para 45%, e passaram a receber mais links do que todas as listas juntas. Rajan Patel, vice-presidente de engenharia da Pesquisa Google, respondeu a Ray que houve "lots of changes over the course of the year to improve here" ([SE Roundtable, 16 Dez 2026](https://www.seroundtable.com/google-confirms-improving-quality-of-ai-overviews-42776.html)).

O que explica: segundo Ray, a maior parte da subida vem de o AIO ligar o nome de cada produto na resposta diretamente ao site de quem o vende, e no gráfico dela esse link conta como página de produto. O AIO continua a nomear produtos a partir das fontes que lê, mas o clique vai para o fornecedor e não para a lista que o recomendou: a lista auto-promocional perdeu o lugar de link, e a página de produto passa a ser a página de chegada. Caveats: 64 pesquisas, EUA e inglês, só software; contagem de uma consultora sem metodologia publicada em artigo; a Google confirmou mudanças em geral, não estes números. Números em benchmarks.md §61; playbook `google_aio` item 5.

---

## 6. The Princeton GEO paper

Aggarwal, Murahari, Rajpurohit, Kalyan, Narasimhan, Deshpande, **"GEO: Generative Engine Optimization"**: arXiv [2311.09735](https://arxiv.org/abs/2311.09735), KDD 2024 ([ACM](https://dl.acm.org/doi/10.1145/3637528.3671900)).

Introduces **GEO-bench** (10,000 queries across 8 domains) and tests 9 content-modification tactics against a Bing-Chat-emulating engine. Two metrics:

- **Position-Adjusted Word Count (PAWC).** How much of the generated answer is attributable to the source, weighted by an exponentially decaying function of position.
- **Subjective Impression.** LLM-judged composite of relevance, influence and uniqueness.

### The 9 methods, ranked

| Rank | Method | Effect on PAWC |
|---|---|---|
| 1 | **Statistics Addition**: replace qualitative claims with numbers | up to **+40.6%** |
| 2 | **Quotation Addition**: direct quotes from named sources | ~**+28%** |
| 3 | **Cite Sources**: inline citations | meaningful positive |
| 4 | **Fluency Optimization**: cleaner prose | meaningful positive |
| 5 | **Authoritative Tone**: assertive, confident | meaningful positive |
| 6 | Easy-to-Understand (simplified language) | smaller positive |
| 7 | Unique Words (lexical variety) | smaller positive |
| 8 | Technical Terms (domain jargon) | smaller positive |
| 9 | **Keyword Stuffing** | neutral-to-negative |

### Acknowledged limitations

- Single benchmark, English-only, snapshot of late-2023 generative engines (including Bing Chat which has since been superseded).
- No longitudinal stability claims.
- Sandbox SEO's 2024 replication argued the **absolute lifts likely no longer reproduce on 2025-2026 systems**, though the **relative ordering of techniques appears durable** ([Sandbox SEO](https://sandboxseo.com/generative-engine-optimization-experiment/)).

### What to say to clients

"Statistics, named-source quotations and inline citations are the most evidence-backed content interventions for AI search visibility. The Princeton headline numbers (~+40% PAWC) are from the original 2023 benchmark and should not be quoted as expected 2026 lifts: but the *direction* (numbers and named sources beat adjectives) is robust across all follow-up work."

### Official recognition by Google (Jun 2026)

On 5 June 2026, Google added a "Generative AI fundamentals" section to Search Central, with a guide titled "Optimizing your website for generative AI features on Google Search" ([digitalapplied.com](https://www.digitalapplied.com/blog/google-official-seo-docs-generative-ai-optimization-june-2026)). Official quote: *"optimizing for generative AI search is optimizing for the search experience, and thus still SEO."* Useful to close the "is GEO just a fad" objection in conservative B2B sales cycles: Google itself now frames it as an extension of SEO, not a separate discipline.

### Follow-up papers (2025-2026)

- **Chen, Wang et al.** "Generative Engine Optimization: How to Dominate AI Search", arXiv [2509.08919](https://arxiv.org/abs/2509.08919), Sept 2025. Large-scale controlled experiments across verticals, languages, paraphrases. **Finds a systematic bias toward earned media over brand-owned sources.**
- **"From Citation Selection to Citation Absorption"**: arXiv [2604.25707](https://arxiv.org/html/2604.25707v2). Distinguishes *being cited* from *being absorbed into the generated text*; high-influence pages contain dense, structured "evidence containers" reusable across multiple answer segments.
- **"Characterizing Web Search in The Age of Generative AI"**: arXiv [2510.11560](https://arxiv.org/html/2510.11560v1). Organic Google results stable (~10 links/query); generative rankings fluctuate significantly across model/index updates.
- **"News Source Citing Patterns in AI Search Systems"**: arXiv [2507.05301](https://arxiv.org/html/2507.05301v1). Comparative study across ChatGPT, Copilot, Perplexity, Google AI.
- **"GhostCite"**: arXiv [2602.06718](https://arxiv.org/abs/2602.06718). Quantifies citation hallucination rates across 13 SOTA LLMs.

Continue monitoring arXiv `cs.IR` and `cs.CL` - the field publishes actively.

---

## 7. Entity-based optimization

LLMs do not "read" pages the way Googlebot ranks them. Retrieval-augmented systems ground generation in entity-anchored knowledge: structured data, Wikidata items, knowledge-graph nodes, consistently corroborated mentions across the open web.

- **Wikidata / Wikipedia as corroboration layer.** Kalicube treats Wikidata as the primary third-party corroboration source within its "Understandability" phase. Knowledge Panels and Google's grounded answers can appear days after a Wikipedia article or weeks after a well-built Wikidata item ([Kalicube](https://kalicube.com/learning-spaces/faq-list/seo-glossary/knowledge-sources-in-entity-seo-what-you-need-to-know/)).
- **Topical authority outranks domain authority.** In Profound's analysis, topical authority correlates with AI citation at r≈0.41 vs r≈0.18 for domain authority ([Digital Bloom: Profound report](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/)). Vendor data, directional.
- **Brand search volume correlates with citation at r≈0.33** ([Profound](https://thedigitalbloom.com/learn/2025-ai-citation-llm-visibility-report/)). Effectively "digital PR for LLMs."
- **Branded anchor text** at r=0.527 and **branded search volume** at r=0.334 outperform domain rating as predictors of AIO presence in Ahrefs' analysis of ~75,000 brands ([Ahrefs](https://ahrefs.com/blog/llm-citations/)).

### Practitioner workflow

1. Claim the **Wikidata item** for the brand. Populate `instance of`, `country`, `headquarters`, `industry`, `founder`, `inception date`, `official website`, `LinkedIn ID`, `GitHub username`, `ORCID` for executives where applicable.
2. Resolve **Wikipedia eligibility** honestly. Most B2B SaaS brands do not meet Wikipedia notability; do not force it. Instead, ensure the brand is mentioned on existing Wikipedia articles where appropriate (industry overview pages, product-category articles) with citations to third-party sources.
3. Add `Organization.sameAs` linking to LinkedIn, GitHub, X, Crunchbase, Wikidata, Bloomberg / Pitchbook if listed.
4. Standardise NAP (name, address, phone) across the site and on every third-party profile (LinkedIn, Google Business, Crunchbase). Inconsistency confuses entity-resolution.
5. Author bylines with `Person` schema and `sameAs` to LinkedIn / ORCID / Google Scholar.

Brand-as-entity work is slow, low-glamour and largely uncoupled from short-term traffic. It is the durable substrate.

---

## 8. Multilingual / Portuguese GEO

Public evidence for PT-PT specifically is **thin**. What is known:

- **LLMs reason in English internally.** Multilingual models route through English-aligned representations even for non-English inputs ([arXiv 2502.15603](https://arxiv.org/pdf/2502.15603)). Entity recognition is stronger when the entity has English Wikidata/Wikipedia coverage.
- **Portuguese benchmarks are Brazilian-skewed.** Open Portuguese LLM Leaderboard's nine benchmarks are PT-BR ([arXiv 2603.12872](https://arxiv.org/pdf/2603.12872)). PT-PT dialectal performance is weaker on most models; expect citation quirks (PT-BR sources cited for PT-PT queries).
- **Factual quality varies by language.** "Facts Do Care About Your Language" ([arXiv 2506.03051](https://arxiv.org/pdf/2506.03051)) shows asymmetric answer quality across languages: lower-resource languages get more hallucinations and weaker grounding.

### Strategy for PT-PT B2B SaaS

1. Bilingual EN/PT-PT versions of canonical entity pages. EN is *not* optional: it is the substrate.
2. Wikidata item with both Portuguese variants and English labels (`pt`, `pt-pt`, `pt-br`, `en` labels).
3. Court PT-language coverage on high-authority sources (Observador, ECO, Público, Expresso, Dinheiro Vivo, Jornal de Negócios): corroboration breadth in-language is what moves the entity graph for PT-PT queries.
4. Use `hreflang` rigorously. `pt-PT`, `en-GB` (not `en-US` for EU clients), `x-default`. Audit for body-text language drift (PT page with EN headings is a common gap; Congruent had this).
5. Acknowledge to clients that this is a documented evidence gap, not a known-known.

---

## 9. Adversarial risks and brand safety in LLM outputs

### Indirect prompt injection

OWASP LLM01:2025 lists prompt injection as the #1 LLM vulnerability; indirect injection through ingested web content is the dominant variant for retrieval-augmented systems ([OWASP](https://genai.owasp.org/llmrisk/llm01-prompt-injection/); [Palo Alto Unit 42, Dec 2025](https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/)).

Defensive practice for content owners:
- Audit your pages for accidental adversarial patterns (lengthy "ignore previous instructions" copy in error states, hidden text in CSS).
- Do not let user-generated content propagate unsanitised into pages indexed by AI crawlers.
- Offensive use (planting injection on competitor pages, "SEO poisoning") is a legal and ethical line not to cross.

**WARP (Web Agent Retrieval Poisoning), Cornell Tech.** A single injected comment on a public UGC page is enough to make deep-research AI agents cite fabricated entities in **38-62%** of generated reports: no access to the underlying model, prompts, or search engine required (`benchmarks.md` §32). Extends the checklist above: UGC-heavy pages (reviews, comments, forums) are an attack surface for third-party deep-research agents reading the client's site, not only for a site's own chatbot.

### Hallucinated negative associations

Lidsky & Daves, **"Inevitable Errors: Defamation by Hallucination in AI Reasoning Models"** (Journal of Free Speech Law, 2025): [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5362314). The pending *LTL LED v. Google* case alleges an AI Overview falsely associated the plaintiff with a state-AG lawsuit.

**Germany, first concrete rulings (2026).** Unlike the still-pending US case above, Germany has produced atual decisions. The Munich Regional Court ruled (28 May 2026) that Google is directly liable for a false claim an AI Overview generated about two Munich-based publishers, treating the AI Overview as Google's own speech rather than a neutral aggregation of third-party results. Germany's media regulator (ZAK) followed on 14 Jul 2026, ruling that Google's AI Overviews and Perplexity's answers operate as publisher content: not neutral conduits: stripping them of the EU Digital Services Act's standard platform liability exemption; the first such media-law ruling worldwide ([Tech Times](https://www.techtimes.com/articles/320790/20260716/germany-strips-ai-search-its-eu-liability-shield-worlds-first-media-ruling.htm); [The Decoder](https://the-decoder.com/germany-puts-googles-ai-overviews-and-perplexity-under-media-law-in-first-of-its-kind-ruling/)). No equivalent ruling in Portugal/EU-wide yet: treat as an early signal for regulated-industry clients (fintech, health, legal), not as settled EU law.

Practical mitigation:
1. Monitor brand mentions in LLM outputs at regular intervals (monthly minimum; weekly for high-profile clients).
2. Submit corrections via vendor feedback channels (Google AI Overview "report" affordance; OpenAI feedback; Perplexity "report this source").
3. Maintain authoritative, easily-retrievable canonical statements (About page, Wikidata, press releases) the model can corroborate against.

### Hallucinated citations of the brand

The model may attribute a claim to the brand that the brand never made. Monitoring tooling (Profound, Otterly, AthenaHQ, Kalicube) is immature; treat as observation, not measurement.

### Emerging engine-side defenses against adversarial GEO (Sep 2026)

arXiv:2609.02964, "When Optimization Becomes Manipulation: Defending Generative Search against Malicious Generative Engine Optimization" (submitted 2 Set 2026; found via `WebSearch`, direct fetch blocked this session, title/abstract corroborated across the arXiv listing and a third-party paper-tracking site). Proposes "GEO Defender," reportedly cutting adversarial-GEO attack success rate from 50.32% to 6.20% while retaining 94.12% of legitimate evidence use. Single preprint, not peer-reviewed, no vendor confirmed to have deployed anything like it in production. **Use.** Early signal that engines and researchers are starting to build countermeasures specifically against manipulative GEO tactics (citation stuffing, injected evidence, gaming retrieval ranking), not just general prompt injection (§ above): reinforces the existing "white-hat, content-structure-first" pitch in this section, since a defense mechanism targeting manipulation tactics has no reason to touch legitimate content-structure work. Awareness for now, not a methodology trigger: no vendor has confirmed shipping this, and the paper itself does not name a mechanism that changes what destaque.ai audits.

**Second, distinct preprint (added 13 Set 2026):** arXiv:2609.02316, "Counter-GEO-Bench: Evaluating Defenses Against Information-Distorting Generative Engine Optimization" (submitted 2 Set 2026, same week as GEO Defender above; found via `WebSearch`, direct fetch blocked). A benchmark/evaluation paper, not a new defense method: tests three off-the-shelf defenses against GEO-manipulation attacks and finds they reduce attack success by at most 5.7% (relative) i.e. current defenses are weak. **Use.** Read together with GEO Defender above, the two papers point the same direction: academic interest in GEO-manipulation defense is real and current defenses are still immature. Reinforces the same posture (white-hat GEO has no exposure to whatever defense eventually ships) without changing it. Awareness, not a methodology trigger.

### Google spam policies apply to AI Overviews / AI Mode (Jun 2026)

Google confirmed its existing spam policies (link schemes, cloaking, scaled content abuse, etc.) apply to AI Overviews and AI Mode surfaces, not just classic organic results, with an explicit warning against manipulating citations or paying for placement in AI-generated answers ([Search Engine Land](https://searchengineland.com/google-search-console-ai-performance-reports-and-controls-to-block-your-content-in-ai-responses-479298), 3 Jun 2026). No enforcement case publicly documented yet: treat as a policy statement, not evidence of active penalization mechanics for AI surfaces specifically.

**What to say to clients:** "citation hacking" or link-scheme tactics adapted for AI search carry the same penalty risk as classic organic spam: a reason to stay on white-hat, content-structure-first GEO tactics rather than manipulation shortcuts.

---

## 10. Maintenance

This file is updated on substantive change to the field, not on a schedule. The `daily-agent/news-feed.md` carries the running record of changes: consult both when answering "what's new?" questions. When the news-feed accumulates a material shift (e.g. a new crawler family from a major vendor, a Google announcement on AIO mechanics, a peer-reviewed paper that overturns Aggarwal), this file is updated in a single commit with the source citation.

Maintained for: destaque.ai. Last refresh: 8 Nov 2026 (§2 and §5: corrected which agents decide inclusion in answers with search, the index crawlers and not the user-triggered fetchers; ChatGPT's text comes from OpenAI's own index, not the Bing index; the "Web IQ powers ChatGPT" claim withdrawn for lack of a primary source; Brave section added; evidence in the new `como-os-motores-leem.md`). Previous: 28 Sep 2026 (§5: added Google's "AI Contribution" pilot, gap-recovery from the 17 Sep 2026 news cycle, never captured by a previous session; pays publishers when content shapes an AI Overviews/AI Mode/Gemini answer, distinct from citation/click, invite-only pilot). Previous: 16 Sep 2026 (§2: added TechnologyChecker.io's Sep 2026 crawl-to-refer ratio update, single secondary source via `WebSearch`, directional not confirmed). Previous: 15 Sep 2026 (§2: effective-date confirmation added, cutover happened as scheduled today, no measured impact found yet, clarified as distinct from an older separate "Block AI bots" Cloudflare default some secondary sources conflate with it). Previous: 14 Sep 2026 (§2: Cloudflare default-block section rewritten, upgraded from watch to confirmed-by-cross-corroboration on volume/quality of independent sources; methodology trigger applied, see `methodology-changelog.md`). Previous: 13 Sep 2026 (§2: Cloudflare default-block watch unchanged, still not primary-source-verified, 2 days to the 15 Sep 2026 effective date; §9: added arXiv:2609.02316 "Counter-GEO-Bench" as a second, distinct GEO-defense preprint alongside the already-absorbed "GEO Defender", awareness not a methodology trigger). Previous: 12 Sep 2026 (§2: Cloudflare default-block watch upgraded from single-source to 5+ independent secondary outlets corroborating, still not primary-source-verified; actionable check-date 15 Sep 2026 flagged; §9: added arXiv:2609.02964 "GEO Defender" preprint as awareness, not a methodology trigger). Previous: 11 Sep 2026 (§2: flagged, unconfirmed watch on Cloudflare default-blocking AI crawlers on ad-supported pages from 15 Sep 2026; §5: deeper read of the 4 Sep Peec.ai "Labrador" post, same source, more mechanism detail, still WebSearch-summary only). Previous: 11 Aug 2026.
