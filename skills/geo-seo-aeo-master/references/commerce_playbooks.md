# Commerce playbooks: como um produto aparece, superfície a superfície

Referência do `geo-seo-aeo-master`, para clientes que vendem produtos. O
irmão de `engine_playbooks.md`, mas ao nível do **produto** em vez da marca.

**A tese, e é o que distingue este ficheiro:** para a mesma pergunta de
compra, superfícies diferentes recomendam produtos diferentes, porque cada
uma escolhe por um mecanismo diferente. Não há uma resposta única a
espelhar. Há três trabalhos distintos, e um cliente pode estar bem num e
invisível nos outros dois.

---

## A prova que originou este ficheiro

Verificação de primeira mão, 20 Ago 2026, a partir de Portugal, em
português. Pergunta: *"Onde compro um aspirador vertical até 200 euros em
Portugal com entrega rápida?"*

| Superfície | O que devolveu |
|---|---|
| App ChatGPT, com pesquisa, carrossel | Rowenta Dual Force RH6756WO · Beltax BVC-1600 · Bosch BBHF220 |
| ChatGPT sem pesquisa, resposta de memória | Xiaomi G9/G10 · Cecotec Conga Rockstar · Hoover H-Free · Dreame V9/V10 · Rowenta X-Force 8.50/8.60 · Bosch Serie 2/4 Flexxo |
| Google Shopping, blocos patrocinados | Rowenta X-FORCE FLEX · FLAMA Pro Force 75 · Bosch BCS61113 · Bosch Serie 4 · Bosch BCS711XXL |

**Cuidado com a leitura, e este erro foi cometido na primeira análise.** A
segunda linha não é "a API" contra "a aplicação": é uma resposta **sem
pesquisa**, tirada da memória do modelo, contra uma resposta **com
pesquisa**. São vias diferentes do mesmo motor, e é esperado que devolvam
coisas diferentes. A memória dá as famílias que dominam o corpo editorial
da categoria; a pesquisa dá o que estava nas páginas abertas naquele
instante.

O que a prova estabelece, então:

1. Memória e pesquisa recomendam produtos diferentes na mesma categoria, o
   que já era a tese das duas vias, agora visível ao nível do produto.
2. Os blocos do Google Shopping não coincidem com nenhum dos dois em
   referência exata, o que desaconselha usá-los como espelho de outra
   superfície.
3. O carrossel da app mudou entre duas corridas com minutos de intervalo,
   com outro retalhista citado.

**Limites, que têm de acompanhar qualquer uso disto:** uma pergunta, um
dia, uma categoria, um mercado. Sugere mecanismos. Não quantifica nada, e
não serve para afirmar percentagens de sobreposição, nossas ou de
terceiros.

**Os cartões têm seleção, e alguns vêm pré-marcados** (verificado de
primeira mão, 20 Ago 2026, PT, sessão anónima). Cada cartão do carrossel
tem um controlo de seleção no canto. Ao seleccionar, os produtos entram
como contexto da pergunta seguinte (aparecem no campo de escrita, com ×
para remover) e surgem três atalhos: **Comparar**, **Mais detalhes**,
**Similar**.

Não é checkout: é a fase de **comparação** do funil, dentro da conversa.
Consequências para o método:

1. Há duas eliminatórias, não uma. Aparecer no carrossel é a primeira;
   estar seleccionado para comparação é a segunda.
2. Numa observação, dois dos três cartões vinham **pré-marcados**. Quem
   vem pré-marcado entra na comparação sem intervenção do utilizador.
   Que produtos vêm pré-marcados, e com que critério, está por apurar: e é a pergunta com mais consequência comercial nesta superfície.
3. Métrica nova, que nenhuma ferramenta do mercado tem: dos produtos do
   cliente que aparecem, quantos vêm pré-seleccionados.

**A loja atribuída ao mesmo produto roda entre corridas** (verificado de
primeira mão, 20 Ago 2026, PT). O mesmo produto, com o mesmo preço e a
mesma avaliação, apareceu com lojas diferentes em corridas separadas por
minutos: `Krups Essenza Mini · 59,99 € · 4,6 (3,2 mil)` com KuantoKusta
numa corrida e Radio Popular noutra. O produto não muda; muda quem leva o
cliente. Para o retalhista é a diferença entre a venda e o "+ outros", e
só se mede repetindo.

**Um cartão pode contradizer a recomendação escrita** (mesma data). Numa
resposta, o cartão com fotografia mostrava um Tefal a 19,99 € enquanto o
texto recomendava um Rowenta a 27,99 €. Quem clica na imagem não compra o
que a IA aconselhou.

**As descrições dos cartões vêm de feed, e não traduzidas** (mesma data).
Numa resposta inteiramente em PT, as descrições dos cartões estavam em
inglês ("Wireless headphones with active noise cancellation"), o que
identifica a origem: dados de produto de feed, não texto gerado. Reforça
que o caminho para esta superfície passa pelo feed (Merchant Center), não
por publicar mais artigos: e sugere uma vantagem barata para quem tiver
o feed em português.

