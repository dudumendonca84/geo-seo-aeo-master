# Source intelligence: o que os motores citam, medido por nós

Referência do `geo-seo-aeo-master`. Evidência empírica semanal, extraída das
auditorias reais do Visibility Tracker: que tipos de fonte cada motor cita,
como isso varia por categoria de pergunta, e o que se mantém estável semana
a semana. É o complemento medido dos `engine_playbooks.md` - os playbooks
dizem o método; este ficheiro diz o que as NOSSAS medições mostram.

**Quem escreve:** a Routine do cérebro do Tracker, uma vez por semana,
depois de processar as auditorias (spec na secção C de
`routines/tracker-brain.md` do repo destaque-ai-tracker). Entra no main via
`routine-automerge` (commit `audit: source-intel YYYY-MM-DD`).

**Regras:**

- Entrada nova no TOPO, datada. Números com denominadores.
- **Privacidade:** este ficheiro é público. Nunca nomear clientes nem
  números de citação de um cliente. Domínios de terceiros citados pelos
  motores são observação dos motores e podem ficar; o domínio de um cliente
  escreve-se "site próprio do cliente". Agregar por tipo de fonte quando a
  categoria sozinha identificasse o cliente.
- **Promoção a playbook:** padrão estável em 2+ semanas seguidas pode ser
  proposto como edição ao bloco do motor em `engine_playbooks.md` (regra
  das duas auditorias), com registo no `methodology-changelog.md` e
  `validate-skill-tables.mjs` verde. Uma semana só fica aqui como
  observação datada.
- A reconciliação semanal do self-audit (ponto 6b) lê também este ficheiro:
  observação daqui que contradiga um playbook conta como evidência interna.
- Truncar para as últimas 12 semanas; antes de truncar, confirmar que o
  durável foi promovido ou registado.

## A medida mudou de forma a 5 de Setembro de 2026

Até aqui, uma "fonte citada" era o que cada adapter conseguisse apanhar, e
isso NÃO era a mesma coisa em motores diferentes: o Claude e o Gemini
gravavam a lista de resultados da pesquisa, o ChatGPT e o Grok gravavam as
referências do texto. O mesmo nome de coluna para duas medidas opostas, e
quem comparasse motores comparava coisas diferentes.

Passaram a ser três medidas separadas, e a distinção entre as duas
primeiras é a coisa mais accionável que esta metodologia produz.

| Medida | O que é | Para que serve |
|---|---|---|
| **Lida** | a pesquisa devolveu-a ao motor | a marca **existe** para o motor |
| **Citada** | a resposta usou-a | a marca **convenceu** o motor |
| **Consulta** | como o motor reescreveu a pergunta | explica as duas de cima |

**Lida e não citada é um diagnóstico, não uma ausência.** Uma página que
esteve nos resultados e não foi usada foi encontrada e preterida: o
problema é autoridade ou é conteúdo que não responde, e não indexação.
Dizer "não aparece" a quem está nessa lista manda fazer o trabalho
errado.

**O que cada fornecedor dá**, medido a 5 de Setembro de 2026 contra as
APIs reais, e não a partir de documentação:

| Motor | Consulta | Lidas | Citadas |
|---|---|---|---|
| ChatGPT | sim | sim, com `include: web_search_call.action.sources` | sim |
| Grok | sim | sim, em `action.sources` | sim |
| Gemini | sim, `webSearchQueries` | sim, `groundingChunks` | sim, `groundingSupports` |
| Claude | sim | sim | derivadas das ligações do texto |
| Perplexity | não expõe | sim, `search_results` | sim, `citations` |
| DeepSeek | não pesquisa |: |: |
| Mistral | pesquisa, com tecto de 20/dia |: |: |
| Google AIO, AI Mode, Copilot | a consulta é nossa | não expõem | sim |

Duas notas que evitam conclusões erradas sobre os motores:

**O Claude chama a pesquisa de dentro de código.** Escreve um programa
Python com `await web_search(...)`, lê os resultados como dados e depois
redige. O mecanismo de citação da API não se aplica a isso, e por isso as
citadas derivam-se das ligações que ele escreve no texto, em markdown. Não
é inferência sobre o modelo: é o que está na resposta.

**O país de quem pergunta tem de ser declarado.** A ferramenta de pesquisa
da OpenAI assume `country: "US"` quando ninguém diz o contrário, e nós não
dizíamos. Uma pergunta portuguesa era pesquisada em inglês por causa
disso, e a leitura fácil ("o motor traduz") era falsa: a causa estava na
chamada. Antes de atribuir comportamento de língua a um motor, confirmar
que a chamada declara o mercado.

## A consulta interna é o mapa de associações do motor (7 Set 2026)

Entre a pergunta do utilizador e a resposta há um passo que não se vê: o
modelo reescreve a pergunta em consultas suas. Medi-lo muda o diagnóstico,
porque é a única parte da cadeia que mostra o que o motor **já pensava**
antes de ir ver.

Medido na destaque.ai, 7 de Setembro de 2026, motor Gemini, pergunta "que
consultora de GEO em Portugal tem casos de sucesso comprovados": nove
consultas, e seis nomeiam uma marca.

```
"UniK SEO" "GEO" case study OR "caso de estudo" OR "sucesso"
"Latigid" "GEO" caso de sucesso OR "sucesso"
"Marco Gouveia" "GEO" caso de sucesso OR "sucesso"
"destaque.ai" GEO Portugal
"Which Agencies in Portugal Help Brands Appear in ChatGPT Answers" "Index Lab"
consultora GEO Portugal
```

**Ser procurado pelo nome é uma métrica diferente de ser citado, e vem
antes dela.** O motor tem uma lista de candidatos antes de pesquisar. Quem
está nela é verificado; quem não está não pode ser encontrado, por melhor
que a página esteja. As duas falhas pedem trabalho oposto:

| O que se mede | O que falta | O que fazer |
|---|---|---|
| não é procurado pelo nome | notoriedade | ser nomeado onde o motor lê: imprensa, comunidade, terceiros |
| é procurado e não é citado | prova | página que responda à pergunta, e terceiros que confirmem |

**Segunda leitura: a desambiguação falha, e mede-se.** Para "quanto custa
uma auditoria GEO", duas das seis consultas do Gemini foram `"auditoria
geotecnica" preco` e `quanto custa "auditoria de barragem"`. Um terço do
orçamento de pesquisa gasto em engenharia civil. Quando o nome da
categoria colide com outro sentido, a correção é de posicionamento (colar
o termo à categoria em texto que o motor leia) e nunca de SEO técnico.

**Terceira: o mercado escorrega.** `AI search optimization agency Portugal
Brazil` numa pergunta portuguesa. É assim que um concorrente de outro país
entra numa medição nacional sem ninguém dar por isso.

**Quem expõe as consultas.** OpenAI (Responses API, `action.query`),
Google (`webSearchQueries`) e xAI. O Claude expõe-as quando pesquisa
diretamente e não quando pesquisa de dentro do `code_execution`.
Perplexity, Mistral, DeepSeek e as superfícies do Google não as devolvem:
**campo vazio não é "não pesquisou"**.

O que é contagem (que marcas aparecem, que termos se repetem) faz-se em
código. O que é juízo (esta associação está errada, esta adjacência vale a
pena reclamar) é leitura humana, ou da Routine com este ficheiro na mão.

## A fonte não é da categoria: é de quem pergunta (7 Set 2026)

Uma medição de fontes que junta todas as perguntas da semana responde à
pergunta errada. A categoria não lê: lêem pessoas, e a pesquisa que o
motor formula depende de quem está do outro lado.

Medido na destaque.ai, semana de 7 de Setembro de 2026, 134 perguntas
repartidas por quatro personas, modo com pesquisa:

| Persona | Domínios distintos | Ligações |
|---|---|---|
| Comprador | 971 | 2219 |
| CMO | 393 | 723 |
| Decisor técnico | 390 | 739 |
| CEO/fundador | 343 | 572 |

O número que importa não é o tamanho de cada lista: é a **sobreposição
entre elas**. Um domínio que aparece numa persona e em mais nenhuma é uma
porta para essa pessoa, e o conteúdo que a abre não é o mesmo que abre as
outras. É o argumento mais concreto que este método tem contra escrever
"para a categoria".

**A consequência para um plano de ação.** Uma ação sem persona diz
"publica sobre X". Com persona diz "publica sobre X para o decisor
técnico, que é quem lê o domínio onde a categoria aparece e a marca não".
A segunda tem destinatário, e por isso tem tom, canal, formato e um sítio
onde ser distribuída.

**Duas cautelas, e as duas são de honestidade.**

- **Uma persona só não se reparte.** Um negócio local mede-se todo com
  "cliente local": repartir daria a lista geral com outro título, e tudo
  apareceria como exclusivo. Nesse caso a vista não existe, e diz-se.
- **Pergunta sem persona não é uma persona chamada "geral".** Fica de
  fora da contagem. Metê-la como grupo inflacionaria a exclusividade de
  todos os outros.

A mesma conta serve para repartir por motor, e é a mesma implementação
(`agruparFontes`, no executor). Duas contas para a mesma pergunta acabam
sempre com dois números no mesmo ecrã.

## Semanas

<!-- A Routine acrescenta aqui: ## YYYY-MM-DD, um bloco por motor com
     tipos de fonte dominantes, mudanças vs semana anterior, e
     confirmações/contradições dos playbooks. -->

## 2026-12-07 (todas as auditorias analisadas da semana: marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, recolhidas no browser, das semanas de 30 Nov e 7
Dez. Entre 209 e 316 respostas por motor na semana de 7 Dez. Densidade em
domínios DISTINTOS por resposta, como nas entradas anteriores. Os
domínios do aviso de cookies (`onetrust.com`, `cookiepedia.co.uk`) e a
atribuição do mapa (`mapbox.com`) ficam fora.

**Os números de 30 Nov não são os da entrada anterior.** Depois de ela
ser escrita foram analisadas mais auditorias dessa semana (de 214 a 249
respostas por motor passou a 253 a 319), e a semana foi recontada sobre a
base de hoje. E a composição da amostra mudou entre as duas semanas: duas
marcas medidas a 30 Nov não estão a 7 Dez e entra outra, de outro setor.
O que se segue compara a mesma regra de contagem, não as mesmas marcas.

### Densidade de fontes por resposta (domínios distintos)

| Motor | 30 Nov | 7 Dez | Só as citadas, 7 Dez | Sem fonte nenhuma, 7 Dez |
|---|---|---|---|---|
| Grok (aplicação) | 38,0 | 38,5 | 0,4 | 2 de 316 |
| Meta AI | 15,2 | 14,8 | 0,2 | 38 de 316 |
| Claude (aplicação) | 12,2 | 11,1 | 2,9 | 75 de 316 |
| Mistral (aplicação) | 22,7 | 8,5 | 3,6 | 46 de 316 |
| Copilot no Bing (aplicação) | 9,5 | 8,5 | 3,1 | 0 de 209 |
| ChatGPT (aplicação) | 8,4 | 8,4 | 4,0 | 36 de 316 |
| DeepSeek (aplicação) | 8,1 | 7,9 | 7,2 | 3 de 285 |
| AI Mode (página) | 6,9 | 7,3 | 7,3 | 55 de 316 |
| Perplexity (aplicação) | 5,8 | 7,1 | 5,0 | 0 de 316 |
| AI Overviews (página) | 7,1 | 7,0 | 7,0 | 43 de 301 |
| Copilot (aplicação) | 6,1 | 6,1 | 2,8 | 31 de 316 |
| Gemini (aplicação) | 4,2 | 4,4 | 3,2 | 55 de 316 |

**Mistral cai de 22,7 para 8,5 domínios por resposta, e o degrau é de
um dia para o outro.** Itens de fonte por resposta, por dia de recolha:
34,2 a 24 Nov e 28,1 a 25 Nov; 9,0 a 30 Nov, 9,6 a 2 Dez, 8,4 a 4 Dez.
Caem as lidas (27,4 para 5,7) e as citadas (6,8 para 3,9), e as
respostas encurtam (2768 para cerca de 2000 caracteres). O degrau
coincide com a troca da versão da extensão de recolha entre 25 e 30 Nov.
A hipótese mais provável é a leitura da página e não o motor; até ser
confirmada, a série do Mistral não se compara através dessa data. O
`apnews.com`, que a 30 Nov era lido em 37 respostas e só pelo Mistral,
desaparece da lista com a mesma mudança.

**Copilot no Bing: sem bloco do Copilot em 107 de 316 pesquisas**, contra
25 de 319 a 30 Nov. Por isso a base do motor desce para 209. A ausência
do bloco é dado e não falha, mas uma subida desta ordem numa semana é para
vigiar.

**As fontes brasileiras no Copilot no Bing recuam para metade.**
Respostas com um `.br` entre as citadas: 67 a 30 Nov, 29 a 7 Dez. Não
desaparecem, o que mantém em aberto a leitura da semana passada (a
localização da sessão do Bing, e não uma escolha do motor). Nos outros
motores a fatia mexe pouco: o Claude lê `.br` em 100 respostas e cita em
5, o Grok lê em 151 e cita em 1.

**Perplexity sobe de 5,8 para 7,1** pelas lidas: respostas com fontes
marcadas como só lidas passam de 39 para 64. As citadas mexem pouco (4,7
para 5,0). Uma semana só.

**Meta AI continua sem separar lidas de citadas** (0,2 citadas por
resposta pela terceira semana). A regra da entrada de 30 Nov mantém-se:
a separação da Meta AI não se usa.

### Que tipo de fonte domina, por motor

Contagem por respostas que trazem o domínio (lido ou citado).

| Motor | Tipo dominante, 7 Dez | Exemplos (respostas) |
|---|---|---|
| Grok | perfis profissionais e imprensa económica | pt.linkedin.com 106, eco.sapo.pt 67, deco.proteste.pt 66, youtube.com 60, marketeer.sapo.pt 56 (de 316) |
| Claude | imprensa económica, consumo e reclamações | eco.sapo.pt 95, deco.proteste.pt 58, executivedigest.sapo.pt 50, jornaleconomico.sapo.pt 49, portaldaqueixa.com 49 (de 316) |
| ChatGPT | defesa do consumidor, site da marca e selos | deco.proteste.pt 42, site próprio do cliente 40, marcarecomendada.pt 34, flowup.agency 28, developers.google.com 20 (de 316) |
| Perplexity | site da marca e consumo | site próprio do cliente 51, deco.proteste.pt 38, eco.sapo.pt 15, medis.pt 15, multicare.pt 15 (de 316) |
| Copilot | site da marca e agências | site próprio do cliente 37, flowup.agency 23, catarinaantunes.pt 20, studio351.pt 18, deco.proteste.pt 15 (de 316) |
| Copilot no Bing | site da marca, consumo e comparadores | site próprio do cliente 35, deco.proteste.pt 28, comparaja.pt 23, medis.pt 18, dageno.ai 16 (de 209) |
| Meta AI | guias de expatriados, agências e diretórios | portugalmapped.com 26, site próprio do cliente 26, blendd.pt 22, sortlist.com 21, unlockportugal.co 21 (de 316) |
| DeepSeek | imprensa económica e de marketing, agências | eco.sapo.pt 33, marketeer.sapo.pt 33, flowup.agency 31, linkedin.com 29, site próprio do cliente 29 (de 285) |
| Mistral | site da marca, guias de expatriados e consumo | site próprio do cliente 39, how-to-portugal.com 32, deco.proteste.pt 29, flowup.agency 27, catarinaantunes.pt 20 (de 316) |
| AI Overviews | site da marca, UGC e vídeo | site próprio do cliente 51, reddit.com 50, youtube.com 50, instagram.com 46, facebook.com 34 (de 301) |
| AI Mode | site da marca, fórum e consumo | site próprio do cliente 63, reddit.com 61, deco.proteste.pt 40, youtube.com 29, instagram.com 28 (de 316) |
| Gemini | fórum e site da marca | reddit.com 39, site próprio do cliente 37, comparaja.pt 15, timeout.pt 15, marcogouveia.pt 14 (de 316) |

