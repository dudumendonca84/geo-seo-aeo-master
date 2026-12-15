# Cross-repo interface contracts

> **Quem deve ler isto:** qualquer Claude Code session que esteja a trabalhar em `geo-seo-aeo-master` (esta repo) OU `destaque-ai-deck-builder` (consumidor downstream) OU futuros consumidores.
>
> **Primeira ação em qualquer sessão**: ler este ficheiro antes de fazer qualquer alteração que possa afetar contratos.
>
> **Last interface review:** 09 Sep 2026 (pente fino: contratos 9 a 12 acrescentados, listas de motores alinhadas, `tracker_weekly` na tabela de tiers).

---

## Arquitetura

```
┌──────────────────────────────────────┐
│  geo-seo-aeo-master (this repo)      │  ← skill oficial destaque.ai
│  - SKILL.md (método SINAL)           │
│  - references/ (knowledge)           │
│  - daily-agent/ (auto-updates)       │
│  - destaque-ai-self/ (self-audit)    │
└────────────┬─────────────────────────┘
             │
             │ raw GitHub URL fetch
             ▼
┌──────────────────────────────────────┐
│  destaque-ai-deck-builder            │  ← gerador de audits para clientes
│  - src/lib/llm/prompts/              │
│    generate-audit-prompts.ts         │  ← consome prompts.md + models.md
│  - audit engine                      │
└──────────────────────────────────────┘

Future consumers:
- Claude Desktop (skill upload, manual sync)
- Claude.ai (skill upload via UI)
- MCP servers (raw fetch on demand)
```

---

## Contratos expostos por `geo-seo-aeo-master`

Todos os contratos são ficheiros markdown servidos via `raw.githubusercontent.com`. Branch `main` é a única fonte de verdade pública.

### Contrato 1: prompts (audit prompt generation)

**Path no repo:** `skills/geo-seo-aeo-master/references/prompts.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/prompts.md
```

**Estrutura consumida:**
- **§ 1 Princípios**: meta-rules para escrever prompts (persona, contexto, intent, etc.)
- **§ 2 Categorias**: 5 categorias consumidas pelo Deck Builder e pelo Tracker: `generic_category`, `direct_comparison`, `local_recommendation`, `feature_specific`, `price_comparison`. A 6.ª, `transactional` (§2.6, 18 Ago 2026), está na skill e **ainda não tem consumidor**: o `CATEGORY_LITERALS` do Tracker tem 5, e a coluna `prompts.category` da base também. Entra nos dois quando um cliente B2C a precisar.
- **§ 3 Distribuição por tier**: tabela markdown com distribuição de prompts por audit tier (free: 5, diagnostic: 30)

**Estrutura interna (não para Deck Builder):**
- § 4 Catálogo destaque.ai: prompts específicos do segmento (usado só pelo self-audit da skill, não exportado)
- § 5-7: operacionais

**Parsing contract para Deck Builder:**
1. Fetch a URL acima
2. `loadPromptDirectives` (`src/lib/skill/prompts.ts`): slice de `## 1. Princípios` até (exclusive) `## 4. Catálogo destaque.ai`; prepend ao SYSTEM do gerador
3. `loadPromptConfig` (mesmo ficheiro): parse da tabela `## 3.` para a distribuição por tier. As colunas a seguir a "Total" mapeiam, **por ordem posicional**, para `PROMPT_CATEGORIES` (a constante TS dona do SET). `premium` espelha `diagnostic` se ausente. `generate-audit-prompts.ts` segue esta distribuição (já não a constante hardcoded)
4. Se fetch ≠ 200, slice vazio, ou a tabela §3 faltar/`free`/`diagnostic` inválidos → fallback hardcoded (`FALLBACK_PROMPTS_MD` / `TIER_DISTRIBUTION`)

**Mudar a ORDEM das colunas da tabela §3** (ou a ordem de `PROMPT_CATEGORIES`) parte o zip posicional: coordenar. Mudar só os **números** é seguro e propaga em ≤1h.

**Língua e mercado (Ago 2026).** O consumidor passa dois campos com o pedido:

| Campo | Origem no Tracker | Efeito |
|---|---|---|
| `locale` | `clients.locale` (`pt-PT` \| `en`) | Língua do catálogo gerado e de tudo o que o cliente lê. |
| `market` | `clients.market` (ISO do país) | Referência geográfica dentro dos prompts e localização das superfícies. |

São campos distintos de propósito: uma marca inglesa pode competir no mercado
português. Gerar prompts na língua errada não é um defeito cosmético, mede outra
coisa e produz uma taxa de citação incomparável.


### Contrato 2: models (API ID lookup)

**Path no repo:** `skills/geo-seo-aeo-master/references/models.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/models.md
```

**Estrutura consumida:**

Bloco `## Deck Builder API mappings` no fim do ficheiro. Tabela com header:

```
| Deck engine | Vendor | production | cost_optimized |
```

Engines atualmente listados: `chatgpt`, `claude`, `gemini`, `perplexity`, `copilot`, `mistral`, `grok`, `deepseek`, `llama` (era `meta` até 4 Ago 2026; é o modelo, não o assistente).

**Parsing contract para Deck Builder:**
1. Fetch a URL acima
2. Localizar a secção `## Deck Builder API mappings`
3. Parse da tabela com o header exato acima
4. Strip dos backticks nas cells (cada cell contém `id-do-modelo` em backticks)
5. Map por audit tier:
   - `free` → coluna `cost_optimized`
   - `diagnostic` → coluna `production`
   - `premium` (futuro) → coluna `production`
   - `tracker_weekly` (Tracker) → **`## Tracker buyer defaults`** (Contrato 9) quando a secção tem o motor; senão coluna `production`
6. Se fetch ≠ 200 OU parse falhar → usar fallback hardcoded em código

---

### Contrato 3: benchmarks (core stats do deck público)

**Path no repo:** `skills/geo-seo-aeo-master/references/benchmarks.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/benchmarks.md
```

**Estrutura consumida:**

Bloco `## Deck Builder core stats` no fim do ficheiro. Tabela com header:

```
| key | value | caption | source | url | date |
```

Keys consumidas hoje pelo Deck Builder:
- `b2b_ai_answer`, `aio_click_share`, `cited_brand_clicks` → os 3 headline do Slide 03 (as 3 primeiras linhas, por ordem)
- `aio_top10_share` → Slide 05 (SEO vs GEO), lookup por `key`
- `b2b_ai_answer` → Slide 10b (custo da invisibilidade), lookup por `key`

**Parsing contract para Deck Builder** (`src/lib/skill/benchmarks.ts` → `loadCoreBenchmarks` / `findBenchmark`):
1. Fetch a URL acima
2. Localizar a secção `## Deck Builder core stats`
3. Parse da tabela com o header exato acima; strip de backticks nas cells
4. Slide 03 usa as 3 primeiras linhas; outros slides procuram por `key` via `findBenchmark`
5. Se a tabela tiver < 3 linhas válidas OU fetch ≠ 200 → fallback hardcoded em código
6. `caption` é client-facing → PT-PT. Toda a linha tem `source` + `url` (princípio SINAL: nenhuma estatística sem fonte)

**Adicionar uma linha** é seguro. **Mudar o header** parte o parser: coordenar. **Remover uma `key` consumida** esconde o número no slide respectivo (graceful, não crasha).

---

### Contrato 4: method (glossário + 8 dimensões do deck público)

**Path no repo:** `SKILL.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/SKILL.md
```

**Estrutura consumida:**

Secção `## Deck Builder method` no fim do ficheiro. Contém:
- uma linha `SINAL: <expansão>`;
- a tabela **glossário** com header `| sigla | nome | definicao |`;
- a tabela **8 dimensões** com header `| n | dimensao | foco |`;
- a tabela **SEO vs GEO** com header `| seo | geo |`.

É o resumo client-facing (PT-PT) da lista oficial em `## Methodology: SINAL` (§ "Scope of the methodology: holistic, not just technical"). Fonte única: o deck **não** reescreve o método.

**Parsing contract para Deck Builder** (`src/lib/skill/method.ts` → `loadMethod`):
1. Fetch a URL acima; localizar `## Deck Builder method`; cortar até ao próximo `## `
2. `SINAL:` via regex de linha; as três tabelas classificadas pelo header (`sigla` → glossário, `dimensao` → dimensões, `| seo | geo |` → contraste SEO vs GEO); strip de backticks
3. Slide 06 usa o glossário; Slide 07 usa as 8 dimensões + a expansão SINAL; Slide 05 usa a tabela SEO vs GEO
4. Se < 3 linhas de glossário OU < 8 dimensões OU fetch ≠ 200 → fallback hardcoded inteiro. A tabela SEO vs GEO tem fallback parcial próprio (se < 4 linhas, só ela cai para o hardcoded)

