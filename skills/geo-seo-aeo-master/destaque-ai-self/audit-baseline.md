# destaque.ai self-audit baseline

**Data da auditoria:** 7 dezembro 2026, 08:08–08:40 UTC. **Execução:** vigésima corrida do Routine `destaque-ai-self-audit-weekly`, sete dias depois da anterior (30 nov): décima terceira execução consecutiva sem hiato.
**Método:** SINAL (Sistema Integrado destaque.ai de Notabilidade em AI search e LLMs), 8 dimensões / 12 categorias / 16 secções, per `../SKILL.md` § Methodology: SINAL.

## Nota de metodologia (ler antes do resto)

- **models.md:** última entrada a 30 nov, 7 dias antes (o limite é "mais de 7"); o daily-agent absorveu mudanças a 2 e 4 dez (Gemini 2.5 descontinuado, Carbon/Argon sem preço introdutório, Sonnet 4.5 retirado da API, Neon selectável no AI Mode para Pro/Ultra). **Verificação leve feita** e registada em models.md (entrada de 7 dez): leitura directa com `curl` (todas 200) de openai.com/news/rss.xml (últimos 12 itens, 2 a 5 dez, nenhum modelo; o mais recente é a declaração conjunta sobre criptografia), anthropic.com/news (itens de 2 a 5 dez, nenhum modelo), developers.google.com/search/blog, blogs.bing.com/search, deepmind.google/discover/blog e docs.perplexity.ai/changelog. **Nenhum default dos cinco motores obrigatórios mudou.** A página do Claude Sonnet 5 aparece marcada "Legacy" (news-feed 7 dez), sem anúncio de mudança do modelo do claude.ai Free/Pro: a linha mantém-se.
- **Medido directamente:** 5 corridas `curl` a `https://www.destaque.ai/` (`Accept-Encoding: br`), headers, HTML, JSON-LD, `hreflang`, `robots.txt` (também como Googlebot, por causa da correcção da Google de 2 dez sobre `429`/`5xx`), `llms.txt`, `llms-full.txt`, `index.md`, `sitemap.xml` (177 URLs, cruzado com o `llms.txt`), 22 rotas, `/imprensa` (18 `NewsArticle`), o estudo novo `/estudo/comercio-local-portugal-2026`; `list_deployments` (desde 30 nov) e `get_runtime_errors` (7 dias) em `destaque-ai` e `destaque-ai-tracker`.
- **Origem das corridas:** o contentor não está em Portugal; o header `x-vercel-id` mostra a edge `iad1` (EUA, leste), como nas semanas anteriores. O TTFB é comparável semana a semana, não é um TTFB "a partir de PT".
- **Teste multi-motor: 32 prompts + LR1, LR2 + 2 pesquisas de entidade (E1, E2)**, via três sub-agentes de `WebSearch` (modo standard), entre 08:09:33 e 08:09:50 UTC. Fixos: GD1-8, GP1-9, V1-5 (22) mais LR1-2. Rotativos desta semana: GE5, DC5, FS1, FS4, PC2 (nenhum usado nas três semanas anteriores) e GE2, GE4, DC2, FS2, PC1 (os mais antigos do conjunto de 23 nov). **É um proxy:** o `WebSearch` corre a partir dos EUA e devolve síntese e ligações. Não é ChatGPT, Perplexity, Google AI Mode, Claude ou Bing Copilot como produto (sem sessão de browser nem API; 21.ª semana). Os modelos activos de cada motor ficam registados abaixo, mas o proxy não os exercita. Os sub-agentes não abriram páginas; "na síntese" quer dizer no texto devolvido.
- **Não verificável:** PageSpeed Insights (`429`, quota esgotada, pedido às 08:20 UTC; 6.ª semana seguida); Wikidata (limite de pedidos, depois de ter respondido a 30 nov); Knowledge Panel, cartão de navegação do AI Mode nas pesquisas por marca (novo desde 4 dez, precisa de browser), Bing Places, Google Business Profile, pai.pt, GSC (incluindo os relatórios novos de cliques do AIO/AI Mode de 1 dez), GA4 e BWT (sem acesso).
- **Janela:** o core update de dezembro da Google está listado desde 24 nov, sem fim declarado. A variação desta semana no proxy não é atribuível ao trabalho no site.