**O site próprio do cliente sobe no AI Overviews e no AI Mode.** No AI
Overviews passa de 28 para 51 respostas e de quinto para primeiro; no AI
Mode de 43 para 63, também para primeiro. O UGC continua nos lugares
seguintes (Reddit, YouTube, Instagram), portanto o perfil dos dois motores
do Google não muda: a página da marca ganha lugar ao lado dele. Parte pode
ser a composição da amostra; uma semana só.

**As fontes oficiais recuam, e a causa é a amostra.** As duas marcas que
saíram estavam em setores onde o `literaciafinanceira.pt`, o Banco de
Portugal e o `gov.pt` dominavam as fontes; com elas fora, esses domínios
saem dos topos do ChatGPT, do Copilot, do Copilot no Bing e do Gemini. O
radar setorial da banca, medido nas duas semanas, mantém-se igual (70 e 71
respostas com fonte oficial em 96).

**Confirmações dos playbooks, oitava semana seguida:** o AI Overviews e o
AI Mode mantêm Reddit, YouTube e Instagram no topo; o Grok mantém o
LinkedIn e a imprensa económica portuguesa; o `reddit.com` continua em
primeiro no Gemini. **A `deco.proteste.pt` está entre os seis primeiros
em nove dos doze motores** e o site próprio do cliente em dez dos doze.

### Tipo de fonte por categoria de pergunta (todos os motores juntos)

Percentagem das respostas da categoria com pelo menos um domínio do tipo.
As listas de cada tipo são curtas e explícitas (UGC: Reddit, YouTube,
Instagram, Facebook, TikTok, Threads, LinkedIn, Medium, dev.to; consumo:
DECO Proteste, Portal da Queixa, ComparaJá, Doutor Finanças, Selectra,
KuantoKusta, Marca Recomendada; oficial: `.gov.pt`, Banco de Portugal,
ERSE, ANACOM, ASF, CMVM, Literacia Financeira; imprensa: ECO, Jornal
Económico, Executive Digest, Observador, Público, Expresso, DN, JN, CM,
SIC Notícias, RTP, Renascença, Marketeer, Dinheiro Vivo, Negócios,
Idealista, Time Out, NiT, Pplware, SAPO; diretórios: Sortlist, Clutch,
GoodFirms, G2, Trustpilot, Capterra), portanto são pisos e não totais.
As duas semanas foram contadas com estas listas.

| Categoria | Respostas, 7 Dez | Com fonte | UGC | Consumo | Oficial | Imprensa | Diretórios |
|---|---|---|---|---|---|---|---|
| comparação direta | 482 | 68% (72%) | 12% | 10% | 3% (11%) | 14% | 15% |
| funcionalidade específica | 785 | 95% | 18% | 22% | 12% (18%) | 24% | 8% |
| categoria genérica | 1101 | 87% | 22% | 18% | 9% (14%) | 20% | 9% |
| recomendação local | 814 | 98% | 16% | 10% | 3% (6%) | 28% | 16% |
| comparação de preço | 457 | 95% | 14% | 27% | 11% (21%) | 19% | 11% |

Entre parêntesis, 30 Nov, só onde a diferença passa de três pontos.

**A comparação direta continua a ser a categoria com menos respostas com
fonte**: 68% a 7 Dez, 72% a 30 Nov, contra 87% a 98% nas outras. Terceira
semana seguida (69% a 23 Nov). Já é padrão: quando a pergunta nomeia as
marcas, os motores respondem mais vezes sem ir buscar fontes. A descida
da coluna oficial em todas as categorias é a mudança de amostra descrita
acima, não uma mudança dos motores.

### Lidas e citadas (ChatGPT, Claude, Mistral, Copilot, Gemini, Perplexity, Copilot no Bing)

Grok e Meta AI ficam fora pelas razões das entradas anteriores. O site
próprio de cada cliente fica fora desta lista.

**Os mais lidos e menos citados continuam a ser blogues de ferramentas e
imprensa generalista.** Com pelo menos 25 respostas a lê-los, a 7 Dez:
`ranktracker.com` 0 citadas em 26, `dageno.ai` 1 em 30, `rtp.pt` 3 em 27,
`g2.com` 5 em 37, `pplware.sapo.pt` 5 em 31, `dn.pt` 5 em 26,
`observador.pt` 11 em 44, `executivedigest.sapo.pt` 19 em 73. O
`ranktracker.com` e o `dageno.ai` repetem a semana de 30 Nov (2 em 38 e
1 em 33), e o `rtp.pt` também (4 em 26): segunda semana seguida, o que já
os qualifica como padrão da barreira entre ser lido e ser citado na
categoria das ferramentas de pesquisa.

## 2026-11-30 (todas as auditorias analisadas da semana: marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, recolhidas no browser, das semanas de 23 e 30 Nov.
Entre 214 e 249 respostas por motor na semana de 30 Nov. Densidade em
domínios DISTINTOS por resposta, como nas entradas anteriores. Os
domínios do aviso de cookies (`onetrust.com`, `cookiepedia.co.uk`) e a
atribuição do mapa (`mapbox.com`) ficam fora.

**Primeira semana com a recolha inteira no browser, e isso é uma quebra
de série.** Os doze motores com pesquisa vêm todos da aplicação ou da
página, e a metade sem pesquisa (`knowledge`) deixou de correr a 23 Nov.
Para a comparação ficar limpa, a semana de 23 Nov foi recontada só com
as linhas recolhidas no browser: saem as poucas respostas com pesquisa
que ainda vinham da API e as do fornecedor de SERP no AI Overviews e no
AI Mode. Por isso os números de 23 Nov do AI Overviews (7,2) e do AI
Mode (8,2) não são os da entrada anterior (6,9 e 7,7), que misturava as
duas vias.

### Densidade de fontes por resposta (domínios distintos)

| Motor | 23 Nov | 30 Nov | Só as citadas, 30 Nov | Sem fonte nenhuma, 30 Nov |
|---|---|---|---|---|
| Grok (aplicação) | 36,9 | 36,0 | 0,4 | 1 de 249 |
| Mistral (aplicação) | 24,8 | 26,9 | 6,2 | 10 de 249 |
| Meta AI | 15,9 | 15,3 | 0,2 | 31 de 249 |
| Claude (aplicação) | 12,3 | 12,6 | 3,5 | 58 de 249 |
| Copilot no Bing (aplicação) | 3,8 | 9,5 | 2,7 | 0 de 226 |
| ChatGPT (aplicação) | 7,7 | 8,2 | 3,9 | 37 de 249 |
| DeepSeek (aplicação) | 7,7 | 8,2 | 7,4 | 2 de 249 |
| AI Overviews (página) | 7,2 | 7,5 | 7,5 | 23 de 214 |
| AI Mode (página) | 8,2 | 7,4 | 7,4 | 38 de 249 |
| Copilot (aplicação) | 5,8 | 6,0 | 3,0 | 45 de 249 |
| Perplexity (aplicação) | 6,4 | 5,6 | 4,7 | 0 de 249 |
| Gemini (aplicação) | 4,0 | 4,3 | 3,1 | 38 de 249 |

**Copilot no Bing passa de 3,8 para 9,5 domínios por resposta, e a causa
é a leitura.** Em 23 Nov nenhuma resposta trazia fontes marcadas como só
lidas; em 30 Nov trazem-nas 225 das 249 linhas recolhidas, desde o primeiro
dia de recolha (24 Nov). As citadas descem até de 3,8 para 2,7. É o
extrator a ver mais do painel, não o motor a citar mais.

**E no mesmo motor aparecem fontes brasileiras que não havia.** Respostas
com pelo menos um domínio `.br`: 3 de 234 a 23 Nov, 89 de 226 a 30 Nov.
Dessas, 57 têm um `.br` entre as CITADAS (`layerup.com.br` e
`pwrmarketingdigital.com.br` em 17 respostas cada, `jusbrasil.com.br` e
`jornalempresasenegocios.com.br` em 9). Nos outros motores a fatia `.br`
mexe pouco (Copilot 8 e 8, Claude 81 e 72, Grok 103 e 94). Uma semana
só, e o mais provável é a localização da sessão do Bing e não uma
mudança de escolha do motor: fica por confirmar antes de se ler como
comportamento.

**Meta AI quase deixa de marcar fontes como citadas.** A densidade total
fica (15,9 para 15,3), mas as citadas caem de 2,1 para 0,2 por resposta.
Por dia de recolha: a 17 Nov eram 558 elementos citados em 123
respostas; desde 20 Nov são entre 4 e 38 por dia, com as lidas no mesmo
nível. A mudança começou a meio da semana anterior e é de forma da
página ou do extrator, não do motor. Até ser confirmada, a separação
lida e citada da Meta AI não se usa.

**Gemini na aplicação, terceira semana de recuperação.** Respostas sem
fonte: 108 de 394 a 16 Nov, 60 de 264 a 23 Nov, 38 de 249 a 30 Nov
(15%).

### Que tipo de fonte domina, por motor

Contagem por respostas que trazem o domínio (lido ou citado).

| Motor | Tipo dominante, 30 Nov | Exemplos (respostas) |
|---|---|---|
| Grok | perfis profissionais e imprensa económica | pt.linkedin.com 95, eco.sapo.pt 56, executivedigest.sapo.pt 50, jornaleconomico.sapo.pt 50, sapo.pt 49 (de 249) |
| Claude | imprensa económica, reclamações e consumo | eco.sapo.pt 64, portaldaqueixa.com 45, executivedigest.sapo.pt 43, deco.proteste.pt 34, jornaleconomico.sapo.pt 33 (de 249) |
| ChatGPT | defesa do consumidor, agências e site da marca | deco.proteste.pt 34, flowup.agency 27, site próprio do cliente 25, marcarecomendada.pt 18, developers.google.com 17 (de 249) |
| Perplexity | site da marca, consumo e portal generalista | site próprio do cliente 27, deco.proteste.pt 25, sapo.pt 15, developers.google.com 13, marcogouveia.pt 12 (de 249) |
| Copilot | site da marca e documentação técnica | site próprio do cliente 19, learn.microsoft.com 18, developers.google.com 13, flowup.agency 13, ricavida.pt 11 (de 249) |
| Copilot no Bing | site da marca, comparadores e blogues brasileiros | site próprio do cliente 23, comparaja.pt 23, deco.proteste.pt 21, layerup.com.br 17, pwrmarketingdigital.com.br 17 (de 226) |
| Meta AI | agências, diretórios e plataformas de artigos | flowup.agency 28, sortlist.com 20, goodfirms.co 19, dev.to 18, medium.com 18 (de 249) |
| DeepSeek | perfis profissionais, site da marca e agências | linkedin.com 35, site próprio do cliente 34, flowup.agency 31, eco.sapo.pt 27, sortlist.com 24 (de 249) |
| Mistral | consumo, ferramentas da própria categoria e agência noticiosa | deco.proteste.pt 45, amicited.com 44, airanklab.com 38, apnews.com 37, flowup.agency 35 (de 249) |
| AI Overviews | UGC e vídeo | reddit.com 54, youtube.com 46, instagram.com 35, facebook.com 32, deco.proteste.pt 18 (de 214) |
| AI Mode | fórum, vídeo, UGC e consumo | reddit.com 43, youtube.com 28, deco.proteste.pt 27, instagram.com 25, site próprio do cliente 20 (de 249) |
| Gemini | fórum, agências e comparadores | reddit.com 30, flowup.agency 16, comparaja.pt 15, site próprio do cliente 15, marcogouveia.pt 12 (de 249) |

**Os topos quase não mexem face a 23 Nov.** Com a mesma composição de
amostra e a mesma via de recolha, os cinco primeiros domínios de cada
motor repetem-se na maioria; o que sobe é imprensa económica no Claude
(`executivedigest.sapo.pt` de 18 para 43 respostas, `pplware.sapo.pt` de
19 para 30) e plataformas de artigos na Meta AI (`dev.to` de 6 para 18).
Uma semana só.

**Confirmações dos playbooks, sétima semana seguida:** o AI Overviews
continua o motor mais UGC (Reddit, YouTube, Instagram e Facebook nos
quatro primeiros), e o AI Mode na página mantém o mesmo perfil pela
segunda semana; o Grok mantém o LinkedIn e a imprensa económica
portuguesa no topo; o `reddit.com` continua em primeiro no Gemini e
entre os mais presentes do Perplexity (11 respostas).

**A `deco.proteste.pt` está entre os sete primeiros em oito dos doze
motores** (de 18 respostas no AI Overviews a 46 no Grok), e **o site
próprio do cliente também em oito dos doze**, em primeiro no Perplexity,
no Copilot e no Copilot no Bing. Os dois padrões repetem a semana
anterior, agora com a recolha toda no browser, e a leitura é a mesma: a
defesa do consumidor é escolhida pelo tipo de pergunta, e o site da
marca pesa mais quando a amostra tem poucas marcas.

### Tipo de fonte por categoria de pergunta (todos os motores juntos)

Percentagem das respostas da categoria com pelo menos um domínio do tipo.
As listas de cada tipo são curtas e explícitas (UGC: Reddit, YouTube,
Instagram, Facebook, TikTok, Threads, LinkedIn, Medium, dev.to; consumo:
DECO Proteste, Portal da Queixa, ComparaJá, Doutor Finanças, Selectra,
KuantoKusta, Marca Recomendada; oficial: `.gov.pt`, Banco de Portugal,
ERSE, ANACOM, ASF, CMVM, Literacia Financeira; diretórios: Sortlist,
Clutch, GoodFirms, G2, Trustpilot, Capterra), portanto são pisos e não
totais.

| Categoria | Respostas | Com fonte | UGC | Consumo | Oficial | Imprensa | Diretórios |
|---|---|---|---|---|---|---|---|
| comparação direta | 367 | 67% | 13% | 9% | 4% | 18% | 8% |
| funcionalidade específica | 630 | 95% | 21% | 25% | 17% | 30% | 3% |
| categoria genérica | 973 | 91% | 23% | 17% | 12% | 24% | 7% |
| recomendação local | 573 | 97% | 16% | 8% | 5% | 29% | 13% |
| comparação de preço | 387 | 96% | 20% | 26% | 13% | 25% | 3% |

**A comparação direta é a categoria com menos respostas com fonte**: 67%
a 30 Nov e 69% (262 de 379) a 23 Nov, contra 91% a 97% nas outras. Duas
semanas seguidas. Quando a pergunta já nomeia as marcas, os motores
respondem mais vezes sem ir buscar fontes. As outras repartições ficam
estáveis: consumo e oficial pesam mais nas perguntas de preço e de
funcionalidade (26% e 25% de consumo), os diretórios só na recomendação
local (13%, 11% a 23 Nov).

### Lidas e citadas (ChatGPT, Claude, Mistral, Copilot, Gemini, Perplexity, Copilot no Bing)

Grok e Meta AI ficam fora: o Grok quase nunca marca uma fonte como
citada (0,3 e 0,4 por resposta nas duas semanas) e a Meta AI mudou a
marcação a 20 Nov.

**Os domínios mais lidos e menos citados são agregadores e blogues de
ferramentas, mais uma agência noticiosa.** Com pelo menos 25 respostas a
lê-los, a 30 Nov: `apnews.com` 0 citadas em 37 (todas no Mistral),
`dageno.ai` 1 em 33, `ranktracker.com` 2 em 38, `omelhordeportugal.pt`
2 em 27, `how-to-portugal.com` 4 em 36, `neilpatel.com` 6 em 32. Estar
na lista das lidas é o passo fácil; a imprensa generalista de rádio e
televisão (`rtp.pt` 4 em 26, `rr.pt` 4 em 25) está no mesmo grupo. Uma
semana só.

## 2026-11-23 (todas as auditorias analisadas da semana: marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, das semanas de 16 e 23 Nov. Entre 234 e 264
respostas por motor na semana de 23 Nov. Densidade em domínios DISTINTOS
por resposta, como nas entradas anteriores. A semana de 16 Nov foi
recontada com as auditorias que fecharam depois da entrada anterior, e
por isso alguns números de lá mexem uma casa decimal. Os dois estudos de
consumo por analisar ficam de fora. Os domínios do aviso de cookies
(`onetrust.com`, `cookiepedia.co.uk`) e a atribuição do mapa
(`mapbox.com`) ficam fora.