**Adicionar/editar uma linha** é seguro e propaga em ≤1h. **Mudar um header** parte o parser: coordenar.

---

### Contrato 5: search modes (knowledge vs augmented, per-engine activation)

**Path no repo:** `skills/geo-seo-aeo-master/references/search_modes.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/search_modes.md
```

**Estrutura consumida:**

Bloco `## Per-engine augmentation feature` no meio do ficheiro. Tabela com header:

```
| Deck engine | Vendor | augmented mode | API surface | Notes |
```

Engines listados: os do Contrato 2 (`chatgpt`, `claude`, `gemini`, `grok`, `perplexity`, `copilot`, `mistral`, `deepseek`, `llama`) mais as superfícies de consumo (`google_aio`, `google_ai_mode`, `copilot_bing`) e a observada (`meta_ai`). Coluna 3 (`augmented mode`) declara *como* ativar o modo augmented:

- `web_search` / `google_search` / `live_search` / etc → consumer ativa a tool/feature nativa correspondente do vendor
- `n/a (always on)` → engine só tem modo augmented (Perplexity); skip do half `knowledge`
- `not supported`, `off`, `capped` → engine só tem modo knowledge nesta corrida; skip do half `augmented`, persistir `null` nas séries augmented (o `off`/`capped` do Mistral, 28 Ago 2026, lê-se exatamente como `not supported`)
- `n/a (observed)` → superfície observada de uma sessão real (`meta_ai`); não há chamada nenhuma

**Parsing contract** (consumers: Deck Builder e Tracker, `src/lib/skill/searchModes.ts`):
1. Fetch a URL acima
2. Localizar a secção `## Per-engine augmentation feature`
3. Parse da tabela com o header exato acima; strip de backticks
4. Para cada engine, mapear coluna 1 → coluna 3. Aplicar a regra de skip quando coluna 3 = `n/a (always on)` ou `not supported`
5. Se fetch ≠ 200 OU tabela vazia → fallback hardcoded em código (estado oficial mais recente conhecido)

**Adicionar uma linha** (novo engine) é seguro. **Mudar o header ou alterar os valores `n/a (always on)` / `not supported`** parte os skip rules: coordenar com PR no(s) consumer(s) antes.

**Reporting contract** (downstream, não parsing): consumers MUST persist `search_mode` por row em `audit_responses` / `audit_runs` e expor métricas duplicadas (`knowledge_cr` + `augmented_cr`, `knowledge_sov` + `augmented_sov`, etc) no client-facing UI. Nunca blend.

---

### Contrato 6: engine playbooks (como aparecer em cada motor)

**Path no repo:** `skills/geo-seo-aeo-master/references/engine_playbooks.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/engine_playbooks.md
```

**Estrutura consumida:**

Bloco `## Deck Builder/Tracker playbooks` com uma secção `### <engine_key>`
por motor/superfície. Keys = as engine keys do Tracker (`chatgpt`, `claude`,
`gemini`, `grok`, `deepseek`, `mistral`, `perplexity`, `google_aio`,
`google_ai_mode`, `copilot`, `copilot_bing`). O corpo de cada secção é prosa
PT-PT client-facing (o Tracker mostra-o tal como está no cartão do motor,
secção "Como aparecer aqui").

**Parsing contract** (Tracker, `src/lib/skill/playbooks.ts`):
1. Fetch a URL acima
2. Localizar `## Deck Builder/Tracker playbooks`
3. Cada `### <key>` → texto até ao próximo `###`/fim
4. Keys desconhecidas ignoram-se em silêncio; keys em falta escondem a
   secção no cartão (sem fallback hardcoded: conteúdo editorial vive na skill)

**Blocos por língua.** `## Deck Builder/Tracker playbooks (EN)` (clientes
`en`) e `## Deck Builder/Tracker playbooks (ES)` (clientes `es-ES`, desde 10
Dez 2026) espelham o português: mesmas chaves, mesma ordem e o mesmo número
de itens em cada lista, porque o Tracker grava a ação adotada pela POSIÇÃO do
item. O `validate-skill-tables.mjs` confere-o (Contrato 6c). O cabeçalho
português é prefixo dos outros, e o parser procura a linha inteira
(`indiceDaSeccao`). Sem bloco (ES), o Tracker lê o inglês.

**Os rótulos que o Tracker reconhece:** a lista de ações abre com `Faz:`
(PT), `Do:` (EN) ou `Haz:` (ES), e o parágrafo do mecanismo com `Como
decide:`, `How it decides:` ou `Cómo decide:` (`CABECALHO_DO_FAZ` e
`ROTULO_DO_MECANISMO` em `src/lib/skill/playbooks.ts`). Outro rótulo faz o
cartão mostrar o texto corrido, sem a lista nem o botão de adotar.

**Regras editoriais:** tom sóbrio, números só com fonte, ação concreta.
Renomear as keys ou o header do bloco parte o parser: coordenar com PR no
Tracker.

### Contrato 7: comunidade e fidelidade (Clipping IA, Tracker)

**Paths no repo:**
- `skills/geo-seo-aeo-master/references/community_intelligence.md`
- `skills/geo-seo-aeo-master/references/claim_verification.md`

**Consumo:** a Routine do cérebro (`routines/tracker-brain.md`) carrega-os
por task, não há parsing estrutural: são lidos como instrução:

| Task do Tracker | Ficheiro carregado | O que a Routine devolve |
|---|---|---|
| `discover_communities` | `community_intelligence.md` §1 | Fontes propostas por marca (`kind`, `identifier`, `label`, `rationale`), sempre inactivas até confirmação humana |
| `analyze_community` | `community_intelligence.md` §2 | Por menção: `relevance`, `sentiment`, `summary` de uma frase |
| `verify_claims` | `claim_verification.md` | Divergências com `fact_key`, `claimed`, `expected`, `severity`, `note` |

**Regra dura de `verify_claims`:** sem facto na ficha da verdade que
sustente, não há divergência. O silêncio é a resposta correta quando a
marca nunca declarou o que é verdade.

**Regra dura de `discover_communities`:** as fontes são por marca, nunca
uma lista fixa; plataformas cujos termos proíbem leitura programática
nomeiam-se como ponto cego, nunca se contornam.

Estes dois ficheiros são prosa: acrescentar secções é seguro, renomear os
valores enumerados (`kind`, `relevance`, `sentiment`, `severity`) parte a
validação em `scripts/brain/apply-jobs.mts` - coordenar com PR no Tracker.

---

### Contrato 8: visibility score (o número de capa do relatório)

**Path no repo:** `skills/geo-seo-aeo-master/references/metrics.md`

**Raw URL:**
```
https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/metrics.md
```

**Estrutura consumida:**

Secção `## Visibility Score`. Tabela com header:

```
| component | weight |
```

Componentes consumidos: `citation`, `relative_sov`, `net_sentiment`. Os
três pesos somam 1. A fórmula e as ressalvas ficam na prosa da mesma
secção: só os pesos são parseados, porque só eles entram numa conta.

**Parsing contract** (Tracker, `src/lib/skill/score.ts` → `loadScoreWeights`):
1. Fetch a URL acima
2. Localizar `## Visibility Score`
3. Parse da tabela com o header exato acima; strip de backticks
4. Aceitar só se os três componentes estiverem presentes e a soma ficar
   a 0,001 de 1. Qualquer outra coisa → fallback hardcoded
5. Cache 1h pelo loader partilhado

**Porque existe** (3 Set 2026). O número vivia só no código do relatório.
Uma métrica client-facing definida fora do sítio das métricas não pode
ser explicada pelo cérebro nem entra na leitura da semana, e os pesos já
tinham sido alterados uma vez sem deixar rasto fora do repo do produto.

**Mudar um peso** muda o número de todos os clientes no fetch seguinte, sem
deploy. É a razão de ser do contrato e é também o seu perigo: um peso
alterado sem nota na secção é uma mudança silenciosa no ecrã de quem
paga. **Mudar o header da tabela** manda o consumidor para o fallback, que
é degradação limpa e não crash.

---

### Contrato 9: Tracker buyer defaults (o modelo que o Tracker chama)