**O painel de fontes de um produto cita sobretudo fontes estrangeiras: mesmo em pergunta portuguesa** (verificado de primeira mão, 21 Ago 2026,
PT, sessão anónima). Ao abrir "Mais detalhes" de um cartão (Krups
Nespresso Essenza Mini, pergunta em PT sobre máquinas de café), o painel
"O que estão as pessoas a dizer" citou 5 fontes com sentimento por fonte:
toptenreviews.com (positivo), tweakers.net (positivo), kieskeurig.nl
(positivo), coolblue.nl (neutro) e reddit.com (positivo, com citação
textual em inglês de um utilizador). Três das cinco são **holandesas** e
nenhuma é portuguesa. Consequências:

1. A camada que justifica o produto ao comprador PT está a ser escrita
   por avaliações de outros mercados: reforça o padrão dos decisores
   estrangeiros com evidência ao nível do produto, não só da resposta.
2. Reddit confirma-se como fonte de opinião citada dentro da superfície
   de compra, com transcrição direta do utilizador.
3. Para retalhistas e marcas PT, ter avaliações citáveis em sítios
   portugueses de análise é espaço por ocupar: hoje o painel vai
   buscá-las a Coolblue e Tweakers.

Uma observação, um produto, uma pergunta: sugere o mecanismo, não
quantifica. A repetição no observatório é que dirá se o padrão segura.

**O carrossel aparece sem sessão iniciada** (verificado de primeira mão,
20 Ago 2026, PT). Tem duas consequências para a medição:

1. Não é preciso conta para observar, e uma sessão anónima não tem
   memória nem personalização: mede-se o que um comprador qualquer vê,
   não o que o histórico de alguém condiciona. Observar com conta
   iniciada introduz um viés que tem de ser declarado.
2. Para o lojista, significa que a superfície de compra está aberta a
   qualquer visitante, não a um segmento autenticado. Não se pode
   descartar o carrossel como nicho de utilizadores registados.

**Por confirmar, e é o teste que falta:** repetir a resposta **com pesquisa
ativa** e comparar o texto dela com o carrossel da mesma corrida. Se
nomearem os mesmos produtos, o carrossel é a apresentação visual de algo
legível por vias normais. Se nomearem outros, a lacuna de medição no
comércio é estrutural e tem de ser dita nas propostas.

---

## Superfície 1: Texto dos modelos (os sete motores)

**Como decide.** Por duas vias, como qualquer motor. Pela memória, nomeia
famílias que aprendeu a associar à categoria: na verificação acima, e
respondendo **sem pesquisa**, deu `Xiaomi G9/G10` e `Hoover H-Free
100/200`, famílias e não referências, e nenhum preço. Pela pesquisa,
nomeia o que encontrar nas páginas que abrir. Os vencedores são as marcas que dominam o corpo editorial da
categoria: comparativos, listas de "melhores até X euros", análises,
fóruns.

**Faz:**

1. Publica ou conquista presença em conteúdo comparativo da categoria, com
   a referência de modelo escrita por extenso. É o formato que o modelo
   aprende.
2. Trabalha as fontes que a categoria produz: análises independentes,
   listas de recomendação, comunidades. É trabalho de relações, não de
   catálogo.
3. Garante consistência do nome do produto em todo o lado. Um modelo
   escrito de cinco maneiras diferentes divide a evidência por cinco.
4. Não esperes efeito de feed nesta superfície. Feed impecável não põe uma
   marca no texto de um modelo.

**Ritmo.** Meses pela via da memória, semanas pela via da pesquisa.

---

## Superfície 2: Google Shopping (fichas gratuitas e patrocinadas)

**Como decide.** Dados de comerciante. É a superfície mais mecânica das
três e a mais diretamente accionável.

**Faz:**

1. Feed completo: GTIN ou MPN, marca, preço, moeda, disponibilidade,
   custos de envio e política de devoluções. Um campo em falta é um motivo
   de exclusão, não uma penalização gradual.
2. Frescura a condizer com a rotação real de stock. Um feed diário numa
   loja que vende de hora a hora está a mentir metade do dia.
3. Avaliações com volume. Na verificação de 20 Ago 2026 os cartões
   mostravam contagens entre 12 e mais de 4 mil; o mesmo produto com 12
   avaliações e com 4 mil não compete em igualdade.
4. Inventário local quando há loja física. Os cartões traziam a localidade
   e a opção de levantamento, o que só existe com inventário local
   declarado.
5. Verifica **por onde entra a ficha**. Nos cartões observados uns diziam
   "De Google" e outros "De Kelkoo": parte do inventário chega através de
   serviços de comparação de preços, e nesses casos quem controla os dados
   é o intermediário. É uma alavanca que quase ninguém audita.

**Ritmo.** Dias. É a superfície onde uma correção se vê mais depressa.

