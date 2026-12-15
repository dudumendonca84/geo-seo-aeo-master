# destaque.ai improvements backlog

## Formato

Cada item segue este formato:

```
### YYYY-MM-DD added: [Categoria]: Título curto
- **Prioridade:** P0 / P1 / P2 / P3
- **Esforço:** 30min / 2h / 1 dia / 1 semana
- **Origem:** auditoria semanal X / news-feed entry Y / pedido externo
- **Estado:** TODO / IN PROGRESS / DONE / WONT FIX
- **Descrição:** O que é o problema/oportunidade
- **Acção:** Passos concretos para resolver
- **Verificação:** Como confirmar que ficou resolvido
- **Notes:** Contexto adicional
```

## Categorias

- `TECH` - performance, headers, compressão, CDN, security
- `SCHEMA` - JSON-LD coverage por template
- `CONTENT` - copy, headings, alt, bilingual hygiene
- `GEO` - llms.txt, robots IA, server rendering, prompt visibility
- `ENTITY` - Wikidata, Knowledge Panel, sameAs, NAP consistency
- `BACKLINKS` - digital PR, mentions em Tier-1 media PT/EN
- `MEASUREMENT` - GSC config, GA4 channel groups, Bing Webmaster AI Performance, Visibility Tracker próprio
- `STRATEGIC` - posicionamento, pricing, pitch
- `PROCESS` - integridade do próprio repositório/rotina de auditoria (nova categoria, 03 ago 2026: ver item PROCESS abaixo)

## Prioridade

- **P0**: Blocker. Quebra algo fundamental. Resolver esta semana.
- **P1**: Alta. Gap visível que afecta visibilidade ou credibilidade.
- **P2**: Média. Otimização desejável.
- **P3**: Baixa. Nice-to-have, sem urgência.

## Workflow

A Routine semanal:
1. Analisa o `audit-baseline.md` atualizado
2. Compara com a iteração anterior (em `audit-history.md`)
3. Move items que foram resolvidos para "DONE" e regista a data
4. Adiciona novos items detectados na nova auditoria
5. Cruza com `daily-agent/news-feed.md` da semana: se houve mudança no mercado que abre nova oportunidade ou cria nova urgência, adiciona

Items completados ficam aqui (estado DONE) pelo menos 4 semanas para rastreabilidade, depois movem-se para `audit-history.md`.

## Items atuais

_(Atualizado 14 dezembro 2026: vigésima primeira execução, décima quarta consecutiva sem hiato. Um item para DONE: schema declarava ES e pt-BR sem conteúdo (o site publicou `/es`, `/fr` e `/br` entre 9 e 13 dez). Quatro itens novos: higiene de sitemap e `llms.txt` nas línguas novas (P2), Business Hub do ChatGPT (P2), Messagency e Reach AI (P3), timeout do cron `ops-health` no Tracker (P3). Candidatos a DONE: redireccionamento por país (sem redireccionamento em 7 testes, falta teste com IP europeu) e Gemini `402` (3.ª semana ausente). Visibilidade no proxy: 7/22 fixos, igual, sempre via Clutch/Sortlist.)_