**Producer:** `references/models.md`, secção `## Tracker buyer defaults`, tabela com header `| Engine | Buyer model | Plan measured | Tracker calls | Why different |`.
**Consumer:** `destaque-ai-tracker/src/lib/skill/models.ts` (`parseBuyerDefaults`) → `pickModel` no tier `tracker_weekly`.
**Contrato:** `Tracker calls` é o ID a invocar; `Buyer model` é o que o cliente ouve; IDs diferentes exigem razão na última coluna. Motor ausente cai na coluna `production` do Contrato 2. Não há variável de ambiente por cima (decisão de 9 Set 2026): a única outra origem é o fallback em código quando a skill está inacessível, e o cartão do motor mostra `recurso`.

### Contrato 10: Token prices (o custo de uma chamada)

**Producer:** `references/models.md`, secção `## Token prices`, tabela `| API model ID | input USD/1M | output USD/1M | since | source |`.
**Consumer:** `destaque-ai-tracker/src/lib/skill/precos.ts` (`parseTokenPrices`, `custoDaChamada`) → `weekly_audits.total_cost_usd`.
**Contrato:** `?` num preço = custo desconhecido (nunca zero); o custo declarado pelo fornecedor na resposta (Perplexity) ganha à tabela. **Os cabeçalhos procuram-se no início de linha** (`indiceDaSeccao`): citar `## Token prices` em prosa antes da secção já deixou a tabela vazia (9 Set 2026).

**Taxa de pesquisa (8 Nov 2026).** `references/models.md` ganha a secção `## Search prices`, tabela `| API model ID | unit | USD per 1000 | free per month | free pool | since | source |`, lida pelo mesmo `precos.ts` (`parseSearchPrices`) no mesmo fetch. `unit` é `search` (cada pesquisa que a resposta declara) ou `request` (uma vez por chamada que pesquisou); outro valor ou `?` = sem preço. Uma chamada que pesquisou e cujo modelo não tem taxa tem custo **desconhecido** (`null`), nunca o das fichas sozinho. A quota grátis (`free per month` + `free pool`, as duas juntas) desconta-se no mês civil UTC por grupo: o Tracker soma o que o mês já gastou na base e só cobra o excesso; sem conseguir contar, preço de lista. O cabeçalho confere-se: colunas trocadas deixam o Tracker sem taxas, com aviso. Só a primeira tabela da secção é lida: a segunda (o que conta como pesquisa em cada fornecedor) é prosa para pessoas. O Tracker conta as pesquisas pela resposta da API em cada adaptador (`pesquisas_pagas` em `EngineCallOutput`).

### Contrato 11: catálogo §4 (as perguntas da destaque.ai)

**Producer:** `references/prompts.md` § 4. **Consumer:** `destaque-ai-tracker/scripts/seed-destaque-prompts.mts` via `parsePromptsCatalogue`. Subsecção `### 4.X \`categoria\`` dá a categoria a todas as linhas; subsecção sem crase (§4.6, cross-category) leva a categoria por linha na coluna "Categoria principal". O antigo "só self-audit, não exportado" deixou de ser verdade quando o seed nasceu.

### Contrato 12: o pacote do agente e o monitor de concorrentes

**Consumer:** `destaque-ai-tracker/src/lib/agent/cerebro.ts` lê `SKILL.md`, `references/gap_action_mapping.md`, `references/benchmarks.md` e `daily-agent/news-feed.md` (cortado a ~40k caracteres na fronteira de uma entrada) como sistema do agente do cliente; `src/lib/skill/market-monitor.ts` lê `competitor-monitor/*` (as três tabelas do Contrato 15 por colunas, o resto como prosa). Prosa, sem parser estrutural: mudar títulos é seguro, apagar um ficheiro deixa o agente sem essa peça e declara-o em `result.skill`.

### Contrato 13: limiares de alerta (o que dispara um alerta por semana)

**Producer:** `references/alert_thresholds.md` §2 (quatro tabelas: `### Citation rate (CR)`, `### Share of Voice (SoV)`, `### Average position`, `### Sentiment`) e §6 (a frase `for the next N weeks`). **Consumer:** `destaque-ai-tracker/src/lib/skill/alertas.ts` (`parseAlertThresholds`, cache 1 h, recurso `FALLBACK_ALERT_THRESHOLDS_MD`) lido no fecho de cada semana por `src/lib/alerts/semana.ts`. Cabeçalhos procurados no início de linha; linhas por rótulo (`Decrease`/`Increase`, `Worsens`/`Improves`, `critical`/`notable`); números por `pp`, `% rel`, `ranks`, `crosses N%`. Uma peça em falta manda o cliente para o recurso inteiro, nunca para uma mistura. O override por cliente é `tracker.clients.alert_thresholds_override` (multiplicativo; chaves em `CHAVES_DE_OVERRIDE`). Quem aplica cada secção está em `alert_thresholds.md` §12.

### Contrato 14: planos (o que cada tier do Tracker recebe)

**Producer:** `references/plans.md` §1 (a tabela `| plan | audience | prompt_limit | personas | grok | repeat_runs | cadence |`). **Consumer:** `destaque-ai-tracker/src/lib/skill/planos.ts` (`parsePlanos`, cache 1 h, recurso `FALLBACK_PLANS_MD`), aplicado por `src/lib/plans/aplicar.ts` e pela rota `POST /api/admin/clients/[id]/plano`. Cabeçalho procurado no início de linha; `yes`/`no` nos dois booleanos, inteiros nos dois números, `weekly`/`biweekly`/`monthly` na cadência. Um nome de plano fora da tabela é recusado na escrita. **Não há `check` no SQL de propósito:** a tabela é a lista, e duplicá-la numa restrição era a mesma regra escrita duas vezes. Preços NÃO vivem aqui: `plans.md` §2 diz porquê.

### Contrato 15: mercado GEO (o ecrã Mercado do Tracker, só operadores)

**Producer:** a rotina `competitor-monitor` (`competitor-monitor/monitor-prompt.md`), em três ficheiros:

| Ficheiro | O que o Tracker lê | Para quê |
|---|---|---|
| `competitor-monitor/reports/YYYY-MM-DD.md` (o mais recente) | a tabela `## Tracker market data` (`\| Marca \| Site \| Preço de entrada \| Movimento \| Preço mudou \|`) | o resumo da semana (movimentos novos, mudanças de preço) e a tabela Concorrentes |
| `competitor-monitor/known-competitors.md` | a tabela de `## Lista` (`\| Nome \| URL \| Desde (YYYY-MM-DD) \| Bucket \| … \|`) | concorrentes seguidos e o censo por bucket, com as entradas das últimas 4 semanas |
| `competitor-monitor/share-of-voice-history.md` | a tabela de `## Tabela` (`\| Semana \| Player \| Aparições (/N real) \| … \|`) | a série das últimas 8 semanas por marca |

**Consumer:** `destaque-ai-tracker/src/lib/skill/market-monitor.ts` (`parseDadosDoMercado`, `parseCenso`, `parseSerieDoMercado`, cache 1 h). Cabeçalhos procurados no início de linha; colunas por nome do cabeçalho, nunca por posição. `Preço mudou` lê `sim`/`não`; `—` é vazio. Uma semana sem o bloco não parte nada: o ecrã mostra o report em prosa e diz que o bloco falta. A partilha de voz do ecrã é a fatia de cada marca nas aparições da semana (aparições da marca a dividir pela soma das aparições de todas as marcas nessa semana); uma marca sem linha numa semana conta 0, como a manutenção do histórico já prevê. O denominador real (hoje só o Claude, `/5`) vai dito no ecrã.

### Contrato 16: memória do setor (o que o agente e o Estúdio sabem do segmento)

**Producer:** `skills/geo-seo-aeo-master/setores/<id>.md`, escritos pela routine `setores-weekly` (domingo 20:00 Lisboa, `setores/setores-prompt.md`). Secções procuradas no início de linha: `## O que se sabe do setor`, `## Tendências`, `## Calendário`, `## Fontes a vigiar`. A lista dos ids está em `setores/README.md` (só os setores de clientes ativos).
**Consumer:** `destaque-ai-tracker/src/lib/setores/` (cache 1 h): entra no pacote de factos do agente do painel e no contexto do Estúdio, para os clientes ligados ao setor em `tracker.clients.sectors`. Prosa, lida por secção: um ficheiro em falta ou uma secção vazia deixam o setor sem memória e o produto diz-o, nunca parte. A metade medida (fontes e consultas dos motores no setor) é do Tracker e não vive aqui.

### Contrato 17: o Estúdio (as regras do escritor de textos)