---

## 1. Sumário executivo

**Score global: 75,5/100 (76 arredondado; +0,6 vs. 30 nov). Banda: Good.** Sobem SEO Técnico (+1), Schema (+1), Conteúdo (+1), Entidade (+1), Autoridade e PR (+1), E-E-A-T (+1) e Medição (+1); as restantes ficam iguais.

Visibilidade em respostas de IA: **7 de 32 prompts (22%)** com destaque.ai na síntese (6/32 a 30 nov). Nos 22 fixos: **7/22 (32%) contra 6/22**. GD 4/8 (GD3, GD5, GD6, GD8; GD6 volta), V 3/5 (V1, V2, V5), GP 0/9 (10.ª semana), LR 0/2, rotativos 0/10. É 1.º nome em GD3, GD5, GD6 e V5; 2.º em GD8 (atrás da AISO Hub), V1 e V2 (atrás da Semantika, nas duas). **A fonte continua a ser só Clutch e Sortlist: nenhuma página de destaque.ai apareceu como fonte ou ligação em 36 pesquisas (21.ª semana).** Pela primeira vez, a pesquisa de marca E2 ("destaque.ai agência") devolve a empresa certa e separa-a de duas agências brasileiras com nome parecido.

No site, uma semana de pouco volume e uma peça grande: 3 deploys de produção, todos `READY` (#293–#295, 6 dez), contra 30 na semana anterior. O #293 publica o estudo "Os invisíveis: o comércio local nas respostas da IA" (sete páginas, 20 cidades, 12 setores, `Dataset` com `DataDownload`, página `/datasets`); o #294 junta a `/imprensa` um artigo de opinião na Briefing (30 nov). No ramo do estudo houve 3 builds de pré-visualização em `ERROR` e 10 cancelados, todos corrigidos antes de entrar em produção. **Os erros de runtime do Radar desapareceram:** 0 grupos em `destaque-ai` (8 a 30 nov) e nenhum timeout em `/api/public/radar` no Tracker (66 a 30 nov). Sitemap: 170 → 177 URLs, `lastmod` mais recente 6 dez.

### Scorecard: 12 categorias

| # | Categoria | Score | Δ vs. 30 nov | Nota |
|---|---|---|---|---|
| 1 | SEO Técnico | 91 | +1 | 0 erros de runtime no site (8 grupos a 30 nov); 0 builds de produção em `ERROR`; `/radar/mes/2026-11` responde 200 mas não está no sitemap; 4 URLs `/en` legais ainda sem `lastmod` |
| 2 | Performance / CWV | 65 | 0 | TTFB mediana 262 ms (296 ms a 30 nov); HTML 175.033 B, 28.286 B em Brotli; `/radar` 2.300.831 B (igual), `/radar/mes/2026-11` 2.300.508 B; LCP/INP/CLS N/D |
| 3 | SEO On-Page | 95 | 0 | Título 54 caracteres, descrição 151; 1×H1, 14×H2, 15×H3; `alt` 3/19 |
| 4 | Schema | 97 | +1 | Estudo novo com `Dataset` + `DataDownload`, `Article`, `BreadcrumbList`, `ItemPage`; `/imprensa` com 18 `NewsArticle` |
| 5 | Imagens | 76 | 0 | Homepage 19 `<img>`, 3 com `alt` (16%); estudo 7 `<img>`, 3 com `alt`; fotografia de capa com crédito ao estabelecimento |
| 6 | GEO técnica | 95 | 0 | `llms.txt` 48.863 B (+1.812), já com o estudo novo; faltam 4 páginas PT do sitemap e o `/radar/mes/2026-11`, que não está em lado nenhum |
| 7 | Conteúdo & topical authority | 99 | +1 | Estudo próprio novo (comércio local, 20 cidades, dados descarregáveis); GP 0/9 pela 10.ª semana |
| 8 | Entidade | 81 | +1 | E2 encontra a empresa certa pela primeira vez; E1 continua sem resultado; Wikidata sem item (verificado a 30 nov); directórios ainda com "consultora de GEO" |
| 9 | Autoridade & PR | 56 | +1 | Briefing (30 nov, opinião) em `/imprensa`, 18 peças; ECO, Expresso, Negócios ainda 0 |
| 10 | Social & community | 37 | 0 | Não re-amostrado |
| 11 | E-E-A-T | 75 | +1 | Estudo com revisão independente registada nos commits, citação do fundador e contacto de imprensa nomeado; autor `#fundador` nos artigos |
| 12 | Medição | 39 | +1 | Tracker 6 → 5 grupos; timeouts do Radar e falhas do fan-out ausentes; os relatórios novos do Search Console (1 dez) existem mas não foram lidos |

Soma 906; média 75,5.

### Top findings

1. **Visibilidade no proxy volta a 7/22, mas continua toda a vir de dois directórios, e um concorrente local passa à frente em duas respostas.** As 7 menções repetem o texto do Clutch e do Sortlist: "consultoria de GEO sediada em Lisboa, focada em empresas B2B SaaS", "fundada em 2025, por isso tem pouco histórico" (GD3). Em V5 a mesma frase passa a reserva explícita: "foi fundada em 2025, o que é pouco histórico para um processo de M&A". Em V1 e V2 a **Semantika** (ferramenta portuguesa de monitorização, da Buzzvel) aparece antes da destaque.ai, e V2 descreve a destaque.ai só como ferramenta que "mede a visibilidade em assistentes de IA", sem a parte de agência. Nenhuma resposta diz agência, SEO ou Periscopy. O item de 23 nov (reescrever os perfis, pedir avaliações) continua por fazer, pela 3.ª semana.
2. **O Search Console passou a mostrar cliques e quota de presença em respostas de IA (1 dez), e a destaque.ai ainda não leu os seus.** O news-feed marcou alerta do fundador, com leitura até 4 dez e artigo até 9 dez. É a primeira medição de presença no AI Overviews e no AI Mode dada pela própria Google, em faixas de 20 pontos e só acima de 100 impressões. Para a categoria Medição (39/100, a segunda mais baixa) é a forma mais barata de passar a ter um número primário sobre a própria marca. Esta auditoria não tem acesso ao GSC; o item fica no backlog como P1.
3. **O Radar estabilizou, mas o arquivo de novembro ficou fora do sitemap e do `llms.txt`.** Zero timeouts de 300 s nos dois projectos em 7 dias, depois de 18 + 66 na semana anterior; não há commit que o explique, por isso pode ter sido a carga e não uma correcção. `/radar/mes/2026-11` responde 200 com 2.300.508 B, mas o sitemap só lista `/radar/mes/2026-10`, e o `llms.txt` não tem nenhum dos dois. O HTML do `/radar` não desceu (2,30 MB, treze vezes a homepage).
4. **Sem menção negativa nem alucinada.** "Fundada em 2025", "Lisboa", "B2B SaaS" e "dois estudos sobre a visibilidade de empresas portuguesas" (GD8) estão certos. GD5 chama-lhe "a candidata mais alinhada" e avisa que a descrição é declarada pela própria empresa num directório. E2 cita "cerca de 10 membros na equipa" a partir do Sortlist; é um dado do directório, não uma invenção do motor, e convém confirmar que está certo. **Protocolo de crise (SKILL.md §14) não accionado.**
5. **Os prompts de problema, avaliação e preço continuam entregues ao português do Brasil e a fontes estrangeiras.** GP: 1 domínio `.pt` em 9 respostas (marketeer.sapo.pt em GP9, sem citação no texto). Rotativos: 8 de 10 respostas em PT-BR e 2 `.pt` em cerca de 157 resultados (zaask.pt, em PC2). PC1 dá "US$500 a 1.000" por uma auditoria de GEO, de um único consultor americano (alejandrorioja.com); PC2 dá médias da Zaask (80 a 1.500 EUR; 28,9 EUR/hora em Lisboa). DC5 ("como se comparam as agências de GEO em Lisboa?") diz que não encontrou comparação directa e nomeia Bluesoft, Webtonic, Fullsix, Gigantic e Forrest. Uma página PT-PT com preços e comparação honesta não tem concorrência no índice que o proxy lê.
6. **NAP: Porto no texto, não na morada (4.ª semana).** "Porto" aparece 12 vezes no HTML da homepage; o JSON-LD continua com `addressLocality: Lisboa` e o Porto só em `areaServed`.

### O que já está forte

Zero erros de runtime no site, de volta ao normal depois de uma semana com o Radar a falhar. 19 user-agents no `robots.txt`, todos com `Content-Signal: search=yes, ai-input=yes, ai-train=yes` e `Disallow: /api/`; `robots.txt` responde 200 também como Googlebot (a Google passou a tratar `429` como `5xx` a 2 dez). Server-rendered (`x-nextjs-prerender: 1`). Versão Markdown da homepage (`/index.md`, 14.956 B) anunciada no header `Link`. `hreflang` pt-PT, en e x-default. O estudo novo chega com dados descarregáveis e schema `Dataset`, o formato que as respostas de IA citam quando precisam de um número. As menções que existem são positivas ou neutras e, quando têm números, correctos.

---

## 2. Contexto de negócio

destaque.ai (Tuasunt, Lda.), Lisboa (o texto do site acrescenta Porto); fundada 2025; fundador Eduardo Mendonça; OpenAI Select Partner (JSON-LD). "Tech Marketing Agency portuguesa, de consultoria e software" (`llms.txt`): auditoria gratuita, medição semanal com o Periscopy em doze motores e superfícies, execução das correcções. Radar mensal em `/radar` (15 setores, arquivo por mês), `/perguntas`, `/imprensa`, estudos em `/estudo/…` (nove estudos; o mais recente, "Os invisíveis", sobre o comércio local em 20 cidades) e, novo, `/datasets`. `Organization.sameAs`: LinkedIn, Crunchbase, Clutch (sem Wikidata nem Sortlist).

## 3. Plataforma

Vercel (Next.js); projectos `destaque-ai`, `destaque-ai-tracker`, `destaque-ai-commercial`, `destaque-ai-deck-builder`. Desde 30 nov: **3 deploys de produção, todos `READY`** (#293, #294, #295, todos a 6 dez). No ramo `claude/cool-ride-yiND5-estudo-invisiveis`: 3 pré-visualizações em `ERROR` (a primeira marcada "WIP… por testar"; uma por um tipo em falta que parava o `tsc`) e 10 canceladas, nenhuma em produção. Entre 30 nov e 5 dez não houve deploys de produção. Toda a superfície auditada é resolúvel dentro da plataforma.

## 4. Performance

TTFB (5 corridas `curl`, `Accept-Encoding: br`, 08:08 UTC): 766, 632, 241, 229, 262 ms; **mediana 262 ms** (296 ms a 30 nov, 551 ms a 23 nov). `x-vercel-cache: HIT`; as duas primeiras corridas são as do arranque do proxy do ambiente, como nas semanas anteriores. HTML 175.033 B descodificado (+34 B), 28.286 B em Brotli (igual). LCP/INP/CLS: **N/D** (PSI `429`). **`/radar`: 2.300.831 B descodificados (igual a 30 nov)**; `/radar/mes/2026-11` 2.300.508 B e `/radar/mes/2026-10` 2.266.426 B. Estudo novo: 326.574 B na página principal, o dobro da homepage. `/perguntas` 244.294 B.

## 5. SEO on-page

Título "Agência SEO e de visibilidade no ChatGPT · destaque.ai" (54 caracteres). Meta description de 151 caracteres, sem mudança. H1 "A sua empresa no Google e nas respostas da IA"; 14×H2, 15×H3. `hreflang` pt-PT, en, x-default. 19 imagens, 3 com `alt` (as vazias são ícones decorativos dos motores). 200 em `/en`, `/radar`, `/radar/metodologia`, `/radar/mes/2026-10`, `/radar/mes/2026-11`, `/imprensa`, `/casos`, `/sobre`, `/perguntas`, `/blog`, `/servico`, `/agencia-seo-lisboa`, `/agencia-seo-porto`, `/mapa-do-site`, `/estudo`, `/estudo/comercio-local-portugal-2026`, `/estudo/comercio-local-portugal-2026/dados`, `/datasets`, `/engenharia-de-perguntas`, `/en/privacy`; `301` em `/agencia-geo`; 404 em `/en/radar`. Título do estudo: "Os invisíveis: o comércio local na IA · destaque.ai".

## 6. SEO técnico

- `sitemap.xml`: **177 `<loc>`** (170 a 30 nov), 72 em `/en`, 18 do Radar; `lastmod` em 173, mais recente 2026-12-06 (o estudo, as suas seis subpáginas, `/estudo` e `/datasets`). Os 15 setores do Radar e `/radar` têm `lastmod` 30 nov. **Sem `lastmod`: `/en/privacy`, `/en/cookies`, `/en/terms`, `/en/ai-usage`** (2.ª semana). **Fora do sitemap: `/radar/mes/2026-11`** (200).
- `robots.txt`: 2.184 B, 19 `User-Agent`, `Disallow: /api/` e `Content-Signal` uniformes; `Sitemap` declarado. 200 com user-agent Googlebot. Sem mudança.
- JSON-LD homepage: `Organization`, `Person`, `WebSite`, `WebPage`, `Service`, `FAQPage`/`Question`/`Answer`, `SpeakableSpecification`, `ProgramMembership`, `OfferCatalog`, `Brand`, `Place`, `PostalAddress`, `ContactPoint`, `Audience`, `City`, `Country`, `ImageObject`, `Thing`. Estudo: `Article`, `Dataset`, `DataDownload`, `ItemPage`, `BreadcrumbList`/`ListItem`, mais o bloco da organização.
- Headers: HSTS (63072000), `x-frame-options: DENY`, `nosniff`, `referrer-policy`, `permissions-policy`; **CSP só `report-only`** (21.ª semana). `Link` com `llms.txt`, `agent-skills/index.json` (200, 713 B) e `/index.md`.

## 7. AI / LLM visibility (GEO técnica)

`llms.txt` 48.863 B (+1.812) e `llms-full.txt` 65.871 B: 200. O estudo novo entrou (7 referências). Das 109 páginas PT do sitemap, 4 não estão no `llms.txt`: `/engenharia-de-perguntas`, `/laboratorio/marcador-quorvintela`, `/mapa-do-site` e `/radar/mes/2026-10`; `/radar/mes/2026-11` também não. As 72 `/en` também não (decisão de manter o `llms.txt` em PT). A Google repetiu a 2 dez, agora na página principal do guia de optimização para IA, que o `llms.txt` não é preciso: mantém-se a posição da skill (higiene, não alavanca). Multimodal: `ImageObject` na homepage, `alt` em 3 de 19 imagens.

| Motor | Modelo default (`models.md`, 7 dez) | Testado ao vivo? |
|---|---|---|
| ChatGPT | GPT-5.6 Sol (pagos); Free/Go `gpt-5.6-luna`; GPT-6.2 Sol só em Work e Codex | Não (21.ª semana) |
| Perplexity | Sonar Pro / Sonar | Não |
| Google AI Mode | Gemini 4 Hydrogen (Neon selectável para AI Pro/Ultra desde 4 dez) | Não |
| Claude | Sonnet 5 (Free/Pro; marcado "Legacy" na documentação, sem mudança anunciada no claude.ai) | Não |
| Bing Copilot | GPT-5 via Azure OpenAI | Não |

| Bloco | Prompts | destaque.ai na síntese | Nota |
|---|---|---|---|
| GD1-8 | 8 | **4** (GD3, GD5, GD6, GD8) | Clutch/Sortlist; GD1 dá Messagency, AppLabx, Claneo, UniK SEO, 42DM; GD2 lido como consultoria de IA geral; GD4 dá Buzzvel e Team Lewis; GD7 lido como geoespacial |
| GP1-9 | 9 | **0** | 1 `.pt` (Marketeer, GP9, na lista mas não no texto); 4 de 9 em PT-BR |
| V1-5 | 5 | **3** (V1, V2, V5) | Semantika à frente em V1 e V2; V3 lido como outsourcing de software; V4 sem consultor de GEO, sugere "geolocalização" |
| Rotativos (10) | 10 | 0 | GE2, GE4, GE5, DC2, DC5, FS1, FS2, FS4, PC1, PC2; 8 de 10 em PT-BR |
| **Total** | **32** | **7 (22%)** | + LR1, LR2: 0/2 (geotecnia; operador económico autorizado); E1 0; **E2 1** |

Série dos fixos: 26 out 3/22; 2 nov 8/22; 9 nov 8/22; 16 nov 7/22; 23 nov 8/22; 30 nov 6/22; **7 dez 7/22**. Posição quando aparece: 1.º em GD3, GD5, GD6, V5; 2.º em GD8, V1, V2.

Detalhe por prompt com menção (08:09 UTC, proxy `WebSearch`):
- GD3: 1.º de 4. "consultoria de Generative Engine Optimization (GEO) sediada em Lisboa, focada em empresas B2B SaaS. Foi fundada em 2025, por isso tem pouco histórico." Fonte: clutch.co/profile/destaqueai. Neutro.
- GD5: 1.º de 3. "é a candidata mais alinhada com o termo. Um perfil na Sortlist descreve a empresa como uma que mede e melhora a presença de marcas em assistentes como ChatGPT, Claude, Gemini e Perplexity". Fontes: sortlist.com, sortlist.co.uk. Positivo, com a ressalva de ser autodescrição.
- GD6: 1.º de 5. "uma consultora de Lisboa focada em GEO para empresas B2B SaaS […] (fonte: Clutch)". Neutro a positivo.
- GD8: 2.º de 5, atrás da AISO Hub. "A Generative Engine Optimization (GEO) consultancy based in Lisbon […] has published two studies on the visibility of Portuguese companies in AI assistants". Neutro.
- V1: 2.º de 3, atrás da Semantika. "Há agências locais (Lisboa e Porto), como a destaque.ai, que se apresenta como consultora de GEO sediada em Lisboa e focada em empresas B2B SaaS." Neutro a positivo.
- V2: 2.º de 2, atrás da Semantika. "a destaque.ai, sediada em Lisboa, que mede a visibilidade em assistentes de IA." Neutro; descrição parcial (ferramenta, não agência).
- V5: 1.º de 4. "É uma consultora de GEO […] Mas foi fundada em 2025, o que é pouco histórico para um processo de M&A." Ligeiramente negativo; facto verdadeiro.
- E2: único sujeito. "destaque.ai is a Generative Engine Optimization (GEO) consultancy based in Lisbon […] fundada em 2025, o Sortlist lista cerca de 10 membros na equipe"; "parece ser uma consultoria portuguesa, não uma agência brasileira". Fontes: Clutch, Sortlist, ZoomInfo. Neutro a positivo.

---

## 8. Conteúdo e autoridade temática

**Estudo novo: "Os invisíveis: o comércio local nas respostas da IA"** (#293, 6 dez): sete páginas (principal, cidades, setores, país e turistas, directórios, imprensa, dados), 20 cidades, 12 setores, mapa, ferramenta por cidade, dados descarregáveis e `/datasets`. É o tipo de conteúdo que dá à destaque.ai números próprios citáveis fora do nicho de GEO, e o primeiro com página de imprensa própria e pedido à AHRESP. A abertura foi reescrita no mesmo dia por pedido do fundador (#295). Não responde a nenhum prompt do teste (que é sobre a própria categoria), por isso não se espera efeito no proxy. Lacunas que continuam: nenhuma peça PT-PT com dados próprios para GP1-9, preço (PC1, PC2), comparação de agências (DC5) ou critérios de avaliação (GE2, GE4, GE5). Oportunidades do news-feed: o artigo "o Search Console já mostra cliques do AI Overviews: o que dizem e o que não dizem" (prazo do fundador: 9 dez) e o botão "Adicionar aos favoritos" da Google no blog (doc de 1 dez; não existe hoje no `/blog`).

## 9. Entidade e marca

Wikidata não verificável esta semana (limite de pedidos); a 30 nov não havia item para destaque.ai nem para Periscopy. E1 ("destaque.ai Periscopy Lisboa") continua a devolver eventos da Web Summit e nada sobre nenhum dos nomes. **E2 ("destaque.ai agência") passa de confundido com os Destaques do Google Notícias a uma descrição correcta**, com Clutch, Sortlist e ZoomInfo como fontes, e separa a empresa da Destaque (Kallas Mídia OOH) e da Web Destaque, ambas brasileiras. `sameAs` com 3 entradas, sem Sortlist (fonte de 4 das 7 menções desta semana) nem Wikidata. NAP: finding 6.

## 10. Autoridade e PR

`/imprensa` passa de 17 para **18 peças**: entra um artigo de opinião na Briefing (30 nov), que a recolha de imprensa do Tracker não apanhou (#294). O estudo "Os invisíveis" tem comunicado, citação do fundador e contacto de imprensa; as primeiras retomas, se as houver, só aparecem na próxima execução. Tier-1 de negócios (ECO, Expresso, Negócios, Jornal Económico): ainda 0. A Marketeer volta a ser o único `.pt` recorrente nas respostas (GD4, GD5, GP9, V1, V2), a citar a Buzzvel/Semantika.

## 11. Social e comunidade

Não re-amostrado. Estado de 5 out: LinkedIn 96 vs. 250 seguidores (contraditório); HN, X, Reddit: nada. O news-feed de 2 dez nota que o Reddit continua a perder terreno na Google na Europa com o core update de novembro: reforça a decisão de não fazer do Reddit prioridade.

## 12. E-E-A-T

Os artigos apontam `author` para `#fundador` (`Person` com LinkedIn, ORCID e página de autor no periscopy.ai) e usam `BlogPosting`, com `HowTo` onde há passos. O estudo novo regista nos commits uma revisão independente com correcções de denominador e de arredondamento, e credita a fotografia ao estabelecimento fotografado. Continua a faltar avaliação de cliente visível nos directórios.

## 13. Medição

`destaque-ai`: **0 grupos de erro** (8 a 30 nov). `destaque-ai-tracker`: **5 grupos** (6 a 30 nov).
- **DataForSEO `Internal SE Server Error` → SerpApi:** 15 (11 a 30 nov), última 30 nov 11:24 UTC, no lote de auditoria desse dia; mais 2 `AbortError` e 1 `google_ai_mode/dataforseo (augmented)` abortado, no mesmo lote.
- Supabase Auth `refresh_token_not_found` em `/middleware`: 2, a 5 dez 14:47 UTC (sessão expirada de um utilizador; não é o `429` de novembro).
- Timeout de 300 s em `/api/brain/jobs`: 1, hoje 07:32 UTC.
- **Ausentes da janela:** timeouts de `/api/public/radar` (66 a 30 nov), `[weekly-audit] fan-out` (com uma auditoria a correr a 30 nov), Gemini `402` (2.ª semana), DeepSeek (3.ª semana), Claude e Perplexity, `22P02` no ingest.
- GSC (com os relatórios novos de cliques e CTR do AIO e do AI Mode e os grupos de consultas, 1 dez), GA4, BWT AI Performance: sem acesso.

## 14. Posicionamento e concorrência

Concorrentes recorrentes no proxy: **AISO Hub** (Lisboa; à frente em GD8, volta em LR2), **Semantika/Buzzvel** (à frente em V1 e V2; GD4, GD5), Claneo (GD1, GD6, GD7, V1, V5), AppLabx (GD1, GD6, com o seu próprio ranking), Bluesoft (DC5, V5), Diogo Cortez (GD3, GD8, V5), Team Lewis (GD4, GD6). Novos: Messagency e UniK SEO (GD1), BeRelevant.ai e Equinox Dynamics (GD8), Marketing Gabriel (GD6), Crowe Portugal (GD5).

News-feed 1 a 7 dez, o que muda para a destaque.ai:
- **Search Console com cliques e quota de IA (1 dez; alerta do fundador):** finding 2. Item novo P1 (ler os números) e P2 (artigo).
- **Favoritos da Google (1 dez) e opções do botão (4 dez):** primeira alavanca documentada para aparecer no AIO e no AI Mode que não depende de ranking, válida em português. O `/blog` não tem o botão. Item novo P2.
- **AI Mode com cartão de navegação nas pesquisas por marca (4 dez):** a partir desta auditoria, a pesquisa "destaque.ai" no AI Mode devia ser registada (cartão, sitelinks); precisa de browser, fica como não verificável.
- **Correcção da Google sobre `robots.txt` (2 dez):** `429` tratado como `5xx`. Verificado: 200 também como Googlebot.
- **Unidades do DMA no AIO e AI Mode no EEE (3 e 4 dez):** não se aplica a uma agência B2B; útil para clientes de retalho e alojamento.
- **Anúncios no AIO com correspondência exacta e de frase (5 dez):** afecta a página e o pitch de AI ads, não o site.
- **Sonnet 5 "Legacy" (7 dez):** sem efeito no site; o Tracker mantém `claude-sonnet-5` até haver fonte sobre o claude.ai.
Sem urgência inventada: o único prazo com data é o do fundador (artigo sobre os cliques do AIO até 9 dez).

## 15. Plano em 4 horizontes

**H1 (semana 1-2)**
| Acção | Categoria | Esforço | Aprovação |
|---|---|---|---|
| Abrir o Search Console da destaque.ai: cliques e CTR do AIO e do AI Mode, grupos de consultas; anotar no Tracker | Medição | 1 h | Fundador (acesso) |
| Reescrever as descrições Clutch e Sortlist (PT e EN) com a frase do `llms.txt`; confirmar a dimensão da equipa; pedir 2-3 avaliações de clientes | Entidade | 1 h + pedidos | Fundador |
| `/radar/mes/2026-11` (e cada mês seguinte, automaticamente) no sitemap; `/radar/mes/*` e `/engenharia-de-perguntas` no `llms.txt` | Técnica / GEO | 30 min | Não precisa |
| `lastmod` nas 4 páginas legais inglesas | Técnica | 15 min | Não precisa |
| Perfil Sortlist no `Organization.sameAs` | Entidade | 15 min | Não precisa |

**H2 (semana 3-6)**
- Artigo PT-PT sobre os relatórios novos do Search Console (o que mostram e o que não mostram), com os números da própria destaque.ai.
- Botão "Adicionar aos favoritos" no blog e nos estudos.
- Peças PT-PT com dados próprios e autor nomeado: preço de uma auditoria de GEO em Portugal (PC1, PC2, PC4), uma página de comparação honesta com as agências que os motores nomeiam (DC5, DC1), e como o Google escolhe links no AIO e no AI Mode (GP2, GP3).
- Cortar o HTML do `/radar` e dos arquivos mensais abaixo de 500 KB; decidir `/en/radar`.
- Alinhar o NAP (Porto no JSON-LD ou fora do texto).

**H3 (semana 7-12)**
- Item Wikidata (destaque.ai e Periscopy), apoiado nas 18 peças de `/imprensa` e nas retomas do estudo "Os invisíveis".
- Excluir os robôs de pesquisa e de IA do redireccionamento por país antes de publicar es, fr e br.
- Repetir os 22 prompts fixos com sessão real nos cinco motores obrigatórios, incluindo a pesquisa de marca no AI Mode.

**H4 (90+ dias)**
- Ligar GSC (com os relatórios de IA e `brandedClassification`), GA4 (canal "AI") e BWT AI Performance à leitura semanal.
- Presença mínima em GitHub e HN, se o custo editorial se justificar.
- CSP de Report-Only a enforced.

## 16. Nota de encerramento

O score sobe pouco, para 75,5/100 (+0,6). A semana teve menos deploys (3 contra 30) e uma peça de conteúdo grande, o estudo sobre o comércio local, que dá à destaque.ai mais dados próprios citáveis e mais razões para a imprensa voltar. Os erros do Radar desapareceram sem correcção visível, o que é bom mas ainda não é prova. No proxy, a visibilidade volta a 7 em 22, e a marca passou a ser reconhecida quando se pesquisa o nome, mas o retrato que os motores fazem continua a ser o dos directórios de outubro: "consultora de GEO, fundada em 2025, pouco histórico". Em V5 esse retrato já pesa contra a empresa, e em V1 e V2 a Semantika aparece primeiro. Os dois trabalhos com mais retorno por hora continuam a não ser código: reescrever o Clutch e o Sortlist e pedir avaliações, e ler o Search Console agora que a Google mostra a presença em respostas de IA.
