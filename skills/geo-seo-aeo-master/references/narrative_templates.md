# Narrative templates: editorial structure for Tracker outputs

Reference for `geo-seo-aeo-master`. Used by the Tracker (`askWithSkill('generate_narrative', {…})`) to produce the prose blocks the client actually reads: weekly "Top 3 changes", weekly "Next actions", monthly digest, and quarterly review. Used by the Deck Builder for proposal copy that summarises baseline findings.

These are not boilerplate. They are *structural skeletons*: the data fills them. The editorial voice is enforced via the principles in `SKILL.md` §115 (Economist register, no hype). The templates here are about *what to say in what order*, not phrasing.

Last refresh: 10 Dec 2026 (§ 6 rule 5: the four client languages, with Spain Spanish and tú for `es-ES`). Before: 23 Sep 2026 (§ 2c brand perception added).

---

## 1. Weekly "Top 3 changes" (Tracker dashboard banner + email)

**When**: every Monday after the weekly audit completes.
**Length**: 3 items, 2-3 sentences each. Max ~120 words total.
**Anchor input**: the alert list filtered to `critical` and `notable` severities (`alert_thresholds.md`), ranked by severity then by absolute impact.

### Structure per item

```
[Direction marker] [Metric] [Magnitude]: [Where it happened]
[Implication or context]. [Source / drill-down pointer].
```

- **Direction marker** is a single word/phrase: *Subida*, *Descida*, *Entrada*, *Saída*, *Nova*. No emoji.
- **Metric** is named in canonical form (`citation rate`, `share of voice`, `posição média`).
- **Magnitude** uses both pp and % where useful, with the previous and current value.
- **Where it happened**: engine + category + intent_stage if relevant, otherwise just engine.
- **Implication or context**: one sentence anchoring the change to a candidate root cause from `gap_action_mapping.md`. No speculation beyond what the data supports.
- **Source pointer**: a deep-link to the prompt or engine drill-down. Plain text, not "click here".

### Worked example

> **Descida**: share of voice de 29% para 24% (Δ −5 pp) na categoria *direct_comparison*, motor Perplexity.
> Coincide com a entrada de **3HASH** no top-3 desta categoria (primeira vez em 8 semanas). Detalhe em `/competitors`.
>
> **Subida**: citation rate global de 22% para 28% (Δ +6 pp, +27% rel), liderada por motor ChatGPT.
> Atribuível à indexação do estudo PT-PT publicado em 14/05. Detalhe em `/engines/chatgpt`.
>
> **Entrada**: nova marca *Acme.pt* aparece em 4 prompts de *local_recommendation* (não tinha aparecido nas 4 semanas anteriores).
> Aguarda classificação peer / adjacente. Detalhe em `/competitors`.

### Anti-patterns specific to this block

- Speculating about *causes* the data cannot support ("provavelmente porque o concorrente publicou X").
- Generic encouragement ("continue o bom trabalho"). Not the voice.
- Recommending action *inside* this block: actions live in the next block.
- Showing 3 items when fewer than 3 changes are notable. If only 2 critical changes happened, the third item must be marked `informational` or omitted with the note "Sem terceira mudança notável esta semana." Padding erodes trust.

## 2. Weekly "Próximas ações" (next 1-2 weeks)

**When**: same email / banner as Top 3 changes.
**Length**: 3 actions max, 1-2 sentences each.
**Anchor input**: `gap_action_mapping.md` filtered to gaps active *this week*, ordered by (horizon = H1) > (severity tied to a critical alert) > (effort, smaller first), and capped at 3 to avoid overwhelming the client.

### Structure per action

```
[Action verb + object]: [Owner] · [Effort] · [Horizon]
[One sentence on why this is the action now]. [Evidence reference].
```

- **Action verb + object**: imperative, concrete. *"Adicionar `llms.txt`"*, *"Publicar comparação destaque.ai vs 3HASH"*. Not *"considerar"*, not *"avaliar a possibilidade de"*.
- **Owner**: *destaque.ai* / *equipa do cliente* / *parceiro terceiro*.
- **Effort**: XS / S / M / L per `gap_action_mapping.md` §6.
- **Horizon**: H1 / H2 / H3 / H4.
- **Why now**: a single sentence linking the action to a specific gap the Tracker is showing. No theory unconnected to this week's data.
- **Evidence**: `gap_action_mapping.md §X` or the metric drill-down URL.