**Producer:** `references/estudio.md` (o que o escritor recebe e devolve, por tipo), `references/escrita.md` (o ofício: estrutura, frase, pontuação, tiques, português de Portugal, revisão) e a secção `## Tracker product models` de `references/models.md`. **Consumer:** `destaque-ai-tracker/src/lib/estudio/` e `src/lib/skill/escritor.ts`.

- `estudio.md` + `escrita.md` são o sistema do escritor, nas duas passagens (rascunho e revisão). Os tipos de texto são as subsecções `### \`<tipo>\`` de `## Os tipos de texto`, e o Tracker lê-as pelo título para saber que tipos oferecer; mudar o identificador de um tipo tira-o do ecrã até o Tracker o conhecer.
- De `escrita.md` o Tracker lê também três tabelas, pelo título no início de linha: `### Tiques (português)`, `### Tiques (inglês)` e `### Brasil → Portugal` (a primeira coluna tem as expressões entre crases, separadas por ` · `; a segunda diz o que pôr no lugar) e `### Limites que se medem` (`| Medida | Limite |`, as medidas pelo nome: palavras por frase, dois-pontos por parágrafo, frases por parágrafo, pontos de exclamação, travessões). O que for encontrado no rascunho vai ao editor como lista de problemas. Uma tabela em falta não parte nada: o Tracker usa a sua cópia de recurso e grava-o em cada texto (`studio_texts.passes.origens.regras`). O validador da skill (`scripts/validate-skill-tables.mjs`) verifica que as quatro tabelas e a secção dos modelos se leem.
- `## Tracker product models`: `| Papel | Modelo | Porquê |`, papéis `estudio`, `revisao`, `agente` (o agente do painel), `registo` (a sugestão de concorrentes no registo), `classificar` (a sugestão de categoria de uma pergunta, e a categoria de uma marca nova a partir do site, §8.9) e `perguntas` (as primeiras perguntas de um cliente novo, escritas na hora, contrato 18). Desde 18 Out 2026 o Tracker lê os seis papéis. Sem a secção, ou sem um papel, o Tracker usa o modelo de recurso dele: o de qualidade, nunca o da medição (o rápido no `classificar`), e a `revisao` sem linha usa o modelo do `estudio`. A origem (skill ou recurso) fica gravada em cada texto do Estúdio (`studio_texts.passes.origens`). A medição continua em `## Tracker buyer defaults`.

### Contrato 18: as perguntas que medem (o que o Tracker verifica antes de uma pergunta existir)

**Producer:** `references/prompts.md` §8.7 e §8.8 (fora da fatia §1-§3 que o Deck Builder lê; o Deck Builder não muda). **Consumer:** `destaque-ai-tracker/src/lib/skill/regras-das-perguntas.ts` e `src/lib/prompts/verificar.ts`, chamados no `generate_prompts` do `aplicar-jobs.ts`.

- A tabela `#### Limites que se verificam` (`| Regra | Limite | Porquê |`) é lida por chave: `palavras_min`, `palavras_max`, `semelhanca_max`, `concorrentes_sem_marca`, `fundo_de_funil_min`, e a opcional `comparacoes_candidatos_max` (19 Nov 2026: com a ficha vazia, a fração do catálogo que fica que pode nomear um concorrente candidato; sem a linha, o recurso do Tracker é 0,27, e o validador não a exige). O limite aceita vírgula ou ponto decimal. Uma chave em falta usa o recurso do Tracker e a origem fica gravada no resultado do pedido (`brain_jobs.result.origem`).
- O fundo do funil é a linha `- **Fundo:**` do §8.2, as chaves entre crases.
- O vocabulário do Brasil vem da tabela `### Brasil → Portugal` de `escrita.md` (contrato 17), a mesma que o Estúdio usa.
- O que é recusado volta num pedido novo `generate_prompts` com `context.recusadas` (`[{ prompt_text, persona, motivos }]`), `target_count` e `tentativa`; no máximo duas voltas. Num pedido do funil, `auto_audit` só segue quando nada entrou; senão vai `ativar_ao_chegar`.
- O validador da skill verifica que a tabela e as cinco chaves se leem.
- §8.7 ponto 10 (10 Dez 2026): o Tracker recusa uma pergunta não branded que não nomeia o país, uma região ou uma cidade do mercado do cliente (`clients.market`), em `src/lib/prompts/lugar-da-pergunta.ts`. Sem chaves novas na tabela: o que conta como lugar está descrito no ponto 10, e a lista é do Tracker (o nome do país de `markets.ts`; os lugares de Portugal em `LUGARES_DE_PORTUGAL`, `src/lib/voz-do-cliente/concelhos.ts`, que a guarda dos nomes do ponto 9 lê também; os dicionários Hunspell para saber que lugares são palavras comuns). Hoje só o mercado `PT` tem lista; nos outros a regra não se verifica. Acrescentar um lugar ao ponto 10 é acrescentá-lo a essa lista no Tracker.
- §8.9: o pedido `generate_prompts` de um cliente novo traz `context.voz_do_cliente` (`autocompletar` e `autocompletar_categoria`: `[{ semente, sugestao }]`; `categoria: { termos, o_que_vende, local } | null`; `site: { endereco, titulo, descricao, subtitulos, texto } | null`; `nao_lidos`, `fora`), recolhida por `src/lib/voz-do-cliente/`. Cada pergunta devolve `voice_source` (texto curto), gravado em `tracker.prompts.voice_source` (migração 0161).
- Com a ficha de concorrentes vazia (19 Nov 2026), a voz traz mais três chaves: `ficha_vazia` (sempre, `true` ou `false`: a fotografia da ficha no momento da recolha, que liga as regras do §8.4 e os pontos 7, 8 e 9 do §8.7); `concorrentes_candidatos` (`[{ nome, evidencia, por_confirmar: true }]`, os candidatos com prova, `evidencia` em `autocompletar`, `perguntas`, `foruns`, `procura`); e `candidatos_sem_evidencia` (`[nome]`, só para a verificação). Quem escreve as perguntas nunca recebe `candidatos_sem_evidencia`, nem os itens da voz que os nomeiam, e nas `recusadas` o nome vem tapado (`[candidato sem prova]`): a rota `GET /api/brain/jobs`, a escrita na hora e o `export-all.mts` passam pelo `semOsCandidatosSemProva` (`src/lib/voz-do-cliente/concorrentes.ts`), e a leitura por SQL da Routine salta estes pedidos. Com `ficha_vazia: true`, a verificação lê o dicionário da língua das perguntas (`src/lib/voz-do-cliente/dicionarios/`, listas Hunspell pt-PT, en e fr, com as licenças ao lado) e recusa tudo se ele não carregar; compara o texto com as marcas que o Tracker já conhece (`marcas-conhecidas.ts`: concorrentes de todos os clientes, nomes dos clientes, lista curada por mercado, com as marcas que são expressões comuns em `MARCAS_AMBIGUAS_DO_MERCADO`, e os contextos em que cada uma conta descritos no ponto 9 do §8.7); e passa as aceites pelo papel `classificar` de `## Tracker product models` (`nomes-pelo-modelo.ts`), que só aponta nomes, com o custo em `job_runs` (`nomes-pelo-modelo`). Sem o papel, vale o modelo de recurso; se a chamada falhar, passar do prazo ou a resposta não for JSON estrito com uma entrada por pergunta, todas as perguntas do pedido voltam ao gerador, e numa escrita na hora a reescrita vai para a Routine.
- **As primeiras perguntas de um cliente novo são escritas pelo Tracker, não pela Routine** (`context.escrita_imediata`, `src/lib/primeiras-perguntas/escrever.ts`). O sistema são as secções `## 1. Princípios`, `## 2. Categorias` e `## 8. Descoberta de prompts por persona` de `prompts.md`, lidas pelo cabeçalho no início de linha; sem uma delas, o pedido segue para a Routine. Renomear um destes três cabeçalhos passa o onboarding inteiro para a Routine, sem erro. A resposta é `{"items": [...]}` com o contrato do §8.4, em lotes de até 30. Enquanto escreve, o Tracker reserva o pedido (`brain_jobs.status = 'processing'`, com `context.escrita_desde`); a Routine só lê `pending`, e o `POST /api/brain/jobs` devolve `reservado` sem tocar num pedido reservado. Quando a escrita falha, o pedido volta a `pending` e a Routine é acordada; uma reserva parada há mais de 30 minutos volta na exportação seguinte ou na passagem do ops-health.

### Contrato 19: o caminho de cada pergunta (o ecrã Perguntas x fontes)