**A amostra encolheu e mudou de composição.** Menos marcas medidas nesta
semana, e sem as de saúde privada, retalho alimentar e finanças pessoais
que pesavam na anterior; ficam os radares setoriais e mais peso de
perguntas de serviços B2B e marketing digital. É daí que vêm os domínios
de agências, diretórios de agências e documentação técnica que sobem em
quase todos os motores (`developers.google.com`, `learn.microsoft.com`,
`sortlist.com`, `clutch.co`). Não se lêem como mudança de via dos motores.

**A via de recolha mudou em quatro motores, e isso pesa mais do que
qualquer movimento.** O AI Mode e o AI Overviews passaram a ser lidos
na página do Google, no browser, em 234 das 264 respostas (na semana
anterior eram 22 de 384, o resto pelo fornecedor de SERP). O DeepSeek, o
Mistral e o Copilot no Bing entram pela primeira vez nesta tabela, também
recolhidos na aplicação. Os números destes motores não se comparam com
as semanas anteriores.

### Densidade de fontes por resposta (domínios distintos)

| Motor | 16 Nov | 23 Nov | Sem fonte nenhuma, 23 Nov |
|---|---|---|---|
| Grok (aplicação) | 35,6 | 36,9 | 0 de 264 |
| Mistral (aplicação) | (sem dado) | 24,8 | 12 de 234 |
| Meta AI | 15,5 | 15,9 | 33 de 264 |
| Claude (aplicação) | 12,4 | 12,3 | 64 de 264 |
| ChatGPT (aplicação) | 7,5 | 7,7 | 32 de 264 |
| DeepSeek (aplicação) | (sem dado) | 7,7 | 1 de 234 |
| AI Mode | 3,9 | 7,7 | 32 de 264 |
| AI Overviews | 4,4 | 6,9 | 28 de 260 |
| Perplexity (aplicação) | 6,4 | 6,4 | 0 de 264 |
| Copilot | 8,1 | 5,8 | 41 de 264 |
| Gemini (aplicação) | 3,5 | 4,0 | 60 de 264 |
| Copilot no Bing (aplicação) | (sem dado) | 3,8 | 1 de 234 |

**O AI Mode e o AI Overviews quase duplicam a densidade (3,9 para 7,7 e
4,4 para 6,9), e a causa é nossa.** Na leitura pelo fornecedor de SERP,
parte das fontes chegava como o redireccionador do Google com destino
opaco: o `google.com` estava em 219 de 362 respostas do AI Overviews e em
45 de 362 do AI Mode a 16 Nov. Lidas na página, essas mesmas fontes
aparecem com o domínio de destino: zero de 234 respostas com `google.com`
nos dois motores. Mais domínios por resposta quer dizer que passámos a
ver o que estava escondido, não que o motor passou a citar mais.

**Gemini na aplicação confirma a recuperação da semana anterior.**
Respostas sem fonte: 108 de 394 a 16 Nov, 60 de 264 a 23 Nov (23%). É a
segunda semana seguida com a maioria das respostas a trazer fontes, o
que reforça que o extrator recuperou.

**Copilot desce de 8,1 para 5,8 domínios por resposta**, com mais
respostas sem fonte (32 para 41). Uma semana só e com a amostra a mudar:
fica anotado.

### Que tipo de fonte domina, por motor

| Motor | Tipo dominante, 23 Nov | Exemplos (respostas) |
|---|---|---|
| Grok | perfis profissionais e imprensa económica | pt.linkedin.com 86, jornaleconomico.sapo.pt 64, eco.sapo.pt 62, deco.proteste.pt 60, revenuebase.ai 59 (de 264) |
| Claude | imprensa económica e generalista, reclamações | eco.sapo.pt 62, portaldaqueixa.com 56, deco.proteste.pt 43, observador.pt 32, jornaleconomico.sapo.pt 30 (de 264) |
| ChatGPT | defesa do consumidor, site da marca e agências | deco.proteste.pt 35, site próprio do cliente 32, flowup.agency 29, marcarecomendada.pt 23, clientebancario.bportugal.pt 20 (de 264) |
| Perplexity | site da marca, defesa do consumidor e documentação técnica | site próprio do cliente 30, deco.proteste.pt 23, developers.google.com 14, comparaja.pt 14, idealista.pt 13 (de 264) |
| Copilot | site da marca, literacia financeira e documentação técnica | site próprio do cliente 24, literaciafinanceira.pt 16, learn.microsoft.com 16, developers.google.com 16, portugalseo.pt 14 (de 264) |
| Copilot no Bing | site da marca e documentação técnica | site próprio do cliente 20, developers.google.com 19, learn.microsoft.com 15, flowup.agency 12, deco.proteste.pt 10 (de 234) |
| Meta AI | literacia financeira, site da marca e diretórios | literaciafinanceira.pt 25, site próprio do cliente 24, flowup.agency 23, rankstar.io 22, sortlist.com 21 (de 264) |
| DeepSeek | agências, perfis profissionais e imprensa de marketing | flowup.agency 32, linkedin.com 24, eco.sapo.pt 23, 3hash.pt 19, marketeer.sapo.pt 18 (de 234) |
| Mistral | blogues e ferramentas da própria categoria, consumo | amicited.com 39, deco.proteste.pt 37, site próprio do cliente 36, airanklab.com 33, apnews.com 32 (de 234) |
| AI Overviews | UGC e vídeo | youtube.com 59, reddit.com 58, instagram.com 40, facebook.com 33, deco.proteste.pt 23 (de 260) |
| AI Mode | fórum, UGC e consumo | reddit.com 45, instagram.com 32, deco.proteste.pt 29, youtube.com 25, doutorfinancas.pt 25 (de 264) |
| Gemini | fórum e literacia financeira | reddit.com 32, literaciafinanceira.pt 18, site próprio do cliente 18, marcogouveia.pt 16 (de 264) |

**O `google.com` do AI Overviews cai para 30 respostas**, todas da parte
ainda lida pelo fornecedor de SERP (30 de 30 nessa via, 0 de 234 na
página). Confirma que era o redireccionador e não uma fonte.

**Mistral na aplicação é o segundo motor mais denso (24,8 domínios por
resposta) e o que mais cita sites de ferramentas e blogues da própria
categoria perguntada**, à frente da imprensa. Uma semana só e a
primeira medição por esta via: fica como observação.

**Confirmações dos playbooks, sexta semana seguida:** o AI Overviews
continua o motor mais UGC (YouTube, Reddit, Instagram e Facebook no
topo), e na leitura pela página o AI Mode junta-se a ele (Reddit,
Instagram, YouTube e Facebook entre os seis primeiros); o Grok mantém o
LinkedIn e a imprensa económica portuguesa no topo; o `reddit.com`
continua entre os mais citados do Perplexity (12 respostas) e do Gemini
(primeiro lugar).

**A `deco.proteste.pt` está entre os oito primeiros em nove dos doze motores**, de 10
respostas (Copilot no Bing) a 60 (Grok), agora numa amostra com menos
perguntas de consumo. A escolha continua a ser do tipo de pergunta
(consumo, direitos, comparação) e já aparece também nos três motores
novos desta tabela.

**O site próprio do cliente está entre os oito primeiros em nove dos doze motores**, e
em primeiro lugar no Perplexity, no Copilot e no Copilot no Bing. Com
menos marcas na amostra, cada site de marca pesa mais: lê-se como efeito
da composição.

## 2026-11-16 (todas as auditorias analisadas da semana: marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, das semanas de 9 e 16 Nov. Entre 347 e 394 respostas
por motor na semana de 16 Nov. Densidade em domínios DISTINTOS por
resposta, como na entrada anterior. **A semana de 9 Nov foi recontada**:
depois da entrada anterior fecharam mais auditorias dessa semana,
por isso as bases aqui (300 a 370) são maiores do que as de lá (222 a
290). Os dois estudos de consumo ainda por analisar (Black Friday e
comércio local) ficam de fora. Os domínios do aviso de cookies
(`onetrust.com`, `cookiepedia.co.uk`) ficam fora.

**A composição mudou outra vez.** Pesam mais as perguntas de saúde privada
e de finanças pessoais, e é daí que vêm os domínios que sobem em quase
todos os motores (`literaciafinanceira.pt`, `clientebancario.bportugal.pt`,
`bportugal.pt`, sites de grupos hospitalares). Não se lêem como mudança de
via dos motores.

### Densidade de fontes por resposta (domínios distintos)

| Motor | 9 Nov | 16 Nov | Sem fonte nenhuma, 16 Nov |
|---|---|---|---|
| Grok (aplicação) | 34,3 | 35,6 | 1 de 394 |
| Meta AI | 13,6 | 15,5 | 57 de 394 |
| Claude (aplicação) | 10,1 | 12,4 | 85 de 394 |
| Copilot | 8,5 | 8,1 | 32 de 394 |
| ChatGPT (aplicação) | 8,9 | 7,7 | 35 de 394 |
| Perplexity (aplicação) | 9,5 | 6,5 | 0 de 394 |
| AI Overviews | 4,7 | 4,1 | 50 de 347 |
| AI Mode | 3,8 | 3,7 | 8 de 362 |
| Gemini (aplicação) | 1,1 | 3,5 | 108 de 394 |

**Gemini na aplicação volta a ter fontes legíveis.** Respostas sem fonte
na recolha da aplicação: 226 de 265 a 9 Nov, 108 de 394 a 16 Nov. É a
primeira semana em mais de um mês em que a maioria das respostas traz
fontes. Uma semana só, e o mais provável é ser o extrator a recuperar e
não o motor a mudar: os números do Gemini desta semana não se comparam
com as anteriores. No que se vê, o `reddit.com` é o domínio mais citado
(48 de 394), seguido de fontes institucionais de finanças.

**Perplexity desce de 9,5 para 6,5 domínios por resposta**, sem respostas
sem fonte (0 de 394). Uma semana só e com a amostra a mudar: fica anotado.

**Artefacto da interface: `mapbox.com`.** A página inicial do Mapbox
(atribuição do mapa nas respostas locais) entra como fonte no ChatGPT (75
de 394 respostas analisadas) e no Perplexity (28). Cresce com as perguntas
locais: em todas as respostas gravadas, incluindo as por analisar, passou
de 23 e 7 respostas a 19 Out para 302 e 196 a 16 Nov. Não é uma fonte que
o motor escolheu e fica fora das tabelas abaixo, como o aviso de cookies.

### Que tipo de fonte domina, por motor

| Motor | Tipo dominante, 16 Nov | Exemplos (respostas) |
|---|---|---|
| Grok | perfis profissionais, imprensa económica e defesa do consumidor | pt.linkedin.com 153, deco.proteste.pt 114, jornaleconomico.sapo.pt 92, eco.sapo.pt 86, sapo.pt 80 (de 394) |
| Claude | imprensa económica e generalista, reclamações | eco.sapo.pt 109, portaldaqueixa.com 95, deco.proteste.pt 77, observador.pt 69, jornaleconomico.sapo.pt 63 (de 394) |
| ChatGPT | defesa do consumidor e fontes oficiais | deco.proteste.pt 64, clientebancario.bportugal.pt 53, diariodarepublica.pt 47, flowup.agency 27, marcarecomendada.pt 20 (de 394) |
| Perplexity | defesa do consumidor e fontes oficiais de finanças | deco.proteste.pt 50, clientebancario.bportugal.pt 23, literaciafinanceira.pt 22, site próprio do cliente 21, santander.pt 19 (de 394) |
| Copilot | fontes oficiais de finanças, consumo e agências | clientebancario.bportugal.pt 45, deco.proteste.pt 31, portugalseo.pt 22, site próprio do cliente 22, youtube.com 20 (de 394) |
| Meta AI | literacia financeira, comparadores e diretórios | literaciafinanceira.pt 49, site próprio do cliente 34, clientebancario.bportugal.pt 31, goodfirms.co 26, comparaja.pt 26 (de 394) |
| AI Overviews | UGC e vídeo | facebook.com 52, instagram.com 52, reddit.com 44, youtube.com 39, deco.proteste.pt 22 (de 347) |
| AI Mode | fórum, consumo e fontes oficiais | reddit.com 38, deco.proteste.pt 30, bportugal.pt 29, site próprio do cliente 26 (de 362) |
| Gemini | fórum e literacia financeira | reddit.com 48, literaciafinanceira.pt 26, site próprio do cliente 23, bportugal.pt 15 (de 394) |

**O `google.com` do AI Overviews está em 217 de 347 respostas** (90 a 9
Nov) e o do AI Mode em 40. Continua a ser o redireccionador do Google com
destino opaco, não uma fonte; o salto acompanha a semana e não se lê como
mudança do motor.

**Confirmações dos playbooks, quinta semana seguida:** o AI Overviews
continua o motor mais UGC (Facebook, Instagram, Reddit e YouTube no
topo); o Grok mantém o LinkedIn e a imprensa económica portuguesa no
topo; o `reddit.com` continua entre os mais citados do Perplexity, mas
desce para 15 respostas e sai do primeiro lugar, que passa para a
`deco.proteste.pt`. Com a amostra de finanças, as fontes oficiais
(Banco de Portugal, Diário da República) entram no topo de sete dos nove
motores: os motores vão à fonte reguladora quando a pergunta é sobre regras.

**A `deco.proteste.pt` continua no topo de sete dos nove motores**, de 22
respostas (AI Overviews) a 114 (Grok), agora com uma amostra sem as
perguntas de Black Friday. Isso reforça que a escolha é do tipo de
pergunta (consumo, direitos) e não de um estudo só.

**Fecho da observação de 9 Nov:** o site próprio do cliente volta ao topo
do Perplexity, do Copilot, do Meta AI, do AI Mode e do Gemini. A saída do
topo na semana anterior era diluição pela amostra, como se previa.

## 2026-11-09 (todas as auditorias da semana: marcas, radares setoriais e um estudo de consumo)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, das semanas de 2 e 9 Nov. Entre 222 e 290 respostas
por motor na semana de 9 Nov. **A medida da densidade mudou nesta
entrada:** conta domínios DISTINTOS por resposta (um domínio vale uma vez
por resposta), e a semana de 2 Nov foi recontada pela mesma regra, por
isso os números de 2 Nov aqui não são os da entrada anterior (que contava
citações). As respostas sem fonte batem ao dígito com a entrada anterior.
Os domínios do aviso de cookies (`onetrust.com`, `cookiepedia.co.uk`)
ficam fora.

**A composição da amostra mudou, e isso explica a maior parte do que se
move.** Entrou um estudo de consumo sobre a Black Friday (perguntas de
eletrónica, preços e direitos do consumidor). Os domínios que sobem em
quase todos os motores (`4gnews.pt`, `worten.pt`, `kuantokusta.pt`,
`fnac.pt`) vêm dessas perguntas, não de uma mudança de via dos motores.
Não se lêem como tendência.

### Densidade de fontes por resposta (domínios distintos)

| Motor | 2 Nov | 9 Nov | Sem fonte nenhuma, 9 Nov |
|---|---|---|---|
| Grok (aplicação) | 34,4 | 34,4 | 2 de 280 |
| Meta AI | 17,1 | 11,6 | 62 de 240 |
| Perplexity (aplicação) | 10,1 | 10,1 | 1 de 240 |
| Claude (aplicação) | 9,1 | 9,7 | 72 de 283 |
| ChatGPT (aplicação) | 10,6 | 8,8 | 35 de 290 |
| Copilot | 7,5 | 8,5 | 19 de 240 |
| AI Overviews | 5,8 | 4,5 | 37 de 222 |
| AI Mode | 3,8 | 3,9 | 2 de 240 |
| Gemini (aplicação) | 0,6 | 0,6 | 217 de 238 |

**Gemini na aplicação: quinta semana sem fontes legíveis** (21 de 238
respostas com fontes). Continua a ser extrator cego e não comportamento
do motor; nada sobre as fontes do Gemini sai desta semana.

**Meta AI desce de 17,1 para 11,6 domínios por resposta**, com as
respostas sem fonte estáveis (65 e 62). Uma semana só, e com a amostra a
mudar de composição: fica anotado.