### Worked example

> **Adicionar `llms.txt` e `llms-full.txt`**: equipa do cliente · S · H1
> Coberto em `gap_action_mapping.md §1`. Robots.txt já permite ClaudeBot e GPTBot; falta o ficheiro de índice. Não promete subida de citação: frame de docs hygiene.
>
> **Publicar página comparativa destaque.ai vs 3HASH**: destaque.ai · M · H2
> A descida em *direct_comparison* desta semana é o gatilho direto. Ver `gap_action_mapping.md §2`.
>
> **Criar QID no Wikidata**: destaque.ai · S · H1
> Pré-requisito para Knowledge Panel a médio prazo; não tem ainda. Ver `gap_action_mapping.md §3`.

### Anti-patterns

- Listing 8 actions. The cap of 3 is intentional: clients act on what's prioritised, not on what's catalogued.
- Repeating actions from the previous week without explicit acknowledgement ("ainda pendente da semana anterior").
- Generic actions detached from this week's specific data ("publicar mais conteúdo").

## 2b. Weekly bet (`weekly_bet`): required

One forward-looking suggestion per weekly narrative, born from the
accumulated patterns (`market_models.md`): the unclaimed opening and the
move that captures it. Contract:

- Stored as `summary.narrative.weekly_bet` - a string, 1-3 sentences,
  in the client's language. The email digest and Slack deliver it
  automatically.
- Structure inside the prose: the opening (what the pattern shows, with
  its data slice), then the move ("vale a pena X esta semana").
- Always directional: "o padrão sugere", never a certainty: and never
  a repeat of a next_action already listed: the bet is the unsolicited
  one, the thing the client did not ask about.
- A weekly narrative without a `weekly_bet` is incomplete.
- Since 16 Oct 2026 the bet also carries `summary.narrative.weekly_bet_title`:
  the move itself, imperative, one short sentence (up to ~90 characters),
  shown above the reasoning on the Tracker Overview. `weekly_bet` stays the
  reasoning. Without a title the card shows the whole bet untitled.

### Worked example

> Três respostas de motores diferentes citaram esta semana o
> diretorio-b2b.pt, que há um mês não aparecia: e nenhum concorrente
> tem lá presença. O padrão sugere uma fonte a ganhar peso na categoria:
> vale a pena garantir a entrada este mês, antes que deixe de estar
> livre.

## 2b'. Headline and reading fields (Overview v15, 16 Oct 2026)

The Tracker Overview shows the weekly reading as a briefing card: a headline,
the bet, and each finding on one line with a severity dot and its number as a
fraction with a bar, the rest opening on demand. The narrative carries:

- `headline` (root): the week in one sentence, what moved and why, with a
  number, no adjectives, up to ~140 characters.
- Per `reading` block, besides `titulo`, `numero`, `texto` and `accao`:
  `resumo` (the finding in one line, the fact not the conclusion, up to ~120
  characters), `gravidade` (`alerta` = work to do, nothing lost yet; `perda` =
  the brand lost something measured week on week, or is described wrongly;
  `contexto` = observation, no action), `grupo` (`acao` or `contexto`) and
  `fonte` (the one domain that explains the finding, omitted when there is
  none).
- Write `numero` as a fraction whenever possible ("19 de 57", "0 em 324").
- **One denominator for the week.** When the fraction is over the whole
  week, the denominator is the measured base: answers to non-branded
  questions, first turn only, and **without the sentinel rows** (text that
  starts with `[sem `, such as `[sem AI Overview]`: the surface showed no
  answer, so there is nothing to count). It is the same base the report
  cover uses. On 15 Nov 2026 the Lusíadas reading wrote «144 de 390» while
  the cover said «144 de 387»: the three extra rows were `[sem AI
  Overview]`. Two denominators for the same week are a mistake the client
  catches.
