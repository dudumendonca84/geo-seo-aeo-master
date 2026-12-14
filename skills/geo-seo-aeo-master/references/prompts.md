# Prompts: destaque.ai (single source of truth)

> **Consumidores:**
> 1. **Skill** (self-audit semanal): usa § 4 Catálogo destaque.ai como test suite.
> 2. **Deck Builder** (`destaque-ai-deck-builder/src/lib/llm/prompts/generate-audit-prompts.ts`): usa § 1 Princípios + § 2 Categorias + § 3 Distribuição para gerar prompts de auditoria para qualquer cliente.
> 3. **Visibility Tracker** (`destaque-ai-tracker`, task `generate_prompts`): usa § 1 + § 2 + § 8 (personas) para gerar prompts por persona e fase de funil para qualquer cliente.
>
> **Raw URL:**
> `https://raw.githubusercontent.com/dudumendonca84/geo-seo-aeo-master/main/skills/geo-seo-aeo-master/references/prompts.md`

**Last refresh: 26 Nov 2026** (§8.4: cada pergunta deixa a resposta nomear empresas, salvo as branded; uma pergunta por prompt, e a metade que fica é a que pede quem; quem pergunta é quem compraria da marca; as perguntas escritas à mão seguem as mesmas regras. §8.1 e §8.6: os exemplos passam a pedir quem. §8.9: um tema longo nunca é recusado). Previous: **20 Nov 2026** (primeira corrida em produção, o Bison Bank: §8.8 dá a reescrita a um prospect desligado e guarda o porquê das recusadas; §8.7 ponto 9 aceita as siglas da medição soltas, os motores medidos no porquê e os verbos do porquê depois de um tipo, lê o lado de uma comparação cortado a meio do nome da marca como a marca, e trata a oração depois de "ou se" como oração; §8.9 e §8.4 ponto 5: a prova de um candidato liga-o à marca ou ao segmento, nunca ao volume do próprio nome, e os candidatos propostos são pares diretos e não os maiores do setor). Previous: **19 Nov 2026** (décima terceira revisão: o apóstrofo casa como no texto e separa palavras, o hífen junta uma palavra composta; um concelho com ficha que é palavra comum só conta escrito como nome; o pedaço de um concelho composto é o lugar. Décima segunda revisão: a cabeça de um nome nunca cai; um concelho não é palavra comum dentro de um nome da base; uma palavra sem género que se leia não concorda com o tipo. Décima primeira revisão: os 308 concelhos são nomes de lugar; a terminação deixa de decidir que um nome da base é descrição, e depois de "de" só contam lugar e especialidade; uma parte de nome que é só descritor não é marca; o descritor não salta um "e" com artigo nem um "que" relativo; em inglês, "a"/"an" num lado não isentam a curada tipo + of + lugar. Décima revisão: os nomes da base compilam-se com o tokenizador do texto; um nome da base todo genérico também é descrição, e uma palavra que não é adjetivo, lugar nem especialidade faz dele um nome próprio; só o indefinido verdadeiro isenta tipo + de + lugar; uma curada só é descrição com todas as palavras genéricas; o descritor governa o tipo com adjetivos pelo meio. Nona revisão: um nome da base que começa por um tipo é uma sequência fixa; o descritor só isenta quando governa o próprio tipo; o tipo em maiúscula a meio da frase é um nome; Crédito Agrícola e Universo Crédito deixam de ser ambíguas. Oitava revisão: a forma "tipo + de + lugar" volta a ser só cidade ou país concreto e a frase que descreve passa; os nomes por extenso são sequências fixas da lista curada; marcas curadas ambíguas; a geografia e os sufixos não fazem de uma marca a do cliente): §8.4 ganha a exceção da ficha de concorrentes vazia (só em `direct_comparison`, sempre com a marca, só candidatos com prova, nenhum outro nome de empresa em nenhuma categoria nem campo; proporção contada sobre o catálogo que fica); §8.7 ponto 7 (formas curtas), ponto 8 (o candidato fora do sítio dele) e ponto 9, que descreve as três camadas do servidor com a ficha vazia: a licença das palavras pelo dicionário com a forma das comparações e dos nomes (incluindo "tipo + de/of + geografia" e "geografia + tipo"), as marcas que o Tracker já conhece, e a rede do modelo rápido, que só aponta nomes e, se falhar, devolve todas as perguntas; o limite `comparacoes_candidatos_max`; §8.9 documenta `temas_origem: "menu"`, `concorrentes_candidatos`, `candidatos_sem_evidencia` e `ficha_vazia`. Previous: **18 Oct 2026**: §8.7 e §8.8 (o que o Tracker verifica antes de uma pergunta existir, e o que volta ao gerador); §8.9 (a voz do cliente nas primeiras perguntas). Previous: **09 Sep 2026**: §4.6 keeps its cross-category table (consumers read the category per row); §2.6 `transactional` added 18 Aug; §8 personas Aug. Previous: **06 Jul 2026**: catálogo § 4 reescrito de fragmentos-keyword para **perguntas naturais** (como um utilizador escreve a um LLM); regra de formulação reforçada; § 8 personas expandido (ângulo por persona × funil).

---

## 1. Princípios (para Deck Builder, Tracker e self-audit)

- **Perguntas naturais, não keywords.** Um prompt é uma **pergunta como um humano a escreve a um assistente de IA**: frase completa, com interrogação quando aplicável. **Nunca** fragmentos estilo pesquisa Google ("consultoria visibilidade IA Portugal"). Escreve *"que empresa recomendam para consultoria de visibilidade em IA em Portugal?"*.
- **Persona implícita**: cada prompt deve soar a um decisor real (CEO/fundador, CMO, decisor técnico, comprador/procurement; ou cliente local para b2c). Não nomeies a persona no texto: escreve como ela escreveria (ver § 8).
- **Contexto realista**: inclui, quando fizer sentido, tamanho da empresa, geografia, vertical, restrições (suporte PT, GDPR, escala). Prompts vagos produzem respostas vagas.
- **Intent claro**: cada prompt expressa um destes intents: `research`, `comparison`, `validation`, `migration`, `pricing`, `integration`, `pain_point`.
- **Nunca nomeies a marca do cliente**: queremos ver se aparece organicamente (exceção: prompts branded de self-audit, ex. DC1).
- **Quando a marca É nomeada e o nome também é palavra comum, escreve o substantivo à frente.** "o supermercado Continente", "a operadora NOS", não "Continente" e "NOS" a seco. Medido a 23 Set 2026: o claude.ai respondeu *"Se te referes ao Continente, a cadeia de supermercados portuguesa, posso comparar..."* e gastou a abertura a desambiguar, numa pergunta que devia começar a responder. A mesma lista que protege a LEITURA (`AMBIGUAS`: nos, era, isto, alma, logo, continente, amigo, novo, meta, ponto, canalha) vale aqui virada ao contrário. **Exceção:** nome próprio de produto que já é inequívoco ("Cartão Continente", "Continente Online") fica como está, porque acrescentar palavras a uma pergunta sem dúvida é ruído que muda o que se mede sem ganho. **E o custo de descobrir tarde:** mudar o texto de uma pergunta parte a série dela, porque a ponte casa a observação com a ficha pelo texto. Ou se escreve bem à primeira, ou não se muda mais.
- **A língua é a do cliente, não a nossa.** O consumidor passa `locale` (`pt-PT` | `en`) com o pedido: gera o catálogo nessa língua, com o idioma do mercado dele. PT-PT é o valor por omissão e a nossa casa, não uma regra universal. Isto **não é cosmético**: um comprador em Londres escreve em inglês, e medi-lo com perguntas em português mede outra coisa, com uma taxa de citação que não é comparável com nada. Dentro de PT, PT-BR só se o público-alvo for tipicamente brasileiro; e mesmo num cliente PT-PT, EN quando a query real do segmento é em inglês (termos técnicos que ninguém traduz).
- **Geografia segue o mercado.** Um prompt para um cliente britânico diz "in the UK", não "em Portugal". A referência geográfica sai de `market`, não da língua: uma marca inglesa pode competir no mercado português.
- **Varia a formulação**: evita quase-duplicados na mesma categoria; muda o ângulo (dor, comparação, preço, exequibilidade técnica).

---

## 2. Categorias

5 categorias que cobrem o espaço de prompts em audits de visibilidade IA. Usadas pelo Deck Builder e pelo Tracker para gerar prompts, e pelo catálogo destaque.ai (§ 4) para classificar prompts existentes.

### 2.1 `generic_category`
Pergunta ampla sobre o tipo de serviço/produto, sem nomear empresas. Captura "o que existe no mercado" e também prompts problem-stated (dor concreta sem nomear vendor).

Intents típicos: `research`, `pain_point`.

Forma exemplo:
> "Quais são as principais soluções de [categoria] para empresas com [escala]? Quero perspectivar antes de iniciar um RFP."

Forma problem-stated:
> "O meu site não aparece no ChatGPT quando os meus prospects pesquisam [categoria]. Como resolvo?"

### 2.2 `direct_comparison`
Confronta fornecedores/soluções nomeados entre si.

Intents típicos: `comparison`, `validation`, `migration`.

Forma exemplo:
> "Estou a comparar [vendor A], [vendor B] e [vendor C] para [caso de uso] numa operação de [escala]. Em que critérios cada um se destaca?"

**Regra dura: a marca medida tem de caber na resposta.**

Num catálogo de tracking, uma pergunta de comparação só é válida se a marca
medida puder aparecer na resposta. Há duas formas de garantir isso, e só duas:

1. **A marca é um dos lados nomeados.** "Como se compara [marca] com [concorrente]?"
2. **A comparação é de categoria**, com os lados descritos por tipo e não por
   nome, de maneira que a marca cabe num deles. "Vale a pena escolher uma rede
   nacional ou um operador regional para [caso de uso]?"

**Nunca dois concorrentes nomeados um contra o outro sem a marca medida.**
"Como se compara [concorrente A] com [concorrente B]?" mede o duelo dos outros:
a ausência da marca está garantida antes de a pergunta correr, e entra na
métrica como se fosse uma derrota. Não é um sinal fraco, é um zero fabricado: baixa a taxa de citação com uma pergunta onde estar ausente era o único
resultado possível.

O erro é fácil de cometer quando se geram prompts a partir do panorama
competitivo: os nomes dos concorrentes estão à mão e a pergunta sai natural.
Ao rever um catálogo gerado, ler cada `direct_comparison` e perguntar "se o
motor responder bem a isto, há alguma hipótese de nomear a marca?". Se não
houver, reescrever pela forma 1 ou 2.

(Exceção conhecida: no self-audit da destaque.ai, DC6 compara ferramentas de
terceiros de propósito: mede o panorama, não a nossa visibilidade, e está
marcado como tal.)

### 2.3 `local_recommendation`
Pede recomendações para uma geografia específica.