### 2026-12-14 added: TECH/GEO: Cinco línguas: 59 URLs do sitemap sem `lastmod` e `llms.txt` com `/es` mas sem `/fr` nem `/br`
- **Prioridade:** P2
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-12-14 (`sitemap.xml` com 234 URLs cruzado com o `llms.txt`; deploys #296–#302)
- **Estado:** TODO
- **Descrição:** O sitemap passou de 177 para 234 URLs com o espanhol (19), o francês (18) e o português do Brasil (18). 53 dessas URLs, mais `/autor/eduardo-mendonca` e `/en/author/eduardo-mendonca`, entram sem `lastmod`; com as 4 legais `/en`, são 59 de 234 (25%). O `llms.txt` (52.194 B) lista 12 páginas `/es` e nenhuma `/fr` ou `/br`, sem regra visível. `/radar/mes/2026-11` continua fora do sitemap (ver item de 7 dez).
- **Acção:** Tornar `lastmod` obrigatório no gerador do sitemap (data da versão portuguesa quando a tradução não tem data própria, como já se faz em `/br/estudos`); decidir se o `llms.txt` lista as línguas novas (todas) ou só PT e EN (e tirar as `/es`).
- **Verificação:** 0 URLs sem `lastmod`; `llms.txt` coerente com a regra decidida.
- **Notes:** Absorve o item P3 de 30 nov (4 páginas legais `/en`). Não impede a indexação; é uma correcção única no gerador.

### 2026-12-14 added: ENTITY: Reclamar o perfil da destaque.ai no Business Hub do ChatGPT (verificação por domínio)
- **Prioridade:** P2
- **Esforço:** 30min
- **Origem:** news-feed 2026-12-12 (help.openai.com, "Setting up your business on ChatGPT", leitura directa: verificação por DNS TXT, meta tag, ficheiro HTML ou Cloudflare; SE Roundtable, secundária: elegibilidade alargada para lá de comércio electrónico); jogada marcada para 14 dez
- **Estado:** TODO
- **Descrição:** É a primeira superfície em que uma empresa pode declarar ao ChatGPT o que é, em vez de depender do Clutch e do Sortlist, que são hoje a única fonte das menções. O logótipo não se pode mudar depois do registo (news-feed 10 dez).
- **Acção:** Tentar o registo com verificação DNS, com o logótipo final e a frase do `llms.txt`; anotar até onde vai `[verificar de primeira mão]`. Se funcionar, entra no playbook do ChatGPT e no pitch.
- **Verificação:** perfil verificado, com data; descrição igual à do site.

### 2026-12-14 added: STRATEGIC: Messagency e Reach AI aparecem ao lado ou à frente da destaque.ai
- **Prioridade:** P3
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-12-14 (GD7, GD5)
- **Estado:** TODO
- **Descrição:** Messagency (Vila Nova de Gaia), descrita como "pioneer of GEO consulting in Portugal" a partir do GoodFirms e do Sortlist, fica à frente da destaque.ai em GD7. Reach AI (Lisboa) aparece em GD5 com cobertura da Portugal Global (nov 2026). Nenhuma está classificada em `competitor_filtering.md`.
- **Acção:** Passar as duas pelo teste de quatro perguntas de `competitor_filtering.md` §1, junto com o item do peer set de 27 jul.
- **Verificação:** classificação registada com data.

### 2026-12-14 added: MEASUREMENT: Tracker: o cron `ops-health` excede os 60 s
- **Prioridade:** P3
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-12-14 (`get_runtime_errors`, `destaque-ai-tracker`, 7 dias)
- **Estado:** TODO
- **Descrição:** `/api/cron/ops-health`: "Task timed out after 60 seconds", 2 ocorrências, a última a 13 dez 12:00 UTC. É o cron que vigia a saúde do próprio Tracker: se não acaba, as outras falhas deixam de ser avisadas.
- **Acção:** Ver que verificação demora; subir `maxDuration` ou partir as verificações.
- **Verificação:** 0 timeouts do `ops-health` numa janela de 7 dias.

### 2026-12-07 added: MEASUREMENT: Ler os relatórios novos do Search Console (cliques e quota em respostas de IA, 1 dez)
- **Prioridade:** P1
- **Esforço:** 1h
- **Origem:** news-feed 2026-12-02 (alerta do fundador; Search Central, "Deeper insights into your Search generative AI and property group performance", 1 dez); auditoria semanal 2026-12-07
- **Estado:** TODO
- **Descrição:** O Search Console passou a mostrar cliques e CTR do AI Overviews e do AI Mode para todos os sites, e um cartão de grupos de consultas com a quota de impressões em respostas de IA (faixas de 20 pontos, só acima de 100 impressões, rollout gradual). O news-feed marcou a leitura dos números da destaque.ai até 4 dez; esta auditoria não tem acesso ao GSC e não encontrou registo dessa leitura. Medição está em 39/100 por falta de dados primários sobre a própria marca.
- **Acção:** Abrir a propriedade da destaque.ai; anotar cliques, CTR e grupos de consultas com quota; ligar os grupos às perguntas medidas no Tracker; registar os números na próxima execução desta auditoria (ou dar acesso de leitura).
- **Verificação:** números do GSC de IA citados na baseline semanal, com data.

- **Atualização 2026-12-14:** sem registo dos números (2.ª semana). O caminho ficou mais barato: a API do Search Console devolve desde 9 dez cliques, impressões e CTR do AI Overviews e do AI Mode por página (`scope: generativeAi`, desde 18 mai, sem consultas nem posição), e o GA4 mostra-os na coleção Search Console desde 10 dez. O news-feed marcou o teste da API para 14 dez e a série no Tracker até 18 dez. Acção passa a ser: ligar a própria destaque.ai a essa série.

### 2026-12-07 added: TECH/GEO: `/radar/mes/2026-11` fora do sitemap e do `llms.txt`; `/engenharia-de-perguntas` fora do `llms.txt`
- **Prioridade:** P2
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-12-07 (`sitemap.xml` cruzado com rotas e `llms.txt`)
- **Estado:** TODO
- **Descrição:** `/radar/mes/2026-11` responde 200 (2.300.508 B) mas o sitemap só lista `/radar/mes/2026-10`. O `llms.txt` não tem nenhum arquivo mensal, nem `/engenharia-de-perguntas` (no sitemap). Cada mês novo vai repetir a falha se a lista for manual.
- **Acção:** Gerar as entradas `/radar/mes/*` do sitemap a partir dos meses publicados; acrescentar `/radar/mes/*` e `/engenharia-de-perguntas` ao `llms.txt`.
- **Verificação:** todos os `/radar/mes/*` com 200 no sitemap; 0 páginas PT do sitemap fora do `llms.txt`, salvo exclusões decididas (`/mapa-do-site`, laboratório).

- **Atualização 2026-12-14:** sem mudança (2.ª semana): `/radar/mes/2026-11` 200 e fora do sitemap; as 4 páginas PT continuam fora do `llms.txt`. Ver o item novo de hoje sobre as línguas.

### 2026-12-07 added: CONTENT: Botão "Adicionar aos favoritos" da Google e artigo sobre os relatórios de IA do Search Console
- **Prioridade:** P2
- **Esforço:** 1 dia
- **Origem:** news-feed 2026-12-02 (blog.google e doc de favoritos, 1 dez; prazo do fundador 9 dez) e 2026-12-05 (`data-label` no botão, 4 dez)
- **Estado:** TODO
- **Descrição:** Os favoritos da Google aplicam-se ao Top Stories, AI Overviews, AI Mode e Discover, em todas as línguas: é a primeira alavanca documentada para aparecer nas respostas de IA da Google que não depende de ranking. O `/blog` não tem o botão (verificado: sem `google-favorites-btn` no HTML). O artigo "o Search Console já mostra cliques do AI Overviews: o que dizem e o que não dizem" tinha prazo a 9 dez e não está publicado.
- **Acção:** Botão com `data-label` no blog e nos estudos; artigo PT-PT com os números da própria destaque.ai (depende do item MEASUREMENT acima), autor nomeado, no sitemap e no `llms.txt`.
- **Verificação:** botão presente no HTML do `/blog`; artigo com 200 no sitemap.

- **Atualização 2026-12-14:** sem mudança; nenhum deploy desta semana toca no blog.

### 2026-11-30 added: CONTENT: Peça PT-PT sobre como o Google escolhe links no AI Overviews e no AI Mode (doc de 24 nov)
- **Prioridade:** P2
- **Esforço:** 1 dia
- **Origem:** news-feed 2026-11-25 (Search Central, "Attribution and factuality in Search generative AI features" e Google-Extended, 24 nov); auditoria semanal 2026-11-30 (GP2 e GP3 sem nenhum `.pt`; GP3 em PT-BR)
- **Estado:** TODO
- **Descrição:** A Google explicou por escrito que as fontes do AIO e do AI Mode partem dos resultados ordenados, só de páginas indexadas e elegíveis para snippet, e que o Google-Extended não afecta a inclusão. Nenhuma fonte PT-PT o explica; as respostas a GP2 e GP3 vêm de conversion.com.br, seo.com e Ahrefs. `/blog/como-aparecer-google-ai-mode-2026` existe mas não aparece.
- **Acção:** Actualizar `/blog/como-aparecer-google-ai-mode-2026` (ou peça nova) com as citações da doc, a regra do Google-Extended e o check prático (opção de IA generativa do Search Console, `nosnippet`/`max-snippet`); autor nomeado; ligar da página de serviço.
- **Verificação:** página no sitemap e no `llms.txt`; GP3 re-testado quatro semanas depois.

### 2026-11-30 added: TECH: 4 páginas legais inglesas no sitemap sem `lastmod`
- **Prioridade:** P3
- **Esforço:** 15min
- **Origem:** auditoria semanal 2026-11-30 (`sitemap.xml`)
- **Estado:** TODO
- **Descrição:** `/en/privacy`, `/en/cookies`, `/en/terms` e `/en/ai-usage` (novas com #278) não têm `lastmod`; a 23 nov as 165 URLs tinham todas.
- **Acção:** Dar-lhes a data das versões portuguesas ou a do #278; garantir que o gerador do sitemap exige `lastmod` para qualquer página nova.
- **Verificação:** 170/170 URLs com `lastmod`.

- **Atualização 2026-12-07:** sem mudança (2.ª semana): 173 de 177 URLs com `lastmod`.

- **Atualização 2026-12-14:** absorvido pelo item TECH/GEO P2 de hoje: são agora 59 de 234 URLs sem `lastmod`.

### 2026-11-30 added: TECH: Redireccionamento por país: excluir robôs antes de publicar es, fr e br
- **Prioridade:** P3
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-11-30 (#273, "a versão pelo país de quem entra": `307` privado, cookie `dst-lang` e depois `x-vercel-ip-country`)
- **Estado:** TODO
- **Descrição:** Com só PT e EN publicadas, nenhum redireccionamento observado a partir dos EUA, com Googlebot ou com cookie `dst-lang=en`. Quando as versões es, fr e br entrarem, um robô que rastreie a partir de Espanha, França ou Brasil (ou de um IP classificado assim) pode deixar de ver a página portuguesa no URL português. A Google desaconselha redireccionar por IP; o `hreflang` já resolve a escolha de língua para os motores.
- **Acção:** Excluir do redireccionamento os user-agents de pesquisa e de IA (Googlebot, Bingbot, OAI-SearchBot, PerplexityBot, ClaudeBot, Claude-SearchBot, Applebot) ou trocar o redireccionamento por uma faixa a sugerir a versão; teste automático no build.
- **Verificação:** `curl` com cada user-agent e cabeçalho de país simulado devolve 200 no URL pedido.

- **Atualização 2026-12-14: candidato a DONE.** `/es`, `/fr` e `/br` publicados (#296–#302). 7 testes, todos 200 no URL pedido e sem `Location`: Googlebot e GPTBot em `/`, `/br`, `/es`, `/fr`; `Accept-Language` es-ES, fr-FR e pt-BR; cookie `dst-lang` es, br e fr (também com Googlebot); `x-vercel-ip-country: ES`. Este último é provavelmente reescrito pela Vercel, por isso falta o caso que importa: um robô com IP de Espanha, França ou Brasil. Fecha com uma inspecção de URL no Search Console (Googlebot rastreia sobretudo dos EUA, mas não só) ou um teste a partir de um IP europeu.

### 2026-11-23 added: STRATEGIC: Clutch e Sortlist ainda descrevem a destaque.ai como "consultora de GEO", não como a agência de 10 nov
- **Prioridade:** P1
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-11-23 (8 menções, todas com a formulação dos directórios)
- **Estado:** TODO
- **Descrição:** O site diz "Agência SEO e de visibilidade no ChatGPT" e "Tech Marketing Agency" desde 10 nov. As respostas citam "consultora de GEO sediada em Lisboa, focada em empresas B2B SaaS" (GD1, GD6, GD7, V1, V5), "fundada em 2025" e "empresa recente" (GD3). Nenhuma menciona SEO nem o Periscopy. Os directórios são a única fonte, por isso é o texto deles que chega ao comprador. Em GD6, um motor arruma a destaque.ai também entre "profissionais independentes".
- **Acção:** Reescrever a descrição dos perfis Clutch e Sortlist (PT e EN) com a frase do `llms.txt`: agência, SEO e IA, Periscopy, Lisboa (e Porto, se o item NAP o confirmar); pedir 2-3 avaliações de clientes.
- **Verificação:** em duas semanas, pelo menos uma resposta GD com "agência" ou "SEO" na descrição da destaque.ai.

- **Atualização 2026-11-30:** sem mudança nos perfis. As 6 menções da semana repetem "consultora/consultoria de GEO sediada em Lisboa, focada em empresas B2B SaaS"; GD3 acrescenta "fundada em 2025, por isso tem histórico curto" e GD5 "a página do Sortlist ainda não tinha avaliações de clientes". A falta de avaliações passou a ser dita por um motor; a AISO Hub, que tem uma avaliação no Clutch, aparece à frente em GD8.

- **Atualização 2026-12-07:** sem mudança nos perfis (3.ª semana). As 7 menções repetem "consultoria/consultora de GEO sediada em Lisboa, focada em empresas B2B SaaS". Em V5 o "fundada em 2025" passa a reserva: "o que é pouco histórico para um processo de M&A". E2 cita "cerca de 10 membros na equipa" a partir do Sortlist: confirmar o número ao reescrever. V2 descreve a destaque.ai só como ferramenta de medição.

- **Atualização 2026-12-14:** sem mudança nos perfis (4.ª semana). As 7 menções continuam a dizer "consultora/consultoria de GEO sediada em Lisboa, focada em B2B SaaS"; nenhuma diz agência, SEO ou Periscopy. Posições melhores (1.ª em seis respostas), mas V5 acrescenta "embora seja uma consultora pequena" e E2 repete "Sortlist shows no client reviews yet" e "Sortlist lists 10 team members".

### 2026-11-23 added: CONTENT/STRATEGIC: Anúncios nos AI Overviews do Bing abertos em Portugal: artigo e verificação de primeira mão
- **Prioridade:** P2
- **Esforço:** 1 dia
- **Origem:** news-feed 2026-11-20 (alerta fundador; Microsoft Advertising, 19 nov)
- **Estado:** TODO
- **Descrição:** A Microsoft declara anúncios nos AI Overviews do Bing "in all markets except China", pelas campanhas PMax e AI Max existentes. É o primeiro formato de anúncio em resposta de IA com disponibilidade declarada em Portugal e compra aberta. Nenhuma fonte PT-PT o explica; FS3 (relatório AI Performance do Bing) mostra o mesmo padrão: só fontes em inglês.
- **Acção:** Confirmar um anúncio numa resposta do Bing em pt-PT (o daily-agent tinha prazo a 24 nov); publicar peça com autor nomeado e capturas; ligar a partir de `/blog/relatorio-ai-performance-bing`.
- **Verificação:** página no sitemap e no `llms.txt`; re-testar FS3 e uma pergunta sobre anúncios no Bing quatro semanas depois.

- **Atualização 2026-11-30:** por verificar de primeira mão (news-feed de 26 a 29 nov: precisa de uma pessoa com browser em Portugal). O news-feed de 28 nov acrescenta que os anúncios do Bing AI Mode perderam o contorno; as capturas devem marcar o anúncio pela etiqueta, não pelo aspecto.

### 2026-11-23 added: TECH: /en/radar devolve 404 e o /radar cresceu para 1,31 MB de HTML
- **Prioridade:** P2
- **Esforço:** 2h
- **Origem:** auditoria semanal 2026-11-23 (resto do item de 19 out, fechado hoje)
- **Estado:** TODO
- **Descrição:** `/en/radar` 404; `/radar` 1.309.400 B descodificados (1.072.517 B a 16 nov, +22%), oito vezes a homepage, apesar da paginação no servidor (#249).
- **Acção:** Decidir se o Radar é só PT (e dizê-lo no `hreflang`, sem par EN) ou criar `/en/radar`; ver o que ocupa o HTML do `/radar` (dados embutidos para o desenho) e carregá-lo à parte.
- **Verificação:** `/en/radar` conforme a decisão; `/radar` abaixo de 500 KB.

- **Atualização 2026-11-30: sobe a P2.** `/radar` 2.300.831 B descodificados (+76% numa semana; 218.763 B comprimidos), treze vezes a homepage; o arquivo novo `/radar/mes/2026-10` pesa 2.266.426 B e não está no `llms.txt`. Coincide com os timeouts de 300 s do item TECH P1 de hoje. `/en/radar` continua 404.

- **Atualização 2026-12-07:** `/radar` 2.300.831 B (igual a 30 nov); `/radar/mes/2026-11` 2.300.508 B; `/en/radar` continua 404. Os timeouts que coincidiam com o crescimento desapareceram (item TECH P1 fechado hoje), mas o peso não desceu.

- **Atualização 2026-12-14: melhoria grande, ainda acima do alvo.** `/radar` 662.649 B descodificados (−71% vs. 2.300.831 B) e 80.077 B comprimidos; `/radar/mes/2026-11` 662.326 B. Nenhum commit da semana diz que foi esse o objectivo; o #304 mexe no Radar (QA das línguas). Alvo de 500 KB por cumprir; `/en/radar` continua 404, agora com `/es`, `/fr` e `/br` também sem Radar próprio (a home de cada língua mostra o bloco do Radar).

### 2026-11-16 added: ENTITY: NAP: o texto diz "sedes em Lisboa e no Porto"; o JSON-LD só declara Lisboa
- **Prioridade:** P2
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-11-16 (`llms.txt` e corpo da homepage vs. `addressLocality` no JSON-LD)
- **Estado:** TODO
- **Descrição:** Desde o reposicionamento (#237), o `llms.txt` e a homepage dizem "tem sedes em Lisboa e no Porto". O JSON-LD tem `addressLocality: Lisboa` duas vezes e nenhum `Place` no Porto. Clutch e Sortlist, a única fonte das menções, dizem Lisboa. Duas versões do mesmo facto enfraquecem a entidade, e V1 já fala em "agências em Lisboa e no Porto" sem nomear ninguém.
- **Acção:** Se há escritório no Porto, acrescentar `Place`/`PostalAddress` ao `Organization` e actualizar os directórios; se não há, trocar "sedes" por "clientes em Lisboa e no Porto" ou equivalente.
- **Verificação:** texto, JSON-LD e perfis de directório com a mesma lista de moradas.

- **Atualização 2026-11-23:** sem mudança. "Porto" aparece 12 vezes no HTML da homepage; o JSON-LD tem `addressLocality: Lisboa` uma vez e o Porto só como `City` em `areaServed`. O menu ganhou "Agência SEO no Porto" (#256), o que aumenta o peso da pergunta.

- **Atualização 2026-11-30:** sem mudança (3.ª semana). `addressLocality: Lisboa`; Porto 12 vezes no HTML e só em `areaServed`. LR4 (agência de SEO B2B no Porto) devolve 42DM e Webcomum; `/agencia-seo-porto` não aparece.

- **Atualização 2026-12-07:** sem mudança (4.ª semana). `addressLocality: Lisboa`; Porto 12 vezes no HTML e só em `areaServed`. V1 já diz "agências locais (Lisboa e Porto), como a destaque.ai".

- **Atualização 2026-12-14:** sem mudança (5.ª semana), agora repetido em cinco línguas: `addressLocality: Lisboa` no JSON-LD de `/`, `/br`, `/es` e `/fr`; o `llms.txt` diz "tem sedes em Lisboa e no Porto".

### 2026-11-09 added: MEASUREMENT: Tracker: integração Microsoft Advertising falha no OAuth (IdentityTypeMismatch, 5 nov)
- **Prioridade:** P3
- **Esforço:** 2h
- **Origem:** auditoria semanal 2026-11-09 (`get_runtime_errors`, `destaque-ai-tracker`, 7 dias)
- **Estado:** TODO
- **Descrição:** `/api/integrations/msads/callback`, 5 nov 19:53-20:38 UTC, 1 utilizador, ~10 ocorrências: `GetUser failed: 126 IdentityTypeMismatch` (o e-mail já existe com outro tipo de identidade no Bing Ads), `Invalid client data` e `SearchAccounts failed: 1310 user id not found`. Parece uma sessão de teste da ligação, não uma falha de produção; não verificável daqui.
- **Acção:** Confirmar com o fundador se a ligação ficou a funcionar; se não, tratar `126` com mensagem clara ao utilizador (entrar com a conta Microsoft pessoal ou de trabalho certa).
- **Verificação:** callback sem erros numa janela de 7 dias após novo teste.
- **Notes:** Liga-se ao item BING_OAUTH_CLIENT_ID de 3 ago.

### 2026-11-09 added: STRATEGIC: GD4 ("que agências ajudam a otimizar a presença de uma marca no ChatGPT em Portugal?") deixou de incluir destaque.ai
- **Prioridade:** P2
- **Esforço:** 1 dia
- **Origem:** auditoria semanal 2026-11-09 (GD4: 0; era 1.º a 2 nov via Clutch). Fontes agora: marketeer.sapo.pt (Buzzvel/Semantika), teamlewis.com, ranktracker.com, llmpulse.ai
- **Estado:** TODO
- **Descrição:** A única perda face a 2 nov entre os prompts fixos; V1 ganhou. Confirma que as menções dependem de directórios e variam com o proxy. Nenhum resultado `.pt` de empresa é a fonte, excepto Marketeer.
- **Acção:** Peça PT-PT com dados próprios e autor nomeado sobre "aparecer no ChatGPT" (alinha com GP1/GP5); pedir avaliações no Clutch/Sortlist (item de 2 nov).
- **Verificação:** GD4 e GP1 re-testados duas semanas depois.

- **Atualização 2026-11-23:** 3.ª semana sem destaque.ai em GD4. Nomes da síntese: Buzzvel (Semantika), Conversion, Minuttia, uma agência brasileira com escritório em Portugal.

- **Atualização 2026-12-07:** 4.ª semana sem destaque.ai em GD4: Buzzvel (Semantika), Team Lewis, uma agência de São Paulo com escritório em Portugal, GAM SEO.

### 2026-11-02 added: STRATEGIC: Bluesoft, revaliQ e AppLabx: nomes frequentes nas respostas, fora do peer set
- **Prioridade:** P1
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-11-02 (prompt-test: Bluesoft em GD1, 3, 4, 5, 6, 7, V5; revaliQ em GD3, 5, 6, LR3; AppLabx em GD1, 6, 7)
- **Estado:** TODO
- **Descrição:** Bluesoft é o concorrente mais citado nos prompts de descoberta e não está classificado; AppLabx domina GD1 com um listicle próprio; revaliQ aparece como Lisboa, SEO técnico e GEO, USD 100-149/h no Clutch (terceiros, não verificado).
- **Acção:** Classificar cada um (âmbito, ICP, preço público, presença em Clutch e Sortlist) e acrescentar ao peer set; avaliar uma peça comparativa com autor nomeado para GD1.
- **Verificação:** três entradas no peer set com fonte; GD1 re-testado duas semanas depois.
- **Notes:** Liga-se ao item "Peer set desatualizado" de 27 jul.

- **Atualização 2026-11-30:** a AISO Hub (Lisboa) passa à frente da destaque.ai em GD8 e volta em LR2, com uma avaliação no Clutch e um guia próprio de agências portuguesas (aisohub-website.pages.dev). A AppLabx continua a liderar GD1 com o próprio listicle; DC1 (destaque.ai contra AppLabx) não encontra nada sobre nenhuma das duas. Reach AI aparece via portugalglobal.pt (GD5, V2).

- **Atualização 2026-12-07:** a **Semantika** (ferramenta da Buzzvel) aparece antes da destaque.ai em V1 e V2; a AISO Hub continua à frente em GD8 e volta em LR2. Novos nomes: Messagency e UniK SEO (GD1), BeRelevant.ai e Equinox Dynamics (GD8), Crowe Portugal (GD5). DC5 nomeia Bluesoft, Webtonic, Fullsix, Gigantic e Forrest para Lisboa e diz não ter encontrado comparação de agências de GEO.

### 2026-11-02 added: ENTITY: Menções em respostas de IA assentam em Clutch e Sortlist; o site próprio nunca é a fonte
- **Prioridade:** P1
- **Esforço:** 1 dia
- **Origem:** auditoria semanal 2026-11-02 (9/32 na síntese: Clutch em GD3-7, V1, V5, LR3; Sortlist em GD5, GD8, V2; site próprio 0)
- **Estado:** TODO
- **Descrição:** As respostas descrevem destaque.ai como "consultoria de GEO em Lisboa, B2B SaaS, fundada em 2025", a formulação dos directórios, e não "software de visibilidade em IA". Sem avaliações no Sortlist; reservas "pouco historial" e "estrutura pequena" vêm daí.
- **Acção:** Pedir avaliações a clientes no Clutch e no Sortlist; alinhar a descrição dos perfis com a do site; tornar o site citável nas perguntas GD (resposta directa, autor nomeado, dados próprios).
- **Verificação:** avaliações visíveis; destaque.ai ou o site próprio como fonte em pelo menos um prompt GD.
- **Notes:** A subida de 3 para 9 pode ser em parte ruído do proxy; reavaliar a 9 nov. Alinha com o item de convergência de entidade de 24 ago.

- **Atualização 2026-11-16:** 7/32 na síntese, todas via Clutch (GD3, V3, V5, GD8) ou Sortlist (GD4, GD5, V2, GD8); 0 páginas próprias em 36 pesquisas, incluindo as 6 páginas novas de 13 nov. O perfil Sortlist, fonte de 4 menções, não está no `Organization.sameAs`: acrescentar.
- **Atualização 2026-11-23:** 8/32 na síntese (GD1, GD3, GD5, GD6, GD7, GD8, V1, V5), todas via Clutch e Sortlist; 0 páginas próprias em 36 pesquisas. As respostas dizem "consultora de GEO em Lisboa, focada em B2B SaaS": é o texto dos directórios, não o posicionamento de 10 nov (ver item STRATEGIC novo). Sortlist ainda fora do `sameAs`.

- **Atualização 2026-11-30:** 20.ª semana sem página própria como fonte em 36 pesquisas. As 6 menções vêm de clutch.co/profile/destaqueai, sortlist.com e sortlist.co.uk.

- **Atualização 2026-12-07:** 21.ª semana sem página própria como fonte em 36 pesquisas. As 7 menções vêm de clutch.co/profile/destaqueai, sortlist.com e sortlist.co.uk; E2 junta a ZoomInfo.

### 2026-11-02 added: MEASUREMENT: Tracker: Supabase Auth com 429 em /middleware (6 ocorrências, 2 nov)
- **Prioridade:** P3
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-11-02 (`get_runtime_errors`)
- **Estado:** TODO
- **Descrição:** `AuthApiError: Request rate limit reached` (`over_request_rate_limit`), 1 utilizador, 2 nov 00:32 UTC.
- **Acção:** Rever chamadas de sessão no middleware; só agir se repetir.
- **Verificação:** ausência na janela seguinte.
- **Notes:** Isolado; sem relação conhecida com `refresh_token_not_found`.

### 2026-10-26 added: BACKLINKS: Cobertura Lusa/Público de 22-24 out: verificar na origem e converter em sinal de entidade
- **Prioridade:** P2
- **Esforço:** 2h
- **Origem:** auditoria semanal 2026-10-26 (`/imprensa` e `list_deployments` #215–#218; pesquisa de imprensa do proxy: 0/1)
- **Estado:** TODO
- **Descrição:** A sala de imprensa lista nove peças, quatro delas distribuição de uma só peça da Lusa sobre o estudo da eleição no Brasil. É a primeira cobertura de agência e de Público, mas é uma história só e não está confirmada fora do site; a pesquisa do proxy não devolveu nenhuma. Nenhuma dessas ligações aparece no `sameAs` nem no JSON-LD.
- **Acção:** Abrir cada peça no site do meio e confirmar data, autor e citação da destaque.ai; acrescentar as confirmadas como `citation`/`subjectOf` ou `sameAs` onde fizer sentido; repetir a pesquisa de imprensa daqui a duas semanas para ver se entram no índice.
- **Verificação:** nove URLs abertas e registadas; pelo menos uma peça aparece numa pesquisa de entidade.
- **Notes:** Não confundir distribuição Lusa com cinco menções independentes. Alimenta o pedido de item Wikidata (H3).
- **Atualização 2026-11-02:** `/imprensa` ganhou Observador, Cidade FM, M80 e Smooth FM (#220), por verificar na origem; E2 do proxy continua 0 peças. Verificar 13 URLs em vez de nove.

- **Atualização 2026-11-23:** verificadas na origem 3 peças: Rádio Comercial (eleição no Brasil, nomeia a destaque.ai 4 vezes) e duas da Marketeer (2 set e 24 set, `article:published_time`). Observador, Público, Lusa, M80, Smooth FM e DNoticias por abrir. E2 do proxy: 0 peças; o motor lê "destaque" como "Destaques" do Google Notícias.

- **Atualização 2026-11-30:** `/imprensa` passa a 17 peças, 4 de novembro sobre o estudo da Black Friday: Executive Digest (19 nov), Marketeer (21 nov), Forever Young (21 nov), e-konomista (23 nov). Lidas no JSON-LD da página, não abertas na origem. Nenhuma aparece no proxy; ECO, Expresso, Negócios ainda sem peça.

- **Atualização 2026-12-07:** `/imprensa` passa a 18 peças com a Briefing (30 nov, artigo de opinião), que a recolha de imprensa do Tracker não apanhou (#294): convém ver porquê. O estudo "Os invisíveis" (6 dez) tem comunicado e contacto de imprensa; retomas por verificar na próxima execução.

### 2026-10-26 added: MEASUREMENT: Tracker: DeepSeek sem saldo e SerpApi/DataForSEO sem pesquisas em simultâneo
- **Prioridade:** P1
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-10-26 (`get_runtime_errors`, 7 dias)
- **Estado:** TODO
- **Descrição:** `deepseek-v4-flash` devolve `402 Insufficient Balance` e `429` de concorrência por saldo (26 out). DataForSEO em erro e SerpApi "run out of searches": `google_aio` 92, `google_ai_mode` 48, `copilot/serpapi` 10 em 26 out. Sem fornecedor de reserva, os três motores Google/Microsoft ficam sem leitura.
- **Acção:** Recarregar DeepSeek; renovar SerpApi (plano) e abrir ticket ao DataForSEO sobre "Internal SE Server Error"; marcar o estado "sem dados" no Tracker em vez de falha, para não contar como ausência da marca.
- **Verificação:** zero ocorrências de "run out of searches" e `402` numa janela de 7 dias.
- **Notes:** Complementa o item de 3 ago (SerpApi/DataForSEO), que continua aberto.
- **Atualização 2026-11-02:** 2.ª semana. DataForSEO `Internal SE Server Error` 172, `google_aio` 139 e `google_ai_mode` 30 sem fallback, última 2 nov 07:07 UTC; DeepSeek `402` última a 29 out; Mistral `429` 71.
- **Atualização 2026-11-09:** 3.ª semana. DataForSEO `Internal SE Server Error` 187 ocorrências (10 utilizadores), última 9 nov 07:07 UTC; SerpApi `run out of searches` (`copilot` 30, última 3 nov). **DeepSeek e Gemini `402` ausentes da janela** (últimas leituras 29 out): candidatos a DONE na próxima semana. Mistral `503`/`429` 85; Grok `429` de capacidade 1; timeouts de 300 s 66.

- **Atualização 2026-11-16:** 4.ª semana. Os dois candidatos a DONE caíram: Gemini `402 prepayment credits are depleted` 12+12 (última 10 nov 17:30 UTC); DeepSeek `429` de concorrência "based on your remaining balance. Please top up" em ~30 grupos (14 nov 15:07 e 15:25 UTC). DataForSEO `Internal SE Server Error` 248 (15 utilizadores), última hoje 07:15 UTC; `google_aio/dataforseo` abortado 52; `copilot/serpapi` abortado 4. Mistral 0 (85 a 9 nov). Mantém P1; o alerta de saldo único continua por fazer.
- **Atualização 2026-11-23:** 5.ª semana, melhor. DeepSeek ausente da janela (candidato a DONE outra vez). DataForSEO `Internal SE Server Error` 46 ocorrências (248 a 16 nov), 4 utilizadores, última 20 nov 11:19 UTC; `google_aio/dataforseo` 3 (SerpApi sem `page_token`, abortado). Tracker: 7 grupos de erro (41 a 16 nov). Mantém P1 por causa do Gemini (item de 10 ago).

- **Atualização 2026-11-30:** DeepSeek ausente da janela pela 2.ª semana; DataForSEO `Internal SE Server Error` → SerpApi 11 ocorrências (46 a 23 nov), última 24 nov 17:35 UTC.

- **Atualização 2026-12-07:** DeepSeek ausente pela 3.ª semana e Gemini `402` pela 2.ª. DataForSEO `Internal SE Server Error` → SerpApi 15 ocorrências (11 a 30 nov), última 30 nov 11:24 UTC, mais 2 `AbortError` e 1 `google_ai_mode/dataforseo (augmented)` abortado no mesmo lote. Não fecha: o critério pede zero.

### 2026-10-26 added: MEASUREMENT: Stripe webhook com assinatura recusada (1 ocorrência, 23 out)
- **Prioridade:** P3
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-10-26 (`/api/stripe/webhook`)
- **Estado:** TODO
- **Descrição:** "No signatures found matching the expected signature" numa chamada. Pode ser um teste manual ou um reenvio por terceiro; sem repetição na janela.
- **Acção:** Confirmar na dashboard do Stripe se o evento era de teste; se se repetir, verificar o segredo do endpoint e o corpo bruto.
- **Verificação:** zero ocorrências em 14 dias.

### 2026-10-19 added: CONTENT: Lacunas PT-PT sem fonte com dados próprios (GP2, GP3, GP5, GP7-9, FS4, FS7, DC5, LR3, PC4)
- **Prioridade:** P2
- **Esforço:** 1 semana (por peça: 1-2 dias)
- **Origem:** prompt-test 2026-10-19 (proxy `WebSearch`, 32 prompts)
- **Estado:** TODO
- **Descrição:** Nestas perguntas a síntese não encontra fonte PT-PT com dados próprios; os resultados são conteúdo brasileiro ou de vendors anglófonos. DC5, LR3 e PC4 devolvem "não encontrei". O único estudo com dados próprios sobre recomendações de IA a agências é espanhol (Marketing Directo). Desambiguação em falta: "GEO" (lido como geoespacial) e "auditoria de IA" (lida como compliance, GE3).
- **Ação:** Priorizar as peças H2 do plano (Schema.org, llms.txt, queda de tráfego, AI Overviews e CTR, preço de GEO para SaaS, como avaliar uma agência), cada uma com autor nomeado e número próprio; acrescentar definição de "GEO (Generative Engine Optimization)" na primeira linha.
- **Verificação:** repetir os prompts na mesma composição; destaque.ai como fonte (não só Sortlist) em pelo menos um.
- **Notes:** Extende o item de 12 out (FS2/FS3/GE4/GP7-9); mantém-se um item de conteúdo contínuo, não bloqueante.

- **Atualização 2026-11-16:** `/geo-fintech-portugal` (V4, LR3) e `/porque-a-empresa-nao-aparece-no-google` publicadas a 13 nov, com `Article` e autor nomeado. V4 continua sem destaque.ai no proxy (3 dias depois; o motor lê "GEO" como geotecnia). GP1-9 0/9 e 0 domínios `.pt` pela sexta semana. Re-testar depois de ~24 nov (fim do core update).

- **Atualização 2026-11-30:** GP 1 `.pt` em 9 (Marketeer, GP9); rotativos 7 de 10 em PT-BR. DC3 e GE3 não encontram `/blog/geo-vs-aeo-diferencas` nem `/blog/o-que-inclui-audit-tecnico-geo` (GE3 leu "auditoria de IA" como auditoria de sistemas de IA). PC4 sem fonte portuguesa de preço.

- **Atualização 2026-12-07:** GP 1 `.pt` em 9 (Marketeer, GP9, só na lista); rotativos 8 de 10 em PT-BR, 2 `.pt` em cerca de 157 resultados (zaask.pt, PC2). PC1: "US$500 a 1.000" por auditoria de GEO, de um único consultor americano; PC2: médias da Zaask (80 a 1.500 EUR; 28,9 EUR/hora em Lisboa). DC5 sem comparação de agências de GEO em Lisboa. FS4 sem números por técnica.

### 2026-10-12 added: MEASUREMENT: Tracker: Perplexity sonar-pro com 402 (crédito) além dos 429
- **Prioridade:** P1
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-10-12 (`get_runtime_errors`, 7 dias)
- **Estado:** TODO
- **Descrição:** a 9 out surgiu `perplexity/sonar-pro (augmented) failed: 402 insufficient API credits`, a somar aos 82 `429` activos desde 7 set (último hoje). O motor Perplexity do Periscopy está degradado por limite e, pelo menos uma vez, por saldo.
- **Ação:** verificar saldo e tier de rate-limit em perplexity.ai/account/api/billing; activar recarga; escalonar os pedidos do lote.
- **Verificação:** zero `402` e queda dos `429` numa janela de 7 dias.

### 2026-10-12 added: ENTITY: "Periscopy" confundido com "Periscope" e sem entidade reconhecida em pesquisa
- **Prioridade:** P2
- **Esforço:** 1 dia
- **Origem:** auditoria semanal 2026-10-12 (pesquisa de entidade)
- **Estado:** TODO
- **Descrição:** "destaque.ai Periscopy Lisboa" devolve Periscope (X) e Periscope (Capterra); a síntese diz não haver nada sobre destaque.ai.
- **Ação:** em descrições do produto usar "Periscopy, software de visibilidade em IA da destaque.ai"; página/ficha do produto em directórios (Capterra, G2) com o nome correcto; ligar ao item Wikidata quando existir.
- **Verificação:** repetir a pesquisa de entidade e obter pelo menos uma fonte própria ou de directório.

- **Atualização 2026-11-30:** E1 ("destaque.ai Periscopy Lisboa") devolve eventos da Web Summit e diz que "Periscopy" pode ser "a product, a team, or a misspelling". Sem item no Wikidata.

- **Atualização 2026-12-07:** E1 continua a devolver eventos da Web Summit, sem nenhum dos nomes. E2 ("destaque.ai agência") resolve a marca pela primeira vez; "Periscopy" 0 em 12 pesquisas.

### 2026-10-12 added: CONTENT: Formato citável em falta para FS2/FS3/GE4 e GP7-9 (PT-PT, dados próprios, autor nomeado)
- **Prioridade:** P2
- **Esforço:** 1 semana
- **Origem:** auditoria semanal 2026-10-12 (prompt-test)
- **Estado:** TODO
- **Descrição:** os resultados para ClaudeBot/Claude-User (FS2) e AI Performance do Bing (FS3) vêm de directórios e blogs, não da documentação oficial; GE4 e GP7-9 não têm fonte PT-PT. O site tem dados próprios (estudos) mas não os ligou a estas perguntas.
- **Ação:** artigos curtos com autor nomeado e dados do Periscopy sobre robots.txt de crawlers de IA, relatório AI Performance do Bing e perguntas a fazer a um consultor GEO.
- **Verificação:** repetir FS2, FS3, GE4, GP7-9 e contar citações do domínio próprio.

- **Atualização 2026-11-16:** FS3 coberto por `/blog/relatorio-ai-performance-bing` (#248, 13 nov); por medir (FS3 não estava na rotação desta semana). FS2, GE4 e GP7-9 continuam sem peça.
### 2026-10-05 added: STRATEGIC/ENTITY: única pegada em respostas de IA é o perfil Sortlist
- **Prioridade:** P1
- **Esforço:** 1 dia
- **Origem:** auditoria semanal 2026-10-05 (prompt-test, 34 prompts)
- **Estado:** TODO
- **Atualização 2026-10-12:** 3 de 32 (9%), igual; GD5 e GD8 em síntese, V2 como link. O perfil Sortlist não tem avaliações (ressalva em GD5).
- **Descrição:** destaque.ai aparece em 3 de 34 prompts (9%), e em todos os três é por `sortlist.co.uk/agency/destaque-ai` (GD5, GD8 em síntese; V2 como link). O site próprio não é citado em nenhum resultado. Perfis de terceiros (Clutch, Semrush Agencies, listas de agências) dominam as respostas.
- **Ação:** Completar/rever Sortlist; reclamar perfis em Clutch (existe em `sameAs`), Semrush Agencies, lista consultancy.eu/RevenueBase; verificar o conteúdo do perfil Sortlist (fetch devolveu 403).
- **Verificação:** repetir o prompt-test e contar citações com fonte diferente de Sortlist.
- **Notes:** Amostra via `WebSearch` (proxy, EUA), não motores reais: leitura direcional.
- **Atualização 2026-11-02:** Já não é só Sortlist: Clutch passa a ser a fonte principal (ver item novo de 2 nov).

### 2026-10-05 added: SOCIAL: contagem de seguidores LinkedIn contraditória (250 vs 96)
- **Prioridade:** P3
- **Esforço:** 15min
- **Origem:** auditoria semanal 2026-10-05
- **Estado:** TODO
- **Descrição:** 28 set reportou 250 seguidores; esta semana um WebFetch devolveu 96. Provável erro de leitura de uma das duas.
- **Ação:** Verificação manual humana da página.
- **Verificação:** número confirmado e registado no próximo baseline.

### 2026-09-14 added: MEASUREMENT: Tracker: motor ChatGPT inoperacional desde 11 set, duas causas simultâneas
- **Prioridade:** P0
- **Esforço:** 1-2h (diagnóstico/correção do ID de modelo) + 30min (reposição de crédito OpenAI)
- **Origem:** auditoria semanal 2026-09-14 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** DONE (2026-09-21)
- **Descrição:** Duas falhas independentes, ambas desde 11 set 2026, ambas no motor ChatGPT: (a) `chatgpt/gpt-5.5-instant (knowledge)` e `(augmented)` a falhar com `404 The model gpt-5.5-instant does not exist or you do not have access to it` (50+50 ocorrências, 7 utilizadores, 14:17–14:28 UTC); (b) `chatgpt/gpt-5.6-sol (knowledge)` e `(augmented)`: o modelo de produção per `models.md`: a falhar com `429 You have no credits remaining` (13+10 ocorrências, 2 utilizadores, mesma janela). Resultado: nenhum cliente do Tracker recebe leitura real do ChatGPT desde 11 set, por dois motivos que não se resolvem com a mesma ação.
- **Ação:** (a) Confirmar se `gpt-5.5-instant` é um ID válido na conta OpenAI usada pelo Tracker ou se foi descontinuado/nunca existiu; corrigir o ID de modelo no código. (b) Repor crédito na conta OpenAI associada a `gpt-5.6-sol` (billing).
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de nenhuma das duas assinaturas numa janela de 7 dias.
- **Notes:** O mais grave de toda a auditoria: não é um achado sobre o site público, é uma falha operacional no produto vivo, a decorrer há pelo menos 3 dias antes desta auditoria. **Atualização 2026-09-21: DONE.** `mcp__Vercel__get_runtime_errors` (7 dias) não mostra nenhuma ocorrência de `gpt-5.5-instant` nem de `gpt-5.6-sol` sem crédito. Candidato a causa: deploy `#409` no `destaque-ai-tracker` ("Conta sem saldo é porta fechada, e o cartão volta a dizer o que falhou", produção 2026-09-16 06:52 UTC), por proximidade temporal com a última ocorrência (14 set 19:10 UTC) e pela descrição do commit. **Reserva:** é leitura por ausência de sintoma mais correlação de datas, não confirmação directa de billing; reabrir se reaparecer.

### 2026-09-28 added: MEASUREMENT: Tracker: erro de autenticação novo, 614 ocorrências em dois dias
- **Prioridade:** P0
- **Esforço:** 1-2h (diagnóstico) + variável (correção)
- **Origem:** auditoria semanal 2026-09-28 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO (volume reduzido)
- **Descrição:** `AuthApiError: Invalid Refresh Token: Refresh Token Not Found` (`refresh_token_not_found`), duas assinaturas do mesmo erro: 572 ocorrências (6 utilizadores, rota `/middleware`, 26-27 set) e 40 ocorrências (1 utilizador, 26 set), mais 2 ocorrências isoladas em `/invite`. Total: 614 ocorrências, 7 utilizadores, concentradas num intervalo de ~34 horas. Ligado por proximidade temporal ao deployment `dpl_ANAQSqyAn1Zc8EaJM6uWi8fa6pcy` (PR #539, "fix(pdf): confronto direto com os dois primeiros cartões claros", produção 26 set); a ligação causal não está confirmada, é só a coincidência de data mais próxima.
- **Ação:** Confirmar se é uma regressão introduzida por um deploy recente (o candidato mais próximo em data é #539) ou uma mudança de comportamento de sessão Supabase (expiração de refresh token mais agressiva, rotação de chave). `/middleware` a falhar pode significar utilizadores autenticados a serem expulsos de sessões ativas sem aviso: verificar se há reclamações de clientes reais na mesma janela.
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de `refresh_token_not_found` numa janela de 7 dias.
- **Notes:** Volume mais alto que qualquer erro novo já visto nesta série (614 num único fim de semana). Achado da auditoria de 28 set.
- **Atualização 2026-10-05:** 20 ocorrências, 2 utilizadores, `/middleware`, última 1 out 10:08 UTC (vs. 614 em 28 set). Rebaixado de P0 para P1: o pico de 26-27 set não se repetiu, mas o erro persiste residualmente.


### 2026-09-28 added: MEASUREMENT: Tracker: checkout Stripe falha por tax_code em falta, bloqueia venda
- **Prioridade:** P1
- **Esforço:** 15-30min
- **Origem:** auditoria semanal 2026-09-28 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO (provável resolvido, por confirmar)
- **Descrição:** `[stripe/checkout] pro/month: Invalid line_items[0]: the product tax code is missing`, 5 ocorrências, 4 utilizadores, 25 set entre 06:46-07:11 UTC, rota `/api/stripe/checkout`. O produto "Pro/mês" no dashboard Stripe não tem `tax_code` definido, requisito do "Managed Payments" (ativo por omissão na conta Stripe). Distinto dos outros erros desta auditoria: bloqueia receita a entrar, não é uma degradação de medição.
- **Ação:** Definir `tax_code` elegível no produto "Pro/mês" no Stripe Dashboard (per a mensagem de erro, `docs.stripe.com/payments/managed-payments/eligibility#product-tax-code-requirements`), ou desativar Managed Payments na sessão de checkout (`managed_payments[enabled]=false`) se não se pretender usar essa funcionalidade.
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências deste erro; checkout de "Pro/mês" testado manualmente com sucesso.
- **Notes:** 4 utilizadores distintos tentaram comprar e falharam num único dia: impacto de receita direto e imediato, não hipotético. Achado da auditoria de 28 set.
- **Atualização 2026-10-05:** zero ocorrências de `tax_code` em `get_runtime_errors` (7 dias, 5 out). Ausência de erro não prova correcção (lição do Gemini): confirmar no Stripe Dashboard que o produto Pro/mês tem `tax_code`; só então DONE.


### 2026-09-28 added: MEASUREMENT: Tracker: conta DeepSeek sem saldo, falhas ativas esta manhã
- **Prioridade:** P2
- **Esforço:** 15-30min (top-up de billing)
- **Origem:** auditoria semanal 2026-09-28 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO (provável resolvido, por confirmar)
- **Descrição:** `deepseek/deepseek-v4-flash (knowledge) failed: 402 Insufficient Balance` e `429 Too many requests... concurrency... based on your remaining balance`, dezenas de ocorrências isoladas (1 cada), todas entre 07:04-07:12 UTC de 28 set, durante o próprio lote diário de auditoria do Tracker (cerca de uma hora antes desta execução do Routine).
- **Ação:** Repor saldo na conta DeepSeek usada pelo Tracker.
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de `Insufficient Balance` para o DeepSeek numa janela de 7 dias.
- **Notes:** Distinto do incidente isolado de 14 set (timeout concentrado em 18 minutos, sem saldo em causa): este é esgotamento de conta, mesmo padrão que já afetou Gemini/Perplexity/ChatGPT em semanas anteriores. Achado da auditoria de 28 set.
- **Atualização 2026-10-05:** sem `402 Insufficient Balance` na janela de 7 dias. Confirmar saldo no dashboard DeepSeek. Separado: `deepseek-v4-flash` está retirado (news-feed 5 out); confirmar que o Tracker chama `deepseek-flash`.


### 2026-09-28 added: SCHEMA: Organization.description nomeia só 5 motores, inconsistente com "onze" do llms.txt
- **Atualização 2026-10-26:** parcialmente corrigido: uma `Organization.description` já diz "onze motores e superfícies". O `Service` e a oferta no JSON-LD da home ainda listam "ChatGPT, Claude, Google AI Mode, Gemini e Perplexity" (6ª semana de acompanhamento). Manter P3; fechar quando a lista de cinco sair ou ganhar "entre onze".
- **Atualização 2026-10-12:** ainda por corrigir (4ª semana consecutiva).
- **Prioridade:** P3
- **Esforço:** 15-30min
- **Origem:** auditoria semanal 2026-09-28 (extração direta do JSON-LD da homepage)
- **Estado:** TODO
- **Descrição:** `Organization.description` no JSON-LD da homepage nomeia explicitamente "ChatGPT, Claude, Google AI Mode, Gemini e Perplexity" (cinco motores). `llms.txt` e outra copy do site afirmam "onze motores e superfícies" (Periscopy). Não é falso (os cinco nomeados estão de facto entre os onze), mas é uma inconsistência de números entre duas fontes próprias, no mesmo eixo de risco (convergência de descrição de entidade) vigiado nesta série desde 24 ago.
- **Ação:** Atualizar `Organization.description` para nomear "onze motores e superfícies" ou remover a lista específica de nomes, alinhando com `llms.txt`.
- **Verificação:** `Organization.description` e `llms.txt` usam o mesmo número.
- **Notes:** Achado de baixo risco, mas barato de corrigir. Achado da auditoria de 28 set.

### 2026-09-14 added: MEASUREMENT: Tracker: Perplexity com duas assinaturas de falha distintas
- **Prioridade:** P1 (piora: volume mais do que triplicou, ver actualização)
- **Esforço:** 1-2h (diagnóstico: pode ser quota a rever e/ou throttling a implementar)
- **Origem:** auditoria semanal 2026-09-14 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias); revisto 2026-09-21
- **Estado:** TODO
- **Descrição:** `perplexity/sonar-pro (augmented) failed: 429 Request rate limit exceeded` (44 ocorrências, 7 utilizadores, até 11 set 16:00 UTC) e, separadamente, `perplexity/sonar-pro (augmented) failed: 401 You exceeded your current quota` (6 ocorrências, 1 utilizador, desde 03 ago: assinatura mais antiga e distinta, já vista antes, ainda sem resolução).
- **Ação:** Confirmar se o rate-limit é volume concentrado (throttling/retry-backoff a implementar) e se a quota de 401 é limite de plano a rever (billing).
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de nenhuma das duas assinaturas numa janela de 7 dias.
- **Notes:** Duas assinaturas distintas no mesmo motor, uma delas (401) já com 6 semanas em aberto sem correção. **Atualização 2026-09-21: piora, não recuperação.** O rate-limit 429 sobe para **165 ocorrências, 6 utilizadores**, activo até 2026-09-21T07:06:29Z (menos de duas horas antes desta auditoria): quase quatro vezes o volume de 14 set. A assinatura de quota (401) não aparece na janela desta semana: pode estar resolvida ou apenas fora da janela de 7 dias, não decidível com este dado. Ao contrário do ChatGPT e do Gemini (ambos recuperados na mesma janela, ver itens DONE), o Perplexity não beneficiou da correcção aplicada a 16 set: candidato a problema distinto (limite de plano/quota do Perplexity em vez de crédito esgotado). **Atualização 2026-09-28:** rate-limit 429 continua activo, **90 ocorrências** nesta janela de 7 dias, até esta manhã (28 set 07:10 UTC). Assinatura de quota (401) continua sem aparecer. Sem sinal de resolução, 4ª semana consecutiva com o mesmo padrão.

### 2026-09-14 added: ENTITY/SCHEMA: Organization.sameAs perdeu a entrada Wikidata
- **Prioridade:** P1
- **Esforço:** 1-2h (investigação) + variável (repor ou substituir)
- **Origem:** auditoria semanal 2026-09-14 (extração programática do JSON-LD da homepage, comparada com a confirmação direta de 2026-08-10); reconfirmado 2026-09-21
- **Estado:** TODO
- **Descrição:** `Organization.sameAs` mostra hoje 3 entradas (LinkedIn, Crunchbase, Clutch); a auditoria de 10 ago tinha confirmado diretamente 4, incluindo um URL do Wikidata associado ao QID Q140043087. Esse QID não aparece em nenhuma página amostrada esta semana, e uma pesquisa dedicada a "Eduardo Mendonça destaque.ai Wikidata"/Q140043087 não encontra nenhum item correspondente: só homónimos sem relação. Duas leituras igualmente plausíveis: remoção deliberada (o QID nunca correspondeu de facto a esta entidade, correção honesta) ou perda acidental numa mudança de schema recente.
- **Ação:** Confirmar com o founder se a remoção foi deliberada. Se sim, procurar/criar o item Wikidata correto antes de o linkar de novo. Se acidental, repor o link antigo só depois de confirmar que o QID é válido.
- **Verificação:** `Organization.sameAs` reflete uma decisão consciente (com ou sem Wikidata, mas não por omissão); próxima auditoria confirma estabilidade.
- **Notes:** Achado de alta confiança (comparação direta de duas extrações programáticas, 10 ago vs. 14 set); a causa exata não é decidível só pelo schema. **Atualização 2026-09-21:** reconfirmado por extracção directa (ainda 3 entradas, sem Wikidata); sem pesquisa dedicada nova ao Wikidata esta semana (gestão de tempo), pelo que o "porquê" continua tão por decidir como há uma semana. 7ª semana desde a confirmação directa de 4 entradas (10 ago), sem decisão do founder registada. **Atualização 2026-09-28: mistério resolvido, com má notícia.** Fetch directo a `wikidata.org/wiki/Q140043087` e a `Special:EntityData/Q140043087.json` devolve **404** em ambos: o item **não existe**. Pesquisa dedicada por "destaque.ai" no Wikidata devolve só resultados sobre natação artística (a palavra "destaque" = "highlight"); por "Eduardo Mendonça", só homónimos sem ligação ao fundador. Não é possível confirmar se o QID alguma vez existiu e foi apagado, ou se foi um erro de povoamento desde o início. **A ação muda de natureza**: já não é "confirmar se a remoção foi deliberada e repor o link", é "decidir se vale a pena criar um item Wikidata novo de raiz" (empresa e/ou fundador). Reclassificado para reflectir isto, ver acção actualizada.
- **Ação (atualizada 2026-09-28):** Decidir com o founder se vale a pena investir em criar um item Wikidata novo para a destaque.ai (empresa) e/ou Eduardo Mendonça (fundador), dado que o antigo QID nunca foi (ou já não é) válido. Se sim, seguir o processo de notabilidade do Wikidata (fontes independentes, não apenas o próprio site) antes de submeter.

- **Atualização 2026-11-30:** API do Wikidata acessível pela primeira vez desde 2 nov: `wbsearchentities` devolve zero resultados para "destaque.ai" e "Periscopy". Não há item a que ligar; o `sameAs` continua com LinkedIn, Crunchbase e Clutch.

- **Atualização 2026-12-14:** Wikidata não verificável (`429`). Novo dado a favor: o `Person` do fundador tem agora ORCID (`sameAs` e `PropertyValue`) e uma página de autor com 10 publicações com DOI no Zenodo (#305, #306). São fontes independentes do site e sustentam um item Wikidata para o fundador antes do da empresa. `Organization.sameAs` continua com LinkedIn, Crunchbase e Clutch.

### 2026-08-24 added: PROCESS: Routine semanal saltou a semana de 17 agosto sem registo
- **Prioridade:** P0 (subida de P1: o critério de verificação definido nesta auditoria falhou logo na execução seguinte: 31 ago também ficou sem registo)
- **Esforço:** 1-2h (investigação) + variável (correção do agendamento/trigger)
- **Origem:** auditoria semanal 2026-08-24 (`git log --grep="^audit:"` - último commit `destaque.ai SINAL self-audit` antes deste é 2026-08-10; a rotina distinta `audit: source-intel` correu normalmente em 10 e 17 ago, confirmando que o agendamento em si funciona para pelo menos uma rotina); reconfirmado e escalado 2026-09-07 (segunda falta: sem commit `audit: 2026-08-31 destaque.ai SINAL self-audit`, confirmado por `git log --all --oneline --grep="^audit:"`)
- **Estado:** DONE (2026-09-28): três execuções consecutivas sem hiato (14, 21, 28 set) cumprem o critério de verificação
- **Descrição:** Não existe nenhum commit `audit: 2026-08-17 destaque.ai SINAL self-audit` nem `audit: 2026-08-31 destaque.ai SINAL self-audit` no histórico: duas faltas em quatro execuções desde a baseline de 13 jul (50% nas últimas quatro semanas). A rotina distinta `audit: source-intel` correu normalmente em 24 e 31 ago (`cc6590f`) e a rotina diária `daily:` correu todos os dias sem falha visível na mesma janela: não é uma falha geral de agendamento do repositório, é específica a este Routine. O critério de verificação desta auditoria escrito a 24 ago ("as próximas 2-3 execuções ocorrem em semanas consecutivas sem hiato") falhou já na execução imediatamente a seguir.
- **Ação:** Confirmar se o agendamento (CronCreate ou equivalente) do Routine `destaque-ai-self-audit-weekly` está ativo e correctamente configurado para segundas-feiras 09:00 Lisboa; comparar a configuração deste Routine com a de `source-intel` (que não falhou nas mesmas semanas) para identificar a diferença; considerar um sentinela que assinale ao founder se segunda-feira passar sem o commit `audit:` correspondente.
- **Verificação:** As próximas 2-3 execuções ocorrem em semanas consecutivas sem hiato: critério repetido, agora com histórico de já ter falhado uma vez.
- **Notes:** Risco direto para a comparabilidade de toda a série de `audit-history.md`, agora confirmado a materializar-se duas vezes, não apenas um risco teórico. **Atualização 2026-09-14:** a execução de hoje corre exatamente 7 dias depois da anterior (07 set): primeira semana consecutiva sem hiato desde a escalada a P0. O critério de verificação exige 2-3 execuções seguidas: esta é a primeira das 2-3; ainda não é suficiente para fechar o item, mas é progresso real, não apenas mais uma reafirmação do problema. **Atualização 2026-09-21:** segunda execução consecutiva sem hiato, exactamente 7 dias depois de 14 set. São duas das 2-3 exigidas pelo critério de verificação: mantém-se TODO até uma terceira semana consecutiva confirmar o padrão, mas o item já não é apenas "primeiro sinal", é uma sequência real. **Atualização 2026-09-28: DONE.** Terceira execução consecutiva sem hiato, exactamente 7 dias depois de 21 set (14, 21, 28 set: três semanas seguidas). Critério de verificação cumprido. Fechado sem confirmação de causa raiz (não se sabe o que causou as duas faltas de ago/set, só que o padrão de execução regular está agora estabelecido há três semanas): reabrir se voltar a saltar uma semana.

### 2026-09-07 added: GEO/ENTITY: llms.txt descreve /en/about como "consultancy", contradizendo a própria página ("software company")
- **Prioridade:** P0
- **Esforço:** 15-30min: correção de uma linha
- **Origem:** auditoria semanal 2026-09-07 (fetch direto a `/en/about` cruzado com o texto de `llms.txt`)
- **Estado:** DONE (2026-09-21)
- **Descrição:** A entrada em `llms.txt` para `/en/about` diz: "Who destaque.ai is: a Generative Engine Optimization consultancy based in Lisbon, Portugal." A página real, obtida por fetch direto nesta auditoria, abre com: "destaque.ai is a Portuguese GEO (Generative Engine Optimization) software company: we measure and build brand presence in AI answers...": a correção de posicionamento feita à homepage a 24 ago ("software company", não "consultancy") já chegou à página `/en/about` real, mas não chegou ao resumo dessa página no `llms.txt`. É plausivelmente uma causa direta (não apenas correlacionada) do problema de convergência de descrição de entidade que a auditoria de 24 ago começou a acompanhar: se um motor de IA lê o `llms.txt` (desenhado precisamente para isso) em vez do HTML completo, está a ser alimentado com a categorização errada por uma fonte própria da destaque.ai.
- **Ação:** Corrigir a linha da secção "English" em `llms.txt` que resume `/en/about`, trocando "consultancy" por "software company" (ou reformulação equivalente), alinhando com o texto real da página.
- **Verificação:** `llms.txt` e `/en/about` descrevem a empresa de forma consistente; próxima auditoria confirma.
- **Notes:** Achado de alta confiança (comparação direta de dois textos, sem inferência) e esforço mínimo: bom candidato a resolver antes da próxima execução. **Atualização 2026-09-14: 2ª semana em aberto, sem correção aplicada apesar de ~10 commits de produção na mesma janela.** Achado novo e mais grave: o teste multi-motor desta semana (`DC1`, "como se compara a destaque.ai com BE VISIBLE?") devolveu uma síntese que chama à destaque.ai "a Generative Engine Optimization consultancy": a mesma categorização errada, agora confirmada a ser lida e repetida numa resposta de pesquisa real, não apenas um risco teórico de um ficheiro que "podia" ser lido. **Atualização 2026-09-21: DONE.** Deploy `#150` ("O llms.txt chamava consultoria à destaque.ai, e os motores repetiam-no"), produção 2026-09-14 14:43 UTC, cerca de cinco horas depois de a auditoria anterior terminar. Fetch directo desta semana confirma o texto corrigido em `llms.txt` e a mesma formulação ("software company") em `/en/about`: as duas fontes já convergem.

### 2026-09-07 added: STRATEGIC: Concorrente novo (BE VISIBLE) com sobreposição de ICP quase total
- **Prioridade:** P1
- **Esforço:** 2-4h (classificação formal)
- **Origem:** auditoria semanal 2026-09-07 (teste multi-motor via `WebSearch`, prompts `GD3` e `V1`)
- **Estado:** TODO
- **Descrição:** BE VISIBLE (`bevisibleagency.com`) descreve-se como "consultoria de SEO e GEO para empresas B2B SaaS... transformando respostas de assistentes de IA em pipeline qualificado", trabalhando "equipas de B2B SaaS de seed a Series B": o mesmo ICP declarado da destaque.ai (`SKILL.md` § ICP / qualificação destaque.ai), nunca antes visto por este Routine em sete execuções. Encontrado em duas pesquisas distintas (`GD3`, `V1`), o que sugere presença consolidada, não um resultado isolado.
- **Ação:** Passar BE VISIBLE pelo teste de 4 perguntas de `competitor_filtering.md` §1: candidato forte a `peer` direto dado o mecanismo e ICP coincidentes.
- **Verificação:** `competitor_filtering.md` reflecte a classificação; re-testar `GD3`/`V1` numa próxima execução.
- **Notes:** Junta-se a Marco Gouveia, AISO Hub, UniK SEO, Luso AI, Infinidata, Latigid e Francisco Paredes (ver item seguinte) na lista de candidatos a classificar formalmente: a lista continua a crescer sem que a classificação tenha sido feita, ver item de 27 jul abaixo. **Atualização 2026-09-14: reclassificação necessária, não só confirmação.** `bevisibleagency.com` descreve-se agora como "global GEO agency" com escritórios em Londres, Ostende (Bélgica), Lisboa e Cebu (Filipinas): sede efetiva em Londres, não uma agência portuguesa pura. O ICP mantém-se quase idêntico, mas isto muda o enquadramento de "par português direto" para "concorrente internacional com presença em Lisboa". Achado lateral: numa pesquisa branded direta ("destaque.ai vs. BE VISIBLE", prompt `DC1`), a destaque.ai devolveu 8 URLs próprios e o BE VISIBLE zero: o footprint de conteúdo indexado da destaque.ai domina claramente nesta comparação.

### 2026-09-07 added: MEASUREMENT: Tracker: rate-limit novo no Mistral (429), durante a própria auditoria
- **Prioridade:** P2
- **Esforço:** 1-2h (diagnóstico: pode ser quota a rever ou throttling a implementar)
- **Origem:** auditoria semanal 2026-09-07 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO
- **Descrição:** `mistral/mistral-small-latest (knowledge) failed: Status 429`, 104 ocorrências, janela 07:01–07:11 UTC de hoje (durante a própria auditoria), 9 utilizadores afectados. Não estava presente na lista de erros de 24 ago: é uma assinatura nova, não uma recorrência.
- **Ação:** Confirmar se é limite de quota da conta Mistral (rever plano/billing) ou volume de pedidos concentrado num curto intervalo (rever se o Tracker precisa de throttling/retry-backoff nas chamadas ao Mistral).
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de `Status 429` do Mistral numa janela de 7 dias.
- **Notes:** 104 ocorrências num intervalo de 10 minutos sugere um pico concentrado (possivelmente um lote de auditorias a correr em simultâneo), não uma quota diária esgotada de forma sustida: a diferenciar do padrão do Gemini (esgotamento persistente).

### 2026-09-07 added: MEASUREMENT: Tracker: bug de serialização React em /site e /prompts
- **Prioridade:** P1
- **Esforço:** 1-2h
- **Origem:** auditoria semanal 2026-09-07 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO
- **Descrição:** `Error: Functions cannot be passed directly to Client Components unless you explicitly expose it by marking it with "use server"`, rotas `/site`, `/prompts` e `/prompts.rsc`, 28 ocorrências, 1 utilizador, 03 set 07:50–08:15 UTC. Uma função (`posicao`, `resultados`) está a ser passada como prop para um Client Component em vez de ser exposta como Server Action ou serializada antes de passar.
- **Ação:** Localizar a função que está a ser passada diretamente (stack trace aponta para os campos `posicao` e `resultados`) e marcá-la com `"use server"` ou remover a função do objeto passado ao componente cliente.
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências deste erro; `/prompts` carrega sem erro para o utilizador afectado.
- **Notes:** Bug de código, não de infraestrutura/quota de fornecedor: distinto dos outros itens desta secção.

### 2026-09-07 added: STRATEGIC: AEO colide com "Authorized Economic Operator" em pesquisas EN
- **Prioridade:** P3
- **Esforço:** variável (conteúdo, se se decidir agir)
- **Origem:** auditoria semanal 2026-09-07 (teste multi-motor, `LR2`: "who does AEO consulting in Lisbon?")
- **Estado:** TODO
- **Descrição:** A pesquisa devolveu exclusivamente empresas de "Authorized Economic Operator" (certificação aduaneira/logística): nenhum resultado sobre Answer Engine Optimization. Achado análogo à colisão já conhecida de "GEO" com geodesia/topografia em português (reconfirmada pela 3ª semana em `GD6`), mas em inglês e com o acrónimo "AEO".
- **Ação:** Avaliar se vale a pena reforçar "Answer Engine Optimization" por extenso (não só o acrónimo) em conteúdo EN dirigido, particularmente `/en/faq` e `/en/glossary`, onde o termo já é definido mas pode não estar suficientemente denso para desambiguar em pesquisa aberta.
- **Verificação:** Re-testar `LR2` numa próxima execução.
- **Notes:** Primeira confirmação desta colisão específica por este Routine: só uma pesquisa até agora, tratar como achado a confirmar, não como padrão estabelecido (regra de duas auditorias antes de agir com convicção, per precedente do achado "GEO vs. geodesia"). **Atualização 2026-09-14: `LR2` reconfirmado pela 2ª vez** (AEO Consulting Ltd, EmasConsultors, Morley Consulting, GRC Customs: todas conformidade aduaneira). **Terceira colisão distinta do acrónimo "GEO" descoberta**: o prompt `V3` ("vale a pena fazer outsourcing de GEO numa empresa de software em Portugal?") resolveu inteiramente para "Global Employer of Record" (outsourcing de RH/payroll: ensun.io, Ascendix, Newxel, Accelerance): zero relevância a Generative Engine Optimization. Três eixos de colisão confirmados agora: geodesia/topografia (PT, 4ª semana), "Authorized Economic Operator" (EN, 2ª semana), "Global Employer of Record" (EN, 1ª semana). **Atualização 2026-09-21: quarto eixo confirmado, e desta vez no mesmo prompt `V3`.** Repetido esta semana via `WebSearch`, `V3` volta a não devolver destaque.ai: desta vez a leitura é "outsourcing/nearshoring de TI genérico" (guias sobre contratar programadores em Portugal), não "Global Employer of Record" como na semana anterior: o mesmo prompt colide com sentidos diferentes de "GEO" consoante a formulação exacta da pesquisa, o que é em si um sinal preocupante: não é uma colisão estável e previsível, é uma ambiguidade que a pesquisa resolve de forma inconsistente. Agravante: `V3` é o próprio prompt que o `llms.txt` da destaque.ai lista como um dos seus serviços ("outsourcing de GEO"), pelo que a colisão ameaça directamente um prompt que a empresa trata como Mandatory na sua própria auditoria. **Atualização 2026-09-28: 5º eixo confirmado, mesmo prompt `V3` outra vez.** Desta vez a leitura foi "Gestão de Estruturas Organizacionais", um sentido nunca antes visto. Cinco execuções seguidas, cinco sentidos distintos para o mesmo prompt (geodesia, Authorized Economic Operator, Global Employer of Record, outsourcing de TI genérico, Gestão de Estruturas Organizacionais): o padrão já não é "uma colisão a monitorizar", é uma instabilidade estrutural confirmada do termo em português sem qualificador, especialmente grave porque `V3` é um prompt Mandatory que o próprio `llms.txt` lista como serviço da destaque.ai.

### 2026-09-28 added: STRATEGIC: destaque.ai a 0/6 nos prompts de alto intent (GP1-6), espaço cedido a conteúdo brasileiro
- **Prioridade:** P1
- **Esforço:** variável (conteúdo, provavelmente 1-2 artigos de blog dirigidos)
- **Origem:** auditoria semanal 2026-09-28 (teste multi-motor completo, 6 prompts Problem-stated Mandatory, via `WebSearch`)
- **Estado:** TODO
- **Descrição:** Nos 6 prompts de maior intenção comercial ("o meu site não aparece no ChatGPT: como resolvo?", "um concorrente aparece e eu não: como reverto?", etc.), destaque.ai não aparece em **nenhum** (0/6). O espaço é dominado inteiramente por conteúdo brasileiro genérico (agenciamaisresultado.com.br, futuremarketing.com.br, Neil Patel BR, Semrush BR, Oxigenweb): nenhum concorrente português nomeado excepto Marco Gouveia, uma vez (GP3). Este é precisamente o momento de compra mais quente do funil (dor activa, não descoberta genérica), e está inteiramente por conquistar.
- **Ação:** Avaliar se vale a pena produzir conteúdo dirigido especificamente a estas 6 formulações (ou muito próximas), em PT-PT, para competir com o conteúdo BR genérico que domina hoje.
- **Verificação:** Re-testar GP1-6 numa próxima execução; melhoria = destaque.ai a aparecer em pelo menos 1-2 destes prompts.
- **Notes:** Primeira vez que este Routine testa os 6 prompts GP1-6 completos na mesma execução (semanas anteriores usavam amostras reduzidas); achado estrutural, não pontual.

### 2026-09-28 added: STRATEGIC: SEO Alive classificado: concorrente internacional (Andorra), vertical SaaS/facturação
- **Prioridade:** P2
- **Esforço:** N/A (classificação concluída; acção é vigilância)
- **Origem:** auditoria semanal 2026-09-28 (pesquisa dedicada, item candidato a classificar desde 21 set)
- **Estado:** DONE (classificação concluída 2026-09-28)
- **Descrição:** SEO Alive (seoalive.com): sede em Andorra, fundada 2019, agência remote-first a operar em 8 países (fundadores David Kaufmann e Marta Adell, ex-Universidade Rovira i Virgili, também fundadores da SEOcrawl). Página dedicada `seoalive.com/pt/geo/saas` usa facturação/software em Portugal como exemplo prático (cita concorrência com gov.pt e moloni.pt em respostas de ChatGPT, ~1.700 pesquisas/mês para "melhor software de facturação grátis" PT, set 2026). Sem presença física portuguesa confirmada. Oferece auditoria GEO gratuita e consulta de 30 min como isco de entrada; sem tabela de preços pública.
- **Verificação:** N/A.
- **Notes:** Classificação: concorrente internacional a operar no mercado PT por conteúdo/SEO multilingue; mecanismo de compra B2B SaaS ponderado, qualifica por critério de mecanismo apesar de não ser localizado em Portugal (per `competitor_filtering.md` §1). Não apareceu em nenhuma das 32 pesquisas de prompt desta semana: presença por conteúdo/SEO clássico, não ainda por citação em síntese de IA.

### 2026-08-24 added: STRATEGIC: Consultor individual (Marco Gouveia) venceu destaque.ai em 2 recomendações diretas
- **Prioridade:** P1
- **Esforço:** 2-4h (classificação + resposta)
- **Origem:** auditoria semanal 2026-08-24 (teste multi-engine augmented, `LR1` e `V4`); reconfirmado 2026-09-07 (`LR1`, `LR3`)
- **Estado:** TODO
- **Descrição:** Em `LR1` ("quem faz auditorias de GEO em Lisboa?"), destaque.ai aparece nos resultados brutos mas a resposta sintetizada nomeia primeiro Marco Gouveia (`marcogouveia.pt/consultor-geo`), com preços explícitos: reconfirmado 07 set, agora com destaque.ai também nomeada em segundo lugar na síntese (melhoria face a 24 ago, quando só aparecia nos resultados brutos). Em `LR3` ("que consultor de GEO recomendam para uma fintech em Lisboa?", rotativo em 07 set), o mesmo padrão: Marco Gouveia primeiro com preço, destaque.ai nomeada a seguir com a metodologia SINAL citada pelo nome. **3ª auditoria seguida com evidência de Marco Gouveia a vencer ou empatar diretamente com destaque.ai em pesquisas de recomendação local**: deixa de ser um achado pontual.
- **Ação:** Passar Marco Gouveia pelo teste de 4 perguntas de `competitor_filtering.md` §1; avaliar se o padrão de preço explícito na resposta ("a partir de 3.000€") é algo que destaque.ai devia também expor de forma citável.
- **Verificação:** `competitor_filtering.md` reflecte a classificação; re-testar `LR1`/`LR3` numa próxima execução.
- **Notes:** Junta-se a AISO Hub/UniK SEO, Luso AI, Infinidata, Latigid, BE VISIBLE e Francisco Paredes (novo em 07 set, consultor independente SEO técnico + GEO) na lista de candidatos a classificar: a lista cresceu de 2 (20 jul) para 9 nomes em sete execuções sem que a classificação formal tenha sido feita. **Atualização 2026-09-14:** pricing reconfirmado e mais preciso: auditoria de GEO a partir de €3.000, consultoria contínua a partir de €1.000/mês (era só "a partir de 3.000€"). Esta semana `LR1` não devolveu nem Marco Gouveia nem destaque.ai (ver Secção 7 do audit-baseline: instabilidade de pesquisa sob o método proxy, não leitura de que ele deixou de aparecer). **Correção de geografia para Francisco Paredes: confirmado sediado no Porto, não em Lisboa** como o contexto de execuções anteriores sugeria: histórico com Sport Zone, Continente Online (MC), atualmente Nestlé. **Concorrente novo encontrado esta semana: SEO Alive** (prompt `V5`, posicionamento explícito de GEO para SaaS). Mais cinco nomes nunca antes vistos surgiram em pesquisa de research dedicada (não no teste de prompts): AWISEE (agência internacional, fundada em Estocolmo, reclama escritório em Lisboa, página dedicada "B2B SEO Agency Portugal"), SmartLinks, DivSync Digital, Digiton.ai, BeFound: nenhum classificado. **A lista já não é sustentável como "a confirmar na próxima execução": é trabalho represado, ver recomendação de Horizonte 2 no audit-baseline desta semana.** **Atualização 2026-09-28:** pricing reconfirmado sem mudança (€3.000 auditoria, €1.000/mês consultoria). Marco Gouveia volta a dominar recomendações locais directas em pelo menos 4 dos 32 prompts desta semana (GP3, V4, LR3, GE4): 5ª+ execução seguida com o mesmo padrão, deixa de ser "achado a confirmar" e passa a ser um facto estabelecido sobre este segmento de pesquisa. Achado lateral novo: nome "VisibleIQ" (bevisibleiq.com) surgiu numa pesquisa (GD8), possível variante/erro de grafia de "BE VISIBLE" (bevisibleagency.com) ou concorrente distinto, não confirmado; a verificar numa próxima execução.

### 2026-08-24 added: ENTITY: destaque.ia.br: empresa brasileira de nome quase idêntico, risco de confusão de marca em EN
- **Prioridade:** P2
- **Esforço:** 2-4h (avaliação) + variável
- **Origem:** auditoria semanal 2026-08-24 (teste de descrição de entidade, query EN "what is destaque.ai?")
- **Estado:** TODO
- **Descrição:** A pesquisa pela descrição de destaque.ai em inglês trouxe aos resultados **destaque.ia.br** ("Destaque.ia: Rankeie no Google e seja citado pelo ChatGPT, sem trabalho manual"), uma empresa brasileira não relacionada, com nome quase idêntico e categoria adjacente (SEO/GEO automatizado). Não é uma menção negativa nem alucinada: protocolo de crise não aplicável: mas é um risco real de confusão de marca em pesquisas EN, nunca antes detectado por este Routine.
- **Ação:** Confirmar se destaque.ia.br é uma marca registada ou apenas um domínio ativo; avaliar se vale a pena reforçar a distinção (ex. mencionar explicitamente "Lisboa, Portugal" logo no primeiro parágrafo EN, já presente parcialmente).
- **Verificação:** Vigiar se a confusão persiste ou se agrava nas próximas execuções do teste de entidade.
- **Notes:** Baixa urgência por agora: vigilância, não crise. **Atualização 2026-09-14:** destaque.ia.br continua ativo (posicionamento agora explicitamente automatizado: "sem trabalho manual", 8-20+ páginas/mês, reescrita automática se não estiver top-20 ao fim de 3 semanas). Superfície alargada: mais dois nomes no mesmo espaço semântico encontrados esta semana: "Destaque IA: Soluções Inteligentes" (`destaqueia.com.br`) e uma página do Facebook "Destaque. IA | Porto". Sem evidência de confusão real já ocorrida; continua vigilância, não crise.

### 2026-08-03 added: MEASUREMENT: Tracker: quota SerpApi esgotada + erro de campo DataForSEO, 3 motores degradados agora
- **Prioridade:** P1 (subida de P2, ver actualização 2026-09-21: volume triplicou e apareceu uma segunda assinatura relacionada)
- **Esforço:** 2-4h (diagnóstico) + variável (correção: pode ser só reposição/upgrade de quota, ou correção do payload de campo)
- **Origem:** auditoria semanal 2026-08-03 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias); revisto 2026-08-10, 2026-08-24, 2026-09-07, 2026-09-14, 2026-09-21
- **Estado:** IN PROGRESS
- **Descrição:** Desde 31 jul, chamadas `copilot_bing/dataforseo` (augmented) falharam com `Invalid Field: 'language_name'`/`'language_code'`. A auditoria de 10 ago tinha registado esta assinatura como "não recorreu, parece resolvido", mas a de 24 ago encontrou-a de volta (54 ocorrências). **Atualização 2026-09-07: a assinatura de erro mudou outra vez**: `Invalid Field: 'language_name'` já não aparece na lista de erros dos últimos 7 dias; em vez disso, `[surfaces] DataForSEO falhou, a cair para SerpApi: Internal SE Server Error`, 22 ocorrências desde 31 jul (incluindo hoje). Leitura mais provável: o payload inválido foi corrigido e o que resta é uma falha do fornecedor com fallback funcional para SerpApi: comportamento tratado, não um crash. Não confirmado por commit específico.
- **Ação:** Confirmar em duas execuções seguidas que `Invalid Field: 'language_name'` não volta antes de marcar DONE: a "resolução" de 10 ago revelou-se prematura, não repetir o mesmo erro de leitura. **Atualização 2026-09-21:** investigar se `[surfaces] DataForSEO falhou, a cair para SerpApi` e `[audit-engine] google_aio/dataforseo (augmented) failed: This operation was aborted` (nova assinatura, ver Descrição) partilham a mesma causa raiz do lado do fornecedor.
- **Verificação:** `mcp__Vercel__get_runtime_errors` para o projeto não mostra novas ocorrências de `Invalid Field: 'language_name'` num período de 7 dias, confirmado em pelo menos duas execuções consecutivas.
- **Atualização 2026-10-19:** DataForSEO "Your account has run out of searches" activo a 19 out 07:11 UTC (`google_aio` 29, `google_ai_mode` 19, `copilot/serpapi` 16); "Internal SE Server Error" → SerpApi 177 (10 utilizadores); `google_aio` aborted 49. Acção: renovar créditos DataForSEO e verificar quota SerpApi, ou desligar temporariamente os motores afectados.
- **Notes:** Já foi marcado prematuramente como resolvido uma vez (10 ago): por isso a barra de verificação agora exige duas confirmações seguidas, não uma. **Atualização 2026-09-14:** a assinatura `[surfaces] DataForSEO falhou, a cair para SerpApi: Internal SE Server Error` continua sem a assinatura antiga (`Invalid Field`), mas o volume cumulativo cresce (35 ocorrências desde 31 jul, era 22 em 07 set): o fallback funciona, mas a falha de origem do fornecedor não desaparece. **Atualização 2026-09-21: agrava, sobe de volta a P1.** `DataForSEO falhou, a cair para SerpApi` sobe para **103 ocorrências** (era 35), agora a maior assinatura acumulada da auditoria excepto o Perplexity, com ocorrência ainda esta manhã (07:09 UTC). Assinatura nova e relacionada: `google_aio/dataforseo (augmented) failed: This operation was aborted`, **63 ocorrências**, activa desde 11 set até esta manhã. Sete semanas em aberto sem resolução de fundo: o fallback continua funcional (não é um crash para o cliente), mas a falha de origem cresce, não diminui. **Atualização 2026-09-28:** `DataForSEO falhou, a cair para SerpApi` regista **69 ocorrências** nesta janela de 7 dias, ainda activa esta manhã. A assinatura relacionada mudou de mensagem: `google_aio/dataforseo (augmented) failed: Your account has run out of searches` (57 ocorrências), distinta de "This operation was aborted" vista na semana passada: sugere quota literalmente esgotada, não apenas timeout/aborto. Copilot/SerpApi também com a mesma mensagem de quota esgotada (`copilot/serpapi (augmented) failed: Your account has run out of searches`, 99 ocorrências): candidato a causa raiz comum entre as três assinaturas (DataForSEO, google_aio, copilot), todas dependentes do mesmo fornecedor SerpApi/DataForSEO. Oito semanas em aberto sem resolução de fundo.

### 2026-08-10 added: MEASUREMENT: Tracker: crédito de API esgotado no Gemini, 9 semanas
- **Prioridade:** P0
- **Esforço:** 30min-1h (top-up de billing): o mais barato de toda esta lista
- **Origem:** auditoria semanal 2026-08-10 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias); reconfirmado 2026-08-24; revisto 2026-09-07
- **Estado:** REABERTO (2026-09-28, depois de DONE em 2026-09-21). **Atualização 2026-10-26:** activo: 178 (knowledge) + 20 (augmented) ocorrências na janela de 7 dias, última a 26 out 07:14 UTC, 8 utilizadores. Agrupar com o item Anthropic (saldo).
- **Descrição:** **Gemini** (`RESOURCE_EXHAUSTED: Your prepayment credits are depleted`) falha por falta de crédito pré-pago na conta do fornecedor, não por erro de código: afecta `gemini/gemini-3.5-flash` em modo knowledge e augmented. Ativo desde 23 jun 2026. **Atualização 2026-09-07:** primeira execução em que a janela de 7 dias consultada (31 ago–07 set) não mostra nenhuma ocorrência nova: a última registada pela ferramenta é 31 ago 09:39 UTC, antes do início desta janela. Não confirma resolução (pode ser ausência de tráfego que accionasse a chamada, não crédito reposto), mas é o primeiro sinal desta natureza em nove semanas de item aberto.
- **Ação:** Confirmar diretamente (billing da conta Google AI Studio) se o crédito foi reposto, ou se a ausência de erro é coincidência de baixo tráfego. Considerar ligar isto ao cron `ops-health` (mergeado 24 ago) como verificação de saldo, não só de auditorias em falta.
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências de `RESOURCE_EXHAUSTED` para o Gemini num período de 7 dias: critério já cumprido nesta execução; falta a confirmação direta de billing ou uma segunda janela sem ocorrência antes de fechar o item.
- **Notes:** O item mais antigo em aberto de toda a auditoria e também o mais barato de resolver: sinalizado como tal em pelo menos 3 execuções consecutivas sem ação confirmada. Distinto do item de DataForSEO acima (fornecedor de dados de busca, não de LLM) e do item novo de Mistral (rate-limit de pico, não esgotamento sustido). **Atualização 2026-09-14: 2ª janela consecutiva sem nenhuma ocorrência** (a lista de 13 grupos de erro desta semana não inclui Gemini de todo). Reforça a hipótese de crédito reposto, ainda sem confirmação direta de billing: mas nota-se que o motor mais grave desta semana passou a ser o ChatGPT (ver item MEASUREMENT P0 novo), não o Gemini. **Atualização 2026-09-21: DONE.** Terceira janela de 7 dias consecutiva sem nenhuma ocorrência de `RESOURCE_EXHAUSTED` (última: 2026-09-14T19:10:12Z). Mesma leitura de causa provável do item ChatGPT: deploy `#409` ("Conta sem saldo é porta fechada..."), produção 2026-09-16 06:52 UTC, plausível pela proximidade temporal e pela descrição do commit; sem confirmação directa de billing. Onze semanas em aberto, resolvido sem confirmação directa: o item mais lento a fechar-se de toda a série até agora. **Atualização 2026-09-28: REABERTO.** A mesma assinatura (`RESOURCE_EXHAUSTED`, `Your prepayment credits are depleted`) regressa: **60 ocorrências** (30 knowledge + 30 augmented, 1 utilizador), última em **2026-09-24T06:44:45Z**, três dias depois do fecho do item na semana passada. A reserva explícita registada a 21 set ("reabrir se reaparecer") aplica-se: a leitura por ausência de sintoma, sem confirmação directa de billing, revelou-se insuficiente desta vez. Recomenda-se, desta vez, confirmar por via directa (dashboard de billing do Google AI Studio) que o crédito está reposto de forma sustentável (ex. facturação automática ligada), não apenas um top-up manual pontual que volta a esgotar-se em dias.

- **Atualização 2026-11-23:** activo, agora no modelo novo: `gemini/gemini-4-hydrogen (knowledge) failed: 402 … prepayment credits are depleted`, 42 ocorrências, 3 utilizadores, 20 nov 10:27 a 10:34 UTC, na primeira semana em que o Tracker mede o Hydrogen. A série nova do AI Mode começa com um buraco. Recarga automática na conta do AI Studio continua por ligar.

- **Atualização 2026-11-30:** `402` ausente da janela de 7 dias (23 a 30 nov). **Candidato a DONE**, mas só fecha com confirmação directa de recarga automática no AI Studio: o item já foi fechado e reaberto por ausência de sintoma.

- **Atualização 2026-12-14:** `402` ausente pela 3.ª semana (2 grupos na janela: DataForSEO 14, `ops-health` 2). Continua candidato a DONE; fecha com confirmação directa de recarga automática no AI Studio. Lembrete do news-feed (11 dez): as escritas na cache do Gemini 4 passam a pagas a 12 jan 2027; `cache_control: {mode: off}` nas chamadas do Tracker antes de 11 jan.

### 2026-09-14 added: CONTENT: /en com menos cobertura de imagem do que a homepage PT
- **Prioridade:** P3
- **Esforço:** 30min-1h
- **Origem:** auditoria semanal 2026-09-14 (fetch direto e extração programática de `/` e `/en`)
- **Estado:** DONE (2026-10-05)
- **Descrição:** A homepage PT tem 2 imagens (dashboard do Tracker + selo OpenAI Select Partner); `/en` tem apenas 1 (só o selo). Gap de paridade multimodal entre as duas línguas, pequeno mas mensurável.
- **Ação:** Adicionar o dashboard do Tracker (ou equivalente) à homepage `/en`.
- **Verificação:** `/en` mostra 2 imagens, com `ImageObject` se aplicável.
- **Notes:** Baixo risco, achado novo desta semana. **Atualização 2026-09-28:** reconfirmado por fetch directo, sem alteração (`/` continua com 2 imagens, `/en` com 1). 3ª semana em aberto.
- **Atualização 2026-10-05:** homepage `/en` tem agora 14 `<img>` (igual a PT, com o dashboard Periscopy): paridade multimodal restabelecida após o redesign (#168-#178).


### 2026-09-21 added: MEASUREMENT: Tracker: bug isolado em /settings (função de cliente chamada do servidor)
- **Prioridade:** P3
- **Esforço:** 30min-1h
- **Origem:** auditoria semanal 2026-09-21 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** TODO
- **Descrição:** `Error: Attempted to call iniciaisDe() from the server but iniciaisDe is on the client. It's not possible to invoke a client function from the server...`, rotas `/settings` e `/settings.rsc`, 9 ocorrências, 1 utilizador, todas concentradas em 2026-09-15 entre 21:48–21:49 UTC. Sem nova ocorrência desde então (6 dias sem recorrência até esta auditoria).
- **Ação:** Localizar `iniciaisDe()` e confirmar se está correctamente isolada num Client Component ou se precisa de ser movida/serializada, à semelhança do bug já resolvido em `/site`/`/prompts` (ver item DONE de 2026-09-07).
- **Verificação:** `mcp__Vercel__get_runtime_errors` não mostra novas ocorrências numa janela de 7 dias (já cumprido nesta auditoria; falta confirmar se é por correcção ou por baixo tráfego na página).
- **Notes:** Baixo volume, um único utilizador, sem recorrência: pode já estar corrigido por um dos ~15 deploys de produção desta semana, ou pode ser um caminho de código raramente exercitado. Baixa urgência.

### 2026-09-14 added: MEASUREMENT: Tracker: timeouts novos no Grok, bug de serialização numérica isolado
- **Prioridade:** P3
- **Esforço:** 1-2h (diagnóstico de ambos)
- **Origem:** auditoria semanal 2026-09-14 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`, janela 7 dias)
- **Estado:** DONE (2026-09-21, por ausência de recorrência)
- **Descrição:** Dois achados de baixo volume, nunca vistos antes por este Routine: (a) `grok/grok-4.3 (knowledge)` e `(augmented)` a falhar com "tempo esgotado... sem resposta em 180s" (3+2 ocorrências, 11 set); (b) `Error: unsupported number: -1.9064433873226668e+21`, rota `/api/opportunities/export`, 1 ocorrência, 11 set: provável bug de serialização numérica.
- **Ação:** Investigar ambos; baixo volume não implica baixa prioridade de diagnóstico se recorrerem.
- **Verificação:** Sem novas ocorrências numa janela de 7 dias.
- **Notes:** Baixo volume, primeira vez visto: tratar como watch, não como incêndio. **Atualização 2026-09-21:** nenhuma das duas assinaturas aparece na lista de 14 grupos de erro desta semana: sem recorrência em 7 dias, fechado por ausência de sintoma (não por correcção confirmada). Achado relacionado, novo e também de baixo risco: um cluster isolado de timeout em `deepseek/deepseek-v4-flash (knowledge)`, 144 ocorrências mas todas concentradas numa janela de 18 minutos a 14 set (18:52–19:10 UTC), consistente com um incidente pontual do lado do vendor nesse dia; sem nova ocorrência desde então. Não reaberto como item novo dado o padrão idêntico (pico isolado, sem recorrência).

### 2026-08-03 added: MEASUREMENT: Tracker: BING_OAUTH_CLIENT_ID em falta
- **Prioridade:** P2
- **Esforço:** 30min-1h
- **Origem:** auditoria semanal 2026-08-03 (`mcp__Vercel__get_runtime_errors`, projeto `destaque-ai-tracker`)
- **Estado:** TODO
- **Descrição:** `Error: BING_OAUTH_CLIENT_ID env is missing`, rota `/api/integrations/bing/connect`, 4 ocorrências, 1 utilizador, 31 jul 11:11-11:18 UTC.
- **Ação:** Configurar a variável de ambiente em falta no projeto Vercel `destaque-ai-tracker`.
- **Verificação:** Rota `/api/integrations/bing/connect` deixa de gerar este erro.
- **Notes:** Esforço pequeno, impacto limitado a integração de conta Bing por utilizador: não bloqueia o motor de auditoria em si. **Atualização 2026-08-10:** sem ocorrência nova na janela de 7 dias desta auditoria, mas a janela não cobre a data original (31 jul); não confirmável como resolvido.

### 2026-08-03 added: PROCESS: Estrutura duplicada do repositório do skill: dois caminhos divergentes, `news-feed.md` fragmentado
- **Prioridade:** P1
- **Esforço:** 2-4h
- **Origem:** auditoria semanal 2026-08-03 (comparação direta de `git log`/árvores entre `skills/geo-seo-aeo-master/` e a raiz do repositório)
- **Estado:** TODO
- **Descrição:** O repositório tem duas cópias não sincronizadas da estrutura do skill: o caminho oficial `skills/geo-seo-aeo-master/` (referenciado pelas URLs raw em `models.md`/`prompts.md`) e uma árvore paralela na raiz (`daily-agent/`, `destaque-ai-self/`, `radar-geo/`, `competitor-monitor/`, `routines/`). A rotina diária tem escrito, sessão após sessão, ora num caminho ora no outro: `skills/geo-seo-aeo-master/daily-agent/news-feed.md` pára em 28 jul; `daily-agent/news-feed.md` (raiz) tem 29 jul-03 ago mas falta 15-28 jul. O histórico de notícias está fragmentado entre os dois ficheiros, nenhum tem o registo completo. A árvore `destaque-ai-self/` da raiz está morta desde 01 jun 2026 (relicário de antes da reorganização para `skills/`): não está a ser escrita activamente, mas continua a existir e pode confundir uma execução futura que não verifique com cuidado qual caminho é o vivo.
- **Ação:** Decidir um único caminho oficial (aparenta ser `skills/geo-seo-aeo-master/`, dado ser o referenciado pelas URLs raw usadas por Deck Builder/Tracker), consolidar todo o histórico de `news-feed.md` num único ficheiro sem duplicar nem perder entradas, apagar ou arquivar explicitamente a árvore morta `destaque-ai-self/` da raiz para não confundir execuções futuras, e reforçar a instrução da rotina diária para nunca escrever fora do caminho oficial (a instrução já existe em texto: o problema é execução, não especificação).
- **Verificação:** Uma única árvore de skill no repositório; `git log` mostra escrita consistente sempre no mesmo caminho nas próximas 2-3 semanas.
- **Notes:** Risco real, não cosmético: se uma execução futura ler o `news-feed.md` errado (ou o `destaque-ai-self/` morto da raiz), produz uma auditoria com contexto de mercado desatualizado ou, no limite, sobrescreve trabalho novo com um formato de 01 jun 2026. **Atualização 2026-08-10:** fóssil da raiz confirmado inalterado (ainda 1 único commit, 01 jun); nenhum `news-feed.md` duplicado encontrado desta vez: a migração de 06 ago manteve-se estável. Consolidação/remoção formal ainda não feita.

### 2026-07-27 added: STRATEGIC: Peer set desatualizado face ao mercado; novos entrantes PT não classificados
- **Prioridade:** P1 (mantida: 5ª semana em aberto, evidência reforçada de novo)
- **Esforço:** 2-4h
- **Origem:** auditoria semanal 2026-07-20 (teste multi-motor em modo augmented); reforçado 2026-07-27, 2026-08-03 e 2026-08-10
- **Estado:** TODO
- **Descrição:** Studio.351, AISO Hub, Infinidata, 3HASH (par já formal), AP Portugal e UniK SEO continuam a aparecer de forma estável em pesquisas independentes semana após semana. **Atualização 2026-08-10:** dois concorrentes reclamam liderança de categoria de forma explícita em prompts distintos: AISO Hub ("Portugal's first agency fully dedicated to AI search optimization", em `GD2`) e UniK SEO ("Agência de SEO e GEO Líder em Portugal", em `V5`, o prompt mais alinhado ao ICP de SaaS PT com M&A). Nenhum dos dois foi ainda formalmente classificado.
- **Ação:** Passar Studio.351, AISO Hub, Infinidata, AP Portugal e UniK SEO pelo teste de 4 perguntas de `competitor_filtering.md` §1; classificar em `peer` ou nas categorias não-par de §3; atualizar o conjunto de pares se algum passar.
- **Verificação:** `competitor_filtering.md` reflecte um conjunto de pares revisto com data de revisão atualizada.
- **Notes:** 5ª semana em aberto. AISO Hub e UniK SEO são agora os dois candidatos mais fortes por reclamarem liderança de categoria explicitamente, não apenas por aparecerem.

### 2026-07-13 added: GEO: Routine sem acesso ao teste multi-motor ao vivo
- **Prioridade:** P1 (5ª semana em aberto: deixa de ser tratável como contratempo pontual)
- **Esforço:** 1 dia (trabalho de infraestrutura, fora do site)
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** O ambiente de execução deste Routine não tem sessão de browser autenticada nem integração de API a ChatGPT, Perplexity, Google AI Mode ou Bing Copilot. Claude continua o único motor com dado real (31 prompts × modo knowledge, 21 × modo augmented, prompts diferentes a cada semana). **Agravante que persiste:** o próprio Visibility Tracker, que testaria estes motores, tem esta semana créditos de API esgotados em 3 motores (ver item MEASUREMENT P0 novo): mesmo que este Routine ganhasse acesso de leitura ao Tracker hoje, herdaria dados parcialmente degradados.
- **Ação:** Ligar este Routine a uma via de acesso real a pelo menos os 5 motores mandatórios: via API onde exista, via automação de browser autenticada onde não exista. Alternativa continua a ser dar a este Routine acesso de leitura à base de dados/API do Tracker: mas só depois de resolver o item P0 de créditos, para não herdar dados degradados.
- **Verificação:** Próxima execução semanal reporta pelo menos 3 dos 5 motores mandatórios testados com dado real (não N/D).
- **Notes:** 5ª semana sem progresso neste item específico.

### 2026-07-13 added: TECH: CSP em modo Report-Only, não enforced
- **Prioridade:** P1 (5ª semana sem progresso)
- **Esforço:** 2h-1 dia
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** O header `content-security-policy-report-only` está presente e bem configurado, mas em modo Report-Only não bloqueia nada de facto. Confirmado byte-idêntico na política (mesmo conteúdo do header) nas execuções de 2026-07-20, 2026-07-27, 2026-08-03 e 2026-08-10.
- **Ação:** Confirmar que a política atual não quebra nenhum recurso legítimo, depois substituir o header por `Content-Security-Policy` (enforced) com a mesma política.
- **Verificação:** `curl -sI https://www.destaque.ai/` devolve `content-security-policy` (não `-report-only`) e o site continua a funcionar sem erros de consola relacionados com CSP.
- **Notes:** Baixo risco. **Atualização 2026-09-14:** reconfirmado ainda Report-Only em todas as respostas amostradas (`/`, `robots.txt`, `sitemap.xml`, `llms.txt`), política igual à de execuções anteriores; sem progresso há várias semanas seguidas.

- **Atualização 2026-11-30:** sem mudança (20.ª semana).

### 2026-07-13 added: ENTITY: Confirmar perfis sameAs populados
- **Prioridade:** P1 (não re-verificado esta semana: fora da amostra mais estreita de 2026-08-03)
- **Esforço:** 30min-2h
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** `Organization.sameAs` declara LinkedIn, Crunchbase, Clutch e Wikidata (Q140043087). Bloqueio de rede de saída deste ambiente impede verificação direta de qualquer URL externo. **Atualização 2026-08-10:** reconfirmado diretamente no JSON-LD da homepage (extração programática, não amostra visual); adicionalmente descoberto `Person` do fundador com `sameAs` a LinkedIn pessoal: mais um URL externo por verificar. `WebFetch` a `www.wikidata.org` tentado nesta execução, falhou com `EGRESS_BLOCKED` explícito.
- **Ação:** Verificar manualmente cada um dos 5 perfis agora conhecidos (4 da Organization + 1 do Person) fora desta sessão; completar campos em falta no Wikidata; confirmar página de LinkedIn tem posts recentes.
- **Verificação:** Cada URL abre e mostra conteúdo correto e atual.
- **Notes:** O schema em si está confirmado e é mais rico do que se pensava; o que falta é só a verificação externa, bloqueada por rede em todas as 5 execuções até agora.

### 2026-07-27 added: STRATEGIC: destaque.ai ausente dos próprios roundups "melhores agências" de concorrentes
- **Prioridade:** P2
- **Esforço:** 2-4h (outreach)
- **Origem:** auditoria semanal 2026-07-27 (pesquisa direta ao roundup da AISO Hub)
- **Estado:** TODO
- **Descrição:** AISO Hub publica "Best SEO & AI Search Optimization Agencies in Portugal/Lisbon": destaque.ai não figura em nenhuma das listas confirmadas em 27 jul. Não re-verificado esta semana.
- **Ação:** Identificar 3-5 roundups/diretórios do género e fazer pitch direto de inclusão, com os estudos originais já publicados como prova de credibilidade.
- **Verificação:** Pelo menos 1 menção/inclusão nova confirmada num roundup de terceiros.
- **Notes:** Sem progresso de outreach conhecido.

### 2026-08-03 added: GEO: Re-testar/confirmar scan de preparação para agentes (isitagentready.com) e negociação de conteúdo em markdown
- **Prioridade:** P3
- **Esforço:** 1-2h
- **Origem:** auditoria semanal 2026-08-03 (mensagem de commit da PR #94, não verificado diretamente por esta auditoria)
- **Estado:** TODO
- **Descrição:** A PR #94 (Content-Signal, índice de Agent Skills, negociação de conteúdo em markdown) cita uma pontuação inicial de 21/100 num scan externo (isitagentready.com) como motivação, e a própria negociação de conteúdo (`.md`/`Accept: text/markdown`) não foi testada diretamente nesta execução.
- **Ação:** Correr o scan isitagentready.com de novo para confirmar a pontuação atual pós-PR #94; testar diretamente `GET /blog/<slug>.md` e `GET / ` com `Accept: text/markdown` para confirmar a negociação de conteúdo funciona como descrito.
- **Verificação:** Próxima auditoria reporta uma pontuação própria confirmada (não citada de segunda mão) e confirma o comportamento da negociação de conteúdo.
- **Notes:** Baixo risco, mais uma questão de fechar a verificação do que de suspeita de problema.

### 2026-08-10 added: TECH: Performance/CWV sem dado; Vercel Web Analytics confirmado desligado
- **Prioridade:** P1
- **Esforço:** 30min-2h
- **Origem:** auditoria semanal 2026-08-10; reconfirmado 2026-08-24
- **Estado:** TODO
- **Descrição:** Sem via de medição de CWV há várias semanas. `mcp__Vercel__get_web_analytics` no projeto `destaque-ai` reconfirmado em 24 ago (desta vez com parâmetros de data no formato correto) a devolver `404 Not Found: "Web Analytics not found"` - a funcionalidade continua desligada. PageSpeed Insights não foi sequer tentável nesta sessão em 24 ago (sem via de acesso disponível pelas ferramentas desta execução).
- **Ação:** Ativar Vercel Web Analytics (ou Speed Insights) no projeto `destaque-ai` no dashboard Vercel: é uma opção de configuração, não requer código.
- **Verificação:** `mcp__Vercel__get_web_analytics` devolve dados em vez de 404, ou PSI devolve resposta válida na próxima execução.
- **Notes:** Reconfirmado desligado pela 2ª vez com prova formal (não apenas repetição da recomendação de Horizonte 1). **Atualização 2026-09-28: progresso parcial real.** `curl` de saída funcionou pela primeira vez em 15 semanas: TTFB real medido directamente (mediana 414ms, 5 corridas), HTML weight real (152.844 bytes, Brotli confirmado). Tentativa directa à API do PageSpeed Insights devolveu `429 Quota exceeded for quota metric 'Queries'`: confirmado pela primeira vez que é **quota diária da própria Google**, não bloqueio de rede desta sessão: distinção importante, vale a pena tentar a horas diferentes numa próxima execução. LCP/INP/CLS continuam sem dado. `count_pageviews` (Web Analytics) reconfirmado `400: web_analytics_not_enabled`, ainda desligado.

- **Atualização 2026-11-30:** PSI `429` outra vez (5.ª semana). TTFB mediana 296 ms (edge `iad1`).

### 2026-08-10 added: STRATEGIC: Colisão do termo "GEO" com a indústria de geodesia/topografia em pesquisas genéricas
- **Prioridade:** P2
- **Esforço:** variável (conteúdo)
- **Origem:** auditoria semanal 2026-08-10 (teste multi-motor augmented, `GD1`/`GD6`/`GD7`, parcialmente `V3`/`V4`); **reconfirmado 2026-08-24 em `GD6` e `V3`**
- **Estado:** TODO
- **Descrição:** **Confirmado pela 2ª auditoria consecutiva.** Em 24 ago, `GD6` ("quem são os especialistas em GEO em Portugal?") voltou a devolver resultados dominados por empresas de geodesia/topografia (Sistopo, GEOÁREA, Geolayer, Geo21, GeoSurveys): zero resultados de AI search optimization; `V3` mostrou uma variante nova da mesma ambiguidade, com o próprio motor de pesquisa a assinalar explicitamente incerteza sobre se "GEO" significava Generative Engine Optimization ou "Geographic Expansion Outsourcing". Não há concorrente a "ganhar" estas queries: ninguém do setor de AI search aparece em nenhuma das duas semanas.
- **Ação:** Considerar conteúdo que reforce a associação do termo "GEO" (no sentido de Generative Engine Optimization) à marca: já existe glossário; avaliar se precisa de mais densidade de uso do termo em contexto correto nas páginas mais genéricas do site.
- **Verificação:** Re-testar os mesmos prompts numa próxima execução.
- **Notes:** Regra das duas auditorias satisfeita para o padrão em si (é um achado de conteúdo/mercado, não uma alavanca de motor: não se aplica diretamente a uma edição de `engine_playbooks.md`, que é sobre mecânica de motor, não sobre ambiguidade de termo de pesquisa).

### 2026-07-20 added: SCHEMA: Casos de estudo sem schema de resultado verificável
- **Prioridade:** P3
- **Esforço:** variável (schema): a parte de verificação de conteúdo está concluída
- **Origem:** auditoria semanal 2026-07-20
- **Estado:** IN PROGRESS (atualizado 2026-08-03: `author` (Organization) adicionado aos 3 casos via PR #93; schema de resultado estruturado continua por fazer)
- **Descrição:** Os 3 casos de estudo continuam sem `Review`, `AggregateRating`, nem tipo com resultado estruturado, apesar de terem métricas T0/T1 concretas e datadas em texto corrido. Confirmado de novo em 2026-08-03 no caso `/casos/saas-facturacao-b2b`: "anonimizado" continua só em metadata, não no corpo visível do artigo.
- **Ação:** Considerar adicionar dados estruturados de resultado (`Claim`/`Dataset` ou tipo dedicado). Avaliar se a divulgação de anonimização deve também aparecer no corpo visível do artigo.
- **Verificação:** Próxima auditoria confirma se algum schema de resultado foi adicionado e se a divulgação de anonimização passou a estar visível no corpo.
- **Notes:** `author` (Organization) já resolvido via PR #93: progresso parcial genuíno.

### 2026-08-10 added: SCHEMA: FAQPage da homepage é markup inerte para rich results do Google desde 7 mai 2026
- **Prioridade:** P3 (informativo: sem ação urgente)
- **Esforço:** N/A
- **Origem:** `daily-agent/news-feed.md` 2026-08-04 (Search Engine Land: fim do suporte a FAQ rich results); confirmado o markup ainda presente na auditoria de 2026-08-10
- **Estado:** TODO
- **Descrição:** A homepage declara `FAQPage`/`Question`/`Answer` (4 pares na amostra). O Google deixou de suportar rich results de FAQ na SERP desde 7 mai 2026: o markup não gera erro e continua legível por LLMs diretamente no HTML, mas não produz mais nenhum resultado visível no Google.
- **Ação:** Nenhuma correção necessária. Não recomendar `FAQPage` como alavanca de rich results em conteúdo comercial futuro; o valor do formato pergunta-resposta mantém-se para GEO (ChatGPT/Perplexity continuam a poder extrair estes blocos), só a codificação schema.org perdeu utilidade específica no Google.
- **Verificação:** N/A: item de awareness, não de correção.
- **Notes:** Cruzado do news-feed per o passo 6 do workflow da rotina ("se houve mudança no mercado que... cria nova urgência"). Aqui é o oposto: remove uma urgência que talvez existisse antes, não cria uma nova.

### 2026-07-13 added: ENTITY: Google Business Profile para o endereço de Lisboa
- **Prioridade:** P2
- **Esforço:** 30min-2h
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** Sem Google Business Profile correspondente verificado ao endereço físico de Lisboa usado como sinal de credibilidade.
- **Ação:** Criar/reivindicar Google Business Profile com NAP idêntico ao schema.
- **Verificação:** Perfil aparece em pesquisa Google pelo nome da empresa + "Lisboa".
- **Notes:** Prioridade mais baixa dado o modelo de negócio ser B2B remoto.

### 2026-07-13 added: SOCIAL: Sem presença em X, GitHub ou Reddit/HN
- **Prioridade:** P3
- **Esforço:** 1 semana (arranque) + contínuo
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** `Organization.sameAs` não inclui X/Twitter nem GitHub; sem presença confirmada em Reddit/Hacker News.
- **Ação:** Avaliar arranque de presença mínima e autêntica em Reddit. GitHub só faz sentido se/quando existir algo open-source a publicar.
- **Verificação:** Presença mínima estabelecida e sustentada por 4+ semanas.
- **Notes:** X é opcional.

### 2026-07-13 added: BACKLINKS: Zero cobertura Tier-1 PT encontrada
- **Prioridade:** P3
- **Esforço:** 1 semana+ (horizonte longo)
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** TODO
- **Descrição:** Nenhuma menção a destaque.ai ou Eduardo Mendonça encontrada em Observador, ECO, Público, Expresso, Jornal de Negócios, Dinheiro Vivo (confirmado até 27 jul; não re-verificado 03 ago).
- **Ação:** Iniciar pipeline de digital PR de forma orgânica, usando os estudos originais como gancho.
- **Verificação:** Primeira peça Tier-1 publicada.
- **Atualização 2026-10-26:** `/imprensa` lista agora nove peças, entre elas Lusa (PT e EN, 22 out) republicada por Rádio Comercial, SAPO e Diário de Notícias da Madeira, Público Brasil (22 out) e O Antagonista (24 out). Quatro são cópias de uma peça da Lusa sobre o estudo da eleição no Brasil. Por verificar nos sites dos meios (lista do próprio site; a pesquisa do proxy não as devolve). Continua sem Observador, ECO, Expresso e Negócios. Prioridade sobe para P2 (ver item novo de 26 out).
- **Notes:** Expectável para empresa fundada em 2025: horizonte 3-4, não urgente. **Atualização 2026-09-14: primeira citação de imprensa PT verificável em 9 semanas de tentativas, ainda que não Tier-1.** A Marketeer construiu pelo menos dois artigos à volta do estudo próprio "mapa das empresas de Portugal" (marketeer.sapo.pt/as-marcas-portuguesas-que-a-ia-nomeia-e-as-que-realmente-recomenda/ e um segundo artigo relacionado), citando a distinção "nomeada" vs. "escolhida" (share of recommendation) por nome. Marketeer não é uma das seis publicações Tier-1 desta metodologia (essas continuam em zero), mas é prova real de que os estudos próprios geram cobertura de terceiros verificável. Data exata não confirmada de forma independente (a "3 de setembro" citada num commit interno não bate com o texto do artigo, que só situa o estudo subjacente em "final de agosto"). Ação recomendada: identificar 2-3 publicações adicionais de marketing/negócios para pitch direto usando os estudos como gancho, e confirmar a data exata da Marketeer.

## Items DONE (últimas 4 semanas, por rastreabilidade)

### 2026-07-13 added: STRATEGIC: Schema declara alcance (ES/EN/pt-BR) que o site não cobre
- **Prioridade:** P2
- **Esforço:** 2h (decisão) + variável conforme opção
- **Origem:** auditoria semanal 2026-07-13
- **Estado:** DONE (2026-12-14)
- **Descrição:** `Organization.areaServed` inclui Espanha e Europa; `contactPoint.availableLanguage` inclui `en`, `es`, `pt-BR`. `es` e `pt-BR` continuam sem qualquer conteúdo correspondente confirmado em 2026-07-27; não re-verificado esta semana.
- **Ação:** Decidir entre (a) construir conteúdo real em `es`/`pt-BR`, ou (b) reduzir a declaração de schema a `pt-PT`+`en`.
- **Verificação:** Schema e conteúdo alinhados.
- **Notes:** Sem indício de progresso desde 2026-07-13.
- **Fechado 2026-12-14:** opção (a). O site publicou espanhol de Espanha (#296, #299), francês (#298, #300) e português do Brasil (#297, #302), com páginas legais (#301) e `hreflang` recíproco; `/es`, `/fr` e `/br` respondem 200 com `lang`, `canonical` e `inLanguage` próprios. O schema e o conteúdo voltam a dizer o mesmo.

### 2026-11-30 added: TECH: Radar com timeouts de 300 s no site e no Tracker; o site principal deixou de ter zero erros
- **Prioridade:** P1
- **Esforço:** 2-4h
- **Origem:** auditoria semanal 2026-11-30 (`get_runtime_errors`, `destaque-ai` e `destaque-ai-tracker`, 7 dias)
- **Estado:** DONE (2026-12-07): 0 timeouts de 300 s em `/radar*` (`destaque-ai`, 0 grupos de erro) e em `/api/public/radar*` (Tracker) na janela de 30 nov a 7 dez; o último era de 27 nov. Nenhum dos 3 deploys de produção da semana mexe no Radar, por isso a causa provável é carga e não correcção: se voltar, reabre-se com a mesma acção (limite de tempo curto e cache servida logo).
- **Descrição:** Em `destaque-ai`, depois de 17 semanas sem erros de runtime: 18 `Task timed out after 300 seconds` em 12 rotas `/radar/setor/*.segments/_tree.segment.rsc` e `/radar/metodologia` (23 nov 12:59 a 25 nov 16:43 UTC, 2 utilizadores); 12 "Radar: a leitura falhou; fica a versão anterior em cache" (23 nov, em `generateMetadata`); 8 "llms.txt: a leitura do Radar falhou; fica a versão anterior em cache" (25 e 26 nov). No Tracker, `/api/public/radar` e `/api/public/radar/pedido`: 66 timeouts de 300 s, 23 utilizadores, último 27 nov 20:14 UTC. O fallback para cache funciona (todas as rotas 200 a 30 nov), mas cada falha prende uma função 5 minutos, e o HTML do `/radar` quase duplicou na mesma semana.
- **Acção:** Limite de tempo curto (5-10 s) na leitura do Radar ao Tracker, com a cache servida logo e o refresco em segundo plano; medir porque `/api/public/radar` passa dos 300 s (consulta, volume do mês, arranque a frio); a `generateMetadata` não deve fazer a mesma leitura pesada que a página.
- **Verificação:** zero timeouts de 300 s em `/radar*` e `/api/public/radar*` numa janela de 7 dias.

### 2026-11-16 added: MEASUREMENT: Tracker: fan-out da auditoria semanal falha ("9 de 9 lotes, Invalid body" e timeouts de 240 s)
- **Prioridade:** P1
- **Esforço:** 2h
- **Origem:** auditoria semanal 2026-11-16 (`get_runtime_errors`, `destaque-ai-tracker`, 7 dias)
- **Estado:** DONE (2026-12-07): `[weekly-audit] fan-out` ausente da janela de 7 dias, que inclui o lote de auditoria de 30 nov 11:23 UTC (com 2 abortos do DataForSEO, tratados no item próprio). Zero `Invalid body` desde 16 nov. A separação "a correr"/"falhado" fica como melhoria, não como falha.
- **Descrição:** `[weekly-audit] fan-out` em `/api/inngest`, 6 ocorrências de 11 nov 07:56 a 16 nov 07:15 UTC, 1 utilizador. Três assinaturas: "9 de 9 lotes sem sucesso" com `Invalid body` em todos (falha de contrato, não de tempo), "2 de 4 lotes" e "1 de 8 lotes" sem resposta em 240 s ("o lote continua a correr e grava por si"). Se o `Invalid body` se repetir, uma auditoria semanal inteira fica sem dados.
- **Acção:** Ver o payload que o fan-out envia a cada lote depois do último deploy do Tracker; separar no estado da auditoria "lote a correr" de "lote falhado" para que os timeouts de 240 s não contem como falha.
- **Verificação:** zero `Invalid body` e nenhuma auditoria semanal com 100% de lotes falhados numa janela de 7 dias.

- **Atualização 2026-11-23:** `[weekly-audit] fan-out` ausente da janela de 7 dias (16 a 23 nov). **Candidato a DONE**; fecha se a próxima janela também vier limpa, com pelo menos uma auditoria semanal a correr nela.

- **Atualização 2026-11-30:** 1 ocorrência, 24 nov 17:25 UTC: "3 de 4 lotes sem sucesso", todos por "sem resposta em 240 s (o lote continua a correr e grava por si)". Sem `Invalid body`. No mesmo lote, Claude (4 timeouts de 180 s) e Perplexity (3 `429`). Não fecha: a acção de separar "a correr" de "falhado" continua por fazer.

### 2026-11-16 added: TECH: 4 builds de produção em ERROR em 20 (9 a 16 nov), todos repetidos com sucesso
- **Prioridade:** P3
- **Esforço:** 30min
- **Origem:** auditoria semanal 2026-11-16 (`list_deployments`, `destaque-ai`, produção)
- **Estado:** DONE (2026-11-30)
- **Descrição:** #236, #237, #243 e #247 falharam o primeiro build e passaram na segunda tentativa, com o mesmo commit. Sem impacto em produção (o deploy anterior manteve-se), mas a taxa de 20% sugere um passo de build instável.
- **Acção:** Ler o log de um dos builds falhados; se for timeout ou rede, ignorar; se for erro de código intermitente, corrigir.
- **Verificação:** zero builds `ERROR` com o mesmo commit a passar na repetição, numa semana com 5+ deploys.

- **Atualização 2026-11-23:** mais 2 builds `ERROR` em 14 deploys (#251 e #253, 19 nov), ambos repetidos com sucesso no mesmo commit. Seis em 34 em duas semanas (18%).
- **Fecho 2026-11-30:** 30 deploys de produção de 23 a 29 nov (#261–#291), todos `READY` à primeira, numa semana em que os testes passaram a correr no build (#279). Critério cumprido (zero `ERROR` numa semana com 5+ deploys). Reabrir se voltar.


- **Atualização 2026-11-23:** datas da Marketeer confirmadas na origem: 2 set ("estas-sao-as-marcas-portuguesas-que-a-ia-realmente-recomenda") e 24 set ("a-ia-fala-destas-13-marcas-portuguesas-mas-nunca-escolhe-nenhuma"). Observador (Mundo IA), ECO, Expresso e Negócios: sem peça confirmada.
### 2026-11-16 added: MEASUREMENT: Tracker mede `gemini-3.5-flash`; o AI Mode corre Gemini 4 Hydrogen desde 12 nov
- **Prioridade:** P1
- **Esforço:** 1h (decisão e alteração) + verificação de `max_output_tokens`
- **Origem:** news-feed 2026-11-13 (alerta fundador) e 2026-11-16; auditoria semanal 2026-11-16 (erros Gemini ainda em `gemini-3.5-flash`)
- **Estado:** DONE (2026-11-23)
- **Descrição:** A linha `gemini` de `## Tracker buyer defaults` (`models.md`) ficou igual de propósito; o Deck Builder já passou a `gemini-4-hydrogen`. O comprador português vê no AI Mode um modelo com corte de março de 2026; o Tracker mede um com corte herdado de janeiro de 2025. O prazo de decisão indicado pelo daily-agent era hoje, 16 nov.
- **Acção:** Decisão do fundador. Se mudar: conferir `max_output_tokens` (o Hydrogen conta o pensamento na saída), repor saldo Gemini antes, e marcar a data da troca na série, que deve começar depois do fim do core update (~24 nov).
- **Verificação:** erros e leituras do Tracker com `gemini-4-hydrogen` a partir da data decidida; nota de troca visível na série.
- **Fecho 2026-11-23:** a linha `gemini` de `## Tracker buyer defaults` passou a `gemini-4-hydrogen` a 17 nov (repo do skill, #200), por decisão do fundador, com tecto de saída 16384 e prazo de 240 s. Os erros da semana já aparecem como `gemini/gemini-4-hydrogen`. O saldo é outro problema: ver o item Gemini de 10 ago.

### 2026-10-19 added: TECH/GEO: /radar fora do sitemap e do llms.txt; /en/radar devolve 404
- **Prioridade:** P2
- **Esforço:** 1h
- **Origem:** auditoria semanal 2026-10-19 (`curl`: `sitemap.xml` 133 `<loc>` sem URL com "radar"; `llms.txt` sem referência; `/radar` 200; `/en/radar` 404)
- **Estado:** DONE (2026-11-23)
- **Descrição:** O Radar destaque.ai × Periscopy (#196–#199) está no ar com canonical próprio, mas nenhum crawler o descobre pelo sitemap nem pelo `llms.txt`. A versão `/en` não existe.
- **Ação:** Acrescentar `/radar` e as páginas por sector ao sitemap e ao `llms.txt`; decidir se haverá `/en/radar` (e então `hreflang` recíproco) ou se é só PT por decisão.
- **Verificação:** `grep radar` no sitemap e no `llms.txt`; pedido HEAD a `/en/radar` conforme a decisão.
- **Atualização 2026-10-26:** sem alteração: sitemap 135 URLs sem "radar", `llms.txt` (38.023 B) idêntico, `/en/radar` 404, apesar de sete deploys do Radar desde 19 out. Segunda semana aberta.
- **Notes:** O número de URLs só subiu de 132 para 133 desde 12 out.
- **Atualização 2026-11-02:** 3.ª semana: `/radar` 200 (466.320 B, 2 blocos JSON-LD), ainda fora do sitemap e do `llms.txt`; `/en/radar` 404.

- **Atualização 2026-11-16:** 5.ª semana. Sitemap 148 URLs (lastmod 13 nov) e `llms.txt` 43.236 B, ambos refeitos esta semana, ambos sem `/radar`; `/en/radar` 404. O `/radar` pesa agora 1.072.517 B.
- **Fecho 2026-11-23:** `sitemap.xml` com 165 `<loc>`, 17 deles do Radar (`/radar`, `/radar/metodologia` e 15 setores), `lastmod` 16 a 19 nov; `/radar` no `llms.txt`; `/radar/setor` responde 307 para `/radar` (#249, #257). Fica de fora `/en/radar` (404), que passa a item próprio P3.

### 2026-08-24 added: ENTITY/STRATEGIC: Convergência da descrição de entidade por motor: baseline dia 1, "consultoria" não "software"
- **Prioridade:** P1
- **Esforço:** variável: depende se o título/schema já corrigido hoje for suficiente ou se precisa de reforço
- **Origem:** auditoria semanal 2026-08-24 (novo teste per `routines/destaque-ai-self-audit-weekly.md`, métrica introduzida esta semana)
- **Estado:** DONE (2026-11-16), por decisão
- **Descrição:** Horas depois de o founder corrigir o título por omissão do site (de "com método" para "software de visibilidade em IA", em resposta a uma AI Overview da Google que descrevia destaque.ai como "consultoria"), o primeiro teste desta métrica nova confirma o mesmo problema em Claude augmented: PT e EN classificam destaque.ai como "consultoria"/"consultancy", não como empresa de software; a versão EN nem sequer menciona o Visibility Tracker.
- **Ação:** Acompanhar semana a semana (a correção de hoje ainda não tinha tido tempo de propagar no momento deste teste: esperado no dia 1). Se "consultoria" persistir para além de 2-3 semanas, investigar se é preciso reforçar além do título (`Organization.@type`, descrição do schema, primeiro parágrafo visível de cada página).
- **Verificação:** Próximas 2-3 execuções mostram convergência crescente para "empresa de software" nas respostas testadas.
- **Notes:** Ponto de partida da série, não uma falha: mas cross-valida de forma independente o problema que o founder já tinha visto em produção no mesmo dia.
- **Atualização 2026-11-16: DONE por decisão.** A 10 nov o fundador decidiu que a destaque.ai é a agência e o Periscopy o software (#237, #238). Título da homepage "Agência SEO e de visibilidade no ChatGPT · destaque.ai"; `llms.txt` "Tech Marketing Agency portuguesa, de consultoria e software". A descrição dos motores ("consultoria de GEO em Lisboa") deixa de contradizer o site. A métrica de convergência deixa de ter objecto.

### 2026-09-07 added: CONTENT: Meta description de /sobre não reforça "empresa de software"
- **Prioridade:** P3
- **Esforço:** 15-30min
- **Origem:** auditoria semanal 2026-09-07 (fetch direto a `/sobre`)
- **Estado:** DONE (2026-11-16), obsoleto
- **Descrição:** A meta description de `/sobre` diz "Operação especializada em Generative Engine Optimization": não está errada, mas também não usa "empresa de software", a formulação já consistente na homepage, no `llms.txt` PT e no JSON-LD da própria página `/sobre` (`Organization.description`, `WebPage.description`). Inconsistência menor, mas no mesmo eixo do achado maior desta semana (finding 2, `llms.txt` `/en/about`).
- **Ação:** Atualizar a meta description de `/sobre` para reflectir "empresa de software" ou formulação equivalente, alinhada com o resto do site.
- **Verificação:** Meta description de `/sobre` consistente com a homepage e o JSON-LD da mesma página.
- **Notes:** Baixo risco, baixa urgência: item de higiene, não de correção de erro. **Atualização 2026-09-14:** 2ª semana em aberto, confirmado sem alteração por fetch direto.
- **Atualização 2026-11-16:** obsoleto. O alvo "empresa de software" foi abandonado pela decisão de posicionamento de 10 nov (#238 reescreveu o Sobre em PT e EN).

### 2026-10-05 added: MEASUREMENT: Tracker: crédito da API Anthropic esgotado (Claude), lotes de 5 e 12 out
- **Prioridade:** P0 (REPETIDO a 26 out: quarta semana com registo)
- **Esforço:** 15-30min
- **Origem:** auditoria semanal 2026-10-05 (`get_runtime_errors`, `destaque-ai-tracker`, 7 dias)
- **Estado:** DONE (2026-11-09)
- **Atualização 2026-10-26:** quarta semana com registo: lote de 26 out, 07:03–07:14 UTC, `claude-sonnet-5` knowledge e augmented. No mesmo lote falham Gemini (402), DeepSeek (402/429 por saldo) e SerpApi/DataForSEO (sem pesquisas): o problema é de gestão de saldo em quatro fornecedores, não do Claude. Acção proposta: um único alerta de saldo (cron `ops-health`) e recarga automática em todos; até lá, suspender o motor em falta em vez de gerar dezenas de falhas por lote. Notificação enviada.
- **Atualização 2026-10-19:** terceira repetição: lotes de 16 out (10:58 UTC) e 19 out (07:00–07:11 UTC), ~35 grupos `claude-sonnet-5 (knowledge)`. Três avisos sem efeito; a recarga automática continua sem estar activa. Notificação enviada. Escalar: bloquear o lote do motor Claude enquanto não houver saldo (evita 35 falhas diárias ruidosas), ou repor saldo hoje.
- **Atualização 2026-10-12:** o erro repetiu-se hoje, ~35 grupos, 07:02–07:11 UTC, `/api/audit/run-batch`. Notificação enviada ao fundador. A recarga automática não está activa ou o top-up de 5 out não foi feito.
- **Descrição:** `claude/claude-sonnet-5 (knowledge) failed: 400 ... Your credit balance is too low to access the Anthropic API`: mais de 30 grupos de erro de 1 ocorrência cada, todos entre 07:01 e 07:10 UTC de 5 out, rota `/api/audit/run-batch`. O motor Claude do Periscopy fica sem medição no lote diário.
- **Ação:** Repor crédito em Plans & Billing e activar recarga automática. Considerar migrar de `claude-sonnet-5` para `claude-sonnet-5-5` (`models.md`).
- **Verificação:** zero ocorrências numa janela de 7 dias.
- **Notes:** Mesmo padrão dos esgotamentos OpenAI (set) e Gemini (set): três fornecedores, três esgotamentos manuais. Sugere alerta de saldo, não só top-up.
- **Atualização 2026-11-02:** Sem `credit balance is too low` na janela de 26 out a 2 nov (última 26 out 07:14 UTC, antes da janela). Por confirmar recarga: ausência não é prova. Passa a P1 se confirmado; manter P0 até lá. Sete timeouts de 180 s em `claude-sonnet-5` (augmented).
- **Atualização 2026-11-09:** sem `credit balance is too low` em 14 dias (última 26 out 07:14 UTC), com lotes diários a correr (timeouts de 180 s em `claude-sonnet-5` a 9 nov 07:00 UTC mostram pedidos a chegar à API). Fechado por evidência indirecta; reabrir se o erro regressar. Alerta de saldo nos restantes fornecedores continua no item de 26 out.

### 2026-07-27 added: CONTENT: Cadência de publicação parada desde 17 jul
- **Estado:** DONE (2026-08-24)
- **Descrição:** Hiato editorial escalado três vezes consecutivas (27 jul, 03 ago, 10 ago), chegando a 26/28 dias sem publicação.
- **Notes:** Resolvido com folga: 11 posts novos entre 10 e 23 ago, mais duas páginas-pilar novas (`/agencia-geo`, `/playbook`). A maior vaga de publicação editorial já vista por este Routine. Ver `audit-baseline.md` Secção 8.

### 2026-08-10 added: GEO: llms.txt: falha de fetch distinta do bloqueio de rede geral
- **Estado:** DONE (2026-08-24)
- **Descrição:** Duas execuções (10 ago, e implicitamente antes) não conseguiram confirmar `llms.txt` por uma falha de fetch específica desta sessão (`"Unable to create shareable URL"`).
- **Notes:** Confirmado esta semana como falha da ferramenta desta sessão, não do site: `llms.txt` funciona, é rico e bem estruturado (resumo por secção, secção EN própria, negociação de conteúdo em markdown documentada). Ver `audit-baseline.md` Secção 7.

### 2026-07-20 added: GEO: llms.txt não referencia as novas páginas /en/
- **Estado:** DONE (2026-08-03)
- **Descrição:** `/en/about`, `/en/studies` e as 3 traduções de estudos estavam publicados e no `sitemap.xml`, mas não listados em `llms.txt`.
- **Notes:** Resolvido via PR #93 (27-31 jul). `llms.txt` confirmado diretamente em 2026-08-03 com secção "English" nova. Mantém-se aqui 4 semanas por rastreabilidade.

### 2026-07-27 added: GEO: hreflang em falta na página pilar /consultoria-geo-portugal e x-default em falta no estudo mais recente
- **Estado:** DONE (2026-08-03): resolvido parcialmente por implementação, parcialmente por decisão explícita
- **Descrição:** `/consultoria-geo-portugal` não tinha `hreflang`; o estudo mais recente tinha o par `pt-PT`/`en` mas faltava `x-default`.
- **Notes:** O `x-default` foi adicionado aos 3 estudos PT via PR #93, confirmado diretamente em 2026-08-03 no estudo amostrado. A parte da página pilar foi resolvida por **decisão explícita**, não por implementação: a mensagem de commit da PR #93 explica que só páginas com contrapartida noutra língua declaram `hreflang` no site, e a página pilar não tem par EN, pelo que declarar `hreflang` sem par seria incorrecto. Esta auditoria aceita essa leitura como razoável e fecha o item, mas regista que não houve mudança de código para essa parte, apenas confirmação de que não era uma lacuna genuína.

### 2026-07-20 added: GEO: Multimodal: primeira ruptura confirmada, mas isolada e sem ImageObject
- **Estado:** DONE (2026-08-03)
- **Descrição:** `/tracker` tinha 12 imagens com `alt` descritivo mas sem `ImageObject`; o estudo e a página pilar continuavam com zero imagens.
- **Notes:** `ImageObject` adicionado às 12 imagens (PR #95) e mais 2 imagens novas com `ImageObject` desde o início (PR #96, total 14): confirmado no HTML renderizado per mensagem de commit. Estudo e página pilar continuam com zero imagens: não confundir "backlog fechado para o `/tracker`" com "multimodal resolvido sitewide"; ver novo item recomendado em Horizonte 2 do `audit-baseline.md` para estender a outras páginas.

### 2026-07-27 added: MEASUREMENT: Bug de produção no Tracker: /competitors/[id] rebenta para pelo menos um cliente real
- **Estado:** DONE (2026-08-03): resolvido, não confirmado por commit específico
- **Descrição:** `TypeError: S.services.join is not a function`, rota `/competitors/[id]`, 7 ocorrências, 2 utilizadores, 25 jul.
- **Notes:** Não aparece na lista de 12 grupos de erro dos últimos 7 dias (`mcp__Vercel__get_runtime_errors`, 03 ago). Marcado DONE com ressalva: não se identificou o commit específico que o corrigiu: se reaparecer numa próxima execução, reabrir em vez de assumir recorrência de um problema "novo".

### 2026-07-20 added: CONTENT: Cadência de publicação parada desde 06 jul 2026
- **Estado:** DONE (2026-07-20)
- **Notes:** Resolvido dentro de uma semana em julho: 6 posts + 2 estudos publicados entre 06-17 jul. Mantido aqui por rastreabilidade; nota: um hiato **novo e distinto** (desde 15/13 jul) está registado como item TODO separado acima: não confundir os dois.

### 2026-07-20 added: E-E-A-T: Sem case studies públicos
- **Estado:** DONE (2026-07-20), com ressalva: ver item SCHEMA acima
- **Notes:** 3 casos publicados em `/casos`. Ressalva sobre schema de resultado e divulgação de anonimização tratada como item SCHEMA separado, ainda aberto.

### 2026-07-20 added: SCHEMA: /perguntas não amostrado nesta execução
- **Estado:** DONE (2026-07-27)
- **Notes:** Confirmado `FAQPage`+`Question`+`Answer`+`BreadcrumbList`+`WebPage` (speakable), 26 perguntas declaradas.

### 2026-07-13 added: SCHEMA: Templates não amostrados nesta execução
- **Estado:** DONE (2026-07-20)
- **Notes:** `/servico`, `/sobre`, `/glossario` todos confirmados com schema rico.