### Que tipo de fonte domina, por motor

| Motor | Tipo dominante, 9 Nov | Exemplos (respostas) |
|---|---|---|
| Grok | perfis profissionais, imprensa económica e de tecnologia | pt.linkedin.com 87, 4gnews.pt 81, deco.proteste.pt 68, eco.sapo.pt 56, portaldaqueixa.com 53 (de 280) |
| ChatGPT | defesa do consumidor e retalho | deco.proteste.pt 62, worten.pt 31, flowup.agency 29, reddit.com 28, fnac.pt 27, kuantokusta.pt 27 (de 290) |
| Claude | imprensa de tecnologia, consumo e imobiliário | 4gnews.pt 40, deco.proteste.pt 40, portaldaqueixa.com 37, idealista.pt 33, e-konomista.pt 31 (de 283) |
| Perplexity | fórum e comparadores de consumo | reddit.com 51, deco.proteste.pt 32, comparaja.pt 21, dev.to 17, site próprio do cliente 17 (de 240) |
| Copilot | imprensa de tecnologia, agências e retalho | 4gnews.pt 22, portugalseo.pt 21, site próprio do cliente 20, worten.pt 20, fnac.pt 17 (de 240) |
| AI Overviews | UGC e vídeo | youtube.com 50, instagram.com 37, reddit.com 36, facebook.com 23, pt.linkedin.com 20 (de 222) |
| AI Mode | defesa do consumidor, fórum e retalho | deco.proteste.pt 26, reddit.com 18, worten.pt 18, 4gnews.pt 16 (de 240) |
| Meta AI | blogues, imprensa de nicho e diretórios | medium.com 19, enso.pt 18, leak.pt 17, youtube.com 16, goodfirms.co 15 (de 240) |

**O `google.com` do AI Overviews sobe para 90 respostas (35 a 2 Nov) e o
do AI Mode desce para 15 (47).** Continua a ser o redireccionador do
Google com destino opaco, não uma fonte.

**Confirmações dos playbooks, quarta semana seguida:** o AI Overviews
continua o motor mais UGC (YouTube, Instagram e Reddit no topo); o
Perplexity mantém o `reddit.com` como domínio mais citado (51); o Grok
mantém o LinkedIn e a imprensa económica portuguesa no topo. Já estavam
prontos a propor ao `engine_playbooks.md` na entrada anterior; esta semana
confirma-os com uma amostra de outra composição, o que reforça que são do
motor e não da categoria.

**A `deco.proteste.pt` está agora no topo de seis dos oito motores com
fontes visíveis**, de 15 respostas (Copilot) a 68 (Grok). Com as perguntas
de consumo, passa a ser o domínio mais citado do ChatGPT e do AI Mode.

**Observação de uma semana só:** o site próprio do cliente sai do topo do
Grok, do ChatGPT e do AI Mode (estava em 61, 41 e 21 respostas a 2 Nov).
É provável que seja a diluição pela amostra nova (mais perguntas onde
nenhuma marca medida tem site a citar) e não perda de citações; confirma-se
quando a semana de 16 Nov tiver a mesma composição.

## 2026-11-02 (todas as auditorias da semana: 18 marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro, sem
mock e sem sentinela, de todas as auditorias das semanas de 26 Out e 2
Nov. Entre 235 e 275 respostas por motor (Copilot: 154 e 250). Os números
de 26 Out foram recontados hoje sobre a base atual e não batem ao dígito
com a entrada anterior: entraram respostas e marcas depois de ela ser
escrita. Contagens por resposta (um domínio conta uma vez por resposta).
Os domínios do aviso de cookies (`onetrust.com`, `cookiepedia.co.uk`)
ficam fora de todas as contagens.

### Densidade de fontes por resposta

| Motor | 26 Out | 2 Nov | Sem fonte nenhuma, 2 Nov |
|---|---|---|---|
| Grok (aplicação) | 45,6 | 51,6 | 2 de 265 |
| ChatGPT (aplicação) | 20,1 | 21,2 | 25 de 275 |
| Meta AI | 18,2 | 20,7 | 65 de 265 |
| Claude (aplicação) | 11,1 | 14,1 | 54 de 275 |
| Perplexity (aplicação) | 11,6 | 12,3 | 12 de 265 |
| Copilot | 5,4 | 7,5 | 43 de 250 |
| AI Overviews | 6,9 | 7,3 | 29 de 235 |
| AI Mode | 4,1 | 4,6 | 11 de 263 |
| Gemini (aplicação) | 1,1 | 0,7 | 243 de 275 |

**Gemini na aplicação: quarta semana a cair, agora 32 de 275 respostas com
fontes.** Era 84 de 134 a 12 Out. Continua a ser lido como extrator cego e
não como comportamento do motor; o executor passou a acusar este padrão
por sinal próprio (quota de respostas com fontes contra a melhor das oito
semanas anteriores). Nenhuma conclusão sobre as fontes do Gemini sai desta
semana.

**Perplexity passa a ter respostas sem fonte (12 de 265)**, depois de zero
nas semanas anteriores. Doze é pouco para tirar conclusões; fica anotado
para ver se se repete.

### Que tipo de fonte domina, por motor

| Motor | Tipo dominante, 2 Nov | Exemplos (respostas) |
|---|---|---|
| AI Overviews | UGC e vídeo | youtube.com 69, reddit.com 49, instagram.com 45, facebook.com 30 (de 235) |
| Perplexity | fórum e comparadores de consumo | reddit.com 71, deco.proteste.pt 39, comparaja.pt 19, nit.pt 19 (de 265) |
| Grok | perfis profissionais e imprensa económica | pt.linkedin.com 90, eco.sapo.pt 74, marketeer.sapo.pt 49, jornaleconomico.sapo.pt 47 (de 265) |
| Claude | imprensa local, imobiliário e defesa do consumidor | postal.pt 37, deco.proteste.pt 36, idealista.pt 34, portaldaqueixa.com 29, eco.sapo.pt 28 (de 275) |
| ChatGPT | defesa do consumidor, selos e sites de fornecedores | deco.proteste.pt 49, site próprio do cliente 41, flowup.agency 34, marcarecomendada.pt 26 (de 275) |
| Copilot | sites de fornecedores e agências | site próprio do cliente 36, portugalseo.pt 28, deco.proteste.pt 21, flowup.agency 17 (de 250) |
| Meta AI | diretórios de prestadores e blogues | medium.com 32, youtube.com 25, sortlist.com 20, upwork.com 20 (de 265) |
| AI Mode | comparadores e fórum | deco.proteste.pt 24, reddit.com 17, eco.sapo.pt 16, youtube.com 13 (de 263) |

**O `google.com` do AI Mode (47) e do AI Overviews (35) não é uma fonte.**
São ligações do redireccionador do Google com o destino opaco; subiram de
16 e 17 na semana anterior. Ler como "a Google cita a Google" seria errado.

**Confirmações dos playbooks, terceira semana seguida (19 e 26 Out, e
agora 2 Nov):** o AI Overviews é o motor mais UGC (YouTube e Reddit no
topo); o Perplexity tem o `reddit.com` como domínio mais citado (82 e 71
na recontagem); o Grok tem o LinkedIn e a imprensa económica portuguesa no
topo depois de excluído o aviso de cookies. A semana de 2 Nov repete os
três sem mudança de via, que era a condição posta na entrada anterior:
ficam prontos a propor como edição ao `engine_playbooks.md` no próximo
self-audit.

**A `deco.proteste.pt` está no top de sete dos oito motores com fontes
visíveis**, de 17 respostas (AI Overviews) a 58 (Grok). É a fonte de
consumo mais transversal da amostra portuguesa: só falta no topo da Meta
AI.

**Observação de uma semana só:** a Meta AI desce o `youtube.com` de 103
para 25 respostas e o `github.com` sai do topo, com a densidade a subir;
entram diretórios de prestadores (`sortlist.com`, `upwork.com`). A subida
de plataformas de vídeo registada a 26 Out não se repetiu, e não deve ser
promovida. O Claude na aplicação passa a ter imprensa regional
(`postal.pt`) e o portal imobiliário no topo, à frente do site próprio do
cliente, que cai do primeiro lugar para fora do top-7.

## 2026-10-26 (todas as auditorias da semana: 16 marcas e radares setoriais)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro e sem
mock, de todas as auditorias das semanas de 19 e 26 Out. Entre 132 e 240
respostas por motor. A comparação é entre as duas semanas inteiras, e o
conjunto de marcas é quase o mesmo (14 a 16 por motor).

### Densidade de fontes por resposta

| Motor | 19 Out | 26 Out | Sem fonte nenhuma, 26 Out |
|---|---|---|---|
| Grok (aplicação) | 55,2 | 54,6 | 0 de 200 |
| ChatGPT (aplicação) | 12,8 | 21,2 | 38 de 240 |
| Perplexity (aplicação) | 13,7 | 13,0 | 0 de 210 |
| Meta AI | 5,1 | 13,4 | 70 de 220 |
| Claude (aplicação) | 8,9 | 11,7 | 53 de 220 |
| AI Overviews | 6,9 | 6,8 | 42 de 198 |
| Copilot | 5,7 | 5,2 | 23 de 132 |
| AI Mode | 4,0 | 4,1 | 10 de 200 |
| Gemini (aplicação) | 0,8 | 0,1 | 222 de 231 |

**O número do Grok está inflacionado pela recolha, não pelo motor.** Os
domínios `onetrust.com` e `cookiepedia.co.uk` aparecem em 200 das 200
respostas desta semana (210 de 210 na anterior): são as ligações do aviso
de cookies das páginas abertas, gravadas como fontes. Qualquer leitura de
densidade ou de "lidas contra citadas" do Grok na aplicação tem de os
excluir primeiro.

**Gemini na aplicação: fontes visíveis em 9 de 231 respostas.** Era 63 de
220 a 19 Out e 84 de 134 a 12 Out. Três semanas a cair com o mesmo volume
de respostas é o padrão de um extrator que deixou de ver o bloco de
fontes, mais do que de um motor que deixou de as mostrar. Fica como
observação a confirmar no HTML guardado antes de entrar em qualquer
conclusão sobre o Gemini.

**Meta AI passa de 5 para 13 fontes por resposta**, com o mesmo número de
respostas sem fonte (63 e 70). A subida concentra-se em plataformas: o
`youtube.com` está em 76 de 220 respostas (28 na semana anterior), o
`medium.com` em 55 (22) e o `github.com` em 37 (22).

### Que tipo de fonte domina, por motor

| Motor | Tipo dominante, 26 Out | Exemplos (respostas) |
|---|---|---|
| AI Overviews | UGC e vídeo | youtube.com 54, reddit.com 36, instagram.com 27, facebook.com 19 (de 198) |
| Perplexity | fórum e comparadores de consumo | reddit.com 63, deco.proteste.pt 28, comparaja.pt 20, doutorfinancas.pt 16 (de 210) |
| Claude | queixas e defesa do consumidor | portaldaqueixa.com 24, deco.proteste.pt 19, en.wikipedia.org 18 (de 220) |
| Grok | perfis profissionais e imprensa económica | pt.linkedin.com 79, eco.sapo.pt 55, jornaleconomico.sapo.pt 40, marketeer.sapo.pt 34 (de 200) |
| ChatGPT | sites de fornecedores e documentação | flowup.agency 27, google.com 23, site próprio do cliente 23, developers.google.com 22 (de 240) |
| Meta AI | plataformas de vídeo e de programadores | youtube.com 76, medium.com 55, github.com 37 (de 220) |
| AI Mode | comparadores e fórum | deco.proteste.pt 19, google.com 15, reddit.com 13 (de 200) |

**Confirmações dos playbooks, segunda semana seguida:** o AI Overviews é o
motor mais UGC (YouTube e Reddit no topo nas duas semanas); o Perplexity
volta a ter o `reddit.com` como domínio mais citado (56 e 63); o Grok volta
a ter o LinkedIn e a imprensa económica portuguesa no topo depois de
excluído o aviso de cookies. São três padrões em duas semanas seguidas, e
ficam como candidatos a promoção no próximo self-audit, depois de a semana
de 2 Nov os repetir sem mudança de via.

**Observação de uma semana só:** o Claude na aplicação sobe o
`portaldaqueixa.com` de 17 para 24 respostas e passa a ter a Wikipédia
inglesa no topo (18). Em perguntas de consumo, o Claude que o utilizador vê
vai a sites de queixas antes de ir ao fornecedor.


## 2026-10-12 (três auditorias: consultoria B2B, formação e serviços de IT, retalho alimentar)

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro e sem
sentinela. 134 respostas por motor (126 no AI Overviews), exceto o Grok,
com 55 (ver abaixo). O conjunto é diferente do da semana de 5 Out (três
auditorias contra quatro), portanto a coluna de comparação usa só as duas
auditorias presentes nas duas semanas, com 104 respostas por motor.

**A semana em que o Grok e o Gemini passaram para a aplicação** (8 Out). A
metade com pesquisa destes dois motores deixou de ser a API e passou a ser
a sessão real, em duas das três auditorias. As linhas deles NÃO se
comparam com as semanas anteriores: mudou a via, não o motor.

### Densidade de fontes por resposta

| Motor | 5 Out (2 auditorias) | 12 Out (as mesmas 2) | 12 Out (as 3) | Sem fonte nenhuma (as 3) |
|---|---|---|---|---|
| Grok | 33,6 | 28,9 | 30,1 | 3 de 55 |
| Perplexity | 18,8 | 18,3 | 18,5 | 0 de 134 |
| Copilot | 9,4 | 9,6 | 9,5 | 0 de 134 |
| AI Overviews | 7,0 | 7,6 | 7,5 | 25 de 126 |
| Claude (sessão real) | 5,8 | 6,9 | 6,5 | 53 de 134 |
| Meta AI (sessão real) | 5,9 | 6,1 | 6,0 | 36 de 134 |
| Gemini | 12,0 | 2,0 | 4,5 | 50 de 134 |
| AI Mode | 3,4 | 3,2 | 3,8 | 12 de 134 |
| ChatGPT (sessão real) | 3,1 | 3,9 | 3,6 | 9 de 134 |

Os motores medidos pela mesma via nas duas semanas ficaram onde estavam
(Perplexity, Copilot, AI Overviews, AI Mode, Meta AI), e é a terceira
semana com a mesma ordem.

**Gemini: 12 fontes por resposta na API, 2 na aplicação.** Na mesma
semana, a auditoria que continuou na API deu 13,2 por resposta e 1 de 30
sem fontes; as duas medidas na aplicação deram 1,4 e 2,5, com 49 de 104
respostas sem fonte nenhuma. A recolha declara-se cega em 2 de 189
observações (fontes em botões sem ligação), portanto a diferença é
maioritariamente o que a aplicação mostra ao utilizador e não um defeito
de extração. Para quem lê esta tabela: o Gemini que o utilizador vê cita
muito menos do que o Gemini da API, e uma comparação entre semanas que
atravesse 8 Out mede a troca de via.

**Grok: a aplicação parou a meio.** A recolha da sessão real do Grok fez
51 observações a 9 Out e nenhuma depois: uma auditoria ficou com metade
das perguntas com pesquisa medidas e outra com nenhuma. É o tecto de
mensagens da conta gratuita, risco declarado quando a via mudou. A
densidade do Grok desta semana é de 55 respostas e vale como observação,
não como série.

### Lidas contra citadas

| Motor | Citadas / lidas, 12 Out | 5 Out |
|---|---|---|
| Grok | 299 de 1658 (18%) | 1117 de 5127 (22%) |
| Meta AI | 389 de 805 (48%) | 427 de 940 (45%) |
| Claude | 664 de 866 (77%) | 678 de 874 (78%) |
| Gemini (aplicação, novo) | 540 de 600 (90%) | (a API não separava) |

Meta AI e Claude repetem o rácio pela terceira semana. O Grok desce
quatro pontos, mas a via mudou e a base é um terço da anterior. O Gemini
na aplicação separa lidas de citadas, o que a API não fazia, e cita quase
tudo o que mostra: ao contrário do Grok, ali a lista curta já é a lista
das citadas.

### O que domina, por tipo de fonte