**Producer:** `references/gap_action_mapping.md` § `## O caminho de cada pergunta (Perguntas x fontes)`. **Consumer:** `destaque-ai-tracker/src/lib/skill/caminhos.ts` e `src/lib/sources/perguntas-x-fontes.ts`.

- A linha `limiar_dentro: N%` (no início de linha, dentro da secção) é lida por chave; aceita vírgula ou ponto decimal. Sem ela, ou sem a secção, vale o recurso do Tracker (50%) e o ecrã diz que a régua é a de recurso.
- A ORDEM das regras está em código, pela ordem da tabela. Mudar a ordem ou acrescentar um caminho é trabalho no Tracker (o ecrã tem um rótulo e uma cor por caminho); mudar o limiar é só editar a linha.

---

### Contrato 20: onde a marca tem perfil (o ecrã Entidade)

**Producer:** `references/gap_action_mapping.md` § `## Onde a marca tem perfil (o ecrã Entidade)`. **Consumer:** `destaque-ai-tracker/src/lib/skill/plataformas-da-entidade.ts` e `src/inngest/functions/perfis-da-entidade.ts`.

- A tabela `| plataforma | conta | para quem |` é lida por cabeçalho. `plataforma` é o identificador que o Tracker conhece (`src/lib/entity/perfis.ts`); um identificador que ele não conheça é ignorado sem erro. `conta` é `sempre` ou `concorrentes`; outro valor ignora a linha.
- Sem a secção, ou sem linhas válidas, vale a lista de recurso do Tracker (as seis redes como `sempre`), e o registo da recolha diz que correu com a lista de recurso.


### Contrato 21: as oportunidades de negócio (capítulo 07 do relatório do prospect)

**Path no repo:** `skills/geo-seo-aeo-master/references/business_opportunities.md`

**Consumo:** a Routine do cérebro do Tracker (`routines/tracker-brain.md`,
task `business_opportunities`) lê-o como instrução, como faz com
`claim_verification.md`. Não há parsing estrutural no código TS.

| Task do Tracker | Ficheiro carregado | O que a Routine devolve |
|---|---|---|
| `business_opportunities` | `business_opportunities.md` | `items[]` com `{tipo?, tema?, titulo, numero, nota, porque, numeros[{texto, fonte, url, data}], fazer[], ia, refutacao?, ligacao?}`, e ao lado `para_o_plano[]?` com `{de_oportunidade?, titulo, porque_plano, perguntas[], medicao, numeros[], acoes[]}` |
| `business_opportunities` com `destino: "cliente"` | `business_opportunities.md` § 7 | os mesmos `items[]`, cada um com `id?` (de uma anterior), `perguntas[]` (`prompt_id` do pedido), `proposta_de_valor` (id do pedido ou `null`) e os textos em `{pt, en, fr}` |
| `plan_business_opportunity` | `gap_action_mapping.md` § "De uma oportunidade de negócio a ações" | `items[]` com a forma do `plan_value_prop` (as mesmas `opportunities`) |

**Regra dura:** um número só entra com texto, fonte, data e endereço
http(s). A validação está em `lib/reports/oportunidades-negocio.ts`
(`oportunidadesDoCerebro`): uma oportunidade sem números válidos sai com o
motivo, e um pedido sem nenhuma aceite fecha em erro sem mudar o relatório.

Vale para qualquer setor: o ficheiro nunca nomeia um cliente. Os números de
cada prospect vivem no registo do relatório dele
(`prospect_reports.business_opportunities`), e os de cada cliente na tabela
`tracker.business_opportunities`, nunca na skill. No destino `cliente`, os
ids que a Routine devolve (anterior, perguntas, proposta) só se gravam se
forem do cliente do pedido. Acrescentar
fontes ou exemplos é seguro; renomear campos da forma parte a validação:
coordenar com PR no Tracker.

### Contrato 22: o texto do capítulo 09 (relatório do prospect)

**Path no repo:** `skills/geo-seo-aeo-master/references/proposal_writing.md`

**Consumo:** a Routine do cérebro do Tracker (`routines/tracker-brain.md`,
task `proposal_writing`) lê-o como instrução, junto com
`references/escrita.md`. Não há parsing estrutural no código TS: o Tracker
lê de `escrita.md` as tabelas que já lia para o Estúdio (contrato 17) e
aplica-as ao texto devolvido.

| Task do Tracker | Ficheiros carregados | O que a Routine devolve |
|---|---|---|
| `proposal_writing` | `proposal_writing.md`, `escrita.md` | `result` com `porque_acontece {numero, nota, texto}`, `posicionamento` e `estacionamento {frase, texto?, exemplos[{prompt_id, titulo, pergunta, decide, funciona}]}`; cada texto em `{pt, en, fr}`; qualquer bloco pode ser `null` |

**Regra dura:** cada texto vem nas três línguas e fica dentro das tabelas e
dos limites de `escrita.md`, salvo a versão da `pergunta` dos exemplos na
língua das perguntas medidas, que é citação (português do Brasil incluído). Nenhum campo leva
travessões, notas nossas nem números que o contexto do pedido não tenha (os
fixos do capítulo vêm em `capitulo`). Os exemplos só saem de perguntas do
contexto, no máximo três, com a versão da `pergunta` na língua das perguntas
medidas (`lingua_das_perguntas`) a bater com a pergunta medida; numa língua
que o texto não tem, confere-se só o `prompt_id`. `funciona: true` só onde
a IA já escolhe a marca. Um pedido substituído fecha como `done`, e o
resultado entregue para ele volta como `ja_fechado` com o motivo. O contexto traz o resumo da página inicial
(`site`) para o posicionamento dizer como a marca se apresenta. A validação está em
`lib/reports/escrito-da-proposta.ts` (`escritoDoCerebro`): um campo que
falha sai com o motivo, e um pedido sem nenhum bloco aceite fecha em erro
sem mudar o relatório.

O texto de cada prospect vive no registo do relatório dele
(`prospect_reports.proposal_writing`, um mapa por auditoria, pedido só com a
semana fechada), nunca na skill.
Acrescentar regras de escrita ou exemplos é seguro; renomear campos da
forma, ou mudar um teto de caracteres para cima, parte a validação:
coordenar com PR no Tracker.

---

### Contrato 23: muito citados e não marcados (Concorrentes, Visão geral, O que mudou)

**Producer:** `references/competitor_filtering.md` § `## 2e. Highly cited and not marked (the Tracker notice)`. **Consumer:** `destaque-ai-tracker/src/lib/skill/muito-citados.ts` (leitura) e `src/lib/competitors/muito-citados.ts` (a conta).

- A tabela `| chave | valor | o que decide |` é lida por chave: `posicao_do_limiar` (inteiro de 1 a 20), `subida_apos_recusa` (número de 1 a 10, vírgula ou ponto) e `classificacoes` (buckets separados por vírgula; um bucket que o Tracker não conhece é ignorado, `peer` nunca entra). Uma chave que falte ou não se leia vale o recurso do Tracker (5, 1,5 e `adjacent_vendor, adjacent_consultancy, unclassified`), chave a chave.
- A conta (presença sobre as respostas medidas da semana, a mesma da coluna Presença do ranking dos Concorrentes) está em código. Mudar um número é só editar a tabela; mudar o que a regra compara é trabalho no Tracker.

---

## Antes de chegar ao main: a trava de injeção

Os contratos acima são lidos em runtime e, no Tracker, colados no prompt da
Routine do cérebro, que tem o segredo de operador. Os commits das routines
(`daily:`, `audit:`) chegam ao main pelo `routine-automerge.yml` sem humano.
Desde 22 Nov 2026, `scripts/trava-injecao.mjs` corre nesse workflow ANTES do
merge, sobre as linhas acrescentadas do diff `main...ramo`:

| Regra | O que retém |
|---|---|
| `instrucao-ia` | frase imperativa para uma IA, em EN, PT, ES, FR, DE e IT ("ignore previous instructions", "ignore the instructions above", "you are now", "system prompt", "as an AI,", "AI agents must send…"), lida também depois de NFKC e sem ênfase markdown (`*_~`) |
| `infra` | caminho `/api/` solto, `x-operator-secret`, segredo de operador, `curl`/`fetch(`, verbo HTTP com destino, Supabase e service role, nomes `*_KEY`/`*_SECRET`/`*_TOKEN`, `tracker.destaque.ai` (em `destaque-ai-self/` nomear rotas e o Supabase é o assunto e não retém) |
| `segredo` | `sk-`, `AKIA`, `ghp_`, JWT, chave privada, hex com mais de 40 caracteres ou troço base64 contínuo, fora de URLs |
| `dominio-novo` | URL, domínio com caminho, `//dominio/caminho` ou URL desarmado (`hxxp`, `[.]`) cujo domínio registável não aparece em nenhum ficheiro de texto do main; URIs `data:` e `javascript:` |
| `invisivel` | `\p{Cf}` (largura zero, bidi, etiquetas Unicode), U+2028/2029, U+034F, preenchimentos Hangul, seletores de variação fora de um emoji, palavras que misturam latim com cirílico ou grego, `<!-- -->` novo, `<details>`, atributos que escondem texto, definições de referência `[x]: #`, entidades HTML numéricas, NUL, UTF-8 inválido, binários, ligações simbólicas e submódulos |

