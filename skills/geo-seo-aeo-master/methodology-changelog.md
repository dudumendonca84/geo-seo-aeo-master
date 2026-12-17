# SINAL methodology changelog

**SINAL**: *Sistema Integrado destaque.ai de Notabilidade em AI search e LLMs.*

Audit trail of how SINAL has evolved. Evolution criteria are defined in `SKILL.md` § Methodology evolution.

Each entry: date, version, trigger, source, sections changed in `SKILL.md` or other files. Most recent first.

---

## 2026-12-17: O item 5 do playbook do AI Overviews passa a apontar para a página de produto

- **Trigger:** passagem diária por motor. Em 64 pesquisas de software B2B nos EUA, as listas "melhores de" com o produto da própria editora caíram de 37% para 2% dos links do AI Overviews entre Junho e Dezembro de 2026, e as páginas de produto e homepages do fornecedor subiram de 12% para 45%, sobretudo porque o AIO passou a ligar o nome do produto ao site de quem o vende (Lily Ray com DataForSEO, [Search Engine Journal, 16 Dez 2026](https://www.searchenginejournal.com/google-ai-overviews-linked-product-pages-ahead-of-lists-in-64-searches/601815/), secundária); Rajan Patel, da Google, confirmou "lots of changes" ao longo do ano.
- **O que muda:** `references/engine_playbooks.md`, bloco `google_aio`, item 5 em PT, EN e ES (mesma posição, mesmo número de itens): o número de Junho (69% de citações sem recomendação) dá lugar ao de Dezembro, e o item ganha a ação de garantir que a página de cada produto diz em texto o nome, a categoria e para quem é. Mecanismo em `references/frameworks.md` §5, números em `references/benchmarks.md` §61.
- **O que não muda:** a regra de não depender de listicles auto-promocionais e a referência à política de spam; nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder.

---

## 2026-12-10: Os playbooks dos motores e o cérebro passam a escrever em espanhol de Espanha

- **Trigger:** o produto Periscopy passou a servir clientes em `es-ES` (10 Dez 2026, PR #1259 do Tracker), e três coisas que a skill escreve ficavam noutra língua: o «Cómo mejorar» de cada motor lia o bloco inglês, e a narrativa e as oportunidades de negócio não tinham instrução para o espanhol.
- **O que muda:** `references/engine_playbooks.md` ganha o bloco `## Deck Builder/Tracker playbooks (ES)`, espelho do português e do inglês (13 motores, os mesmos itens pela mesma ordem), em espanhol de Espanha a tratar por tú, com os rótulos «Cómo decide:» e «Haz:». `references/narrative_templates.md` § 6 (regra 5) e `references/business_opportunities.md` § 6 e § 7 passam a dizer as quatro línguas do cliente, com o `es-ES` em espanhol de Espanha e tú. `scripts/validate-skill-tables.mjs` ganha o Contrato 6c: os blocos (EN) e (ES) têm as chaves e o número de itens do português. `INTERFACES.md` (Contrato 6) e `daily-agent/daily-prompt.md` dizem os blocos por língua e os rótulos.
- **O que não muda:** o método, as alavancas e as fontes de cada motor; o bloco português e o inglês ficam como estavam. O Tracker reconhece «Haz:» e «Cómo decide:» a partir do PR que acompanha este (antes disso, o bloco (ES) aparece como texto corrido, sem a lista nem o botão de adotar): fundir primeiro o do Tracker.

---

## 2026-12-10: Cliques do AI Overviews e AI Mode passam a ler-se pela API do Search Console

- **Trigger:** nova telemetria first-party (trigger listado em `SKILL.md` § Methodology evolution). A 9 Dez 2026 a Google acrescentou à Search Analytics API o parâmetro `scope: generativeAi`: cliques, impressões e CTR das funcionalidades de IA generativa (AI Overviews, AI Mode, Discover generativo) por página, com histórico desde 18 Mai 2026, sem posição média e sem consultas ([Search Central](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms), leitura direta).
- **O que muda:** `references/metrics.md` (secção do AIO/AI Mode, ponto 7 da medição e "Google Search Console"): o que a 2 Dez estava escrito como "só na interface" passa a "na interface e na API". A linha de base de cliques do AIO/AI Mode pode ser recolhida automaticamente, sem exportações manuais.
- **Por rever por uma pessoa (fora dos caminhos de routine):** `SKILL.md` § Audit workflow, no mesmo ponto já assinalado a 2 Dez: o acesso ao Search Console pedido no onboarding passa a servir também para recolha automática pelo Tracker.
- **O que não muda:** nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder. A quota de impressões por grupo de consultas continua só na interface.

---

## 2026-12-09: O item 1 do playbook do ChatGPT passa a pedir a resposta escrita, com fonte

- **Trigger:** passagem diária por motor. A 8 Dez 2026 a Ahrefs publicou uma comparação de ~3 mil páginas encontradas pelo ChatGPT para ~760 perguntas (GPT-6 Luna, Out a Nov 2026): 54% das citadas respondem à pergunta, contra 22% das ignoradas; a resposta no topo da página e o schema não separam ([Ahrefs](https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/), leitura direta a 9 Dez 2026).
- **O que muda:** `references/engine_playbooks.md`, bloco `### chatgpt` (PT e EN), item 1 do Faz: acrescenta "com a resposta escrita por extenso e não só o tema tratado" e a fonte. `references/frameworks.md` §5 (secção nova sobre páginas citadas contra ignoradas) e `references/benchmarks.md` §58.
- **O que não muda:** a ordem dos itens, nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder. Estudo correlacional: não sobe nenhuma alavanca nova, só dá fonte a uma que já lá estava.

---

## 2026-12-02: Cliques do AI Overviews e AI Mode passam a ser first-party; Favoritos entram nos playbooks da Google

- **Trigger:** nova telemetria first-party (trigger listado em `SKILL.md` § Methodology evolution). A 1 Dez 2026 a Google pôs cliques e CTR nos relatórios de IA generativa do Search Console, a nível global, e começou a mostrar grupos de consultas com quota de impressões (em faixas de 20 pontos, rollout gradual) ([Search Central](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), leitura direta). No mesmo dia juntou Preferred Sources e Follows em Favoritos, que passam a valer no AI Overviews e no AI Mode em todas as línguas ([documentação](https://developers.google.com/search/docs/appearance/favorites), leitura direta).
- **O que muda:** `references/metrics.md` §5 e "Measurement tools" (a linha de base de cliques do AIO/AI Mode deixa de ser estimada; a quota de impressões por grupo de consultas complementa o Tracker sem o substituir). `references/engine_playbooks.md`, bloco `### google_aio` (PT e EN), itens 7 (Favoritos) e 8 (usar os grupos de consultas para achar buracos de conteúdo), e item 4 do `### google_ai_mode`. `references/frameworks.md` §5 (Favoritos como camada por utilizador na escolha de fontes) e `references/benchmarks.md` §57.
- **Por rever por uma pessoa (fora dos caminhos de routine):** `SKILL.md` § Audit workflow devia pedir, no onboarding, acesso ao Search Console para ler cliques e CTR das funcionalidades de IA e o cartão de grupos de consultas; e a auditoria devia verificar se o site aparece na ferramenta de Favoritos. O post não fala da Search Analytics API: se o Tracker quiser ler estes números de forma automática, tem de esperar pela documentação da API.
- **O que não muda:** nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder.

---

## 2026-11-25: O Google-Extended deixa de ser alavanca do AI Overviews

- **Trigger:** passagem diária por motor. A 24 Nov 2026 a Google atualizou duas páginas: [gen-ai-controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) ("Google-Extended status is not used as a ranking signal in Search and doesn't affect a site's inclusion in Search"; na tabela, ficar no AI Overviews e no AI Mode e limitar treino noutros produtos faz-se com "Disallow Google-Extended") e [Google-Extended](https://developers.google.com/crawling/docs/google-extended) (o grounding coberto é "aside from Search and other Search services"; a presença no AI Overviews e no AI Mode é da opção de IA generativa do Search Console). Lidas diretamente a 25 Nov. No mesmo dia, [Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality): só entram como links páginas indexadas e elegíveis para snippet.
- **O que muda:** `references/engine_playbooks.md`, bloco `### google_aio` (PT e EN), item 3 do Faz. Dizia "Permita o Google-Extended no robots.txt: sites que o bloqueiam são significativamente menos recuperados pelo AI Overviews" com base em Grossman et al. (SIGIR 2026), uma associação. Passa a mandar manter ligada a opção de IA generativa do Search Console e não restringir o snippet nas páginas que se quer ver citadas, e diz que o Google-Extended governa o treino e os outros produtos de IA da Google. O `google_ai_mode` herda pelo item 1. `references/frameworks.md` §2 (nota a seguir ao parágrafo do Grossman) e §5 (secção nova sobre a atribuição), `references/benchmarks.md` §27 (caveat) e `references/models.md` (Google: core updates pré-anunciados e docs novas).
- **Por rever por uma pessoa (fora dos caminhos de routine):** `SKILL.md` § Audit workflow continua a pedir para assinalar o `Google-Extended` em falta no robots.txt, o que está certo como higiene de treino, mas não deve ser lido como risco de visibilidade no AIO; e a auditoria devia perguntar ao cliente se a opção de IA generativa do Search Console está ligada e procurar `nosnippet`/`max-snippet` restritivos nas páginas-chave. **Feito a 15 Dez 2026** (PR humano, #210): `SKILL.md` § Audit workflow, secção 6 (o `Google-Extended` como higiene de treino) e secção 7 (o que decide a presença no AI Overviews e no AI Mode, com o excerto e a opção do Search Console).
- **O que não muda:** nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder.

---

## 2026-11-23: Meta AI ganha o robô das respostas, e a Amazon passa a ter listas de IPs

- **Trigger:** passagem diária pelos robôs. A documentação Meta Web Crawlers (atualizada a 21 Mai 2026) nomeia o `Meta-WebIndexer` como o robô que lê a web para as respostas da Meta AI ("helps us cite and link to your content in Meta AI's responses"), mais o `Meta-ExternalFetcher` e o `Meta-ExternalAds`; a página Amazonbot documenta o `Amzn-SearchBot` e o `Amzn-User` e três listas de IPs. Nada disto estava na skill.
- **O que muda:** `references/engine_playbooks.md` bloco `### meta_ai` (PT e EN): uma frase sobre o `Meta-WebIndexer` ser o robô das respostas, independente do de treino. `references/frameworks.md` (tabela "Other AI crawlers"), `references/models.md` (secção Meta) e `references/como-os-motores-leem.md` §5.3 (linhas Meta e Amazon). Na auditoria técnica, o robots.txt lê-se também para `Meta-WebIndexer` e `Amzn-SearchBot`.
- **O que não muda:** nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder; a verificação por IP no código (`lib/crawl/`) não lê esta tabela e fica para o Tracker decidir.

---

## 2026-11-22: O que as routines escrevem passa por uma trava antes do main

- **Trigger:** revisão de segurança do caminho de absorção. O daily-agent lê Reddit e a web e escreve em `references/` e `daily-agent/`; o `routine-automerge.yml` leva isso ao main sem humano; o Tracker lê `references/` com cache de 1 h e cola o texto no prompt da Routine do cérebro, que tem o segredo de operador. Uma frase plantada numa página lida pelo agente podia virar instrução a um agente com poderes de operador.
- **O que muda:** `scripts/trava-injecao.mjs` corre no workflow antes do merge, sobre as linhas acrescentadas, com cinco regras (`instrucao-ia`, `infra`, `segredo`, `dominio-novo`, `invisivel`). Com achados, ou com erro da trava, o merge não acontece: o ramo fica, abre-se um PR em rascunho com a etiqueta `trava-injecao` e a lista dos achados. Nada se apaga. `daily-agent/daily-prompt.md` passa a dizê-lo ao agente.
- **Medido antes de ligar:** nos 35 merges automáticos de 23 Out a 22 Nov 2026, a trava teria retido 5, todos pela regra `dominio-novo` e todos legítimos (`internetcollective.org`, `rohitai.com`, `fullpress.it`, `agent.bot.goog` citado da documentação da Google, e três domínios citados pelos motores no auto-diagnóstico de 16 Nov). As outras quatro regras: zero achados. Nesse auto-diagnóstico havia também rotas `/api/` do Tracker e o Supabase, que são o assunto do ficheiro: em `destaque-ai-self/` a regra `infra` deixa passar esses nomes e continua a reter segredos, comandos e verbos HTTP.
- **Revisão independente (mesmo dia):** a leitura do diff passou a ser por ficheiro e pelas contagens do `@@` (uma linha "+++ x" desviava o resto), um ficheiro com linhas acrescentadas que não se leia é erro, e um NUL, um binário, uma ligação simbólica ou UTF-8 inválido são achados. Regras novas: FR, DE e IT, NFKC, homóglifos, mais invisíveis, URLs desarmados e `data:`. `daily-prompt.md`, `routines/` e `SKILL.md` saem da lista do automerge. Medido outra vez: 5 retidos em 35, os mesmos.
- **Limite declarado:** o workflow que corre num push é o do ramo enviado, e o main não tem rulesets; um ramo comprometido pode saltar a trava. A correção (ruleset e merge num job com token de GitHub App) fica fora deste PR. Ver `INTERFACES.md`.
- **O que não muda:** nenhum ficheiro, cabeçalho ou tabela lidos pelo Tracker ou pelo Deck Builder.

---

## 2026-11-20: O que conta como oportunidade de negócio, e a prova de cada ação do plano

- **Trigger:** o ecrã «Oportunidades de negócio» da destaque.ai mostrava «Quem compra serviços B2B já pergunta primeiro à IA», com avaliações no Clutch e páginas novas como ações. Founder: é tese de mercado e trabalho do plano; *"não só isso, mas também segmento não explorado, etc, tem que ser mais profundo"*.
- **O que muda:** `references/business_opportunities.md` § 1 reescrita. Uma oportunidade é um grupo de clientes com procura medida que a marca pode ganhar e ainda não ganha. Dez famílias de oportunidade, ilustrativas e não fechadas (`mercado`, `oferta`, `canal` com os agentes de IA, `produto_tecnico`, `concorrencia`, `tempo`, `parcerias`, `reputacao`, `dados_e_conteudo`, `outro`), com exemplos de retalho, saúde e serviços B2B e a regra de misturar famílias, sete portas, das quais quatro fecham (muda a quem, o quê, onde ou quando a marca vende, porque partir das perguntas onde a marca está ausente é análise de lacunas, ou seja, plano; grupo nomeado; procura com fonte; direito de ganhar) e três se dizem sempre, aceitando «não medido ainda» (quem ganha hoje, tamanho, refutação), dois testes (troca de nome, sem IA), ações comerciais com a visibilidade só como apoio, as exclusões, e os sete cartões da destaque.ai de 16 Nov 2026 como exemplos resolvidos (1 real, 2 metade, 3 plano, 1 recusa). O uso de IA no setor deixa de ser a primeira oportunidade (revoga a regra de 11 Nov 2026) e passa a contexto. `gap_action_mapping.md` § "De uma oportunidade de negócio a ações" ganha a regra 5.
- **Portas:** quatro fecham (muda a quem, o quê, onde ou quando; grupo nomeado; procura com fonte; direito de ganhar) e três dizem-se sempre, com «não medido ainda» permitido (quem ganha hoje, tamanho, refutação). Exemplos aprovados pelo founder (white label, concursos públicos, Black Friday, PRR, associações setoriais, diagnóstico do tráfego perdido).
- **Plano:** `gap_action_mapping.md` ganha a regra da prova (a prova depende da dimensão da ação; um ativo exato por ação; proibida só a ação sem prova e sem ativo) e recebe em `context.do_negocio` o que as oportunidades de negócio devolvem como plano, para nada se perder. Medido nas 48 ações abertas de três clientes, sem os nomear: 37 cumprem, 9 para reescrever, 2 saem.
- **O que não muda:** os campos que o Tracker valida. Entram opcionais: `tipo`, `refutacao` e `para_o_plano` nas oportunidades, `do_negocio` e `de_negocio` no plano; ver Contrato 21 em `INTERFACES.md`.

---

## 2026-11-19: A auditoria técnica passa a ler o peso dos recursos, o hreflang recíproco e o sitemap por dentro

- **Trigger:** o Grok leu o destaque.ai a 17 Nov 2026 e apontou o que a Saúde do site do Periscopy não via: o logótipo PNG de 195 KB com 4119×960 px no JSON-LD, 838 KB de JavaScript na página inicial, o H2 partido à volta do «20%», 4 de 165 endereços do sitemap sem `lastmod`, a `og:image` sem `og:image:alt`, uma rota que respondia 404 e 35 artigos `/en/` com o endereço em português. Founder: *"nós vendemos SEO, vem um bot e faz coisas que você não achou?"*.
- **O que muda:** `SKILL.md` § Audit workflow, nas secções 4 (Performance), 5 (SEO on-page), 6 (SEO technical) e 7 (llms.txt): peso do JavaScript e das imagens principais, subtítulos partidos, endereço na língua de outra versão, perguntas do `FAQPage` fora do texto, campos do `Article`, `og:image:alt` e `twitter:image:alt`, `hreflang` recíproco, `lastmod` em falta e no futuro, linhas `Sitemap:` do `robots.txt`, protocolo e `www` misturados, endereços internos que respondem 404, e o `llms.txt` por dentro.
- **Onde se mede:** a Saúde do site do Periscopy (tracker, PRs #1110 e #1115), como sinais fora da nota, salvo o `llms_txt` (ver a seguir).
- **Muda a nota técnica num caso (decisão do founder, 19 Nov 2026):** um `/llms.txt` que responde 200 com uma página HTML conta como ausente no check `llms_txt`, que pesa na nota. Medido nesse dia num scan novo do k2med.com (o único dos seis clientes com `llms_txt` presente que serve HTML em `/llms.txt`): nota do site de 79 para 72, nota dos checks técnicos de 89 para 80. Os outros sinais desta entrada ficam fora da nota.
- **O que não muda:** nenhuma tabela, cabeçalho ou chave lidos pelo Tracker ou pelo Deck Builder. Os limites de peso (JavaScript acima de 500 KB sem compressão, logótipo acima de 100 KB ou de 2000 px, outras imagens acima de 500 KB) são nossos e assim ficam ditos ao cliente: não há número publicado por um motor.

---

## 2026-11-15: A ordem de ataque do plano e um só denominador na leitura

- **Trigger:** revisão do founder ao relatório da Lusíadas Saúde (versão 2 do capítulo 09 do relatório do prospect).
- **O que muda:** `references/gap_action_mapping.md` ganha «A ordem de ataque: o que vem primeiro»: um facto errado da IA sobre a marca é a primeira ação, a média das fichas do Google abaixo de 4,0 entra no plano, e uma ação de efeito perto de zero (o `llms.txt`) não está entre as seis primeiras. `references/narrative_templates.md` §2b': o denominador da semana não conta as respostas-sentinela (`[sem AI Overview]`), a mesma base da capa do relatório.
- **O que não muda:** nada sai do plano por prioridade; nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder.

---

## 2026-11-15: Sai a tabela «Conversão por setor (relatório)»

- **Trigger:** decisão do founder. O capítulo 09 do relatório do prospect deixou de mostrar euros (tracker #1080), e a tabela ficou sem leitor. Founder, 15 Nov 2026: *"tira"*.
- **O que muda:** `references/benchmarks.md` perde a secção `## Conversão por setor (relatório)` (taxas da Ruler Analytics para a IA e para a saúde, contrato com `src/lib/skill/conversao.ts`, ficheiro apagado no tracker #1080).
- **O que não muda:** a secção 54 (tráfego e conversão de IA contra o Google orgânico) e o `## Deck Builder core stats` ficam iguais. Nenhum outro leitor no Tracker nem no Deck Builder.

---

## 2026-11-13: O modelo do AI Mode muda para o Gemini 4 Hydrogen, e o Deck Builder acompanha

- **Trigger:** novo modelo passa a default num produto de pesquisa com IA (gatilho de `SKILL.md` § Methodology evolution). A Google tornou o Gemini 4 Hydrogen o modelo por defeito do AI Mode a 12 Nov 2026, global e em todas as línguas do AI Mode, e usa-o nas perguntas mais difíceis do AI Overviews.
- **Fonte:** [blog.google, Search, 12 Nov 2026](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/) e [blog.google, modelo](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/), lidos diretamente; "new default model in AI Mode & being used for your hardest questions in AI Overviews" (Robby Stein no X, via [SE Roundtable](https://www.seroundtable.com/google-search-gemini-4-hydrogen-42526.html), secundária); notas de migração e preços no AI Studio, lidos diretamente.
- **O que muda:** `references/models.md`: linha do Hydrogen na tabela Google, produtos AI Mode e AIO, `## Token prices` e `## Search prices` com `gemini-4-hydrogen`, e `## Deck Builder API mappings` `gemini` `production` de `gemini-3.5-flash` para `gemini-4-hydrogen`, com caveat. `references/model_cutoffs.md`: linha `gemini-4-hydrogen` a `unknown`. `engine_playbooks.md`, PT e EN: `google_ai_mode` ganha o passo 5 (cobrir subtemas, pelo fan-out alargado). `frameworks.md` §5: nota sobre o fan-out.
- **O que não muda (de propósito):** `## Tracker buyer defaults` continua no `gemini-3.5-flash`. Mudar o modelo que o Tracker mede a meio do core update de Novembro parte a série semanal, e o Hydrogen conta o pensamento no `max_output_tokens` (um teto baixo devolve respostas cortadas). Decisão do founder, depois de conferir o teto de saída no código do Tracker e do Deck Builder.

---

## 2026-11-11: A auditoria passa a ler as preferências de IA da Bing (ai-training, ai-grounding)

- **Trigger:** novo sinal oficial de um fornecedor que muda o que se verifica numa página. A Bing publicou a 30 Out 2026 preferências separadas de treino e de grounding, e o agente diário só o apanhou a 11 Nov.
- **Fonte:** [blogs.bing.com, 30 Out 2026](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/), lido diretamente.
- **O que muda:** `references/frameworks.md` §2 ganha a secção da Bing (tokens, valores, calendário: honradas a 1 Fev 2027, `NoArchive`/`NoCache` deixam de valer para IA a 1 Mar 2027, preferência temporária no BWT desde 15 Dez 2026). `engine_playbooks.md`, PT e EN: `copilot` ganha o passo 5 (rever `NoArchive`/`NoCache` e usar `disallowextended` em vez de `disallow` quando o objetivo é só sair dos serviços de terceiros).
- **Por fazer por um humano:** o passo de robots do `SKILL.md` §7 deve passar a procurar `ai-grounding`/`ai-training` (meta `Bingbot` e `X-Robots-Tag`) e `NoArchive`/`NoCache`. Não foi tocado aqui porque o `SKILL.md` está fora dos caminhos que o automerge da routine aceita.
- **O que não muda:** nenhum cabeçalho, chave ou tabela lidos pelo Tracker ou pelo Deck Builder; nenhum agente novo, portanto `como-os-motores-leem.md` §5.3 fica igual.

---

## 2026-11-08: Os robôs e as listas de IPs passam a ser vigiados todos os dias

O founder pediu que a skill monitorize a verificação dos robôs de IA. O agente diário ganha uma passagem obrigatória por cada lista de IPs e cada página de robôs dos fornecedores (`daily-prompt.md`): endereço, formato, agente novo, fornecedor que passou a publicar. Quando muda, atualiza `como-os-motores-leem.md` §5.3 e avisa o founder do que o tracker tem de mudar. O §5.3 ganha a Meta (rotas do AS32934) e a Amazon (DNS inverso), e o §5.4 corrige a causa da ausência do `Googlebot`: não era a cache da CDN, era o recetor a recusar os pedidos sem `Referer`, que são precisamente os dos robôs verdadeiros.

## 2026-11-08: Os motores leem uma cópia guardada, e quem decide a inclusão é o robô de indexação

- **Trigger:** a pergunta "quanto tempo demora uma alteração no site a aparecer numa resposta, e porquê" não tinha resposta na skill, e a resposta implícita estava errada em dois pontos. A skill dizia que a pesquisa do ChatGPT corre sobre o índice Bing e que bloquear os agentes em tempo real (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) tira a marca do assistente.
- **Fonte:** documentação dos robôs da OpenAI, da Anthropic, da Perplexity, da Google e da Microsoft, lida a 8 Nov 2026; a experiência com 20 sites e valores por visitante de Seiden et al. (arXiv 2605.13706, CCS 2026, consultas de março a abril de 2026, sobretudo por API); Perplexity Research (25 Set 2025); Botify (23 Abr 2026); Peec AI (4 Set 2026, fonte única e vendedora); e os registos e as respostas medidas do próprio destaque.ai, de junho a novembro de 2026.
- **O que muda:** nova referência `references/como-os-motores-leem.md`, com a origem do texto motor a motor, o caminho da recolha à citação, a latência medida e como a encurtar em cada motor, o que os registos provam e não provam (agentes falsificados, verificação por IP, a cache da CDN) e um protocolo de experiência canário. Cada afirmação leva a marca documentado, medido, inferido ou desconhecido.
- **Correções noutros ficheiros:** `frameworks.md` §2 (a inclusão nas respostas com pesquisa é decidida pelos robôs de indexação, `OAI-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`, e o `Googlebot` também para a Brave e, por ela, para o Claude; o `ChatGPT-User` serve ações pedidas pela pessoa; secção nova sobre a Brave) e §5 (o texto da resposta do ChatGPT vem do índice próprio da OpenAI e não do índice Bing; a frase "o Web IQ alimenta o Copilot e o ChatGPT" sai, por não ter fonte primária). `engine_playbooks.md`, PT e EN: `chatgpt` (o passo do Bing passa a ser permitir o `OAI-SearchBot` e servir HTML legível; o Bing Webmaster Tools fica para o Copilot e a descoberta), `claude` (índice da Brave, e não bloquear o `Googlebot`), `perplexity` (índice próprio em vez de "web viva") e `grok` (origem por documentar). `models.md`: OpenAI, Anthropic, Microsoft, Perplexity e xAI. `SKILL.md`: a referência nova na lista de ficheiros e uma nota no passo de robots do §7.
- **O que não muda:** nenhum cabeçalho, chave ou tabela que o Tracker ou o Deck Builder leem. O conselho de permitir os agentes de utilizador continua; o que muda é a razão dada e a ordem do que se verifica primeiro.

---

## 2026-11-08: A pesquisa na web tem preço, e o custo de uma chamada passa a incluí-lo

- **Trigger:** o founder recusou o custo médio de uma resposta do ChatGPT com pesquisa (0,0023 dólares) e do Gemini (0,0083): "não é verdade". O `cost_usd` do Tracker era só fichas vezes preço, e a pesquisa paga-se à parte em todos os fornecedores que o Tracker chama com pesquisa.
- **O que muda:** `references/models.md` ganha `## Search prices`: 10 dólares por mil pesquisas no OpenAI e na Anthropic, 14 por mil consultas nos Gemini 3 e seguintes (com 5000 grátis por mês, partilhadas), 5 por mil no Grok e 2,50 por mil na Meta, cada linha com a página do fornecedor e a data em que foi lida. Diz também o que conta como pesquisa em cada um. `## Token prices` ganha duas ressalvas: o `gemini-3.5-flash` é reencaminhado para o `gemini-3.6-flash` (preço da fatura por confirmar) e as fichas de raciocínio do Gemini faturam-se como saída e não entram no `tokens_out` gravado. `INTERFACES.md` contrato 10 e o validador acompanham.
- **A quota grátis do Gemini conta:** 5000 consultas por mês, partilhadas por todos os Gemini 3+ (colunas `free per month` e `free pool`), descontam-se no mês civil. O volume pela API foi 2.319 consultas em setembro e 1.076 em outubro: o preço de lista fazia o Gemini parecer várias vezes mais caro do que a fatura. O tecto de 1500 pedidos por dia é limite de ritmo e fica fora da conta.
- **O que não muda:** o custo declarado pelo fornecedor (Perplexity) continua a ganhar às tabelas.

---

## 2026-11-06: O produto trata o cliente por "você", como o site

- **Trigger:** o relatório do Pingo Doce saiu com "tu" vindo dos porquês e dos playbooks, e o founder decidiu "produto todo em você" (6 Nov 2026).
- **O que muda:** `references/escrita.md` deixa de dizer que o Periscopy trata por "tu": o site e o produto tratam por "você", e um imperativo dirigido ao cliente vai na forma de "você" ("Publique", "Mantenha"). Os itens do "Faz:" em `references/engine_playbooks.md` (PT) passam ao imperativo de "você"; o marcador "Faz:" fica, porque é o que o Tracker procura. Os exemplos que o cliente lê em `SKILL.md`, `metrics.md`, `gap_action_mapping.md` e `source_intelligence.md` acompanham. O agente diário e a auditoria semanal escrevem os playbooks já nesta forma.
- **O que não muda:** as instruções ao próprio modelo (texto dirigido ao agente, não ao cliente), as citações históricas do ecrã e os identificadores (`sem_ti`).

---

## 2026-11-06: Um defeito do modelo de página é uma ação, não mil recomendações

- **Trigger:** a primeira análise das páginas do Pingo Doce escreveu 3000 recomendações quase iguais para um defeito do modelo das fichas de produto; o founder concordou que devia ser uma ação.
- **O que muda:** `references/gap_action_mapping.md` ganha o §1c. O conselho de um defeito repetido escreve-se uma vez como ação no plano; cada página do grupo leva uma frase a apontar para ela; por extenso só o que é da página e não do modelo. A spec da Routine (`page_recommendations`) diz o mesmo.

---

## 2026-11-05: Onde a marca tem perfil, e que diretórios contam pelos concorrentes

- **Trigger:** o desenho v2 do ecrã Entidade, aprovado pelo founder a 5 Nov: o que o produto lê, o que encontra por pesquisa, e o que o cliente confirma.
- **O que muda:** `references/gap_action_mapping.md` ganha § "Onde a marca tem perfil (o ecrã Entidade)" (contrato 20). As redes contam sempre; os diretórios de setor (Doctoralia, Clutch, Portal da Queixa, Trustpilot) contam quando um concorrente lá está, e o ecrã diz "N de M concorrentes têm". "Não encontrámos" nunca é "falta", e o que o cliente confirmou ou negou manda.
- **Porquê pelos concorrentes:** o setor de cada marca não está escrito em lado nenhum de forma fiável; os concorrentes estão, e dizem que diretórios importam naquele mercado sem o código ter de adivinhar.

---

## 2026-11-05: As perguntas escolhem-se pela procura, e o racional diz porquê

- **Trigger:** o founder, sobre as perguntas do Pingo Doce: *"quero que nossas perguntas tenham racional"*, *"por isso escolhemos essas"*, e *"se não é automático"* não serve.
- **O que muda:** a voz do cliente traz `procura` (volume mensal e tendência recente de cada termo). `references/prompts.md` §8.9 ganha os pontos 6 a 8 (uma pergunta local por cidade, com a cidade no texto; "perto de mim" não entra, porque o motor responde pela localização da máquina de recolha; os temas escolhem-se pela procura, com a tendência como recente e não homóloga), §8.4 obriga o racional a dizer a procura nos motores de busca sem nomear fornecedores, e §8.3 apoia o interesse no volume quando ele existe.
- **Medido antes:** no Pingo Doce as frases compridas do autocompletar tinham dezenas ou centenas de pesquisas por mês e os assuntos curtos dezenas de milhares.

---

## 2026-10-26: O caminho de cada pergunta (Perguntas x fontes)

- **Trigger:** o founder pediu o ecrã Perguntas x fontes em todos os planos, a partir do desenho aprovado no Claude Design (lista das perguntas com as fontes que os motores citam e um caminho por pergunta).
- **O que muda:** `references/gap_action_mapping.md` ganha a secção `## O caminho de cada pergunta (Perguntas x fontes)`: sete caminhos por ordem (de memória, está dentro, reescrever página, entidade, comunidade, PR e listas, falta página) e o limiar `limiar_dentro: 50%`, lido pelo Tracker (contrato 19 do INTERFACES.md).
- **Regras escritas com ele:** uma página de concorrente ou de outra marca nunca é alvo; "a marca está lá?" é Sim só com prova, e sem ler a página é Por ler, nunca Não.

---

## 2026-10-06: Sentimento positivo exige uma frase favorável citável, e já não uma recomendação

**Trigger.** Decisão do founder a 6 Out 2026 ("b"), depois da comparação em sombra entre a Routine e o Jev (TypeSafe) nas semanas de 28 Set e 5 Out: a maior divergência no sentimento eram respostas que descrevem a marca com uma frase favorável sem a recomendar (117 na semana de 28 Set, 55 só no Continente na de 5 Out). A Routine marcava-as `neutral`, o Jev `positive`, e a skill não tinha regra para o positivo.

**O que muda.** `positive` passa a exigir uma frase citável que avalie a marca favoravelmente, o espelho exato da regra do `negative`. Uma descrição sem juízo continua `neutral`. A série de sentimento sobe a partir da semana de 12 Out 2026 por causa da régua, não da marca.

**Secções alteradas.** `references/metrics.md` §7 (nova regra 3; a antiga regra 3 passa a 4).

---

## 2026-10-04: Taxonomia de prompts: o país conta como geografia, e "qual a melhor / quem recomendam" é descoberta

**Trigger.** Decisão do founder a 4 Out 2026, depois de um teste de classificação das 134 perguntas da destaque.ai com um classificador externo (Jev, TypeSafe). As divergências vinham sobretudo de etiquetas atuais inconsistentes entre si, e duas delas de regras que a skill não escrevia: uma pergunta que nomeia só "Portugal" é ou não `local_recommendation`, e em que etapa do funil cai "qual é a melhor X?".

**O que muda.**

- **O país conta como geografia** (`references/prompts.md` §2.3). "Qual a melhor agência de GEO em Portugal?" é `local_recommendation`, tal como "…em Lisboa". O que decide é a pergunta pedir fornecedores ou opções num sítio nomeado (país, região, cidade, ou o gentílico). Nomear Portugal sem pedir fornecedor ("Como funciona o GEO em Portugal?") não é recomendação e classifica-se pelo que pede.
- **"Qual é a melhor X?" e "Quem recomendam para X?" são topo (`awareness`)** (`references/prompts.md` §8.2). É a pessoa a descobrir quem existe. Passa a meio quando já compara nomes, e a fundo quando traz o pedido concreto de compra (prazo, quantidade, orçamento, "preciso de").

**Aplicado no mesmo dia.** Cinco perguntas da destaque.ai estavam como `price_comparison` sem falarem de preço: duas passaram a `local_recommendation` (pedem fornecedor português) e três a `generic_category` (nomeiam Portugal ou o mercado sem pedir fornecedor). As restantes etiquetas que contradizem as duas regras não foram mexidas: mudar a fase ou a categoria de uma pergunta muda a jornada e os tópicos de semanas já fechadas, e essa reetiquetagem fica por decisão.

**Secções alteradas.** `references/prompts.md` §2.3 e §8.2.

---

## 2026-09-14: Cloudflare default-block de crawlers de IA em páginas com anúncios: novo passo no audit de robots.txt

**Trigger.** Gatilho 5 de `SKILL.md` § Methodology evolution ("mudança de postura de compliance de uma família de crawlers"). Watch aberto desde 12 Set 2026 (`references/frameworks.md` §2), confirmado hoje por corroboração cruzada de 9+ fontes independentes (incl. TechCrunch e Engadget, que cobriram o anúncio original da Cloudflare em Jul 2026): leitura directa a `blog.cloudflare.com` continua bloqueada (`EGRESS_BLOCKED`), mas o volume e a qualidade das fontes secundárias, sem nenhuma a contradizer, satisfazem o limiar já usado noutras entradas deste changelog para confirmar sem fetch directo.

**O que muda, e desde quando.** A partir de 15 Set 2026, a Cloudflare passa a bloquear por omissão os crawlers de categoria Training e Agent em qualquer página com anúncios, para domínios novos, clientes novos e todos os clientes existentes no tier Free (Search fica permitido por omissão); um crawler multi-função (Googlebot, Bingbot, Applebot) fica bloqueado também se o Training for bloqueado. É um bloqueio técnico na camada de CDN, à frente do `robots.txt` do próprio site: um `robots.txt` permissivo deixa de bastar como garantia de acesso para um cliente atrás da Cloudflare.

**Secções alteradas.** `references/frameworks.md` §2 (secção reescrita de "watch, corroborado" para "confirmado por corroboração cruzada", com o passo de audit novo descrito em prosa). **`SKILL.md` ainda por actualizar**: o passo §7 do audit workflow ("verificar Security → Bots → AI Crawl Control quando o CDN do cliente é Cloudflare") e a anotação do gatilho 5 em § Methodology evolution ficam pendentes de uma sessão com mandato para editar `SKILL.md` directamente: um commit `daily:` que toque `SKILL.md` trava o `routine-automerge` inteiro (caminho fora da lista permitida em `.github/workflows/routine-automerge.yml`), e bloquear o resto desta corrida por essa única alteração custava mais do que vale. Até lá, `references/frameworks.md` §2 é a fonte viva desta regra.

---

## 2026-09-10: Limiares de alerta calculados em código, referência do top-10 em AI Overviews atualizada, entradas em falta desde 24 Ago

**Trigger.** Revisão pente fino de 9 Set e análise crítica de 10 Set 2026 (itens C44, 51, 52): o changelog parou a 24 Ago enquanto o método mudou quatro vezes.

**O que mudou, com a data em que mudou.**

- **31 Ago 2026: Share of Recommendation** (`references/metrics.md` §3b). Aparecer não é ser escolhido: o SoR divide as escolhas da categoria com a mesma convenção do SoV (1/n por resposta, depois média), e o critério de escolha (lugar numa ordem, veredicto por critério com um nome só, ou a frase de fecho) vem do estudo "Um mapa das empresas de Portugal". `null` antes dessa data, nunca zero.
- **3 Set 2026: Visibility Score** (`references/metrics.md` § Visibility Score, contrato 8). Os três pesos passam a viver numa tabela parseável; o SoV entra relativo ao líder e não absoluto.
- **7 Set 2026: `source_intelligence.md` redefinido** como evidência empírica das auditorias, lida pela reconciliação semanal dos playbooks.
- **9 Set 2026: o modelo que o Tracker chama vive na skill** (`references/models.md` § Tracker buyer defaults, contrato 9); a variável de ambiente que o decidia deixou de existir; o Mistral volta ao large.
- **10 Set 2026: os limiares de alerta são um contrato de parse** (`references/alert_thresholds.md` §12, contrato 13). O §2 e o §6 são lidos pelo Tracker no fecho de cada semana e calculados em código; a Routine fica com eventos, tendências e território. Mudar um número na tabela muda o que dispara para todos os clientes, sem deploy.
- **10 Set 2026: `aio_top10_share` passa de 54% (BrightEdge 2025) para 38% (Ahrefs, Mar 2026, 863 mil SERPs)** na tabela `## Deck Builder core stats` de `benchmarks.md`. O §36 já dizia que os dois estudos medem coisas diferentes; o deck público mostrava o mais antigo e mais pequeno. O Slide 05 do deck muda no fetch seguinte.
- **10 Set 2026: `benchmarks.md` §45** (Search Engine Land / Peec AI, 83% dos produtos do carrossel do ChatGPT vêm do top-40 do Google Shopping): o número era citado no site e em `prompts.md` §2.6 sem linha aqui.

**Secções alteradas.** `references/alert_thresholds.md` (§8, §11, §12), `references/benchmarks.md` (§45, core stats), `references/metrics.md` (§3b, Visibility Score), `references/models.md` (buyer defaults; cabeçalho e histórico de refresh arrumados a 10 Set), `SKILL.md` (§ Methodology evolution: "12-category scorecard", era "7-category" desde a v1.0), `INTERFACES.md` (contratos 8, 9, 13).

---

## 2026-08-24: Engine playbook `grok`: peso ao X corrigido por evidência interna de duas semanas

**Trigger.** Reconciliação semanal do self-audit (ponto 6b) sobre `source_intelligence.md`: duas auditorias consecutivas do Visibility Tracker (2026-08-10 e 2026-08-17, nicho de consultoria de visibilidade em IA/SEO em Portugal) mediram zero citações de x.com/twitter.com nas respostas de pesquisa do Grok, em ambas as semanas: satisfaz a regra das duas auditorias para corrigir um bloco sem depender de fonte primária do vendor. **Change.** Bloco `grok` (PT e EN) em `references/engine_playbooks.md`: "Como decide"/"How it decides" passa a atribuir o peso a X à documentação do fornecedor (não a facto observado) e regista a contradição medida, com datas e fonte; item novo em "Faz"/"Do" recomenda não contar com o X como canal de citação garantido nesta categoria. A alavanca de manter presença no X não foi removida: mantém-se como sinal de marca geral, não como aposta de citação direta neste nicho. Sem alteração a `llama`, `copilot_bing` nem aos restantes blocos.

---

## 2026-08-08: Engine playbooks: formato accionável + sincronização com o news-feed

**Trigger.** Founder feedback no cartão "Como evoluir" do Tracker (a prosa corrida não dizia o que fazer) + directiva de garantir que a skill sabe o estado atual de cada motor. **Change (formato).** Cada bloco de motor (PT e EN) passa a "Como decide:" (mecanismo) + "Faz:" (ações imperativas numeradas, uma por linha, sem hard-wrap para renderizar limpo com `pre-line`). Travessões removidos dos blocos renderizados (regra client-facing). **Change (substância)**: cruzamento sistemático com o news-feed (precedência do mais fresco):

- `google_aio`: stat superada substituída: top-10 orgânico explica 38% das citações (Ahrefs, Mar 2026; era 76% Jul 2025), no lugar dos ~54% BrightEdge; + Google-Extended no robots.txt (SIGIR 2026), citações de discussões na resposta (Google, Mai 2026), aviso listicles/spam policy (Lily Ray + Google, Jun 2026).
- `chatgpt`: pesquisa corre sobre o índice Bing e lê top 2-3 resultados por sub-pergunta (SEL Jun 2026; Peec AI Jul 2026); 28,3% das páginas mais citadas sem visibilidade orgânica (Ahrefs Q1 2026); modo de raciocínio desloca citações para fontes institucionais (Semrush Jul 2026); páginas-pilar EN atualizadas (SEL Ago 2026).
- `perplexity`: YouTube lidera citações (32,4%, Ahrefs Jun 2026) ao lado do peso Reddit; ghost citations 52% (Writesonic Jul 2026); research primária/trade press (5W Jun 2026).
- `gemini`: YouTube 20,9% das citações AIO (Ahrefs); favorecimento de conteúdo Google (SIGIR 2026); menções não aparecem em GSC/GA4 (SEL Ago 2026).
- `google_ai_mode`: specs de passagem (resposta na 1ª frase em 80%, mediana ~117 palavras, Pillarbase Jul 2026); anúncios dentro da resposta (SE Ranking Jun 2026).
- `mistral`: corrigida a implicação de via de pesquisa medível: API sem pesquisa first-party (search_modes.md), medição só memória.
- `claude`: perfil jornalismo de referência (5W Jun 2026). `copilot`: Citation Share/Compare no AI Performance (Bing Jun 2026). `deepseek`: caveat página EN desatualizada.
- Preâmbulo: llms.txt retirado da lista de alavancas (SE Ranking ~300k domínios + Limy.AI 500M visitas de bots, Ago 2026: sem efeito, crawlers lêem o HTML diretamente).

Sem alterações: `grok`, `llama`, `copilot_bing` (o bloco de suspensão DataForSEO 5 Ago 2026 é o facto mais fresco).

---

## 2026-08-03: Superfícies de consumo passam a always-on na tabela de modos

A tabela `## Per-engine augmentation feature` de `references/search_modes.md` sobrepõe-se ao fallback do código no consumidor (`{...fallback, ...tabela}`), por isso uma linha errada não dá erro: duplica chamadas ao fornecedor e rotula metade das linhas como "memória de treino" numa superfície que pesquisa sempre.

Era o caso do `copilot`, marcado `(varies)`: corria dois modos e emitia o MESMO pedido duas vezes. Numa auditoria de 35 perguntas, 29 dos 35 pares voltaram byte a byte idênticos e 34 dos 35 concordaram na citação (CUF, Ago 2026). Metade da quota SerpApi ia nisto. A linha também descrevia o mecanismo errado, o caminho Azure OpenAI com `data_sources`, que não é o que o Tracker mede.

- `copilot` passa a `n/a (always on)` com o mecanismo real (superfície standalone lida via SerpApi).
- `google_aio`, `google_ai_mode` e `copilot_bing` passam a constar da tabela, também always-on. Estavam ausentes e funcionavam só por cair no fallback do código.
- Nota explícita: superfícies de consumo não têm modo memória.

Contrato 5 adicionado ao `scripts/validate-skill-tables.mjs`: exige que as cinco always-on estejam na tabela e marcadas como tal. Sem isto o modo de falha é silencioso e a fatura só aparece no fim do mês.

## 2026-08-03: Filtragem de concorrentes: classificação por tipo antes do teste

O teste das quatro perguntas continua correto mas era lento de aplicar e o cérebro re-derivava-o todas as semanas, com drift. Adicionadas três secções a `references/competitor_filtering.md`:

- **§2b Tipos que nunca são peers**, seja qual for o sector: fundações e institutos de investigação, redes só de diagnóstico ou laboratório, seguradoras, prestadores públicos, diretórios e agregadores, media, e ferramentas de co-compra. Classificar por tipo primeiro, correr as quatro perguntas só no que sobra. Cada linha traz o erro real que teria evitado, incluindo a Fundação Champalimaud classificada como concorrente direto de uma rede hospitalar, onde um 4,8 de um centro de investigação fazia um 3,75 parecer derrota.
- **§2c Onde o conjunto de peers se usa e onde não**: peers-only em Share of Voice, pódio, confronto direto e reputação local; todos os buckets nas listagens e dossiers, com etiqueta. Errar aqui não dá erro, dá um número silenciosamente falso.
- **§2d As decisões ficam**: um bucket com `status = 'confirmed'` é decisão do operador e o cérebro não a re-deriva. Evidência nova que a contrarie regista-se nas notas da corrida, não se troca em silêncio.

Contrapartida no Tracker: `src/lib/competitors/scope.ts` passa a ser o sítio único que define o âmbito de cada superfície, depois de a regra estar aplicada em cinco ficheiros e ausente noutros vinte.

## 2026-08-03: Engine playbooks: auto-alimentação ligada nos três loops

O `references/engine_playbooks.md` afirmava evoluir por três loops, mas só o daily-agent tinha gatilho escrito. Ligados os outros dois: o self-audit semanal atualiza um bloco `### <engine>` quando o prompt-test multi-engine contradiz uma alavanca listada (regra de confirmação: duas auditorias seguidas ou fonte primária do vendor, para uma semana atípica não derrubar conhecimento válido); a synthesis-weekly passa a ter os playbooks como destino para alavancas validadas em engagements reais (N≥3, anonimizadas). O parágrafo de manutenção do ficheiro passa a nomear a routine e o ponto exato de cada loop.

Contrato 6 adicionado ao `scripts/validate-skill-tables.mjs` (verifica o header do bloco, as 11 keys de motor e blocos sem texto). Motivo: o Tracker consome este ficheiro sem fallback hardcoded, logo um header fora do formato faz a secção "Como aparecer aqui" desaparecer de todos os cartões em silêncio: e agora há três routines autónomas a escrever no ficheiro.

## 2026-08-02: Share of Voice unificado (peers-only)

O rótulo "Share of Voice" cobria três fórmulas (todas as marcas no summary; só peers no deck; presença simples no dossier). Unificado na convenção peers-only fraccionária: ver §3 de `references/metrics.md`. O dossier de concorrente passa a rotular a sua métrica como "Presença". Efeito esperado: SoV do cartão principal sobe (denominador menor) no primeiro recompute após a mudança.

## 2026-05-29: SINAL v1.7: Taxonomia das 8 dimensões reconciliada (§116-130 oficial) + método exposto ao deck

**Trigger.** Ligação dos Slides 05/06/07 do deck à skill (método deixa de ser hardcoded) expôs um drift interno: duas listas de 8 dimensões coexistiam: a detalhada e citada em `SKILL.md` § Scope (§116-130) vs a taxonomia usada no resumo, no `destaque-ai-deck-builder/CLAUDE.md` e em `gap_action_mapping.md`.

**Decisão do founder.** A lista **oficial** é a detalhada §116-130:
1. Technical foundation · 2. Content & topical authority · 3. Entity & brand foundation · 4. Authority & digital PR · 5. **Social & community signals** · 6. **Authority signals on site (E-E-A-T)** · 7. Measurement & feedback · 8. Strategic positioning.

A taxonomia alternativa (5 = UX & engagement, 8 = Operational excellence) fica deprecada como partição top-level.

**Changes.**
- `SKILL.md` § Deck Builder method: secção parseável (glossário SEO/GEO/AEO, 8 dimensões §116-130, tabela SEO vs GEO) consumida pelo deck via fetch.
- `destaque-ai-deck-builder/CLAUDE.md` § Scope obrigatório alinhado à §116-130.
- `references/prompts.md` §3: tabela de distribuição passa a ser parseada pelo deck (não muda conteúdo).

**`gap_action_mapping.md` reconciliado** (decisão do founder "reconcilia e realoca"). DIMENSÃO 5 passou de "UX & engagement" para **Social & community signals**; nova DIMENSÃO 6 **Authority signals on site (E-E-A-T)**; Measurement → 7, Strategic positioning → 8. A cadência editorial (antiga DIMENSÃO 8 Operational excellence) foi movida para a DIMENSÃO 2 (Content, "editorial calendar discipline"); o pattern de UX/engagement passou a transversal (não-citação, ROI). Os patterns de Social e E-E-A-T foram redigidos a partir da prosa §116-130.

**SINAL v1.7.** A taxonomia oficial (§116-130) não mudou: o que mudou foi o alinhamento dos ficheiros derivados a ela. Mas o `gap_action_mapping.md` foi reestruturado e ganhou patterns novos (Social, E-E-A-T): mudança a padrões existentes, logo version bump conforme a regra de manutenção do próprio ficheiro.

---

## 2026-05-26: Deck Builder API mappings: 2 model ID corrections (PR #4 reconciled)

**Trigger.** Triagem de PRs abertos. PR #4 (base 0d3bdac, antiga) sinalizou 3 fragilidades de model IDs; 2 ainda válidas vs estado atual de main, 1 obsoleta.

**Source.** Vendor docs (Anthropic, xAI) + reconciliação contra `models.md` atual.

**Changes (aplicadas fresh a main, não via merge do PR #4 para evitar regressão):**
- `claude` cost_optimized: `claude-haiku-4-5-20251001` → **`claude-haiku-4-5`** (alias durável, remove fragilidade date-stamp).
- `grok` production: `grok-4` → **`grok-4.3`** (grok-4 deprecated, retira 15 Ago 2026; grok-4.3 é o flagship cost-efficient atual).

**NÃO aplicada (obsoleta):**
- PR #4 propunha `deepseek` production `deepseek-v4` → `deepseek-v4-pro`. Rejeitada: main já moveu deliberadamente deepseek para `deepseek-v4-flash` (commit #13: "pro é demasiado lento"). A decisão flash de main prevalece.

**PR #4 fechado** (não merged: base antiga regrediria deepseek + daily-prompt.md). Net-new válido aplicado aqui.

**Sem version bump SINAL.** Correção de content em references/, não evolução de método. Versão permanece v1.6.

---

## 2026-05-25: SINAL v1.6: `gap_action_mapping.md` adicionado

**Trigger.** Deck Builder PR #5 do roadmap (Step 12 deck-by-AI) precisa de mapping concreto entre findings de audit/scan e ações fundamentadas. Founder direction explícita: deck deve cobrir 8 dimensões SINAL, não apenas technical.

**Source.** Internal product direction; SKILL.md § Methodology: SINAL § Scope (holistic).

**Changes:**
- New file `references/gap_action_mapping.md` - patterns por dimensão (8 dimensões SINAL × 1-3 patterns iniciais cada) mapeando observable signals para ação concreta com effort + impacto típico + fonte primária.
- Cobertura inicial:
  - Dim 1 (Technical): 3 patterns (Gemini 0%, llms.txt, performance)
  - Dim 2 (Content): 2 patterns (original stats, comparative)
  - Dim 3 (Entity): 4 patterns (Wikidata QID, Wikipedia, sameAs, LinkedIn/GitHub)
  - Dim 4 (Authority): 3 patterns (Tier-1 PT, podcasts, listicles)
  - Dim 5 (UX): 1 pattern (bounce)
  - Dim 6 (Measurement): 2 patterns (GA4 AI channel, BWT)
  - Dim 7 (Positioning): 2 patterns (BOFU coverage, comparison dominance)
  - Dim 8 (Operational): 1 pattern (cadence)
  - Cross-dimensional: 3 patterns

**Effect.** Step 12 do Deck Builder pode (futuro PR) consumir este ficheiro e gerar action plan fundamentado por horizonte. Each pattern inclui fonte primária quando há evidência pública (Aggarwal et al., Ahrefs, Profound, Otterly, etc.); declara honestamente quando não há.

**Maintenance.** Loop 2 (self-audit semanal) e Loop 3 (synthesis-weekly de `destaque-ai-ops/learnings/` - futuro) alimentam novos patterns à medida que destaque.ai acumula client engagements reais.

---

## 2026-05-23: SINAL v1.4: Prompt intelligence layer added

**Trigger.** Founder direction: skill deve evoluir também nos prompts: saber quais prompts oficiais o segmento usa, não só fixar uma query intuição-based no audit.

**Source.** Internal product direction.

**Changes:**
- New file `references/prompts.md` - prompt intelligence canonical landscape para o segmento destaque.ai (B2B SaaS PT). 7 tiers de prompts (Discovery, Comparison, Evaluation, Problem-stated, Pricing, Technical, Vertical SaaS PT). 30+ prompts seed com tier classification.
- `daily-agent/daily-prompt.md`:
  - Nova bullet de monitoring para prompt patterns research (Profound, Peec, Otterly publications; AnswerThePublic; Reddit r/SEO threads; sales call patterns)
  - Matriz de absorção expandida com row para "Novo prompt oficial do segmento ou shift em existente → prompts.md Tier apropriado"
- `routines/destaque-ai-self-audit-weekly.md` atualizado para usar prompts.md como test suite em vez de query hard-coded. Rotação Tier 2/3/5/6 (10 prompts/semana) + Tier 1/4/7 (mandatory cada semana).
- `SKILL.md` file index atualizado com prompts.md.
- `README.md` file tree atualizado.

**Effect.** O self-audit semanal passa a medir share-of-voice real do destaque.ai contra um conjunto representativo de prompts (não só uma intuição-based). Permite tracking longitudinal de SoV per prompt tier. Informa content strategy: cada prompt em prompts.md vira candidato a "resposta que destaque.ai deve owned".

---

## 2026-05-23: SINAL v1.3: Gaps fechados + acronym formalisation

**Trigger.** Founder direction: ensure methodology is best-in-class and most recent; name the model.

**Source.** Internal product direction; gap analysis vs Profound / BrightEdge / Kalicube / Ahrefs / 3HASH / Schema App methodologies.

**Changes:**

*Naming.* Methodology formally named **SINAL**: *Sistema Integrado destaque.ai de Notabilidade em AI search e LLMs*. PT-PT acronym, semantic fit with "signal" (SEO/search vocabulary), sober and memorable. All references in `SKILL.md`, `README.md`, `destaque-ai-self/audit-baseline.md` updated.

*Gaps closed (audit-workflow additions as sub-bullets in existing sections):*
- §7 GEO técnica: added **multimodal grounding** (image/video schema, transcript discipline, multimodal prompt test). Relevant since Gemini 3.5 and GPT-5 ship image-citing behavior.
- §9 Entity and brand foundation: added **local presence** sub-section (Google Business Profile, Bing Places, Apple Maps, Páginas Amarelas / pai.pt for PT, OpenStreetMap, address-consistency hygiene). Critical for clients with on-site presence in Portugal.
- §13 Measurement: added **conversion attribution beyond rankings** (GA4 funnel from AI-channel to signup/demo/paid, cohort analysis vs organic; reference NetElixir holiday 2025 ~1.2× conversion rate caveat).
- §14 Strategic positioning: added **crisis-response protocol** for negative or hallucinated brand mentions in LLM outputs (document, classify as grounded vs hallucinated, escalation path, vendor feedback channels, canonical-statement publication on owned domain). Reference: Lidsky & Daves SSRN paper + *LTL LED v. Google* precedent.

*Tagline.* "Notabilidade em AI search. Método SINAL: destaque.ai."

---

## 2026-05-23: SINAL v1.2: Methodology evolution protocol formalised

**Trigger.** Founder direction: methodology itself must evolve with the field.

**Changes:**
- `SKILL.md` § Methodology evolution added with 7 triggers (academic evidence, vendor mechanic change, new model family, new measurable signal, new crawler family, metric obsolescence, scorecard rebalance).
- `methodology-changelog.md` created (this file) as audit trail.
- `daily-agent/daily-prompt.md` absorption matrix expanded with row for methodology-changing findings.

---

## 2026-05-23: SINAL v1.1: Holistic scope made explicit

**Trigger.** Founder feedback: methodology is not just technical; it is **everything that contributes to ranking #1 or being cited in AI search**.

**Changes:**
- New section `SKILL.md` § Scope of the methodology defining 8 dimensions: (1) Technical foundation; (2) Content strategy and topical authority; (3) Entity and brand foundation; (4) Authority and digital PR; (5) Social and community signals; (6) Authority on-site (E-E-A-T); (7) Measurement and feedback loop; (8) Strategic positioning and competitive intel.
- Scorecard expanded from 7 to 12 categories.
- Audit workflow expanded from 9 to 16 sections.

---

## 2026-05-23: SINAL v1.0: Codified

**Trigger.** Initial codification of the destaque.ai methodology as a synthesis of world-class sources (academic / industry primary / vendor primary docs / practical audit traditions) applied to B2B SaaS in Portugal with PT-PT contextual relevance.

**Source.** Initial repo construction, calibrated against:
- Aggarwal et al. KDD 2024 (arXiv 2311.09735)
- BrightEdge / Ahrefs / Profound / Semrush published research May 2024 – May 2026
- 3HASH technical audit format (in-house exemplar: congruent.pt audit 22 May 2026)
- Kalicube entity audit framework
- Google Search Quality Rater Guidelines Sept 2025 revision

**Sections defined:** `SKILL.md` § Methodology, § Audit workflow (8 sections), § Editorial voice, § Anti-patterns.

---

## Reserved for future entries

Methodology changes go above this line. Examples that would warrant a new entry:

- Schema scoring rebalanced after Ahrefs null-result extended studies.
- AIO query fan-out audit logic added (vs single-query rank check).
- New audit category if entity coverage becomes top-weighted predictor.
- Multimodal grounding (image citation) audit step.
- Bing Webmaster Tools AI Performance added as required measurement tool.
- New crawler family in robots.txt audit matrix.
- `llms.txt` weight increase if confirmed inference-path consumption appears.