- **Same fact, same number, everywhere in the week** (5 Dec 2026). A
  reading told a client that complaint sites were a source in "10 of 72"
  brand answers while the plan said "15 of 72" for one of those sites
  alone, and that a source appeared in 144 answers while the sources
  section said 169 (one base excluded brand questions, the other did not).
  Count a fact once, with one definition (cited or used as a source, which
  surfaces, which base), and reuse that number. When a block has to use
  another base, the sentence names it ("in all 359 answers, brand
  questions included").
- **A technical recommendation is checked against the site scan first.**
  Before telling the client to open robots.txt to a crawler, to add a
  schema type or to fix a page, read what the scan in the context says
  about it. The same reading recommended "make sure the site is open to
  ClaudeBot, Meta-ExternalAgent and PerplexityBot" while the scan said no
  major AI crawler was blocked; a technical team reads that as not having
  looked. If the scan says it is fine, the recommendation does not exist;
  if the scan did not measure it, say so instead of recommending it.
- **A claim only the engines make is never written as a fact.** "The 2026
  DECO results in which the brand leads" was written as fact in one block
  while another said those numbers were only quoted by the engines and not
  confirmed at the source. Until the source itself is read, the sentence
  says who claims it ("4 of 12 answers say the brand leads satisfaction;
  not confirmed at DECO"), in every block that mentions it.

The exact contract, with what the card does when a field is missing, is in
the Tracker routine spec (`routines/tracker-brain.md`, section on
`narrative.reading`). "Perda" is never inferred by the product: it appears
only when written.

## 2c. Brand perception (`brand_perception`): required

What the engines understand the brand to BE, read across this week's
answers. Added 23 Sep 2026 at the founder's request: the Tracker measured
how *often* a brand appears, what *share* of mentions is its own, whether
it is *chosen*, and in what *tone*. Four numbers about quantity and mood,
and none about content. Nothing in the product said what the AI thinks the
brand actually is.

**When**: every weekly narrative, alongside the reading.
**Length**: 2-3 sentences of synthesis, 2 to 5 traits, 0 to 4 silences.
**Anchor input**: the measurable answers of the week. Not the brand's own
site, not the sector, not prior knowledge.

### Structure

```
sintese   2-3 sentences: if a buyer asks about you, who do they say you are
tracos[]  { afirma, respostas, motores[], citacao }
silencios[] what the brand claims to be and no answer reflects
```

### The rule that makes the block worth reading

**A trait without a count is dropped, silently, at write time.** It is what
separates this from a pleasant paragraph. With the count, the client reads
"in 14 of 54 answers" and can go read the fourteen; without it, they have
to take the writer's word.

- `respostas` counts ANSWERS, not mentions. One answer saying the same
  thing three times counts once. Same convention as every other metric.
- `motores` lists the engines that actually say it, never "all seven". A
  trait attributed to an engine that never said it is an unsupported claim
  about that engine.
- `citacao` is verbatim from one of the counted answers, or `null`. Never
  paraphrase, never stitch two sentences together.

### What is a trait, and what is not

**Is**: what the AI asserts the brand IS or DOES, repeated. *"Portuguese
GEO agency"*, *"works mostly with B2B SaaS"*, *"reference in robotic
surgery"*, *"seen as expensive"*.

**Is not**: volume (that is citation rate), comparison against competitors
(share of voice, head to head), or tone by itself (sentiment is measured;
the trait is the CONTENT of what is said).

### Silences: the actionable half

What the brand declares itself to be and no answer reflects. Comes from
comparing the client's own claims (site scan, brand facts, catalogue)
against the answers. *"Holds certification X and no answer mentions it"*,
*"positions itself as the fastest and the AI describes it as the
cheapest"*.

An empty list is a valid state. Filling silences with things the brand
never claimed is inventing a problem.

### Worked example

> **Síntese**: Os motores tratam a destaque.ai como uma consultora
> portuguesa pequena, especializada em visibilidade em IA, quase sempre
> nomeada ao lado de agências de SEO clássico e não ao lado de produtos de
> medição. A descrição é consistente entre motores e pouco detalhada: dizem
> o que ela faz, não como.
>
> **Traços**
> - Agência portuguesa de GEO/AEO: em 31 de 54 respostas · Dito por
>   chatgpt, claude, gemini · *"a destaque.ai é das poucas agências a
>   trabalhar GEO em Portugal"*
> - Trabalha sobretudo B2B: em 12 de 54 respostas · Dito por chatgpt, grok
>
> **Silêncios**
> - O Periscopy, que é o produto, não aparece em nenhuma resposta sobre
>   ferramentas de medição.

### Anti-patterns

- Advising. What to do is `next_actions`; a trait ending in "should
  publish" is doing the other block's job.
- Defending the brand. If the AI describes it badly, the trait says so
  with the count: the client pays to know.
- Traits invented from the brand's site rather than read in the answers.
- Rounding a count, or writing "several answers" instead of a number.

## 3. Monthly digest

**When**: first Monday of each month.
**Length**: ~600 words, ~3-4 sections.
**Audience**: the client's executive sponsor (CIO, Head of Marketing, founder): *not* the operational owner of each action.

### Structure

```
## Resumo do mês de {{month_name}}

[3-sentence executive summary: where the brand stands relative to where it was 4 weeks ago.]

## Onde estamos

[2 paragraphs. Aggregate metrics (CR, SoV, position) with values for week 1 and week 4.
Comparison to baseline if there is one (e.g. proposta inicial). Engine breakdown one line each.]

## O que mudou

[2-3 paragraphs. The 3-5 most material changes during the month: pull from weekly Top 3 archives.
Don't repeat the weekly format; synthesise into narrative. Each material change ties to a Dimension.]

## Ações concluídas neste mês

[Bulleted list. Items the client team or destaque.ai marked completed in the audit history.
Empty list is acceptable: say "Nenhuma ação H1 concluída este mês" and flag for the next call.]

## Próximas 4 semanas

[3-4 actions, horizon mix. This is a recapping of weekly Próximas ações, but consolidated
to the executive level: no "this Tuesday", more "in the next 4 weeks".]

## Anexo metodológico

[Two sentences. "Auditoria semanal com 30 prompts × 7 motores LLM (X total chamadas).
Métricas calculadas conforme `metrics.md` da skill oficial. Dados crus disponíveis em /history."]
```

### Voice for this block

The executive sponsor is reading on a phone between meetings. Cut every adjective that earns no information. *"Subida significativa"* → *"+6 pp"*. *"Tendência preocupante"* → *"em descida há 4 semanas"*. The data carries the meaning.

## 4. Quarterly review

**When**: every 13 weeks, replaces the monthly digest of that week.
**Length**: ~1500 words, structured as a mini-audit retrospective.
**Audience**: executive sponsor + the operational owner together.

### Structure

```
## Q{{n}}: {{period_label}}

### 1. Movimento agregado
[Citation rate, SoV, position trajectory over 13 weeks. Three charts (CR / SoV / position).
One paragraph framing the quarter: was it growth, defence, plateau, recovery?]

### 2. Concorrentes
[Who moved up, who moved down. Use the peer set from `competitor_filtering.md`, not the
adjacent buckets. Two paragraphs.]

### 3. Por dimensão SINAL
[8 mini-sections, 1-2 sentences each. What happened in each of the 8 dimensions, or
"nada material" with what that means. The 8-dimension scan is the structural rigour
that distinguishes a quarterly from a monthly.]

### 4. Ações concluídas e em curso
[Inventory. Acknowledge what shipped, what slipped, what blocked.]

### 5. Hipóteses para o próximo trimestre
[2-3 hypotheses, framed as testable. "Se publicarmos a página comparativa em H1, esperamos
movimento em direct_comparison até semana 6 do trimestre." Hypotheses, not promises.]

### 6. Anexo
[Methodology note (same as monthly). Plus a single paragraph on any methodology change
in the quarter: e.g. "Em semana 7 mudou o modelo default do motor Google de
gemini-3.5-flash para gemini-3.5-flash-2 conforme `models.md`. Comparações
intra-trimestre marcadas em /history."]
```

### Voice for this block

This is the only template that allows *strategic framing*. The weekly and monthly are descriptive; the quarterly synthesises. But synthesis still anchors to evidence: no "we believe", instead "the data shows X, which is consistent with Y, suggesting Z to test next".

## 5. Proposal copy (Deck Builder)

**When**: triggered when a proposal is drafted; not weekly.
**Length**: varies by slide; structural skeleton below.
**Audience**: prospect / decision-maker who has not yet engaged destaque.ai.

### Diagnostic findings block

```
## Estado atual em {{audit_date}}

Citation rate global: {{cr_value}} ({{cr_band}}).
Share of voice contra peer set: {{sov_value}} (posição {{rank}}/{{peer_count_plus_one}}).
Sentiment dominante: {{sentiment_label}}.

Maior fragilidade observada: {{weakest_dimension}}.
Maior força observada: {{strongest_dimension}}.

[2-3 sentences contextualising: link to one observation from gap_action_mapping.md.]
```

### Action plan block

Same structure as the audit workflow `SKILL.md` §8 four-horizon plan. Each horizon is a section with 3-5 actions pulled from `gap_action_mapping.md`. Each action keeps its (verb + object, owner, effort) shape.

### Closing block

```
[1 paragraph honest commercial posture per SKILL.md §9.
If the site does not need intervention, say so. Do not invent urgency.]
```

## 6. Cross-template editorial rules

These apply to every block above:

1. **No emoji.** None. Severity tags carry urgency.
2. **No marketing adjectives.** *Excellent*, *revolutionary*, *game-changer*, *next-level*, *unlock*, *leverage*, *the future is here*. Banned.
3. **Numbers with units and dates.** *"TTFB 173-225 ms (mediana de 5 corridas, Maio 2026)"* not *"rápido"*.
4. **Citations for any non-trivial claim.** Inline link or footnote.
5. **The client's language for client-facing prose** (`locale`: `pt-PT`, `en`, `fr-FR` or `es-ES`); EN preserved for technical identifiers, tool names, paper titles. Each language is written in that language, never converted word for word from the Portuguese (`references/glossario.md`). `pt-PT`: "você", Acordo de 1990. `en`: British spelling. `fr-FR`: France French, "vous", a non-breaking space before `: ; ? ! %` and inside « ». `es-ES`: **Spain Spanish, never Latin American; address the reader as tú** in the imperative of that form ("Publica", "Revisa", "Mantén"), never usted, and vosotros for the plural; Spain vocabulary (ordenador, móvil, coste, informe, enlace), opening `¿` and `¡`, every accent, "solo" without an accent, a space before the percent sign (`24 %`), a decimal comma, thousands with a dot and four digits without a separator (`1894`), interface names in « » with no inner space (`«Plan»`), and the method terms of the glossary (tasa de citación, cuota de voz, competidor, búsqueda web). Engine quotes stay as the engine wrote them.
6. **Honest about uncertainty.** *"Vendor data, treat as directional"*, *"PT-PT-specific evidence is thin"*.
7. **No invented statistics.** If a number doesn't have a source in `benchmarks.md`, omit it.
8. **No speculation about competitor strategy.** Describe their movements; do not narrate their intent.
9. **Action plans always include the horizon and effort.** Even in the proposal block.
10. **Each block has a deliberate length.** Going long signals padding, not depth.

## 7. Variables available to the generator

The orchestrator passes a context object to `askWithSkill('generate_narrative', {…})` with:

```yaml
client: { name, domain, setor, country, language, peer_set }
period: { type: weekly|monthly|quarterly|proposal, week_start, week_end }
metrics:
  current:  { cr, sov, position, sentiment_mix, by_engine, by_category }
  previous: { cr, sov, position, ... }
  baseline: { cr, sov, position, ... }   # week 1 of engagement, if applicable
alerts: [ ... ]            # from generate_alerts
top_movers:
  brands_up: [ ... ]
  brands_down: [ ... ]
  prompts_drifted: [ ... ]
recent_actions:
  completed_this_period: [ ... ]
  in_flight: [ ... ]
candidate_actions: [ ... ] # filtered from gap_action_mapping.md by current state
```

The template skeleton above is filled deterministically where data is structured (numbers, engines, IDs) and stylistically by Claude where prose is required (the *implication* and *why now* sentences). The orchestrator's job is to keep the structure rigid and let only the connective prose vary.

## 8. Maintenance

These templates evolve with feedback from real client work. The first two months of destaque.ai self-audit will be the calibration period; templates may tighten after.

Last refresh: 10 Dec 2026 (§ 6 rule 5: the four client languages, with Spain Spanish and tú for `es-ES`). Before: 23 Sep 2026 (§ 2c brand perception added).
