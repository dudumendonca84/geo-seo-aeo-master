# destaque.ai audit history

## Formato

Cada execução produz uma entrada datada com:
- Score global delta vs. semana anterior
- Score por categoria delta
- Items movidos para DONE esta semana
- Items novos detectados
- Mudanças material observadas (regressões, melhorias)

## Entradas

### 2026-12-14: Vigésima primeira execução (vs. 7 dez; décima quarta semana consecutiva sem hiato)

**Score global:** 76,1/100 (76 arredondado). **Δ vs. 7 dez: +0,6.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 91 | 0 |
| Performance / CWV | 67 | +2 |
| SEO On-Page | 95 | 0 |
| Schema | 98 | +1 |
| Imagens | 76 | 0 |
| GEO técnica | 95 | 0 |
| Conteúdo & topical authority | 99 | 0 |
| Entidade | 82 | +1 |
| Autoridade & PR | 56 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 78 | +3 |
| Medição | 39 | 0 |

**Items movidos para DONE:** 1: STRATEGIC P2 "Schema declara alcance (ES/EN/pt-BR) que o site não cobre" (13 jul; o site publicou `/es`, `/fr` e `/br`, #296–#302). **Candidatos a DONE:** redireccionamento por país (7 testes sem redireccionamento; falta IP europeu real) e Gemini `402` (3.ª semana ausente; falta confirmação de recarga automática).

**Items novos:** 4: TECH/GEO P2 (59 de 234 URLs sem `lastmod`; `llms.txt` com 12 `/es` e 0 `/fr`/`/br`; absorve o item P3 das 4 legais `/en`), ENTITY P2 (reclamar o perfil no Business Hub do ChatGPT por DNS), STRATEGIC P3 (Messagency à frente em GD7; Reach AI em GD5), MEASUREMENT P3 (cron `ops-health` com timeout de 60 s). **Actualizados:** Search Console (2.ª semana sem números; API com `scope: generativeAi` desde 9 dez e GA4 desde 10 dez), `/radar/mes/2026-11` (2.ª semana fora do sitemap), Clutch/Sortlist (4.ª semana), `/radar` (2,30 MB → 662.649 B, alvo 500 KB), NAP (5.ª semana, agora em cinco línguas), Wikidata (ORCID e 10 DOIs do fundador como base), Gemini.

**Mudanças materiais:**
- Site: 41 deploys, 12 de produção `READY` (#290, #296–#306), 1 pré-visualização `ERROR` corrigida. Espanhol, francês e português do Brasil publicados com páginas legais e `hreflang` recíproco; assinatura do autor em todos os estudos e página `/autor/eduardo-mendonca` (`ProfilePage`, ORCID, 10 DOIs Zenodo). Sitemap 177 → 234; `llms.txt` 48.863 → 52.194 B; `/radar` 2.300.831 → 662.649 B; TTFB mediana 262 → 383 ms (edge `iad1`, cache HIT, dentro do ruído); HTML 175.033 → 179.687 B.
- Erros: `destaque-ai` 0 grupos (2.ª semana); Tracker 5 → 2 (DataForSEO 14, `ops-health` 2); Supabase, `/api/brain/jobs`, Radar, Gemini, DeepSeek, Claude, Perplexity a 0.
- Prompt-test (32 prompts + LR1, LR2 + E1, E2, proxy `WebSearch`, 08:10:06–08:10:44 UTC): 7/32 (22%), fixos 7/22 (32%), iguais a 7 dez. GD 5/8 (GD3, GD5, GD6, GD7, GD8), V 2/5 (V1, V5), GP 0/9 (11.ª semana), LR 0/2, rotativos 0/10 (GE1, GE6, DC3, DC4, DC6, FS3, FS7, LR4, PC3, PC4; 9 em PT-BR, 0 `.pt` em 175 ligações). 1.ª em GD3, GD5, GD6, GD8, V1, V5 (passa a Semantika em V1 e a AISO Hub em GD8); 2.ª em GD7 atrás da Messagency. Fonte sempre Clutch/Sortlist; nenhuma página própria em 36 pesquisas (22.ª semana). E2 reconhece a empresa (2.ª semana); E1 nada. Sem menção negativa ou alucinada; "consultora pequena" (V5) sem fonte e a especulação de E1 ("may be a Portuguese or Brazilian media or marketing product") registadas, protocolo de crise não accionado. Desambiguação: GD1 (geoespacial), GD2 (consultoria de IA geral), LR1 (auditoria financeira), LR2 (operador económico autorizado), V3 (outsourcing de software), V4 (sem consultor de GEO).
- Mercado: API do Search Console com dados de IA (9 dez, alerta do fundador); métricas de IA no GA4 (10 dez); Quality Rater Guidelines (10 dez); Business Hub do ChatGPT com verificação por domínio; GPT-6.3 Astra (11 dez, não default); escrita paga na cache do Gemini 4 a partir de 12 jan 2027; estudo da Ahrefs sobre citações no ChatGPT (8 dez); spam update de dezembro concluído a 9 dez, core de dezembro ainda sem início confirmado.
- models.md: verificação leve (7 dias desde 7 dez; Tier 1 lido directamente); nenhum default mudou.
- Não verificável: PSI (`429`, 7.ª semana), Wikidata (`429`), Knowledge Panel, cartão de navegação do AI Mode, Business Hub, GBP, Bing Places, pai.pt, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-12-07: Vigésima execução (vs. 30 nov; décima terceira semana consecutiva sem hiato)

**Score global:** 75,5/100 (76 arredondado). **Δ vs. 30 nov: +0,6.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 91 | +1 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 97 | +1 |
| Imagens | 76 | 0 |
| GEO técnica | 95 | 0 |
| Conteúdo & topical authority | 99 | +1 |
| Entidade | 81 | +1 |
| Autoridade & PR | 56 | +1 |
| Social | 37 | 0 |
| E-E-A-T | 75 | +1 |
| Medição | 39 | +1 |

**Items movidos para DONE:** 2: TECH P1 "Radar com timeouts de 300 s no site e no Tracker" (30 nov; 0 timeouts em `/radar*` e `/api/public/radar*` em 7 dias, sem correcção identificada nos commits) e MEASUREMENT P1 "fan-out da auditoria semanal falha" (16 nov; ausente com uma auditoria a correr a 30 nov, critério cumprido). **Candidato a DONE:** Gemini `402` (2.ª semana ausente; o item onde vive só fecha quando o DataForSEO também parar).

**Items novos:** 3: MEASUREMENT P1 (ler os relatórios novos do Search Console, cliques e quota em respostas de IA, 1 dez), TECH/GEO P2 (`/radar/mes/2026-11` fora do sitemap e do `llms.txt`; `/engenharia-de-perguntas` fora do `llms.txt`), CONTENT P2 (botão "Adicionar aos favoritos" da Google no blog e nos estudos, mais o artigo sobre os relatórios do Search Console). **Actualizados:** Clutch/Sortlist (3.ª semana; V5 usa "pouco histórico" contra a empresa; E2 cita "cerca de 10 membros" do Sortlist), concorrentes (Semantika à frente em V1 e V2), `/radar` (2,30 MB, igual; arquivo de novembro com o mesmo peso), DataForSEO (11 → 15), imprensa (+1: Briefing), lacunas PT-PT (PC1 em USD, PC2 via Zaask, DC5 sem comparação), NAP (4.ª semana), `lastmod` `/en` (2.ª semana), Periscopy (E1 0; E2 resolve pela primeira vez).

**Mudanças materiais:**
- Site: 3 deploys de produção `READY` (#293–#295, 6 dez), contra 30 na semana anterior; 3 pré-visualizações `ERROR` e 10 canceladas no ramo do estudo, nenhuma em produção. Estudo "Os invisíveis: o comércio local nas respostas da IA" (7 páginas, 20 cidades, `Dataset`/`DataDownload`, `/datasets`); Briefing em `/imprensa` (18 peças). Sitemap 170 → 177 (`lastmod` 6 dez); `llms.txt` 47.051 → 48.863 B; TTFB mediana 296 → 262 ms (edge `iad1`, cache HIT); HTML 174.999 → 175.033 B; `/radar` 2.300.831 B (igual).
- Erros: `destaque-ai` 8 → 0 grupos; Tracker 6 → 5 (DataForSEO 15, Supabase `refresh_token_not_found` 2, `/api/brain/jobs` 1 timeout, 2 abortados no lote de 30 nov); Radar, fan-out, Gemini, DeepSeek, Claude, Perplexity a 0.
- Prompt-test (32 prompts + LR1, LR2 + E1, E2, proxy `WebSearch`, 08:09:33–08:09:50 UTC): 7/32 (22%); fixos 7/22 (32%) contra 6/22. GD 4/8 (GD3, GD5, GD6, GD8; GD6 volta), V 3/5 (V1, V2, V5), GP 0/9 (10.ª semana), LR 0/2, rotativos 0/10 (GE2, GE4, GE5, DC2, DC5, FS1, FS2, FS4, PC1, PC2). Fonte sempre Clutch/Sortlist; nenhuma página própria em 36 pesquisas (21.ª semana). E2 encontra a empresa pela primeira vez. Sem menção negativa ou alucinada; reservas "pouco histórico" (GD3) e "pouco histórico para um processo de M&A" (V5), ambas verdadeiras. Protocolo de crise não accionado. Desambiguação: GD2 (consultoria de IA geral), GD7 (geoespacial), LR1 (geotecnia), LR2 (operador económico autorizado), V3 (outsourcing de software), V4 ("geolocalização").
- Mercado: Search Console com cliques/CTR do AIO e AI Mode e grupos de consultas (1 dez, alerta do fundador); Favoritos da Google; cartão de navegação do AI Mode nas pesquisas por marca; `429` no `robots.txt` tratado como `5xx`; unidades do DMA no AIO/AI Mode no EEE; Sonnet 5 marcado "Legacy".
- models.md: verificação leve (7 dias desde 30 nov; Tier 1 lido directamente, todas 200); nenhum default mudou.
- Não verificável: PSI (429), Wikidata (limite de pedidos), Knowledge Panel, cartão de navegação do AI Mode, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-11-30: Décima nona execução (vs. 23 nov; décima segunda semana consecutiva sem hiato)

**Score global:** 74,9/100 (75 arredondado). **Δ vs. 23 nov: +0,2.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 90 | −1 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 96 | +1 |
| Imagens | 76 | 0 |
| GEO técnica | 95 | 0 |
| Conteúdo & topical authority | 98 | 0 |
| Entidade | 80 | 0 |
| Autoridade & PR | 55 | +2 |
| Social | 37 | 0 |
| E-E-A-T | 74 | +1 |
| Medição | 38 | 0 |

**Items movidos para DONE:** 1: TECH "4 builds de produção em ERROR em 20" (16 nov; 0 `ERROR` em 30 deploys de 23 a 29 nov, depois de 6 em 34). **Candidatos a DONE:** Gemini `402` (ausente da janela 23 a 30 nov; não se fecha sem confirmação de recarga automática, pelo historial de fechos prematuros).

**Items novos:** 4: TECH P1 (Radar com timeouts de 300 s no site e no Tracker: 18 + 12 + 8 erros em `destaque-ai`, 66 timeouts e 23 utilizadores em `/api/public/radar`), TECH P3 (4 páginas legais `/en` sem `lastmod` no sitemap), TECH P3 (redireccionamento por país: excluir robôs antes de publicar es/fr/br), CONTENT P2 (peça PT-PT sobre a doc da Google de 24 nov: como o AIO e o AI Mode escolhem links; Google-Extended). **Actualizados:** `/radar` 1,31 → 2,30 MB (sobe a P2); Clutch/Sortlist (GD5 já diz "sem avaliações"); Wikidata (verificado: sem item); imprensa (+4 peças); concorrentes (AISO Hub à frente em GD8); fan-out (1 ocorrência, sem `Invalid body`); DataForSEO (46 → 11); NAP (3.ª semana).

**Mudanças materiais:**
- Site: 30 deploys `READY` (#261–#291), 0 `ERROR`. Inglês reescrito em 5 lotes com trava no build; erros factuais corrigidos nas duas línguas; páginas legais EN; estrutura de cinco línguas e redireccionamento por país (não observado dos EUA nem com Googlebot); `Organization.logo` quadrado; Radar só mensal com arquivo `/radar/mes/2026-10`; `/imprensa` 13 → 17 peças. Sitemap 165 → 170 (`lastmod` 28 nov; 4 URLs sem `lastmod`); `llms.txt` 46.753 → 47.051 B; TTFB mediana 551 → 296 ms (edge `iad1`, cache HIT); HTML 170.090 → 174.999 B; `/radar` 1.309.400 → 2.300.831 B.
- Erros: `destaque-ai` 0 → 8 grupos (Radar: 18 timeouts de 300 s, 23 a 25 nov; leituras falhadas com fallback para cache, incluindo o `llms.txt`); Tracker 7 → 6 grupos (`/api/public/radar` 66 timeouts, 23 utilizadores; DataForSEO 11; Claude 4 timeouts; Perplexity 3 `429`; fan-out 1; Gemini 0).
- Prompt-test (32 prompts + LR1, LR2 + entidade + imprensa, proxy `WebSearch`, 08:10:15–08:10:37 UTC): 6/32 (19%); fixos 6/22 (27%) contra 8/22. GD 3/8 (GD3, GD5, GD8; saem GD1, GD6, GD7), V 3/5 (V1, V2, V5; V2 volta), GP 0/9, LR 0/2, rotativos 0/10 (DC1, GE1, GE3, DC3, LR3, LR4, FS5, FS6, FS7, PC4). Fonte sempre Clutch/Sortlist; nenhuma página própria em 36 pesquisas. Sem menção negativa ou alucinada ("fundada em 2025" correcto); reservas "histórico curto" (GD3) e "sem avaliações" no Sortlist (GD5). Protocolo de crise não accionado. Desambiguação: GD6, GD7 (geoespacial), V4 (geotecnia), LR1 (auditoria financeira), LR2 (AEO alfandegário), GE3 (auditoria de sistemas de IA), E2 ("Destaques" do Google Notícias). DC1 (branded contra AppLabx): nada encontrado sobre nenhuma das duas.
- Entidade: Wikidata respondeu (primeira vez desde 2 nov): zero itens para "destaque.ai" e "Periscopy".
- Mercado: core update de novembro concluído a 24 nov; dezembro pré-anunciado sem data; doc da Google sobre atribuição no AIO/AI Mode e Google-Extended (24 nov); Salesforce Palmata; Ahrefs França −24,4% de CTR com AIO.
- models.md: refresh feito (10 dias desde 20 nov), leitura directa das fontes Tier 1; nenhum default mudou.
- Não verificável: PSI (429), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-11-23: Décima oitava execução (vs. 16 nov; décima primeira semana consecutiva sem hiato)

**Score global:** 74,7/100 (75 arredondado). **Δ vs. 16 nov: +0,5.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 91 | +1 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 95 | +1 |
| Imagens | 76 | 0 |
| GEO técnica | 95 | +1 |
| Conteúdo & topical authority | 98 | 0 |
| Entidade | 80 | 0 |
| Autoridade & PR | 53 | +1 |
| Social | 37 | 0 |
| E-E-A-T | 73 | 0 |
| Medição | 38 | +2 |

**Items movidos para DONE:** 2: MEASUREMENT "Tracker mede `gemini-3.5-flash`" (16 nov; linha `gemini` passou a `gemini-4-hydrogen` a 17 nov, #200 do repo do skill) e TECH/GEO "/radar fora do sitemap e do llms.txt" (19 out; 17 URLs do Radar no sitemap e `/radar` no `llms.txt`, #249 e #257). **Candidatos a DONE:** fan-out da auditoria semanal e DeepSeek, ambos ausentes da janela.

**Items novos:** 3: STRATEGIC P1 (Clutch e Sortlist ainda descrevem "consultora de GEO", não a agência de 10 nov), CONTENT/STRATEGIC P2 (anúncios nos AI Overviews do Bing abertos em Portugal: artigo e verificação), TECH P3 (`/en/radar` 404 e `/radar` com 1,31 MB). **Actualizados:** Gemini sem saldo (agora no Hydrogen, 42 a 20 nov), DataForSEO (248 → 46), builds `ERROR` (+2), imprensa (3 peças verificadas na origem), NAP, GD4 (3.ª semana).

**Mudanças materiais:**
- Site: 12 deploys `READY` (#249–#260) e 2 `ERROR` repetidos. Radar no sitemap e no `llms.txt`; `FAQPage` só com o visível; `og:image:alt`; `lastmod` em todo o sitemap; fontes próprias; menu "Por cidade"; blog EN com slugs ingleses e `308`; "doze motores"; `/index.md` no header `Link`. Sitemap 148 → 165 (`lastmod` 19 nov); `llms.txt` 43.236 → 46.753 B; TTFB mediana 395 → 551 ms (edge `iad1`, cache HIT); HTML 159.294 → 170.090 B; `/radar` 1.072.517 → 1.309.400 B.
- Prompt-test (32 prompts + LR1, LR2 + entidade + imprensa, proxy `WebSearch`, 08:10–08:11 UTC): 8/32 (25%); fixos 8/22 (36%) contra 7/22. GD 6/8 (GD1 entra pela primeira vez, 3.º; GD6 e GD7 voltam), V 2/5 (V2 e V3 saem), GP 0/9, LR 0/2, rotativos 0/10 (GE2, GE4, GE6, DC2, DC4, DC6, FS2, FS3, PC1, PC3). Fonte sempre Clutch/Sortlist; nenhuma página própria em 36 pesquisas; FS3 não cita `/blog/relatorio-ai-performance-bing`. Sem menção negativa ou alucinada (os números do barómetro e do estudo SaaS citados em GD8 estão certos); reservas "empresa recente" (GD3) e "profissionais independentes" (GD6). Protocolo de crise não accionado. Desambiguação: LR1 (auditoria financeira), LR2 (AEO alfandegário), GD2 (consultoria de IA em geral), E2 ("Destaques" do Google Notícias).
- Medição: Tracker 41 → 7 grupos; Gemini `402` no Hydrogen 42; DataForSEO 46; timeouts 300 s 24; DeepSeek, fan-out, Mistral, Perplexity e Claude 0.
- Autoridade: Marketeer (2 set, 24 set) e Rádio Comercial verificadas na origem.
- Mercado: anúncios nos AI Overviews do Bing em todos os mercados excepto a China (19 nov); `Meta-WebIndexer` e `Amzn-SearchBot` documentados (cobertos pelo `*` do `robots.txt`); core update a fechar ~24 nov.
- models.md: sem refresh (última entrada 20 nov); nenhum default dos cinco motores obrigatórios mudou.
- Não verificável: PSI (429), Wikidata (limite de pedidos), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-11-16: Décima sétima execução (vs. 9 nov; décima semana consecutiva sem hiato)

**Score global:** 74,2/100 (74 arredondado). **Δ vs. 9 nov: +0,4.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 90 | +1 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 94 | +2 |
| Imagens | 76 | 0 |
| GEO técnica | 94 | +1 |
| Conteúdo & topical authority | 98 | +1 |
| Entidade | 80 | +1 |
| Autoridade & PR | 52 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 73 | +2 |
| Medição | 36 | −4 |

**Items movidos para DONE:** 2, ambos fechados por decisão do fundador de 10 nov (destaque.ai é a agência, o Periscopy é o software; #237, #238): ENTITY/STRATEGIC "convergência da descrição de entidade: consultoria, não software" (24 ago) e CONTENT "meta description de /sobre não reforça empresa de software" (7 set). **Candidatos que caíram:** Gemini (`402` a 10 nov) e DeepSeek (`429` por saldo a 14 nov) voltam a falhar; o item de 26 out continua aberto.

**Items novos:** 4: MEASUREMENT P1 (fan-out da auditoria semanal do Tracker falha: "9 de 9 lotes, Invalid body" e timeouts de 240 s, 11 a 16 nov), MEASUREMENT P1 (o Tracker mede `gemini-3.5-flash`; o AI Mode corre Gemini 4 Hydrogen desde 12 nov; decisão do fundador com prazo hoje), ENTITY P2 (NAP: "sedes em Lisboa e no Porto" no texto e no `llms.txt`, só Lisboa no JSON-LD), TECH P3 (4 builds de produção em `ERROR` em 20, todos repetidos com sucesso). **Actualizados:** conteúdo fintech (V4/LR3) e Bing AI Performance (FS3) publicados, por medir; `/radar` fora do sitemap (5.ª semana); DataForSEO/SerpApi (4.ª semana).

**Mudanças materiais:**
- Site: 16 deploys `READY` (#233–#248) e 4 `ERROR` repetidos. Reposicionamento "Tech Marketing Agency"; título "Agência SEO e de visibilidade no ChatGPT · destaque.ai"; `/agencia-geo` `301` → `/consultoria-geo-portugal`; 5 páginas novas com `Article` e autor `#fundador`; estudo Black Friday com `Dataset`. Sitemap 136 → 148 (`lastmod` 13 nov); `llms.txt` 38.023 → 43.236 B; TTFB mediana 215 → 395 ms (duas corridas frias, edge `iad1`); HTML 153.349 → 159.294 B.
- Prompt-test (32 prompts + LR1, LR2 + entidade + imprensa, proxy `WebSearch`, 08:11 UTC): 7/32 (22%); fixos 7/22 (32%) contra 8/22. GD 4/8 (GD4 volta; GD6 e GD7 saem), V 3/5 (V3 entra; V1 passa a só ligação), GP 0/9, LR 0/2, rotativos 0/10 (GE1, GE3, GE5, DC3, DC5, FS1, FS4, FS7, PC2, PC4). Fonte sempre Clutch/Sortlist; nenhuma página própria em 36 pesquisas. Sem menção negativa ou alucinada; reservas "é recente" e "consultoria pequena". Protocolo de crise não accionado. Desambiguação: "GEO" lido como geografia (GD6, V4, LR1) e "AEO" como alfândega (LR2).
- Medição: Gemini `402` 24, DeepSeek `429` por saldo ~30 grupos, DataForSEO 248 (última hoje 07:15 UTC), fan-out semanal 6; Mistral 0 (85 a 9 nov).
- Mercado: Gemini 4 Hydrogen default do AI Mode (12 nov); core update de novembro em curso (10 a ~24 nov), o que contamina qualquer leitura de efeito esta semana e a próxima.
- models.md: sem refresh (entradas de 13 e 16 nov).
- Não verificável: PSI (429), Wikidata para destaque.ai (limite de pedidos; Periscopy sem item), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-11-09: Décima sexta execução (vs. 2 nov; nona semana consecutiva sem hiato)

**Score global:** 73,8/100 (74 arredondado). **Δ vs. 2 nov: +0,3.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 89 | 0 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 92 | 0 |
| Imagens | 76 | 0 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | 0 |
| Entidade | 79 | 0 |
| Autoridade & PR | 52 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 71 | 0 |
| Medição | 40 | +4 |

**Items movidos para DONE:** 1: MEASUREMENT Anthropic sem saldo (14 dias sem erro, com lotes diários a correr; evidência indirecta). **Candidatos por confirmar:** Gemini e DeepSeek (sem `402` desde 29 out); Stripe webhook (ausente).

**Items novos:** 2: MEASUREMENT P3 (integração Microsoft Advertising, erros OAuth de 5 nov), STRATEGIC P2 (GD4 perdeu destaque.ai). **Reconfirmado:** DataForSEO/SerpApi (3.ª semana, P1), `/radar` fora do sitemap e do `llms.txt` (4.ª semana), verificação das peças de imprensa, dependência de Clutch/Sortlist.

**Mudanças materiais:**
- Prompt-test (32 prompts + LR1, LR2 + entidade + imprensa, proxy `WebSearch`): 8/32 (25%); fixos 8/22 (36%), igual a 2 nov. GD 5/8 (era 6/8; GD4 sai), V 3/5 (V1 passa de ligação a síntese), GP 0/9, LR 0/2, rotativos 0/10 (conjunto diferente do de 2 nov). Fonte sempre Clutch/Sortlist. Sem menção negativa ou alucinada; reserva "operação recente". Protocolo de crise não accionado.
- Site: TTFB mediana 353 → 215 ms; HTML 153.235 → 153.349 B; sitemap 135 → 136 (`/laboratorio/marcador-quorvintela`); `llms.txt` inalterado; 5 deploys `READY` (#228–#232); `/relatorio` raiz 404 (relatórios vivem em `/relatorio/…`).
- Medição: DataForSEO 187 erros, última 9 nov 07:07 UTC; Mistral 503/429 85; msads callback com erros de 5 nov.
- models.md: sem refresh (7 dias, não acima do limiar); news-feed sem modelos novos.
- Não verificável: PSI, Wikidata, Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-11-02: Décima quinta execução (vs. 26 out; oitava semana consecutiva sem hiato)

**Score global:** 73,5/100 (74 arredondado). **Δ vs. 26 out: +0,8.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 89 | 0 |
| Performance / CWV | 65 | 0 |
| SEO On-Page | 95 | 0 |
| Schema | 92 | 0 |
| Imagens | 76 | 0 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | 0 |
| Entidade | 79 | +1 |
| Autoridade & PR | 52 | +6 |
| Social | 37 | 0 |
| E-E-A-T | 71 | 0 |
| Medição | 36 | +2 |

**Items movidos para DONE:** 0. **Candidatos por confirmar:** Anthropic sem saldo (sem erro na janela de 26 out a 2 nov; última leitura 26 out 07:14 UTC; ausência não é prova); Stripe webhook (ausente).

**Items novos:** 3: STRATEGIC P1 (Bluesoft, revaliQ e AppLabx fora do peer set), ENTITY P1 (dependência de Clutch e Sortlist como únicas fontes das menções), MEASUREMENT P3 (Supabase Auth 429 em `/middleware`). **Reconfirmado:** MEASUREMENT DataForSEO/SerpApi (2.ª semana, P1), Gemini e DeepSeek (últimas 29 out), `/radar` fora do sitemap e do `llms.txt` (3.ª semana), BACKLINKS (verificação das peças, agora com quatro novas).

**Mudanças materiais:**
- Prompt-test (32 prompts + LR1, LR2 + entidade + imprensa, proxy `WebSearch`): destaque.ai na síntese em 9/32 (28%), contra 3/32; fixos 8/22 (36%), contra 3/22. GD3-8 6/8 (era 2/8). Origem passa a ser sobretudo o perfil Clutch; Sortlist em GD5, GD8, V2. GP1-9 0/9. GD1 ausente. Possível ruído do proxy; confirmar na semana seguinte.
- Sem menção negativa ou alucinada; reservas factuais ("fundada em 2025", "estrutura pequena"). Protocolo de crise não accionado.
- Site: TTFB mediana 241 → 353 ms (primeiras corridas com ligação fria; quentes 161-216 ms); HTML 153.412 → 153.235 B; sitemap 135; `llms.txt` inalterado; 8 deploys `READY` (#220–#227); `/imprensa` com Observador, Cidade FM, M80 e Smooth FM (declarado, não verificado na origem).
- Medição: DataForSEO e SerpApi ainda sem pesquisas a 2 nov; Mistral 429; Supabase Auth 429 isolado.
- models.md: refresh tentado (14 dias), sem alteração de linhas; news-feed sem modelos novos nem mudanças de preço Tier 1.
- Não verificável: PSI (429), Wikidata (429 na API), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-10-26: Décima quarta execução (vs. 19 out; sétima semana consecutiva sem hiato)

**Score global:** 72,8/100 (73 arredondado). **Δ vs. 19 out: +0,5.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 89 | 0 |
| Performance / CWV | 65 | −1 |
| SEO On-Page | 95 | 0 |
| Schema | 92 | 0 |
| Imagens | 76 | 0 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | 0 |
| Entidade | 78 | 0 |
| Autoridade & PR | 46 | +12 |
| Social | 37 | 0 |
| E-E-A-T | 71 | +1 |
| Medição | 34 | −6 |

**Items movidos para DONE:** 0. **Candidatos por confirmar na origem:** Stripe `tax_code`, Perplexity `402`/`429` (ausentes da janela de 7 dias; ausência não é prova). `Organization.description` parcialmente corrigida (item mantido, âmbito reduzido).

**Items novos:** 3: BACKLINKS P2 (verificar na origem a cobertura Lusa/Público de 22-24 out), MEASUREMENT P1 (DeepSeek sem saldo; SerpApi e DataForSEO sem pesquisas em simultâneo), MEASUREMENT P3 (Stripe webhook, 1 ocorrência). **Reconfirmado/escalado:** MEASUREMENT P0 Anthropic (4ª semana com registo, 26 out), Gemini (activo, 198 ocorrências), TECH/GEO `/radar` fora do sitemap e do `llms.txt` (2ª semana), BACKLINKS Tier-1 (reclassificado P3 → P2).

**Mudanças materiais:**
- Lote de 26 out (07:00–07:48 UTC): Anthropic, Gemini e DeepSeek sem saldo; SerpApi sem pesquisas e DataForSEO em erro; Mistral 429. Seis motores com leitura incompleta. Notificação enviada.
- Imprensa: `/imprensa` passa a listar nove peças, entre elas Lusa (22 out) republicada por Rádio Comercial, SAPO e DN Madeira, Público Brasil (22 out) e O Antagonista (24 out). Lista do próprio site, não verificada nos meios; a pesquisa do proxy não as devolve.
- Prompt-test (32 prompts + entidade + imprensa, proxy `WebSearch`): destaque.ai em 3 (9%), todos em síntese (GD5, GD8, V2), sempre via Sortlist; nos 22 prompts fixos, 3/22, igual a 19, 12 e 5 out. Nenhuma menção negativa ou alucinada; protocolo de crise não accionado. Confusões de acrónimo (GEO geoespacial em GD6 e V4) e de nome (Periscopy/Periscope).
- Site: TTFB mediana 257 → 241 ms; HTML 124.812 → 153.412 B (+23%), Brotli 25.235 B; sitemap 133 → 135; `llms.txt` inalterado (38.023 B); 19 deploys de produção desde 19 out, todos `READY`; Engenharia de perguntas PT/EN, Radar com PDF e Mapa das empresas na home em produção.
- models.md: refresh não repetido (7 dias exactos desde a tentativa de 19 out); news-feed de 20-26 out sem modelos novos nem mudanças de preço Tier 1.
- Não verificável: PSI (429), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-10-19: Décima terceira execução (vs. 12 out; sexta semana consecutiva sem hiato)

**Score global:** 72,3/100 (72 arredondado). **Δ vs. 12 out: −0,3.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 89 | 0 |
| Performance / CWV | 66 | −1 |
| SEO On-Page | 95 | 0 |
| Schema | 92 | 0 |
| Imagens | 76 | 0 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | 0 |
| Entidade | 78 | 0 |
| Autoridade & PR | 34 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 70 | 0 |
| Medição | 40 | −2 |

**Items movidos para DONE:** 0. **Candidatos a DONE por confirmar na origem:** auth `refresh_token_not_found`, Stripe `tax_code`, DeepSeek sem saldo, Gemini (ausentes da janela de 7 dias; ausência não é prova); Perplexity `402`/`429` saiu do top-50 de erros.

**Items novos:** 2: TECH/GEO P2 (`/radar` fora do sitemap e do `llms.txt`; `/en/radar` 404), CONTENT P2 (lacunas PT-PT de 19 out). **Reconfirmado/escalado:** MEASUREMENT P0 Anthropic (3ª repetição: 16 e 19 out), MEASUREMENT P1 DataForSEO sem pesquisas (activo), SCHEMA `Organization.description` (5ª semana).

**Mudanças materiais:**
- Crédito Anthropic esgotado de novo (16 out 10:58 UTC; 19 out 07:00–07:11 UTC). Notificação enviada.
- DataForSEO "run out of searches" activo a 19 out: `google_aio` 29, `google_ai_mode` 19, `copilot/serpapi` 16.
- Prompt-test (32 prompts + entidade, proxy `WebSearch`): destaque.ai em 3 (9%), todos em síntese (GD5, GD8, V2), sempre via Sortlist; nos 22 prompts fixos, 3/22, igual a 12 e 5 out. Nenhuma menção negativa ou alucinada; protocolo de crise não accionado. Confusões de acrónimo (GEA, GEO geoespacial, "auditoria de IA" como compliance) e de nome (Periscopy/Periscope).
- Site: TTFB mediana 257 ms (igual); HTML 109.688 → 124.812 B (+14%), Brotli 22.613 B; sitemap 132 → 133; `llms.txt` 34.806 → 38.023 B; Radar `/radar`, Estúdio e correcções técnicas da auditoria de 14 out em produção; 2 deploys `ERROR` (#196, #201) ambos recuperados.
- models.md: tentativa de refresh (11 dias desde o último) sem confirmação Tier 1; nenhuma linha alterada.
- Não verificável: PSI (429), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-10-12: Décima segunda execução (vs. 5 out; quinta semana consecutiva sem hiato)

**Score global:** 72,5/100 (73 arredondado). **Δ vs. 5 out: 0.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 89 | +1 |
| Performance / CWV | 67 | +1 |
| SEO On-Page | 95 | 0 |
| Schema | 92 | −1 |
| Imagens | 76 | 0 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | 0 |
| Entidade | 78 | 0 |
| Autoridade & PR | 34 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 70 | 0 |
| Medição | 42 | −2 |

**Items movidos para DONE:** 0. **Candidatos a DONE por confirmar na origem:** auth `refresh_token_not_found`, Stripe `tax_code`, DeepSeek sem saldo, Gemini (ausentes da janela de 7 dias; ausência não é prova).

**Items novos:** 3: MEASUREMENT P1 (Perplexity `402` de 9 out), ENTITY P2 ("Periscopy" lido como "Periscope", entidade sem resultado), CONTENT P2 (formato citável PT-PT em falta para FS2/FS3/GE4/GP7-9). **Reconfirmado:** MEASUREMENT P0 Anthropic (repetido a 12 out), SCHEMA `Organization.description` (4ª semana).

**Mudanças materiais:**
- Crédito Anthropic esgotado outra vez no lote de 12 out (07:02–07:11 UTC), uma semana depois do primeiro aviso. Notificação enviada.
- Prompt-test (32 prompts + entidade, proxy `WebSearch`): destaque.ai em 3 (9%), 2 em síntese, sempre via Sortlist; nos 22 prompts fixos, 3/22 contra 3/22 a 5 out. Nenhuma menção negativa ou alucinada sobre a marca; protocolo de crise não accionado. Confusões sobre o acrónimo GEO (GD1, GD7, V3, V4) e sobre "Periscopy".
- Site: `content-encoding: br` confirmado por header; TTFB mediana 276 → 257 ms; sitemap 128 → 132 URLs; estudo do futebol e "Sites AI Native" publicados; artigo "O orçamento segue o clique" retirado a pedido do fundador (404).
- Não verificável: PSI (429), Knowledge Panel, GBP, Bing Places, GSC (com atraso reportado), GA4, BWT.

**Reconciliação playbooks:** sem edições.

---

### 2026-10-05: Décima primeira execução (vs. 28 set; quarta semana consecutiva sem hiato)

**Score global:** 73/100. **Δ vs. 28 set: +1.**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 88 | 0 |
| Performance / CWV | 66 | +4 |
| SEO On-Page | 95 | +1 |
| Schema | 93 | −1 |
| Imagens | 76 | +2 |
| GEO técnica | 93 | 0 |
| Conteúdo & topical authority | 97 | +1 |
| Entidade | 78 | 0 |
| Autoridade & PR | 34 | 0 |
| Social | 37 | 0 |
| E-E-A-T | 70 | 0 |
| Medição | 44 | +6 |

**Items movidos para DONE:** 1 (CONTENT: `/en` com menos cobertura de imagem: 14 `<img>` em PT e EN). **Candidatos a DONE por confirmar na origem (ausência de erro na janela de 7 dias, não prova):** Stripe `tax_code`, DeepSeek sem saldo; Gemini mantém a reserva de 21 set.

**Items reclassificados:** auth `refresh_token_not_found` de P0 para P1 (614 → 20 ocorrências).

**Items novos:** 3: MEASUREMENT P0 (crédito Anthropic esgotado no lote de 5 out), STRATEGIC/ENTITY P1 (única pegada em respostas de IA é o perfil Sortlist), SOCIAL P3 (seguidores LinkedIn 250 vs. 96).

**Mudanças materiais:**
- Prompt-test (34 prompts, proxy `WebSearch`): destaque.ai em 3 (9%), 2 em síntese, sempre via Sortlist; 0/9 em GP1-9; 0/10 nos rotativos. Não comparável directamente com 29% de 28 set (amostra diferente). Nenhuma menção negativa ou alucinada sobre a marca; protocolo de crise não accionado. Alucinação sobre o acrónimo ("Geographic Entity Optimization") em LR1.
- Site: redesign em produção (11 deploys, #168–#178), sitemap 89 → 128 URLs, TTFB mediana 414 → 276 ms, HTML 152.844 → 109.467 B.
- Não verificável: PSI (429), Knowledge Panel, GBP, Bing Places, GSC, GA4, BWT, Sortlist (403), `content-encoding` nos headers amostrados.

**Reconciliação playbooks:** sem edições.

---

### 2026-09-28: Décima execução (vs. 21 set: terceira semana consecutiva sem hiato, critério PROCESS cumprido)

**Score global:** 72/100 (Bom: pela primeira vez em 15 semanas, todas as 12 categorias têm pontuação real, nenhuma N/D). **Δ vs. 21 set: −2**, mas o número não é comparável de forma directa: a auditoria de 21 set mediou 11 categorias (Performance/CWV excluída por N/D); esta semana mediou 12, porque `curl` de saída funcionou pela primeira vez nesta série, permitindo TTFB real e retirando Performance/CWV do N/D permanente com um score médio (62/100) que por si só puxa a média para baixo.

**Score por categoria (delta vs. 21 set):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 88/100 | 0 |
| Performance / CWV | 62/100 | N/D→62 (primeiro score real) |
| SEO On-Page | 94/100 | 0 |
| Schema / dados estruturados | 94/100 | −1 |
| Otimização de imagens | 74/100 | 0 |
| GEO técnica | 93/100 | 0 |
| Conteúdo & topical authority | 96/100 | −2 |
| Entidade / brand foundation | 78/100 | −5 |
| Autoridade & digital PR | 34/100 | +4 |
| Sinais sociais & community | 37/100 | +2 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 38/100 | −12 |

**Nota sobre o Δ global de −2:** a maior parte da descida é aritmética (mudança de base de 11 para 12 categorias), não uma piora real generalizada. A parte que **é** real e preocupante está toda em Medição (−12): dois achados novos de alto volume no Tracker (`Invalid Refresh Token`, 614 ocorrências em dois dias, 7 utilizadores; falha de checkout Stripe por `tax_code` em falta, bloqueando literalmente uma venda do plano Pro/mês) e um item reaberto (Gemini: `RESOURCE_EXHAUSTED` reapareceu em 24 set, três dias depois de o item ter sido fechado DONE com uma reserva explícita de reabertura). Entidade desce (−5) por um achado que resolve uma ambiguidade mas piora o quadro prático: o QID Wikidata Q140043087 está confirmado inexistente (404 directo em `wikidata.org`), o que significa que não há nada para repor em `Organization.sameAs`, seria preciso construir um item novo de raiz. Conteúdo desce ligeiramente (−2) por uma cadência de deploy muito mais lenta esta semana (1 deploy novo vs. 6 na semana anterior). Do lado positivo: Autoridade & PR sobe (+4, segunda peça Marketeer confirmada) e Sinais sociais sobe (+2, LinkedIn confirmado activo com detalhe novo verificado directamente). Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 2. `PROCESS: Routine semanal saltou uma semana sem registo` (terceira execução consecutiva sem hiato, 14, 21, 28 set, cumpre finalmente o critério de verificação definido em 24 ago, depois de duas faltas e duas re-escaladas); `STRATEGIC: SEO Alive por classificar` (classificação concluída: concorrente internacional sediado em Andorra, vertical SaaS/facturação, sem presença física PT).

**Items reabertos esta semana:** 1. `MEASUREMENT: Tracker: crédito de API esgotado no Gemini` (fechado DONE a 21 set com reserva explícita "reabrir se reaparecer"; `RESOURCE_EXHAUSTED` reapareceu em 24 set, 60 ocorrências, 3 dias depois do fecho: a reserva aplicou-se).

**Items novos detectados:** 4 itens discretos novos: 2 P0/P1 de alto volume (MEASUREMENT: erro `Invalid Refresh Token`, 614 ocorrências em dois dias, 7 utilizadores; MEASUREMENT: checkout Stripe falha por `tax_code` em falta, bloqueia venda real), 1 P2 (MEASUREMENT: conta DeepSeek do Tracker sem saldo, falhas activas na manhã da própria auditoria), 1 P3 (SCHEMA: `Organization.description` nomeia só 5 motores, inconsistente com os "onze" do `llms.txt`). Mais 1 item P1 novo de conteúdo/estratégia (STRATEGIC: destaque.ai a 0/6 nos prompts de alto intent GP1-6, espaço inteiramente cedido a conteúdo brasileiro genérico). Adicionalmente, actualizações materiais a 5 items existentes: ENTITY/Wikidata (mistério resolvido: QID confirmado inexistente, acção muda de "confirmar e repor" para "decidir se se constrói de raiz"); STRATEGIC da colisão "GEO" (5º eixo confirmado, "Gestão de Estruturas Organizacionais", mesmo prompt `V3` pela 5ª vez com sentido diferente); STRATEGIC de Marco Gouveia (5ª+ semana seguida a dominar recomendações locais directas, deixa de ser "achado a confirmar"); MEASUREMENT do Perplexity (90 ocorrências nesta janela, sem sinal de resolução); MEASUREMENT do DataForSEO/Copilot/google_aio (mensagem de erro muda para "conta sem buscas", sugerindo quota literalmente esgotada, candidato a causa raiz comum entre as três assinaturas).

**Mudanças materiais observadas:**
- **Metodologia: `curl` de saída funcionou pela primeira vez em 15 semanas.** Permite TTFB real (mediana 414ms), fetch directo de HTML/JSON-LD/robots.txt/llms.txt/sitemap.xml, e uma tentativa directa (não intermediada) ao PageSpeed Insights, que revelou que o bloqueio é quota diária do Google, não da rede desta sessão. Não confirmado se é uma mudança permanente: a próxima execução confirma.
- **Teste multi-motor: a amostra mais completa desta série (32 prompts, 5 sub-agentes dedicados), pela primeira vez desde 13 jul.** Cumpre a recomendação pendente há duas execuções. Resultado: 9/31 prompts testáveis devolvem destaque.ai nalguma forma (29%), 5/31 (16%) com citação clara em síntese. Achado estrutural mais preocupante: **0/6 nos prompts de alto intent (GP1-6)**, o momento de compra mais quente, inteiramente cedido a conteúdo brasileiro genérico. 5º eixo de colisão do acrónimo "GEO" confirmado em V3. Zero menções negativas ou alucinadas em 32 pesquisas.
- **Medição: dois achados operacionais novos de volume alto, distintos de todas as falhas de fornecedor LLM/dados já vistas nesta série.** Um erro de autenticação (614 ocorrências, pode estar a expulsar utilizadores de sessões activas) e uma falha de checkout Stripe (bloqueia uma venda real, 4 utilizadores afectados num dia). Nenhum dos dois é uma falha de quota de fornecedor terceiro: são bugs/configuração do próprio produto.
- **Entidade: o item mais antigo desta série (Wikidata, 8 semanas em aberto) chega a uma resposta definitiva, ainda que não à resolução.** Confirmado por fetch directo que o QID nunca correspondeu (ou já não corresponde) a nenhum item válido: fecha a pergunta "foi deliberado ou acidental" (nenhum dos dois: o item simplesmente não existe para reclamar), mas abre um trabalho novo e maior (construir de raiz) em vez de um trabalho pequeno (repor um link).
- **Processo: terceira execução consecutiva sem hiato, item PROCESS fechado DONE pela primeira vez desde a escalada a P0 em 24 ago.**

**Reconciliação playbooks:** sem edições feitas nesta auditoria: nenhuma divergência nova identificada entre o comportamento medido esta semana e `engine_playbooks.md`.

---

### 2026-09-21: Nona execução (vs. 14 set: segunda semana consecutiva sem hiato)

**Score global:** 74/100 (Bom, em recuperação: 1 de 12 categorias N/D: Performance/CWV, 10ª semana). **Δ vs. 14 set: +2.**

**Score por categoria (delta vs. 14 set):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 88/100 | +1 |
| Performance / CWV | N/D | : |
| SEO On-Page | 94/100 | 0 |
| Schema / dados estruturados | 95/100 | 0 |
| Otimização de imagens | 74/100 | 0 |
| GEO técnica | 93/100 | +5 |
| Conteúdo & topical authority | 98/100 | +1 |
| Entidade / brand foundation | 83/100 | 0 |
| Autoridade & digital PR | 30/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 50/100 | +12 |

**Nota sobre o Δ global de +2:** reflecte com razoável fidelidade o que aconteceu esta semana, ao contrário de deltas anteriores que escondiam mais do que revelavam. Dois dos piores achados das duas últimas auditorias foram corrigidos, ambos com prova directa, não apenas ausência de sintoma: o `llms.txt` já não descreve `/en/about` como "consultancy" (deploy `#150`, produção 2026-09-14 14:43 UTC, cerca de cinco horas depois de a auditoria anterior terminar: o fix mais rápido observado nesta série), e o motor ChatGPT do Visibility Tracker, parado desde 11 set por um ID de modelo inválido e uma conta sem crédito, não regista nenhuma nova ocorrência na janela de 7 dias; o mesmo vale para o Gemini, sem crédito há onze semanas. GEO técnica sobe (+5) pelo primeiro achado; Medição sobe (+12) pelo segundo, mas de forma mista: o Perplexity, que devia ter beneficiado do mesmo ciclo de correcções, piora (429 sobe de 44/50 para 165 ocorrências, quase quatro vezes o volume), e o DataForSEO/`google_aio` continuam degradados, com volume a crescer (103 e 63 ocorrências respectivamente), sete semanas depois de identificados. Entidade não avança: `Organization.sameAs` continua sem o Wikidata perdido há sete semanas, sem pesquisa dedicada nova. Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 4. `GEO/ENTITY: llms.txt descreve /en/about como "consultancy"` (P0, aberto há 2 semanas, fix confirmado por fetch directo); `MEASUREMENT: Tracker: motor ChatGPT inoperacional` (P0, aberto há 1 semana, sem novas ocorrências em 7 dias, causa provável identificada com reserva); `MEASUREMENT: Tracker: crédito de API esgotado no Gemini` (P0, aberto há 11 semanas, o item mais lento a fechar-se de toda a série); `MEASUREMENT: Tracker: timeouts novos no Grok, bug de serialização numérica isolado` (P3, fechado por ausência de recorrência, não por correcção confirmada).

**Items novos detectados:** 1 item discreto novo (P3: bug isolado em `/settings`, `iniciaisDe()` chamada do servidor, sem recorrência desde 15 set). Adicionalmente, actualizações materiais a 4 items existentes: o item MEASUREMENT do Perplexity (piora, volume quase quadruplica, sobe de urgência dentro do mesmo P1); o item MEASUREMENT do DataForSEO (sobe de volta a P1, volume quase triplica, mais uma assinatura relacionada nova); o item STRATEGIC da colisão do acrónimo "GEO" (quarto eixo confirmado, desta vez com outsourcing/nearshoring de TI, e com o achado adicional de que o mesmo prompt `V3` colide com sentidos diferentes semana a semana); o item PROCESS (segunda execução consecutiva sem hiato, duas das 2-3 exigidas pelo critério de verificação).

**Mudanças materiais observadas:**
- **GEO técnica: o fix mais rápido de toda esta série.** O `llms.txt` foi corrigido no mesmo dia em que a auditoria anterior confirmou, com prova concreta (`DC1`), que a linha errada estava a alimentar uma resposta sintetizada real. Entre a confirmação (~09:20 UTC, 14 set) e o deploy de produção (14:43 UTC, mesmo dia) foram menos de seis horas.
- **Medição: duas recuperações reais, mas o quadro geral não é uma vitória simples.** ChatGPT e Gemini, os dois motores mais graves das duas auditorias anteriores, não registam nenhuma nova ocorrência de erro. O candidato a causa (deploy `#409` do Tracker, "Conta sem saldo é porta fechada, e o cartão volta a dizer o que falhou", 16 set) é plausível por descrição e por proximidade temporal, mas não confirmado por billing directo. Ao mesmo tempo, o Perplexity piora consideravelmente (quase 4×) e não parece ter beneficiado da mesma correcção: candidato a causa raiz distinta (limite de plano, não crédito esgotado).
- **Entidade: sétima semana sem progresso no Wikidata, desta vez por falta de tempo de auditoria, não por falta de decisão do founder confirmada.** Sem pesquisa dedicada nesta execução: o item permanece exactamente onde estava há uma semana.
- **Estratégico: a colisão do acrónimo "GEO" ganha um quarto eixo, e um padrão mais preocupante do que um quarto nome isolado.** O mesmo prompt (`V3`) devolveu sentidos diferentes de "GEO" em duas semanas consecutivas (Global Employer of Record há uma semana, outsourcing/nearshoring de TI genérico esta semana): a colisão não é estável, o que a torna mais difícil de mitigar com uma única correcção de conteúdo.
- **Processo: segunda execução consecutiva sem hiato.** Exactamente 7 dias depois de 14 set, que por sua vez tinha sido a primeira depois da escalada a P0. Duas das 2-3 execuções exigidas pelo critério de verificação: ainda não suficiente para fechar o item, mas já não é "primeiro sinal".
- **Metodologia: via de acesso técnico (Vercel MCP) reconfirmada fiável pela terceira semana**, apesar do bloqueio de rede geral desta sessão (confirmado contra `destaque.ai` e seis domínios de controlo externos, não específico ao domínio da auditada). O teste multi-motor desta semana usou uma amostra reduzida (6 prompts, sem sub-agentes dedicados) por gestão de tempo: cobertura menor do que semanas anteriores, registado como tal.

**Reconciliação playbooks:** sem edições feitas nesta auditoria: nenhuma divergência nova identificada entre o comportamento medido esta semana e `engine_playbooks.md`.

---

### 2026-09-14: Oitava execução (vs. 07 set: primeira semana consecutiva sem hiato desde a escalada do item PROCESS a P0)

**Score global:** 72/100 (Bom, com um recuo marginal que esconde movimento maior nos dois sentidos: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 07 set: −1.** Primeira execução exatamente 7 dias depois da anterior desde a escalada do item PROCESS.

**Score por categoria (delta vs. 07 set):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | 0 |
| Performance / CWV | N/D |: |
| SEO On-Page | 94/100 | −1 |
| Schema / dados estruturados | 95/100 | −3 |
| Otimização de imagens | 74/100 | −1 |
| GEO técnica | 88/100 | −3 |
| Conteúdo & topical authority | 97/100 | +1 |
| Entidade / brand foundation | 83/100 | −2 |
| Autoridade & digital PR | 30/100 | +10 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 38/100 | −12 |

**Nota sobre o Δ global de −1:** o número esconde o achado mais sério de toda a série até agora: o motor ChatGPT do Visibility Tracker está inoperacional desde 11 set por duas causas simultâneas e independentes (ID de modelo inválido `gpt-5.5-instant` + sem créditos OpenAI em `gpt-5.6-sol`, o modelo de produção), o que empurra Medição para −12. GEO técnica desce (−3) porque a correção do `llms.txt` sinalizada há 7 dias continua por aplicar, e esta semana confirma-se pela primeira vez que a linha errada está a alimentar uma resposta sintetizada real (`DC1`). Schema desce (−3) porque `Organization.sameAs` perdeu a entrada Wikidata (de 4 para 3), causa por confirmar. Entidade desce (−2) pela mesma razão mais uma superfície de confusão de marca alargada. Do lado positivo: Autoridade & PR sobe (+10) pela primeira citação de imprensa PT verificável em 9 semanas (Marketeer, 2 artigos sobre o estudo próprio "mapa das empresas de Portugal"); Conteúdo sobe (+1) com o `sitemap.xml` a crescer de 76 para 82 URLs. Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 0. Nenhum item do backlog atingiu confirmação suficiente para DONE: os dois fixes triviais sinalizados há 7 dias (`llms.txt`, meta description de `/sobre`) continuam por aplicar.

**Items novos detectados:** 5 itens discretos de backlog: 1 P0 (MEASUREMENT: motor ChatGPT do Tracker inoperacional por duas causas simultâneas), 2 P1 (MEASUREMENT: Perplexity com duas assinaturas de falha distintas; ENTITY/SCHEMA: `Organization.sameAs` perdeu a entrada Wikidata), 1 P3 (CONTENT: `/en` com menos cobertura de imagem do que a homepage PT), 1 P3 (MEASUREMENT: timeouts novos no Grok + bug de serialização numérica isolado). Adicionalmente, atualizações materiais a 8 items existentes: o item P0 do `llms.txt` (2ª semana em aberto, agora com evidência de impacto real via `DC1`); o item PROCESS (primeira semana consecutiva sem hiato, progresso parcial); o item BACKLINKS de zero cobertura Tier-1 (primeira citação de imprensa PT verificável, ainda que não Tier-1 proper); o item STRATEGIC de BE VISIBLE (reclassificado de par português a agência internacional); o item STRATEGIC de Marco Gouveia (pricing mais preciso, mais Francisco Paredes corrigido para Porto e SEO Alive como concorrente novo); o item ENTITY de destaque.ia.br (superfície alargada, mais dois nomes); o item STRATEGIC da colisão "GEO"/AEO (terceiro eixo de colisão confirmado: "Global Employer of Record"); os items MEASUREMENT de DataForSEO (volume a crescer) e Gemini (2ª janela consecutiva limpa).

**Mudanças materiais observadas:**
- **Produto: o motor ChatGPT do Visibility Tracker está inoperacional desde 11 set, por duas falhas que não têm relação uma com a outra.** Um ID de modelo inexistente (`gpt-5.5-instant`, 404) e uma conta OpenAI sem crédito no modelo de produção (`gpt-5.6-sol`, 429) falham em simultâneo: nenhum cliente recebe leitura real do ChatGPT desde essa data. É o achado mais grave desta série até agora precisamente por ser operacional, não de conteúdo: afeta o produto vivo, não apenas o site público.
- **GEO técnica: a correção mais barata da auditoria (15-30min) continua por aplicar 2ª semana, e agora tem prova de impacto real.** O teste multi-motor desta semana confirma que a linha desatualizada do `llms.txt` está a ser lida e repetida numa síntese de pesquisa real (`DC1`: "destaque.ai is a Generative Engine Optimization consultancy").
- **Entidade: `Organization.sameAs` perdeu a ligação ao Wikidata que estava confirmada há 5 semanas**, e a pesquisa desta semana não encontra nenhum item Wikidata ligado à destaque.ai ou a Eduardo Mendonça: pode ser correção deliberada (o QID nunca correspondeu) ou perda acidental; não decidível só pelo schema.
- **Autoridade & PR: primeira citação de imprensa portuguesa verificável em 9 semanas de tentativas.** A Marketeer construiu pelo menos dois artigos à volta do estudo próprio "mapa das empresas de Portugal", citando a métrica "share of recommendation" por nome. Não é Tier-1 per a definição desta metodologia, mas é a primeira prova externa de que os estudos próprios geram cobertura real.
- **Concorrência: reclassificação, não só reconfirmação.** BE VISIBLE deixa de ser lido como "par português direto": é agora uma agência internacional (Londres/Ostende/Lisboa/Cebu) com presença em Lisboa. Numa pesquisa branded direta contra este concorrente, a destaque.ai domina por completo (8 URLs próprios vs. zero). Francisco Paredes corrigido para Porto, não Lisboa. Concorrente novo: SEO Alive. Mais cinco nomes nunca antes vistos (AWISEE, SmartLinks, DivSync Digital, Digiton.ai, BeFound): o panorama competitivo continua a encher-se mais depressa do que a classificação formal consegue acompanhar.
- **Teste multi-motor: taxa de crédito desce (2/31, 6%, vs. 4/27, 15%, há 7 dias), mas com sinal explícito de instabilidade do método proxy**, não de regressão real: dois prompts que tinham dado crédito há 7 dias perderam também qualquer sinal de concorrência local, consistente com ruído de pesquisa semana-a-semana, não um padrão confirmado com um único ponto adicional. Terceira colisão de acrónimo "GEO" confirmada ("Global Employer of Record", RH/payroll), juntando-se às já conhecidas geodesia (PT) e "Authorized Economic Operator" (EN).

**Reconciliação playbooks:** sem edições feitas nesta auditoria: nenhuma divergência nova identificada entre o comportamento medido esta semana e `engine_playbooks.md`.

### 2026-09-07: Sétima execução (vs. 24 ago: a rotina voltou a saltar uma semana, 31 ago)

**Score global:** 73/100 (Bom, em melhoria marginal: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 24 ago: +1.** A comparação cobre duas semanas, não uma: não existe commit `audit: 2026-08-31 destaque.ai SINAL self-audit` - 2ª falta em 4 execuções (a 1ª foi 17 ago). O critério de verificação escrito na auditoria anterior ("as próximas 2-3 execuções sem hiato") falhou logo a seguir: o item PROCESS sobe a P0.

**Score por categoria (delta vs. 24 ago):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | 0 |
| Performance / CWV | N/D |: |
| SEO On-Page | 95/100 | +1 |
| Schema / dados estruturados | 98/100 | +1 |
| Otimização de imagens | 75/100 | +1 |
| GEO técnica | 91/100 | −3 |
| Conteúdo & topical authority | 96/100 | +1 |
| Entidade / brand foundation | 85/100 | +3 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 50/100 | +2 |

**Nota sobre o Δ global de +1:** esconde um movimento maior em ambas as direcções do que o número sugere. GEO técnica desce (−3) por um achado novo e concreto: o `llms.txt` descreve `/en/about` como "consultancy", contradizendo a própria página, que já diz "software company": a fonte mais provável do problema de convergência de descrição de entidade que este Routine acompanha desde 24 ago. Entidade sobe (+3) pelo estatuto confirmado de OpenAI Select Partner (com schema `ProgramMembership`) e pela confirmação externa do endereço físico completo da Tuasunt, Lda. Medição sobe ligeiramente (+2) apesar de mais grupos de erro no total (7 vs. 4): a composição mudou: o erro de campo da DataForSEO parece ter sido corrigido (fallback tratado para SerpApi em vez de crash), o Gemini não teve nova ocorrência na janela de 7 dias (não confirmado resolvido), mas surgiu um rate-limit novo no Mistral (104 ocorrências) e um bug de serialização React em `/prompts`. Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 0. Nenhum item do backlog atingiu confirmação suficiente para DONE: o item da DataForSEO desceu de P1 para P2 (assinatura de erro melhorada, mas exige duas confirmações seguidas antes de fechar, depois de ter sido marcado "resolvido" prematuramente em 10 ago) e permanece IN PROGRESS.

**Items novos detectados:** 6: 1 P0 (GEO/ENTITY: `llms.txt` descreve `/en/about` como "consultancy", achado de alta confiança e esforço mínimo), 1 P1 (STRATEGIC: BE VISIBLE, concorrente novo com sobreposição de ICP quase total), 1 P1 (MEASUREMENT: bug de serialização React em `/site`/`/prompts`), 1 P2 (MEASUREMENT: rate-limit novo no Mistral, 104 ocorrências), 1 P3 (STRATEGIC: colisão de "AEO" com "Authorized Economic Operator" em inglês), 1 P3 (CONTENT: meta description de `/sobre` não reforça "empresa de software"). Adicionalmente, o item PROCESS de 24 ago subiu de P1 para P0 (2ª falta confirmada) e o item STRATEGIC de Marco Gouveia foi reconfirmado pela 3ª auditoria seguida, agora incluindo Francisco Paredes como segundo consultor individual concorrente.

**Mudanças materiais observadas:**
- **Processo: 2ª falta de execução em 4 semanas, agora com padrão, não incidente.** Confirmado por comparação direta com a rotina `audit: source-intel` (correu normalmente nas mesmas semanas) e com a rotina diária (sem falhas visíveis): a falta é específica a este Routine.
- **Achado técnico mais accionável da semana: `llms.txt` desatualizado numa linha que a própria destaque.ai controla.** A descrição de `/en/about` em `llms.txt` ainda diz "consultancy"; a página real já diz "software company" desde a correção de 24 ago. Correção de 15-30 minutos, causa provável direta (não só correlação) do problema de convergência de entidade.
- **Concorrência: achado mais forte desde que este Routine começou a testar.** BE VISIBLE, com posicionamento e ICP quase idênticos aos da destaque.ai (B2B SaaS PT, seed a Series B), encontrado em duas pesquisas distintas. Marco Gouveia reconfirmado pela 3ª semana a vencer ou empatar em recomendações locais; Francisco Paredes junta-se como segundo concorrente-pessoa.
- **Teste multi-motor com metodologia mais modesta (27 pesquisas `WebSearch` diretas desta sessão, não sub-agentes dedicados) mas resultado comparável:** destaque.ai apareceu em 7/21 mandatórios (33%, igual a 24 ago), creditada em 3/21 (14%, sobe de 2/21). Achado novo: colisão de "AEO" com "Authorized Economic Operator" em inglês (`LR2`), distinta da já conhecida colisão de "GEO" com geodesia (reconfirmada pela 3ª vez em `GD6`). Zero alucinações, zero menções negativas: protocolo de crise não accionado.
- **Medição: composição de erros mudou, não a fila em si.** DataForSEO com assinatura de erro mais branda (fallback tratado); Gemini sem ocorrência na janela de 7 dias pela primeira vez em 9 semanas (não confirmado); Mistral com rate-limit novo (104 ocorrências, pico concentrado, não esgotamento sustido); bug de código novo (serialização React) em `/prompts`.
- **Produto: trabalho real nas duas semanas, incluindo uma correção de estilo da casa.** Estudo novo público ("mapa das empresas de Portugal", 616 respostas, 10 assistentes, dataset CC BY 4.0) com edição EN; estatuto OpenAI Select Partner confirmado e schematizado (`ProgramMembership`), e deliberadamente recolhido do herói para o rodapé: decisão de sobriedade editorial feita sem ser pedida; Acordo Ortográfico de 1990 aplicado de forma consistente; menu móvel reduzido de "parede de palavras" a 5 itens; paridade bilingue fechada em `/ai-ads` e `/comercio-agentico` (PT); a métrica "share of recommendation" (SoR) nomeada formalmente, distinta de "share of voice". Zero deploys de produção ao site principal desde 01 set: fim de um pico, não um hiato, mas a vigiar na próxima execução.

**Reconciliação playbooks:** sem divergências novas identificadas por esta auditoria: o mecanismo Peec.ai (ChatGPT também consulta a Google) e a separação indexação/AI-grounding do Bing, ambos relevantes a `engine_playbooks.md`, já tinham sido absorvidos pelo daily-agent nas suas próprias corridas (2026-09-04, 2026-09-06) antes desta execução chegar à secção 6b. Nenhuma edição adicional feita nesta auditoria.

### 2026-08-24: Sexta execução (vs. 10 ago: a rotina saltou 17 ago)

**Score global:** 72/100 (Bom, em melhoria real: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 10 ago: +3.** Primeira subida líquida em quatro execuções, mas a comparação é contra uma auditoria de há duas semanas: não existe commit `audit: 2026-08-17 destaque.ai SINAL self-audit` - ver novo item PROCESS.

**Score por categoria (delta vs. 10 ago):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | 0 |
| Performance / CWV | N/D |: |
| SEO On-Page | 94/100 | +1 |
| Schema / dados estruturados | 97/100 | +1 |
| Otimização de imagens | 74/100 | +2 |
| GEO técnica | 94/100 | +3 |
| Conteúdo & topical authority | 95/100 | +14 |
| Entidade / brand foundation | 82/100 | +3 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 48/100 | +13 |

**Nota sobre o Δ global de +3:** o número esconde tanto a maior melhoria já vista por este Routine numa única categoria (Conteúdo, +14: hiato editorial de três escaladas resolvido com 11 posts novos e duas páginas-pilar) como a persistência do problema mais barato de resolver de toda a auditoria (Gemini sem crédito, agora 9 semanas). Medição sobe +13 porque dois dos três motores com crédito esgotado (Perplexity, OpenAI) já não aparecem nos erros dos últimos 7 dias, parcialmente compensado por uma regressão confirmada na DataForSEO (o erro `language_name` que parecia resolvido em 10 ago voltou, 54 ocorrências). Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 2: "CONTENT: Cadência de publicação parada" (11 posts novos + 2 páginas-pilar, maior vaga editorial já vista); "GEO: llms.txt: falha de fetch não explicada" (confirmado esta semana que era limitação da ferramenta desta sessão, não do site: `llms.txt` funciona e é rico).

**Items novos detectados:** 4: 1 P1 (PROCESS: a rotina semanal saltou 17 ago sem registo do porquê, primeira vez desde a baseline de 13 jul), 1 P1 (STRATEGIC: um consultor individual, Marco Gouveia, venceu destaque.ai em 2 recomendações diretas no teste multi-motor, categoria de concorrente nova), 1 P1 (ENTITY/STRATEGIC: métrica nova de convergência de descrição de entidade por motor, baseline dia 1 mostra "consultoria" não "software" em Claude augmented PT e EN, cross-valida um problema que o founder já tinha visto e corrigido no próprio dia numa AI Overview da Google), 1 P2 (ENTITY: destaque.ia.br, empresa brasileira de nome quase idêntico, risco de confusão de marca detectado pela primeira vez em pesquisa EN). Adicionalmente, "MEASUREMENT: DataForSEO `language_name`" subiu de nota informal a P1 formal por regressão confirmada, e "STRATEGIC: colisão do termo GEO" foi reconfirmado pela 2ª auditoria consecutiva.

**Mudanças materiais observadas:**
- **Maior melhoria de conteúdo já vista por este Routine:** 11 posts novos (mais recente: ontem, 23 ago) e duas páginas-pilar novas (`/agencia-geo`, confronto software vs. agência; `/playbook`, o método publicado). O hiato de 26/28 dias, escalado três vezes seguidas, está resolvido por completo.
- **`llms.txt` confirmado a funcionar pela primeira vez em três execuções**: ficheiro rico, com secção EN própria e negociação de conteúdo em markdown documentada.
- **Correção proactiva de categorização no próprio dia:** o founder corrigiu o título por omissão da homepage/`/en` (de "com método" para "software de visibilidade em IA") às 07:58 UTC de hoje, em resposta direta a uma AI Overview da Google que descrevia destaque.ai como "consultoria". O teste multi-motor desta mesma auditoria, horas depois, confirma o mesmo problema em Claude augmented (PT e EN): não uma falha da correção (é esperado no dia 1), mas uma validação cruzada independente do problema. Métrica de convergência de descrição de entidade introduzida esta semana para acompanhar isto.
- **Teste multi-motor mais extenso já feito por este Routine (21 prompts, 3 sub-agentes frescos com `WebSearch`) revela o padrão estrutural central:** destaque.ai aparece nos resultados brutos de pesquisa em 7/21 prompts mas só sobrevive à síntese da resposta em 2/21: "citado sem ser recomendado" em 5 dos 7 casos onde aparece.
- **Concorrência nova:** Marco Gouveia (consultor individual, venceu destaque.ai em `LR1` e `V4`), Luso AI, Latigid, Digital Results, Somos6Digital: lista de candidatos a classificar formalmente cresce de 2 (AISO Hub, UniK SEO) para 6.
- **Regressão em Medição:** o erro `Invalid Field: 'language_name'` da DataForSEO, registado em 10 ago como "parece resolvido", regressou com 54 ocorrências desde 1 ago: a leitura de há duas semanas não se confirmou.
- **Recuperação parcial em Medição:** dos três motores com crédito de API esgotado (Gemini, Perplexity, OpenAI), dois já não aparecem nos erros dos últimos 7 dias. O Gemini continua exatamente onde estava: nona semana sem resolução, o item mais barato de toda a auditoria.
- **Novo sentinela de operação:** cron diário `ops-health` mergeado hoje no Tracker: verifica auditorias em falta, backlog, respostas mock e imprensa parada, envia email só quando algo está vermelho. Sem histórico ainda para avaliar se cumpre a promessa.
- **Processo:** a rotina semanal saltou 17 ago sem deixar registo: primeira vez desde a baseline. Todas as comparações desta entrada são, na prática, vs. há duas semanas.

**Reconciliação playbooks:** **1 edição feita**: bloco `grok` (PT e EN) em `engine_playbooks.md` corrigido: duas auditorias consecutivas do Visibility Tracker via `source_intelligence.md` (10 e 17 ago, mesmo nicho) mediram zero citações de x.com/twitter.com nas respostas do Grok, contradizendo a alavanca "peso invulgar a conversas no X": a "Como decide" passou a atribuir esse peso à documentação do fornecedor (não a facto observado próprio) e regista a contradição medida com fonte e datas; item novo em "Faz" recomenda não contar com o X como canal de citação garantido nesta categoria. A alavanca de manter presença no X não foi removida, só recontextualizada. Registado em `methodology-changelog.md` 2026-08-24. `node scripts/validate-skill-tables.mjs` verde antes do commit.

### 2026-08-10: Quinta execução

**Score global:** 69/100 (Bom, com lacunas de verificação que persistem: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 03 ago: 0.** Terceira semana seguida estável no número, por compensação, não por estagnação.

**Score por categoria (delta vs. 03 ago):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | 0 |
| Performance / CWV | N/D |: |
| SEO On-Page | 93/100 | 0 |
| Schema / dados estruturados | 96/100 | 0 |
| Otimização de imagens | 72/100 | 0 |
| GEO técnica | 91/100 | 0 |
| Conteúdo & topical authority | 81/100 | −4 |
| Entidade / brand foundation | 79/100 | +2 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 35/100 | −3 |

**Nota sobre o Δ global de 0:** Entidade sobe (+2) por reconfirmação direta do `Organization.sameAs` no JSON-LD da homepage e pela descoberta do `Person` do fundador (Eduardo Mendonça, `sameAs` LinkedIn): sinal de E-E-A-T/entidade que as quatro execuções anteriores não tinham registado explicitamente. Conteúdo desce (−4) porque o hiato editorial, já escalado há uma semana, chega a 26/28 dias sem resposta de nenhum tipo. Medição desce (−3): o incidente agudo da semana passada (quota SerpApi) parece resolvido, mas foi substituído por algo mais crónico: créditos de API esgotados em Gemini (7+ semanas), Perplexity e OpenAI, parcialmente compensado por uma vaga de correções de segurança de qualidade real no Tracker (#299-#302) que não move esta métrica mas é um sinal positivo genuíno noutro eixo. Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 0. Nenhum item do backlog atingiu resolução confirmada nesta execução: o incidente de quota SerpApi/DataForSEO de 03 ago desceu de P0 para P1 e passou a IN PROGRESS (sintoma agudo não recorreu, mas DataForSEO continua instável por outra via) sem ser marcado DONE.

**Items novos detectados:** 5: 1 P0 (MEASUREMENT: créditos de API esgotados em Gemini/Perplexity/OpenAI, o Gemini há mais de 7 semanas), 1 P1 (TECH: Performance/CWV sem dado há 5 semanas, formalizado como item de backlog pela primeira vez após a via alternativa de Horizonte 1 ter sido confirmada desligada), 1 P2 (STRATEGIC: colisão do termo "GEO" com a indústria de geodesia em pesquisas genéricas, achado novo do teste multi-motor), 1 P3 (GEO: falha de fetch de `llms.txt` distinta do bloqueio de rede geral, não explicada), 1 P3 informativo (SCHEMA: `FAQPage` da homepage é markup inerte para o Google desde 7 mai 2026, cruzado do news-feed, sem ação necessária). Adicionalmente, "CONTENT: cadência de publicação parada" foi escalado de P2 para P1: 2ª escalada consecutiva sem resposta.

**Mudanças materiais observadas:**
- **Escalada mais severa da execução: créditos de API esgotados, não quota de fornecedor de dados.** O incidente de 03 ago (quota SerpApi + erro de campo DataForSEO) não recorreu com a mesma assinatura, mas revelou-se menos importante do que um problema mais antigo e mais caro em tempo: o Gemini está sem crédito pré-pago desde 23 jun 2026: mais de 7 semanas: juntando-se a Perplexity e OpenAI/ChatGPT esgotados desde 03 ago. É, ao mesmo tempo, o problema mais barato de resolver de toda a auditoria (top-up de conta) e o que está a durar mais tempo sem resolução.
- **Contraponto real: vaga de segurança de qualidade no Tracker, não pedida por esta auditoria.** 4 PRs (#299-#302) corrigiram uma falha P0 genuína: o papel `viewer` podia apagar dados de cliente via PostgREST direto, contornando toda a aplicação: mais bugs de impersonação de operador em 12 rotas OAuth. Trabalho de revisão de arquitetura séria, feito proactivamente.
- **Reconfirmação de entidade mais rica do que documentado antes:** extração direta do JSON-LD da homepage (em vez de amostra visual) revelou `Person` do fundador com `sameAs`, `jobTitle` e `knowsAbout` - um sinal de E-E-A-T/entidade presente mas não registado nas quatro execuções anteriores.
- **Hiato de conteúdo editorial: 2ª escalada consecutiva sem resposta.** 26 dias sem post, 28 sem estudo; o pedido explícito de pelo menos registar uma decisão consciente, feito há uma semana, também não foi atendido.
- **Achado novo: colisão de termo.** "GEO" em português e inglês colide com a indústria de geodesia/topografia em 3 dos 21 prompts mandatórios: ninguém do setor de AI search aparece nessas queries, destaque.ai incluída. Distinto de competição direta: é um problema de desambiguação, não de posicionamento.
- **Teste multi-motor: mesmo padrão, prompts diferentes:** modo augmented, destaque.ai mencionada em 3/21 (`GD5`, `V1`, `V2`), citação genuína e usada na resposta em apenas 1/21 (`V1`). AISO Hub e UniK SEO reclamam liderança de categoria explicitamente em prompts distintos. Modo knowledge: 0/31 pela quinta semana, 0 alucinações, recusa correta no prompt branded (desta vez UniK SEO). Protocolo de crise: não accionado.
- **Performance/CWV: a via alternativa também falhou.** PSI `HTTP 429` de novo (5ª semana); Vercel Web Analytics, recomendado na semana passada como proxy, confirmado **não activado** no projeto `destaque-ai` (`404 Not Found`).

**Reconciliação playbooks:** sem divergências. Os achados desta semana (colisão de termo "GEO", padrão citado-sem-recomendação em `V1`/`V2`/`GD5`, AISO Hub/UniK SEO a reclamar liderança) reforçam ou estendem blocos existentes em `engine_playbooks.md` sem os contradizer: nenhuma edição feita. `source_intelligence.md` continua sem entradas (a rotina do cérebro do Tracker ainda não gerou a primeira semana de dado).

### 2026-08-03: Quarta execução

**Score global:** 69/100 (Bom, com lacunas de verificação que persistem: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 27 jul: 0.**

**Score por categoria (delta vs. 27 jul):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | +1 |
| Performance / CWV | N/D |: |
| SEO On-Page | 93/100 | 0 |
| Schema / dados estruturados | 96/100 | +1 |
| Otimização de imagens | 72/100 | +7 |
| GEO técnica | 91/100 | +4 |
| Conteúdo & topical authority | 85/100 | −3 |
| Entidade / brand foundation | 77/100 | 0 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | 0 |
| Medição & feedback loop | 38/100 | −7 |

**Nota sobre o Δ global de 0:** não reflecte estagnação. Ganhos reais em Schema (+1), Otimização de imagens (+7) e GEO técnica (+4): três itens de backlog fechados por 6 PRs mergeados entre 27-31 jul (#93-#98): são compensados por uma queda em Medição (−7, nova degradação ativa de 3 motores no Visibility Tracker por quota SerpApi esgotada) e em Conteúdo (−3, hiato editorial de ~19 dias que ultrapassou o limiar de escalada definido na semana passada). Ver `audit-baseline.md` § Sumário executivo e § 16 para o detalhe.

**Items movidos para DONE esta semana:** 4: "GEO: llms.txt não referencia /en/" (secção English nova confirmada); "GEO: hreflang em falta na página pilar + x-default em falta no estudo" (x-default resolvido por implementação; hreflang da página pilar resolvido por decisão explícita documentada em commit, não por código); "GEO: Multimodal: primeira ruptura sem ImageObject" (`ImageObject` confirmado nas 14 imagens do `/tracker`); "MEASUREMENT: bug `/competitors/[id]`" (não observado nos erros dos últimos 7 dias, resolvido sem commit identificado: marcado com ressalva). "SCHEMA: Casos de estudo sem schema de resultado" passa a IN PROGRESS com progresso parcial (`author` Organization adicionado via PR #93; schema de resultado estruturado continua por fazer).

**Items novos detectados:** 4: 1 P0 (MEASUREMENT: quota SerpApi esgotada + erro de campo DataForSEO, 3 motores do Tracker degradados agora mesmo: o item mais severo até agora nesta auditoria), 1 P1 (PROCESS: categoria nova; estrutura de repositório duplicada, `news-feed.md` fragmentado entre dois caminhos não sincronizados), 1 P2 (MEASUREMENT: `BING_OAUTH_CLIENT_ID` em falta no Tracker), 1 P3 (GEO: re-testar scan de preparação para agentes isitagentready.com e confirmar negociação de conteúdo em markdown). Adicionalmente, "CONTENT: cadência de publicação parada" foi escalado de P3 para P2 por ultrapassar o limiar de 2-3 semanas definido em 27 jul.

**Mudanças materiais observadas:**
- **Correção de processo mais importante da execução:** confirmação de que o repositório tem duas árvores paralelas e não sincronizadas do skill (`skills/geo-seo-aeo-master/` oficial vs. uma árvore duplicada na raiz), com o `daily-agent/news-feed.md` fragmentado entre ambas: um risco estrutural real para a fiabilidade de auditorias futuras, não apenas um incómodo de sessão. Ver item PROCESS no backlog.
- **Degradação mais severa do que a semana passada em Medição:** o bug isolado da semana passada (`/competitors/[id]`) foi resolvido, mas foi substituído por uma falha ativa e mais ampla: quota da SerpApi esgotada, a afetar 3 motores de medição do Tracker neste preciso momento, mais um erro de configuração (`BING_OAUTH_CLIENT_ID`) e o rate-limit da Mistral que ultrapassa agora 6 semanas sem resolução de causa raiz.
- **Progresso técnico genuíno:** 6 PRs mergeados (#93-#98) fecharam 3 itens do backlog (x-default, `/en/` no llms.txt, `ImageObject` no `/tracker`) e introduziram uma superfície nova: "preparação para agentes" (Content-Signal, índice de Agent Skills, negociação de conteúdo em markdown): ainda sem peso formal no scorecard SINAL.
- **Teste multi-motor: dado mais fino, padrão mais claro:** modo augmented passou a distinguir "citado" de "recomendado" pela primeira vez. destaque.ai foi citada em 5/21 prompts mandatórios (a taxa mais alta das 4 execuções), mas nunca como opção recomendada: sempre como fonte de dados/leitura de fundo, com concorrentes reais (Studio.351, Infinidata, UniK SEO) explicitamente recomendados à frente em pelo menos um caso (`V5`). `LR1` testado pela primeira vez em augmented: destaque.ai ausente, 7 concorrentes citados. Modo knowledge: 0/31 pela quarta semana, 0 alucinações, recusa correta no prompt branded (`DC1`-variante com AISO Hub).
- **Descoberta lateral:** quarto projeto Vercel da conta, `destaque-ai-commercial` ("Caçador de Clientes"), uma ferramenta interna de prospecção que já usa a própria metodologia de destaque.ai (sinais Claude-only, directional): não pública, sem impacto no scorecard, mas confirma a empresa a comer a sua própria comida.

**Limitações operacionais desta execução (evolução face às três semanas anteriores):**
- `curl` de saída e PageSpeed Insights continuam bloqueados/rate-limited: 4ª semana consecutiva.
- ChatGPT, Perplexity, Google AI Mode, Bing Copilot continuam sem acesso: 4ª semana sem progresso, agora agravado pela degradação do próprio Tracker (ver acima).
- `references/models.md` - tentativa de refresh mandatório (>7 dias) feita, sem mudança confirmada com fonte primária; ver nota no próprio ficheiro.
- Amostragem técnica de páginas mais estreita do que nas três execuções anteriores (6 URLs diretamente amostrados vs. 17-20 nas semanas anteriores), por causa do tempo dedicado ao diagnóstico da estrutura duplicada do repositório e ao teste multi-motor mais granular (5 sub-agentes, 52 pares prompt×motor). Categorias 8-11 do scorecard não re-verificadas esta semana: valores de 27 jul mantidos sem alteração assumida.

Ver `audit-baseline.md` para o detalhe completo, e `improvements-backlog.md` para os itens novos e atualizados.

### 2026-07-27: Terceira execução

**Score global:** 69/100 (Bom, com lacunas de verificação que persistem: 1 de 12 categorias N/D: Performance/CWV). **Δ vs. 20 jul: −2.**

**Score por categoria (delta vs. 20 jul):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 86/100 | −1 |
| Performance / CWV | N/D |: |
| SEO On-Page | 93/100 | +1 |
| Schema / dados estruturados | 95/100 | +1 |
| Otimização de imagens | 65/100 | +10 |
| GEO técnica | 87/100 | 0 |
| Conteúdo & topical authority | 88/100 | −3 |
| Entidade / brand foundation | 77/100 | 0 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 70/100 | +2 |
| Medição & feedback loop | 45/100 | N/D→45 |

**Nota sobre o Δ global negativo:** não reflecte regressão do site. A categoria Medição passou de N/D (excluída da média) para uma pontuação real de 45/100, o que por si só puxa a média de 11 categorias para baixo face à média de 10 categorias da semana passada: ver § "Nota de encerramento" de `audit-baseline.md` para o detalhe aritmético e a justificação de tratar isto como correção de processo, não como piora.

**Items movidos para DONE esta semana:** 1 novo: "SCHEMA: /perguntas não amostrado" (confirmado FAQPage+Question+Answer+BreadcrumbList+WebPage speakable, 26 perguntas declaradas). "SCHEMA: Casos de estudo sem schema de resultado verificável" passa de TODO a IN PROGRESS (a parte de verificação por leitura do corpo ficou concluída e confirma anonimização; a parte de adicionar schema de resultado estruturado continua por fazer). "MEASUREMENT: Stack de medição não verificável" passa de TODO a IN PROGRESS (Tracker confirmado em produção via Vercel, ainda sem GSC/GA4/BWT confirmados).

**Items novos detectados:** 5: 1 P1 (MEASUREMENT: bug `/competitors/[id]` no Tracker, cliente real afectado), 3 P2 (MEASUREMENT: rate-limit Mistral recorrente desde 23 jun; GEO: lacunas de `hreflang` em `/consultoria-geo-portugal` e no estudo mais recente; STRATEGIC: ausência de destaque.ai em roundups de concorrentes como AISO Hub), 1 P3 (CONTENT: hiato de publicação desde 17 jul, item de vigilância, não ainda urgente).

**Mudanças materiais observadas:**
- **Correção de processo mais importante da execução:** duas auditorias anteriores (13 e 20 jul) verificaram apenas Supabase para o Visibility Tracker próprio e concluíram "sem projeto acessível". Esta semana, ao verificar os projetos Vercel da conta pela primeira vez, confirma-se que `destaque-ai-tracker` está em produção desde 5 jun 2026, com cliente real, cadência de desenvolvimento muito ativa (8 PRs em ~48h): mas também um bug de produção não corrigido e um rate-limit de fornecedor (Mistral) recorrente há mais de um mês.
- **Melhoria genuína:** primeira ruptura do padrão "zero imagens sitewide" em três auditorias: `/tracker` ganhou 12 imagens com `alt` descritivo (sem `ImageObject` ainda). Cinco tipos de schema novos confirmados (`SoftwareApplication`, `HowTo`/`HowToStep`, `BlogPosting`, `Dataset`/`PropertyValue`, `DefinedTerm`). Resposta honesta e completa, por leitura direta do corpo, à pergunta em aberto sobre os casos de estudo: são anonimizados, não nomeiam clientes reais, mas têm métricas T0/T1 datadas e uma secção de limitações própria. Descoberta de um canal de distribuição novo (`/feed.xml`, 20 itens reais).
- **Estagnação/regressão pontual:** zero deploys de produção ao site principal entre 17 e 27 jul (~10 dias) depois de um ciclo de publicação intenso: vigiar, não ainda urgente. CSP continua Report-Only, 3ª semana. `llms.txt` continua sem referenciar `/en/`, 2ª semana. Nova lacuna de `hreflang` na página pilar `/consultoria-geo-portugal` (prioridade 0.9, sem par EN nem hreflang).
- **Teste multi-motor:** taxa de presença global estável em modo augmented (4/21 mandatórios citados com URL, 0 mencionados sem citar: face a "3 citados + 1 mencionado" há uma semana), mas a composição dos prompts que ganham mudou; continua ausente dos dois prompts de descoberta de maior intenção comercial (`LR1`, `LR2`). Modo knowledge: 0/31 pela terceira semana, 0 alucinações, recusa correta no prompt branded.

**Limitações operacionais desta execução (evolução face às duas semanas anteriores):**
- `curl` de saída e PageSpeed Insights continuam bloqueados/rate-limited: 3ª semana consecutiva; deixa de ser tratável como falha pontual.
- ChatGPT, Perplexity, Google AI Mode, Bing Copilot continuam sem acesso: 3ª semana sem progresso.
- `WebFetch` direto a domínios externos (testado esta semana contra `destaque.ai`, `wikidata.org`, `aiso-hub.com`) confirma-se bloqueado de forma geral pelo sandbox: não é um problema específico de indexação do Wikidata, como se suspeitava.
- Vercel (`list_projects`, `list_deployments`, `get_runtime_errors`, `get_runtime_logs`) usado pela primeira vez para além do site principal: revelou o projeto `destaque-ai-tracker`, previamente invisível a esta auditoria. Recomenda-se manter este passo no Routine daqui para a frente.

Ver `audit-baseline.md` para o detalhe completo, e `improvements-backlog.md` para os itens novos e atualizados.

### 2026-07-20: Segunda execução

**Score global:** 71/100 (Bom, com lacunas de verificação que persistem: 2 de 12 categorias N/D: Performance/CWV, Medição). **Δ vs. 13 jul: +3.**

**Score por categoria (delta vs. baseline 13 jul):**

| Categoria | Score | Δ |
|---|---|---|
| SEO Técnico | 87/100 | +2 |
| Performance / CWV | N/D |: |
| SEO On-Page | 92/100 | +2 |
| Schema / dados estruturados | 94/100 | +2 |
| Otimização de imagens | 55/100 | 0 |
| GEO técnica | 87/100 | −1 |
| Conteúdo & topical authority | 91/100 | +6 |
| Entidade / brand foundation | 77/100 | −1 |
| Autoridade & digital PR | 20/100 | 0 |
| Sinais sociais & community | 35/100 | 0 |
| E-E-A-T & on-site authority | 68/100 | +13 |
| Medição & feedback loop | N/D |: |

**Items movidos para DONE esta semana:** 3: "GEO: Routine sem acesso ao teste multi-motor" **não** (continua TODO); os 3 efectivamente resolvidos foram: "CONTENT: Cadência de publicação parada" (cadência retomada, 6 posts + 2 estudos), "E-E-A-T: Sem case studies públicos" (3 casos publicados em `/casos`, com ressalva de schema: ver novo item de follow-up), "SCHEMA: Templates não amostrados" (`/servico`, `/sobre`, `/glossario` todos confirmados com schema rico).

**Items novos detectados:** 5: 0 P0, 2 P1 (STRATEGIC peer set desatualizado; CONTENT/GEO multimodal persistente), 1 P2 (SCHEMA/GEO: ver nota), 3 P3 (SCHEMA casos sem resultado verificável, GEO llms.txt sem /en/, SCHEMA /perguntas não amostrado). Item STRATEGIC "Schema declara alcance ES/EN/pt-BR" passou de TODO a IN PROGRESS (EN arrancou parcialmente).

**Mudanças materiais observadas:**
- **Melhoria:** cadência editorial retomada com força (6 posts + 2 estudos originais em ~10 dias); 3 casos de estudo publicados (nova secção `/casos`); início de conteúdo bilingue (`/en/about`, `/en/studies` + 3 estudos traduzidos, com `hreflang` correto); 7 novos tipos de schema confirmados (`DefinedTermSet`, `CollectionPage`, `ItemList`, `ItemPage`, `Article`, `AboutPage`, `HowTo`); meta description da homepage reescrita para formato mais próximo do padrão SERP (331→167 caracteres); `sitemap.xml` cresceu de 24 para 40 URLs.
- **Estagnação notável:** zero imagens em todo o site, confirmado de novo mesmo em 3 casos de estudo novos e 1 estudo com 2.205 respostas: a única categoria do scorecard que não se moveu (0 pontos de delta) apesar de conteúdo novo relevante ter sido publicado à sua volta.
- **Regressão marginal (−1 pt cada, dentro da margem de leitura, não um sinal de alarme):** Entidade/brand foundation e GEO técnica: sem progresso visível em `sameAs`/Wikidata e com o gap novo de `llms.txt` não referenciar `/en/`.
- **Achado novo mais importante:** teste multi-motor em modo augmented (novo esta semana) mostrou destaque.ai citada em 3/21 prompts mandatórios (todos de nicho específico) e ausente em 17/21 (sobretudo descoberta genérica), onde concorrentes portugueses não classificados formalmente (Studio.351, AISO Hub, Infinidata, LPM) e o par já conhecido (3HASH, ativo em conteúdo GEO/AEO próprio) dominam. Substitui a lacuna "não testável" da semana passada por um achado accionável real.

**Limitações operacionais desta execução (evolução face à semana passada):**
- `curl` de saída e PageSpeed Insights continuam bloqueados/rate-limited: mesma falha estrutural, 2ª semana.
- ChatGPT, Perplexity, Google AI Mode, Bing Copilot continuam sem acesso: 2ª semana sem progresso neste item específico.
- Claude: teste muito mais robusto esta semana (31 prompts × modo knowledge, 21 × modo augmented, vs. 4 prompts × 1 modo há uma semana), com desvio de metodologia assumido (lotes de 7 prompts por sub-agente em vez de 1:1): ver `audit-baseline.md` nota de metodologia.
- `WebSearch` devolveu, pela primeira vez, resultados indexados reais para o próprio domínio e para o panorama competitivo: melhoria notável face à semana passada, causa não confirmada (pode ser variância do motor, não indexação genuinamente nova).
- Supabase `destaque-ai-tracker` continua inacessível: confirmado de novo, sem progresso.

Ver `audit-baseline.md` para o detalhe completo, e `improvements-backlog.md` para os itens novos e atualizados.

### 2026-07-13: Baseline (primeira execução)

Primeira corrida do Routine `destaque-ai-self-audit-weekly`. Sem semana anterior para comparar: todos os números abaixo são o ponto de partida, não um delta.

**Score global:** 68/100 (Bom, com lacunas de verificação: 2 de 12 categorias N/D nesta execução: Performance/CWV, Medição).

**Score por categoria (baseline):**

| Categoria | Score |
|---|---|
| SEO Técnico | 85/100 |
| Performance / CWV | N/D (PSI rate-limited 429; sem curl de saída) |
| SEO On-Page | 90/100 |
| Schema / dados estruturados | 92/100 |
| Otimização de imagens | 55/100 |
| GEO técnica | 88/100 (prontidão técnica); teste de citação real N/D salvo Claude knowledge (0/4) |
| Conteúdo & topical authority | 85/100 |
| Entidade / brand foundation | 78/100 |
| Autoridade & digital PR | 20/100 |
| Sinais sociais & community | 35/100 |
| E-E-A-T & on-site authority | 55/100 |
| Medição & feedback loop | N/D |

**Items DONE esta semana:** nenhum (primeira execução, backlog acabado de criar).

**Items novos detectados:** 11 (ver `improvements-backlog.md`): 0 P0, 3 P1, 3 P2, 5 P3.

**Mudanças materiais observadas:** N/A (baseline).

**Limitações operacionais desta execução** (afectam a comparabilidade de futuras entradas até serem resolvidas):
- Sem acesso de rede de saída irrestrito neste ambiente: dados técnicos obtidos via `mcp__Vercel__web_fetch_vercel_url` (real, mas não idêntico a um `curl` PT nem a um crawler anónimo).
- Sem sessão/API a ChatGPT, Perplexity, Google AI Mode, Bing Copilot: teste multi-motor da metodologia SINAL não executado; único dado real é Claude Sonnet 5 em modo knowledge (0/4 menções destaque.ai, 0/4 concorrentes nomeados, sobre GD5/LR1/GP1/V4).
- PageSpeed Insights rate-limited (429) no momento do pedido.
- Sem acesso a GSC/GA4/BWT/Tracker próprio.

Ver `audit-baseline.md` § "Nota de metodologia desta execução" para o detalhe completo, e item P1 "GEO: Routine sem acesso ao teste multi-motor ao vivo" em `improvements-backlog.md` para a ação proposta.