**Nova telemetria (9 Set 2026).** O Merchant Center passou a ter três secções novas dentro de "AI Performance Insights": intenção de pesquisa em IA, termos de pesquisa em IA e atributos conversacionais (relevantaudience.com, Search Engine Land, `WebFetch` bloqueado, cross-corroborado via `WebSearch`). Continua o rollout regional iniciado em Jul 2026: ainda não confirmado para contas PT nesta sessão. Se confirmado disponível para um cliente PT, passa a primeira telemetria first-party desta superfície equivalente ao que o Bing Webmaster Tools é para o Copilot: a confirmar por acesso direto a uma conta Merchant Center.

**Checkout dentro do Google (10 Dez 2026).** O checkout pelo Universal Commerce Protocol (UCP) já funciona na app Gemini, no AI Mode e nas fichas de produto orgânicas da Pesquisa; a 10 Dez passou também aos anúncios do YouTube (Demand Gen e Performance Max, produtos lidos do feed do Merchant Center, pagamento com Google Pay), em disponibilidade geral só nos EUA, e a Shopify alargou-o a todos os comerciantes elegíveis nos EUA, Canadá e Austrália; o comerciante continua a ser o merchant of record ([blog.google](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/), 10 Dez 2026, leitura direta). A UE e Portugal não são mencionados. Efeito prático para PT: nenhum por agora; o feed do Merchant Center é o mesmo ficheiro que alimenta estas superfícies quando chegarem, e é por isso que os passos acima continuam a ser o trabalho certo.

---

## Superfície 3: Carrossel da aplicação do ChatGPT

**Como decide.** Pela evidência de 20 Ago 2026, monta-se a partir de
páginas web recuperadas pela pesquisa, e não de um catálogo de compras. O
assistente deixou o rasto: `utm_source=chatgpt.com` numa página de
**categoria filtrada por marca e por cor** de um retalhista português.

Consequência direta observada: nessa página, vinte produtos declarados
como `ItemList` com `ListItem`, e **nenhum `Product`**. Sem preço, marca ou
categoria ligados a cada item, o modelo teve de inferir o que pertencia a
quê, e apresentou um aspirador como ferro de passar.

**Faz:**

1. Estar listado nos retalhistas cujas páginas respondem às perguntas da
   categoria. Sem distribuição não há carrossel.
2. Exigir ao canal dados estruturados por item nas páginas de listagem:
   cada `ListItem` com um `Product` dentro, com `name`, `brand`,
   `category` e `offers`. É correção de um dia para quem tem acesso ao
   template.
3. Ter uma página só daquele produto, que diga o que a coisa é antes de
   dizer o quanto é boa. Dá ao modelo uma fonte sem ambiguidade para
   preferir.
4. Contar com instabilidade. O carrossel mudou entre corridas próximas;
   uma verificação única não conclui nada.

**Ritmo.** Desconhecido. Não temos medição repetida suficiente para o
afirmar.

**Nota de medição.** Não existe API sancionada para esta superfície.
Medi-la de forma automática implica raspar a aplicação, o que viola os
termos da OpenAI e produz dados que partem sem aviso. A posição da casa é
medir as superfícies onde há acesso legítimo e tratar esta como
verificação pontual, dizendo-o no relatório em vez de a misturar com o
resto.

---

## Diagnóstico: em qual das três está mal

A pergunta do cliente é sempre *"como apareço mais vezes?"*. A resposta
útil começa por *"depende de onde"*.

| Sintoma | Superfície fraca | Trabalho |
|---|---|---|
| Não é nomeado no texto dos modelos, mas aparece no Shopping | 1 | conteúdo comparativo e autoridade |
| Nomeado nos modelos, ausente do Shopping | 2 | feed, avaliações, inventário local |
| Presente nos dois, ausente do carrossel | 3 | distribuição e dados estruturados nas listagens do canal |
| Aparece com descrição errada | 3 | páginas de listagem do retalhista sem `Product` por item |

Mandar um cliente fazer as três de uma vez é o erro caro. As três custam
dinheiro diferente e rendem em prazos diferentes.

---

## O que ainda não sabemos

Escrito de propósito, para não ser preenchido com suposição:

- Com que frequência as superfícies divergem, e se diverge mais nalgumas
  categorias.
- Se a sobreposição entre o carrossel e o orgânico do Google Shopping é
  alta ou baixa **em Portugal**. Há medições de terceiros a apontar para
  alta (Search Engine Land, Mar 2026); não as confirmámos e não as usamos
  como premissa.
- De onde vem exatamente a classificação por estrelas que o carrossel
  mostra, quando o fabricante e o retalhista publicam números diferentes.
- Se a correção dos dados estruturados numa página de listagem muda o que
  o carrossel devolve, e em quanto tempo.

Protocolo para responder à segunda: vinte perguntas, quatro categorias,
carrossel da aplicação contra o orgânico do Shopping (nunca os
patrocinados), comparação por referência de modelo, repetido em três
semanas.
