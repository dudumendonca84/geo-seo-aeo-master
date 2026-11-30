# destaque.ai self-audit baseline

**Data da auditoria:** 30 novembro 2026, 08:10–08:40 UTC. **Execução:** décima nona corrida do Routine `destaque-ai-self-audit-weekly`, sete dias depois da anterior (23 nov): décima segunda execução consecutiva sem hiato.
**Método:** SINAL (Sistema Integrado destaque.ai de Notabilidade em AI search e LLMs), 8 dimensões / 12 categorias / 16 secções, per `../SKILL.md` § Methodology: SINAL.

## Nota de metodologia (ler antes do resto)

- **models.md:** a última entrada era de 20 nov, 10 dias antes. **Refresh feito** (entrada de 30 nov): leitura directa, com `curl`, de openai.com/news/rss.xml (últimos itens a 24 nov, nenhum modelo), anthropic.com/news (último item datado a 25 nov, investigação sobre a API em Rust), developers.google.com/search/blog, blogs.bing.com/search, deepmind.google/discover/blog, docs.perplexity.ai/changelog e blog.google; cruzado com o news-feed de 24 a 29 nov ("sem modelos novos nem mudanças de preço" em todos os dias). **Nenhum default dos cinco motores obrigatórios mudou.** Sem entrada no methodology-changelog, porque nenhum default mudou.
- **Medido directamente:** 5 corridas `curl` a `https://www.destaque.ai/` (`Accept-Encoding: br`), headers, HTML, JSON-LD, `hreflang`, `robots.txt`, `llms.txt`, `llms-full.txt`, `index.md`, `sitemap.xml` (170 URLs, cruzado com o `llms.txt`), 27 rotas, `/imprensa` (JSON-LD `NewsArticle`, 17 peças); redireccionamento por país (#273) testado com user-agent normal e Googlebot; `list_deployments` (produção, desde 23 nov) e `get_runtime_errors` (7 dias) em `destaque-ai` e `destaque-ai-tracker`; API do Wikidata.
- **Origem das corridas:** o contentor não está em Portugal. O header `x-vercel-id` mostra a edge `iad1` (EUA, leste), como nas semanas anteriores. O TTFB é comparável semana a semana; não é um TTFB "a partir de PT".
- **Teste multi-motor: 32 prompts + LR1, LR2 + 2 pesquisas (entidade, imprensa)**, via três sub-agentes de `WebSearch` (modo standard), entre 08:10:15 e 08:10:37 UTC. Fixos: GD1-8, GP1-9, V1-5 (22) mais LR1-2. Rotativos desta semana: DC1 (branded, contra a AppLabx), LR3, LR4, FS5, FS6 (nenhum usado nas duas semanas anteriores) e GE1, GE3, DC3, FS7, PC4 (os mais antigos do conjunto de 16 nov). **É um proxy:** o `WebSearch` corre a partir dos EUA e devolve síntese e ligações. Não é ChatGPT, Perplexity, Google AI Mode, Claude ou Bing Copilot como produto (sem sessão de browser nem API; 20.ª semana). Os modelos activos de cada motor ficam registados abaixo, mas o proxy não os exercita. Os sub-agentes não abriram páginas; "na síntese" quer dizer no texto devolvido.
- **Não verificável:** PageSpeed Insights (`429`, quota diária esgotada, pedido por volta das 08:30 UTC; 5.ª semana seguida); Knowledge Panel, Bing Places, Google Business Profile, pai.pt, GSC, GA4 e BWT (sem acesso). O Wikidata respondeu pela primeira vez em quatro semanas (ver §9).
- **Janela:** o core update de novembro da Google terminou a 24 nov. A semana de 25 nov a 1 dez inclui a Black Friday, e o core update de dezembro está pré-anunciado sem data. A variação desta semana no proxy continua a não ser atribuível ao trabalho no site.

---

## 1. Sumário executivo

**Score global: 74,9/100 (75 arredondado; +0,2 vs. 23 nov). Banda: Good.** Sobem Schema (+1), Autoridade e PR (+2) e E-E-A-T (+1); desce SEO Técnico (−1); as restantes ficam iguais.

Visibilidade em respostas de IA: **6 de 32 prompts (19%)** com destaque.ai na síntese (8/32 a 23 nov). Nos 22 fixos: **6/22 (27%) contra 8/22**, o valor mais baixo desde 26 out (3/22). GD 3/8 (GD3, GD5, GD8; saem GD1, GD6 e GD7); V 3/5 (V1, V2, V5; V2 volta); GP 0/9; LR 0/2; rotativos 0/10. É 1.º nome em GD3, GD5, V1 e V5; 2.º em GD8 (atrás da AISO Hub) e V2. **A fonte continua a ser só Clutch e Sortlist: nenhuma página de destaque.ai apareceu como fonte ou ligação em 36 pesquisas (20.ª semana).** Duas das três perdas em GD são de interpretação: GD6 e GD7 leram "GEO" como observação da Terra e geoespacial. A descida de 8 para 6 cabe no ruído do proxy, mas é a segunda semana em quatro sem subida.

No site, 30 deploys de produção, todos `READY` (#261–#291, 23 a 29 nov), sem nenhum `ERROR` (6 em 34 nas duas semanas anteriores). A semana foi de reescrita: a versão inglesa refeita em 5 lotes a partir do português actual (#279–#289), com uma trava de qualidade a correr no build; correcção de erros factuais nas duas línguas (os 54% da BrightEdge, o "relatório de IA" do Search Console que não existe à parte, #281, #283, #287); páginas legais em inglês e política de cookies corrigida (#278); estrutura para cinco línguas e redireccionamento por país (#273, #274; só PT e EN publicadas); `Organization.logo` passa ao ícone quadrado (#268); Radar só mensal, com arquivo `/radar/mes/2026-10` (#266–#271, #291); 4 peças de imprensa novas em `/imprensa` (#263, #264). Sitemap: 165 → 170 URLs, `lastmod` mais recente 28 nov.

### Scorecard: 12 categorias

| # | Categoria | Score | Δ vs. 23 nov | Nota |
|---|---|---|---|---|
| 1 | SEO Técnico | 90 | −1 | Primeiros erros de runtime no site principal depois de 17 semanas limpas (Radar: 18 timeouts de 300 s); 4 URLs `/en` legais sem `lastmod`; 0 builds `ERROR` em 30 |
| 2 | Performance / CWV | 65 | 0 | TTFB mediana 296 ms (551 ms a 23 nov); HTML 174.999 B, 28.286 B em Brotli; `/radar` 2.300.831 B (+76%); LCP/INP/CLS N/D |
| 3 | SEO On-Page | 95 | 0 | Título 54 caracteres, descrição 151; 1×H1, 14×H2, 15×H3; `alt` 3/19 |
| 4 | Schema | 96 | +1 | `Organization.logo` quadrado (#268); `/imprensa` com 17 `NewsArticle` e `mentions` à organização; artigos com `BlogPosting` + `HowTo` |
| 5 | Imagens | 76 | 0 | 19 `<img>` (15 a 23 nov), 3 com `alt` descritivo (16%) |
| 6 | GEO técnica | 95 | 0 | `llms.txt` 47.051 B, `/servico` já dentro; faltam 3 páginas PT (inclui o arquivo `/radar/mes/2026-10`); o `llms.txt` serve a versão em cache quando o Radar falha |
| 7 | Conteúdo & topical authority | 98 | 0 | 20 artigos revistos (`lastmod` 28 nov), sem tema novo; GP 0/9 pela 9.ª semana |
| 8 | Entidade | 80 | 0 | Wikidata confirmado sem item (destaque.ai e Periscopy); directórios ainda dizem "consultora de GEO, fundada em 2025"; E1 e E2 sem resultado |
| 9 | Autoridade & PR | 55 | +2 | 4 peças de novembro sobre o estudo da Black Friday (Executive Digest, Marketeer, Forever Young, e-konomista); ECO, Expresso, Negócios ainda 0 |
| 10 | Social & community | 37 | 0 | Não re-amostrado |
| 11 | E-E-A-T | 74 | +1 | Erros factuais corrigidos nas duas línguas; inglês reescrito com revisão britânica; autor `#fundador` nos artigos |
| 12 | Medição | 38 | 0 | Tracker 7 → 6 grupos; Gemini `402` ausente da janela; `/api/public/radar` com 66 timeouts (23 utilizadores) |

Soma 899; média 74,9.

### Top findings

1. **O Radar está a falhar em produção, nos dois projectos, e o site principal deixou de ter zero erros (P1).** Em `destaque-ai`, depois de 17 semanas sem erros de runtime: 18 `Task timed out after 300 seconds` em 12 rotas `/radar/setor/*` e `/radar/metodologia` (23 nov 12:59 a 25 nov 16:43 UTC), 12 "Radar: a leitura falhou; fica a versão anterior em cache" (23 nov) e 8 "llms.txt: a leitura do Radar falhou" (25 e 26 nov). No Tracker, a origem provável: `/api/public/radar` e `/api/public/radar/pedido` com **66 timeouts de 300 s, 23 utilizadores**, o último a 27 nov 20:14 UTC (24 timeouts, em quatro rotas, a 23 nov). O fallback para cache funcionou: todas as rotas testadas hoje respondem 200 e o `llms.txt` serve o Radar. Mas uma leitura que demora mais de 5 minutos, numa página cujo HTML passou de 1,31 MB para 2,30 MB numa semana, é o risco técnico mais concreto do site.
2. **Visibilidade no proxy desce para 6/22 e continua toda a vir de dois directórios desactualizados.** As 6 menções repetem o texto do Clutch e do Sortlist: "consultora de GEO sediada em Lisboa, focada em empresas B2B SaaS", "fundada em 2025, por isso tem histórico curto" (GD3) e "a página do Sortlist ainda não tinha avaliações de clientes" (GD5). Nenhuma diz agência, SEO ou Periscopy. O item de 23 nov (reescrever os perfis, pedir avaliações) continua por fazer, e a falta de avaliações passou a ser dita em voz alta por um motor. Concorrente que ganha peso: a AISO Hub (Lisboa) aparece à frente da destaque.ai em GD8 com uma avaliação no Clutch e um guia próprio de agências portuguesas, e volta em LR2.
3. **A marca não existe como entidade fora dos directórios.** E1 ("destaque.ai Periscopy Lisboa") devolve eventos da Web Summit e sugere que "Periscopy" pode ser "a misspelling"; E2 confunde "destaque" com os Destaques do Google Notícias no Brasil; DC1 (destaque.ai contra AppLabx) não encontra nada sobre nenhuma das duas. O Wikidata, agora verificável, não tem item para destaque.ai nem para Periscopy. As 17 peças de imprensa e as 4 novas de novembro ainda não chegaram ao índice que o proxy lê.
4. **Sem menção negativa nem alucinada.** "Fundada em 2025" e "Lisboa" estão certos. As descrições de V2 ("mede a visibilidade das empresas em assistentes como ChatGPT, Claude, Gemini e Perplexity, e conduz investigação própria") e GD8 ("published two studies on the visibility of Portuguese companies in AI assistants") são correctas. Reservas: "histórico curto" (GD3) e "sem avaliações" (GD5), ambas verdadeiras. **Protocolo de crise (SKILL.md §14) não accionado.**
5. **Os prompts de problema e preço continuam entregues ao português do Brasil.** GP: 1 domínio `.pt` em 9 respostas (marketeer.sapo.pt, em GP9); GP3, GP6, GP7 e GP9 em PT-BR. Rotativos: 7 de 10 respostas em PT-BR; os `.pt` que aparecem são repositórios académicos e anúncios de emprego. PC4 cita preços sem fonte portuguesa: "$3.000 a $8.000 por mês" (guia de 2026, provavelmente omidsaffari.com), "1.500 a 5.000 dólares por mês" (provavelmente o seo.com). A destaque.ai tem artigos sobre GEO vs. AEO e sobre o que inclui uma auditoria técnica, mas DC3 e GE3 não os encontram.
6. **NAP: Porto no texto, não na morada (3.ª semana).** "Porto" aparece 12 vezes no HTML da homepage e o menu tem "Agência SEO no Porto"; o JSON-LD continua com `addressLocality: Lisboa` e o Porto só em `areaServed`. Em LR4 ("que agência de SEO para B2B recomendam no Porto?") aparecem a 42DM e a Webcomum, não a destaque.ai, apesar de `/agencia-seo-porto` existir (200, 17.215 B comprimidos).

### O que já está forte

Trinta deploys numa semana sem um build falhado. 19 user-agents no `robots.txt`, todos com `Content-Signal: search=yes, ai-input=yes, ai-train=yes` e `Disallow: /api/`. Server-rendered (`x-nextjs-prerender: 1`). `llms.txt` em paridade com o sitemap PT, menos 3 páginas. Versão Markdown da homepage (`/index.md`, 14.956 B) anunciada no header `Link`. `hreflang` pt-PT, en e x-default. O redireccionamento por país (#273) não redirecciona pedidos dos EUA nem o Googlebot (testado em 4 rotas): o índice continua a ver a versão portuguesa. As menções que existem são positivas e, quando têm números, correctos. A imprensa cresceu de 13 para 17 peças em `/imprensa`, todas com `NewsArticle` e `mentions`.

---

## 2. Contexto de negócio

destaque.ai (Tuasunt, Lda.), Lisboa (o texto do site acrescenta Porto); fundada 2025; fundador Eduardo Mendonça; OpenAI Select Partner (JSON-LD). "Tech Marketing Agency portuguesa, de consultoria e software" (`llms.txt`): auditoria gratuita, medição semanal com o Periscopy em doze motores e superfícies, execução das correcções. Radar mensal em `/radar` (15 setores, agora só mensal, com arquivo por mês), `/perguntas`, `/imprensa`, estudos em `/estudo/…`. Novo esta semana: estrutura para cinco versões do site (pt, br, en, es, fr; só pt e en publicadas) e regra do fundador de 28 nov, "todo novo PR e alteração é pra todas as línguas" (#272). `Organization.sameAs`: LinkedIn, Crunchbase, Clutch (sem Wikidata nem Sortlist).

## 3. Plataforma

Vercel (Next.js); projectos `destaque-ai`, `destaque-ai-tracker`, `destaque-ai-commercial`, `destaque-ai-deck-builder`. Desde 23 nov: **30 deploys de produção, todos `READY`** (#261–#291), 0 `ERROR`. Os testes passaram a correr no build (#279), o que explica parte do volume e nenhuma falha. O Radar lê dados do Tracker em tempo de pedido; quando a leitura passa dos 300 s, a página serve a versão em cache (finding 1). Toda a superfície auditada é resolúvel dentro da plataforma.

## 4. Performance

TTFB (5 corridas `curl`, `Accept-Encoding: br`, 08:10 UTC): 660, 636, 273, 296, 198 ms; **mediana 296 ms** (551 ms a 23 nov, 395 ms a 16 nov). `x-vercel-cache: HIT`, `age` 467 s; a variação vem sobretudo do proxy do ambiente e da edge `iad1`. HTML 174.999 B descodificado (+4.909 B), 28.286 B em Brotli. LCP/INP/CLS: **N/D** (PSI `429`). **`/radar`: 2.300.831 B descodificados (1.309.400 B a 23 nov, +76%; 218.763 B comprimidos)**, treze vezes a homepage; o arquivo `/radar/mes/2026-10` pesa o mesmo (2.266.426 B). É o maior risco de performance do site e coincide com os timeouts do finding 1.

## 5. SEO on-page

Título "Agência SEO e de visibilidade no ChatGPT · destaque.ai" (54 caracteres). Meta description de 151 caracteres, sem mudança. H1 "A sua empresa no Google e nas respostas da IA"; 14×H2, 15×H3. `og:image:alt` presente. `hreflang` pt-PT, en, x-default. 19 imagens, 3 com `alt` (as vazias são ícones decorativos dos motores). 200 em `/en`, `/radar`, `/radar/metodologia`, `/radar/mes/2026-10`, `/imprensa`, `/casos`, `/sobre`, `/perguntas`, `/playbook`, `/blog`, `/servico`, `/seo-local`, `/geo-fintech-portugal`, `/mapa-do-site`, `/consultoria-geo-portugal`, `/agencia-seo-lisboa`, `/agencia-seo-porto`, `/en/privacy`; `301` em `/agencia-geo`; `307` em `/radar/setor`; 404 em `/en/radar`, `/estudio`, `/setores`, `/fr`. Higiene bilingue: a versão inglesa foi reescrita a partir do português actual, com trava de calques e blocos partidos no build (#279).

## 6. SEO técnico

- `sitemap.xml`: **170 `<loc>`** (165 a 23 nov), 69 em `/en`, 18 do Radar (entra `/radar/mes/2026-10`); `lastmod` em 166, mais recente 2026-11-28. **Sem `lastmod`: `/en/privacy`, `/en/cookies`, `/en/terms`, `/en/ai-usage`** (páginas novas de #278; a 23 nov todas as URLs tinham `lastmod`).
- `robots.txt`: 2.184 B, 19 `User-Agent`, `Disallow: /api/` e `Content-Signal` uniformes; `Sitemap` declarado. Bingbot, `Meta-WebIndexer` e `Amzn-SearchBot` cobertos por `*`. Sem mudança.
- JSON-LD homepage (2 blocos): `Organization`, `Person`, `WebSite`, `WebPage`, `Service`, `FAQPage`/`Question`/`Answer`, `SpeakableSpecification`, `ProgramMembership`, `OfferCatalog`, `Brand`, `Place`, `PostalAddress`, `ContactPoint`, `Audience`, `City`, `Country`, `ImageObject`, `Thing`.
- Headers: HSTS (63072000), `x-frame-options: DENY`, `nosniff`, `referrer-policy`, `permissions-policy`; **CSP só `report-only`** (20.ª semana). `Link` com `llms.txt`, `agent-skills/index.json` (200, 713 B) e `/index.md`.
- Redireccionamento por país (#273): `307` privado, sem cache, para a versão na língua do país quando existe. Com só PT e EN publicadas, não observado a partir dos EUA, nem com Googlebot, nem com cookie `dst-lang=en`. Quando as versões es, fr e br forem publicadas, convém excluir os robôs de pesquisa e de IA explicitamente (ver backlog).

## 7. AI / LLM visibility (GEO técnica)

`llms.txt` 47.051 B (+298) e `llms-full.txt` 65.252 B: 200, abrem com título `#`. Das 101 páginas PT do sitemap, 3 não estão no `llms.txt`: `/laboratorio/marcador-quorvintela`, `/mapa-do-site` e `/radar/mes/2026-10` (o `/servico` entrou). As 69 `/en` também não (decisão de manter o `llms.txt` em PT). Multimodal: `ImageObject` na homepage, `alt` em 3 de 19 imagens.

| Motor | Modelo default (`models.md`, 30 nov) | Testado ao vivo? |
|---|---|---|
| ChatGPT | GPT-5.6 Sol (pagos); Free/Go `gpt-5.6-luna`; GPT-6.2 Sol só em Work e Codex | Não (20.ª semana) |
| Perplexity | Sonar Pro / Sonar | Não |
| Google AI Mode | Gemini 4 Hydrogen (desde 12 nov) | Não |
| Claude | Sonnet 5 (Free/Pro) | Não |
| Bing Copilot | GPT-5 via Azure OpenAI | Não |

| Bloco | Prompts | destaque.ai na síntese | Nota |
|---|---|---|---|
| GD1-8 | 8 | **3** (GD3, GD5, GD8) | Clutch/Sortlist; GD1 volta a AppLabx, Claneo, Bluesoft; GD2 lido como consultoria de IA geral; GD6 e GD7 lidos como geoespacial |
| GP1-9 | 9 | **0** | 1 `.pt` (Marketeer, GP9); 4 de 9 em PT-BR |
| V1-5 | 5 | **3** (V1, V2, V5) | V2 volta (2.º); V3 sem fonte de GEO; V4 lê "GEO" como geotecnia |
| Rotativos (10) | 10 | 0 | DC1, GE1, GE3, DC3, LR3, LR4, FS5, FS6, FS7, PC4; DC1 repete o nome da pergunta e diz que não encontrou nada |
| **Total** | **32** | **6 (19%)** | + LR1, LR2: 0/2; E1 0; E2 0 |

Série dos fixos: 26 out 3/22; 2 nov 8/22; 9 nov 8/22; 16 nov 7/22; 23 nov 8/22; **30 nov 6/22**. Posição quando aparece: 1.º em GD3, GD5, V1, V5; 2.º em GD8 e V2.

Detalhe por prompt com menção (08:10 UTC, proxy `WebSearch`):
- GD3: 1.º de 4. "consultoria de Generative Engine Optimization (GEO) sediada em Lisboa, focada em empresas B2B SaaS. Foi fundada em 2025, por isso tem histórico curto." Fonte: clutch.co/profile/destaqueai. Neutro.
- GD5: 1.º de 4. "Segundo o Clutch, foi fundada em 2025, e a página do Sortlist ainda não tinha avaliações de clientes." Fontes: sortlist.com, sortlist.co.uk, clutch.co. Neutro.
- GD8: 2.º de 6, atrás da AISO Hub. "a Generative Engine Optimization (GEO) consultancy based in Lisbon […] published two studies on the visibility of Portuguese companies in AI assistants". Neutro a positivo.
- V1: 1.º de 3. "consultoras e ferramentas portuguesas, como a destaque.ai, sediada em Lisboa e focada em SaaS B2B". Neutro.
- V2: 2.º de 3. "mede a visibilidade das empresas em assistentes como ChatGPT, Claude, Gemini e Perplexity, e conduz investigação própria sobre visibilidade em IA no mercado português." Positivo.
- V5: 1.º de 6. "É a opção mais alinhada com o perfil da vossa empresa." Positivo; a única recomendação explícita.

---

## 8. Conteúdo e autoridade temática

Semana de revisão, não de temas novos: 20 artigos do blog com `dateModified` 28 nov, a versão inglesa reescrita em 5 lotes, e erros factuais corrigidos nas duas línguas (os 54% da BrightEdge; o tráfego do AI Mode entra no relatório Desempenho do Search Console, tipo "Web", não num relatório à parte). Radar de outubro arquivado em `/radar/mes/2026-10`. Os artigos que respondem a prompts do teste continuam sem aparecer: `/blog/geo-vs-aeo-diferencas` (DC3), `/blog/o-que-inclui-audit-tecnico-geo` (GE3, que o motor leu como auditoria de sistemas de IA), `/blog/como-aparecer-google-ai-mode-2026` (GP3, respondido em PT-BR). Sem peça PT-PT com dados próprios para GP1-9 nem para preço (PC4). Oportunidade do news-feed: a documentação da Google de 24 nov sobre como o AI Overviews e o AI Mode escolhem links, e que o Google-Extended não afecta a inclusão na pesquisa, não tem explicação em PT-PT; responde a GP2 e GP3 (item novo, P2).

## 9. Entidade e marca

**Wikidata verificável pela primeira vez desde 2 nov:** `wbsearchentities` devolve zero resultados para "destaque.ai" (pt) e "Periscopy" (en). E1 não reconhece nenhum dos nomes ("Periscopy" pode ser "a product, a team, or a misspelling"); E2 confunde a marca com a palavra comum "destaque". `sameAs` com 3 entradas, sem Sortlist (fonte de 3 das 6 menções desta semana) nem Wikidata. Os directórios descrevem a empresa de antes de 10 nov (finding 2). NAP: finding 6.

## 10. Autoridade e PR

`/imprensa` passa de 13 para **17 peças**, com 4 de novembro, todas sobre o estudo da Black Friday (assistentes de IA a recomendar lojas): Executive Digest (19 nov, "Black Friday: 9 em 11 assistentes de IA ainda mandam comprar na MediaMarkt"), Marketeer (21 nov), Forever Young (21 nov) e e-konomista (23 nov, Cláudia Pereira, com ligação ao estudo). Datas e títulos lidos no JSON-LD da página; as peças não foram abertas na origem nesta execução. Antes: Marketeer ×3 (set), Lusa e retomas (22–24 out: Público, SAPO, DN Madeira, Observador, Rádio Comercial, M80, Smooth FM, Cidade FM, O Antagonista). Tier-1 de negócios (ECO, Expresso, Negócios, Jornal Económico): ainda 0. A Marketeer volta a ser o único `.pt` recorrente nas respostas (GP9, V1, V2, GD4), mas a citar a Buzzvel/Semantika.

## 11. Social e comunidade

Não re-amostrado. Estado de 5 out: LinkedIn 96 vs. 250 seguidores (contraditório); HN, X, Reddit: nada.

## 12. E-E-A-T

Os artigos apontam `author` para `#fundador` (`Person` com LinkedIn, ORCID e página de autor no periscopy.ai) e usam `BlogPosting`, com `HowTo` onde há passos. A correcção pública de erros factuais nas duas línguas é o sinal de E-E-A-T mais forte da semana. Continua a faltar avaliação de cliente visível nos directórios: GD5 di-lo explicitamente.

## 13. Medição

`destaque-ai`: **8 grupos de erro** (0 a 23 nov): ver finding 1. `destaque-ai-tracker`: **6 grupos** (7 a 23 nov).
- **Timeouts de 300 s em `/api/public/radar` e `/api/public/radar/pedido`:** 66 ocorrências, 23 utilizadores, última 27 nov 20:14 UTC.
- **DataForSEO `Internal SE Server Error` → SerpApi:** 11 (46 a 23 nov), última 24 nov 17:35 UTC.
- `claude/claude-sonnet-5 (augmented)`: 4 timeouts de 180 s; `perplexity/sonar-pro (augmented)`: 3 `429`; ambos a 24 nov 17:25 UTC, no mesmo lote.
- `[weekly-audit] fan-out: 3 de 4 lotes sem sucesso` (sem resposta em 240 s; "o lote continua a correr e grava por si"): 1, a 24 nov 17:25 UTC. Sem `Invalid body`.
- `22P02 invalid input syntax for type json` em `/api/ingest/ui-observation`: 2 (24 nov).
- **Ausentes da janela:** Gemini `402` (42 a 23 nov), DeepSeek, Mistral, Supabase Auth `429`, Stripe.
- GSC, GA4, BWT AI Performance: sem acesso. O news-feed de 29 nov lembra que a leitura limpa do core update de novembro é 2 a 8 dez contra 27 out a 2 nov, e que o core de dezembro pode começar antes.

## 14. Posicionamento e concorrência

Concorrentes recorrentes no proxy: **AISO Hub** (Lisboa; à frente em GD8, volta em LR2, com avaliação no Clutch e guia próprio de agências em aisohub-website.pages.dev), AppLabx (GD1, com listicle próprio "top 10 GEO agencies in Portugal in 2026"), Claneo (GD1, GD7, V1, V5), Bluesoft (GD1, V5), Buzzvel/Semantika (GD4, GD5, V1, V2), Diogo Cortez (GD3, V5), Reach AI (GD5, V2, via portugalglobal.pt, nov 2026). Novos: 42DM e Webcomum (LR4, Porto), Eskimoz (GD1). DC1 mostra que nenhuma página compara a destaque.ai com a AppLabx; a AppLabx publica o ranking onde se põe em 1.º.

News-feed 24 a 29 nov, o que muda para a destaque.ai:
- **Google: atribuição e factualidade nas funcionalidades de IA, e Google-Extended (24 nov):** confirma que o AI Overviews e o AI Mode partem de páginas indexadas e elegíveis para snippet, e que o Google-Extended não afecta a inclusão. O `robots.txt` da destaque.ai já deixa passar tudo; nada a mudar no site. Oportunidade editorial em PT-PT (item novo, P2).
- **Core update de novembro concluído (24 nov); dezembro pré-anunciado:** a série do Tracker para a própria destaque.ai deve marcar 24 nov e, quando começar, o arranque de dezembro.
- **Salesforce Palmata (18 nov):** um monitor de visibilidade em IA com distribuição pelo Marketing Cloud entra no mercado do Periscopy. Afecta o deck de concorrência, não o site.
- **Ahrefs França (26 nov):** −24,4% de CTR líquido com AIO nos três primeiros meses. Número útil para clientes; para a destaque.ai, nenhuma acção no site.
- **Perplexity Time Machine (`snapshot_as_of`):** a Perplexity guarda cópias datadas; útil para verificar que versão do Clutch e do Sortlist ela tem, depois de reescritos.
- **Anúncios nos AI Overviews do Bing em PT:** continua por verificar de primeira mão (precisa de uma pessoa com browser em Portugal); item de 23 nov mantém-se.
Sem urgência nova inventada: nenhum gatilho do news-feed obriga a mexer no site esta semana.

## 15. Plano em 4 horizontes

**H1 (semana 1-2)**
| Acção | Categoria | Esforço | Aprovação |
|---|---|---|---|
| Pôr limite de tempo curto à leitura do Radar ao Tracker (servir cache logo, refrescar em segundo plano) e ver porque `/api/public/radar` passa dos 300 s | Técnica / Medição | 2-4 h | Não precisa |
| Reescrever as descrições Clutch e Sortlist (PT e EN) com a frase do `llms.txt`; pedir 2-3 avaliações de clientes | Entidade | 1 h + pedidos | Fundador |
| Acrescentar o perfil Sortlist ao `Organization.sameAs` | Entidade | 15 min | Não precisa |
| Alinhar o NAP: `PostalAddress` do Porto no JSON-LD, ou trocar "sedes" por outra palavra | Entidade | 30 min | Fundador |
| `lastmod` nas 4 páginas legais inglesas do sitemap | Técnica | 15 min | Não precisa |

**H2 (semana 3-6)**
- Cortar o HTML do `/radar` e do arquivo mensal abaixo de 500 KB (dados do gráfico carregados à parte); decidir `/en/radar`; pôr `/radar/mes/*` no `llms.txt`.
- Peças PT-PT com dados próprios e autor nomeado: como o Google escolhe links no AI Overviews e no AI Mode (doc de 24 nov; GP2, GP3), preço de uma auditoria de GEO em Portugal (PC1, PC3, PC4), e uma página de comparação honesta com as agências que os motores nomeiam (DC1, DC5).
- Abrir na origem as 4 peças de novembro; pitch ao ECO, Expresso e Negócios com o Radar de novembro.
- Re-testar GD1, GD6, GD7 e LR4 a partir de 7 dez, já com os directórios reescritos.

**H3 (semana 7-12)**
- Item Wikidata (destaque.ai e Periscopy), apoiado nas 17 peças de `/imprensa`.
- Excluir explicitamente robôs de pesquisa e de IA do redireccionamento por país antes de publicar es, fr e br.
- Repetir os 22 prompts fixos com sessão real nos cinco motores obrigatórios.

**H4 (90+ dias)**
- Ligar GSC (com `brandedClassification`), GA4 (canal "AI") e BWT AI Performance à leitura semanal.
- Presença mínima em GitHub, Reddit e HN, se o custo editorial se justificar.
- CSP de Report-Only a enforced.

## 16. Nota de encerramento

O score fica praticamente parado em 74,9/100 (+0,2). Foi uma semana de muito trabalho no site (30 deploys sem uma falha, inglês reescrito, erros factuais corrigidos, quatro peças de imprensa novas) que não se vê nas respostas de IA, porque as respostas não lêem o site: lêem dois directórios com a descrição de outubro. A visibilidade no proxy desce de 8 para 6 em 22. Os dois trabalhos com mais retorno por hora são os mesmos da semana passada, e nenhum é código: o texto e as avaliações do Clutch e do Sortlist. O trabalho de código mais urgente é o Radar, que demora mais de cinco minutos a ler quando falha e quase duplicou de peso numa semana. Nas restantes categorias técnicas o que falta é pequeno. Medição, Autoridade e Social continuam a precisar de trabalho que o site sozinho não resolve.