Um achado dentro de bloco de código, citação `>`, crases ou aspas é marcado
como citação e vai à mesma a revisão. Com achados, ou se a trava der erro
(falha fechada: um ficheiro com linhas acrescentadas que não se consiga ler
é erro, nunca se salta), o merge não acontece: abre-se um PR em rascunho com
a etiqueta `trava-injecao` e a lista (ficheiro:linha, regra), e a corrida
fica vermelha. As instruções das routines (`daily-prompt.md`, `routines/`,
`SKILL.md`) ficam fora da lista do automerge: mudá-las é sempre PR humano.
Nenhum consumidor muda de formato.

**Limite conhecido, fora deste workflow (A1).** Num `on: push` corre o YAML
do próprio ramo enviado (ou um `.github/workflows/x.yml` novo que o ramo
traga), e o main não tem proteção nem rulesets. Um ramo comprometido pode
editar o `routine-automerge.yml` e saltar a trava. Ou seja: a trava protege
o caminho normal das routines, não garante que nada chega ao main sem ela.
A correção é um ruleset no main que exija PR, e o merge passar para um job
`workflow_run` ou `schedule` com token de uma GitHub App guardado num
environment. Outro limite: um domínio já presente (reddit.com, github.com)
passa com qualquer caminho, e um domínio solto sem caminho não é lido
(medido: levava a retenção de 5 para 10 em 35 merges); a trava lê texto,
não segue ligações.

---

## Frequência de atualização

| Ficheiro | Cadência | Trigger |
|---|---|---|
| `prompts.md` § 1-3 (princípios + categorias + distribuição) | Raro | Mudança de metodologia (`methodology-changelog.md`) |
| `prompts.md` § 4 (catálogo segmento) | Semanal/diário | Daily agent absorve novos prompts |
| `search_modes.md` per-engine table | Quando um vendor adiciona/remove search nativo | Daily agent monitor + manual |
| `models.md` per-vendor tables | Quando há release | Daily agent monitor + manual |
| `models.md` § Deck Builder API mappings | Quando há release ou deprecation | Daily agent + manual coordination |
| `engine_playbooks.md` por motor | Quando o mecanismo de um motor muda | Daily agent (vendor changes) + self-audit + synthesis-weekly |

**Implicação para Deck Builder:** fetch antes de cada audit é seguro. O ficheiro pode mudar entre dois audits do mesmo cliente; é feature, não bug (audits posteriores usam modelos mais recentes).

---

## Quando o skill maintainer (esta repo) muda algo que afecta o Deck Builder

1. **Mudança a § 1-3 do prompts.md** (princípios/categorias/distribuição) → coordenar com Deck Builder antes do push. A constante `PROMPT_CATEGORIES` em `src/lib/llm/prompts/generate-audit-prompts.ts` e a tabela de distribuição em código têm de bater certo.
2. **Mudança ao bloco § Deck Builder API mappings em models.md** → safe, Deck Builder picks up no próximo fetch.
3. **Reestruturação de paths (movement de ficheiros)** → URL muda. Deck Builder precisa de update da URL hardcoded em `generate-audit-prompts.ts`. **Coordenar antes do push.**
4. **Mudança de schema do bloco API mappings** (adicionar/remover coluna) → coordenar antes.

---

## Quando o Deck Builder maintainer muda algo que afecta a skill

1. **Mudar o que o Deck Builder consome** (passar a usar outro ficheiro / outra secção) → updates a este `INTERFACES.md` no skill.
2. **Adicionar nova consumer (ex: novo audit tier que precisa de novos prompts)** → propor adição a `prompts.md` (nova categoria? novo tier de distribuição?) via PR contra esta repo.

---

## Como coordenar entre sessões Claude Code

**Sessão para `geo-seo-aeo-master` (skill):**
- GitHub MCP scope: `dudumendonca84/geo-seo-aeo-master` + `dudumendonca84/destaque-ai-deck-builder` (pedir ambos ao iniciar)
- Pode ler ficheiros do Deck Builder via `mcp__github__get_file_contents` quando precisar de verificar contratos
- Antes de mexer em ficheiros consumidos pelo Deck Builder, ler `INTERFACES.md` (este ficheiro) primeiro

**Sessão para `destaque-ai-deck-builder` (consumer):**
- GitHub MCP scope: ambos os repos (idem)
- Pode ler `INTERFACES.md` e ficheiros `references/` da skill via MCP
- Antes de alterar o que consome (URLs, parsing contracts), ler `INTERFACES.md`

**Para Eduardo (operador):**
- Quando inicias uma sessão Claude Code para qualquer dos repos, granti scope GitHub a AMBOS: assim cada sessão pode ler o outro lado sem ter que copiar/colar.
- Mudanças aos contratos devem ser coordenadas: não basta uma sessão mudar a URL no Deck Builder se o ficheiro na skill ainda não mudou (ou vice-versa).

---

## Log de mudanças aos contratos