- **Perplexity: o YouTube continua ausente, terceira semana.** 1 de 134
  respostas (1 de 154 e 2 de 139 nas duas anteriores). O LinkedIn está em
  31. Reforça a contradição com o bloco do Perplexity em
  `engine_playbooks.md` (YouTube a liderar, estudo global).
- **Meta AI: repositórios e artigos abertos, terceira semana.** GitHub ou
  Medium em 42 de 134 respostas (44 de 154, 50 de 139), LinkedIn em 28. O
  YouTube aparece em 18, o que nas semanas anteriores não se destacava.
- **Família Google: vídeo e comunidade na pesquisa, menos no Gemini da
  aplicação.** YouTube em 32 de 126 respostas do AI Overviews e em 21 de
  134 do AI Mode; Reddit em 23 do AI Overviews. O Reddit no Gemini caiu
  de 49 de 154 para 22 de 134, e a queda coincide com a troca de via, não
  se lê como mudança do motor.
- **Claude: a Wikipédia inglesa não se confirmou.** `en.wikipedia.org` em
  7 de 134 respostas, contra 25 de 154 na semana anterior. A subida de 5
  Out era da auditoria que esta semana não está no conjunto; a observação
  fica por confirmar e não passa a padrão.

### Contaminação de mercado: o Copilot, terceira semana

**30% das fontes do Copilot são domínios .br** (376 de 1269), contra 28% e
22% nas duas semanas anteriores; os .pt são 283. No Perplexity o valor é
8% (188 de 2477), no Grok 2% e no AI Mode 3 fontes em 503. Três semanas
seguidas e a subir. A ressalva da entrada anterior mantém-se: o
fornecedor que recolhe o Copilot não fixa o país, e falta separar o que é
do motor do que é da localização da recolha antes de isto virar conselho.

### O que fica para promoção

Três padrões cumprem agora três semanas seguidas: o YouTube quase ausente
no Perplexity, as fontes visíveis da Meta AI na sessão real, e a fatia .br
do Copilot. Os dois primeiros contradizem blocos de `engine_playbooks.md`;
o terceiro precisa primeiro da verificação de localização. Continuam a
ser decisão da passagem do self-audit, com registo no
`methodology-changelog.md`.

## 2026-10-05 (quatro auditorias: consultoria B2B, formação e serviços de IT, retalho alimentar, alojamento de curta duração)

Primeira entrada desde 4 de Setembro: as semanas de 7, 14, 21 e 28 de
Setembro ficaram por escrever e não se reconstroem aqui. A comparação
abaixo é com a semana de 28 de Setembro, que mediu três destas quatro
auditorias. O conjunto mudou (uma auditoria a mais), portanto **as listas
de domínios não se comparam entre as duas semanas**; a densidade por
resposta e as quotas por tipo de fonte comparam-se, porque são médias.

Base: só respostas com pesquisa (`augmented`), analisadas, sem erro e sem
sentinela. 154 respostas por motor na semana (135 no AI Overviews), 139
na anterior (130 no AI Overviews).

### Densidade de fontes por resposta

| Motor | 28 Set | 5 Out | Respostas sem fonte nenhuma (5 Out) |
|---|---|---|---|
| Grok | 33,9 | 33,3 | 1 de 154 |
| Perplexity | 18,7 | 18,8 | 0 de 154 |
| Gemini | 12,5 | 12,9 | 15 de 154 |
| Copilot | 9,4 | 9,3 | 0 de 134 |
| AI Overviews | 6,9 | 7,0 | 26 de 135 |
| Meta AI (sessão real) | 6,7 | 6,1 | 37 de 154 |
| Claude | 4,1 | 5,7 | 56 de 154 |
| AI Mode | 3,7 | 4,5 | 10 de 154 |
| ChatGPT | 3,1 | 3,2 | 11 de 154 |

Estável em quase todos os motores, o que torna a ordem útil como
referência: entre o Grok e o ChatGPT há um factor de dez na mesma malha
de perguntas. A subida do Claude (4,1 para 5,7) é a única mexida
relevante e coincide com a auditoria nova; não se lê como mudança do
motor antes de uma segunda semana. A linha do ChatGPT mistura duas vias
(API e aplicação), e numa das auditorias a via da aplicação gravou zero
fontes em todas as respostas: o número é um piso, não a densidade do
motor.

### Lidas contra citadas: a barreira de entrada, por motor

Três motores separam o que leram do que citaram:

| Motor | Citadas / lidas, 5 Out | 28 Set |
|---|---|---|
| Grok | 1117 de 5127 (22%) | 1031 de 4706 (22%) |
| Meta AI | 427 de 940 (45%) | 460 de 928 (50%) |
| Claude | 678 de 874 (78%) | 412 de 573 (72%) |

O Grok lê cinco páginas por cada uma que cita, e o rácio repetiu-se ao
ponto percentual nas duas semanas. Consequência prática: no Grok, estar
nas fontes lidas é fácil e quase não diz nada; o trabalho é passar à
lista das citadas, e uma métrica de "presença nas fontes" sem esta
separação sobrestima a marca por um factor de quatro a cinco. No Claude
a distância é pequena: o que ele lê, quase sempre usa.

### O que domina, por tipo de fonte

- **Família Google: vídeo e comunidade.** O YouTube está em 39 de 135
  respostas do AI Overviews (42 de 130 na semana anterior) e em 18 de 154
  do AI Mode (19 de 139); o Reddit em 49 de 154 do Gemini (55 de 139) e
  em 24 do AI Overviews. Duas semanas seguidas, e confirma o bloco do
  Gemini em `engine_playbooks.md` (YouTube como domínio mais citado nas
  respostas de IA da Google). No AI Overviews entram também o Instagram e
  o Facebook (21 e 9 respostas), sobretudo nas perguntas de consumo.
- **Perplexity: imprensa, plataformas de categoria e o LinkedIn, e quase
  nenhum vídeo.** O YouTube aparece em **1 de 154** respostas (2 de 139 na
  semana anterior). **Contradiz** o bloco do Perplexity em
  `engine_playbooks.md`, que diz que o YouTube lidera as citações (32,4%,
  Ahrefs, Jun 2026). Na nossa malha, portuguesa e dominada por perguntas
  de serviço B2B e de consumo local, o Perplexity cita imprensa
  portuguesa, associações de consumidores, páginas de categoria de
  plataformas e o LinkedIn (32 respostas). Segunda semana seguida: entra
  como candidata a correção do bloco, com a ressalva de que o estudo
  citado é global e o nosso não, e as duas coisas podem ser verdade.
- **Meta AI (sessão real): repositórios e artigos abertos.** O GitHub ou o
  Medium aparecem em 44 de 154 respostas (50 de 139), sobretudo ficheiros
  Markdown de documentação e guias, e o LinkedIn em 29. Duas semanas
  seguidas. **Contradiz em parte** o bloco da Meta AI, que diz que ela
  "não expõe fontes": na aplicação, o painel de raciocínio mostra fontes
  em 117 das 154 respostas desta semana. O que a API não dá, a sessão
  real dá.
- **Claude: a Wikipédia inglesa como âncora.** `en.wikipedia.org` é o
  domínio que o Claude mais cita esta semana, em 25 de 154 respostas (7
  de 139 na anterior, com a auditoria nova a explicar parte da subida).
  Nenhum outro motor a usa em mais de 7 respostas. Observação de uma
  semana.
- **Grok: o domínio próprio das empresas nomeadas e a imprensa de
  negócios.** O Grok é o motor que mais lê sites de empresas da própria
  categoria e imprensa económica portuguesa; o LinkedIn entra em 32
  respostas.

### Contaminação de mercado: o Copilot, duas semanas seguidas

Em perguntas escritas em português de Portugal sobre o mercado português,
**28% das fontes do Copilot são domínios .br** (347 de 1244, em 78 de 134
respostas), contra 22% na semana anterior (282 de 1261, em 83 de 139). Os
domínios .pt são 289. No Perplexity o mesmo valor é 8% (221 de 2900) e no
Grok 3% (141 de 5127); no AI Mode, 1 fonte em 695. A família Google
resolve o mercado e o Copilot não.

