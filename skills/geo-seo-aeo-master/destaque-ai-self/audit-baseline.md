# destaque.ai self-audit baseline

**Data da auditoria:** 14 dezembro 2026, 08:08–08:45 UTC. **Execução:** vigésima primeira corrida do Routine `destaque-ai-self-audit-weekly`, sete dias depois da anterior (7 dez): décima quarta execução consecutiva sem hiato.
**Método:** SINAL (Sistema Integrado destaque.ai de Notabilidade em AI search e LLMs), 8 dimensões / 12 categorias / 16 secções, per `../SKILL.md` § Methodology: SINAL.

## Nota de metodologia (ler antes do resto)

- **models.md:** última entrada a 7 dez, 7 dias antes (o limite é "mais de 7"); o daily-agent absorveu entre 8 e 12 dez o GPT-6.3 Astra (11 dez, pago, não é default do Chat), as escritas pagas na cache do Gemini 4 (a partir de 12 jan 2027), o Nano Banana 3 na Pesquisa e o Search Live visual. **Verificação leve feita** e registada em models.md (entrada de 14 dez): `curl` directo a openai.com/news/rss.xml (200; últimos 12 itens entre 8 e 11 dez, o único modelo é o GPT-6.3 Astra), anthropic.com/news (200; último item com data a 10 dez, nenhum modelo), developers.google.com/search/blog (200), blogs.bing.com/search (308), deepmind.google/discover/blog (301), docs.perplexity.ai/changelog (308). **Nenhum default dos cinco motores obrigatórios mudou.**
- **Medido directamente:** 5 corridas `curl` a `https://www.destaque.ai/` (`Accept-Encoding: br`), headers, HTML, JSON-LD, `hreflang`, `robots.txt`, `llms.txt`, `llms-full.txt`, `index.md`, `sitemap.xml` (234 URLs, cruzado com o `llms.txt`), 29 rotas, as homepages `/br`, `/es` e `/fr`, a página de autor nova `/autor/eduardo-mendonca`, 7 pedidos para provocar redireccionamento por língua (Accept-Language, cookie `dst-lang`, Googlebot, `x-vercel-ip-country`); `list_deployments` (desde 7 dez) e `get_runtime_errors` (7 dias) em `destaque-ai` e `destaque-ai-tracker`.
- **Origem das corridas:** o contentor não está em Portugal; `x-vercel-id` mostra a edge `iad1` (EUA, leste), como nas semanas anteriores. O TTFB é comparável semana a semana, não é um TTFB "a partir de PT". O cabeçalho `x-vercel-ip-country` enviado pelo cliente é provavelmente reescrito pela Vercel: o teste de redireccionamento por país não é conclusivo para um robô com IP espanhol, francês ou brasileiro.
- **Teste multi-motor: 32 prompts + LR1, LR2 + 2 pesquisas de entidade (E1, E2)**, via três sub-agentes de `WebSearch` (modo standard), entre 08:10:06 e 08:10:44 UTC. Fixos: GD1-8, GP1-9, V1-5 (22) mais LR1-2. Rotativos desta semana: GE1, GE6, DC3, DC4, DC6, FS3, FS7, LR4, PC3, PC4 (nenhum usado a 7 dez). **É um proxy:** o `WebSearch` corre a partir dos EUA e devolve síntese e ligações. Não é ChatGPT, Perplexity, Google AI Mode, Claude ou Bing Copilot como produto (sem sessão de browser nem API; 22.ª semana). Os modelos activos de cada motor ficam registados abaixo, mas o proxy não os exercita. Os sub-agentes não abriram páginas.
- **Não verificável:** PageSpeed Insights (`429`, quota diária esgotada, 08:20 UTC; 7.ª semana seguida); Wikidata (`429`, limite de pedidos); Knowledge Panel, cartão de navegação do AI Mode, Business Hub do ChatGPT, Bing Places, Google Business Profile, pai.pt, GSC (incluindo a API com `scope: generativeAi`, desde 9 dez), GA4 (coleção Search Console com métricas de IA, desde 10 dez) e BWT (sem acesso).
- **Janela:** o core update de dezembro da Google está anunciado desde 24 nov, sem início confirmado no Status Dashboard; o spam update de dezembro correu de 8 a 9 dez. A variação desta semana no proxy não é atribuível ao trabalho no site.

---

## 1. Sumário executivo

