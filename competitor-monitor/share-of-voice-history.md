---
title: Share of Voice — histórico cumulativo
maintained_by: competitor-monitor (Dimensão 3)
updated_via: rotina semanal `competitor-monitor-weekly` (append-only)
---

# Share of Voice — histórico cumulativo

Série temporal das aparições de cada concorrente nos 5 prompts fixos da rotina (Dimensão 1 de `competitor-monitor/monitor-prompt.md`), agregada por semana. Cada linha desta tabela é o snapshot semanal de aparições — ler em **tendência**, não em valor absoluto.

**Convenção:**
- Denominador **pleno** = 5 prompts × 4 motores augmented (chatgpt, claude, gemini, grok) = **20 respostas**. Mas a sessão autónoma da rotina hoje só tem o Claude (ver limitação de runtime em `monitor-prompt.md` §Dimensão 1), por isso o denominador **real** de cada semana é o nº de respostas efectivamente corridas.
- **`coverage`** = motores cobertos / motores mandatory desta semana. `1/5`* hoje (só Claude); sobe quando o ambiente der mais motores. (*Os 4 augmented são chatgpt/claude/gemini/grok; o "5" inclui o slot do tracker multi-motor como alvo de cobertura plena.)
- Aparições = vezes em que o nome do player aparece nas respostas **realmente corridas** (registar `/N real`, ex: `4/5`, não `4/20`).
- Posição média = média da posição (1 = primeiro mencionado) considerando só respostas em que aparece.
- Δ = diferença vs semana anterior **de cobertura comparável** (não comparar uma semana `1/5` com uma `5/5` — denominadores diferentes partem a série).
- **Semanas de cobertura parcial ficam na série, rotuladas** (decisão: série Claude-only rotulada). Ler com cautela, não excluir — a tendência consolida-se à medida que a cobertura estabiliza.

## Tabela