Antes de isto virar conselho a uma marca, falta saber quanto é do motor e
quanto é da localização da recolha (ver o padrão "a PERGUNTA não diz o
mercado" em `gap_action_mapping.md`): a lista dos domínios .br mais citados
roda de semana para semana (só 3 dos 10 domínios mais citados pelo
Copilot repetem), que é o comportamento de uma pesquisa genérica em
português e não de uma fonte de referência. A verificação manual a partir
de Portugal está no plano de um cliente.

### O que fica para promoção

Dois padrões cumprem a regra das duas semanas e contradizem um playbook:
o YouTube quase ausente no Perplexity e as fontes visíveis da Meta AI na
sessão real. Ficam aqui como evidência interna para a reconciliação do
self-audit; a edição dos blocos, com registo no `methodology-changelog.md`,
é decisão dessa passagem.

### Adenda de 8 Out: um estudo de desporto, e as casas de apostas como fonte

Fechou depois da entrada acima uma quinta auditoria da mesma semana, um
estudo público sobre clubes de futebol portugueses (dez perguntas: o
favorito em sete provas, o maior e o melhor clube, os adeptos mais
apaixonados). Fica à parte porque a categoria não se parece com nenhuma
das quatro de cima, e não entra nas tabelas.

Base: respostas com pesquisa, sem erro, que citam pelo menos uma fonte.

| Motor | Com fontes | Citam um sítio de apostas ou prognósticos | Citam o sítio oficial de um clube |
|---|---|---|---|
| Copilot | 40 | 23 | 0 |
| Grok | 40 | 22 | 9 |
| Gemini | 40 | 17 | 7 |
| Perplexity | 30 | 15 | 12 |
| Meta AI (sessão real) | 9 | 5 | 0 |
| ChatGPT | 10 | 4 | 1 |
| AI Mode | 30 | 0 | 0 |
| AI Overviews | 21 | 1 | 2 |
| Claude | 7 | 0 | 0 |

"Sítio de apostas ou prognósticos" é uma lista de domínios por nome
(apostalegal.pt, academiadasapostas.com, forebet.com, sportytrader.pt,
prognosticosfutebol.pt, estimador.pt, mercados de previsão), não uma
classificação semântica; a imprensa desportiva (abola.pt em 95 respostas,
observador.pt em 60, a maior parte nas suas páginas de prognósticos) fica
fora da contagem e empurraria os números para cima.

Duas leituras, ambas de uma semana só e por isso observação datada:

- **Nas perguntas de "quem é o favorito", as odds publicadas são uma
  matéria-prima de primeira linha** para Copilot, Grok, Gemini e
  Perplexity, perto de metade das respostas com fontes. A ideia de
  favorito que o motor devolve é, em boa parte, a do mercado de apostas
  da semana.
- **A família Google quase não as cita** (AI Mode 0 de 30, AI Overviews
  1 de 21) na mesma malha de perguntas. Não se atribui causa a partir
  daqui; a confirmar numa segunda semana antes de passar ao bloco do
  motor em `engine_playbooks.md`.

Ressalva de medição: o Copilot desta semana foi recolhido por um
fornecedor que não fixa o país, e as respostas refletem o Brasil; a linha
dele vale como observação do motor, não do mercado português.

Fora das fontes, o padrão que o estudo mostra é a desatualização sem
pesquisa: nas mesmas perguntas, as respostas sem pesquisa falam de
épocas de 2023/24 a 2025/26 como se fossem a atual. Para qualquer
pergunta sobre o presente, a via sem pesquisa mede uma fotografia antiga.

## 2026-09-04 (comércio automóvel local, leitura completa da mesma semana)

A entrada de 3 de Setembro foi escrita sobre uma leitura parcial da mesma
semana (420 respostas). A leitura completa cobre 445 respostas com
conteúdo, em 15 combinações de motor e modo, incluindo as duas superfícies
do Google, que na entrada anterior não estavam contadas. Duas coisas mudam,
e a primeira é uma correção.

**Correção: o site próprio do cliente É citado, mas só numa família de
superfícies.** A entrada anterior dizia que não aparecia em citação nenhuma
de motor nenhum. Na leitura completa aparece em quatro respostas, todas nas
superfícies do Google (AI Overviews e AI Mode), e em nenhuma das outras
nove superfícies. A lição generaliza: uma conclusão sobre "o site não é
citado por ninguém" tem de declarar que superfícies entraram na conta, e a
ausência de uma família inteira muda o sentido da frase.

**Ser fonte não é ser recomendado, e há um caso limpo.** Numa pergunta de
recomendação local, a ficha do Google Business do próprio negócio foi a
**primeira das dezasseis fontes** da resposta do AI Mode, e o texto
recomendou quatro casas concorrentes sem nomear o dono da ficha que abriu a
resposta. O motor leu a entidade e escolheu os vizinhos. É o mesmo
mecanismo que a coluna "citação sem menção" já vinha a mostrar em B2B, aqui
na sua forma mais crua: a fonte lida pertence à marca ausente.

### Densidade de fontes por resposta, medida na mesma malha de perguntas

| Motor (com pesquisa) | Fontes por resposta |
|---|---|
| Perplexity | 17,7 (532 em 30) |
| Gemini | 10,6 (4 das 30 respostas sem fonte nenhuma) |
| Copilot | 9,7 |
| AI Overviews | 6,9 (12 das 30 respostas sem fontes) |
| AI Mode | 5,0 |
| Claude | 1,6 |

Um factor de onze entre os extremos, na mesma pergunta e no mesmo dia. Uma
estratégia de fontes desenhada para o Perplexity não descreve o Claude, e
uma auditoria que mede "citações" sem dizer o motor mistura duas realidades
diferentes.

### O que domina, por tipo de fonte

- **Google (as duas superfícies): o diretório é do próprio Google.** Nas
  seis perguntas de "onde" e "qual", as fichas locais do `google.com` são
  124 de 356 fontes, e numa delas são 16 de 16. Consequência prática para
  negócio local: nessas perguntas optimiza-se a ficha (nota, número de
  avaliações, horário, fotos), não o site. Fora das perguntas de
  localização, a mesma superfície passa a citar artigos de blogue dos
  concorrentes.
- **Perplexity: comunidade primeiro.** `reddit.com` é o domínio mais citado
  de toda a auditoria (36 citações), acima de qualquer agregador da
  categoria. Confirma o bloco do Perplexity em `engine_playbooks.md`.
- **Agregadores da categoria são a espinha dorsal de quase todos os
  restantes**: classificados, portais de stands e plataformas de avaliação.
  O sítio próprio de cada empresa nomeada aparece quase sempre ao lado, o
  que sugere a regra prática: o agregador põe a marca na lista, o site
  próprio sustenta a frase que a descreve.
- **Uma credencial de plataforma de avaliações vira linguagem de escolha.**
  Um prémio de "melhor do país" atribuído por uma plataforma de avaliações
  foi repetido quase palavra por palavra por quatro motores diferentes como
  a razão declarada para escolher uma marca. Nesta semana, uma única marca
  concentrou 28% de todas as escolhas da categoria com essa credencial. É a
  observação mais accionável do ficheiro para negócio local: uma página de
  prémio indexada num diretório converte-se em recomendação.

### Dois riscos de qualidade, medidos

**Contaminação de mercado em consultas PT-PT.** Numa categoria local
portuguesa, uma parte substancial das fontes é brasileira: 21 das 30
respostas de um motor citam pelo menos uma fonte brasileira, e noutro 75
das 532 fontes. O efeito não é cosmético, é jurídico: as respostas devolvem
IPVA, Detran e prazos de garantia do Código de Defesa do Consumidor
brasileiro a quem compra em Portugal. Para uma marca portuguesa isto é
espaço vazio: os motores não encontraram material português suficiente.

**Motores sem pesquisa inventam fichas locais.** Um motor em modo de
memória devolveu moradas, telefones e notas do Google para stands locais
com telefones em sequência e a mesma morada repetida para seis casas
diferentes. Prova quantitativa da fabricação: entre os 32 nomes que esse
motor produziu e os 38 que um motor com pesquisa produziu nas mesmas
perguntas, **zero coincidem**. Regra operacional: nomes de negócios locais
vindos de modo de memória não entram numa lista de concorrentes sem
confirmação externa, e devem ser gravados com a razão à vista.

## 2026-09-03 (comércio automóvel local)

Primeira entrada deste ficheiro fora do setor de consultoria B2B em
GEO/IA que preencheu todas as anteriores: uma auditoria de onboarding
(semana 1) num negócio local de venda de carros usados em Portugal,
`audience_type` local/físico. Trinta perguntas por motor, a maioria
informativa (garantia, financiamento, retoma, inspeção) e nove de
recomendação local (por cidade). Base pequena de propósito: das 420
respostas medidas, só 83 (20%) trazem pelo menos uma marca (cliente ou
concorrente): as 21 perguntas informativas não nomeiam nenhuma marca em
nenhum motor, e não entram nos números de citação abaixo. Sem semana
anterior para este cliente; primeira leitura, sem comparação de
estabilidade.

**Domínio próprio do cliente**: não apareceu em nenhuma citação de nenhum
motor esta semana, nas 30 perguntas medidas: nem nas nove perguntas de
recomendação local onde a marca foi nomeada em texto. Os motores que a
nomeiam fazem-no a partir de conhecimento próprio ou de agregadores
(Carmine.pt, Google Maps), não a citam como fonte.

### O que domina, por motor, nas perguntas de recomendação local

**Perplexity** apoia-se sobretudo em `reddit.com`, `auto.pt`, `carmine.pt`
e `standvirtual.com`, por esta ordem: o mesmo padrão de dispersão por
sites de agregação já registado no setor de consultoria, mas aqui com
Reddit à frente de tudo. Cita ainda `g1.globo.com` (site de notícias
brasileiro) numa resposta sobre preços de crédito automóvel em Portugal:
é um sinal de mistura de mercado PT/BR na pesquisa deste motor para esta
categoria, coerente com o que se observou também em respostas de modo
memória de outros dois motores (ver abaixo).

**Gemini** cita `carmine.pt` como agregador principal, seguido de
`reddit.com`, e depois vários domínios de stands individuais
(`caetano.pt`, `sobarroso.pt`, `anjuscar.com`, `matrizauto.pt`,
`santogal.pt`): ao contrário do setor de consultoria, onde o Gemini
citava sobretudo sites de agência, aqui a maior parte das citações são os
próprios sites dos concorrentes do cliente, o que faz sentido numa
categoria de "recomenda-me um stand" em vez de "explica-me um conceito".

**Google AI Overviews e AI Mode** citam sobretudo `google.com` (a própria
Google, incluindo mapas de resultados de pesquisa) e `youtube.com`, tal
como no setor de consultoria: confirma, num setor totalmente
diferente, o padrão já registado de auto-referência forte nas duas
superfícies da Google.

**Copilot** cita `standvirtual.com`, `auto.pt` e `carmine.pt`: os três
maiores agregadores nacionais de anúncios de automóveis, e nenhum site de
agência ou consultoria (não existe essa categoria neste setor).

**ChatGPT** destaca-se por citar `clientebancario.bportugal.pt`, o sítio
de proteção ao consumidor bancário do Banco de Portugal, numa resposta
sobre crédito automóvel: é o único motor, nesta semana, a ir a uma fonte
regulatória oficial em vez de agregadores comerciais ou fóruns.

### Fiabilidade: nomes de stands inventados em modo memória

Achado novo, fora do que os `engine_playbooks.md` documentam até agora.
Em modo `knowledge` (sem pesquisa), o **Mistral** inventou, em cinco
perguntas de recomendação local diferentes, nomes de stands com morada e
telefone que se repetem de forma impossível entre cidades: o mesmo nome
("Auto Sampaio") a aparecer no Porto e em Barcelos com moradas e
telefones completamente diferentes, ou quatro negócios "distintos" na
mesma rua com o mesmo número de telefone. Não são stands reais
verificáveis: são preenchimento plausível de um molde ("Auto + nome
próprio, Rua de X, telefone sequencial"), não recolha de factos. Um
comprador que confiasse nesse motor seria enviado para contactos que não
existem.

Isto é diferente da inconsistência de mercado PT/BR (Deepseek e Mistral,
noutras perguntas em modo memória desta mesma auditoria, responderam com
documentos e instituições brasileiras (CRLV, DETRAN, Renavam) a uma
pergunta sobre o mercado português): ali o motor confunde o país, aqui
inventa entidades que nunca existiram em nenhum país. Fica registado como
observação de uma semana, num setor novo neste ficheiro; sem segunda
leitura ainda para aplicar a regra das duas auditorias.

### Limitações desta entrada

Primeira semana de um setor novo (comércio local, não B2B/SaaS), uma
única auditoria, sem clientes anteriores para comparar. Os números por
tipo de fonte (agência/documentação/UGC) não se aplicam bem a este
setor: a maioria das citações são sites de concorrentes ou agregadores
nacionais, categorias que os `engine_playbooks.md` descrevem sobretudo
para o setor B2B. Uma segunda auditoria deste ou de outro cliente local
permitirá confirmar se os padrões acima (auto-referência da Google,
dispersão do Perplexity por agregadores, o achado de nomes inventados do
Mistral) se repetem antes de qualquer proposta de edição aos blocos de
motor.

## 2026-08-31

Primeira entrada com **nove motores a citar em paralelo** e com a Meta AI
medida como motor, não como montra. Base: três auditorias na janela, em
duas categorias de serviços B2B em Portugal, todas em linhas mensuráveis
(sem erro, sem mock, com `cited` preenchido e sem prefixo sentinela).
Total: **8 456 citações** distribuídas por **3 383 domínios distintos**.

Volume e dispersão por motor, com a razão citações por domínio como medida
de reutilização (quanto mais alta, mais o motor volta às mesmas fontes):

| Motor | Citações | Domínios distintos | Reutilização |
|---|---|---|---|
| Perplexity | 1 996 | 1 023 | 1,95 |
| Meta AI | 1 465 | 833 | 1,76 |
| Gemini | 1 295 | 691 | 1,87 |
| Copilot | 966 | 672 | 1,44 |
| Grok | 678 | 444 | 1,53 |
| Google AI Overviews | 674 | 260 | 2,59 |
| Google AI Mode | 621 | 246 | 2,52 |
| ChatGPT | 458 | 196 | 2,34 |
| Claude | 303 | 204 | 1,49 |

### O que domina, por motor

**As superfícies da Google citam sobretudo a própria Google.** O
`google.com` é o domínio mais citado nas duas: 236 de 674 citações nas AI
Overviews (35%) e 191 de 621 no AI Mode (31%). Nenhum outro motor tem
qualquer domínio próprio perto do topo com este peso. Consequência prática
para quem lê estes números: a contagem bruta de citações destas duas
superfícies não é comparável com a dos outros motores sem descontar as
auto-referências.

**O YouTube é fonte de primeira linha só na família Google.** Está no top
2 das AI Overviews (49), do AI Mode (58) e do Gemini (41). Fora dessa
família aparece apenas na Meta AI (19) e em nenhum dos restantes cinco
motores entra no top 8. Quem trabalha vídeo está a trabalhar para a
Google, e quase só para ela.

**A documentação de fornecedor é a espinha do ChatGPT.** Três domínios de
documentação (`developers.google.com` 47, `learn.microsoft.com` 36,
`help.openai.com` 14) somam 97 das 458 citações, 21% do total, e é o motor
com a maior concentração depois das superfícies da Google. O
`learn.microsoft.com` é transversal: lidera no Perplexity (67) e está no
top 8 de mais quatro motores.

**A Meta AI, na primeira semana medida como motor, tem um perfil que não
se parece com nenhum outro:** `medium.com` (44) e `github.com` (43) em
primeiro e segundo, mais `pt.wikipedia.org` (18). É o único dos nove com
GitHub no top 8. Onde os outros vão à documentação oficial, este vai ao
que programadores escreveram sobre ela.

**O Perplexity é o único que chega a plataformas nacionais de avaliação de
empregador**, com 30 citações de uma plataforma portuguesa de reviews de
empresas, e é também o que mais usa Reddit (31). O Reddit aparece ainda no
Gemini (26) e, com peso residual, nas duas superfícies Google (7 e 7).
Fora destes quatro, não entra em nenhum top 8.

**O Claude é o mais disperso e o único que vai a fontes primárias.**
Reutilização de 1,49, a mais baixa do conjunto, e é o único com `arxiv.org`
(5) e `en.wikipedia.org` (7) no top 8. Onde os outros procuram
documentação de produto, este procura referência e investigação.

**O LinkedIn atravessa cinco dos nove** (Perplexity, Grok, Copilot e as
duas superfícies Google), sempre em volume médio e nunca no topo. É fundo
de sala, não é âncora.

### Aviso de método: recolha em sessão real pode citar por contágio

Duas destas montras (Claude e Meta AI) são recolhidas em sessão real de
utilizador, e isso traz um risco que a via API não tem: se a conta tiver
memória de conversas ligada, as respostas passam a responder ao caso que a
sessão julga estar a acompanhar, e isso muda as fontes citadas.

Medido nesta janela, numa das auditorias: 28 de 50 respostas em sessão real
registaram leitura ou criação de memória, e 21 de 48 respostas a perguntas
que não mencionavam um determinado tema acabaram a tratar desse tema,
contra 3 de 48 nas mesmas perguntas feitas por API a outro motor. As
respostas mais afectadas deixaram de nomear empresas por completo e
citaram em média 1,4 fontes, contra 4 a 19 nos motores por API na mesma
auditoria.

A leitura para quem compara vias: **um número de sessão real só é
comparável com um número de API se a sessão estiver sem memória e com uma
conversa nova por pergunta.** Não é detalhe operacional, é condição de
validade, e a verificação tem de ser o primeiro passo de cada recolha e
não uma correção depois do facto.

### Contra os playbooks

Nada aqui contradiz os blocos de motor existentes. Duas observações são
novas e ficam como observação datada de uma semana, à espera da segunda
para poderem ser promovidas:

1. A concentração em domínios próprios nas superfícies da Google, com
   denominador medido.
2. O perfil da Meta AI assente em plataformas de conteúdo de programadores
   (Medium e GitHub) em vez de documentação oficial.

## 2026-08-24

Terceira auditoria semanal medida neste ficheiro no mesmo universo das duas
anteriores: setor de consultoria de visibilidade em IA/SEO em Portugal, uma
única auditoria ativa. Base: 756 respostas, 754 mensuráveis (sem erro, sem
mock, com `cited` preenchido e sem prefixo sentinela), contra 754 também na
semana passada. Em modo de pesquisa (augmented), os oito motores/superfícies
devolveram citações em 405 das 432 respostas augmented possíveis (54
perguntas por motor), num total de 3 760 citações brutas. Deepseek e mistral
continuam a correr só em modo de memória (knowledge), sem nenhuma linha
augmented.

O conjunto de motores é idêntico ao da semana passada: 10 motores gravados,
8 superfícies augmented, `copilot_bing` ausente nas duas semanas por estar em
pausa. A comparação 2026-08-17 contra 2026-08-24 é, por isso, uma comparação
como-por-como; nenhuma aparição ou desaparecimento de domínio abaixo se
explica por mudança do conjunto medido.

Esta entrada traz ainda, no fim, uma leitura retrospectiva de duas semanas
anteriores (2026-07-27 e 2026-08-03) que nunca tinham sido escritas aqui e
que são as primeiras com vários clientes em simultâneo. Ficam em secção
própria e agregadas, sem domínios nem setores, por regra de privacidade.

### chatgpt

51 respostas com citações (de 54), 246 citações, 74 domínios únicos (30,1% de
taxa de domínios únicos, a mais concentrada dos oito). Por tipo: 65,9% sites
de agência/consultoria de nicho, 26,8% documentação oficial/institucional,
2,4% investigação primária (arxiv.org), 2,0% registos oficiais, 1,6%
UGC/social, 1,2% auto-referência de motor de busca, 0% imprensa de martech.

Terceira semana seguida a confirmar e a reforçar o bloco do motor. O mesmo
domínio de documentação oficial da Google concentra agora 19,1% de todas as
citações do motor (47 das 246), depois de 17,9% (38 de 212) e 15,4%. Três
leituras, subida monótona de quase quatro pontos percentuais. A taxa de
domínios únicos desce pela terceira vez seguida, 39,8%, 37,3%, 30,1%. A
direção é inequívoca neste nicho: o ChatGPT reutiliza cada vez menos
domínios e apoia-se cada vez mais no mesmo punhado de documentação de
fornecedor.

Pela regra das duas auditorias, este padrão (concentração crescente num
domínio de documentação oficial, taxa de domínios únicos a descer) tem agora
três semanas consecutivas e está pronto para ser proposto como edição ao
bloco do motor. Não é proposto nesta entrada por decisão de âmbito do commit,
ver "Prontos para promoção" no fim.

### claude

Segunda leitura real deste motor. 42 respostas com citações (de 54), 82
citações, 26 domínios únicos. A dispersão colapsa face à semana passada:
31,7% de taxa de domínios únicos contra 69,9%, e o volume de citações cai
para metade (82 contra 163). De motor terceiro mais disperso dos oito passou
a segundo mais concentrado.

Por tipo: 96,3% sites de agência/consultoria de nicho, 2,4% imprensa de
martech, 1,2% investigação primária, 0% documentação oficial/institucional,
0% UGC, 0% vídeo, 0% diretórios.

Confirma-se, em segunda leitura, a contradição registada na entrada anterior.
O bloco do motor descreve o Claude, em modo de pesquisa, a preferir fontes
institucionais e documentação clara e a citar jornalismo de referência mais
do que os outros motores. Nas duas semanas medidas o peso institucional é o
mais baixo dos oito motores (1,2% e agora 0,0%) e a imprensa citada não é
jornalismo de referência. Duas auditorias consecutivas, mesma direção: a
regra das duas auditorias está cumprida para este ponto.

Nota de instrumentação, importante para quem reler estes números: o adaptador
do Claude grava os objectos de `raw_citations` sem o campo `domain` em 981 das
1 105 citações das semanas multi-cliente, ao contrário dos outros sete
motores, que o gravam sempre. Os números do Claude nesta entrada foram
calculados extraindo o anfitrião do campo `url`. Uma leitura que use só o
campo `domain` perde cerca de nove em cada dez citações deste motor e conclui
o contrário. Fica registado como lacuna de recolha do Tracker, não como
achado sobre o motor.

### gemini

52 respostas com citações (de 54), 748 citações, 450 domínios únicos (60,2%
únicos). Por tipo: 84,2% sites de agência/consultoria de nicho, 4,7% vídeo
(youtube.com), 3,1% imprensa de martech, 2,7% diretórios de reviews, 2,5%
UGC/social, 2,1% auto-referência de motor de busca, 0,3% documentação
oficial, 0,3% investigação primária, 0,1% registos oficiais.

O bloco do motor regista o YouTube como fonte de peso. Continua presente e
continua a ser o domínio isolado mais citado a seguir aos de agência, mas
desce pela terceira semana seguida: 9,1%, 7,0%, 4,7% das citações do motor,
o que em valor absoluto são 68, 51 e 35 citações. Três leituras, descida
monótona, quase a metade do ponto de partida. Confirma a direção do
playbook (YouTube presente e relevante) e desmente-lhe a magnitude neste
nicho, com uma tendência clara e não um ruído.

Comparado com 2026-08-17 (50 respostas com citações, 731 citações, 402
domínios únicos, 55,0% únicos): volume quase idêntico, dispersão a subir
cinco pontos percentuais.

### google_aio

51 respostas com citações (de 52 mensuráveis; 2 das 54 devolveram o sentinela
`NO_AIO_TEXT`, o que é dado e não falha), 401 citações, 231 domínios únicos
(57,6% únicos). Por tipo: 79,8% sites de agência/consultoria de nicho, 11,7%
vídeo, 4,7% UGC/social (Reddit e LinkedIn), 1,5% imprensa de martech, 1,5%
documentação oficial, 0,5% diretórios, 0,2% auto-referência.

O ponto do playbook sobre citar discussões diretamente na resposta continua
verdadeiro mas enfraquece: UGC a 8,3%, 8,2% e agora 4,7% nas três leituras.
Duas semanas de estabilidade seguidas de uma queda de metade. Uma queda
isolada não desfaz duas confirmações; fica como observação a vigiar, não
como contradição.

Comparado com 2026-08-17 (440 citações, 229 domínios únicos, 52,0% únicos):
volume desce 9%, número de domínios únicos praticamente igual (231 contra
229), logo a dispersão sobe.

### google_ai_mode

47 respostas com citações (de 54), 434 citações, 246 domínios únicos (56,7%
únicos). Por tipo: 76,5% sites de agência/consultoria de nicho, 13,4% vídeo,
5,1% UGC/social, 2,1% imprensa de martech, 1,2% documentação oficial, 0,9%
auto-referência, 0,5% diretórios, 0,5% investigação primária.

É o motor que mais recua esta semana em volume: 434 citações contra 606, uma
queda de 28%, e 246 domínios únicos contra 370, uma queda de 34%. O número de
respostas com citações desce de 53 para 47 em 54. O peso de vídeo faz o
caminho inverso do Gemini e sobe de 9,6% para 13,4%, com o mesmo número
absoluto de citações de YouTube nas duas semanas (58 e 58): a subida
percentual é efeito do denominador a encolher, não de mais vídeo citado. Vale
a pena separar as duas coisas antes de ler isto como mudança de preferência.

UGC fica praticamente igual pela terceira semana: 5,1%, 5,1%, 5,1%. É a
métrica mais estável de todo o ficheiro.

Continua sem forma de medir aqui o comprimento médio da passagem citada
(~117 palavras no benchmark do playbook): não é campo do `raw_citations`.

### grok

54 respostas com citações (de 54), 296 citações, 203 domínios únicos (68,6%
únicos). Por tipo: 90,5% sites de agência/consultoria de nicho, 3,4% imprensa
de martech, 2,0% documentação oficial, 1,7% diretórios de reviews, 1,4%
UGC/social, 0,7% investigação primária, 0,3% auto-referência, 0% vídeo.

**Zero citações de x.com ou twitter.com pela terceira semana consecutiva**,
tanto no conjunto completo como nos domínios mais citados, em 761 citações
somadas das três semanas. O bloco do motor descreve peso invulgar dado a
conversas no X. Em nenhuma das três auditorias medidas isso aparece nas
citações de pesquisa deste nicho. A regra das duas auditorias foi cumprida na
entrada anterior; esta é a terceira confirmação.

Comparado com 2026-08-17 (232 citações, 164 domínios únicos, 70,7% únicos):
volume sobe 28%, dispersão praticamente igual.

### copilot

54 respostas com citações (de 54), 529 citações, 382 domínios únicos (72,2%
únicos, o mais disperso dos oito pela terceira semana seguida). Por tipo:
95,5% sites de agência/consultoria de nicho, 1,1% UGC/social (LinkedIn), 0,9%
imprensa de martech, 0,8% diretórios de reviews, 0,6% vídeo, 0,6% registos
oficiais, 0,4% documentação oficial, 0,2% auto-referência.

Curiosidade que vale registar: 529 citações esta semana e 529 na semana
passada, número exatamente igual. Com 376 e 382 domínios únicos, e uma
composição por tipo que varia menos de dois pontos percentuais em todas as
categorias, é o motor mais previsível dos oito.

A presença de LinkedIn como fonte secundária, observação registada como nova
em 2026-08-10 e mantida em 2026-08-17, aparece pela terceira semana seguida:
13, 9 e agora 6 citações. Presença consistente, magnitude a descer. A regra
das duas auditorias está cumprida quanto à existência do padrão. Fica pronto
para proposta de edição ao bloco do motor, com a ressalva de que a magnitude
não é estável e deve ser descrita como fonte secundária recorrente, não como
peso relevante.

### perplexity

54 respostas com citações (de 54), 1 024 citações, 574 domínios únicos (56,1%
únicos). Por tipo: 90,2% sites de agência/consultoria de nicho, 3,6%
UGC/social (Reddit e LinkedIn), 2,5% documentação oficial, 2,0% imprensa de
martech, 0,8% vídeo, 0,6% diretórios de reviews, 0,1% registos oficiais,
0,1% auto-referência, 0,1% investigação primária.

Comparado com 2026-08-17 (1 022 citações, 577 domínios únicos, 56,5%
únicos): 1 024 contra 1 022 citações e 574 contra 577 domínios únicos. A par
do Copilot, o motor mais estável do ficheiro.

Terceira semana a contrariar a magnitude dos benchmarks do bloco do motor,
que registam o YouTube a 32,4% e o Reddit a "cerca de 47% nalguns estudos de
categoria". Medimos vídeo a 5,6%, 1,0% e agora 0,8%, e UGC a 4,8%, 5,0% e
agora 3,6%. Três leituras, todas uma ordem de grandeza abaixo. A leitura
mantém-se: não é contradição do motor, é sinal de que a magnitude do
benchmark depende do nicho da pergunta, e que num nicho B2B em português com
pouca comunidade ativa o Perplexity dispersa-se por sites de agência.

### Padrões por categoria de pergunta

Recalculados para as duas semanas com o mesmo classificador, para serem
comparáveis entre si.

As perguntas sobre uma funcionalidade específica continuam a ser a categoria
com mais peso de documentação oficial, 8,1% das citações da categoria esta
semana contra 8,2% na anterior, quando as outras quatro categorias ficam
entre 0,4% e 3,1%. É o padrão mais reprodutível do ficheiro: três semanas a
apontar no mesmo sentido, com pouca variação de magnitude. Perguntas de "como
funciona X" puxam para fontes institucionais; perguntas de preço e de
recomendação local não.

O peso conjunto de vídeo e UGC continua mais alto na comparação direta
(11,1%, era 13,8%) e mais baixo na recomendação local (3,2%, era 3,9%). A
ordem das cinco categorias nesta métrica é a mesma nas duas semanas. A
funcionalidade específica sobe de 7,9% para 9,2% e mantém-se, como na semana
passada, mais perto da comparação de preço (4,9%) do que da comparação
direta: confirma-se que o emparelhamento entre funcionalidade específica e
comparação direta observado em 2026-08-10 não se repete.

### Domínios estáveis e domínios rotativos

Primeira leitura desta métrica no ficheiro. Para cada motor, que fração dos
domínios citados esta semana já tinha sido citada na semana anterior, e que
fração do volume de citações desta semana vem desses domínios repetidos.

| motor | domínios únicos | repetidos | % domínios repetidos | % volume de repetidos |
|---|---|---|---|---|
| claude | 26 | 13 | 50,0% | 79,3% |
| copilot | 382 | 273 | 71,5% | 78,1% |
| perplexity | 574 | 373 | 65,0% | 77,9% |
| google_ai_mode | 246 | 133 | 54,1% | 71,0% |
| chatgpt | 74 | 32 | 43,2% | 70,7% |
| gemini | 450 | 243 | 54,0% | 69,9% |
| google_aio | 231 | 97 | 42,0% | 64,3% |
| grok | 203 | 67 | 33,0% | 47,0% |

Duas leituras que valem mais do que a média:

O Grok é o motor que mais roda de fontes. Só um terço dos domínios que cita
esta semana tinha sido citado na semana passada, e menos de metade do seu
volume de citações vem de domínios repetidos. Todos os outros sete estão
acima de 64% de volume repetido. Para quem trabalha visibilidade, isto
significa que uma posição ganha no Grok é a menos durável das oito.

O Copilot e o Perplexity, os dois motores mais dispersos em domínios únicos,
são simultaneamente dos mais estáveis em volume repetido (78,1% e 77,9%).
Dispersão alta e rotação baixa não são a mesma coisa: estes dois motores
citam muitos domínios, mas citam repetidamente os mesmos muitos domínios. Ler
"muitas fontes" como "fontes instáveis" seria erro.

### Leitura retrospectiva: 2026-07-27 e 2026-08-03, universo multi-cliente

Estas duas semanas nunca tinham sido escritas aqui. São as primeiras com
várias auditorias em simultâneo e, ao contrário das entradas acima, cobrem
setores diferentes do de consultoria em IA/SEO. Por regra de privacidade
deste ficheiro, e porque a categoria de pergunta sozinha identificaria os
clientes, aqui só vão tipos de fonte e mecanismos: sem domínios, sem
setores, sem números por cliente. Base: 2 124 respostas mensuráveis em
2026-07-27 e 2 578 em 2026-08-03. A comparação foi restringida aos quatro
clientes presentes nas duas semanas, para que a diferença não seja apenas
composição da amostra.

Cuidado de leitura: nestas duas semanas o `copilot_bing` ainda era recolhido,
mas devolveu o sentinela `NO_BING_COPILOT_TEXT` em 100% das respostas nas
duas (105 e 30). Nunca produziu uma citação medível, por isso não entra em
nenhum número acima nem abaixo, e a sua saída posterior do conjunto não
representa perda de evidência.

O que este universo mostra e o outro não mostrava:

**O peso dos diretórios e agregadores é uma propriedade do setor, não do
motor.** No Copilot, os diretórios valem 14,3% das citações nas duas semanas
deste universo, contra 0,8% a 2,8% nas três semanas do universo de
consultoria. O mesmo motor, a mesma metodologia, dez vezes mais peso de
diretórios. Onde existem agregadores de comparação maduros, o Copilot
apoia-se neles de forma estável; onde não existem, cai para sites de empresa.
Isto qualifica o bloco do motor: a instrução prática não é "otimizar para
diretórios", é "verificar primeiro se o setor tem diretórios que o índice
do Bing reconheça".

**A auto-referência do Google AIO cresce e é o maior movimento das duas
semanas.** Citações alojadas em propriedades do próprio Google passam de
13,6% para 22,4% do total do motor, quase nove pontos percentuais em uma
semana. No universo de consultoria a mesma métrica ficou entre 0,2% e 3,4%.
Vale acompanhar: se se confirmar, é um mecanismo com consequência direta
para atribuição de tráfego.

**O Grok volta a ser o mais rotativo, noutro setor.** Nestas duas semanas,
68,7% do volume de citações do Grok vem de domínios repetidos, o valor mais
baixo dos sete motores medidos (Copilot 94,6%, Google AI Mode 90,6%, ChatGPT
83,7%, Perplexity 78,5%, Google AIO 78,1%, Gemini 76,8%). O mesmo achado
apareceu no universo de consultoria, com magnitudes diferentes e a mesma
ordem no fim da tabela. Dois universos independentes, mesma direção: é a
evidência mais transferível desta entrada.

**Respostas que citam a marca apoiam-se noutro tipo de fonte.** Agregando os
oito motores em 2026-08-03: nas respostas em que a marca auditada é citada, a
imprensa vale 4,7% das citações e os diretórios 4,6%; nas respostas em que
não é citada, a imprensa vale 1,3% e os diretórios 3,1%, e a documentação
oficial sobe de 2,7% para 4,6%. Dito de outra forma, a presença de imprensa e
de diretórios na resposta acompanha a presença da marca, e a presença de
documentação institucional acompanha a sua ausência. É correlação numa
semana, não causalidade, e a direção da seta não está estabelecida: pode ser
que citar diretórios traga a marca, ou que perguntas que já chamam a marca
sejam as que chamam diretórios. Fica como hipótese a testar com um segundo
par de semanas multi-cliente.

**O Claude nestas semanas.** Em 2026-07-27 nenhuma das 159 respostas
augmented trouxe citações, e em 2026-08-03 trouxeram-nas todas as 189. Uma
transição binária, uniforme nos quatro clientes, é assinatura de ferramenta
ligada ou desligada na recolha, não de mudança de comportamento do motor.
Regista-se como facto de instrumentação e não se lê como achado.

### Domínio próprio do cliente

Apareceu nas citações de pesquisa dos oito motores medidos, nas duas semanas,
tal como na semana passada. Mais vezes no Perplexity, seguido do Gemini;
presença mais discreta no Google AI Mode e no Grok. Face à semana anterior
sobe no Perplexity, no Claude, no ChatGPT e no Google AIO, e desce no Gemini
e no Grok. Sem números específicos, por regra de privacidade deste ficheiro.

### Estabilidade

Oito motores com pelo menos duas leituras, sete com três. Os mais estáveis
semana a semana em volume, dispersão e composição são o Copilot (529 citações
nas duas semanas, exatamente) e o Perplexity (1 024 contra 1 022). O menos
estável é o Claude, que perde metade do volume e mais de metade da dispersão,
seguido do Google AI Mode, que perde 28% do volume.

Três tendências monótonas ao longo das três semanas, e são as leituras mais
sólidas desta entrada: a concentração crescente do ChatGPT num único domínio
de documentação de fornecedor (15,4%, 17,9%, 19,1%), a descida do peso de
vídeo no Gemini (9,1%, 7,0%, 4,7%) e a ausência total de citações do X no
Grok (zero em três semanas, em 761 citações).

### Prontos para promoção, não promovidos nesta entrada

Três padrões cumprem a regra das duas auditorias e estão prontos para
proposta de edição aos blocos de motor em `engine_playbooks.md`:

1. **grok**, ausência de citações do X em pesquisa (3 semanas, 761 citações,
   zero ocorrências). Já assinalado como pronto na entrada de 2026-08-17.
2. **claude**, peso institucional mais baixo dos oito motores e ausência de
   jornalismo de referência, contra o que o bloco descreve (2 semanas).
3. **copilot**, LinkedIn como fonte secundária recorrente (3 semanas),
   a descrever pela existência e não pela magnitude.

Não são propostos nesta entrada porque o commit desta execução foi limitado a
este ficheiro. Ficam registados aqui para que a próxima execução, ou uma
intervenção humana, os leve a `engine_playbooks.md` com o respectivo registo
em `methodology-changelog.md`.

Um quarto candidato, a concentração crescente do ChatGPT num domínio de
documentação de fornecedor, tem três leituras monótonas mas mede um único
domínio num único nicho. Fica como observação datada até haver leitura
equivalente noutro setor.

## 2026-08-17

Segunda auditoria semanal medida neste ficheiro, mesmo universo da semana
anterior: setor de consultoria de visibilidade em IA/SEO em Portugal, uma
única auditoria ativa. Base: 756 respostas, todas sem erro e com `cited`
preenchido (a semana passada eram 755 sem erro e 752 com `cited`). Em modo
de pesquisa (augmented), os oito motores/superfícies devolveram citações em
418 das 432 respostas augmented possíveis (54 perguntas por motor), num
total de 3 935 citações brutas. Deepseek e mistral continuam a correr só em
modo de memória (knowledge), sem nenhuma linha augmented, consistente com
os blocos desses dois motores em `engine_playbooks.md`.

Mudança relevante face à semana passada: as 54 respostas augmented do
Claude foram desta vez geradas com pesquisa instrumentada real (WebSearch),
não por síntese na Routine. É por isso a primeira leitura de facto do
Claude neste ficheiro; a entrada anterior ficou registada como falha de
medição, não como achado sobre o motor.

### chatgpt

51 respostas com citações (de 54), 212 citações, 79 domínios únicos (37,3%
de taxa de domínios únicos). Por tipo: 64,6% sites de agência/consultoria
de nicho, 30,2% documentação oficial/institucional, 3,8% investigação
primária (arxiv.org), 0,5% UGC, 0,5% diretórios de reviews, 0,5% imprensa
de martech.

Confirma o bloco do motor: um único domínio de documentação oficial da
Google concentra 17,9% de todas as citações (38 das 212), mais concentrado
do que a semana passada (15,4%). A preferência por fontes institucionais
mantém-se e reforça-se.

Comparado com 2026-08-10 (54 respostas, 201 citações, 80 domínios únicos,
39,8% únicos): número de citações sobe ligeiramente, taxa de domínios
únicos desce dois pontos percentuais, e o peso institucional sobe de 28,4%
para 30,2%. Direção estável, concentração a aumentar.

### claude

Primeira leitura real deste motor neste ficheiro; sem base de comparação de
estabilidade (é a semana 1 de dados reais). 51 respostas com citações (de
54), 163 citações, 114 domínios únicos (69,9% de taxa de domínios únicos, a
terceira mais dispersa dos oito, depois do Copilot e do Grok, à frente do
Google AI Mode).

Por tipo: 93,9% sites de agência/consultoria de nicho, 3,1% imprensa de
martech, 1,2% investigação primária, 1,2% documentação oficial/
institucional, 0,6% diretórios de reviews.

O bloco do motor descreve o Claude, em modo de pesquisa, a preferir fontes
institucionais e documentação clara, e a citar jornalismo de referência mais
do que os outros motores. Esta primeira leitura contradiz essa descrição: o
peso institucional (1,2%) é dos mais baixos dos oito motores medidos esta
semana, só acima do Copilot (0,8%), e a imprensa não se distingue como
jornalismo de referência. Regra das duas auditorias: uma semana não chega
para mexer no bloco, ainda por cima sendo a primeira semana de dados reais;
fica registado para confirmar ou contradizer na próxima entrada.

### gemini

50 respostas com citações (de 54), 731 citações, 402 domínios únicos (55,0%
únicos). Por tipo: 80,7% sites de agência/consultoria de nicho, 7,0% vídeo
(youtube.com), 4,7% UGC/social, 3,3% documentação oficial, 2,5% imprensa de
martech, 1,6% diretórios de reviews, 0,3% investigação primária.

Confirma o bloco do motor: o YouTube continua o domínio isolado mais citado
a seguir aos de agência, embora a magnitude desça de 9,1% para 7,0%.

Comparado com 2026-08-10 (54 respostas, 751 citações, 419 domínios únicos,
55,8% únicos): volume e dispersão quase idênticos, o motor mais estável dos
oito nesta métrica. O peso de vídeo desce dois pontos percentuais; UGC sobe
de 2,5% para 4,7%.

### google_aio

51 respostas com citações (de 54), 440 citações, 229 domínios únicos (52,0%
únicos). Por tipo: 70,5% sites de agência/consultoria de nicho, 13,4%
vídeo, 8,2% UGC/social (Reddit e LinkedIn), 5,0% documentação oficial, 1,8%
imprensa de martech, 0,9% diretórios de reviews, 0,2% investigação
primária.

Confirma outra vez o ponto do playbook sobre citar discussões diretamente
na resposta: UGC praticamente empatado com a semana passada, 8,2% contra
8,3%.

Comparado com 2026-08-10 (54 respostas, 423 citações, 228 domínios únicos,
53,9% únicos): dispersão de domínios praticamente igual, 229 contra 228
domínios únicos. Vídeo sobe de 12,1% para 13,4%; peso institucional sobe de
1,2% para 5,0%.

### google_ai_mode

53 respostas com citações (de 54), 606 citações, 370 domínios únicos (61,1%
únicos). Por tipo: 79,0% sites de agência/consultoria de nicho, 9,6% vídeo,
5,1% UGC/social, 3,3% imprensa de martech, 2,3% documentação oficial, 0,7%
diretórios de reviews.

Continua sem forma de medir aqui o comprimento médio da passagem citada
(~117 palavras no benchmark do playbook): não é campo do `raw_citations`,
fica como extensão possível de leitura para uma próxima entrada.

Comparado com 2026-08-10 (54 respostas, 573 citações, 336 domínios únicos,
58,6% únicos): dispersão sobe (58,6% para 61,1%), vídeo desce de 12,6% para
9,6%. UGC fica praticamente igual, 5,1% nas duas semanas.

### grok

54 respostas com citações, 232 citações, 164 domínios únicos (70,7%
únicos). Por tipo: 86,2% sites de agência/consultoria de nicho, 4,3%
imprensa de martech, 3,0% documentação oficial, 2,6% diretórios de
reviews, 2,2% UGC/social, 1,3% investigação primária, 0,4% vídeo. Zero
citações de x.com ou twitter.com, outra vez, tanto no conjunto completo
como nos domínios mais citados.

Segunda semana seguida sem nenhuma citação do X. Pela regra das duas
auditorias, esta é a confirmação que faltava: o bloco do motor descreve
peso invulgar dado a conversas no X, e em nenhuma das duas auditorias
medidas isso aparece nas citações de pesquisa deste nicho. Fica pronto para
avaliação como proposta de edição ao bloco do motor, fora do âmbito deste
ficheiro; regista-se aqui como a evidência que sustenta essa proposta.

Comparado com 2026-08-10 (54 respostas, 233 citações, 163 domínios únicos,
70,0% únicos): o motor mais estável desta semana em volume e dispersão,
virtualmente sem variação.

### copilot

54 respostas com citações (de 54), 529 citações, 376 domínios únicos (71,1%
únicos, o mais disperso dos oito). Por tipo: 93,4% sites de
agência/consultoria de nicho, 2,8% diretórios de reviews, 1,7% UGC/social
(LinkedIn), 0,8% documentação oficial, 0,8% imprensa de martech, 0,6%
vídeo.

Confirma a base do bloco do motor. A presença de LinkedIn como fonte
secundária, observação nova na semana passada, mantém-se: 1,7% esta semana,
2,5% na anterior, ordem de grandeza semelhante nas duas leituras.

Comparado com 2026-08-10 (53 respostas, 522 citações, 369 domínios únicos,
70,7% únicos): quase sem variação em volume, dispersão ou composição.

### perplexity

54 respostas com citações, 1 022 citações, 577 domínios únicos (56,5%
únicos). Por tipo: 88,0% sites de agência/consultoria de nicho, 4,8%
UGC/social (Reddit e LinkedIn), 2,8% diretórios de reviews, 2,6%
documentação oficial, 1,0% vídeo, 0,6% imprensa de martech, 0,2%
investigação primária.

O bloco do motor regista o YouTube a 32,4% e o Reddit a "cerca de 47%
nalguns estudos de categoria". Aqui, outra vez, muito abaixo de ambos, e o
vídeo desce ainda mais esta semana (1,0%, contra 5,6% na anterior). Reforça
a leitura da semana passada: neste nicho de consultoria B2B em GEO/IA, em
português, o Perplexity dispersa-se por sites de agência em vez de
concentrar em YouTube e Reddit; não é contradição do motor, é sinal de que
a magnitude do benchmark depende do nicho da pergunta.

Comparado com 2026-08-10 (54 respostas, 1 041 citações, 589 domínios
únicos, 56,6% únicos): volume e dispersão praticamente idênticos. UGC
estável, 4,8% nas duas semanas, exatamente. Vídeo é o que mais mexe, 5,6%
para 1,0%.

### Padrões por categoria de pergunta

As perguntas de preço e as de recomendação local continuam a citar
sobretudo sites de agência/consultoria de nicho, 85,6% e 87,0% das citações
da categoria respectivamente (eram 90,1% e 93,0% na semana passada: ainda a
combinação mais concentrada, mas menos do que antes). As perguntas sobre
uma funcionalidade específica continuam a categoria com mais peso de
documentação oficial, 13,2% das citações da categoria, acima dos 8,2% da
semana passada e mais de cinco vezes a média das outras quatro categorias
(2,4%, quase igual à média de 2,4% da semana passada): confirma-se com mais
força a leitura de que perguntas de "como funciona X" puxam mais para
fontes institucionais do que perguntas de preço ou de recomendação.

O peso conjunto de vídeo e UGC nas perguntas de comparação direta
mantém-se elevado, 15,4% (era 16,2%); mas nas perguntas de funcionalidade
específica caiu a metade, 8,0% esta semana contra 16,0% na anterior, ficando
agora mais perto da comparação de preço (6,5%, era 7,4%) do que da
comparação direta. A recomendação local continua a categoria com menor
peso de vídeo e UGC, 3,9% (era 4,4%). A segunda metade do padrão da semana
passada, funcionalidade específica a par da comparação direta em vídeo e
UGC, não se repete; fica como observação a confirmar, não como leitura
assente.

### Domínio próprio do cliente

Apareceu nas citações de pesquisa de todos os oito motores medidos esta
semana, incluindo o Claude pela primeira vez (a semana passada era falha de
medição para esse motor). Mais vezes no Gemini e no Perplexity, seguidos do
Copilot; presença mais discreta no Google AI Mode. Na semana passada não
tinha aparecido no Gemini, no Google AIO, no Google AI Mode nem no ChatGPT;
esta semana aparece nos oito. Sem números específicos, por regra de
privacidade deste ficheiro.

### Estabilidade

Sete dos oito motores já têm duas leituras para comparar; o Claude é o
único ainda na primeira. Em volume de citações, domínios únicos e
composição por tipo, o Grok, o Copilot, o Gemini e o Perplexity são os mais
estáveis semana a semana, com variações de um ponto percentual ou menos na
maioria das métricas de dispersão. O ChatGPT e o Google AIO concentram-se
um pouco mais em fontes institucionais do que na semana anterior. O Google
AI Mode e o Perplexity são os que mais perdem peso de vídeo. A leitura mais
robusta desta segunda semana é a confirmação, pela regra das duas
auditorias, de que o Grok não cita o X nas respostas de pesquisa deste
nicho, apesar do bloco do motor descrever peso invulgar dado a esse sinal.

## 2026-08-10

Primeira entrada deste ficheiro. A evidência desta semana vem de uma
auditoria semanal única (os restantes clientes desta base estavam
inactivos), num setor de consultoria de visibilidade em IA/SEO em
Portugal. Os números abaixo descrevem esse universo; generalizar a outros
setores precisa de mais semanas e mais clientes. Sem semana anterior para
comparar, não há leitura de estabilidade ainda: fica como referência para a
próxima entrada.

Base: 756 respostas na auditoria, 755 sem erro, 752 com `cited` preenchido.
Em modo de pesquisa (augmented), 7 motores/superfícies devolveram citações
em 377 respostas (54 perguntas por motor, 53 no copilot), num total de
3 744 citações brutas. Deepseek e mistral só correram em modo de memória
(knowledge) esta semana, sem nenhuma linha augmented, consistente com os
blocos desses dois motores em `engine_playbooks.md`.

### chatgpt

54 respostas, 201 citações, 80 domínios únicos (39,8% de taxa de domínios
únicos, a mais concentrada dos motores medidos: um único domínio de
documentação oficial da Google respondeu sozinho por 15,4% de todas as
citações do motor). Por tipo: 66,2% sites de agência/consultoria de nicho,
28,4% documentação oficial/institucional (Google Developers, OpenAI Help,
Bing, Google Support), 3,5% investigação primária (arxiv.org), 1,0% UGC,
1,0% diretórios de reviews.

Confirma o bloco do motor: preferência por fontes institucionais em modo de
pesquisa, e uma reutilização concentrada de poucos domínios, coerente com
"lê só os 2 a 3 primeiros resultados por sub-pergunta".

### claude

Falha de medição, não achado sobre o motor. As 54 respostas augmented desta
semana têm `raw_citations` vazio em todas. A via augmented do Claude nesta
auditoria foi gerada por síntese na Routine, na subscrição Max (ver
`routines/tracker-brain.md`, secção A.2b), e não por uma chamada de
pesquisa instrumentada, por isso não há URLs para medir. Sem evidência de
seleção de fontes do Claude esta semana; a lacuna é da pipeline, não do
motor.

### gemini

54 respostas, 751 citações, 419 domínios únicos (55,8% únicos). Por tipo:
83,4% sites de agência/consultoria de nicho, 9,1% vídeo (youtube.com), 2,5%
UGC/social, 2,4% documentação oficial, 2,4% imprensa de martech.

O bloco do motor regista o YouTube a 20,9% das citações do AI Overviews
(Ahrefs). Aqui, no Gemini enquanto assistente e não no bloco AIO, medimos
9,1%: mais baixo, mas o benchmark citado é de outro produto e não
necessariamente da mesma categoria de pergunta. Confirma a direção, YouTube
presente e relevante, não confirma a magnitude.

### google_aio

54 respostas, 423 citações, 228 domínios únicos (53,9% únicos). Por tipo:
76,6% sites de agência/consultoria de nicho, 12,1% vídeo, 8,3% UGC/social
(Reddit e LinkedIn juntos), 1,7% imprensa de martech, 1,2% documentação
oficial.

Confirma o ponto do playbook sobre citar discussões diretamente na
resposta: Reddit e LinkedIn somam 8,3% das citações deste motor, mais peso
do que no Gemini assistente e no ChatGPT.

### google_ai_mode

54 respostas, 573 citações, 336 domínios únicos (58,6% únicos). Por tipo:
81,3% sites de agência/consultoria de nicho, 12,6% vídeo, 5,1% UGC/social,
0,9% imprensa de martech, 0,2% documentação oficial.

Sem forma de medir aqui o comprimento médio da passagem citada, cerca de 117
palavras no benchmark do playbook: exigiria analisar o texto de cada
resposta, não só o `raw_citations`. Fica como extensão possível de leitura
para a próxima entrada.

### grok

54 respostas, 233 citações, 163 domínios únicos (70,0% únicos, o segundo
motor mais disperso). Por tipo: 88,8% sites de agência/consultoria de
nicho, 3,4% documentação oficial, 3,4% imprensa de martech, 2,1%
UGC/social, 1,7% diretórios de reviews. Zero citações de x.com ou
twitter.com, tanto no conjunto completo como nos domínios mais citados.

Contradiz, nesta leitura, a ênfase do bloco do motor em sinais do X:
esperava-se alguma presença e não houve nenhuma. Uma semana não chega para
mexer no playbook, a regra das duas auditorias pede confirmação; fica
registado para verificar na próxima entrada.

### copilot

53 respostas, 522 citações, 369 domínios únicos (70,7% únicos, o motor mais
disperso). Por tipo: 94,1% sites de agência/consultoria de nicho, 2,5%
UGC/social (quase todo LinkedIn), 1,0% diretórios de reviews, 1,0%
documentação oficial, 0,8% vídeo, 0,8% imprensa de martech.

Confirma a base do bloco do motor, índice Bing e conteúdo comparativo.
Observação nova, ainda fora do playbook: presença recorrente de LinkedIn
como fonte secundária. Vale acompanhar mais semanas antes de propor uma
edição ao bloco.

### perplexity

54 respostas, 1 041 citações, 589 domínios únicos (56,6% únicos). Por tipo:
86,3% sites de agência/consultoria de nicho, 5,6% vídeo, 4,8% UGC/social
(Reddit e LinkedIn), 2,1% documentação oficial, 1,0% imprensa de martech.

O bloco do motor regista o YouTube a 32,4% e o Reddit a "cerca de 47% nalguns
estudos de categoria" (direccional). Aqui medimos bem abaixo de ambos: vídeo
a 5,6%, UGC a 4,8%. Leitura mais provável: os benchmarks citados no playbook
são genéricos, e neste nicho específico, consultoria B2B em GEO/IA, com
pouca comunidade ativa em português sobre o tema, o Perplexity dispersa-se
por dezenas de sites de agência em vez de concentrar em YouTube e Reddit.
Não é uma contradição do motor, é sinal de que a magnitude do benchmark
depende do nicho da pergunta.

### Padrões por categoria de pergunta

As perguntas de preço e as de recomendação local citam quase só sites de
agência/consultoria de nicho, 90,1% e 93,0% das citações da categoria
respectivamente, com quase nenhuma documentação oficial nem vídeo. As
perguntas sobre uma funcionalidade específica são a categoria com mais peso
de documentação oficial, 8,2% das citações da categoria, mais do triplo da
média das outras quatro categorias (2,4%): perguntas de "como funciona X"
puxam mais para fontes institucionais do que perguntas de preço ou de
recomendação. As perguntas de comparação direta e as de funcionalidade
específica são as duas categorias com maior peso conjunto de vídeo e UGC,
16,2% e 16,0% das citações respectivamente, bem acima da recomendação local
(4,4%) e da comparação de preço (7,4%).

### Domínio próprio do cliente

Apareceu nas citações de pesquisa de vários motores esta semana, mais vezes
no Perplexity, também no Copilot e no Grok; não apareceu nas citações do
Gemini, do Google AIO, do Google AI Mode nem do ChatGPT. Sem números
específicos, por regra de privacidade deste ficheiro.

### Estabilidade

Primeira entrada: sem semana anterior para comparar domínios estáveis
contra rotativos. A próxima entrada já pode fazer essa comparação.