**Score global: 76,1/100 (76 arredondado; +0,6 vs. 7 dez). Banda: Good.** Sobem Performance (+2), Schema (+1), Entidade (+1) e E-E-A-T (+3); as restantes ficam iguais.

Visibilidade em respostas de IA: **7 de 32 prompts (22%)** com destaque.ai na síntese, igual a 7 dez. Nos 22 fixos: **7/22 (32%)**, igual. A composição mudou: GD 5/8 (GD3, GD5, GD6, GD7, GD8; GD7 volta), V 2/5 (V1, V5; V2 sai), GP 0/9 (11.ª semana), LR 0/2, rotativos 0/10. É 1.º nome em GD3, GD5, GD6, GD8, V1 e V5; 2.º em GD7 (atrás da Messagency). **Passa à frente da Semantika em V1 e da AISO Hub em GD8**, as duas posições perdidas a 7 dez. **A fonte continua a ser só Clutch e Sortlist: nenhuma página de destaque.ai apareceu como fonte ou ligação em 36 pesquisas (22.ª semana).**

No site, a semana de maior volume desde novembro: **41 deploys, 12 de produção, todos `READY`** (#290, #296–#306); 1 pré-visualização em `ERROR`, corrigida antes de entrar em produção. O site passou de duas para **cinco línguas**: espanhol de Espanha (`/es`, 19 URLs), francês (`/fr`, 18) e português do Brasil (`/br`, 18), com páginas legais próprias e `hreflang` recíproco. Os estudos passaram a ter **assinatura do autor e uma página de autor** (`ProfilePage`, `Person` com ORCID, mestrado pela FEUP, 10 publicações com DOI no Zenodo). **O `/radar` desceu de 2,30 MB para 662.649 B** (−71%). Erros de runtime: 0 no site (2.ª semana), 2 grupos no Tracker (5 a 7 dez).

### Scorecard: 12 categorias

| # | Categoria | Score | Δ vs. 7 dez | Nota |
|---|---|---|---|---|
| 1 | SEO Técnico | 91 | 0 | 0 erros de runtime e 0 produção em `ERROR`; 5 línguas com `hreflang` recíproco e sem redireccionamento observado; mas 59 de 234 URLs sem `lastmod` (eram 4) e `/radar/mes/2026-11` ainda fora do sitemap |
| 2 | Performance / CWV | 67 | +2 | `/radar` 2.300.831 → 662.649 B; TTFB mediana 383 ms (262 ms a 7 dez, cache HIT nas duas); HTML 179.687 B, 28.627 B em Brotli; LCP/INP/CLS N/D |
| 3 | SEO On-Page | 95 | 0 | Título 54 caracteres, descrição 151; 1×H1, 14×H2, 15×H3; `hreflang` pt-PT, pt-BR, en, es, fr, pt, x-default |
| 4 | Schema | 98 | +1 | `ProfilePage` + `Person` com `PropertyValue` (ORCID) e `sameAs` ORCID/LinkedIn; uma só descrição por `@id` (#306); `inLanguage` certo em cada língua |
| 5 | Imagens | 76 | 0 | Homepage 25 `<img>`, 3 com `alt` (12%); as 10 novas são bandeiras do selector, decorativas com `alt=""` e `aria-hidden` |
| 6 | GEO técnica | 95 | 0 | `llms.txt` 52.194 B (+3.331), com a página de autor e 12 páginas `/es`, mas 0 `/fr` e 0 `/br`; faltam as mesmas 4 páginas PT e `/radar/mes/2026-11` |
| 7 | Conteúdo & topical authority | 99 | 0 | Cinco línguas com os mesmos números e datas; 7 relatórios de estudos no Zenodo; GP 0/9 pela 11.ª semana |
| 8 | Entidade | 82 | +1 | `Person` do fundador ligado a ORCID e a DOIs; `Organization.sameAs` sem mudança (3); E1 sem resultado; Wikidata não verificável |
| 9 | Autoridade & PR | 56 | 0 | `/imprensa` 18 peças (igual); ECO, Expresso, Negócios ainda 0 |
| 10 | Social & community | 37 | 0 | Não re-amostrado |
| 11 | E-E-A-T | 78 | +3 | Assinatura "Investigação e metodologia: Eduardo Mendonça" em todos os estudos, nas 5 línguas; página de autor com grau, ORCID e 10 publicações |
| 12 | Medição | 39 | 0 | Tracker 5 → 2 grupos de erro; a API do Search Console com dados de IA (9 dez) e o GA4 (10 dez) existem, mas a destaque.ai ainda não registou os seus números (2.ª semana) |

Soma 913; média 76,1.

### Top findings

1. **O site ficou em cinco línguas numa semana, e a higiene de rastreio não acompanhou.** 55 das 57 URLs novas (`/es`, `/fr`, `/br`) e a página de autor entram no sitemap sem `lastmod`; o total sem `lastmod` passa de 4 para 59 (25% do sitemap). O `llms.txt` lista 12 páginas espanholas e nenhuma francesa ou brasileira, sem regra visível. `/radar/mes/2026-11` continua fora do sitemap (2.ª semana). Nada disto impede a indexação; é o tipo de inconsistência que se corrige no gerador uma vez e não se volta a ver.
2. **O redireccionamento por país não apanhou robôs nos testes possíveis daqui.** `/`, `/br`, `/es` e `/fr` respondem 200 com Googlebot, GPTBot, `Accept-Language` es/fr/pt-BR, cookie `dst-lang` e `x-vercel-ip-country: ES`. O teste com IP real de Espanha, França ou Brasil não é possível deste contentor: o item fica como candidato a DONE, à espera de uma inspecção de URL no Search Console ou de um teste a partir de um IP europeu.
3. **Visibilidade no proxy estável em 7/22, com posições melhores, mas a mesma dependência de dois directórios.** destaque.ai é 1.ª em seis respostas (quatro a 7 dez). GD5: "é a opção mais diretamente ligada ao tema […] conduz investigação própria sobre visibilidade em IA no mercado português"; GD8: "Only destaque.ai and AISO Hub clearly show Portugal-based B2B SaaS focus"; V5: "É a opção mais alinhada com o perfil, embora seja uma consultora pequena". E2 volta a dizer "Sortlist shows no client reviews yet". Nenhuma resposta diz agência, SEO ou Periscopy: o item Clutch/Sortlist (reescrever perfis, pedir avaliações) está na 4.ª semana sem mudança.
4. **A Google passou a dar os cliques do AI Overviews e do AI Mode por API (9 dez) e no GA4 (10 dez); a destaque.ai continua sem os seus números registados.** É o mesmo item P1 de 7 dez, agora mais barato: a série pode ser automática no Tracker. O news-feed marcou o teste com `scope: generativeAi` para hoje, 14 dez, e a série no Tracker até 18 dez. Medição está em 39/100, a segunda categoria mais baixa.
5. **Sem menção negativa nem alucinada.** Todos os factos citados (Lisboa, 2025, GEO, B2B SaaS, estudos sobre empresas portuguesas) estão certos. Dois pontos a vigiar, nenhum dos quais acciona o protocolo: "consultora pequena" (V5) é inferência do motor, sem fonte; E1 ("destaque.ai Periscopy Lisboa") não encontra nada e especula que a destaque.ai "may be a Portuguese or Brazilian media or marketing product". É especulação por ausência de dados, não uma afirmação. **Protocolo de crise (SKILL.md §14) não accionado.**
6. **Dois nomes novos à frente ou ao lado.** Messagency (Vila Nova de Gaia), descrita como "pioneer of GEO consulting in Portugal" a partir do GoodFirms e do Sortlist, fica à frente em GD7. Reach AI (Lisboa), com cobertura da Portugal Global em novembro, aparece em GD5. Somam-se à Claneo (3 respostas), AISO Hub, Semantika/Buzzvel, AppLabx e Team Lewis.
7. **Problema, preço e avaliação continuam entregues ao português do Brasil e a fontes estrangeiras.** Rotativos: 9 de 10 respostas em PT-BR, **0 domínios `.pt` em 175 ligações**. GP: 0 `.pt` em 9 respostas. PC3 dá 50 a 500 USD/hora a partir de guias americanos e espanhóis; PC4 dá 3.000 a 8.000 USD/mês para uma agência de GEO (omidsaffari.com). LR4 (Porto) devolve 42DM e Webcomum, de directórios; `/agencia-seo-porto` não aparece. Uma página PT-PT com preços em euros continua sem concorrência no índice que o proxy lê.

### O que já está forte

Zero erros de runtime no site pela 2.ª semana; 12 deploys de produção sem uma falha. Cinco línguas com `lang`, `canonical`, `inLanguage` e `hreflang` coerentes em cada homepage. 19 user-agents no `robots.txt`, todos com `Content-Signal: search=yes, ai-input=yes, ai-train=yes` e `Disallow: /api/`. Server-rendered (`x-nextjs-prerender: 1`). Versão Markdown da homepage (`/index.md`) anunciada no header `Link`. Autoria verificável (ORCID, DOIs) em todos os estudos, que é o que um motor precisa para atribuir um número a uma pessoa. As menções que existem são positivas ou neutras e, quando têm factos, correctos.

---

## 2. Contexto de negócio

destaque.ai (Tuasunt, Lda.), Lisboa (o texto do site e o `llms.txt` dizem "sedes em Lisboa e no Porto"); fundada 2025; fundador Eduardo Mendonça (mestrado em Inovação e Empreendedorismo Tecnológico, FEUP, 2020; ORCID 0009-0001-7315-6837); OpenAI Select Partner (JSON-LD). "Tech Marketing Agency portuguesa, de consultoria e software" (`llms.txt`): auditoria gratuita, medição semanal com o Periscopy em doze motores e superfícies, execução das correcções. Mercados declarados na auditoria: Portugal, Brasil, Reino Unido, Estados Unidos, Espanha, França, Alemanha. Radar mensal em `/radar`, `/perguntas`, `/imprensa`, nove estudos em `/estudo/…`, `/datasets` e, novo, `/autor/eduardo-mendonca` nas cinco línguas.

## 3. Plataforma

Vercel (Next.js); projectos `destaque-ai`, `destaque-ai-tracker`, `destaque-ai-commercial`, `destaque-ai-deck-builder`. Desde 7 dez: **41 deploys em `destaque-ai`, 12 de produção, todos `READY`**: #290 (inglês: só o que o português diz, Radar na home), #296 e #299 (espanhol, lotes 1 e 2), #297 e #302 (português do Brasil, lotes 1 e 2), #298 e #300 (francês, lotes 1 e 2), #301 (páginas legais es/fr/br e mentions légales; termos actualizados com o fim da plataforma ODR da UE), #303 (Como medimos no telemóvel), #304 (QA das línguas: ligações, 404, `hreflang`, formulários, cookies, Radar), #305 e #306 (autoria dos estudos, página de autor, correcções da revisão independente). 1 pré-visualização em `ERROR` (ramo `claude/autoria-estudos`), corrigida no commit seguinte. Toda a superfície auditada é resolúvel dentro da plataforma.

## 4. Performance

TTFB (5 corridas `curl`, `Accept-Encoding: br`, 08:08:45 UTC): 842, 557, 383, 230, 136 ms; **mediana 383 ms** (262 ms a 7 dez, 296 ms a 30 nov). `x-vercel-cache: HIT` com `date` de 04:31 UTC: a página servida estava em cache, e as duas primeiras corridas são as do arranque do proxy do ambiente, como nas semanas anteriores. A subida da mediana está dentro do ruído desta medição. HTML 179.687 B descodificado (+4.654 B: menu de línguas e bandeiras), 28.627 B em Brotli. LCP/INP/CLS: **N/D** (PSI `429`). **`/radar`: 662.649 B descodificados (2.300.831 B a 7 dez, −71%)**, 80.077 B comprimidos; `/radar/mes/2026-11` 662.326 B. Continua acima do alvo de 500 KB e quase quatro vezes a homepage. Estudo "Os invisíveis": 52.767 B comprimidos. Página de autor 110.710 B.

## 5. SEO on-page

Título "Agência SEO e de visibilidade no ChatGPT · destaque.ai" (54 caracteres). Meta description de 151 caracteres, sem mudança. H1 "A sua empresa no Google e nas respostas da IA"; 14×H2, 15×H3. Homepages novas: `/br` (`lang=pt-BR`, "Agência de SEO e de visibilidade no ChatGPT · destaque.ai", H1 "Sua empresa no Google e nas respostas da IA"), `/es` (`lang=es`, "Agencia de visibilidad en IA en Lisboa, para cualquier mercado · destaque.ai"), `/fr` (`lang=fr`, "Agence de visibilité dans les IA (GEO), à Lisbonne · destaque.ai"); cada uma com `canonical` próprio. 25 imagens, 3 com `alt` (as vazias são ícones dos motores e bandeiras, todos decorativos). 200 em `/br`, `/es`, `/fr`, `/en`, `/radar`, `/radar/mes/2026-11`, `/imprensa`, `/casos`, `/sobre`, `/perguntas`, `/blog`, `/servico`, `/agencia-seo-lisboa`, `/agencia-seo-porto`, `/mapa-do-site`, `/estudo`, `/estudo/comercio-local-portugal-2026`, `/datasets`, `/engenharia-de-perguntas`, `/en/privacy`, `/autor/eduardo-mendonca`; `301` em `/agencia-geo` → `/consultoria-geo-portugal`; 404 em `/en/radar` e `/radar/mes/2026-12` (mês ainda não publicado).

## 6. SEO técnico

- `sitemap.xml`: **234 `<loc>`** (177 a 7 dez): 110 PT, 69 `/en` (72 a 7 dez), 19 `/es`, 18 `/fr`, 18 `/br`. `lastmod` mais recente 2026-12-06. **Sem `lastmod`: 59 URLs**: as 4 legais `/en` (3.ª semana), `/autor/eduardo-mendonca`, `/en/author/eduardo-mendonca` e 53 de `/es`, `/fr` e `/br` (só `/br/estudos` tem data). **Fora do sitemap: `/radar/mes/2026-11`** (200; 2.ª semana). Sem anotações `xhtml:link` no sitemap: o `hreflang` vive só no HTML, o que chega.
- Redireccionamento por língua: 7 testes, todos 200 no URL pedido, sem `Location` (ver finding 2).
- `robots.txt`: 2.184 B, 19 `User-Agent`, `Disallow: /api/` e `Content-Signal` uniformes; `Sitemap` declarado. Sem mudança.
- JSON-LD homepage: `Organization`, `Person` (com `PropertyValue` ORCID), `WebSite`, `WebPage`, `Service`, `FAQPage`/`Question`/`Answer`, `SpeakableSpecification`, `ProgramMembership`, `OfferCatalog`, `Brand`, `Place`, `PostalAddress`, `ContactPoint`, `Audience`, `City`, `Country`, `ImageObject`, `Thing`. Página de autor: `ProfilePage`, `Person`, `BreadcrumbList`, mais o bloco da organização; 10 DOIs `10.5281/zenodo.*`.
- Headers: HSTS (63072000), `x-frame-options: DENY`, `nosniff`, `referrer-policy`, `permissions-policy`; **CSP só `report-only`** (22.ª semana). `Link` com `llms.txt`, `agent-skills/index.json` (200, 713 B) e `/index.md`.

## 7. AI / LLM visibility (GEO técnica)

`llms.txt` 52.194 B (+3.331) e `llms-full.txt` 67.156 B: 200. 167 ligações; entram a página de autor e 12 páginas `/es`; nenhuma `/fr` nem `/br`. Das 110 páginas PT do sitemap, as mesmas 4 continuam fora: `/engenharia-de-perguntas`, `/laboratorio/marcador-quorvintela`, `/mapa-do-site` e `/radar/mes/2026-10`; `/radar/mes/2026-11` também. A posição da skill mantém-se: o `llms.txt` é higiene, não alavanca (a Google repetiu-o a 2 dez). Multimodal: `ImageObject` na homepage, `alt` em 3 de 25 imagens.

| Motor | Modelo default (`models.md`, 14 dez) | Testado ao vivo? |
|---|---|---|
| ChatGPT | GPT-5.6 Sol (pagos); Free/Go `gpt-5.6-luna`; GPT-6.3 Astra (11 dez) e GPT-6.2 Sol só em Work e Codex | Não (22.ª semana) |
| Perplexity | Sonar Pro / Sonar | Não |
| Google AI Mode | Gemini 4 Hydrogen (Neon selectável para AI Pro/Ultra) | Não |
| Claude | Sonnet 5 (Free/Pro; "Legacy" na documentação, sem mudança anunciada no claude.ai) | Não |
| Bing Copilot | GPT-5 via Azure OpenAI (o GPT-5 saiu da API da OpenAI a 11 dez; sem anúncio sobre o Copilot) | Não |

| Bloco | Prompts | destaque.ai na síntese | Nota |
|---|---|---|---|
| GD1-8 | 8 | **5** (GD3, GD5, GD6, GD7, GD8) | GD1 lido como geoespacial (só nomeia a Claneo); GD2 como consultoria de IA geral; GD4 dá Buzzvel/Semantika, Team Lewis, ICODA |
| GP1-9 | 9 | **0** | 0 `.pt`; GP3 e GP5 em PT-BR, o resto PT-PT com citações brasileiras |
| V1-5 | 5 | **2** (V1, V5) | V2 tem o perfil Sortlist nas ligações mas não o nome no texto; V3 lido como outsourcing de software; V4 sem consultor de GEO |
| Rotativos (10) | 10 | 0 | GE1, GE6, DC3, DC4, DC6, FS3, FS7, LR4, PC3, PC4; 9 em PT-BR; 0 `.pt` em 175 ligações |
| **Total** | **32** | **7 (22%)** | + LR1, LR2: 0/2 (auditoria financeira; operador económico autorizado); E1 0; **E2 1** |

Série dos fixos: 26 out 3/22; 2 nov 8/22; 9 nov 8/22; 16 nov 7/22; 23 nov 8/22; 30 nov 6/22; 7 dez 7/22; **14 dez 7/22**. Posição quando aparece: 1.º em GD3, GD5, GD6, GD8, V1, V5; 2.º em GD7.

Detalhe por prompt com menção (08:10 UTC, proxy `WebSearch`):
- GD3: 1.º de 5. "é uma consultoria de Generative Engine Optimization (GEO) sediada em Lisboa, focada em empresas SaaS B2B. Foi fundada em 2025, segundo o perfil no Clutch." Fonte: clutch.co/profile/destaqueai. Neutro.
- GD5: 1.º de 4 (Reach AI, Buzzvel, Crowe). "é a opção mais diretamente ligada ao tema. A empresa mede e constrói a visibilidade de empresas nas respostas dos assistentes de IA, e conduz investigação própria sobre visibilidade em IA no mercado português." Fontes: sortlist.com, sortlist.co.uk. Positivo.
- GD6: 1.º de 5. "uma consultora portuguesa especializada em Generative Engine Optimization (GEO), sediada em Lisboa e focada em empresas B2B SaaS". Fontes: Clutch, Sortlist. Neutro a positivo. A lista "top 10" da AppLabx é citada e marcada pelo motor como autopromoção.
- GD7: 2.º de 10, atrás da Messagency. "destaque.ai is a Generative Engine Optimization (GEO) consultancy based in Lisbon, Portugal, focused on B2B SaaS companies." Fontes: Sortlist, Clutch. Neutro.
- GD8: 1.º de 5 (AISO Hub, Omnius, Shoden Global, Omniscient Digital). "a Lisbon-based GEO consultancy focused on B2B SaaS companies […] says it has published studies on Portuguese companies' visibility in AI assistants"; "Only destaque.ai and AISO Hub clearly show Portugal-based B2B SaaS focus." Positivo.
- V1: 1.º de 3 (Buzzvel/Semantika, Claneo). "Já existem consultoras locais. Uma delas, a destaque.ai, é uma consultora de GEO sediada em Lisboa, focada em empresas B2B SaaS." Fontes: Clutch, sortlist.co.uk. Neutro a positivo.
- V5: 1.º de 5 (Claneo, Equinox Dynamics, Diogo Cortez, Bluesoft). "é uma consultora de Generative Engine Optimization (GEO) com sede em Lisboa, focada em empresas SaaS B2B. É a opção mais alinhada com o perfil, embora seja uma consultora pequena." Fonte: Clutch. Positivo com reserva; "pequena" sem fonte.
- E2: único sujeito. "appears to be a Lisbon-based consultancy for Generative Engine Optimization (GEO)"; "Clutch gives 2025 as the founding year. Sortlist lists 10 team members."; "Sortlist shows no client reviews yet." Separa correctamente a "Destaque" e a "Agência Destaque Local" brasileiras. Neutro.

---

## 8. Conteúdo e autoridade temática

A semana foi de tradução e autoria, não de peças novas em português. O espanhol e o francês foram escritos "na língua e não convertidos", com os mesmos números, fontes e datas, e sem secções que o português não tenha (#290, #299, #300); as páginas `/es/investigacion` e `/fr/recherche` contam estudos e respostas a partir dos dados ("Neuf études, 8 902 réponses lues"). Os relatórios dos sete estudos estão no Zenodo com DOI. Nada disto responde aos prompts do teste, que são sobre a própria categoria em PT-PT, por isso não se espera efeito no proxy. Lacunas que continuam: nenhuma peça PT-PT com dados próprios para GP1-9, preço em euros (PC3, PC4), comparação de agências, critérios de avaliação (GE1) ou ferramentas (DC6, com preços de Profound, Peec e Otterly vindos de fontes inglesas). As versões es/fr abrem uma frente nova que o teste não mede: o mesmo problema em Espanha e França, onde a destaque.ai não tem perfil de directório conhecido.

## 9. Entidade e marca

Wikidata não verificável (`429`); a 30 nov não havia item para destaque.ai nem para Periscopy. **Ganho desta semana: o `Person` do fundador** tem agora `sameAs` ORCID e LinkedIn, `PropertyValue` ORCID e uma página de autor com 10 publicações com DOI, que são fontes independentes do site e servem de base a um item Wikidata para a pessoa. `Organization.sameAs` continua com 3 entradas (LinkedIn, Crunchbase, Clutch), sem Sortlist (fonte de metade das menções) nem Zenodo. E1 continua sem nada sobre a destaque.ai ou o Periscopy. E2 reconhece a empresa pela 2.ª semana. NAP: "sedes em Lisboa e no Porto" no texto e no `llms.txt`; `addressLocality: Lisboa` no JSON-LD de todas as línguas; Porto só em `areaServed` (5.ª semana).

## 10. Autoridade e PR

`/imprensa`: 18 peças (igual). Sem retomas visíveis do estudo "Os invisíveis" (publicado a 6 dez). Tier-1 de negócios (ECO, Expresso, Negócios, Jornal Económico): ainda 0. A Marketeer continua a ser o `.pt` recorrente (GD4, GD5, V1, V2), a citar a Buzzvel/Semantika. A Portugal Global aparece pela primeira vez, a citar a Reach AI (GD5).

## 11. Social e comunidade

Não re-amostrado. Estado de 5 out: LinkedIn 96 vs. 250 seguidores (contraditório); HN, X, Reddit: nada.

## 12. E-E-A-T

Mudança maior da semana nesta categoria. Assinatura visível "Investigação e metodologia: Eduardo Mendonça" em todas as páginas de estudo, nas cinco línguas, com ligação à página de autor (#305). A página tem o grau (mestrado pela FEUP, concluído a 24 jan 2020, corrigido a pedido do fundador a 13 dez), o ORCID e as 10 publicações com título e DOI exactos; a revisão independente do #305 apanhou duas descrições diferentes para o mesmo `@id` e foi corrigida no #306. Os artigos já apontavam `author` para `#fundador`. Continua a faltar avaliação de cliente visível nos directórios, e E2 di-lo.

## 13. Medição

`destaque-ai`: **0 grupos de erro** (2.ª semana). `destaque-ai-tracker`: **2 grupos** (5 a 7 dez).
- **DataForSEO `Internal SE Server Error` → SerpApi:** 14 (15 a 7 dez), última 9 dez 12:35 UTC, em `/api/audit/run-batch`.
- **Timeout de 60 s em `/api/cron/ops-health`:** 2, a última 13 dez 12:00 UTC. É o cron que vigia a saúde do próprio Tracker; um timeout dele pode esconder outras falhas.
- **Ausentes da janela:** Supabase `refresh_token_not_found` (2 a 7 dez), `/api/brain/jobs` (1), Radar, fan-out, Gemini `402` (3.ª semana), DeepSeek, Claude, Perplexity.
- GSC (interface com cliques/CTR de IA desde 1 dez; **API com `scope: generativeAi` desde 9 dez**), GA4 (coleção Search Console com impressões, cliques e CTR do AIO e do AI Mode desde 10 dez), BWT AI Performance: sem acesso.

## 14. Posicionamento e concorrência

Concorrentes recorrentes no proxy: **Claneo** (GD1, GD6, V1, V5), **AISO Hub** (Lisboa; GD8, LR2), **Semantika/Buzzvel** (GD4, GD5, V1, V2), **Messagency** (Gaia; à frente em GD7), **Reach AI** (Lisboa; GD5), Marketing Gabriel Agency e AppLabx (GD6, GD7), Team Lewis (GD4, GD6), Equinox Dynamics (GD7, V5), Diogo Cortez (GD3, V5), Bluesoft (V5). No Porto (LR4): 42DM e Webcomum.

News-feed 8 a 14 dez, o que muda para a destaque.ai:
- **API do Search Console com dados de IA (9 dez; alerta do fundador) e GA4 (10 dez):** finding 4; o item P1 passa a ser uma integração, não uma leitura manual.
- **Business Hub do ChatGPT com verificação por domínio (11-12 dez):** uma empresa portuguesa pode reclamar o perfil que o ChatGPT mostra; o news-feed marcou a tentativa para hoje `[verificar de primeira mão]`. Item novo P2.
- **Quality Rater Guidelines de 10 dez:** perguntas com várias partes e conteúdo desactualizado. Para o site: as páginas de serviço devem responder a uma pergunta composta ("agência de GEO em Lisboa para SaaS B2B, com preço"). Entra no item de conteúdo PT-PT existente.
- **Ahrefs, como ser citado pelo ChatGPT (8 dez):** 54% das páginas citadas respondem à pergunta, contra 22% das ignoradas; páginas novas levam em mediana 76 dias até à primeira citação. Calibra a expectativa sobre as páginas es/fr: efeito no proxy, se houver, só em fevereiro.
- **Links externos no AIO de 71% para 15% (Peec AI, secundária, sem amostra):** não entra em benchmarks; cruzar com os cliques do Search Console quando houver série.
- **Gemini 4 com escrita paga na cache a partir de 12 jan 2027:** afecta o custo do Tracker, não o site (o news-feed já tem a jogada: `cache_control: {mode: off}` antes de 11 jan).
Sem urgência inventada: os únicos prazos com data são os do fundador (teste da API hoje, série no Tracker até 18 dez).

## 15. Plano em 4 horizontes

**H1 (semana 1-2)**
| Acção | Categoria | Esforço | Aprovação |
|---|---|---|---|
| Ligar a API do Search Console (`scope: generativeAi`) ao Tracker para a própria destaque.ai; registar a primeira série na próxima auditoria | Medição | 2-4 h | Fundador (acesso) |
| Reescrever as descrições Clutch e Sortlist (PT e EN) com a frase do `llms.txt`; confirmar a dimensão da equipa; pedir 2-3 avaliações de clientes | Entidade | 1 h + pedidos | Fundador |
| `lastmod` obrigatório no gerador do sitemap (59 URLs); `/radar/mes/*` gerado a partir dos meses publicados | Técnica | 1 h | Não precisa |
| Decidir a regra do `llms.txt` para `/es`, `/fr` e `/br` (todas ou nenhuma) e acrescentar `/radar/mes/*` e `/engenharia-de-perguntas` | GEO | 30 min | Não precisa |
| Reclamar o perfil da destaque.ai no Business Hub do ChatGPT por DNS e anotar o resultado | Entidade | 30 min | Fundador |

**H2 (semana 3-6)**
- Peças PT-PT com dados próprios e autor nomeado (agora com assinatura e ORCID): preço de uma auditoria e de uma agência de GEO em Portugal, em euros (PC1-PC4); comparação honesta com as agências que os motores nomeiam (Claneo, AISO Hub, Messagency, Semantika); como o Google escolhe links no AIO e no AI Mode (GP2, GP3).
- Botão "Adicionar aos favoritos" da Google no blog e nos estudos.
- `/radar` abaixo de 500 KB; decidir `/en/radar` (404).
- Alinhar o NAP (Porto no JSON-LD ou fora do texto).
- Sortlist e Zenodo no `Organization.sameAs`.

**H3 (semana 7-12)**
- Item Wikidata para o fundador (ORCID e DOIs já dão fontes) e, se houver retomas independentes do estudo "Os invisíveis", para a destaque.ai e o Periscopy.
- Perfis de directório em Espanha e França, se o mercado es/fr for para vender e não só para ler.
- Repetir os 22 prompts fixos com sessão real nos cinco motores obrigatórios; acrescentar dois prompts em espanhol e dois em francês ao conjunto rotativo.

**H4 (90+ dias)**
- GSC, GA4 (canal "AI") e BWT AI Performance na leitura semanal automática.
- Presença mínima em GitHub e HN, se o custo editorial se justificar.
- CSP de Report-Only a enforced.

## 16. Nota de encerramento

O score sobe pouco, para 76,1/100 (+0,6). A semana foi grande no site: cinco línguas em vez de duas, autoria verificável em todos os estudos e o Radar com menos de um terço do peso, em 12 deploys de produção sem uma falha. O que ficou para trás é higiene que se resolve no gerador (`lastmod`, `llms.txt`, o arquivo de novembro). No proxy, a visibilidade fica em 7 de 22 com posições melhores (1.ª em seis respostas), mas continua a vir só do Clutch e do Sortlist, com o retrato de outubro: "consultora de GEO, pequena, sem avaliações". Os dois trabalhos com mais retorno por hora continuam a não ser código: reescrever os directórios e pedir avaliações, e pôr os números do Search Console sobre a própria marca no Tracker, agora que a Google os dá por API.