| Semana | Player | Aparições (/N real) | Posição média | Δ aparições | Coverage | Notas |
|---|---|---|---|---|---|---|
| 2026-06-23 | 3HASH | 4/5 | 1.0 | — | 1/5 (só Claude) | Cobertura parcial; ChatGPT/Gemini/Grok não verificados na sessão autónoma |
| 2026-06-23 | AISO Hub | 3/5 | 2.3 | — | 1/5 (só Claude) | Novo entrante D0; cobertura parcial |
| 2026-06-23 | Marketing Gabriel | 3/5 | 2.0 | — | 1/5 (só Claude) | Cobertura parcial |
| 2026-06-23 | Latigid | 2/5 | 2.0 | — | 1/5 (só Claude) | Cobertura parcial |
| 2026-06-23 | Infinidata | 1/5 | 4.0 | — | 1/5 (só Claude) | Novo entrante D0; cobertura parcial |
| 2026-06-23 | destaque.ai | 0/5 | n/a | — | 1/5 (só Claude) | Cobertura parcial; ausência num só motor não é conclusiva |
| 2026-06-30 | Latigid | 3/5 | 3.0 | +1 | 1/5 (só Claude) | Cobertura parcial; prompts 1, 2, 4 |
| 2026-06-30 | 3HASH | 2/5 | 2.0 | -2 | 1/5 (só Claude) | Cobertura parcial; prompts 3, 4; flutuação esperável a este denominador |
| 2026-06-30 | Marketing Gabriel | 1/5 | 1.0 | -2 | 1/5 (só Claude) | Cobertura parcial; prompt 2; flutuação esperável |
| 2026-06-30 | AP\|Portugal | 1/5 | 2.0 | +1 (era 0) | 1/5 (só Claude) | Cobertura parcial; prompt 2; estratégia blog editorial activa |
| 2026-06-30 | Infinidata | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 |
| 2026-06-30 | Studio.351 | 1/5 | 3.0 | +1 (era 0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 |
| 2026-06-30 | AISO Hub | 1/5 | 4.0 | -2 | 1/5 (só Claude) | Cobertura parcial; prompt 4; flutuação esperável |
| 2026-06-30 | LPM Comunicação | 1/5 | 4.0 | +1 (era 0) | 1/5 (só Claude) | Cobertura parcial; prompt 2 |
| 2026-06-30 | SmartLinks | 1/5 | 1.0 | — (1.ª semana) | 1/5 (só Claude) | Novo entrante D0; prompt 4 pos 1 — entrada forte |
| 2026-06-30 | LUSO AI | 1/5 | 1.0 | — (1.ª semana) | 1/5 (só Claude) | Novo entrante D0; prompt 1 pos 1 |
| 2026-06-30 | Bluesoft | 1/5 | 2.0 | — (1.ª semana) | 1/5 (só Claude) | Novo entrante D0; prompt 3 pos 2 |
| 2026-06-30 | Websystems | 1/5 | 8.0 | — (1.ª semana) | 1/5 (só Claude) | Novo entrante D0; prompt 2 pos 8 |
| 2026-06-30 | destaque.ai | 0/5 | n/a | = | 1/5 (só Claude) | Cobertura parcial; ausência nos 5 prompts fixos; indexado em query fora dos 5 fixos |

| 2026-07-07 | 3HASH | 2/5 | 1.5 | = | 1/5 (só Claude) | Cobertura parcial; prompts 3, 4 |
| 2026-07-07 | destaque.ai | 1/5 | 1.0 | +1 (era 0) | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 1 — primeira aparição no top-3, 3.ª semana seguida sem concorrência PT nesta query |
| 2026-07-07 | LUSO AI | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 |
| 2026-07-07 | Latigid | 1/5 | 2.0 | -2 | 1/5 (só Claude) | Cobertura parcial; prompt 1; flutuação esperável a este denominador |
| 2026-07-07 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 |
| 2026-07-07 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 |
| 2026-07-07 | Marketing Gabriel | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 |
| 2026-07-07 | SmartLinks | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 1 — 2.ª semana consecutiva |
| 2026-07-07 | AISO Hub | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 |
| 2026-07-07 | Studio.351 | 0/5 | n/a | -1 | 1/5 (só Claude) | Cobertura parcial; ausente esta semana |
| 2026-07-07 | LPM Comunicação | 0/5 | n/a | -1 | 1/5 (só Claude) | Cobertura parcial; ausente esta semana |
| 2026-07-07 | Bluesoft | 0/5 | n/a | -1 | 1/5 (só Claude) | Cobertura parcial; ausente do top-3 nos 5 prompts fixos apesar de lançamento de produto (BlueMentions) coberto em D2 — divergência a vigiar |
| 2026-07-07 | Websystems | 0/5 | n/a | -1 | 1/5 (só Claude) | Cobertura parcial; ausente esta semana |

| 2026-07-14 | Infinidata | 2/5 | 1.0 | +1 (era 1/5) — subida forte, posição 1 nos dois prompts | 1/5 (só Claude) | Cobertura parcial; prompts 1, 2 pos 1 em ambos — maior recall registado até à data para este player |
| 2026-07-14 | 3HASH | 2/5 | 2.0 | = vs 2/5, mas posição pior (2.0 vs 1.5) | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) |
| 2026-07-14 | AISO Hub | 1/5 | 1.0 | = vs 1/5, posição melhor (1.0 vs 3.0) | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 1 |
| 2026-07-14 | SmartLinks | 1/5 | 2.0 | = vs 1/5, posição pior (2.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 |
| 2026-07-14 | LUSO AI | 1/5 | 2.0 | = vs 1/5, posição pior (2.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 |
| 2026-07-14 | AP\|Portugal | 1/5 | 2.0 | = vs 1/5, posição pior (2.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 |
| 2026-07-14 | Marketing Gabriel | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 |
| 2026-07-14 | Bluesoft | 1/5 | 2.0 | +1 (era 0/5) | 1/5 (só Claude) | Cobertura parcial; prompt 3 pos 2 — primeira aparição no top-3 desde o lançamento do BlueMentions (report 2026-07-07) |
| 2026-07-14 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 1 — 4.ª semana consecutiva sem concorrência PT nesta query |
| 2026-07-14 | Latigid | 0/5 | n/a | -1 vs 1/5 | 1/5 (só Claude) | Cobertura parcial; ausente esta semana |

| 2026-07-21 | Infinidata | 2/5 | 2.5 | = vs 2/5, posição pior (2.5 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompts 1 (pos 3), 2 (pos 2) — já não captura pos 1 esta semana |
| 2026-07-21 | 3HASH | 2/5 | 1.5 | = vs 2/5, posição melhor (1.5 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 2) |
| 2026-07-21 | AP\|Portugal | 1/5 | 1.0 | = vs 1/5, posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 — regressa ao top-3 após nova série de conteúdo GEO |
| 2026-07-21 | LUSO AI | 1/5 | 1.0 | = vs 1/5, posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 |
| 2026-07-21 | SmartLinks | 1/5 | 1.0 | = vs 1/5, posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 1 |
| 2026-07-21 | Latigid | 1/5 | 2.0 | +1 (era 0/5) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 |
| 2026-07-21 | SEOLabs | 1/5 | 3.0 | +1 (era 0/5) — primeira aparição no top-3 | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 |
| 2026-07-21 | UniK SEO | 1/5 | 2.0 | +1 (era 0/5) — primeira aparição no top-3 | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 2 — novo conteúdo sobre auditoria de visibilidade LLM |
| 2026-07-21 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 1 — 5.ª semana consecutiva sem concorrência PT nesta query |

| 2026-07-28 | Latigid | 2/5 | 1.0 | +1 (era 1/5), posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompts 1 (pos 1), 4 (pos 1) — melhor semana registada até à data |
| 2026-07-28 | 3HASH | 2/5 | 2.0 | = vs 2/5, posição pior (2.0 vs 1.5) | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) |
| 2026-07-28 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 |
| 2026-07-28 | Infinidata | 1/5 | 2.0 | -1 (era 2/5), posição melhor (2.0 vs 2.5) | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 — já não aparece no prompt 1 esta semana |
| 2026-07-28 | Basicamente Digital | 1/5 | 3.0 | +1 (era 0/5) — primeira aparição no top-3 | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 |
| 2026-07-28 | LUSO AI | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 |
| 2026-07-28 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 |
| 2026-07-28 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 1 — 6.ª semana consecutiva sem concorrência PT nesta query |
| 2026-07-28 | UniK SEO | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 2 — 2.ª semana consecutiva |

| 2026-08-04 | Latigid | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompts 1 (pos 1), 4 (pos 1) |
| 2026-08-04 | 3HASH | 2/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) |
| 2026-08-04 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 |
| 2026-08-04 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 |
| 2026-08-04 | LUSO AI | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 |
| 2026-08-04 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 |
| 2026-08-04 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 1 — 7.ª semana consecutiva sem concorrência PT nesta query |
| 2026-08-04 | SEOLabs | 1/5 | 3.0 | +1 (era 0/5) — regressa ao top-3 | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 |
| 2026-08-04 | UniK SEO | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 2 — 3.ª semana consecutiva |

| 2026-08-11 | destaque.ai | 2/5 | 1.0 | +1 (era 1/5) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 (NOVO — 1.ª aparição nesta query), prompt 5 pos 1 — 8.ª semana consecutiva no Prompt 5 |
| 2026-08-11 | Latigid | 2/5 | 1.5 | = aparições (2/5), posição pior (1.5 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 (era pos 1, destaque.ai tomou o lugar), prompt 4 pos 1 |
| 2026-08-11 | 3HASH | 2/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) |
| 2026-08-11 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 |
| 2026-08-11 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 |
| 2026-08-11 | LUSO AI | 1/5 | 3.0 | = aparições (1/5), posição pior (3.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 3 (era pos 2) |
| 2026-08-11 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 |
| 2026-08-11 | UniK SEO | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 2 — 4.ª semana consecutiva |
| 2026-08-11 | Basicamente Digital | 1/5 | 3.0 | +1 (era 0/5) — regressa ao top-3 | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 (tinha saído em 08-04, esteve presente em 07-28) |

| 2026-08-18 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1, prompt 5 pos 1 — 9.ª semana consecutiva no Prompt 5, 2.ª semana consecutiva no Prompt 1 |
| 2026-08-18 | Latigid | 2/5 | 2.0 | = aparições (2/5), posição pior (2.0 vs 1.5) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 3 (era pos 2, ultrapassado por Marco Gouveia), prompt 4 pos 1 |
| 2026-08-18 | 3HASH | 2/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) |
| 2026-08-18 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 |
| 2026-08-18 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 |
| 2026-08-18 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 |
| 2026-08-18 | UniK SEO | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 5 pos 2 — 5.ª semana consecutiva |
| 2026-08-18 | SEOLabs | 1/5 | 3.0 | +1 (era 0/5) — regressa ao top-3, 3.ª troca directa com Basicamente Digital | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 |
| 2026-08-18 | Marco Gouveia | 1/5 | 2.0 | — (1.ª semana) | 1/5 (só Claude) | Novo entrante D0 e D1 na mesma semana; prompt 1 pos 2 |

| 2026-08-25 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1, prompt 5 pos 1 — 10.ª semana consecutiva no Prompt 5, 3.ª semana consecutiva no Prompt 1 |
| 2026-08-25 | 3HASH | 2/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompts 3 (pos 1), 4 (pos 3) — slots idênticos à semana passada |
| 2026-08-25 | Infinidata | 1/5 | 1.0 | = aparições (1/5), posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 1 (era pos 2) — troca directa com AP\|Portugal |
| 2026-08-25 | AP\|Portugal | 1/5 | 2.0 | = aparições (1/5), posição pior (2.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 2 (era pos 1) — troca directa com Infinidata |
| 2026-08-25 | SEOLabs | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 2 pos 3 — mantém-se, sem troca com Basicamente Digital esta semana |
| 2026-08-25 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 2 — mantém a posição da semana de estreia |
| 2026-08-25 | SmartLinks | 1/5 | 2.0 | = aparições (1/5), posição = 2.0 mas noutro prompt | 1/5 (só Claude) | Cobertura parcial; prompt 4 pos 2 (era prompt 4 pos 2 também — posição igual, ranking interno do prompt mudou com a entrada de Filipe Raimundo) |
| 2026-08-25 | Latigid | 1/5 | 3.0 | -1 aparição (era 2/5), posição pior (3.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 3 apenas — perde a presença no Prompt 4 (era pos 1 há várias semanas), sem causa pública identificada |
| **2026-08-25** | **Filipe Raimundo** | **1/5** | **1.0** | **novo entrante** | 1/5 (só Claude) | Novo entrante D0 e D1 na mesma semana; prompt 4 pos 1 — mesmo padrão de estreia directa já visto com Marco Gouveia |
| 2026-08-25 | UniK SEO | 0/5 | n/a | -1 (era 1/5) | 1/5 (só Claude) | Cobertura parcial; sai do top-3 do Prompt 5 — quebra 5 semanas consecutivas em pos 2 |
| 2026-08-25 | AISO Hub | 0/5 | n/a | = vs 0 | 1/5 (só Claude) | Cobertura parcial; 6.ª semana consecutiva fora do top-3 do Prompt 4, sem causa pública identificável |
| 2026-08-25 | Basicamente Digital | 0/5 | n/a | = vs 0 | 1/5 (só Claude) | Cobertura parcial; ausente do Prompt 2 esta semana |

| 2026-09-01 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 (4.ª semana consecutiva), prompt 5 pos 1 (11.ª semana consecutiva) |
| 2026-09-01 | Latigid | 1/5 | 1.0 | = aparições (era 1/5), posição melhor (1.0 vs 3.0) | 1/5 (só Claude) | Cobertura parcial; regressa ao Prompt 4 pos 1 (tinha perdido em 08-25), perde a presença no Prompt 1 |
| 2026-09-01 | 3HASH | 1/5 | 1.0 | -1 aparição (era 2/5), posição melhor no que resta (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; sai do pódio do Prompt 4 pela 1.ª vez desde que é monitorizado, mantém só Prompt 3 pos 1 |
| 2026-09-01 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 2 |
| 2026-09-01 | Filipe Raimundo | 1/5 | 3.0 | = aparições (era 1/5), posição pior (3.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; desce de pos 1 (semana de estreia) para pos 3 do Prompt 4 |
| 2026-09-01 | AP\|Portugal | 1/5 | 1.0 | = aparições (era 1/5), posição melhor (1.0 vs 2.0) | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 1 — 3.ª troca directa com Infinidata em semanas recentes |
| 2026-09-01 | Infinidata | 1/5 | 2.0 | = aparições (era 1/5), posição pior (2.0 vs 1.0) | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 2 — troca directa com AP\|Portugal |
| 2026-09-01 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 1 pos 2, 3.ª semana consecutiva no mesmo slot |
| 2026-09-01 | SEOLabs | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 2 pos 3 |

| 2026-09-08 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 (5.ª semana consecutiva), prompt 5 pos 1 (12.ª semana consecutiva) |
| 2026-09-08 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 1 pos 2, 4.ª semana consecutiva no mesmo slot |
| 2026-09-08 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 1 — 1.ª semana sem troca com Infinidata desde 08-18 (quebra alternância de 3 semanas seguidas) |
| 2026-09-08 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 2 — mesma leitura acima |
| 2026-09-08 | SEOLabs | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 2 pos 3 |
| 2026-09-08 | 3HASH | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém só Prompt 3 pos 1 — 2.ª semana consecutiva fora do pódio do Prompt 4 |
| 2026-09-08 | Bluesoft | 1/5 | 2.0 | +1 aparição (era 0/5) | 1/5 (só Claude) | Cobertura parcial; regressa ao Prompt 3 pos 2 (2.ª vez desde 08-18) via guia próprio AEO |
| 2026-09-08 | Latigid | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 1, 2.ª semana consecutiva no mesmo slot |
| 2026-09-08 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 2 |
| 2026-09-08 | Filipe Raimundo | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 3 |

| 2026-09-15 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 (6.ª semana consecutiva), prompt 5 pos 1 (13.ª semana consecutiva) |
| 2026-09-15 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 1 pos 2, 5.ª semana consecutiva no mesmo slot |
| 2026-09-15 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 1 — 2.ª semana seguida sem troca com Infinidata |
| 2026-09-15 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 2 — mesma leitura acima |
| 2026-09-15 | SEOLabs | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 2 pos 3, 4.ª semana consecutiva |
| 2026-09-15 | Latigid | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 1, 3.ª semana consecutiva no mesmo slot |
| 2026-09-15 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 2, 3.ª semana consecutiva |
| 2026-09-15 | Filipe Raimundo | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 3, 3.ª semana consecutiva |

| 2026-09-22 | destaque.ai | 2/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; prompt 1 pos 1 (7.ª semana consecutiva), prompt 5 pos 1 (14.ª semana consecutiva) |
| 2026-09-22 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 1 pos 2, 6.ª semana consecutiva no mesmo slot |
| 2026-09-22 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 1 — 3.ª semana seguida sem troca com Infinidata |
| 2026-09-22 | Infinidata | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; Prompt 2 pos 2 — mesma leitura acima |
| 2026-09-22 | SEOLabs | 1/5 | 3.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 2 pos 3, 5.ª semana consecutiva |
| 2026-09-22 | Latigid | 1/5 | 1.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 1, 4.ª semana consecutiva no mesmo slot |
| 2026-09-22 | SmartLinks | 1/5 | 2.0 | = | 1/5 (só Claude) | Cobertura parcial; mantém Prompt 4 pos 2, 4.ª semana consecutiva |
| **2026-09-22** | **Helder Mesquita** | **1/5** | **2.0** | **novo entrante em D1 (era 0/5 desde 06-30)** | 1/5 (só Claude) | Prompt 5 pos 2, via novo produto próprio LLMscope (llmscope.pt), lançado esta semana com Jorge Cruz |
| 2026-09-29 | destaque.ai | 3/5 | 1.33 | +1 | 1/5 (só Claude) | P1 pos1, P4 pos2 (novo), P5 pos1 |
| 2026-09-29 | Infinidata | 2/5 | 2.5 | +1 | 1/5 (só Claude) | P1 pos3 (novo), P2 pos2 |
| 2026-09-29 | Marco Gouveia | 1/5 | 2.0 | = | 1/5 (só Claude) | P1 pos2, 7.ª semana |
| 2026-09-29 | AP\|Portugal | 1/5 | 1.0 | = | 1/5 (só Claude) | P2 pos1 |
| 2026-09-29 | Marketing Gabriel | 1/5 | 3.0 | +1 | 1/5 (só Claude) | P2 pos3 |
| 2026-09-29 | 3HASH | 1/5 | 1.0 | +1 | 1/5 (só Claude) | P3 pos1; regressa após 2 semanas de ausência |
| 2026-09-29 | Jelly | 1/5 | 3.0 | +1 | 1/5 (só Claude) | P3 pos3, via artigo ChatGPT Ads |
| 2026-09-29 | SmartLinks | 1/5 | 1.0 | = | 1/5 (só Claude) | P4 pos1 (era pos2) |
| 2026-09-29 | Helder Mesquita | 1/5 | 2.0 | = | 1/5 (só Claude) | P5 pos2 (LLMscope) |
| 2026-10-06 | destaque.ai | 1/5 | 2.0 | -2 | 1/5 (só Claude) | P2 pos2; P1/P3/P5 com resultados irrelevantes (ruído de recolha) |
| 2026-10-06 | AISO Hub | 1/5 | 1.0 | +1 | 1/5 (só Claude) | P4 pos1 |
| 2026-10-06 | Marketing Gabriel | 1/5 | 3.0 | = | 1/5 (só Claude) | P2 pos3 |
| 2026-10-13 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | P2 pos1 (via Sortlist); P1/P3/P5 sem entidades PT (ruído de recolha) |
| 2026-10-13 | AISO Hub | 1/5 | 1.0 | = | 1/5 (só Claude) | P4 pos1 |
| 2026-10-20 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | P2 pos1 (via Sortlist); P1/P3/P5 sem entidades PT (ruído de recolha) |
| 2026-10-20 | AISO Hub | 1/5 | 1.0 | = | 1/5 (só Claude) | P4 pos1 |
| 2026-10-27 | destaque.ai | 1/5 | 1.0 | = | 1/5 (só Claude) | P2 pos1 (via Sortlist); P1/P3/P5 sem entidades PT (ruído de recolha) |
| 2026-10-27 | AISO Hub | 1/5 | 1.0 | = | 1/5 (só Claude) | P4 pos1 |
| 2026-11-10 | destaque.ai | 5/5 | 1.8 | +4 | 1/5 (só Claude) | P1 pos3, P2 pos2, P3 pos1, P4 pos2, P5 pos1; recolha menos ruidosa esta semana (resultados PT em todos os prompts) |
| 2026-11-10 | Bluesoft | 3/5 | 2.0 | +3 | 1/5 (só Claude) | P1 pos2, P2 pos1, P4 pos3 |
| 2026-11-10 | AISO Hub | 1/5 | 1.0 | = | 1/5 (só Claude) | P4 pos1 |
| 2026-11-10 | Marketing Gabriel | 2/5 | 4.0 | +2 | 1/5 (só Claude) | P2 pos3, P4 pos5 |
| 2026-11-10 | revaliQ | 1/5 | 4.0 | novo | 1/5 (só Claude) | P1 pos4; entrada nova na lista esta semana |
| 2026-11-17 | destaque.ai | 4/5 | 1.25 | -1 | 1/5 (só Claude) | P2 pos1, P3 pos1, P4 pos2, P5 pos1; ausente de P1 (resultados de homónimos de geologia/geografia) |
| 2026-11-17 | AISO Hub | 2/5 | 1.5 | +1 | 1/5 (só Claude) | P4 pos1, P5 pos2 (via artigo próprio sobre agências em Lisboa) |
| 2026-11-17 | Marketing Gabriel | 2/5 | 3.0 | = | 1/5 (só Claude) | P2 pos2, P4 pos4 |
| 2026-11-17 | Bluesoft | 2/5 | 4.5 | -1 | 1/5 (só Claude) | P2 pos4, P4 pos5 |
| 2026-11-24 | Marketing Gabriel | 3/5 | 1.67 | +1 | 1/5 (só Claude) | P2 pos3, P3 pos1, P4 pos1 (via comunicado PR.com de Fev 2026) |
| 2026-11-24 | destaque.ai | 2/5 | 2.0 | -2 | 1/5 (só Claude) | P1 pos3, P2 pos1; ausente de P3, P4, P5 |
| 2026-11-24 | Bluesoft | 2/5 | 3.5 | = | 1/5 (só Claude) | P1 pos5, P2 pos2 |
| 2026-11-24 | Equinox Dynamics | 2/5 | 4.0 | novo | 1/5 (só Claude) | P2 pos5, P4 pos3; entrada nova na lista esta semana |
| 2026-11-24 | AISO Hub | 1/5 | 2.0 | -1 | 1/5 (só Claude) | P4 pos2; artigo próprio usado em P5 mas marca não nomeada (não conta) |
| 2026-11-24 | revaliQ | 1/5 | 4.0 | +1 | 1/5 (só Claude) | P1 pos4 |
| 2026-11-24 | UniK SEO | 1/5 | 4.0 | +1 | 1/5 (só Claude) | P4 pos4 |
| 2026-12-01 | destaque.ai | 4/5 | 1.25 | +2 | 1/5 (só Claude) | P1 pos2, P2 pos1, P3 pos1, P5 pos1; ausente de P4 (3.ª semana seguida) |
| 2026-12-01 | Marketing Gabriel | 2/5 | 2.5 | -1 | 1/5 (só Claude) | P2 pos4, P4 pos1 |
| 2026-12-01 | Bluesoft | 2/5 | 3.5 | = | 1/5 (só Claude) | P1 pos5 (com ressalva "GEO não confirmado"), P2 pos2 |
| 2026-12-01 | Equinox Dynamics | 2/5 | 4.0 | = | 1/5 (só Claude) | P2 pos5, P4 pos3 |
| 2026-12-01 | AISO Hub | 1/5 | 2.0 | = | 1/5 (só Claude) | P4 pos2 |
| 2026-12-01 | revaliQ | 1/5 | 4.0 | = | 1/5 (só Claude) | P1 pos4 |
| 2026-12-01 | UniK SEO | 1/5 | 4.0 | = | 1/5 (só Claude) | P4 pos4 |
| 2026-12-01 | TEAM LEWIS | 1/5 | 4.0 | +1 | 1/5 (só Claude) | P3 pos4 (com ressalva "operação PT não confirmada") |
| 2026-12-08 | destaque.ai | 4/5 | 1.5 | = | 1/5 (só Claude) | P1 pos2, P2 pos2, P3 pos1, P5 pos1; perde pos1 em P2 para Messagency; ausente de P4 (4.ª semana seguida) |
| 2026-12-08 | AISO Hub | 2/5 | 2.0 | +1 | 1/5 (só Claude) | P4 pos2, P5 pos2 (via ranking "AI SEO agency landscape Lisbon 2026") |
| 2026-12-08 | Marketing Gabriel | 2/5 | 3.5 | = | 1/5 (só Claude) | P2 pos6, P4 pos1 |
| 2026-12-08 | Equinox Dynamics | 2/5 | 4.0 | = | 1/5 (só Claude) | P2 pos4, P4 pos4 |
| 2026-12-08 | Messagency | 1/5 | 1.0 | +1 | 1/5 (só Claude) | Novo entrante D0; P2 pos1 |
| 2026-12-08 | TEAM LEWIS | 1/5 | 2.0 | = | 1/5 (só Claude) | P3 pos2 (sobe de pos4) |
| 2026-12-08 | Bluesoft | 1/5 | 3.0 | -1 | 1/5 (só Claude) | P2 pos3; sai de P1 |
| 2026-12-08 | revaliQ | 1/5 | 4.0 | = | 1/5 (só Claude) | P1 pos4 |
| 2026-12-08 | SEOLabs | 1/5 | 5.0 | +1 | 1/5 (só Claude) | P1 pos5 (GoodFirms) |
| 2026-12-15 | Bluesoft | 3/5 | 4.33 | +2 | 1/5 (só Claude) | P1 pos6 ("sem indicação clara de GEO"), P2 pos3, P4 pos4; Clutch aponta localização no Brasil — por confirmar |
| 2026-12-15 | destaque.ai | 2/5 | 2.5 | -2 | 1/5 (só Claude) | P1 pos3, P2 pos2; sai de P3 e P5 (eram pos1); ausente de P4 (5.ª semana seguida) |
| 2026-12-15 | Marketing Gabriel | 2/5 | 3.0 | = | 1/5 (só Claude) | P2 pos5, P4 pos1 |
| 2026-12-15 | Equinox Dynamics | 2/5 | 4.5 | = | 1/5 (só Claude) | P2 pos4, P4 pos5 |
| 2026-12-15 | Messagency | 1/5 | 1.0 | = | 1/5 (só Claude) | P2 pos1 (2.ª semana) |
| 2026-12-15 | AISO Hub | 1/5 | 2.0 | -1 | 1/5 (só Claude) | P4 pos2; sai de P5 |
| 2026-12-15 | revaliQ | 1/5 | 4.0 | = | 1/5 (só Claude) | P1 pos4 |
| 2026-12-15 | SEOLabs | 1/5 | 5.0 | = | 1/5 (só Claude) | P1 pos5 (com ressalva "não confirma GEO") |

*A primeira execução da rotina vai popular as primeiras linhas. Ler tendências a partir de ~4 semanas de dados.*

## Como ler

- **Subida sustentada de aparições** ao longo de 4-6 semanas = o concorrente está a ganhar peso editorial nos modelos. Investigar o que mudou (Dimensão 2 do report da semana correspondente).
- **Descida sustentada da posição média** (de 3.x para 1.x) = mesmo player, melhor recall — mais importante que aparições brutas.
- **Surto numa semana isolada** = ignorar. Pode ser variância do modelo, não signal.
- **Player novo a aparecer** = primeiro chequer se entrou em `known-competitors.md` esta semana via Dimensão 0. Se sim, é descoberta natural; se não, é alucinação ou nome ainda não tracked.
- **Coverage parcial (`1/5`)** = um único motor (Claude). Útil como sinal direccional, **não** como medida definitiva de SoV — a ausência ou presença num só motor não é conclusiva. Comparar tendência só entre semanas de cobertura semelhante; uma mudança de denominador anota-se no `execution-log.md` como quebra de série.

## Manutenção

Append-only. Cada execução semanal adiciona N linhas (uma por player com aparições > 0). Não editar histórico. Se um player muda de nome (rebrand), abrir nova linha com o nome novo e nota em `known-competitors.md`; manter o histórico do nome antigo para não partir a série.