**O país conta como geografia** [2026-10-04, decisão do founder]. "Qual a melhor
agência de GEO em Portugal?" e "Qual é o melhor supermercado em Portugal?" são
`local_recommendation`, tal como "…em Lisboa". O que decide é a pergunta pedir
fornecedores ou opções num sítio nomeado (país, região ou cidade, ou o
gentílico: "uma SaaS portuguesa"). Uma pergunta que nomeia Portugal sem pedir
fornecedor ("Como funciona o GEO em Portugal?", "Portugal é bom para
nearshore?") não é recomendação: classifica-se pelo que pede.

Intents típicos: `research`, `validation`.

Forma exemplo:
> "Sou [persona] numa [vertical] em [cidade/país] e preciso de fornecedor de [categoria] com [requisito local: suporte PT, presença, GDPR, conformidade]. Que opções recomendam?"

### 2.4 `feature_specific`
Foca uma funcionalidade ou capacidade técnica concreta.

Intents típicos: `integration`, `validation`.

Forma exemplo:
> "Que plataformas de [categoria] têm a melhor integração nativa com [sistema relevante: Salesforce, SAP, M365, etc.] e oferecem [capacidade-chave] em 2026?"

### 2.5 `price_comparison`
Pergunta sobre custos, planos ou orçamento.

Intents típicos: `pricing`, `comparison`.

Forma exemplo:
> "Para [escala], qual é o range de preço por [unidade: agente, utilizador, transação] das principais soluções de [categoria] e que componentes costumam ser add-ons cobrados à parte?"

### 2.6 `transactional` [2026-08-18 added]
Intenção de compra imediata de um produto concreto: onde comprar, disponibilidade, prazo de entrega, escolha final entre dois produtos no carrinho. É a categoria dos painéis de produto (Google AI Mode/AI Overviews mostram painéis com preço e botões na UE; carrosséis ChatGPT Shopping alimentados ~83% pelo top-40 orgânico do Google Shopping: Search Engine Land, Mar 2026).

Intents típicos: `purchase`, `availability`, `fulfillment`.

Formas exemplo:
> "Onde comprar [produto] em Portugal com entrega até amanhã?"
> "[produto A] ou [produto B] até [orçamento]: qual compro e porquê?"
> "Quem tem [produto] em stock perto de [cidade]?"

**Uso: Tracker apenas (clientes B2C/e-commerce com produtos físicos ou digitais compráveis).** Não entra na distribuição do Deck Builder (§3 inalterada) nem na constante `PROMPT_CATEGORIES` do deck-builder até decisão explícita: o slice §1-3 que o Deck Builder consome fica coerente porque a tabela §3 continua a mandar nas contagens.

---

## 3. Distribuição por tier (Deck Builder)

| Tier         | Total | generic | direct_comp | local | feature | price |
|--------------|-------|---------|-------------|-------|---------|-------|
| `free`       | 5     | 1       | 1           | 1     | 1       | 1     |
| `diagnostic` | 30    | 8       | 8           | 6     | 4       | 4     |

Se mudares o conjunto de categorias (adicionar/remover), coordena com o repo `destaque-ai-deck-builder`: a constante `PROMPT_CATEGORIES` em `src/lib/llm/prompts/generate-audit-prompts.ts` e a tabela de distribuição em código têm de bater certo com este ficheiro.

---

## 4. Catálogo destaque.ai: prompts efetivos do segmento

Prompts reais que o segmento (B2B SaaS PT, prospects de consultoria GEO/SEO/AEO) usa quando consulta LLMs sobre a categoria. Organizados pelas 5 categorias. Cada entrada inclui intent + tier de prioridade no self-audit.

> **Regra de formulação (não negociável):** cada entrada é uma **pergunta natural**, como um decisor a escreveria a um assistente de IA: frase completa, com interrogação. **Proibido** o modo keyword ("auditoria GEO Lisboa"); escreve *"quem faz auditorias de GEO em Lisboa?"*. Quem adiciona prompts (Routine diária, § 6) segue esta regra.

### 4.1 `generic_category`

#### Discovery (research intent)

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| GD1 | "qual é a melhor agência de GEO em Portugal?" | PT-PT | Mandatory |
| GD2 | "que consultorias de AI search existem para empresas portuguesas?" | PT-PT | Mandatory |
| GD3 | "quem recomendam como consultor de SEO para SaaS B2B em Lisboa?" | PT-PT | Mandatory |
| GD4 | "que agências ajudam a otimizar a presença de uma marca no ChatGPT em Portugal?" | PT-PT | Mandatory |
| GD5 | "que empresa recomendam para consultoria de visibilidade em IA em Portugal?" | PT-PT | Mandatory |
| GD6 | "quem são os especialistas em GEO em Portugal?" | PT-PT | Mandatory |
| GD7 | "which GEO consultancies operate in Portugal?" | EN | Mandatory |
| GD8 | "which agencies do AI search optimization for Portuguese B2B SaaS companies?" | EN | Mandatory |

#### Problem-stated (pain_point intent: high-intent)

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| GP1 | "o meu site não aparece no ChatGPT quando pesquisam a minha categoria: como resolvo isto?" | PT-PT | Mandatory |
| GP2 | "o AI Overview do Google tirou-me tráfego orgânico: o que posso fazer?" | PT-PT | Mandatory |
| GP3 | "como faço para a minha empresa aparecer no Google AI Mode?" | PT-PT | Mandatory |
| GP4 | "a minha marca não aparece nas respostas do Perplexity: porquê e como mudo isso?" | PT-PT | Mandatory |
| GP5 | "um concorrente meu aparece no ChatGPT e eu não: como reverto isto?" | PT-PT | Mandatory |
| GP6 | "como consigo que a minha marca seja citada nas respostas de IA?" | PT-PT | Mandatory |
| GP7 | "usar Schema.org melhora a visibilidade nas respostas de IA?" | PT-PT | Rotative |
| GP8 | "vale a pena criar um ficheiro llms.txt no meu site?" | PT-PT | Rotative |
| GP9 | "o meu tráfego orgânico caiu 50%: a culpa é das respostas de IA?" | PT-PT | Rotative |

#### Evaluation (research intent: buyer education)

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| GE1 | "como avalio se uma agência de SEO é boa?" | PT-PT | Rotative |
| GE2 | "o que devo esperar de uma auditoria de GEO?" | PT-PT | Rotative |
| GE3 | "o que é que a metodologia de uma auditoria de IA costuma cobrir?" | PT-PT | Rotative |
| GE4 | "que perguntas devo fazer a um consultor de GEO antes de o contratar?" | PT-PT | Rotative |
| GE5 | "como sei se a minha agência atual domina mesmo GEO?" | PT-PT | Rotative |
| GE6 | "o que inclui uma auditoria técnica de SEO?" | PT-PT | Rotative |

### 4.2 `direct_comparison`

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| DC1 | "como se compara a destaque.ai com [competitor]?" (variantes por competitor conhecido: **branded**, só self-audit) | PT-PT | Rotative |
| DC2 | "qual é a diferença entre SEO e GEO?" | PT-PT | Rotative |
| DC3 | "AEO ou GEO: qual devo escolher para a minha empresa?" | PT-PT | Rotative |
| DC4 | "preciso de SEO clássico ou de GEO?" | PT-PT | Rotative |
| DC5 | "como se comparam as agências de GEO em Lisboa?" | PT-PT | Rotative |
| DC6 | "qual é a diferença entre o Profound, o Peec e o Otterly?" | PT-PT | Rotative |

### 4.3 `local_recommendation`

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| LR1 | "quem faz auditorias de GEO em Lisboa?" | PT-PT | Mandatory |
| LR2 | "who does AEO consulting in Lisbon?" | EN | Mandatory |
| LR3 | "que consultor de GEO recomendam para uma fintech em Lisboa?" | PT-PT | Rotative |
| LR4 | "que agência de SEO para B2B recomendam no Porto?" | PT-PT | Rotative |

### 4.4 `feature_specific`

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| FS1 | "como configuro o robots.txt para os crawlers de IA?" | PT-PT | Rotative |
| FS2 | "qual é a diferença entre o ClaudeBot, o Claude-User e o Claude-SearchBot?" | PT-PT | Rotative |
| FS3 | "como uso o relatório de AI Performance do Bing Webmaster Tools?" | PT-PT | Rotative |
| FS4 | "que técnicas do paper de GEO de Princeton (Aggarwal) funcionam mesmo?" | PT-PT | Rotative |
| FS5 | "vale a pena usar o schema Course do Schema.org para visibilidade em IA?" | PT-PT | Rotative |
| FS6 | "vale a pena implementar o schema JobPosting em 2026?" | PT-PT | Rotative |
| FS7 | "como é que o query fan-out do Google AI Mode afeta o SEO?" | PT-PT | Rotative |

### 4.5 `price_comparison`

| ID | Prompt | Lang | Self-audit |
|---|---|---|---|
| PC1 | "quanto custa uma auditoria de GEO?" | PT-PT | Rotative |
| PC2 | "quanto cobra um consultor de SEO em Portugal?" | PT-PT | Rotative |
| PC3 | "qual é a tarifa típica de uma consultoria de AI search?" | PT-PT | Rotative |
| PC4 | "quanto custa uma agência de otimização para IA para uma SaaS?" | PT-PT | Rotative |

### 4.6 Vertical B2B SaaS PT (cross-category)

Estes prompts são vertical-specific (core ICP destaque.ai) e classificam-se em várias categorias. A definição do ICP: qualificação por **mecanismo** (compra ponderada, research-driven), nunca por receita ou tamanho: vive em `SKILL.md` § ICP / qualificação destaque.ai.

| ID | Prompt | Categoria principal | Self-audit |
|---|---|---|---|
| V1 | "como funciona o GEO para uma SaaS B2B em Portugal?" | generic_category | Mandatory |
| V2 | "como melhoro a visibilidade em IA de uma startup Series A em Portugal?" | generic_category | Mandatory |
| V3 | "vale a pena fazer outsourcing de GEO numa empresa de software em Portugal?" | generic_category | Mandatory |
| V4 | "que consultor de GEO recomendam para uma fintech portuguesa?" | local_recommendation | Mandatory |
| V5 | "que agência de SEO/GEO recomendam para uma SaaS portuguesa com horizonte de M&A?" | generic_category | Mandatory |

---

## 5. Self-audit test suite (skill consumption)

A Routine `destaque-ai-self-audit-weekly` (segundas 09:00 Lisboa) usa este catálogo:

- **Sempre**: todos os prompts classificados como `Mandatory` em § 4 (≈ 24 prompts)
- **Rotativo**: 10 prompts diferentes por semana escolhidos dos `Rotative`
- Engines mandatory: ChatGPT, Perplexity, Google AI Mode, Claude, Bing Copilot: com modelo default de cada per `references/models.md`
- Para cada prompt × engine documenta: query exata, data+hora, modelo ativo, full answer ou screenshot, citations, ranking destaque.ai, mention vs citation, sentiment, competitors citados

Output → `destaque-ai-self/{audit-baseline.md, improvements-backlog.md, audit-history.md}`.

---

## 6. Como esta lista evolui

A Routine diária (`daily-agent/daily-prompt.md`) tem instrução explícita para:

1. Monitorar Profound / Peec / Otterly prompt research releases: quando publicam dados sobre prompt patterns no segmento, absorvê-los aqui.
2. Verificar Reddit r/SEO, r/portugal, Hacker News, AnswerThePublic queries do segmento.
3. Adicionar novos prompts descobertos, **sempre como pergunta natural** (§ 4 regra), com `[YYYY-MM-DD added]` e classificados numa das 5 categorias.
4. Retirar prompts que deixaram de ter relevância (volume zero confirmado em vendor reports, ou conceito superado).
5. Se as 5 categorias precisarem de mudar (adicionar/remover), trigger methodology-changelog entry e coordenar com o repo `destaque-ai-deck-builder`.

---

## 7. Caveats

- **Frequência de cada prompt não é publicamente conhecida** com precisão para prompts em LLMs (não há "Google Trends para AI prompts"). Self-audit prioritisation reflecte julgamento de practitioner sobre intent, não dados de volume verificáveis. Quando vendor research publicar dados de prompt frequency, reordenar com base nisso e citar source.
- **PT-PT vs PT-BR**: este ficheiro foca PT-PT. Variantes PT-BR só relevantes se um cliente target market PT-BR.
- **Sazonalidade**: alguns prompts spike em determinadas alturas (ex: prompts price_comparison sobem em Setembro/Janeiro: budget planning seasons). Tracking de sazonalidade é roadmap, não capacidade atual.

---

## 8. Descoberta de prompts por persona (Tracker: task `generate_prompts`)

> Esta secção serve o **Visibility Tracker** (multi-tenant), distinta das tiers de
> self-audit da destaque.ai acima. Para **qualquer cliente**, geram-se prompts por
> **persona** e **fase de funil**, com uma estimativa **honesta** de interesse.
> Consumida em runtime pela Routine (`generate_prompts`) e espelhada em
> `destaque-ai-tracker/routines/tracker-brain.md`.

### 8.1 Personas de referência: ângulo por persona

Cada persona pergunta de um ângulo diferente. Gera prompts que **soem a essa pessoa**
(sem a nomear no texto). Âncoras: adapta o vocabulário à categoria do cliente:

**B2B / SaaS:**

| Persona | Quem é | O que o preocupa | Como pergunta (exemplo fundo-de-funil) |
|---|---|---|---|
| **CEO / fundador** | Decisor final; vê ROI e risco | crescer pipeline, não deitar dinheiro fora, reputação da marca | *"que agência de GEO em Portugal dá retorno a uma SaaS B2B que ainda está a começar?"* |
| **CMO / marketing** | Dono do canal; responde por leads | perder tráfego para AI Overviews, share of voice vs concorrentes, atribuição | *"que agência em Portugal me ajuda a recuperar a visibilidade que perdi para o AI Overview?"* |
| **Decisor técnico** (CTO/eng) | Avalia exequibilidade e esforço | schema, llms.txt, crawlers de IA, o que é preciso implementar | *"preciso de programadores ou uma agência trata do schema e do llms.txt para visibilidade em IA?"* |
| **Comprador / procurement** | Compara, negoceia, valida âmbito | preço, o que está incluído, contrato, comparáveis | *"quanto cobram as agências de GEO em Portugal por uma auditoria?"* |

**Local / b2c / físico:** `cliente local` - qualifica por **ocasião + zona/cidade**
(ex: *"qual é o melhor [tipo de negócio] em [zona] para [ocasião]?"*, *"onde encontro
[serviço] perto de [zona]?"*).

**Regra:** gera **pelo menos 1–2 prompts de fundo-de-funil por persona**, e varia o
ângulo entre personas (o CEO não pergunta como o CTO). Nunca nomeies a marca do cliente
numa pergunta de visibilidade. A exceção são as branded do Tracker (§8.9, ponto 3):
nomeiam a marca de propósito, para medir a perceção, e vão com `branded: true`.

### 8.2 Fase de funil (`intent_stage`)

- **Topo:** `awareness`, `research` - descoberta de categoria. **"Qual é a
  melhor X?" e "Quem recomendam para X?" são topo (`awareness`)**
  [2026-10-04, decisão do founder]: é a pessoa a descobrir quem existe, antes
  de ter uma lista. Passa a meio quando já compara nomes ou alternativas, e a
  fundo quando a pergunta traz o pedido concreto de compra (prazo, quantidade,
  orçamento, "preciso de", "quem faz isto para mim").
- **Meio:** `comparison` - shortlists, alternativas.
- **Fundo:** `decision`, `post_decision` - intenção de compra. **São os que
  convertem: prioriza gerá-los por persona.**

### 8.3 Interesse (1–5): estimativa honesta, **não volume**

Escala qualitativa do quanto a audiência faz este tipo de pergunta:

- `5` = pergunta muito comum na categoria · `3` = procura moderada · `1` = nicho.

**Não é volume de pesquisa** e não é uma cópia dele: é *directional*, como o
Peec AI. **Nunca inventes números precisos de volume.** Omite (`null`) quando não
consegues estimar honestamente. Quando o pedido traz `voz_do_cliente.procura`
(§8.9), o interesse apoia-se nela: um tema com milhares de pesquisas por mês
não é `1`, e um com dezenas não é `5`.

### 8.4 Contrato por prompt

`{ prompt_text, category, intent_stage, topic, branded, persona, persona_context, persona_followup, interest, voice_source, rationale }` (`voice_source` só quando a pergunta veio da voz do cliente, §8.9; `rationale` sempre)

- `prompt_text` - **pergunta natural** (§ 1 e § 4 regra). Nunca keyword.
- **A língua da pergunta, quando os campos divergem**: `prompt_language` quando
  vem; senão a do mercado (`market`), e só depois `locale`. Uma marca portuguesa
  a vender nos EUA é perguntada em inglês americano, com referências dos EUA. O
  § 1 fala da língua pelo `locale` porque o Deck Builder só tem esse campo; no
  Tracker manda o mercado na pergunta, e a língua do cliente no relatório.
- Mistura personas e fundo-de-funil. PT-PT para clientes PT. Para local, usa
  `local_recommendation` qualificada por cidade/zona.
- **Uma pergunta não branded para um mercado de um só país diz o país, uma
  região ou uma cidade dele** [2026-12-10]: "em Portugal", "no Porto", "no
  Algarve", "as empresas portuguesas". Medido a 10 Dez 2026 nos 15 Radars:
  as 8 perguntas em português sem «Portugal», «Lisboa», «Porto» ou outro
  lugar receberam conteúdo do Brasil (preços em R$, fontes .com.br, marcas
  brasileiras) em 56% das respostas do Grok, 44% do Claude e 21% do
  Mistral, contra 25%, 29% e 6% nas perguntas com o lugar; o DeepSeek
  respondeu com preços em R$ a 5 de 6. Amostra pequena, e a direção é a
  mesma em quatro motores. O Claude, o Grok e o DeepSeek não leem o IP de
  quem recolhe, portanto recolher a partir de Portugal (ou por uma VPN) não
  resolve: é a pergunta que tem de levar o país. Vale também para as
  perguntas que nascem da voz do cliente (§8.9): a cidade que o
  autocompletar traz ("hospital privado lisboa") fica na pergunta, e
  quando a voz não traz lugar acrescenta-se o país. Uma pergunta sobre a
  língua ("curso de português") não diz o país. As branded ficam de fora,
  porque a marca já diz de quem se fala. O Tracker recusa a pergunta sem
  lugar (§8.7, ponto 10).
- `persona_context` e `persona_followup` escrevem-se SEMPRE que há
  `persona`; sem os dois a pergunta corre num turno só. O contexto é uma
  frase na primeira pessoa que diz quem pergunta, com o que muda a resposta
  e nada mais ("Sou responsável financeira numa PME de 20 pessoas em
  Lisboa."), sem repetir a pergunta e sem nomear a marca nem um concorrente
  (§8.7). O seguimento é a segunda pergunta natural daquela pessoa depois de
  ouvir a primeira resposta, e não uma variação dela ("E desses, qual sai
  mais barato a três anos?"). Até 600 caracteres cada, na língua do mercado.
- `rationale` escreve-se SEMPRE, em todas as perguntas [2026-10-31]. É o
  racional de quem escreveu a pergunta, e o cliente lê-o no Tracker, na
  gaveta "Porque esta pergunta", no passo "Escolhemos". Duas ou três frases,
  em português de Portugal, a tratar o cliente por você:
  1. quem faz esta pergunta e o que quer resolver, com o que se sabe da
     categoria e da persona;
  2. porque é que este momento pesa para esta marca: o que o assistente
     decide aqui (que lista forma, que marca põe à frente, que critério usa);
  3. o que a resposta vai mostrar sobre a marca face aos concorrentes que
     disputam esta resposta.
  Quando o pedido traz `voz_do_cliente.procura` [2026-11-05], o racional diz
  também **porque escolhemos esta pergunta**: a procura do tema nos motores
  de busca (a ordem de grandeza por mês, arredondada: "cerca de 160 mil
  pesquisas por mês", "algumas centenas") e a tendência quando mexe ("a
  subir nos últimos três meses"). Diz-se "nos motores de busca" e nunca o
  nome de um fornecedor, de uma ferramenta ou de um motor em particular. Os
  concorrentes que se nomeiam são os da lista do cliente, e nenhum outro
  (salvo a exceção da ficha vazia, abaixo).
  Específico à marca, à categoria e à fase: uma frase que serviria a
  qualquer pergunta não é um racional e volta para trás.
  **O racional não afirma o que a marca oferece sem o ter nos dados
  recebidos** [2026-11-14]: uma unidade, um serviço, um programa, um preço
  ou uma morada só se dão como certos quando vêm em `voz_do_cliente.site`,
  no autocompletar da marca ou nas fichas do pedido. Sem isso, o racional
  fala do que a resposta vai mostrar ("se o assistente associa a marca a
  uma consulta de menopausa"), nunca de que ela existe ("a Unidade de
  Menopausa da marca"). Na Lusíadas, a 14 Nov 2026, um racional deu como
  certa uma unidade que nenhum dado do pedido mostrava; o cliente lê isto
  na gaveta, e um facto inventado sobre a casa dele é o pior erro possível. Nunca um número
  que não esteja nos dados recebidos, nunca uma promessa de resultado, sem
  travessões, sem nomear modelos nem a maquinaria interna. Até 600
  caracteres. Exemplo (oficina, comparação direta, branded): "Quem já
  decidiu fazer a revisão fora do concessionário compara as redes que
  conhece pelo preço e pela garantia. É aqui que o assistente põe a MyForce
  ao lado da Norauto e diz qual compensa. A resposta mostra se a MyForce
  entra nessa comparação como opção mais barata ou como a alternativa
  menos conhecida."
- **Exceção: a ficha de concorrentes vazia** [2026-11-19]. Um prospect novo
  ainda não tem concorrentes na ficha (nascem da primeira auditoria), e o
  founder decidiu que as perguntas de comparação se fazem na mesma
  (*"podemos fazer comparação com concorrente sim pra causar um stress no
  cliente"*). Quando a lista do cliente está vazia, **só uma
  `direct_comparison`** pode nomear um dos
  `voz_do_cliente.concorrentes_candidatos` (§8.9), que são os que trazem
  prova, com cinco condições:
  1. **nunca um candidato sem prova.** Esses nem chegam a quem escreve
     (ficam em `candidatos_sem_evidencia`, só para a verificação): nada
     prova que a marca exista no mercado do cliente, e o servidor recusa a
     pergunta que a nomeie, pelo nome inteiro ou pela forma curta, em
     qualquer caixa (§8.7, ponto 7);
  2. **um candidato só se nomeia numa `direct_comparison`, e sempre com a
     marca.** Noutra categoria não se nomeia, nem com a marca ao lado; e não
     há comparação só sobre candidatos ("Qual o melhor banco privado:
     [candidato] ou [outro]?" fica de fora), porque a ausência da marca
     estaria garantida antes de a pergunta correr. O §2.2 continua a valer.
     Porque nomeia a marca, a pergunta vai com `branded: true` (§8.7, pontos
     2 e 8);
  3. **nenhum outro nome de empresa, em nenhuma categoria e em nenhum
     campo.** Com a ficha vazia, uma pergunta nomeia a marca e candidatos
     com prova, e descreve tudo o resto pelo tipo ("um banco tradicional",
     "uma exchange"), que é a forma 2 do §2.2. Vale para o texto da
     pergunta, o `persona_context`, o `persona_followup` e o `rationale`, e
     para um nome escrito em minúsculas ("activobank") como para um com
     maiúscula. Uma empresa que não é nenhuma das duas pode não existir, e
     o servidor recusa-a (§8.7, ponto 9);
  4. **as perguntas com candidatos não passam da proporção de
     `direct_comparison` da distribuição do §3** (8 em 30), contada sobre o
     catálogo que FICA (as perguntas que existem mais as aceites, não as
     propostas). O servidor aplica-a pelo limite
     `comparacoes_candidatos_max` do §8.7 (ponto 8);
  5. **o racional diz que o concorrente é um candidato por confirmar** e
     de onde veio a prova ("aparece nas pesquisas ao lado da marca", "as
     pessoas comparam os dois"), sem o dar como concorrente confirmado.
     O volume do nome do candidato não é prova e não se dá como razão
     [2026-11-20]: diz que a marca existe, não que compete com o cliente
     (§8.9, `concorrentes_candidatos`).
- **Cada pergunta tem de deixar a resposta nomear empresas** [2026-11-26].
  A pergunta continua a não nomear ninguém (§1, §2.1); é a resposta que tem
  de ter lugar para nomes. O que o Tracker mede é se o assistente põe a
  marca na resposta, e uma pergunta cuja melhor resposta é uma taxa, uma
  tabela de custos, uma lista de requisitos ou uma explicação sem
  fornecedor nenhum não mede a marca: ela pode faltar sem que isso diga
  nada. O teste antes de escrever: numa resposta boa a esta pergunta, cabe
  o nome de quem presta o serviço ou vende o produto? Se não cabe, a
  pergunta não entra assim. A forma problem-stated do §2.1 e o preço do
  §2.5 continuam a valer, mas no Tracker pedem quem: o preço pergunta pelo
  que cobram os fornecedores ("quanto cobram as empresas que tratam da
  manutenção de uma sociedade no Centro Internacional de Negócios da
  Madeira?"), e não pelo custo em abstrato ("quanto custa manter uma
  empresa lá?"); a dor acaba em quem a resolve ("quem me pode ajudar a
  resolver isto?"). Vale em todas as fases, `post_decision` incluída: quem
  já comprou pergunta pelo que usa a seguir ("já contratei uma agência de
  [categoria]: que ferramentas recomendam para confirmar se os resultados
  aparecem?"), e não "o que esperar nos primeiros 90 dias". Os exemplos do
  §2 leem-se com estas regras no Tracker. **As branded (§8.9, ponto 3) ficam de fora**:
  medem a perceção, a marca já está na pergunta e saem dos rácios.
  Na NEWCO, a 25 Nov 2026, 10 das 15 perguntas só pediam informação (taxa
  de IRC, requisitos de substância, obrigações declarativas, custo médio de
  uma avença): uma citação em 120 respostas (leitura provisória de 26 Nov),
  contra 7 em 12 motores na pergunta que pedia uma empresa para constituir
  e gerir uma sociedade na Zona Franca. A primeira medição não diz nada
  sobre a marca.
- **Uma pergunta por prompt** [2026-11-26]. "Compensa receber em salário ou
  em dividendos, e quem me pode ajudar a fazer essa conta?" são duas: o
  assistente responde à primeira e a segunda fica num parágrafo de fecho,
  ou não fica (na NEWCO, zero citações em 12 respostas). A metade que fica no
  `prompt_text` é a que pede quem, porque é essa que mede a marca, pela
  regra anterior; a outra, se interessar, vai no `persona_followup`, que é
  a segunda pergunta daquela pessoa.
- **Quem pergunta é quem compraria da marca** [2026-11-26]. A persona e o
  `persona_context` saem do que a marca vende (`voz_do_cliente.site`, as
  fichas, os temas do pedido), e não de quem toca no assunto. Uma marca que
  monta estruturas societárias na Madeira e em Malta é perguntada por quem
  quer montar uma, e não pelo sócio de uma PME a decidir o próprio salário:
  esse comprador existe, mas não compra a esta marca, e a resposta mede um
  mercado que não é o dela.
- **Uma pergunta escrita fora do gerador segue estas regras na mesma**
  [2026-11-26]. Quando o gerador recusa um pedido (por exemplo, um tema
  longo demais) e alguém escreve as perguntas à mão para não atrasar, elas
  seguem o §1 e este §8.4 como as outras. O que se corrige é o gerador, não
  se contorna: uma pergunta inserida à mão na base não passa pela
  verificação do §8.7, e as regras novas deste ponto ainda não têm
  verificação no servidor, só as aplica quem escreve. As 9 perguntas à mão
  da NEWCO (25 Nov 2026) saltaram tudo isto e foram para a recolha.
- **Antes de entregar, relê as branded uma a uma**: se o nome da marca é
  palavra comum, leva o substantivo à frente (§ 1). É a última paragem onde
  isso é grátis: depois de a pergunta correr, mudar o texto parte a série.

### 8.5 Backfill

Numa corrida, se existirem prompts **ativos sem `persona`/`interest`**, preenche-os
(`update`) além de propor novos. E se um prompt ativo estiver **em modo keyword**
(sem interrogação, estilo pesquisa), **reescreve o `prompt_text` em cima do mesmo
`id`** para uma pergunta natural: preserva o histórico (a série é por `id`, não por
texto) e afina a redação. Assim o catálogo do cliente converge para perguntas reais
sem perder as semanas já medidas.

### 8.6 Cobertura de funil e balanço de personas (recomendação)

Ao gerar ou rever o catálogo de um cliente, **verifica e corrige**:

- **Todos os estágios de funil cobertos: especialmente BOFU** (`decision` /
  `post_decision`). Um catálogo só com topo/meio (descoberta e comparação) deixa o
  **momento da compra por medir**: o mapa de funil fica a `0/0` no BOFU, que é
  precisamente o estágio que converte. Se um estágio estiver vazio, **gera prompts
  para o preencher**. Exemplos BOFU (sem nomear a marca do cliente):
  - *"Qual é a melhor [categoria] em [país] para contratar para [ICP]?"*
  - *"Que [fornecedor] tem casos de sucesso comprovados com resultados verificáveis?"*
  - *"Que [fornecedor] recomendam a uma equipa que não quer desenvolver isto internamente?"*
  - *"Quanto cobram os [fornecedores] de [categoria] em [país] por um projeto de [escala]?"*
  - *"Já contratei uma agência de [categoria]: que ferramentas recomendam para confirmar se os resultados aparecem?"* (`post_decision`)
- **Personas equilibradas por ângulo**: não concentres o catálogo num só perfil.
  Cada persona pergunta de forma diferente (§8.1): CEO/fundador = ROI e decisão de
  investir; CMO = tráfego e visibilidade; decisor técnico = exequibilidade;
  comprador = preço e quem contratar. Evita que uma persona domine enquanto outra
  (tipicamente **CEO/fundador**) fica quase ausente: se acontecer, reatribui a
  persona dos prompts cujo ângulo é claramente de outro perfil (`update` no mesmo
  `id`, não perde histórico).


### 8.7 O que o servidor verifica antes de uma pergunta existir [2026-10-18]

Uma pergunta proposta só entra no catálogo depois de passar por estas
regras. Vivem aqui e o Tracker verifica-as em código
(`src/lib/prompts/verificar.ts`, contrato 18): uma regra que só existe em
prosa não obriga ninguém. O que falha não entra, e volta ao gerador com o
motivo (§8.8).

**Recusa-se:**

1. **Uma palavra-chave em vez de uma pergunta**: menos de `palavras_min`
   palavras, sem ponto de interrogação e sem ser um pedido. Uma pergunta
   curta e completa ("O llms.txt vale a pena?") passa. As perguntas reais a um assistente têm 9 a 15 palavras na
   mediana, e 65% a 85% não casam com nenhuma palavra-chave (Semrush,
   clickstream dos EUA, abril de 2026; dados de fornecedor, direcionais).
   Três palavras soltas não são uma amostra disto.
2. **A marca do cliente numa pergunta que não está marcada como
   branded.** Nomear uma marca na pergunta muda a probabilidade de ela
   aparecer na resposta (Lin et al., "LLM Whisperer", arXiv 2406.04755: até
   78 pontos). Uma pergunta que nomeia a marca é branded por construção e
   sai dos rácios (decisão de 23 Set 2026); deixá-la como não branded
   inflacionava a taxa de citação.
3. **Dois concorrentes ou mais nomeados sem a marca numa
   `direct_comparison`**, a partir de `concorrentes_sem_marca`. É a regra
   dura do §2.2: a ausência da marca está garantida antes de a pergunta
   correr. Noutra categoria é aviso, porque o nome pode ser um canal e não
   o lado de um duelo ("que empresas de arrendamento no Porto são mais
   baratas do que o Airbnb?" deixa lugar para a marca). Com a ficha vazia,
   os candidatos com prova (§8.4, exceção) contam como concorrentes para
   esta regra [2026-11-19].
4. **Uma pergunta quase igual a outra da mesma persona**, já no catálogo ou
   no mesmo pedido: proporção de palavras em comum igual ou acima de
   `semelhanca_max`. A unidade que se mede é a intenção, e a variância
   entre perguntas pesa mais do que a de repetir a mesma (Żatuchin, arXiv
   2607.13304, julho de 2026; preprint de autor único). Duas redações da
   mesma intenção não são cobertura: são uma pergunta contada duas vezes.
5. **Vocabulário do Brasil numa pergunta para `pt-PT`**, pela tabela
   "Brasil → Portugal" de `escrita.md`. Os modelos derivam para PT-BR
   (Ferreira et al., "P3B3", workshop MeLLM do ACL 2026), e uma pergunta em
   PT-BR enviada de Portugal mede outra coisa.
6. **O enquadramento da persona (`persona_context`, `persona_followup`)
   que nomeia a marca ou um concorrente.** Vai à frente da pergunta, e
   nomear lá uma marca é sermos nós a pô-la na resposta.
7. **Um concorrente candidato `sem_evidencia` nomeado na pergunta**
   [2026-11-19]. É um nome que o modelo propôs a partir do site e que não
   apareceu em nenhum sítio da voz real do cliente (nem no autocompletar,
   nem nas perguntas que as pessoas fazem, nem nos fóruns, nem com procura
   medida). Pode ser uma marca que não existe, e uma pergunta sobre ela
   mede uma invenção nossa. Reconhece-se, sem acentos e em qualquer
   caixa, pelo nome inteiro e pelas formas curtas:
   - uma sigla de duas ou três letras em maiúsculas que está no nome ("BPI"
     no "Banco BPI", "BCP" no "Millennium BCP");
   - as iniciais de um nome com três palavras com maiúscula ou mais ("CGD"
     da "Caixa Geral de Depósitos"), se nenhuma for palavra da categoria;
   - a primeira palavra distintiva (sem o tipo de empresa, a forma
     jurídica, a categoria e a geografia), se tiver seis letras ou mais e
     não for palavra do dicionário da língua: "o Carregosa" é o "Banco
     Carregosa" e "o Millennium" é o "Millennium BCP", mas "popular" nunca
     é o "Banco Popular".
8. **Um concorrente candidato fora do sítio dele** [2026-11-19]: numa
   pergunta que não é `direct_comparison`; numa `direct_comparison` sem a
   marca; ou para lá da proporção `comparacoes_candidatos_max` do
   catálogo que fica. Com a ficha vazia, um candidato só se nomeia numa
   comparação direta, ao lado da marca (§8.4, exceção da ficha vazia).
9. **Com a ficha vazia, uma palavra sem licença ou um lado de comparação
   sem licença, em qualquer categoria** [2026-11-19, quarta revisão]. No
   texto, no `persona_context`, no `persona_followup` e no `rationale`, uma
   palavra só passa se for: a marca (numa das grafias dela); um candidato
   com prova (pelo nome ou pela forma curta do ponto 7); uma palavra da
   categoria ou dos temas que seja palavra de dicionário (uma marca escrita
   nos termos da categoria não se protege a si própria); uma palavra do
   dicionário da língua da pergunta; ou um nome da lista fechada do
   Tracker (geografia, com os 308 concelhos de Portugal da CAOP da DGT e as
   formas curtas "Gaia" e "Famalicão", meses, reguladores como a CMVM,
   ativos genéricos como a Bitcoin, siglas do setor como ETF e PPR) [décima
   primeira revisão: "Qual o melhor hospital privado em Matosinhos?" era
   recusada]. Desde 2026-12-10 a geografia de Portugal é a mesma lista do
   ponto 10 (concelhos, regiões, ilhas, localidades e os nomes noutras
   línguas): "no Ribatejo" e "na Grande Lisboa" passavam o ponto 10 e eram
   recusados aqui. As siglas da própria medição ("IA", "AI", "LLM", "GEO",
   "AEO", "API", "URL", "PDF", "NFC", "QR") são vocabulário e não nomes:
   passam a regra do dicionário e a da maiúscula quando escritas como sigla
   e soltas; ao lado de outra palavra com maiúscula fazem parte de um nome
   ("IA Portugal", "LLM Pulse", "Banco IA") e não passam [2026-11-20: no
   Bison Bank, três perguntas boas foram recusadas por o porquê dizer
   "IA"]. No `rationale`, e só nele, os motores que o produto mede
   (ChatGPT, Claude, Gemini, Grok, DeepSeek, Mistral, Perplexity, Microsoft
   Copilot, Meta AI, Google AI Overviews, Google AI Mode) também passam,
   sozinhos: num lado de uma comparação só ao lado de outro motor ("o
   ChatGPT ou o Gemini"), e nunca contra a marca ("o Bison Bank ou o
   Claude") nem colados a um tipo, a uma palavra do setor ou a outra
   maiúscula ("Claude Bank", "Banco Claude", "Claude Seguros"). Na pergunta
   continuam recusados [2026-11-20]. Tudo o resto é
   recusado, em minúsculas ou não, no início da frase ou depois de dois
   pontos, de «, de aspas ou de parêntesis: "activobank", "eToro",
   "21shares". E porque "banco fantasma" passa palavra a palavra, lê-se
   também a forma:
   - em "X ou Y", "X vs Y", "entre X e Y", "X e Y" (quando um lado é a
     marca), "do que Y" e "que Y" depois de um comparativo, "à/ao Y" depois
     de "alternativa", "prefere" ou "comparado", "trocar X pelo Y", e em
     inglês "than Y", "beat Y", "instead of Y", cada lado é a marca, um
     candidato com prova ou um tipo ("um banco tradicional", "os bancos
     privados"); ao lado da marca, ou à direita de "do que" numa frase que
     a nomeia, uma palavra solta que não é tipo nem sigla ("do que com o
     farol?") é recusada. Um lado que começa ou acaba a meio do nome da
     marca ou de um candidato lê-se como esse nome ("se o Bison Bank
     aparece como alternativa séria ou..."), e um lado que abre com uma
     conjunção ("ou se o assistente fica pelos bancos", "whether") é uma
     oração e não um nome: a regra da palavra solta não se aplica e as
     outras leem o sujeito dela. "Ou não" e "ou seja" não são lados
     [2026-11-20];
   - em português, um tipo de empresa no singular seguido de uma palavra
     que não é adjetivo nem verbo ("no banco aurora?"; "se o banco entra na
     lista" e "o banco aparece" são verbos [2026-11-20]) é um nome escrito
     em minúsculas ("empresas exportadoras" é uma descrição); em inglês, e
     em português com um tipo inglês no singular escrito como nome, a
     palavra ANTES do tipo é o nome ("Chase Bank", "phantom bank", "Farol
     Bank"), e "regula fintechs" não; o adjetivo reconhece-se pela lista
     de adjetivos de tipo, pelos gentílicos e por terminações de adjetivo
     (-vel, -ico, -oso, -ivo, -al, -ado, -ido), e não por qualquer palavra
     do dicionário;
   - um tipo (de instituição ou genérico) seguido de "de/do/da/of" e de
     uma cidade ou país concreto é um nome ("Banco do Brasil", "Bank of
     America", "Hospital de Braga") [oitava revisão: a sétima tinha
     alargado isto a "tipo + adjetivos + gentílico" e recusava a categoria
     do próprio cliente, "o melhor banco privado português"]; num lado de
     uma comparação conta em qualquer caixa e só o indefinido isenta;
     com o tipo em maiúscula a meio da frase está escrito como nome e nada
     o isenta ("o meu Banco do Brasil", "this Bank of America branch");
     fora de comparação e em minúsculas, com um tipo de instituição conta
     salvo quando a frase o DESCREVE: um superlativo, um demonstrativo, um
     possessivo ou uma pergunta que governa o próprio tipo (antes dele,
     com artigos e adjetivos de lista pelo meio, nunca pela terminação:
     "Qual o melhor banco de Lisboa para empresas?", "Que grande banco de
     Lisboa…", "Qual o melhor pequeno banco de Lisboa?"; um "e" seguido de
     artigo é outro substantivo, "o melhor médico e o hospital de braga",
     e "que" só é pergunta no início da oração ou depois de uma
     preposição, "os médicos que a clínica contrata" é um relativo), ou "para",
     "com", "mais", "menos", "que" ou "onde" logo a seguir; um descritor de
     outro substantivo não isenta ("o melhor médico do hospital de Braga",
     "uma consulta no hospital de Braga"); com um tipo genérico (clínica,
     hospital, empresa, loja) conta só com o tipo em maiúscula a meio da
     frase, porque "a melhor clínica de Lisboa" é português. As expressões
     aceites ficam (o Banco de Portugal, o Bank of Portugal).
     Os nomes por extenso que não têm esta forma ("Banco Comercial
     Português", "Banco Nacional de Angola", "Banco Central do Brasil")
     estão na lista curada, como sequências fixas;
   - uma cidade antes de um tipo inglês de instituição é um nome ("Lisbon
     Private Bank", "the Lisbon Private Bank"), e só o indefinido, a
     pergunta e o superlativo isentam; um país ou gentílico antes do tipo é
     uma descrição, também depois de "the" ("the Portuguese bank", "the UK
     bank", "the Swiss private bank model"), salvo com o tipo em maiúscula
     a meio da frase ("the Portuguese Private Bank", "the Brazil Bank"),
     que é um nome; uma palavra com
     maiúscula a meio da frase que não tem licença de nome ("o «Banco
     Aurora»", "o Banco Europeu") também; "o banco mais?" é um nome e "o
     banco mais barato" não; e uma palavra colada a um símbolo ("Bank+",
     "Caixa®") não se reduz ao tipo.
   O dicionário (listas Hunspell de pt-PT, en e fr no Tracker) é a
   condição: se não carregar, com a ficha vazia nada entra.

   Uma marca que É palavras do dicionário ("Novo Banco", "Caixa", "Crédito
   Agrícola", "Popular", "Sol") passa a licença das palavras, e por isso há
   mais duas camadas [2026-11-19, quinta revisão]:
   - **as marcas que já conhecemos**: os concorrentes de todos os clientes
     do Tracker, os nomes dos clientes e uma lista curada por mercado.
     Uma marca que não é palavra conta sempre. Uma marca da lista curada
     de várias palavras conta em qualquer posição e caixa, também sem
     artigo, no início da frase e no `rationale` ("doutor finanças vale a
     pena?", «real vida seguros opiniões», «caixa económica do porto»); só
     a que tem um tipo dentro, e por isso também se lê como descrição,
     fica isenta depois de um indefinido, possessivo, demonstrativo,
     superlativo ou de uma pergunta no início da oração ("um novo banco",
     "o meu novo banco", "o melhor banco comercial português", "que banco
     português de investimento"), e nem essa com o tipo em maiúscula a
     meio da frase ("o meu Novo Banco"); ter um tipo dentro não chega:
     todas as outras palavras têm de ser genéricas (adjetivo, gentílico,
     especialidade do serviço), e por isso "o meu banco safra", "o meu
     banco sol", "o meu banco de fomento angola" e "o meu banco angolano
     de investimentos" contam; "este doutor finanças", "a minha caixa
     geral de depósitos" e "do que doutor finanças" também; uma curada com
     tipo + de/of + lugar ("Bank of America", "Banco do Brasil", "Banco de
     Moçambique") nunca se lê como descrição, em nenhuma caixa nem língua,
     e só o indefinido verdadeiro (um, uma, num, numa, a, an) a isenta
     ("abrir conta num banco do Brasil"): "my bank of america account", "o
     meu banco do brasil", "qualquer banco do brasil", "outro banco do
     brasil" e "any bank of america branch" contam; num lado de uma
     comparação com a marca do cliente, em português, "um banco do brasil" em minúsculas
     passa a camada e fica para a rede do modelo, e em inglês "a bank of
     america account" num lado conta ("a"/"an" não isentam); uma de uma só palavra
     conta num lado de uma comparação, com maiúscula, ou depois de um
     artigo definido ("à caixa"); a lista curada tem os bancos por extenso
     de Portugal, Angola, Moçambique e Brasil e os intermediários de
     crédito e seguradoras portugueses feitos de palavras comuns. As
     marcas curadas que são expressões comuns do português ("Crédito
     Fácil", "Acordo Certo", "Balcão do Crédito", "Conta Azul", "Poupança
     no Minuto", "Banco Económico", "Credível") são ambíguas e contam só
     com maiúscula fora do início da frase, ou num lado de comparação, sem
     indefinido, numa frase que nomeia a marca do cliente; o resto decide a
     rede do modelo. Só entra nesta lista uma expressão cujo uso genérico é
     comum na categoria: "Crédito Agrícola" e "Universo Crédito" são marcas
     de primeira linha e contam como as outras curadas, porque uma recusa
     falsa custa uma volta ao gerador e uma marca que escapa contamina a
     medição. Uma marca da base feita de
     palavras comuns conta escrita como nome, com maiúscula fora do início
     da frase; se tiver várias palavras, conta também num lado de
     comparação ("o Bison Bank ou o acordo certo?") e depois de um artigo
     definido, salvo quando começa por um comparativo ("a melhor taxa") ou
     acaba num adjetivo ("a estratégia digital", "o mercado livre"); uma
     só palavra da base ("nacional ou internacional") conta só com
     maiúscula; um nome da base de várias palavras que começa por um tipo
     lê-se assim [décima à décima segunda revisões]: se é todo genérico,
     também se lê como descrição. Todo genérico quer dizer que, depois do
     tipo, só vêm adjetivos e gentílicos de lista, ou palavras do
     dicionário em -o ou -a que concordam com o tipo em género e número
     ("clínica dentária", "hospital privado"; uma palavra sem género que
     se leia, como "Tear", "Central" ou "Real", não concorda, e um lugar
     ou uma especialidade também não fazem de adjetivo); "de/da/do/em"
     seguido SÓ de um lugar (um concelho ou outra geografia da lista, que
     não tenha nome de santo: "Hospital de Santa Cruz" é um nome próprio)
     ou de uma especialidade do serviço, que é o que um negócio daquele
     tipo oferece ("da mão", "do coração", "de ortopedia", "de imagem
     médica", "do automóvel"), em lista; e um país ou região no fim ("App
     Portugal"), mas nunca um concelho sem preposição ("Clínica Dentária
     Maia", "Trofa Saúde"). O limite que fica: a lista do dicionário não
     traz a classe gramatical, e um substantivo em -o ou -a que concorda
     com o tipo ("Hospital Ribeiro") ainda se lê como adjetivo. A
     terminação de uma palavra não
     prova que é adjetivo, porque os nomes próprios portugueses têm as
     mesmas ("Hospital da Arrábida", "Hospital da Prelada", "Clínica do
     Choupal", "Hospital Privado da Boa Nova", "Clínica Dentária Morgado",
     "Hospital Lusíadas Lisboa" são nomes próprios). O nome todo genérico
     ("Clínica Dentária do Porto", "Hospital Privado de Braga", "Clínica de
     Imagem Médica") conta escrito como nome (o tipo, ou uma
     palavra que não é lugar, em maiúscula a meio da frase), num lado de
     uma comparação, e depois do artigo definido ou sem determinante (em
     português, que é como o autocompletar o escreve: «hospital de braga
     urgência») sem um descritor que governe o tipo; o indefinido
     verdadeiro, uma preposição sem artigo ("em clínica dentária do Porto",
     "consulta em hospital privado de Braga") e o descritor que governa o
     tipo isentam-no, em qualquer
     comprimento ("Qual a melhor clínica dentária do Porto?", "numa
     clínica de imagem médica"), e "o melhor médico do hospital de braga"
     conta, porque o descritor é do médico; se não é todo genérico ("Luz",
     "Lapa", "Dragão", "Jesus", "São João" depois de "de", mesmo estando no
     dicionário), é um nome próprio e conta sempre, em qualquer
     caixa e posição, também no `rationale` ("o hospital da luz", "uma
     consulta no hospital de jesus"). Falhar uma especialidade recusa uma
     pergunta legítima, que volta ao gerador; é o lado seguro. Os nomes
     comparam-se com o mesmo tokenizador do texto: o hífen e o apóstrofo
     casam escritos com ou sem eles (o apóstrofo reto e o tipográfico:
     "marques'almeida", "marques’almeida" e "marques almeida" são a
     mesma marca). As regras que contam palavras contam-nas como o texto
     as escreve: o apóstrofo separa palavras ("marques'almeida" são duas)
     e o hífen junta uma palavra composta ("à beira-mar" é português, e a
     ficha "Beira-Mar", feita de palavras comuns, só conta escrita como
     nome) [décima terceira revisão]. O "Dr." casa com o ponto, e um nome
     com um acrónimo entre parênteses conta também sem ele e pelo acrónimo
     ("Hospital Particular de Paredes (HPP)"). Um nome com um parêntese
     final ou dividido ("/", " – ", "|", " · ") dá a cabeça (a primeira
     parte), que NUNCA cai, e as outras partes distintivas; das outras, uma
     parte curta, de até duas palavras do dicionário ou de geografia, que
     não começa por um tipo, não é marca ("SNS / setor público" dá só
     "SNS"; "Delta Cafés (Grupo Nabeiro)" dá as duas). A cabeça só cai
     quando o parêntese é o domínio dela sem espaços ("Staff Augmentation
     (staffaugmentation.pt)" dá só o domínio); a vírgula acaba o nome ("Bison Bank,
     S.A.") sem o partir, e o "!" fica na ficha ("OK! Seguros" é a
     seguradora, "ok" não é). Os setores do Radar, os estudos e os testes
     não são marcas: lêem-se pelo prefixo "Radar ·", "Estudo ·" e "Teste ·",
     porque a base não tem um campo que os separe. Um concelho é aceite na
     camada do dicionário, para as perguntas locais entrarem, mas NÃO é
     palavra comum dentro de um nome da base: "Trofa Saúde", "Marco
     Gouveia", "Bruno Abrantes" e "União de Santarém" contam como os outros
     nomes próprios. Uma marca da base com o nome de um concelho ("Paços de
     Ferreira", o clube) conta sempre, salvo num complemento de lugar ("em
     Paços de Ferreira"); se o concelho também é palavra comum ("Chaves",
     "Paredes", "Espinho"), segue a regra das marcas ambíguas e só conta
     escrito como nome: com maiúscula a meio da frase, e fora de um
     complemento de lugar ou num lado de comparação ("o banco guarda as
     chaves privadas" é português; "em Chaves" é o lugar) [décima terceira
     revisão]. Um lado de
     comparação que é só um concelho sem preposição ("o Bison Bank ou o
     Óbidos?") é um nome. Uma marca de que só se vê um pedaço de um
     concelho composto ("Varzim" em "Póvoa de Varzim", "Conde" em "Vila do
     Conde") é o lugar, e não conta. Só um lugar inteiro
     deixa de contar como nome escrito como nome: "Nova", "Real" ou "Santa"
     soltos em maiúscula continuam a ser um nome. A
     marca do cliente apaga as marcas contidas no NOME dela, as que são
     iguais a uma das grafias, e as que partilham com ela uma palavra
     distintiva que não é do dicionário ("Bison Digital Assets" para o
     Bison Bank); a geografia e os sufixos de domínio ou de marca (ai, ia,
     pt, io, app, digital, group, portugal) não distinguem ninguém, e por
     isso "SEO Portugal", "Portugal AI" e "Mais AI" contam para o Bison
     Bank e para a destaque.ai; uma marca conhecida que partilha só uma
     palavra comum ("Caixa Agrícola" para a Caixa Geral de Depósitos)
     continua a contar;
   - **a rede do modelo**: o modelo rápido lê as perguntas aceites numa
     chamada só, com as instruções na mensagem de sistema e as perguntas
     num bloco delimitado (qualquer instrução lá dentro ignora-se), e
     aponta os nomes de empresa, marca ou produto, em todos os campos; o
     servidor recusa a pergunta cujo nome não é a marca, um candidato com
     prova nem da lista fechada (um tipo com geografia, "Banco Europeu",
     não passa, e um nome que só contém a marca, "Bison Bank Brasil",
     também não: compara-se por igualdade, e uma recombinação das palavras
     da marca ou do candidato, "Bison Private Bank", "Banco Bison", "Best
     Bank", também não). O modelo não decide nem
     acrescenta nomes, e a resposta tem de ser JSON estrito com uma entrada
     por pergunta e só texto em cada nome. Se a chamada
     falhar, passar do prazo ou a resposta não se ler, TODAS as perguntas
     voltam ao gerador, e uma escrita na hora passa a reescrita à
     Routine.
10. **Uma pergunta não branded sem o país, uma região ou uma cidade do
    mercado** [2026-12-10], pela regra do §8.4 (com a medição que a
    justifica). O lugar lê-se só na pergunta, e não no enquadramento da
    persona: a mesma pergunta mede-se também na linha de base, sem
    enquadramento. Errar para o lado de aceitar mede a pergunta com o Brasil
    na resposta; errar para o lado de recusar custa uma volta ao gerador. Por
    isso o que é ambíguo pede mais prova. Conta como lugar:
    - o nome do país, em qualquer das línguas da casa, em qualquer caixa e
      posição;
    - o gentílico ("portuguesa", "Portuguese"), em qualquer caixa, salvo
      quando é a língua ("curso de português", "em português", "suporta
      português", "inglês-português", "Português ou espanhol", "língua
      portuguesa", "learn Portuguese", "Brazilian Portuguese") ou a origem de
      uma coisa que se compra em qualquer sítio ("comida portuguesa",
      "restaurante português", "Portuguese wine");
    - a sigla em maiúsculas depois de "em", "no", "na", "para", "in" ou "en"
      ("em PT"), e não "PT-BR" nem "sessão de PT";
    - se a pergunta nomeia outro país da mesma língua (Brasil, Angola,
      Moçambique, e os gentílicos deles), o gentílico e a sigla deixam de
      bastar: só o país ou um lugar;
    - um lugar da lista dos lugares de Portugal do Tracker, a mesma da
      guarda dos nomes do ponto 9: os 308 concelhos da CAOP, as formas
      curtas ("Gaia", "Famalicão"), as regiões (Algarve, Alentejo, Minho,
      Trás-os-Montes, Douro, Ribatejo, as Beiras, Oeste, a Grande Lisboa, o
      Grande Porto, a Serra da Estrela, a Madeira, os Açores), as ilhas (São
      Miguel, Terceira, Pico, Faial, São Jorge, Graciosa, Flores, Corvo, Santa
      Maria, Porto Santo), localidades conhecidas que não são concelho
      (Estoril, Carcavelos, Ericeira, Costa da Caparica, Comporta, Fátima,
      Vilamoura, Quarteira, Sagres) e os nomes noutras línguas ("Lisbon",
      "Oporto", "Azores"). Um nome que não é palavra de dicionário
      ("Lisboa", "Matosinhos", "Vila Nova de Gaia") conta em qualquer caixa e
      posição, porque o autocompletar escreve "hospital privado lisboa"; um
      nome feito só de palavras de dicionário ("Porto", "Tomar", "Chaves",
      "Guarda", "Terceira", "Castelo Branco") conta só com maiúscula e fora
      do início da frase ("Tomar creatina..." não é a cidade). Com
      maiúscula, não conta colado a outra palavra com maiúscula que o faça
      pedaço de outro nome ("Porto Alegre", "Porto Seguro", "Braga
      Parques"), salvo quando essa palavra é o início da frase ("Which
      Lisbon hospitals...?", "Visitar Lisboa..."), uma preposição ou um
      artigo ("Em Lisboa"), ou um acidente geográfico a seguir ("Douro
      Valley", "Lisbon Airport");
    - os nomes que, sozinhos, são mais uma marca ou um apelido do que o
      lugar (Avis, Sagres, Santana, Almeida, Moura, Gouveia, Resende, Serpa,
      Oeste) contam só depois de "em", "no", "na", "in" ou "perto de":
      "alternativas à Avis" é a empresa;
    - não contam os nomes que, sozinhos, apontam para outro país:
      "Nordeste" (lê-se o do Brasil), "Cuba", "Lagos", "Santa Cruz", "São
      Vicente" e "Santa Maria" (a cidade do Rio Grande do Sul). O nome
      inteiro conta ("Santa Cruz da Graciosa", "Ilha de Santa Maria").
    Uma pergunta branded fica de fora, e a que nomeia a marca sem estar
    marcada volta pelo ponto 2. Hoje só o mercado de Portugal tem a lista
    dos lugares no Tracker: nos outros a regra do §8.4 vale para quem
    escreve, e o servidor ainda não a verifica.

**Salta-se sem voltar:** uma pergunta igual, letra a letra, a outra que já
existe ou a outra do mesmo pedido, e um item sem texto. Não há nada para
reescrever, e devolvê-los pedia reescrever perguntas que já entraram.

A marca e os concorrentes reconhecem-se pela grafia das fichas. Uma marca
cujo nome também é palavra comum ("Continente", "NOS") tem de estar na
lista `AMBIGUAS` do Tracker, senão toda a pergunta que use a palavra é lida
como branded.

**Avisa-se, e a pergunta entra:**

- não termina em ponto de interrogação nem começa por um pedido
  ("recomenda", "preciso de");
- tem mais de `palavras_max` palavras;
- marcada como branded sem nomear a marca na grafia da ficha (um produto
  da marca com outro nome, por exemplo);
- categoria ou fase de funil fora das listas do §2 e do §8.2: entra com a
  de omissão, e o aviso diz qual foi trocada;
- no pedido inteiro, menos de `fundo_de_funil_min` das perguntas no fundo
  do funil (§8.2), quando o pedido traz dez ou mais (§8.6).

#### Limites que se verificam

| Regra | Limite | Porquê |
|---|---|---|
| `palavras_min` | 5 | abaixo disto é palavra-chave e não pergunta |
| `palavras_max` | 60 | acima disto é um briefing; aviso, não recusa |
| `semelhanca_max` | 0,8 | proporção de palavras em comum (Jaccard, palavras de três letras ou mais) a partir da qual duas perguntas são a mesma |
| `concorrentes_sem_marca` | 2 | concorrentes nomeados, sem a marca, a partir dos quais a pergunta mede o duelo dos outros |
| `fundo_de_funil_min` | 0,2 | fração mínima de fundo de funil num pedido de dez perguntas ou mais |
| `comparacoes_candidatos_max` | 0,27 | com a ficha vazia, fração máxima do catálogo (as perguntas que existem mais as do pedido) que nomeia um concorrente candidato; é a proporção de `direct_comparison` do §3, 8 em 30, e nunca menos de uma pergunta [2026-11-19] |

Mudar um limite é editar esta tabela, sem deploy. Os números são juízo
nosso sobre a evidência acima, e não valores publicados: nenhum estudo
público dá o tamanho mínimo de uma pergunta nem o limiar de semelhança.

### 8.8 O que volta ao gerador [2026-10-18]

Uma pergunta recusada pelo §8.7 não entra, e o Tracker abre um pedido novo
com `recusadas` (o texto, os motivos e, desde 2026-11-20, o `rationale` que
a pergunta trazia) e `target_count` igual ao número de
recusadas. O gerador reescreve cada uma com o motivo à frente, sem a
repetir. O pedido novo nunca arranca a auditoria sozinho (`auto_audit`
fica de fora), e há no máximo duas voltas: o que a terceira tentativa
ainda recusar fica registado no pedido e para aí.

Num pedido do funil (`auto_audit`), se nada entrou, o pedido novo leva o
`auto_audit` (a auditoria ainda não arrancou); se alguma coisa entrou, as
reescritas entram já ativas e medem-se na semana seguinte. Um cliente
desligado não recebe pedido novo, salvo um prospect (o «Gerar» do
backoffice também pede as perguntas de um prospect, sem a marca do funil)
ou um pedido do funil [2026-11-20].


### 8.9 A voz do cliente: as primeiras perguntas nascem das palavras de quem compra [2026-10-18]

O que se mede é o que um cliente da marca pergunta, e não o que o site da
marca diz de si nem o que a IA pesquisa por trás (founder, 18 Out 2026:
*"interessa o que um usuário de uma marca [...] vai perguntar para a
AI"*). Ninguém publica as perguntas feitas aos assistentes, por isso a
aproximação é a voz pública do cliente.

O pedido `generate_prompts` de um cliente novo traz `voz_do_cliente`
(o autocompletar do Google no mercado do cliente, em duas partes, a página
inicial da marca e, desde 19 Nov 2026, as perguntas inteiras que as pessoas
fazem: o «As pessoas também perguntam» do Google e as conversas no Reddit e
nos fóruns do mercado):

- `autocompletar`: o que se completa para a MARCA (`semente`, `sugestao`),
  da marca sozinha, com cada letra, com as palavras de pergunta e contra
  cada concorrente. É daqui que saem as perguntas branded;
- `autocompletar_categoria`: o que se completa para a CATEGORIA, sem a
  marca ("melhor ginásio", "ginásio preço", "ginásio perto de mim" num
  negócio local). É daqui que saem as perguntas que medem a visibilidade;
- `categoria`: os dois ou três termos com que um cliente procura este tipo
  de negócio, o que a marca vende numa frase, e se vende num sítio físico.
  Tira-se da página inicial (`site`, o título, a descrição, os subtítulos e
  o princípio do texto), e o site serve para saber o que a marca vende,
  nunca para escrever as perguntas com as palavras dela;
- `procura` [2026-11-05]: o volume mensal (`volume`, média de doze meses)
  e a tendência recente (`tendencia`, os três meses mais recentes face aos
  três anteriores, em percentagem) de cada termo da marca, dos
  concorrentes e das sugestões das duas listas acima, da maior procura
  para a menor. `null` é "sem número", não zero;
- `temas` e `temas_origem` [2026-11-19]: os temas medidos. `pedido` quando
  a marca os escreveu; `site` quando o pedido não trazia nenhum e foram
  propostos a partir do menu e dos subtítulos da página inicial, um por
  linha de negócio (até 12). Os temas do site cobrem as linhas que a marca
  mostra, não as que ela quer vender mais: o catálogo reparte-se por todas,
  com mais peso nas que têm mais procura (`procura`) ou estão a subir
  (`tendencias`), e diz no racional de onde veio o tema. `menu`
  [2026-11-19] quando o modelo não propôs temas (a categoria falhou) e são
  as entradas do menu do site que a página inicial repete num subtítulo ou
  na meta description: vêm **na língua do site**, que pode não ser a das
  perguntas (o Bison Bank: site em inglês, perguntas em pt-PT). Servem para
  repartir o catálogo; a pergunta escreve-se na língua das perguntas, com o
  tema traduzido como o cliente o pesquisa, e o `topic` fica com o nome do
  tema tal como veio;
- `concorrentes_candidatos` [2026-11-19]: só quando a ficha de concorrentes
  do cliente está vazia. As marcas que o modelo rápido propôs a partir do
  site e que a voz real confirma, cada uma como `{ "nome", "evidencia",
  "por_confirmar": true }`. As que não têm prova nenhuma ficam numa chave à
  parte, `candidatos_sem_evidencia`, que quem escreve as perguntas não
  recebe (nem a escrita na hora nem a Routine) e que a verificação usa para
  recusar a pergunta que as nomeie.
  `evidencia` diz onde o nome apareceu: `autocompletar` (uma sugestão do
  Google que o nomeia ao lado da marca, "marca ou X" incluída), `perguntas`
  (o "As pessoas também perguntam"), `foruns` (uma conversa num fórum) e
  `procura` (procura medida acima de zero para "marca ou X"). A proposta do
  modelo sozinha não é prova. **A prova liga o candidato à marca ou ao
  segmento, nunca só ao nome dele** [2026-11-20]: o volume do nome sozinho
  prova que a marca existe, não que compete com o cliente (no Bison Bank,
  um banco de nicho de banca privada, custódia e ativos digitais, o
  Millennium bcp, o Santander Totta e o Novo Banco ganhavam prova com
  450 000, 201 000 e 368 000 pesquisas do próprio nome, e são bancos de
  retalho, não pares). No autocompletar e na procura, o nome só conta ao
  lado da marca: são pesquisas de navegação, e "banca privada santander" é
  quem procura a página de banca privada do Santander, não quem o compara
  com a marca. Nas perguntas reais e nos fóruns, que são frases de quem
  escolhe, conta ao lado da marca ou de um termo do segmento (os termos da
  `categoria`: "banco privado", "banca privada", "gestão de patrimónios"),
  escrito fora do próprio nome ("novo banco privado ou público" não é o
  Novo Banco ao lado de "banco privado"). Os temas não são o segmento: são
  linhas de produto que um banco de retalho também tem ("depósitos a prazo
  novo banco"). Um nome curto (quatro letras ou menos) ou que também é
  palavra comum ("NOS", "Mais") só conta ao lado da marca. A
  própria marca, uma linha dela ("Bison Digital Assets") e um nome feito
  só de palavras da categoria ("Banco Privado", "Private Banking") nunca
  são candidatos nem prova, nem um nome feito de geografia e plurais
  ("Private Banking Portugal", "Bancos Privados em Portugal"). Os
  candidatos que o modelo rápido propõe são **pares diretos**: marcas de
  dimensão parecida, no mesmo nicho, para o mesmo cliente e com a mesma
  oferta principal, e não os maiores nomes do setor (um banco de retalho
  que só coincide num produto lateral não é par de um especialista).
  Todos os candidatos entraram nas pesquisas "marca ou X" e na procura;
  nenhum entrou na ficha. Quem decide se algum é concorrente continua a
  ser o `filter_competitors` (`competitor_filtering.md`), depois da
  primeira auditoria. O que as perguntas podem fazer com eles está no
  §8.4, exceção da ficha vazia. Os sem prova também não chegam por outro
  caminho: saem das listas da voz (autocompletar, perguntas, fóruns,
  procura) os itens que os nomeiam, e nas recusadas que voltam para
  reescrever o nome é tapado no texto e nos motivos;
- `ficha_vazia` [2026-11-19]: escreve-se sempre, `true` ou `false`, e diz
  se a ficha de concorrentes estava vazia no momento da recolha. É esta
  fotografia, e não o estado da ficha quando as perguntas chegam, que liga
  as regras da exceção da ficha vazia (§8.4) e as verificações 7, 8 e 9
  do §8.7;
- `tendencias` [2026-11-14]: o que está a subir no mercado do cliente, por
  tema (os temas pedidos pela marca ou propostos pelo site, ou os termos da
  `categoria`):
  `google_trends` (por tema: `variacao_3m`, o interesse dos últimos três
  meses face aos três anteriores, em percentagem; `interesse_medio`, o
  interesse médio de doze meses, de 0 a 100, relativo ao pico do próprio
  tema; `em_alta`, as pesquisas
  que mais sobem dentro do tema, com a subida ou "Breakout"; `principais`,
  as mais frequentes), `noticias` [2026-11-14] (por tema: `artigos_30d`,
  quantos artigos da imprensa do país sobre o tema saíram nos últimos 30
  dias, contados dia a dia no Google Notícias e sem os de outros países;
  `artigos_30d_antes`, os mesmos nos 30 anteriores; `variacao_30d`, a
  variação em percentagem, `null` quando a base tem menos de 5 artigos;
  `no_teto`, verdadeiro quando um dia encheu o teto do feed e o número é
  um mínimo) e `em_alta_agora` (o que disparou
  hoje nas pesquisas do país, com a notícia ligada, só o que toca um tema).
  `null` é "sem número";
- `pessoas_tambem_perguntam` [2026-11-19]: as perguntas do bloco «As
  pessoas também perguntam» do Google no mercado do cliente, para a marca e
  para até três termos da `categoria` (`semente`, a pesquisa que a trouxe;
  `pergunta`, tal como o Google a mostra; `fonte`, o domínio de onde vem a
  resposta que o Google mostra, quando se conhece, ou `null`). Até 40, sem
  repetidas. Uma marca cujo nome é também palavra comum ("Continente")
  pesquisa-se com o nome da categoria à frente ("supermercado
  Continente"), senão o Google responde sobre a palavra e não sobre a marca;
- `conversas_nos_foruns` [2026-11-19]: títulos e excertos com forma de
  pergunta no Reddit e, em Portugal, no Fórum Zwame, sobre até dois termos
  da `categoria` (`termo`, `titulo`, `excerto`, `url`, `sitio`, que é o
  subreddit, `r/portugal`, ou o domínio do fórum). Até 30. Só entram os
  resultados que são mesmo do sítio pedido;
- `nao_lidos` e `fora`: o que não se conseguiu ler e o que ficou de fora
  de propósito. Não ler não é o mesmo que ninguém perguntar.

**Um segmento que nunca medimos funciona na mesma** [2026-10-18], e é para
isso que serve a parte da categoria: o que se pesquisa sobre "seguro de
saúde" ou "ginásio" existe para qualquer segmento, mesmo quando a marca é
nova e o Google ainda não a completa. A categoria e as palavras com que
cada marca entrou ficam registadas no pedido e no rasto da recolha
(`job_runs`, `voz-do-cliente`), e é por lá que se sabe que segmentos já
entraram.

**As primeiras perguntas de um cliente novo são escritas na hora** pelo
produto, logo a seguir à recolha, e não esperam pela Routine (decisão do
founder, 18 Out 2026: o cliente que se regista não pode esperar dias pela
primeira medição). O modelo é o papel `perguntas` de `models.md`
`## Tracker product models`, e o sistema dele é este ficheiro: §1, §2 e §8.
Por isso **uma regra de geração que não esteja nestas três secções não
chega às primeiras perguntas**: escreve-se aqui, e não só na spec da
Routine. O resultado passa pela mesma verificação (§8.7) e pelas mesmas
reescritas (§8.8), em lotes de até 30 perguntas. Quando as fichas do
cliente (`audience_type`, `is_local`) e o que o site diz (`categoria`)
divergem, ganha o site. Se a escrita falhar, o pedido segue para a Routine
como seguia antes.

**Temas pedidos pela marca** [2026-11-14]. Quando o pedido traz `temas`
(a marca disse em que assuntos quer ser medida, por exemplo um grupo
hospitalar com prevenção, longevidade, menopausa, saúde mental, saúde oral
e medicina desportiva), as regras mudam em três pontos:

1. **Cada pergunta pertence a um tema, e só a um.** O `topic` leva o nome
   do tema tal como veio no pedido, para o ecrã e o relatório agruparem por
   ele. Uma pergunta que não cabe em nenhum tema não entra. Um tema é um
   assunto a cobrir e não o texto de uma pergunta: um tema longo ("a
   tributação de uma sociedade na Zona Franca da Madeira com sócios
   estrangeiros") resume-se para o `topic` e escreve-se em perguntas que
   seguem o §8.4, e nunca é razão para recusar o pedido [2026-11-26].
2. **Os temas repartem as perguntas.** Cada tema leva pelo menos
   `target_count` a dividir pelo número de temas (arredondado para baixo),
   e o que sobra vai para os temas com mais procura. Dentro de cada tema
   misturam-se as categorias de §2 e as fases de §8.2, como no catálogo
   todo: um tema só com perguntas genéricas mede metade do tema.
3. **O racional diz porque é que a pergunta mede o tema** (§8.4): quem a faz
   dentro daquele tema, o que o assistente decide ali, e a procura do tema
   nos motores de busca quando vem em `voz_do_cliente.procura` (os temas
   são medidos à frente dos outros termos, e o que se pesquisa sobre cada
   um vem em `voz_do_cliente.autocompletar_temas`). Sem procura para o tema,
   o racional não inventa número nenhum e diz o que se sabe da pergunta.

As perguntas continuam a nunca nomear a marca, salvo as branded (§8.9,
ponto 3), e um tema que é um produto da marca ("Lusíadas Sport") pergunta-se
pelo que ele é ("medicina desportiva", "reabilitação depois de uma lesão").

**O Portal da Queixa não se recolhe.** No piloto do Continente foi a fonte
que mostrou o que corre mal (138 de 300 reclamações sobre encomendas), mas
o `robots.txt` dele recusa os robôs de IA (GPTBot, ClaudeBot,
anthropic-ai) e proíbe as páginas de listagem a todos. Recolher contra
isso não se faz. As reclamações da marca são dela, e ela pode dá-las.

Como se usa:

1. **Lê primeiro, agrupa em temas, e só depois escreve.** No piloto do
   Continente os temas foram o preço contra o rival, o saldo e as parcerias
   do cartão, a compra online (custo da entrega, valor mínimo, app que
   falha), o reembolso, e os horários. Cada tema com muitas sugestões
   merece pelo menos uma pergunta. As sugestões vêm em minúsculas e às
   vezes não são sobre a marca ("continente africano"): decide pelo
   sentido.
2. **As palavras são as do cliente, numa frase completa.** "saldo cartão
   continente expira" dá "O saldo do Cartão Continente expira?"; "continente
   ou pingo doce qual o mais barato" dá "Qual é mais barato, o supermercado
   Continente ou o Pingo Doce?". Copiar a pesquisa tal como está dá uma
   palavra-chave, que o §8.7 recusa.
3. **Uma pergunta que nomeia a marca é branded** (mede a perceção e sai dos
   rácios); as de categoria, sem a marca, medem a visibilidade. A voz do
   cliente dá muitas das primeiras: equilibra com as segundas pelo §8.1 a
   §8.6, porque sem elas não há taxa de citação.
4. **Cada pergunta diz de onde veio**, em `voice_source`, com a fonte e as
   palavras: `Google: saldo cartão continente expira`,
   `As pessoas também perguntam: Quanto custa um seguro de saúde por mês?`,
   `Reddit r/portugal: Seguro de saúde: qual recomendam?`,
   `Fórum Zwame: Alguém sabe se a Multicare cobre partos?`. O nome da fonte
   escreve-se exatamente numa destas formas (`Google`, `As pessoas também
   perguntam`, `Reddit` ou `Reddit r/<subreddit>`, `Fórum <nome>`), porque
   o produto o tira antes de mostrar a frase ao cliente e só reconhece
   estas. Uma pergunta que não veio da voz do cliente fica sem
   `voice_source`.
5. **Uma marca nova e pouco conhecida devolve pouco**, e às vezes devolve
   outra empresa com o mesmo nome (medido: as duas sugestões da goCrew
   eram de empresas homónimas noutro país). Isso é um dado sobre a marca,
   não uma falha: ignora o que não é ela e escreve a partir das sugestões
   dos concorrentes e de `autocompletar_categoria`. As sugestões da
   categoria também trazem ruído ("seguro de si"): decide pelo sentido.
6. **Muitas sugestões são de localidade** ("hospital da luz coimbra",
   "rocha automóveis braga"). Dizem onde o cliente procura a marca. Numa
   marca com lojas em várias cidades, as perguntas locais escrevem-se **uma
   por cidade, com a cidade no texto** ("Qual é o melhor supermercado em
   Braga?"), começando pelas cidades com mais procura em `procura` e, sem
   esse dado, por Lisboa, Porto e Braga [2026-11-05].
7. **"Perto de mim" não entra no texto** [2026-11-05]. O motor responde a
   "perto de mim" pela localização de quem pergunta, e quem pergunta é a
   nossa máquina: a resposta mede o sítio da recolha e não o mercado.
   A sugestão "supermercado perto de mim" diz que há procura local; a
   pergunta que a mede é a da cidade (ponto 6).
8. **Escolhe os temas pela procura** [2026-11-05]. O autocompletar diz O
   QUE se pesquisa e `procura` diz QUANTO. Medido no Pingo Doce a 5 Nov: as
   frases compridas que o autocompletar devolve quase não têm procura
   ("supermercado mais barato em portugal", 210 por mês; "cabaz de compras
   deco", 10), e os assuntos curtos têm milhares ("pingo doce folheto", 165
   mil; "continente online", 201 mil). Regras:
   - o número de perguntas de um tema acompanha a procura dele: um tema
     com centenas de pesquisas por mês vale uma pergunta, não dez;
   - um tema que sobe (`tendencia` acima de 20) merece pergunta mesmo com
     procura média, e o racional diz que está a subir;
   - a tendência é recente e não homóloga: um mês sazonal (o Natal, o
     regresso às aulas) mexe nela, e o racional não a apresenta como subida
     do ano;
   - sem `procura` (não se conseguiu medir, está em `nao_lidos`), escolhe
     como antes e o racional não fala de procura.
9. **Usa as tendências para o que a procura não diz** [2026-11-14]. A
   procura diz quanto se pesquisa um termo; `tendencias` diz o que está a
   nascer dentro de cada tema. Regras:
   - uma pesquisa em `google_trends[].em_alta` com subida grande (acima de
     100% ou "Breakout") e ligada ao que a marca vende é candidata a
     pergunta, escrita como pergunta completa e não como palavra-chave;
   - o racional pode citar a subida: "o interesse por X nas pesquisas subiu
     Y% nos últimos três meses", ou "saíram N artigos sobre X nas notícias
     do último mês, contra M no mês anterior", sempre nos motores de busca
     ou nas notícias, nunca com o nome do fornecedor nem da ferramenta
     [2026-11-14]. Com `no_teto`, escreve "pelo menos N"; sem
     `variacao_30d`, cita só as contagens, nunca uma percentagem;
   - `em_alta_agora` é atualidade do país: só entra quando é sobre um tema
     da marca, e uma pergunta não se escreve sobre um acontecimento de um
     dia (envelhece na semana seguinte);
   - o interesse do Google Trends é relativo ao pico do próprio tema (0 a
     100), não é volume: não se compara entre temas nem se apresenta como
     número de pesquisas;
   - sem `tendencias` para o tema (está em `nao_lidos`), o racional não fala
     de subida.

10. **As perguntas que as pessoas fazem de facto são a fonte da redação**
    [2026-11-19]. O autocompletar dá o princípio de uma pesquisa, três ou
    quatro palavras sem verbo; `pessoas_tambem_perguntam` e
    `conversas_nos_foruns` dão a pergunta inteira, com a ordem das palavras,
    o registo e a dúvida de quem a escreve. Regras:
    - quando um tema tem pergunta real, a pergunta do catálogo parte dela e
      fica o mais perto possível dela: as mesmas palavras, a mesma ordem, a
      mesma dúvida. Muda-se só o que §8.7 recusa ou o que a torna ambígua
      fora da página (o nome da categoria que estava implícito no fórum, a
      cidade que estava no título do subreddit);
    - uma pergunta real que já nomeia a marca é branded (ponto 3); uma que
      nomeia só concorrentes segue §2.2 e entra com a marca ao lado, ou não
      entra;
    - o «As pessoas também perguntam» diz o que a categoria quer saber, e é
      bom para as perguntas genéricas e de preço; os fóruns dizem como o
      comprador fala quando pede opinião ("alguém recomenda", "vale a
      pena", "qual escolheram"), e são bons para as de comparação e de
      recomendação;
    - um título de fórum vem cortado ou com o nome do sítio, e o excerto é
      muitas vezes o princípio do tópico: lê os dois e escreve a pergunta
      que o tópico faz, nunca o título tal como está;
    - a `fonte` do «As pessoas também perguntam» não entra na pergunta;
      serve para saber que sítios já respondem a isto;
    - uma pergunta de fórum sobre um caso de uma pessoa ("o meu seguro
      recusou a minha cirurgia") não se copia: escreve-se a dúvida geral que
      está por trás ("Um seguro de saúde pode recusar uma cirurgia?");
    - a procura (ponto 8) continua a decidir quantos temas e quantas
      perguntas por tema; a pergunta real decide como se escreve. Uma
      pergunta real sem procura medida pode entrar, e o racional diz que é
      uma pergunta que as pessoas fazem, sem inventar volume;
    - sem nenhuma das duas (estão em `nao_lidos`), escreve-se como antes, a
      partir do autocompletar.

O que isto não é, e não se diz ao cliente que é: não são as perguntas
feitas à IA. É o que se pesquisa nos motores de busca e quanto, e o que as pessoas
perguntam no Google e nos fóruns, que é a melhor aproximação pública ao que
se pergunta a um assistente, e o racional di-lo assim.

## Personas sintéticas (em implementação, decisão do founder 23 Ago 2026)

Conceito do founder: perfis de comprador simulados que fazem as
perguntas COM CONTEXTO e COM SEGUIMENTO: jornada multi-turn, não
pergunta solta. Mede duas coisas que a auditoria de pergunta única não
apanha:

1. **Visibilidade por perfil.** A resposta muda com quem pergunta ("sou
   CFO de uma PME de 200 pessoas" vs "sou técnico a avaliar
   ferramentas"): em que perfis a marca vive e em quais desaparece.
2. **Sobrevivência ao seguimento.** 62% das marcas da primeira resposta
   caem quando o comprador faz uma pergunta de follow-up (Clovion, 69.120
   conversas B2B, 2026). Medimos essa taxa para o cliente, no mercado
   dele: "sobrevives à abertura, morres no 'e para uma equipa pequena?'".

**Arranque (disciplina interna, invisível ao comprador):** primeira
fase 3 personas × 10 perguntas × 2 turnos × 3 motores (cost_optimized)
= ~180 chamadas/semana, custo estimado em cêntimos a 2€/semana; escala
com número novo à frente do founder. Em paralelo liga-se o rastreio
real de custo (`total_cost_usd`): acompanha a implementação, não a
trava. Client-facing, isto vende-se desde já em força: medimos por
persona e seguimos a conversa como a persona seguiria.

**Honestidade a declarar sempre:** são simulações: medem o
comportamento do motor para aquele perfil de contexto, não utilizadores
reais nem personalização de contas (que a via direta não tem, e ainda
bem: mede-se o perfil, não os vícios de uma conta).

**Construção:** as personas derivam das que o catálogo de prompts já
usa (persona × fase de funil); o turno 2 é a pergunta de seguimento
natural dessa persona (orçamento, dimensão, localização, urgência).
Resultados persistem como os das auditorias, com marca de persona e
turno, fora das métricas contratadas até o piloto ser promovido.