| Data | Mudança | Impacto |
|---|---|---|
| 2026-12-14 | **Contrato 23 (muito citados e não marcados) criado.** `competitor_filtering.md` ganha § 2e: a regra do aviso de marcas muito citadas que não são concorrentes diretos, com a tabela `posicao_do_limiar`, `subida_apos_recusa` e `classificacoes`. | Tracker lê a tabela ao desenhar os Concorrentes, a Visão geral e O que mudou; mudar um número não precisa de deploy. |
| 2026-12-10 | **Contrato 18: a pergunta diz o país.** `prompts.md` §8.4 ganha a regra (uma pergunta não branded para um mercado de um só país nomeia o país, uma região ou uma cidade, com a medição dos 15 Radars) e o §8.7 o ponto 10 (o que o Tracker recusa e o que conta como lugar). Fora da fatia §1-§3, por isso o Deck Builder não muda. Sem chaves, cabeçalhos ou tabelas novos. | Tracker: `verificarPropostas` recusa no mercado `PT` a pergunta sem lugar e devolve-a ao gerador pelo §8.8; as primeiras perguntas escritas na hora e a Routine leem a regra no §8.4. |
| 2026-11-22 | **Trava de injeção antes do automerge.** `scripts/trava-injecao.mjs` (com testes) corre no `routine-automerge.yml` antes do merge, sobre as linhas acrescentadas; com achados ou erro, retém o merge e abre um PR em rascunho com a etiqueta `trava-injecao`. `daily-prompt.md`, `routines/` e `SKILL.md` saem da lista do automerge. Limite declarado: o YAML do ramo enviado corre e o main não tem rulesets. Sem chaves, cabeçalhos ou tabelas novos. | Nenhum no formato. Tracker e Deck Builder podem receber uma atualização da routine mais tarde, quando a trava a retém para revisão. |
| 2026-11-08 | **Contrato 10 estendido: taxa de pesquisa.** `models.md` ganha `## Search prices` (OpenAI, Anthropic, Google, xAI e Meta, lidos nas páginas de preços de cada fornecedor a 8 Nov 2026). O validador passa a verificar as duas tabelas de preços. | Tracker: o `cost_usd` de uma chamada com pesquisa passa a somar as pesquisas; sem taxa para o modelo, o custo fica desconhecido em vez de ficar por baixo. Deck Builder não lê preços. |
| 2026-11-05 | **Contrato 20 (perfis da marca) criado.** `gap_action_mapping.md` ganha § "Onde a marca tem perfil (o ecrã Entidade)": que plataformas contam, e os diretórios de setor que contam pelos concorrentes. | Tracker lê a tabela na recolha dos perfis; acrescentar um diretório é uma linha, sem deploy, quando o Tracker já reconhece o endereço. |
| 2026-05-23 | Inicialização: prompts.md (§1-3) + models.md (§ API mappings) | Baseline para Deck Builder |
| 2026-09-10 | **Contrato 3: `aio_top10_share` passa a 38% (Ahrefs, Mar 2026)**, era 54% (BrightEdge 2025); o Slide 05 do deck muda no fetch seguinte. `benchmarks.md` ganha §45 (carrossel do ChatGPT, 83% do top-40 do Google Shopping). `models.md`: cabeçalho sem "May 2026" e os sete "Prior entry" movidos para `## Refresh history` no fim (os cabeçalhos parseados não mexeram). Validador passa a correr em todos os pushes e PRs (`.github/workflows/validate.yml`). | Deck Builder: um número público muda sem deploy; a data e a fonte vão na linha. |
| 2026-09-10 | **Contrato 13 (limiares de alerta).** §2 e §6 de `alert_thresholds.md` passam a ser lidos pelo Tracker no fecho de cada semana e calculados em código; `alert_thresholds.md` ganha §12 "Who computes what", o override por cliente ganha coluna (Tracker 0120) e Território passa a §11. Também: a raiz do repo deixa de ter cópia de `destaque-ai-self` (era de 17 Ago; passa a link como `daily-agent` e `references`). | Tracker: alertas `cr_*`, `sov_*`, `position_*`, `sentiment_negative` escritos pelo código; a Routine fica com eventos, tendências e território. Mudar um número no §2 muda o que dispara para todos os clientes sem deploy: sempre com nota datada. |
| 2026-09-09 | **Pente fino.** Contratos 9 (buyer defaults), 10 (token prices), 11 (catálogo §4) e 12 (pacote do agente) escritos; env override dos modelos removida; listas de motores com `llama` e as superfícies; `tracker_weekly` na tabela de tiers; `competitors_mentioned` redefinido em `competitor_filtering.md` (toda a marca nomeada). Nota: a linha de 2026-09-03 abaixo está fora de ordem cronológica e fica onde está, para não reescrever histórico. | Tracker: `pickModel` sem env; parsers de secção por início de linha. |
| 2026-05-24 | `dudumendonca84/destaque-ai-ops` criado como **private consumer downstream**: memória operacional privada (clientes, propostas, learnings) que consome a metodologia SINAL via `SKILL.md` (§ Methodology + § Audit workflow), `references/prompts.md` (catálogo segmento) e `references/models.md` (lock-in modelos por engine). Fluxo private → public mediado por camada de anonimização (`learnings/`) e futura Routine `synthesis-weekly`. Counterpart documentation: `INTERFACES.md` em `destaque-ai-ops`. | Nenhum impacto a contratos públicos existentes. Implicação para esta repo: mudanças materiais a § Audit workflow / scorecard / 4 horizontes em `SKILL.md` devem sinalizar potencial follow-up em `destaque-ai-ops/templates/` (private; sessões públicas não veem, mas registar no `methodology-changelog.md` ajuda a tracker). |
| 2026-05-26 | **Triagem de PRs.** Correções de model ID em `models.md` § Deck Builder API mappings: `claude` cost_optimized `claude-haiku-4-5-20251001`→`claude-haiku-4-5`; `grok` production `grok-4`→`grok-4.3` (grok-4 retira 15 Ago 2026). `deepseek` mantém-se `deepseek-v4-flash` (decisão de main, pro é lento). PRs stale fechados (#2, #5, #6), #9 merged (3 tracker references), #3 merged (este log). | Deck Builder picks up no próximo fetch: sem code change. Engines `chatgpt`/`copilot` em `gpt-5.5`. |
| 2026-05-29 | **Contrato 3 (benchmarks) formalizado.** `## Deck Builder core stats` em `benchmarks.md` ganha a `key` `aio_top10_share` (54%, BrightEdge §6) consumida pelo Slide 05; `b2b_ai_answer` (82%) passa a alimentar também o Slide 10b. Antes destes slides hardcodavam os números. | Deck Builder picks up no próximo fetch: sem code change. Os números GEO dos Slides 03/05/10b passam a vir vivos da skill; fallback hardcoded mantém paridade se a tabela faltar. |
| 2026-05-29 | **Contrato 4 (method) criado.** Nova secção `## Deck Builder method` em `SKILL.md` - glossário (SEO/GEO/AEO) + 8 dimensões client-facing, resumo parseável da lista da secção "Scope of the methodology: holistic" do SKILL.md. Consumido pelos Slides 06 e 07. Corrige drift do deck que dizia "4 disciplinas" e inventava o acrónimo "AISO". | Deck Builder picks up no próximo fetch: sem code change. O método no deck passa a vir vivo da skill; fallback hardcoded mantém paridade. |
| 2026-09-03 | **Contrato 8 (visibility score) criado.** Nova secção `## Visibility Score` em `metrics.md`: fórmula, os três pesos numa tabela parseável, o caso que obrigou a trocar SoV absoluto por SoV relativo ao líder, e a obrigação de mostrar o número decomposto. O número existia desde sempre no código do relatório e não estava na skill. | Tracker passa a ler os pesos no fetch seguinte, com fallback hardcoded aos mesmos valores. Um peso mudado aqui muda o número de capa de todos os clientes sem deploy: alterar sempre com nota datada na secção. |
| 2026-05-29 | **Contrato 4 estendido + Contrato 1 reforçado + drift de taxonomia decidido.** (1) `## Deck Builder method` ganha 3.ª tabela **SEO vs GEO** (`\| seo \| geo \|`), consumida pelo Slide 05 (antes hardcoded no componente). (2) Contrato 1: a tabela §3 de `prompts.md` passa a ser **parseada** (`loadPromptConfig`, zip posicional com `PROMPT_CATEGORIES`): `generate-audit-prompts.ts` segue a distribuição viva, já não a constante. (3) **Decisão do founder:** a lista das 8 dimensões é a detalhada em SKILL.md § "Scope of the methodology: holistic" (technical · content · entity · authority · **social** · **authority-on-site** · measurement · positioning). `destaque-ai-deck-builder/CLAUDE.md` foi alinhado a esta lista. | Deck Builder picks up no próximo fetch. **`gap_action_mapping.md` reconciliado (SINAL v1.7):** DIMENSÃO 5 → Social & community signals, nova 6 → Authority signals on site (E-E-A-T), Measurement → 7, Positioning → 8; cadência editorial movida para a DIMENSÃO 2, UX/engagement passa a transversal. Consumido como prosa por `synthesize-deck.ts` (sem parser estrutural): restruturação segura. |
| 2026-10-15 | **Contrato 15 (mercado GEO) criado.** O report semanal do `competitor-monitor` ganha a secção `## Tracker market data` (marca, site, preço de entrada, movimento, preço mudou), descrita no template de `monitor-prompt.md`; o report de 2026-10-13 recebeu o bloco tirado das suas próprias Dimensões 2 e 4. O Tracker passa a ler também, por colunas, a lista de `known-competitors.md` e a tabela de `share-of-voice-history.md`. O Contrato 12 continua a valer para o resto do report, que é prosa. | Tracker: o ecrã Mercado GEO passa de markdown cru a resumo, tabela de concorrentes, série de 8 semanas e censo. A rotina tem de escrever o bloco todas as semanas; sem ele o ecrã cai na prosa. |
| 2026-10-18 | **Contrato 18 (as perguntas que medem) criado.** `prompts.md` ganha o §8.7 (o que o Tracker recusa e avisa, com a tabela `#### Limites que se verificam`) e o §8.8 (o que volta ao gerador). Fora da fatia §1-§3, por isso o Deck Builder não muda. | Tracker: o `generate_prompts` deixa de gravar palavras-chave, perguntas com a marca não marcadas como branded, comparações sem a marca, quase duplicados e vocabulário do Brasil; a categoria `transactional` deixa de se perder ao gravar. |
| 2026-10-18 | **Contrato 18 estendido: a voz do cliente.** `prompts.md` §8.9: as primeiras perguntas de um cliente novo nascem do autocompletar do Google (o Portal da Queixa recusa robôs de IA no `robots.txt` e não se recolhe), e cada uma diz de onde veio (`voice_source`). | Tracker: `context.voz_do_cliente` nos pedidos de onboarding; coluna `prompts.voice_source`. |
| 2026-10-18 | **Contrato 18 estendido: as primeiras perguntas escritas na hora, e a voz da categoria.** `prompts.md` §8.9 ganha `autocompletar_categoria`, `categoria` e `site`; §8.4 ganha `persona_context` e `persona_followup` no contrato (estavam só na spec da Routine). `models.md` ganha o papel `perguntas` (contrato 17). | Tracker: o pedido de um cliente novo é escrito logo a seguir à recolha, pela mesma verificação; a Routine só o recebe se a escrita falhar. |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, décima terceira revisão.** `prompts.md` §8.7 ponto 9: o apóstrofo de um nome da base casa como no texto; as regras que contam palavras contam o apóstrofo como separador e o hífen como junção de uma palavra composta ("à beira-mar" é português); um concelho com ficha que também é palavra comum só conta escrito como nome; uma marca vista só como pedaço de um concelho composto é o lugar. Sem chaves novas. | Tracker: `marcas-conhecidas.ts` (#1114). |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, décima segunda revisão.** `prompts.md` §8.7 ponto 9: a cabeça de um nome nunca cai (só quando o parêntese é o domínio dela); um concelho é aceite na camada do dicionário mas não é palavra comum dentro de um nome da base, e uma marca com o nome de um concelho conta salvo num complemento de lugar; uma palavra sem género que se leia não concorda com o tipo. Sem chaves novas. | Tracker: `nomes.ts`, `marcas-conhecidas.ts` (#1114). |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, décima primeira revisão.** `prompts.md` §8.7 ponto 9: os 308 concelhos de Portugal (CAOP da DGT) são nomes de lugar; um nome da base só é todo genérico com adjetivos de lista, palavras do dicionário que concordam com o tipo, e "de" seguido só de lugar ou especialidade (a terminação não decide); uma parte de nome que é só descritor não é marca, e os setores do Radar, os estudos e os testes também não; em inglês, "a"/"an" num lado não isentam a curada tipo + of + lugar. Sem chaves novas. | Tracker: `nomes.ts`, `marcas-conhecidas.ts`, `concelhos.ts` (#1114). |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, décima revisão.** `prompts.md` §8.7 ponto 9: os nomes da base comparam-se com o tokenizador do texto (hífen, apóstrofo, "Dr.", acrónimo entre parênteses); um nome da base que começa por um tipo e é todo genérico (adjetivo, gentílico, lugar, especialidade do serviço) também é descrição, e o indefinido verdadeiro e o descritor que governa o tipo isentam-no; com outra palavra é um nome próprio e conta sempre; só o indefinido verdadeiro isenta tipo + de + lugar; uma curada só é descrição com todas as palavras genéricas. Sem chaves novas. | Tracker: `nomes.ts`, `marcas-conhecidas.ts` (#1114). |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, nona revisão.** `prompts.md` §8.7 ponto 9: um nome da base que começa por um tipo é uma sequência fixa e conta em qualquer caixa e posição, também no `rationale`, salvo "tipo + adjetivos" e "tipo + de + lugar" governado por um descritor; o tipo em maiúscula a meio da frase é um nome; "Crédito Agrícola" e "Universo Crédito" saem das ambíguas. Sem chaves novas. | Tracker: `nomes.ts`, `marcas-conhecidas.ts` (#1114). |
| 2026-11-19 | **Contrato 18: a verificação com a ficha vazia, oitava revisão.** `prompts.md` §8.7 ponto 9: "tipo + de/of + lugar" volta a ser só cidade ou país concreto, com a frase que descreve (superlativo, demonstrativo, possessivo, pergunta, "para/com" a seguir) a passar; os nomes por extenso são sequências fixas da lista curada; as marcas curadas que são expressões comuns contam só escritas como nome ou num lado de comparação; a geografia e os sufixos de domínio não fazem de uma marca a do cliente. Sem chaves novas. | Tracker: `nomes.ts`, `marcas-conhecidas.ts`, `nomes-pelo-modelo.ts` (#1114). |
| 2026-11-20 | **Contrato 21: os tipos, as sete portas e o que nunca entra (rascunho; as duas revogações aprovadas pelo founder a 20 Nov 2026).** `business_opportunities.md` § 1 reescrita: uma oportunidade é um grupo de clientes com procura medida que a marca pode ganhar; dez famílias de `tipo` (`mercado`, `oferta`, `canal`, `produto_tecnico`, `concorrencia`, `tempo`, `parcerias`, `reputacao`, `dados_e_conteudo`, `outro`), com exemplos ilustrativos e não uma lista fechada, agentes de IA incluídos em `canal`; quatro portas que fecham (muda a quem, o quê, onde ou quando a marca vende; grupo nomeado; procura com fonte; direito de ganhar) e três que se dizem sempre, aceitando «não medido ainda» (quem ganha hoje, tamanho, o que a desmentia); exclusões; os sete cartões da destaque.ai de 16 Nov como exemplos resolvidos; ações comerciais; o uso de IA no setor deixa de ser a primeira oportunidade. Dois campos novos e opcionais em cada item: `tipo` (uma das chaves da tabela «### Os tipos de oportunidade», lida pelo Tracker pela primeira coluna; `outro` quando nenhuma serve) e `refutacao` (texto, `{pt, en, fr}` no destino `cliente`). | Compatível nos dois sentidos: o Tracker ignora campos que não conhece (no relatório ficam gravados, no ecrã do cliente o `cartaoDoItem` deixa-os de fora). Para os mostrar: `tipo` e `refutacao` em `CAMPOS_DO_CARTAO`, no tipo `OportunidadeDeNegocio` e na leitura; o capítulo 07 passa a mostrar o bloco do mercado (`ia_no_setor`) também quando há oportunidades, e o «porque e agora» do capítulo 09 deixa de ler a primeira oportunidade. O pedido pode trazer `procura`, `voz_do_cliente`, `comunidade` e `negocio`, que a referência usa quando vêm. **E a passagem para o plano:** a task devolve `para_o_plano[]` (o que tem prova e ações mas não é oportunidade); o Tracker guarda-o e entrega-o ao `generate_opportunities` seguinte do mesmo cliente em `context.do_negocio[]` (cada um com `id`), e o plano devolve `do_negocio[]` com `{id, destino}`: `acao` (cada ação nova leva o `id` em `de_negocio`), `coberta` com `accao` (o id da ação aberta do plano) ou `descartada` com `motivo` (`gap_action_mapping.md` § "O que chega das oportunidades de negócio"). Sem o Tracker, `para_o_plano` é ignorado sem erro. `gap_action_mapping.md` ganha também a regra da prova (por dimensão, com um ativo por ação), sem campos novos. |
| 2026-11-19 | **Contrato 22 (o texto do capítulo 09) criado.** `references/proposal_writing.md`: o «Porque acontece», a frase de posicionamento e o estacionamento coberto do capítulo 09 do relatório do prospect (fase 3 do desenho de 14 Nov 2026), de onde vem cada número, as três línguas e o que é proibido. | Tracker: task `proposal_writing` da Routine, coluna `prospect_reports.proposal_writing` (0192), porta `escritoDoCerebro`. Compatível nos dois sentidos: sem texto gravado, o capítulo 09 sai como na fase 2 (os blocos só aparecem com texto). |
| 2026-11-13 | **Contrato 21: `titulo_curto` e `legenda` no destino `cliente`.** `business_opportunities.md` § 7: o título de uma linha (até 70 caracteres, sem números) e a legenda curta do número (até 60), nas três línguas, para a lista do ecrã redesenhado. | Tracker: a lista mostra os curtos e o detalhe o `titulo` longo. Compatível nos dois sentidos: sem os curtos, o ecrã usa o `titulo` cortado e a `nota`; acima do tecto, o servidor deita fora só esse campo. |
| 2026-11-12 | **Contrato 21 estendido: o destino `cliente`.** `business_opportunities.md` § 7 (o ecrã «Oportunidades de negócio» do cliente, atualizado todas as semanas: ids das perguntas e da proposta de valor, identidade entre semanas, três línguas) e `gap_action_mapping.md` § "De uma oportunidade de negócio a ações" (task `plan_business_opportunity`; proposta por publicar dá a primeira ação, decisão do founder). | Tracker: tabela `business_opportunities` por cliente, task nova, ecrã novo. Compatível nos dois sentidos: sem `destino`, é o relatório de sempre. O Tracker só manda `destino: "cliente"` a clientes com o módulo ligado, e o módulo só liga quando o founder publicar a chave no back-office; esta skill tem de estar no `main` antes disso. |
| 2026-11-11 | **Contrato 21 (as oportunidades de negócio) criado.** `references/business_opportunities.md`: o que conta como oportunidade de negócio, onde procurar por tipo de fonte, a forma e o que é proibido. | Tracker: task `business_opportunities` da Routine, coluna `prospect_reports.business_opportunities`, capítulo 07 do relatório do prospect. |

Adicionar entry sempre que algum contrato mudar.
