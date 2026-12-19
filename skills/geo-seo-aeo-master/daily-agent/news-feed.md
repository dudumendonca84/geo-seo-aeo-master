---
title: Daily GEO/SEO/AEO news feed
maintained_by: daily-agent (anthropics/claude-code-action)
schedule: 07:00 UTC daily
editorial_voice: sober, primary-source-anchored, no hype
---

<!-- Mais recente em cima. Agente adiciona ## YYYY-MM-DD após este cabeçalho. -->
<!-- Truncar para últimos 60 dias quando passar de 60 entradas ## -->

## 🚨 ALERTA FUNDADOR · 2026-12-10

**O que aconteceu:** a 9 Dez a Google pôs os dados de IA generativa na API do Search Console: com `scope: generativeAi`, a Search Analytics API devolve cliques, impressões e CTR do AI Overviews, do AI Mode e do Discover generativo, por página, com histórico desde 18 Mai 2026; sem posição média e sem consultas ([Search Central, 9 Dez](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms), leitura direta). Os perfis do YouTube, Instagram, TikTok e X verificados no Search Console entram também na API e no export para BigQuery. **Porque nos importa:** o que a 2 Dez só se via na interface passa a poder entrar no Tracker sozinho, todos os dias, para cada cliente com Search Console ligado: é a regra do founder ("tem que ser automático") cumprida para a Google. Concorrentes de dashboard vão ligar o mesmo endpoint; a diferença continua a ser cruzar isto com as perguntas medidas nos outros nove motores. **Jogada:** no Tracker, acrescentar à recolha do Search Console um pedido com `scope: generativeAi` e dimensão `page`, guardar a série diária por página desde 18 Mai e mostrá-la ao lado da citação medida; no pitch, "cliques do AI Overviews por página, automáticos, desde maio". **Prazo:** pedido de teste num cliente até segunda 14 Dez; série no Tracker até sexta 18 Dez.

## 🚨 ALERTA FUNDADOR · 2026-12-02

**O que aconteceu:** a 1 Dez a Google pôs cliques e CTR do AI Overviews e do AI Mode no Search Console, para todos os sites do mundo, e começou a mostrar "grupos de consultas" com a quota de impressões de cada site nas respostas de IA (faixas de 20 pontos, rollout gradual) ([Search Central, 1 Dez](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), leitura direta). **Porque nos importa:** é a primeira medição de quota de presença em respostas de IA que a própria Google dá de graça; todos os clientes passam a ter cliques do AIO first-party, e concorrentes de dashboard vão usar isto para dizer que o Tracker é dispensável. A resposta é que a quota da Google vem em faixas largas, com grupos escolhidos pela Google, só para a Google, e sem API anunciada. **Jogada:** esta semana, ler os novos números no Search Console do destaque.ai e de um cliente, pôr no Tracker a ligação entre as perguntas medidas e os grupos de consultas da Google (é a prova cruzada que mais ninguém tem), e mudar a linha do pitch de "medimos o que a Google não mostra" para "juntamos o que a Google mostra com os outros nove motores". **Prazo:** leitura até sexta 4 Dez; frase do pitch e artigo curto no site ("o Search Console já mostra cliques do AI Overviews: o que dizem e o que não dizem") até quarta 9 Dez.

## 🚨 ALERTA FUNDADOR · 2026-11-20

**O que aconteceu:** a Microsoft anunciou a 19 Nov que os anúncios nos AI Overviews do Bing "are now available in all markets except China", portanto também em Portugal. Correm pelas campanhas que já existem (Performance Max e AI Max), sem configuração própria, ao lado da resposta de IA ([Microsoft Advertising](https://about.ads.microsoft.com/en/blog/post/november-2026/put-ai-to-work-engaging-customers-in-more-places-whats-new-in-microsoft-advertising-this-november), leitura direta). **Porque nos importa:** é o primeiro formato de anúncio em resposta de IA com disponibilidade declarada em Portugal e compra aberta a qualquer anunciante do Microsoft Advertising, ao contrário do ChatGPT, onde a compra em PT continua por agência. É o gatilho 3 do watch de AI ads e alimenta o serviço de AI ads em PT. **Jogada:** procurar de primeira mão um anúncio numa resposta de IA do Bing em pt-PT (consultas comerciais: hotéis, software, seguros) e, se aparecer, publicar no site "os anúncios nas respostas de IA já chegaram a Portugal, pelo Bing" com a captura e a data; no Tracker, marcar pago vs orgânico também nas capturas do `copilot_bing`. **Prazo:** verificação até terça 24 Nov; artigo na mesma semana se a verificação confirmar.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-19

Radar LLM/IA: a Google lançou o Gemini Helium (`gemini-helium`), sucessor do Hydrogen na gama rápida, ao mesmo preço (1,50/7,50 USD por milhão de fichas), na API, na app Gemini (default do novo agente) e no AI Mode só para assinantes AI Pro e Ultra; corte de conhecimento março 2026 ([blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [model card](https://deepmind.google/models/model-cards/gemini-helium/)). A OpenAI lançou o GPT-Live-1.2, voz com vídeo, sem efeito em pesquisa ([OpenAI](https://openai.com/index/introducing-gpt-live-1-2)). A Mistral pôs o Mistral 5 Flash e o Mistral 5 Nano em preview público, pesos abertos ([changelog](https://docs.mistral.ai/getting-started/changelog)). Sem mudanças de preço em modelos existentes. GEO/AEO: nada com dados novos. SEO/Google: o core de Dezembro terminou a 18 Dez ([Status Dashboard](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X)); a Google desistiu do processo contra a SerpApi ([SE Roundtable](https://www.seroundtable.com/google-drops-lawsuit-against-serpapi-42792.html)). Implicações: o Tracker fica no Hydrogen (o Helium não é default do AI Mode para quem não paga); ler a série do AIO de 2 a 18 Dez na segunda 21 Dez, antes do core de Janeiro. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; changelog dos robôs da Google (último 4 Dez) sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-19

Sábado. Cobre 18 e 19 Dez.

### 🔵 Anúncios oficiais
- **Introducing Gemini Helium**: Google (https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), 18 Dez, leitura direta. Sucessor do Gemini Hydrogen ("adapted from Gemini Hydrogen"): no nível de pensamento por defeito iguala o Hydrogen com mais de 40% menos fichas de saída, segundo a Google. API em todos os tiers (`gemini-helium`, GA; changelog https://ai.google.dev/gemini-api/docs/changelog), 1,50/7,50 USD por milhão de fichas, 1M de contexto, cinco níveis de pensamento. Na app Gemini é o default do novo agente; no AI Mode, só para assinantes Google AI Pro e Ultra. Corte de conhecimento março 2026 (https://deepmind.google/models/model-cards/gemini-helium/). Absorvido em models.md e model_cutoffs.md.
- **December 2026 core update: rollout complete**: Google Search Status Dashboard (https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X), leitura direta: "The rollout was complete as of December 18, 2026". O core de Janeiro de 2027 continua pré-anunciado, sem data de início. Absorvido em models.md.
- **Introducing GPT-Live-1.2 with full-duplex video**: OpenAI (https://openai.com/index/introducing-gpt-live-1-2), 18 Dez. Voz com vídeo em simultâneo no ChatGPT e na API (`gpt-live-1.2`, changelog https://developers.openai.com/api/docs/changelog). Camada de voz; a pesquisa e as citações não mudam.
- **Mistral 5 Flash e Mistral 5 Nano em preview público**: changelog da Mistral (https://docs.mistral.ai/getting-started/changelog), 17 Dez, não registado ontem. Flash: MoE de 422B (24B ativos), pesos abertos, 1M de contexto (https://docs.mistral.ai/models/mistral-5-flash). Sem indicação de que passem a default do Le Chat. Absorvido em models.md.
- **Claude Platform**: release notes de 18 Dez (https://platform.claude.com/docs/en/release-notes/overview): imagens de ferramentas MCP em beta; certificados TLS a mudar para chaves P-384. Sem efeito em pesquisa.
- Fontes primárias lidas sem item de pesquisa: anthropic.com/news (17 Dez), Search Central updates (11 Dez), changelog dos robôs da Google (4 Dez), DeepSeek (14 Dez), xAI (14 Dez), blogs.bing.com (11 Nov), changelog da Perplexity (16 Dez).

### ⚙️ Mudanças nas plataformas
- **Google desiste do processo contra a SerpApi**: desistência voluntária, sem prejuízo, depois de duas derrotas em tribunal (https://www.seroundtable.com/google-drops-lawsuit-against-serpapi-42792.html, secundária, com o documento do tribunal).
- **AI Mode: hora da pergunta em teste**: carimbo de hora por baixo da pergunta, visto por um utilizador e não reproduzido pela SE Roundtable (https://www.seroundtable.com/google-ai-mode-time-stamping-42748.html). Sem efeito em como se aparece.

### 💡 Implicações para destaque.ai
- **Helium: o Tracker fica no Hydrogen, por regra.** A linha `gemini` do Tracker segue o default do AI Mode, e o post da Google só põe o Helium no AI Mode para quem paga AI Pro ou Ultra; a captura sem sessão continua a ver o Hydrogen. Jogada: não mudar nada agora; na passagem de segunda 21 Dez, confirmar se a Google anunciou o Helium como default para todos e, se sim, trocar `production` e abrir linha de corte. Para clientes, é awareness: mesmo índice, mesma pesquisa.
- **Core de Dezembro fechado: a janela para ler a série é curta.** Entre 18 Dez e o início do core de Janeiro há uma série do AIO sem rollout em curso. Jogada: na segunda 21 Dez, comparar 1 Dez com 21 Dez por cliente no Tracker e escrever uma nota curta por cliente antes do Natal; o que mudou entre 2 e 18 Dez não se atribui a ações nossas.
- **SerpApi sem processo.** As ferramentas que leem os resultados da Google ficam sem a ameaça imediata; a parede de sessão depois do resultado 30 (16 Dez) continua. Awareness; jogada nenhuma.
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-18

Radar LLM/IA: sem modelos de texto novos, deprecações ou mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek desde ontem ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [DeepSeek](https://api-docs.deepseek.com/updates)). A Perplexity pôs o GPT-6.3 Astra no seletor do Search para Max e Enterprise Max, no lugar do 6.2 Astra; não é default ([changelog da Perplexity](https://www.perplexity.ai/changelog)). GEO/AEO: nada com dados novos. SEO/Google: depois de um acordo com a FTC, a Google vai deixar escolas e pais escolherem uma Pesquisa sem AI Overviews, AI Mode nem Lens, em todo o mundo, nos próximos meses ([blog.google](https://blog.google/products-and-platforms/products/education/ai-products-controls/)); o core de Dezembro continua em curso ([Status Dashboard](https://status.search.google.com/summary)). Implicações: nenhuma jogada nova; vencem hoje, sexta 18 Dez, a série `generativeAi` do Search Console no Tracker (alerta de 10 Dez), a nota de quebra a 2 Dez, a revisão das páginas de produto dos clientes SaaS, a linha "Cloudflare: page insights ligado?" na auditoria e a frase do Claude no relatório mensal. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; changelog dos robôs da Google (último 4 Dez) sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje. Drafts da semana em `drafts/2026-12-18-weekly.md`.

## 2026-12-18

Sexta. Cobre 17 e 18 Dez. Dia calmo nas fontes primárias.

### 🔵 Anúncios oficiais
- **Providing schools and parents controls for AI products**: Google (https://blog.google/products-and-platforms/products/education/ai-products-controls/), 16 Dez, leitura direta. Na sequência de um acordo com a FTC, administradores de escolas do básico e secundário, em todo o mundo e "in the coming months", vão poder escolher uma versão da Pesquisa sem AI Overviews, AI Mode nem Lens (ficam Web, Imagens, Vídeos, Notícias e Livros); os pais o mesmo pelo Family Link. Guided Learning no AIO e AI Mode em piloto para escolas que o liguem. A SE Roundtable fala num acordo de mil milhões de dólares (https://www.seroundtable.com/google-ai-search-schools-42785.html, secundária). Absorvido em models.md.
- **Introducing Claude Conjectures**: Anthropic (https://www.anthropic.com/news), 17 Dez. Hipóteses científicas encontradas pelo Claude em dados públicos de biologia, com até 100 milhões de dólares em bolsas. Release notes de 17 Dez (https://platform.claude.com/docs/en/release-notes/overview): empresas aprovadas podem oferecer Enterprise Frontier Safeguards aos seus clientes, em beta. Sem efeito em pesquisa.
- Fontes primárias lidas sem item de pesquisa ou de modelos: RSS da OpenAI (17 Dez, relatório pós-eleitoral e casos de clientes), changelog da Gemini API (16 Dez), Search Central updates (11 Dez), changelog dos robôs da Google (4 Dez), DeepSeek (14 Dez), xAI (16 Dez, sem modelo), blogs.bing.com (11 Nov). Mistral: Studio Workflows em disponibilidade geral (17 Dez), fora de pesquisa.

### ⚙️ Mudanças nas plataformas
- **Perplexity: GPT-6.3 Astra no Search e no Computer**: changelog de 16 Dez (https://www.perplexity.ai/changelog/multiplayer-teammates-gpt-6-3-astra-and-security-teammates), leitura direta. Substitui o GPT-6.2 Astra no seletor para Max e Enterprise Max e entra na Agent API e Orchestrator API ao mesmo preço. Escolha do utilizador, não default; o Tracker não o chama. No mesmo changelog: Teammates partilhados em Projects e a Time Machine (já registada em Novembro).
- Google: o core de Dezembro, iniciado a 2 Dez, continua em curso; o de Janeiro de 2027 está pré-anunciado (https://status.search.google.com/summary).

### 💡 Implicações para destaque.ai
- **Pesquisa sem IA para escolas.** Não toca no B2B: quem compra software numa empresa portuguesa não está numa conta escolar nem no Family Link. É awareness, e um dado para o pitch: a primeira vez que a Google aceita, por acordo com um regulador, uma Pesquisa sem AI Overviews. Jogada: nenhuma; voltar ao tema só se a mesma opção for oferecida a contas Workspace de empresa.
- **Sexta de prazos.** Nada de novo para decidir hoje; o dia serve para fechar o que vence: série `generativeAi` do Search Console no Tracker, nota de quebra a 2 Dez nos gráficos do Google, revisão das páginas de produto dos clientes SaaS e linha da Cloudflare na auditoria técnica. Jogada: o que ficar por fechar hoje passa para segunda 21 Dez, com a série do Search Console à frente.
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-17

Radar LLM/IA: a Google lançou o Gemini Live 1 (disponibilidade geral) e o Gemini Live Duplex 1 na API, os dois de voz em tempo real, e o Gemini Titanium para ciberdefesa; nenhum é de pesquisa ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)). A Anthropic abriu em beta o "Sign in with Claude" ([release notes](https://platform.claude.com/docs/en/release-notes/overview)). Sem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek. GEO/AEO: em 64 pesquisas de software B2B nos EUA, as listas "melhores de" auto-promocionais caíram de 37% para 2% dos links do AI Overviews entre Junho e Dezembro, e as páginas de produto do fornecedor subiram de 12% para 45%; a Google confirmou "lots of changes" ([SEJ](https://www.searchenginejournal.com/google-ai-overviews-linked-product-pages-ahead-of-lists-in-64-searches/601815/)). Cloudflare Radar 2026: o Claude passou o ChatGPT nos pedidos de agentes de IA (50% no quarto trimestre) ([Cloudflare](https://blog.cloudflare.com/radar-2026-year-in-review/)). SEO/Google: o core de Dezembro afinal começou a 2 Dez (dito só a 16 Dez) e o de Janeiro de 2027 já está pré-anunciado, sobre frescura em perguntas longas e complexas ([Status Dashboard](https://status.search.google.com/incidents/fU879N8NogSGvAqh2dqp)); a Google pede sessão iniciada para ver resultados depois da posição 30 ([SEJ](https://www.searchenginejournal.com/google-rank-trackers-hit-a-sign-in-wall-after-30-results/601921/)); anúncios no AI Overviews e AI Mode no Brasil e México ([SE Roundtable](https://www.seroundtable.com/google-ads-ai-mode-overviews-brazil-mexico-42781.html)). Implicações: nota de quebra na série do Tracker a 2 Dez; revisão das páginas de produto dos clientes SaaS até sexta 18 Dez; artigo sobre anúncios na IA da Google em português até terça 22 Dez. Robôs: 18 listas lidas, todas OK (ccbot.json voltou a responder); documentação da OpenAI e da Anthropic e changelog dos robôs da Google (último 4 Dez) sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-17

Quinta. Cobre 16 e 17 Dez.

### 🔵 Anúncios oficiais
- **December 2026 core update released on December 2; January 2027 core update preannounced**: Google Search Status Dashboard (https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X e https://status.search.google.com/incidents/fU879N8NogSGvAqh2dqp), 16 Dez, leitura direta. A Google diz agora que o core de Dezembro saiu a 2 Dez (até 3 semanas), aviso publicado duas semanas depois do início; no mesmo dia pré-anunciou o core de Janeiro de 2027, "including freshness, especially when people ask longer, more complex questions", todas as línguas. Absorvido em models.md.
- **Gemini Live 1 (GA) e Gemini Live Duplex 1**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog), 16 Dez. Modelos de voz e vídeo em tempo real; o `gemini-4-live` continua ativo. Gemini Titanium para ciberdefesa (https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/). Sem efeito em pesquisa.
- **Claude Platform**: release notes (https://platform.claude.com/docs/en/release-notes/overview), 16 Dez: "Sign in with Claude" em beta, exportação OpenTelemetry fora de beta. Sem efeito em pesquisa.

### 📊 Estudos & dados
- **AI Overviews: páginas de produto à frente das listas em 64 pesquisas B2B**: Lily Ray com DataForSEO, via SEJ (https://www.searchenginejournal.com/google-ai-overviews-linked-product-pages-ahead-of-lists-in-64-searches/601815/). Listas "melhores de" com o produto da própria editora: 37% dos links do AIO em Junho, 2% em Dezembro; páginas de produto e homepages do fornecedor de 12% para 45% (717 e 794 páginas). Rajan Patel, da Google, respondeu "lots of changes" (https://www.seroundtable.com/google-confirms-improving-quality-of-ai-overviews-42776.html). Absorvido em benchmarks.md §61, frameworks.md §5 e playbook `google_aio` item 5.
- **Cloudflare Radar 2026 Year in Review**: Cloudflare (https://blog.cloudflare.com/radar-2026-year-in-review/), lido no original. Robôs de pesquisa com ~19% dos pedidos de robôs verificados em Novembro contra ~18% dos de treino; a Google desceu de 37% para 26%; o Claude passou o ChatGPT nos pedidos de agentes em Setembro e fechou com 50% no quarto trimestre. Absorvido em benchmarks.md §62.

### ⚙️ Mudanças nas plataformas
- **Google: sessão iniciada para passar da posição 30**: desde cerca das 00:25 UTC de 16 Dez, uma pesquisa sem sessão que peça resultados depois do 30 recebe "Sign in to continue"; medido por Keyword.com, AccuRanker e DataForSEO nos EUA, Reino Unido, Alemanha e Canadá. Sem declaração da Google. https://www.searchenginejournal.com/google-rank-trackers-hit-a-sign-in-wall-after-30-results/601921/. Absorvido em models.md.
- **Google Ads: anúncios no AI Mode e AI Overviews no Brasil e México**: Dan Taylor, da Google, no X, 16 Dez; via https://www.seroundtable.com/google-ads-ai-mode-overviews-brazil-mexico-42781.html. Primeiro mercado em português; UE sem data. Absorvido em ai_ads.md. `[verificar de primeira mão]` quando chegar à UE.
- **Google Analytics: relatório de IA generativa do Search Console visível para a maioria das contas**: https://www.seroundtable.com/google-analytics-search-console-generative-ai-report-live-42777.html. Já em metrics.md desde 11 Dez.

### 💡 Implicações para destaque.ai
- **Série do Tracker com quebra a 2 Dez.** Qualquer subida ou descida no AIO desde 2 Dez cai dentro do core de Dezembro, e o de Janeiro começa antes de este poder ser lido limpo. Jogada: marcar 2 Dez como quebra de série nos gráficos do Google e não atribuir movimentos a ações de clientes até ao fim do rollout; nota no Tracker até sexta 18 Dez.
- **Página de produto passa a ser a porta de entrada no AIO para SaaS B2B.** É awareness com mudança de pitch: o "listicle da casa" deixou de render links, o nome do produto ligado ao site sim. Jogada: na próxima auditoria de cada cliente SaaS, verificar se a página de cada produto diz em texto o nome, a categoria e para quem é, e retirar das propostas qualquer recomendação de listas auto-promocionais; revisão das propostas em curso até sexta 18 Dez.
- **Anúncios na IA da Google já falam português, no Brasil.** Não muda nada em Portugal ainda, mas é o argumento do serviço de AI ads. Jogada: artigo curto no site ("os anúncios no AI Overviews chegaram ao Brasil: o que muda quando chegarem a Portugal") até terça 22 Dez. Os limites do resultado 30 não tocam no Tracker, que lê o AIO e o topo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-16

Radar LLM/IA: a DeepSeek pôs o snapshot V4.1-Flash-1214 em `deepseek-flash` a 14 Dez, mesma chamada e mesmo preço, com ganhos declarados em agentes e uso do computador; é o modelo que o Tracker mede no motor `deepseek` ([DeepSeek](https://api-docs.deepseek.com/updates)). A Google lançou o Gemini Decision 2, um modelo de classificação sim/não na Decisions API, e o Lyria 4 (música); nenhum é de pesquisa ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)). Sem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek. GEO/AEO: a Cloudflare vai anunciar a motores de pesquisa e de IA que páginas existe em cada site, se carregam e se mudaram, ligado por defeito em todos os planos a partir de 15 Jan 2027 ([Cloudflare](https://blog.cloudflare.com/ai-discovery/)); o guia do Business Hub do ChatGPT diz que o agente de uma empresa reclamada publica sozinho três dias depois de pronto, se não se desligar a opção ([ajuda da OpenAI](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)). SEO/Google: a preferência de grounding temporária do Bing Webmaster Tools ficou disponível a 15 Dez ([SE Roundtable](https://www.seroundtable.com/bing-webmaster-tools-temporary-ai-preferences-42774.html)); os perfis de pesquisa da Google ganharam relatório de Insights em todo o mundo ([ajuda da Google](https://support.google.com/websearch/answer/19005756)); core de Dezembro ainda sem início confirmado ([Status Dashboard](https://status.search.google.com/summary)). Implicações: linha "Cloudflare: page insights ligado?" na auditoria técnica até sexta 18 Dez; desligar "Publish automatically" antes de reclamar o perfil do destaque.ai no Business Hub; nota de mudança de modelo na série DeepSeek do Tracker a 14 Dez. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; documentação da OpenAI e da Anthropic e changelog dos robôs da Google (último a 4 Dez) sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-16

Quarta. Cobre 15 e 16 Dez.

### 🔵 Anúncios oficiais
- **Making sites using Cloudflare easier to find**: Cloudflare (https://blog.cloudflare.com/ai-discovery/), 8 Dez, lido diretamente hoje (chegou-nos pela SEJ a 15 Dez). Definição "Share site and page insights" ligada por defeito em todos os planos: sites novos desde 8 Dez, os restantes a partir de 15 Jan 2027. Passa a serviços de pesquisa e IA que cada página pública existe, se carrega, se mudou e quanto interesse agregado recebe; não partilha conteúdo nem dados de visitantes, e só a serviços cujos robôs seguem os princípios da Cloudflare. Desliga-se em Agent Readiness > Overview. No piloto (cerca de 1% da rede) a OpenAI indexou "centenas de milhões" de páginas que não conhecia. Absorvido em frameworks.md §2.
- **DeepSeek-V4.1-Flash-1214**: DeepSeek (https://api-docs.deepseek.com/updates), 14 Dez, lido hoje. `deepseek-flash` serve o snapshot novo na web, app e API, mesmo preço; melhorias declaradas face ao 1017 em agentes de código e uso do computador, chamadas de ferramentas em paralelo. Sem data de corte. Absorvido em models.md e model_cutoffs.md (corpus novo, linha continua `unknown`).
- **Gemini Decision 2 e Lyria 4**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog), 15 Dez. `gemini-decision-2` na Decisions API (v1beta) devolve probabilidades sim/não sem gerar texto; `lyria-4` (música) em disponibilidade geral no nível pago; o Lyria RealTime saiu. Sem efeito em pesquisa.
- **Claude Platform**: release notes (https://platform.claude.com/docs/en/release-notes/overview), 15 e 16 Dez: restrições a chamadas da API a partir de sandboxes de Managed Agents e tracing do advisor tool. Sem efeito em pesquisa.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Business Hub: agentes publicados automaticamente**: o guia da OpenAI (https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt, leitura direta) diz que, com "Publish automatically" ligado, um agente elegível vai para o ar três dias depois de pronto; criado a partir do site e do feed de produto da empresa reclamada; sem verificação Persona tem 30 dias para a completar. Resumo e comparação com a versão de 3 Dez: https://www.searchenginejournal.com/chatgpt-business-hub-agents-publish-automatically/601707/.
- **Bing Webmaster Tools: preferências de IA temporárias**: disponíveis desde 15 Dez para sites onde a Bing detetou `NoArchive` ou `NoCache`; escolha entre Allow, DisallowExtended e Disallow para grounding, fechada ao fim de 24 horas, válida até nova recolha ou 30 Set 2027; não cobre treino. Krishna Madhavan (Microsoft) no LinkedIn, via https://www.seroundtable.com/bing-webmaster-tools-temporary-ai-preferences-42774.html. Calendário já em frameworks.md §2; acrescentado o detalhe.
- **Google: Insights nos perfis de pesquisa em todo o mundo**: impressões e cliques no Search, Discover e News dos conteúdos das plataformas ligadas, pesquisas e conteúdos principais, seguidores e país (https://support.google.com/websearch/answer/19005756; https://www.seroundtable.com/insights-for-google-search-profiles-42772.html). Resumo dos dados do Search Console para propriedades de plataforma, sem dados de IA à parte.
- Google: o core de Dezembro continua anunciado e sem início confirmado (https://status.search.google.com/summary).

### 💡 Implicações para destaque.ai
- **Cloudflare a anunciar páginas por defeito.** Muitos SaaS portugueses servem o site pela Cloudflare, e as páginas que um comprador pergunta a um motor (preços, integrações, comparações) são muitas vezes as que têm menos links a apontar. A partir de 15 Jan passam a ser anunciadas aos motores pelo tráfego que já recebem. Jogada: acrescentar à auditoria técnica a linha "Cloudflare: page insights ligado?" e recomendar mantê-lo ligado, até sexta 18 Dez; anotar no Tracker 15 Jan como data de possível subida de rastreio por robôs de IA nos clientes na Cloudflare. Ângulo de auditoria, não serviço novo.
- **Business Hub publica sozinho.** Quem reclamar o perfil no ChatGPT fica, três dias depois, com um agente a falar em nome da empresa, escrito a partir do site. Jogada: na tentativa de reclamar o perfil do destaque.ai `[verificar de primeira mão]`, desligar "Publish automatically" e rever o agente antes de o pôr no ar; pôr o mesmo aviso no guia ao cliente antes de lhe recomendar reclamar o perfil. Prazo: com a tarefa já marcada para esta semana.
- **DeepSeek mudou de snapshot a 14 Dez.** O motor `deepseek` do Tracker passou a medir outro modelo a meio da semana. Jogada: anotar 14 Dez como mudança de modelo na série desse motor e não atribuir a clientes a variação da semana de 14 Dez; awareness no pitch.
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo (a novidade do Bing Webmaster Tools é de preferências, não de API).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-15

Radar LLM/IA: a OpenAI lançou o Skydive, uso do computador pela app do ChatGPT para macOS, para Pro fora do EEE, Reino Unido e Suíça e para Business Premium em todo o lado; Portugal fica fora no plano Pro ([OpenAI, 14 Dez](https://openai.com/index/meet-skydive)). A Google lançou o novo agente do Gemini (EUA, Canadá, Austrália e Coreia do Sul) e tarefas em segundo plano no Gemini Live com o modelo Gemini 4 Live em mais de 70 línguas ([blog.google](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), [Gemini Live](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/)). Hoje o `gemini-4-argon` passa a responder pelo `gemini-4-carbon`, ao mesmo preço; o Tracker não o chama ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)). Sem mudanças de preço. GEO/AEO: o estudo de tráfego escuro da SparkToro mostra o GA4 a atribuir 0 de 63 cliques vindos do Claude, contra 57 de 62 do Perplexity e 78 de 87 do ChatGPT ([SEJ](https://www.searchenginejournal.com/dark-traffic-test-ga4-claude-slack-vimeo/601568/)). SEO/Google: dados CrUX do Chrome dizem que só 18,8% dos sites feitos em Lovable, v0, Bolt e afins passam os Core Web Vitals, contra 52,1% de sites comparáveis ([SEJ](https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/)); core de Dezembro ainda sem início confirmado ([Status Dashboard](https://status.search.google.com/summary)). Implicações: frase do Claude no relatório ao cliente até sexta 18 Dez; artigo sobre sites de vibe coding até quarta 23 Dez. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; documentação da OpenAI e changelog dos robôs da Google sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-15

Terça. Cobre 14 e 15 Dez (a corrida de ontem fechou antes das publicações da tarde de 14 Dez).

### 🔵 Anúncios oficiais
- **Meet Skydive**: OpenAI (https://openai.com/index/meet-skydive), 14 Dez. Nova interface de uso do computador na app do ChatGPT para macOS, por voz ou texto, que a OpenAI diz ser mais de 10 vezes mais rápida do que o uso do computador anterior do ChatGPT, assente na família GPT-6. Disponível para Pro fora do EEE, Reino Unido e Suíça e para Business Premium em todo o mundo; Windows e Pro europeu "em breve".
- **Meet the new Gemini agent**: Google (https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/), 14 Dez. Separador "Agent" na app Gemini, numa conversa contínua, para EUA, Canadá, Austrália e Coreia do Sul: agenda, Gmail, pesquisa de produtos e preços na web, chamadas a empresas, e vigilância de promoções com compra pelo Google Pay (só EUA); checkout por UCP nos produtos elegíveis "em breve". O trabalho na web corre em máquinas virtuais isoladas.
- **The biggest upgrade to Gemini Live yet**: Google (https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/), 14 Dez. O Gemini Live passa a executar várias tarefas em paralelo e a continuar depois de a chamada terminar, com o novo modelo Gemini 4 Live, em Android e iOS, em mais de 70 línguas, grátis.
- **Gemini 4 Argon desligado no AI Studio**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog). A partir de hoje os pedidos a `gemini-4-argon` vão para o `gemini-4-carbon`, à tabela do Carbon; já registado em models.md a 4 Dez. Não é chamado pelo Tracker.

### 📊 Estudos & dados
- **Dark Traffic Study 2026**: SparkToro, lido no original; resumo na SEJ (https://www.searchenginejournal.com/dark-traffic-test-ga4-claude-slack-vimeo/601568/). 22 plataformas, URLs únicos sem UTM, 1 861 sessões no GA4: 21,3% caíram em direto ou desconhecido; o Claude teve 0 de 63 sessões atribuídas, o Perplexity 57 de 62 e o ChatGPT 78 de 87.
- **Sites de vibe coding e Core Web Vitals**: Annie Sullivan (Chrome) na performance.now(), resumo na SEJ (https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/). CrUX de Android, Set 2026: 18,8% de 51 863 sites feitos em Lovable, Base44, Manus, v0, Bolt e Replit passam os três limiares, contra 52,1% de 50 500 sites comparáveis; 52,3% montam a página no navegador.
- **GA4 e cliques de assistentes de IA**: Andre Alpar na SEJ (https://www.searchenginejournal.com/the-tracking-gaps-and-pitfalls-of-geo-ga4-missed-18-of-24-clicks-from-ai-assistants/599199/). Teste manual: 6 de 24 cliques contados como tráfego de IA, 18 como direto. Amostra pequena; confirma o sentido do estudo da SparkToro.
- **Lovesac: assistentes de IA mandaram esperar pela promoção**: SEJ (https://www.searchenginejournal.com/ai-assistants-told-shoppers-to-wait-for-a-sale-lovesac-says/601613/), a partir da chamada de resultados de 10 Dez. A empresa diz que os assistentes aconselharam esperar pelos 40% de desconto históricos; vendas online -22,2% no trimestre. Sem dados sobre que assistentes nem como o soube: caso anedótico, não entra em benchmarks.

### ⚙️ Mudanças nas plataformas
- **Google AI Overviews: etiquetas internas à vista**: um SEO viu `should_be_linked: True`, `multiple_users` e `single_user` ao lado de links num AI Overview (https://www.seroundtable.com/google-ai-overview-link-parameters-42753.html). Secundária, sem confirmação da Google; sugere que o sistema distingue fonte de um só autor e de vários (fórum).
- **Google AI Mode: leitura em voz alta**: teste de um ícone que lê a resposta (https://www.seroundtable.com/google-ai-mode-speaker-icon-42737.html). Secundária.
- **Claude Platform: Plugins API fora de beta**: release notes (https://platform.claude.com/docs/en/release-notes/overview), 14 Dez. Sem efeito em como se aparece.
- Google: o core de Dezembro continua anunciado e sem início confirmado (https://status.search.google.com/summary).

### 💡 Implicações para destaque.ai
- **Claude invisível no GA4.** Um cliente que olhe para o GA4 conclui que o Claude não lhe manda ninguém; o estudo mostra que o GA4 não consegue ver esses cliques. Jogada: acrescentar ao relatório mensal do Tracker a frase "o tráfego do Claude aparece como direto no GA4; a presença mede-se pelas citações e pelos registos do servidor", com o §59 como fonte, até sexta 18 Dez. Só copy, não serviço novo.
- **Sites feitos com IA e velocidade.** Muitos SaaS portugueses novos nascem em Lovable ou v0, com a página montada no navegador. Jogada: artigo no site com os números do Chrome e a correção (página estática, imagem principal no HTML, menos de 300 KB de JavaScript) e uma linha na auditoria técnica a marcar "site de plataforma de vibe coding renderizado no cliente", até quarta 23 Dez. Ângulo de pitch para auditorias, não serviço novo.
- **Agente do Gemini e Skydive**: awareness. Nenhum chega a Portugal no plano de consumo; o checkout do agente do Gemini é só EUA. O watch de comércio agêntico não dispara.
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-14

Sem novidades significativas hoje; corrida completa. Nenhuma fonte primária publicou nada de pesquisa ou de modelos depois de 11 Dez ([RSS da OpenAI](https://openai.com/news/rss.xml), [changelog da API da OpenAI](https://developers.openai.com/api/docs/changelog), [Anthropic](https://www.anthropic.com/news), [release notes da Claude](https://platform.claude.com/docs/en/release-notes/overview), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [Search Central](https://developers.google.com/search/updates), [blog.google](https://blog.google/rss/)). Sem modelos novos nem mudanças de preço. SEO/Google: o core de Dezembro continua sem início confirmado no [Status Dashboard](https://status.search.google.com/summary). Cortes de treino (passagem de segunda): 14 linhas relidas na fonte, nenhuma data mudou. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; documentação da OpenAI, Anthropic e changelog dos robôs da Google sem agentes novos; sem mudanças. Jogadas de hoje, segunda 14 Dez: pedido de teste à API do Search Console com `scope: generativeAi` num cliente (alerta de 10 Dez) e tentativa de reclamar o perfil do destaque.ai no Business Hub do ChatGPT por DNS. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-14

Segunda. Sem novidades significativas hoje.

- Fontes primárias lidas sem item novo depois de 11 Dez: RSS da OpenAI, changelog da API da OpenAI, anthropic.com/news (última publicação a 10 Dez), release notes da Claude Platform (11 Dez), changelog da Gemini API (11 Dez), Search Central updates (11 Dez), blog.google (11 Dez). A SE Roundtable só publicou um item sem relação com pesquisa a 13 Dez.
- Google: o core de Dezembro continua anunciado (24 Nov) e sem início confirmado (https://status.search.google.com/summary).
- Cortes de treino: passagem semanal feita; as datas de `model_cutoffs.md` §1 mantêm-se e a coluna `confirmed` passa a 14 Dez nas 14 linhas relidas.

### 💡 Implicações para destaque.ai
- Nada muda hoje. Jogada: as duas tarefas marcadas para hoje mantêm-se (API do Search Console com `scope: generativeAi` num cliente; Business Hub do ChatGPT por DNS `[verificar de primeira mão]`); série no Tracker até sexta 18 Dez.
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-13

Sem novidades significativas hoje; corrida completa. Domingo: nenhuma fonte primária publicou depois de 11 Dez ([RSS da OpenAI](https://openai.com/news/rss.xml), [changelog da API da OpenAI](https://developers.openai.com/api/docs/changelog), [Anthropic](https://www.anthropic.com/news), [release notes da Claude](https://platform.claude.com/docs/en/release-notes/overview), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [Search Central](https://developers.google.com/search/updates), [blogs.bing.com](https://blogs.bing.com/search)). Sem modelos novos nem mudanças de preço. SEO/Google: o core de Dezembro continua sem anúncio de início ou fim no [Status Dashboard](https://status.search.google.com/summary), com volatilidade relatada desde 11 Dez. Jogadas da semana que se mantêm: amanhã, segunda 14 Dez, pedido de teste à API do Search Console com `scope: generativeAi` num cliente (alerta de 10 Dez) e tentativa de reclamar o perfil do destaque.ai no Business Hub do ChatGPT por DNS. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; documentação da OpenAI, Perplexity e changelog dos robôs da Google sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-13

Domingo. Sem novidades significativas hoje.

- Fontes primárias lidas sem item novo depois de 11 Dez: RSS da OpenAI (último a 11 Dez, GPT-6.3 Astra), changelog da API da OpenAI, anthropic.com/news (10 Dez), release notes da Claude Platform (11 Dez), changelog da Gemini API (11 Dez), Search Central updates (11 Dez), blogs.bing.com (11 Nov).
- Google: o Status Dashboard (https://status.search.google.com/summary) ainda lista o core de Dezembro só como anúncio prévio de 24 Nov, sem início confirmado; o spam update de Dezembro fechou a 9 Dez.

### 💡 Implicações para destaque.ai
- Nada muda hoje. Jogada: segunda 14 Dez de manhã, as duas tarefas já marcadas (teste da API do Search Console com `scope: generativeAi`; Business Hub do ChatGPT por DNS `[verificar de primeira mão]`).
- Watches: checkout UE, anúncios ChatGPT em PT, anúncios nos AI Overviews do Bing em PT e API do Bing AI Performance sem gatilho novo.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-12

Radar LLM/IA: a OpenAI lançou o GPT-6.3 Astra (`gpt-6.3-astra`) no ChatGPT e no Codex para Plus, Pro, Business, Edu e Enterprise e na API, ao mesmo preço do 6.2 Astra (8/40 dólares por milhão), corte de conhecimento 18 Mai 2026, com áudio e vídeo à entrada; não é o default do Chat nem modelo que o Tracker chame ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra), [modelo](https://developers.openai.com/api/docs/models/gpt-6.3-astra)). Preço: a 12 Jan 2027 as escritas na cache dos modelos Gemini 4 passam de grátis a 1,25x o preço de entrada, leituras mantêm-se a 0,05x; inclui o `gemini-4-hydrogen` do Tracker ([caching da Gemini API](https://ai.google.dev/gemini-api/docs/caching)). Sem mudanças em Anthropic, xAI, Mistral ou DeepSeek. GEO/AEO: o Business Hub do ChatGPT aceita verificação por domínio (DNS TXT, meta tag, ficheiro HTML, Cloudflare) e, segundo a SE Roundtable, abriu a mais tipos de empresa ([ajuda da OpenAI](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)); dados da Peec AI dizem que os AI Overviews com links externos caíram de 71% para 15% ([SE Roundtable](https://www.seroundtable.com/google-ai-overviews-external-links-drop-42743.html), secundária). SEO/Google: o Search Live ganhou respostas visuais com links, em todos os mercados do AI Mode ([blog.google](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)); core de Dezembro ainda aberto, com volatilidade forte relatada ([Status Dashboard](https://status.search.google.com/summary)). Implicações: pôr `cache_control: {mode: off}` nas chamadas Gemini do Tracker antes de 12 Jan; testar o Business Hub com o domínio do destaque.ai na segunda 14 Dez. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; documentação da OpenAI, Anthropic e Perplexity sem agentes novos; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-12

Sábado. Cobre 11 e 12 Dez.

### 🔵 Anúncios oficiais
- **Introducing GPT-6.3 Astra**: OpenAI (https://openai.com/index/introducing-gpt-6-3-astra), 11 Dez, e changelog da API (https://developers.openai.com/api/docs/changelog), leitura direta. `gpt-6.3-astra` no ChatGPT e Codex (Plus, Pro, Business, Edu, Enterprise) e na API; 8/40 dólares por milhão, igual ao 6.2 Astra; 1,05 M de contexto, corte de conhecimento 18 Mai 2026 (https://developers.openai.com/api/docs/models/gpt-6.3-astra); áudio e vídeo à entrada, raciocínio persistente em beta (até 24 horas por turno). Configurações Healthcare em que a pesquisa web lê um índice dedicado de fontes médicas. Sem anúncio de default no Chat nem deprecações. Absorvido em models.md.
- **Upcoming Gemini 4 caching and pricing changes**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog), 11 Dez, e https://ai.google.dev/gemini-api/docs/caching, leitura direta. Antes: escrita na cache dos Gemini 4 sem custo. A partir de 12 Jan 2027: 1,25x o preço de entrada do nível, com TTL mínimo de 5 minutos para a leitura a 0,05x; `cache_control: {mode: off}` paga 1,0x. Gemini 3 e anteriores e Batch sem mudança. Absorvido em models.md.
- **Search Live adds new visual responses**: blog.google (https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/), 10 Dez, leitura direta. Respostas visuais com links na conversa por voz, modelo Gemini 4 Live, em todos os locais e línguas do AI Mode. Absorvido em models.md.
- **UGC Fresh Data Program: critérios para fóruns e sites de perguntas**: Search Central (https://developers.google.com/search/updates), 11 Dez. A página pública de perfil do autor passa a opcional (a atribuição continua obrigatória); `QAPage` com `upvoteCount` e `answerCount` nos exemplos. Fora do segmento.
- **Compliance API apaga projetos**: release notes da Claude Platform (https://platform.claude.com/docs/en/release-notes/overview), 11 Dez. Sem efeito em pesquisa.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Business Hub: verificação por domínio e mais empresas**: a página de ajuda (https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt, leitura direta) lista verificação por DNS TXT, meta tag, ficheiro HTML ou Cloudflare, além de telefone, email, Shopify e Persona; fora dos EUA algumas fichas reclamam-se pelo telefone ou domínio. Segundo https://www.seroundtable.com/chatgpt-business-hub-open-to-more-businesses-and-adds-verification-methods-42741.html (secundária), o texto de elegibilidade deixou de se limitar a comércio eletrónico e serviços online; a versão que lemos ainda mostra as duas categorias. Insights com intervalo de datas à escolha (https://www.seroundtable.com/chatgpt-business-hub-insights-custom-dates-42738.html).
- **Google AI Overviews: links externos de 71% para 15%** das respostas a 11 Dez, segundo dados da Peec AI; sem amostra nem confirmação da Google. https://www.seroundtable.com/google-ai-overviews-external-links-drop-42743.html (secundária).
- **Google AI Mode: cartões "Where to learn more"** com links para editores e redes sociais no fim da resposta. https://www.seroundtable.com/google-ai-mode-where-learn-more-42736.html (secundária).
- **Volatilidade forte antes do fim do core de Dezembro**, ainda aberto desde 24 Nov. https://www.seroundtable.com/google-pre-core-update-volatility-42744.html (secundária); https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- GPT-6.3 Astra: modelo de topo pago, não o que um comprador encontra por defeito no Chat; o Tracker e o Deck Builder ficam como estão. Jogada: nenhuma troca de modelo; rever a 18 Dez se a OpenAI o puser como default de algum plano.
- Cache paga no Gemini 4: as perguntas do Tracker são de turno único e não se repetem, exatamente o caso que paga mais se passar o mínimo de 4.096 fichas. Jogada: no Tracker, acrescentar `cache_control: {mode: off}` às chamadas ao `gemini-4-hydrogen` antes de segunda 11 Jan 2027, e conferir no `weekly_audits.total_cost_usd` da semana de 12 Jan.
- Business Hub com verificação por domínio: se abriu a serviços, uma empresa B2B portuguesa pode reclamar o perfil que o ChatGPT mostra. Jogada: segunda 14 Dez, tentar reclamar o perfil do destaque.ai com verificação DNS e anotar até onde vai `[verificar de primeira mão]`; se funcionar, entra como ação no playbook do ChatGPT e no pitch.
- Links externos no AIO a 15% (Peec AI): número de um painel só, sem amostra; não entra em benchmarks. Jogada: awareness; cruzar com os cliques do AI Overviews no Search Console quando a série estiver no Tracker (alerta de 10 Dez).
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT ainda por verificar de primeira mão (alerta de 20 Nov) `[verificar de primeira mão]`; API do Bing AI Performance sem acesso programático (blogs.bing.com sem post novo).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-11

Radar LLM/IA: GPT-5 (mini, nano, pro), o3 e o3-pro desligam hoje na API da OpenAI, com o `gpt-6.2-sol` como substituto principal ([deprecations da OpenAI](https://developers.openai.com/api/docs/deprecations)); nenhum é modelo que o Tracker chame. A Google lançou o Gemini Transcribe 1 (áudio) e reencaminhou o `gemini-omni-1.1-flash` para o 1.2, ao preço do 1.2 ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)). Sem modelos de texto novos nem mudanças de preço em OpenAI, Anthropic, xAI, Mistral ou DeepSeek ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news)). GEO/AEO: a OpenAI juntou links partilháveis de Business Agent e feeds de produto configurados dentro do ChatGPT; Max Bid e Max CPC saem na semana de 4 Jan ([SE Roundtable](https://www.seroundtable.com/chatgpt-ads-updates-42742.html)). O checkout UCP passou aos anúncios do YouTube nos EUA e aos comerciantes Shopify nos EUA, Canadá e Austrália; nada na UE ([blog.google](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/)). SEO/Google: nova versão das Quality Rater Guidelines (10 Dez): perguntas com várias partes, Highly Meets+, conteúdo desatualizado e ligeiramente enganador ([PDF da Google](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf)); os dados de IA generativa do Search Console chegaram ao Google Analytics ([ajuda do GA](https://support.google.com/analytics/answer/9164320#12102026)); core de Dezembro ainda aberto. Implicações: rever as páginas-chave dos clientes contra perguntas compostas e datas visíveis até sexta 18 Dez; mostrar aos clientes sem API o relatório de IA no GA. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-11

Sexta-feira. Cobre 10 e 11 Dez.

### 🔵 Anúncios oficiais
- **Search Quality Rater Guidelines, versão de 10 Dez 2026**: Google (https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf), leitura direta do change log (Appendix 2). 189 páginas. Orientação mais clara sobre interpretação e intenção da pergunta; Needs Met para perguntas com várias partes e nova nota Highly Meets+; Page Quality para conteúdo desatualizado (o histórico rotulado como tal pode ter nota alta) e conteúdo ligeiramente enganador. O change log não menciona AI Overviews. Resumo: https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html. Absorvido em frameworks.md §4.
- **Search Console generative AI metrics in Google Analytics**: Google Analytics Help (https://support.google.com/analytics/answer/9164320#12102026), 10 Dez, via SE Roundtable. Impressões, cliques e CTR do AI Overviews e do AI Mode na coleção Search Console do GA4, por página, país e dispositivo, desde 18 Mai 2026, separados das sessões. Absorvido em metrics.md.
- **UCP checkout expands across Google and more platforms**: blog.google (https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/), 10 Dez, leitura direta. Checkout UCP nos anúncios do YouTube (Demand Gen e Performance Max, feed do Merchant Center, Google Pay) em disponibilidade geral só nos EUA; Shopify alarga a todos os comerciantes elegíveis nos EUA, Canadá e Austrália; PayPal e WooCommerce "in the near future". UE não mencionada. Absorvido em commerce_playbooks.md.
- **GPT-5, GPT-5 mini, nano e pro, o3 e o3-pro desligados hoje**: deprecations da OpenAI (https://developers.openai.com/api/docs/deprecations), aviso de 11 Jun. Substitutos `gpt-6.2-sol`, `gpt-6.1-terra` e `gpt-6-luna`. Absorvido em models.md.
- **Gemini Transcribe 1 e Omni 1.1 Flash reencaminhado**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog), 10 Dez. `gemini-transcribe-1` substitui o `gemini-3.5-transcribe` (até 8 horas de áudio, 93 línguas); pedidos ao `gemini-omni-1.1-flash` passam ao `gemini-omni-1.2-flash` com o preço deste. Sem efeito em pesquisa.
- **Claude Platform: tags de projeto na Admin API (beta)**: release notes (https://platform.claude.com/docs/en/release-notes/overview), 10 Dez; Claude Duet fora de research preview (https://claude.com/changelog). Sem efeito em pesquisa.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: links partilháveis de Business Agent, novo layout "Ask [marca] a question", feeds de produto configurados dentro do ChatGPT (CSV, URL ou SFTP)**; Max Bid e Max CPC retirados na semana de 4 Jan 2027. Email da OpenAI a anunciantes, via https://www.seroundtable.com/chatgpt-ads-updates-42742.html (secundária); mercados não indicados.
- **Google AI Mode: teste de URL visível nos anúncios patrocinados**. https://www.seroundtable.com/google-ai-mode-ads-urls-42727.html (secundária, sem confirmação da Google).
- **Search Console: cliques de robôs nos relatórios de desempenho** desde cerca de 31 Out (num grupo de 28 páginas, 2106 cliques no Search Console contra 95 visitas no analytics). https://www.seroundtable.com/google-search-console-performance-reports-bots-42730.html (secundária, sem declaração da Google em 2026).

### 💡 Implicações para destaque.ai
- Quality Rater Guidelines: as perguntas com várias partes são a forma das perguntas feitas aos motores de IA, e a rubrica passa a premiar a página que responde a todas as partes. Jogada: até sexta 18 Dez, rever as 5 páginas-chave de cada cliente ativo contra uma pergunta composta do seu conjunto (ex.: "CRM para PME em Portugal com faturação certificada e preço por utilizador") e marcar como histórico, ou atualizar, o que tiver data visível antiga; serve de argumento no pitch de conteúdo.
- GA4 com o relatório de IA: o cliente sem integração por API passa a ver os cliques do AI Overviews ao lado do seu analytics. Jogada: na próxima reunião com cada cliente, mostrar o relatório no GA dele como linha de base e lembrar que o clique de IA continua sem ligação a sessões ou conversões; o Tracker mantém o pedido por API do alerta de 10 Dez (teste até segunda 14 Dez).
- Cliques de robôs no Search Console (por confirmar): antes de reportar subidas de cliques desde novembro, cruzar com as visitas no analytics nas páginas de ferramentas gratuitas e comparativos. Jogada: verificação nos relatórios de dezembro; awareness.
- Watches: checkout UE sem gatilho (UCP alargado só a EUA, Canadá e Austrália); anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT ainda por verificar de primeira mão (alerta de 20 Nov) `[verificar de primeira mão]`; API do Bing AI Performance sem acesso programático (último post de blogs.bing.com a 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-10

🚨 Alerta: a API do Search Console devolve desde 9 Dez cliques, impressões e CTR do AI Overviews e do AI Mode (`scope: generativeAi`, por página, histórico desde 18 Mai, sem consultas nem posição); ligar ao Tracker até 18 Dez ([Search Central](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)). Radar LLM/IA: sem modelos novos, deprecações novas ou mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [deprecations da OpenAI](https://developers.openai.com/api/docs/deprecations)). A Anthropic proibiu na política de uso o desenvolvimento de métodos para quebrar criptografia de uso corrente e ligou salvaguardas de criptoanálise no Opus 5.5, Fable 5.2 e Mythos 5.2 ([changelog da Claude](https://claude.com/changelog/cyber-safeguards-cryptanalysis)); a Messages API ganhou async tools ([release notes](https://platform.claude.com/docs/en/release-notes/overview)). Lembrete: GPT-5 e o3 desligam amanhã, sexta 11 Dez. GEO/AEO: os anúncios em formato hero 16:9 do ChatGPT ainda estão a chegar às contas ([ajuda da OpenAI](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics)); o Business Hub do ChatGPT deixou de aceitar mudança de logótipo ([ajuda da OpenAI](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)). SEO/Google: o spam update de Dezembro acabou a 9 Dez ([Status Dashboard](https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z)); o core de Dezembro continua aberto; sites com muito vídeo explícito sem ficheiros rastreáveis podem ser despromovidos em todas as páginas explícitas ([Search Central](https://developers.google.com/search/updates)). Implicações: ligar o `scope: generativeAi` ao Tracker (teste até 14 Dez); continuar sem atribuir movimentos de dezembro até o core fechar. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-10

Quinta-feira. Cobre 9 e 10 Dez.

### 🔵 Anúncios oficiais
- **Generative AI performance data and platform properties in the Search Console API**: Google Search Central (https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms), 9 Dez, leitura direta. Parâmetro opcional `scope` na Search Analytics API; `generativeAi` devolve cliques, impressões e CTR das funcionalidades de IA generativa (AI Overviews e AI Mode na Pesquisa, Discover generativo) para os tipos `web`, `webMultimodal` e `discover`, desde 18 Mai 2026, com as dimensões e filtros dos relatórios da interface; sem posição média nem consultas. Propriedades de plataforma (YouTube, Instagram, TikTok, X) passam a ler-se pela API (`sc-creator-profile:`) e entram no export para BigQuery. Absorvido em metrics.md; mudança metodológica registada.
- **December 2026 spam update concluído**: Status Dashboard (https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z), leitura direta. "The rollout was complete as of December 9, 2026", cerca de 1 dia e 4 horas. O core de Dezembro, aberto desde 24 Nov, continua sem fim declarado. Absorvido em models.md.
- **Updated guidance on allowing Googlebot to fetch explicit video files**: Search Central (https://developers.google.com/search/updates), 9 Dez. Sites com muito vídeo explícito sem ficheiros de vídeo rastreáveis "may experience demotion across all explicit pages" na pesquisa web e de vídeo. Fora do segmento.
- **Updates to our Usage Policy and cyber safeguards for cryptanalysis**: Anthropic (https://claude.com/changelog/cyber-safeguards-cryptanalysis), 8 Dez. A política de uso proíbe desenvolver métodos novos ou melhores para quebrar criptografia de uso corrente; salvaguardas ativas no Opus 5.5, Fable 5.2 e Mythos 5.2, com efeito estimado em menos de 0,006% das sessões no Opus. Segue as declarações conjuntas de 2 e 5 Dez. Sem efeito em pesquisa.
- **Async tools na Messages API**: release notes da Claude Platform (https://platform.claude.com/docs/en/release-notes/overview), 9 Dez. Uma chamada a ferramenta lenta pode responder logo com `status: "running"` e o resultado chega depois; também em beta nos Managed Agents. Sem efeito em pesquisa.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: anúncios hero 16:9 ainda em rollout** no Ads Manager; até lá, imagens 1:1. https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics (via https://www.seroundtable.com/openai-chatgpt-hero-ad-units-42712.html); mercados não indicados.
- **ChatGPT Business Hub: logótipo bloqueado**: "Businesses are unable to update their logo at this time", sem prazo. https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt (via https://www.seroundtable.com/chatgpt-business-hub-logo-42724.html).
- **Bing: AI Overviews com caixa de pesquisa e botão AI Mode; teste de botão "View Now" nos anúncios dos AI Overviews** (secundárias, listadas em https://www.seroundtable.com/recap-12-09-2026-42725.html). Interface.
- **Google AI Mode: título da citação cortado no hífen** em alguns cartões de artigo (bug). https://www.seroundtable.com/google-ai-mode-broken-hyphen-article-card-bug-42690.html (secundária).

### 💡 Implicações para destaque.ai
- API do Search Console com dados de IA: a linha de base de cliques do AI Overviews deixa de depender de alguém abrir a interface. Jogada: pedido de teste com `scope: generativeAi` num cliente até segunda 14 Dez e série diária por página no Tracker até sexta 18 Dez; frase do pitch "cliques do AI Overviews por página, automáticos, desde maio" a partir dessa data. Ver alerta.
- Spam update fechado, core aberto: os gráficos de dezembro continuam com duas datas marcadas (24 Nov e 8 Dez) e sem atribuição até o core fechar; sem mudança de pitch.
- Business Hub do ChatGPT sem mudança de logótipo: quem estiver a criar o perfil de um cliente deve carregar o logótipo certo à primeira. Jogada: confirmar o ficheiro do logótipo antes de qualquer registo novo no Business Hub; awareness.
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo (hero 16:9 ainda em rollout, mercados não indicados); anúncios nos AI Overviews do Bing em PT ainda por verificar de primeira mão (alerta de 20 Nov) `[verificar de primeira mão]`; API do Bing AI Performance sem acesso programático (feed de blogs.bing.com vazio nesta rede).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-09

Radar LLM/IA: sem modelos de texto novos, deprecações novas ou mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek desde ontem ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [deprecations da OpenAI](https://developers.openai.com/api/docs/deprecations)). A Google lançou o modelo de imagem Nano Banana 3: GA na Gemini API, só no nível pago, e é ele que passa a criar e editar imagens na Pesquisa, no AI Mode e no Lens ([Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [blog.google](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/)). A Claude Platform tirou de beta o Centralized Management ([release notes](https://platform.claude.com/docs/en/release-notes/overview)). Lembrete: GPT-5 e o3 desligam na sexta, 11 Dez. GEO/AEO: a Ahrefs comparou ~3 mil páginas que o ChatGPT encontrou: 54% das citadas respondem à pergunta, contra 22% das ignoradas; resposta no topo e schema não fazem diferença; 59% das citações somem no dia seguinte ([Ahrefs](https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/)). A Ahrefs lançou ainda um índice de 600 M+ perguntas em cinco motores, sem dizer que países cobre ([Ahrefs](https://ahrefs.com/blog/ai-prompt-index/)). SEO/Google: spam update de Dezembro lançado a 8 Dez, global, até uma semana, por cima do core de Dezembro ainda aberto ([Status Dashboard](https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z)). Implicações: não atribuir movimentos de dezembro a nenhuma das duas atualizações até ambas fecharem; o item 1 do playbook do ChatGPT ganhou fonte; frase do pitch e artigo do alerta de 2 Dez vencem hoje. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-09

Quarta-feira. Cobre 8 e 9 Dez.

### 🔵 Anúncios oficiais
- **December 2026 spam update**: Google Search Status Dashboard (https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z), leitura direta. Lançado a 8 Dez às 00:29 PST, global e em todas as línguas, rollout "may take up to a week". Corre em paralelo com o core de Dezembro, aberto desde 24 Nov. Absorvido em models.md.
- **Create and edit images in Search with Nano Banana 3**: blog.google (https://blog.google/products-and-platforms/products/search/nano-banana-3-search/), 8 Dez, leitura direta. O novo modelo de imagem passa a criar e editar imagens na Pesquisa, no AI Mode (menu +) e no Lens (Create), "in all supported AI Mode locations and languages", com sessão iniciada e 18+. Sem mudança documentada nas citações.
- **Gemini Nano Banana 3 GA e Managed Agents Dashboard**: changelog da Gemini API (https://ai.google.dev/gemini-api/docs/changelog), 8 Dez. `gemini-nano-banana-3` no nível pago (sem gratuito), até 8K, SVG por camadas, grounding na Pesquisa Google e na pesquisa de imagens; painel de agentes no AI Studio.
- **Centralized Management is out of beta**: release notes da Claude Platform (https://platform.claude.com/docs/en/release-notes/overview), 8 Dez. Chaves da Admin API que valem para várias organizações. Sem efeito em pesquisa.

### 📊 Estudos & dados
- **How to Get Cited by ChatGPT (Based on Our Data)**: Ahrefs (https://ahrefs.com/blog/how-to-get-cited-by-chatgpt/), 8 Dez. Em ~760 perguntas e ~3 mil páginas (GPT-6 Luna, Out a Nov 2026), 54% das páginas citadas respondem à pergunta contra 22% das ignoradas; schema +2,2% sem significância; 59% das citações desaparecem no dia seguinte e ~75% voltam em 20 dias; só 0,87% das páginas novas foram citadas (mediana 76 dias). Absorvido em benchmarks.md §58, frameworks.md §5 e playbook do ChatGPT.
- **Introducing: Ahrefs' 600M+ AI Prompt Visibility Index**: Ahrefs (https://ahrefs.com/blog/ai-prompt-index/), 8 Dez. Base de 600 M+ perguntas com respostas guardadas em AIO, AI Mode, Gemini, ChatGPT e Perplexity, derivadas de People Also Ask e palavras-chave, atualizada mensalmente; 199 USD por índice ou 699 USD os cinco; países não indicados. Absorvido em tools.md §7.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: "Enable agent chats"**: botão de conversa com um agente patrocinado nos anúncios, em campanhas com objetivo de conversão. https://help.openai.com/en/articles/20001651-setting-up-a-sponsored-business-agent-in-ads-manager (via https://www.seroundtable.com/openai-chatgpt-ads-enable-agent-chats-42703.html); mercados não indicados.
- **Search Console: notificação para Googlebot bloqueado com 403**: exemplo partilhado por John Mueller, páginas críticas a devolver 403 podem sair dos resultados. https://www.seroundtable.com/google-notification-blocking-googlebot-http-403-42705.html (secundária; sem documentação da Google).
- **AI Mode: carrosséis de receitas em consultas sem marca**. https://www.seroundtable.com/google-ai-mode-recipe-carousels-unbranded-queries-42694.html (secundária).
- **Perplexity: `inline_links` na Context API**: links em Markdown como `[texto](URL)`, incompatível com `snapshot_as_of`. https://docs.perplexity.ai/changelog (Dezembro sem dia).

### 💡 Implicações para destaque.ai
- Duas atualizações sobrepostas: com o spam update por cima do core de Dezembro, qualquer subida ou descida de um cliente nesta quinzena não tem dono. Jogada: nos relatórios de dezembro, marcar 24 Nov e 8 Dez nos gráficos e não atribuir nada a nenhuma das duas até ambas fecharem no Status Dashboard; sem mudança de pitch.
- O estudo da Ahrefs dá número ao que já vendemos: a página que responde por extenso ganha à que trata o tema, e o schema sozinho não move o ChatGPT. Jogada: até sexta 11 Dez, pôr os 54% contra 22% e os 59% de volatilidade diária na secção de método do deck e no texto que explica porque o Tracker lê frequência semanal e não capturas isoladas; serve também para desmontar propostas de concorrentes centradas em schema.
- AI Prompt Index da Ahrefs: concorrente de dashboard com perguntas sintéticas a partir de palavras-chave, sem cobertura de Portugal declarada. Jogada: awareness; se um prospect o citar, responder com as nossas perguntas medidas em pt-PT nos dez motores.
- Prazos: frase do pitch e artigo sobre os cliques do AI Overviews no Search Console vencem hoje (alerta de 2 Dez). Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (feed de blogs.bing.com vazio nesta rede).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-08

Radar LLM/IA: sem modelos novos, deprecações novas ou mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek desde ontem ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [Gemini API](https://aistudio.google.com/docs/changelog), [changelog da OpenAI](https://developers.openai.com/api/docs/changelog)). Na Perplexity, a Context API aceita `subqueries` nos highlights e o `deepseek-v4-pro-0813` passa a recusar structured output ([changelog](https://docs.perplexity.ai/changelog)). GEO/AEO: a Google diz que o Discover está agora alinhado com sinais da Pesquisa para travar conteúdo de IA de baixa qualidade (Search Central Live Zurique; [SE Roundtable](https://www.seroundtable.com/google-discover-ai-slop-eligibility-gate-42689.html), secundária); um anúncio de emprego da Google fala em anúncios na app Gemini ([SE Roundtable](https://www.seroundtable.com/google-ads-to-gemini-42692.html), secundária, sem anúncio). SEO/Google: desde 5 Dez o Search Console classifica consultas de marca com mais precisão, e os filtros de marca podem mostrar menos cliques e impressões sem que a Pesquisa tenha mudado ([anomalias de dados](https://support.google.com/webmasters/answer/6211453)); a 7 Dez a Google passou orientação de 2006 para a documentação (redirecionamentos para URLs bloqueados no robots.txt, fuso horário no `<lastmod>`, aspas curvas em sitemaps) ([Search Central](https://developers.google.com/search/updates)); core de Dezembro sem fim declarado ([Status Dashboard](https://status.search.google.com/summary)). Implicações: anotar 5 Dez em qualquer série de marca do Search Console antes do próximo relatório a cliente; prazo de hoje dos scripts da Perplexity com `snapshot_as_of` por fechar; frase do pitch e artigo do alerta de 2 Dez vencem amanhã, quarta 9 Dez. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-08

Terça-feira. Cobre 7 e 8 Dez.

### 🔵 Anúncios oficiais
- **Search Console: precision improvements in branded query classification**: página de anomalias de dados (https://support.google.com/webmasters/answer/6211453), leitura direta. A partir de 5 Dez, os relatórios de desempenho filtrados por consultas de marca podem mostrar menos cliques e impressões; a mudança é interna ao Search Console e não afeta a Pesquisa. Absorvido em metrics.md.
- **Ported still-relevant guidance from 2006 blog posts**: Search Central (https://developers.google.com/search/updates), 7 Dez. Como se reportam redirecionamentos para URLs bloqueados no robots.txt nos erros de rastreio, fuso horário obrigatório no formato W3C Datetime do `<lastmod>`, evitar aspas curvas em sitemaps XML escritos à mão, e correspondência de caracteres acentuados nos sites multilingues. Documentação, sem mudança de comportamento.

### ⚙️ Mudanças nas plataformas
- **Perplexity: `subqueries` na Context API e structured output recusado no `deepseek-v4-pro-0813`**: até 4 subperguntas por pedido ajudam a escolher os excertos dentro das partes selecionadas pela `query`; o modelo DeepSeek devolve 400 (ou `response.failed` em stream) quando se pede structured output, sem passar ao modelo seguinte da lista. https://docs.perplexity.ai/changelog (Dezembro sem dia). Nenhum modelo chamado pelo Tracker.
- **Google Discover alinhado com sinais da Pesquisa contra conteúdo de IA de baixa qualidade**, com uma barreira de elegibilidade (diapositivo no Search Central Live de Zurique, 4 Dez). https://www.seroundtable.com/google-discover-ai-slop-eligibility-gate-42689.html (secundária).
- **Anúncios na app Gemini**: anúncio de emprego da Google para um cargo de engenharia de anúncios na app Gemini, contra o que a Google dizia até aqui. https://www.seroundtable.com/google-ads-to-gemini-42692.html (secundária; não é anúncio de produto).
- **ChatGPT: anúncios com várias imagens e botão de ação em teste**. https://www.seroundtable.com/visual-chatgpt-ads-42697.html (secundária; mercados não indicados).
- **Google December 2026 core update**: listado desde 24 Nov, sem fim declarado. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Quebra na série de marca do Search Console: um cliente que compare a quota de pesquisas de marca antes e depois de 5 Dez vê uma descida que é do classificador, não da procura. Jogada: anotar 5 Dez em todos os gráficos de marca do Search Console e do Tracker antes do próximo relatório mensal a cliente; sem mudança de pitch.
- Anúncios na Gemini: ainda é sinal, não produto. Jogada: registar em ai_ads.md só quando houver anúncio da Google; awareness para o serviço de AI ads.
- Prazos em curso: scripts da Perplexity com `snapshot_as_of` (prazo hoje); frase do pitch e artigo sobre os cliques do AI Overviews no Search Console até amanhã, quarta 9 Dez.
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-07

Radar LLM/IA: sem modelos novos, deprecações novas ou mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek desde a corrida de ontem ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [Gemini API](https://aistudio.google.com/docs/changelog), [deprecations da OpenAI](https://developers.openai.com/api/docs/deprecations)). A página do Claude Sonnet 5, o modelo que o Tracker chama para o `claude`, aparece marcada "Legacy", com retirada não antes de 30 Jun 2027 e sem anúncio de mudança do default no claude.ai ([Anthropic](https://platform.claude.com/docs/en/models/sonnet-5/overview)). Cortes de treino: passagem semanal feita, 13 linhas relidas na fonte primária, nenhum corte mudou; a fonte do `grok-4.3` passa para docs.grok.com (301 desde 5 Dez), ainda sem data publicada ([xAI](https://docs.grok.com/docs/models)). GEO/AEO: sem novidades com fonte primária; a entrevista da equipa de Search Relations com Aleyda Solis é opinião, sem anúncio ([SE Roundtable](https://www.seroundtable.com/google-search-interview-2027-42695.html)). SEO/Google: Search Central e changelog dos robôs sem entradas depois de 4 Dez; core de Dezembro sem fim declarado ([Status Dashboard](https://status.search.google.com/summary)). Implicações: confirmar até amanhã, terça 8 Dez, os scripts da Perplexity com `high` e `snapshot_as_of` (ver 6 Dez); a frase do pitch e o artigo do alerta de 2 Dez vencem quarta 9 Dez; levantar a pergunta "o claude.ai Free/Pro já serve o Sonnet 5.5?" na próxima revisão de models.md, sem mudar o Tracker sem fonte. Robôs: 18 listas lidas, sem mudanças (ccbot.json voltou a responder: 5 prefixos). Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-07

Segunda-feira. Sem novidades significativas hoje.

### ⚙️ Mudanças nas plataformas
- **Anthropic: Claude Sonnet 5 marcado "Legacy"**: a página do modelo diz "Legacy. Released June 30, 2026", estado "Active (legacy)", retirada não antes de 30 Jun 2027, e recomenda migrar para o Sonnet 5.5. https://platform.claude.com/docs/en/models/sonnet-5/overview (leitura direta; sem data da marcação). Não há anúncio de que o claude.ai Free/Pro tenha mudado de modelo; o buyer default do Tracker fica `claude-sonnet-5`.
- **Google December 2026 core update**: listado desde 24 Nov, sem fim declarado. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Sonnet 5 em legado: o Tracker mede o que o comprador vê no claude.ai, e a Anthropic ainda não disse que isso mudou. Jogada: na revisão semanal de models.md (próxima segunda, 14 Dez) procurar fonte primária sobre o modelo do claude.ai Free/Pro e só então trocar a linha `claude`; sem mudança de pitch.
- Prazos em curso: scripts da Perplexity com `snapshot_as_of` até terça 8 Dez; frase do pitch e artigo sobre os cliques do AI Overviews no Search Console até quarta 9 Dez.
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (feed de blogs.bing.com sem itens novos).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-06

Radar LLM/IA: a Anthropic e a OpenAI publicaram a 5 Dez uma declaração conjunta: ao testar modelos ainda por lançar, encontraram fragilidades na matemática de parte da criptografia da internet, que não afetam os padrões pós-quânticos do NIST; reportaram ao governo dos EUA, restringiram o acesso aos achados, puseram salvaguardas nos modelos e antecipam as suas migrações pós-quânticas para o primeiro semestre de 2027 ([Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)). Na Perplexity, o nível `high` da Agent API passa a Code Mode e a Context API ganha estados de erro novos e um limite de tempo por pedido ([changelog](https://docs.perplexity.ai/changelog)). Nenhum modelo chamado pelo Tracker ou pelo Deck Builder muda; sem mudanças de preço. GEO/AEO: sem novidades com fonte primária (fim de semana). SEO/Google: Search Central e changelog dos robôs sem entradas depois de 4 Dez; core de Dezembro ainda sem fim ([Status Dashboard](https://status.search.google.com/summary)). Implicações: nenhuma jogada nova; as do alerta de 2 Dez (frase do pitch e artigo sobre os cliques do AI Overviews no Search Console) vencem quarta 9 Dez. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-06

Domingo. Cobre 5 e 6 Dez.

### 🔵 Anúncios oficiais
- **Joint statement from Anthropic and OpenAI on recent advances in cryptography**: Anthropic (https://www.anthropic.com/news/joint-statement-cryptography) e OpenAI (https://openai.com/index/joint-statement-recent-advances-cryptography, só RSS), 5 Dez. Fragilidades achadas por investigadores das duas empresas a testar modelos por lançar; sem algoritmos nomeados, sem efeito nos padrões pós-quânticos do NIST, sem mudança de API. As duas restringiram o acesso aos achados e acrescentaram salvaguardas nos modelos comerciais. Segue a declaração de 2 Dez sobre a transição pós-quântica (https://www.anthropic.com/news/joint-statement-post-quantum-cryptography).

### ⚙️ Mudanças nas plataformas
- **Perplexity: `high` passa a Code Mode e Context API com estados novos**: `high` aponta para `high@2026-12-01.0` (tool calls a partir de programas em JavaScript, sem o limite de 40 chamadas a ferramentas, mantém o de 40 passos; `snapshot_as_of` no `web_search` devolve 400; `high@2026-11-11.0` mantém o comportamento antigo); Context API com `transient_error`, `persistent_error` e `timeout_ms` até 120 000 ms, `criteria_error` removido. https://docs.perplexity.ai/changelog (Dezembro sem dia).
- **Google AI Mode: reações com emoji de polegar nas perguntas** (4 Dez, não apanhado ontem): https://www.seroundtable.com/google-ai-mode-thumbs-up-emoji-queries-42675.html (secundária). Interface.
- **Google December 2026 core update**: listado desde 24 Nov, sem fim declarado. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Quem usa a Agent API da Perplexity com `high` e `snapshot_as_of` para reproduzir respostas datadas recebe agora 400. Jogada: confirmar até terça 8 Dez se algum script do Tracker ou do Deck Builder chama `high` com `snapshot_as_of` e, se sim, fixar `high@2026-11-11.0`; sem mudança de pitch.
- Declaração sobre criptografia: awareness, sem efeito em GEO. Não entra em conteúdo do site.
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-05

Radar LLM/IA: a Gemini API passou a guardar a cache implícita do Gemini 4 em disco até 12 horas, sem custo de armazenamento ([changelog](https://aistudio.google.com/docs/changelog)); a OpenAI anunciou a 1 Dez o fim do `gpt-realtime-2` e do `gpt-live-1` a 1 Jun 2027 ([deprecations](https://developers.openai.com/api/docs/deprecations)); na Perplexity, o DeepSeek V4.1 Flash e o GLM 5.3 Flash estão a 0 USD na Orchestrator API até 15 Dez, e os níveis `xhigh` e `ultra` da Agent API passam a Code Mode ([changelog](https://docs.perplexity.ai/changelog)); a documentação da xAI mudou de `docs.x.ai` para `docs.grok.com` (301). Nenhum modelo chamado pelo Tracker ou pelo Deck Builder muda; sem mudanças de preço de lista. GEO/AEO: o AI Mode passou a mostrar um cartão de navegação com sitelinks nas pesquisas por marca, às vezes sem resposta de IA por baixo (confirmado por Rajan Patel, Google; [SE Roundtable](https://www.seroundtable.com/google-ai-mode-navigational-site-feature-42688.html), secundária). SEO/Google: o `Storebot-Google` passou para a lista de robôs especiais (`special-crawlers.json`) ([changelog dos robôs](https://developers.google.com/crawling/docs/changelog)); documentação do botão de Favoritos com rótulos novos ([Search Central](https://developers.google.com/search/updates)); palavras-chave exatas e de frase do Google Ads elegíveis para anúncios no AIO e no AI Mode quando a pergunta é comercial ([ajuda do Google Ads](https://support.google.com/google-ads/answer/18826097)); core de Dezembro ainda sem fim ([Status Dashboard](https://status.search.google.com/summary)). Implicações: no próximo pitch de AI ads, dizer que já não é preciso PMax ou AI Max para aparecer no AIO; nas auditorias, contar a pesquisa por marca no AI Mode como superfície de navegação. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; uma mudança de documentação: o tracker tem de verificar o `Storebot-Google` contra `special-crawlers.json` em `lib/crawl/faixas.ts` (ou `bots.ts`), não contra `common-crawlers.json`. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-05

Cobre 4 e 5 Dez.

### 🔵 Anúncios oficiais
- **Moved `Storebot-Google` to the special-case crawlers list**: changelog dos robôs da Google (https://developers.google.com/crawling/docs/changelog), 4 Dez. O robô de compras estava por engano na página dos robôs comuns; os pedidos verificam-se contra `special-crawlers.json` e o DNS inverso `rate-limited-proxy`. Absorvido em como-os-motores-leem.md §5.3.
- **Added button label options and a new button attribute to the favorites documentation**: Search Central (https://developers.google.com/search/updates), 4 Dez. Atributo `data-label` (default, source, creator) no botão "Adicionar aos favoritos" e exemplos com `google-favorites-btn`.
- **Durable implicit caching (SSD) for Gemini 4 models**: changelog da Gemini API (https://aistudio.google.com/docs/changelog), 4 Dez. Prefixos removidos da cache em memória ficam até 12 horas em disco cifrado, sem taxa de armazenamento; projetos com retenção zero ficam só em memória. Baixa o custo efetivo de pedidos repetidos, não o preço de lista.
- **OpenAI: `gpt-realtime-2` e `gpt-live-1` descontinuados**: deprecations (https://developers.openai.com/api/docs/deprecations), aviso de 1 Dez, fim a 1 Jun 2027. Modelos de voz, fora do Tracker.
- **Claude Platform: File checks for Inference hooks (beta)**: release notes (https://platform.claude.com/docs/en/release-notes/api), 4 Dez. Verificação de ficheiros carregados no claude.ai para organizações Enterprise; sem efeito em pesquisa.

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: cartão de navegação para pesquisas por marca**: cartão parecido com o primeiro resultado orgânico, com sitelinks, às vezes sozinho e às vezes com resposta por baixo; Rajan Patel confirmou o lançamento e não sabe se a ausência de resposta é erro ou não determinismo. https://www.seroundtable.com/google-ai-mode-navigational-site-feature-42688.html (secundária, com declaração da Google no X).
- **Google Ads: correspondência exata e de frase elegível para anúncios no AIO e no AI Mode** quando a pergunta tem intenção comercial direta; não entra na correspondência contextual de perguntas exploratórias; não exige PMax nem AI Max. Ajuda: https://support.google.com/google-ads/answer/18826097; notícia: https://www.seroundtable.com/google-ads-exact-phrase-match-ai-42680.html (secundária). Mercados não indicados.
- **Bing AI Mode: anúncios fora de contexto**: a Microsoft diz que está a corrigir a segmentação dos anúncios nas perguntas de seguimento. https://www.seroundtable.com/microsoft-bing-ai-mode-ads-42676.html (secundária).
- **Perplexity**: `xhigh` e `ultra` da Agent API passam a Code Mode (versões `2026-12-01.0`); `perplexity/deepseek-v4.1-flash` e `perplexity/glm-5.3-flash` a 0 USD na Orchestrator API até 15 Dez, com limites por minuto e por hora. https://docs.perplexity.ai/changelog.
- **xAI: documentação mudou de endereço**: `docs.x.ai/docs/release-notes` responde 301 para https://docs.grok.com/docs/release-notes; sem notas novas depois do fim do `grok-build-0.1` (19 Nov).
- **Mistral: Vibe Slides (pré-visualização) e Workflows SDK v4**, 3 Dez. https://docs.mistral.ai/getting-started/changelog. Ferramentas, sem modelo novo.
- **Google December 2026 core update**: listado desde 24 Nov, sem fim declarado. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Anúncios no AIO com correspondência exata e de frase: a barreira de entrada para AI ads na Google desce para qualquer campanha de pesquisa normal. Jogada: atualizar até quarta 9 Dez a página de AI ads e o pitch ("não precisa de PMax nem AI Max para aparecer no AI Overview") e, na próxima conta de cliente com Google Ads, ver o relatório de posição dos anúncios nas superfícies de IA. Mercados por confirmar: `[verificar de primeira mão]` numa pesquisa comercial em pt-PT.
- Cartão de navegação no AI Mode: nas pesquisas por marca, o AI Mode passa a comportar-se como a SERP clássica, e os sitelinks voltam a contar. Jogada: a partir da próxima auditoria, incluir a pesquisa pelo nome da marca no AI Mode e registar se aparece o cartão e que sitelinks traz; awareness, sem mudança de pitch.
- `Storebot-Google`: quem verifica robôs pela lista comum marcava visitas verdadeiras do robô de compras como não verificadas. Jogada: corrigir no tracker esta semana (ver linha dos robôs no digest).
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT ainda por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-04

Radar LLM/IA: a Google descontinuou o `gemini-4-argon`, com os pedidos passados para o `gemini-4-carbon` a partir de 15 Dez ao mesmo preço, e lançou o Gemini 4 Live e o Live Translate ([changelog](https://aistudio.google.com/docs/changelog)); a Anthropic lançou um provider Terraform em beta ([release notes](https://platform.claude.com/docs/en/release-notes/api)); a OpenAI abriu os dots ao ChatGPT Plus em todo o mundo ([OpenAI](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)); o `gpt-5`, `gpt-5-mini`, `gpt-5-nano` e `o3` desligam a 11 Dez, aviso de Junho ([deprecations](https://developers.openai.com/api/docs/deprecations)); nenhum modelo chamado pelo Tracker ou pelo Deck Builder muda; sem mudanças de preço. GEO/AEO: no EEE, Portugal incluído, as unidades do DMA (aggregator, supplier, ecosystem carousel) passam a aparecer dentro do AI Overviews e do AI Mode ([Search Central](https://developers.google.com/search/updates)); a página "AI features and your website" foi fundida no AI optimization guide, que mantém "llms.txt não é preciso" ([guia](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)). SEO/Google: documentação do robots.txt corrigida: `429` igual a `5xx`, falha de DNS trava o rastreio sem recorrer à cache ([changelog dos robôs](https://developers.google.com/crawling/docs/changelog)); core de Dezembro ainda sem fim declarado ([Status Dashboard](https://status.search.google.com/summary)). Implicações: o alerta de 2 Dez tinha leitura do Search Console marcada para hoje; acrescentar `/robots.txt` com `429`/`503` e DNS à verificação de CDN nas auditorias a partir da próxima. Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Motores por rever (>30 dias sem mudança de texto): ver meta dos blocos; nenhum novo hoje.

## 2026-12-04

Cobre 3 e 4 Dez (sem corrida a 3 Dez).

### 🔵 Anúncios oficiais
- **Bringing the aggregator and supplier features to AI Mode and AI Overviews**: Google Search Central, registo de atualizações (https://developers.google.com/search/updates), 4 Dez. As unidades do DMA para serviços de pesquisa vertical e fornecedores diretos aparecem dentro do AI Mode e do AI Overviews para utilizadores no EEE; elegibilidade pela entrada no programa (formulário, ou regras de CSS para produtos) e pelo site incluído no controlo de IA generativa do Search Console. Doc: https://developers.google.com/search/docs/appearance/aggregator-feature. A 2 Dez as unidades tinham alargado à África do Sul. Absorvido em frameworks.md §5.
- **Bringing the ecosystem carousel to AI Mode**: Search Central (https://developers.google.com/search/updates), 3 Dez. O carrossel de dados interativos (bolsa, tempo, desporto) do EEE passa ao AI Mode. Doc: https://developers.google.com/search/docs/appearance/ecosystem-carousel.
- **Consolidated the AI features documentation into the AI optimization guide**: Search Central (https://developers.google.com/search/updates), 2 Dez. "AI features and your website" redireciona para https://developers.google.com/search/docs/fundamentals/ai-optimization-guide, que ganha uma secção de controlo e dicas de medição com os novos relatórios; a secção de mitos continua a dizer que llms.txt, divisão em pedaços e menções inautênticas não são precisos.
- **Corrected error handling details in Google's interpretation of the robots.txt specification**: changelog dos robôs (https://developers.google.com/crawling/docs/changelog), 2 Dez. `429` tratado como `5xx`; `5xx` e `429` podem usar a cópia em cache; falha de DNS ou de rede trava o rastreio sem cache; Google diz que o robô não mudou. Absorvido em frameworks.md §2.
- **Gemini API changelog**: (https://aistudio.google.com/docs/changelog; o endereço ai.google.dev redireciona), 1 a 3 Dez. `gemini-4-argon` descontinuado, pedidos passam para `gemini-4-carbon` a 15 Dez a 4/20 USD; `gemini-4-live` e `gemini-4-live-translate` (2 Dez); instruções de sistema a meio da conversa na Interactions API (3 Dez). Absorvido em models.md.
- **Claude Platform: Terraform provider (beta)**: release notes (https://platform.claude.com/docs/en/release-notes/api), 3 Dez. Ferramenta de administração, sem modelo novo.
- **Bringing dots to more people in ChatGPT**: OpenAI (https://openai.com/index/bringing-dots-to-more-people-in-chatgpt), 2 Dez (só RSS; página com 403). Assistente proativo no ChatGPT Plus a nível global; a 2 Dez também o plugin da Salesforce no ChatGPT e nos dots (https://openai.com/index/expanding-our-salesforce-partnership).
- **Search generative AI features: `googsrc=ai-uk`**: doc (https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic), 1 Dez, não apanhado a 2 Dez. Parâmetro nos links orgânicos clicados nas respostas de IA, só Reino Unido. Absorvido em metrics.md.

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: Gemini 4 Neon para AI Pro e Ultra**: selecionável ao lado do Hydrogen, que continua o default. https://www.seroundtable.com/google-ai-mode-gemini-4-neon-42681.html (secundária). Absorvido em models.md.
- **AI Overviews com carrossel de perguntas de seguimento**: teste visto por SE Roundtable. https://www.seroundtable.com/google-ai-overviews-follow-up-query-carousel-42660.html (secundária).
- **Perplexity**: página de marcação de conteúdo gerado por IA ao abrigo do artigo 50 do AI Act (https://www.perplexity.ai/hub/legal/ai-content-marking-detection); Amazon Ergo 1.0 (1/3 USD por milhão) e Gemini 4 Carbon na Orchestrator API; aviso do fim do `gpt-5`, `gpt-5-mini` e `gpt-5-nano` a 11 Dez. https://docs.perplexity.ai/changelog.
- **OpenAI: modelos GPT-5 e o3 desligam a 11 Dez** (aviso de 11 Jun): https://developers.openai.com/api/docs/deprecations. Nenhum é chamado pelo Tracker nem pelo Deck Builder.
- **Mistral: Codestral 25.08** descontinuado a 30 Nov, retirada a 31 Dez. https://docs.mistral.ai/getting-started/models.
- **Google December 2026 core update**: listado desde 24 Nov, sem fim declarado. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Unidades do DMA no AIO e AI Mode: para B2B SaaS quase não se aplica, mas para clientes de alojamento, viagens, retalho ou negócio local em Portugal é presença na resposta de IA que não depende de conteúdo. Jogada: na próxima proposta a um cliente destas verticais, incluir a verificação de elegibilidade ao aggregator/supplier e confirmar que o site não está excluído no controlo de IA generativa do Search Console; awareness para o resto.
- robots.txt: um `429` ou `503` no `/robots.txt` (comum atrás de proteção anti-robôs) ou um DNS instável trava o rastreio. Jogada: a partir da próxima auditoria técnica, pedir `/robots.txt` como Googlebot verificado e registar estado HTTP e resolução DNS; sem mudança de pitch.
- O guia da Google continua a dizer que llms.txt não é preciso, agora na página principal de IA. Jogada: manter a posição atual da skill (higiene, não alavanca) nas conversas comerciais; sem mudança.
- Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-12-02

🚨 Alerta: o Search Console passou a mostrar cliques e CTR do AI Overviews e do AI Mode para todos os sites, e grupos de consultas com quota de impressões em IA, em rollout gradual (ver alerta no topo; [Search Central](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)). Radar LLM/IA: a Google descontinuou o `gemini-2.5-pro` e o `gemini-2.5-flash` a 1 Dez, com os pedidos reencaminhados para o `gemini-3.8-flash` e o `gemini-3.5-flash-lite`; o Gemini 4 Carbon e o Argon saíram do preço introdutório: de 2/10 para 4/20 USD por milhão de tokens ([changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)); a Anthropic retirou o Claude Sonnet 4.5 da API a 30 Nov ([release notes](https://docs.claude.com/en/release-notes/api)); OpenAI só com a parceria AWS no re:Invent ([OpenAI](https://openai.com/index/openai-aws-reinvent-2026)); nenhum modelo chamado pelo Tracker muda. GEO/AEO: os Favoritos da Google (antigas Preferred Sources) passam a pesar nas respostas do AI Overviews e do AI Mode, em todas as línguas, para quem marcou o site ([documentação](https://developers.google.com/search/docs/appearance/favorites)); a Google publica um guia sobre "a conversa" nas respostas de IA e diz que o SEO continua válido ([Search Central](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation)). SEO/Google: nova opção para excluir o histórico de pesquisa do treino de IA ([blog.google](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)); checkout no AI Mode alargado à Austrália e Índia, fora da UE ([SE Roundtable](https://www.seroundtable.com/google-ai-mode-checkout-us-australia-india-42654.html), secundária); core update de Dezembro ainda sem início ([Status Dashboard](https://status.search.google.com/summary)). Robôs: 18 listas lidas, 17 OK, ccbot.json sem resposta nesta rede; sem mudanças. Implicações: ler os números novos no Search Console até sexta 4 Dez; botão de Favoritos no site do destaque.ai e recomendação aos clientes com conteúdo editorial até quarta 9 Dez. Passagem por motor feita (26 blocos; google_aio e google_ai_mode com itens novos). Watches: checkout UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios do Bing em PT ainda por verificar de primeira mão; API do Bing AI Performance sem acesso programático.

## 2026-12-02

Cobre 30 Nov a 2 Dez (sem corridas a 30 Nov e 1 Dez).

### 🔵 Anúncios oficiais
- **Deeper insights into your Search generative AI and property group performance in Search Console**: Google Search Central (https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), 1 Dez. Os relatórios de IA generativa (AIO, AI Mode, Discover) ganham cliques e CTR, a nível global; o relatório Insights ganha um cartão de grupos de consultas com impressões e quota de impressões (percentagem das respostas de IA do grupo com pelo menos um link para o site, em faixas de 20 pontos, só acima de 100 impressões, rollout gradual); relatórios de IA para YouTube, Instagram, TikTok e X; e grupos de propriedades. Sem menção à API. Absorvido em metrics.md §5.
- **Build your audience and measure performance with new Search updates**: blog.google (https://blog.google/products-and-platforms/products/search/discovery-updates-insights/), 1 Dez. Favoritos juntam Preferred Sources e Follows do Discover e aplicam-se ao Top Stories, AI Overviews, AI Mode e Discover; Search Profiles abertos a criadores e editores de todo o mundo. Doc: https://developers.google.com/search/docs/appearance/favorites (só domínios e subdomínios; em todas as línguas do AIO/AI Mode).
- **How to be heard within the AI search conversation**: Google Search Central (https://developers.google.com/search/blog/2026/12/the-ai-search-conversation), 1 Dez. AIO e AI Mode assentam nos sistemas de ranking da Pesquisa; recomenda conteúdo de experiência própria, imagens e vídeo, e presença em plataformas sociais; cita GEO, AEO e "AI SEO" sem preferir termo.
- **New model training control for Search Services History**: blog.google (https://blog.google/products-and-platforms/products/search/search-services-history-controls/), 30 Nov. O utilizador pode manter o histórico e excluir a atividade futura em Pesquisa, Maps e Shopping do treino de modelos generativos; rollout global nos próximos meses.
- **Gemini API: deprecações e preços**: changelog (https://ai.google.dev/gemini-api/docs/changelog), 1 Dez. `gemini-2.5-pro` reencaminhado para `gemini-3.8-flash` e `gemini-2.5-flash` para `gemini-3.5-flash-lite`, faturados ao preço do destino; Gemini 4 Carbon e Argon passam de 2/10 para 4/20 USD por milhão (cache 0,20). Absorvido em models.md.
- **Claude Platform release notes**: (https://docs.claude.com/en/release-notes/api), 30 Nov e 1 Dez. Claude Sonnet 4.5 retirado da API (pedidos dão erro); Managed Agents em beta no Amazon Bedrock. Absorvido em models.md.
- **OpenAI and AWS expand partnership at re:Invent**: OpenAI (https://openai.com/index/openai-aws-reinvent-2026), 1 Dez. GPT-6 Cyber, Sol e Luna no Bedrock via Daybreak; GPT-6.2 Cyber "coming soon". Nada sobre a pesquisa do ChatGPT.

### 📊 Estudos & dados
- **Números da Google sobre cliques de IA**: blog.google e Search Central, 1 Dez. Quase um terço dos cliques das funcionalidades de IA vai para sites que o utilizador não visitava pela Pesquisa há um ano; 50% dos sites com impressões diárias em IA têm CTR mais alto lá do que na Pesquisa em geral; 1 em 5 pesquisas no AI Mode usa voz, imagens ou documentos. Números do fornecedor, sem método. Absorvido em benchmarks.md §57.

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: checkout na Austrália e Índia**: a ajuda da Google passou de "eligible U.S. retailers" para "eligible US, Australia, and India retailers". https://www.seroundtable.com/google-ai-mode-checkout-us-australia-india-42654.html (secundária). Watch de comércio: alarga o UCP, mas sem UE.
- **Reddit continua a cair no Google**: Glenn Gabe mostra quedas na Alemanha, Itália e Espanha com o core update de Novembro, sobretudo nas páginas traduzidas por IA. https://www.seroundtable.com/reddit-continues-to-decline-42637.html (secundária, gráficos Sistrix e Semrush).
- **Perplexity: Code Mode na Agent API**: changelog (https://docs.perplexity.ai/changelog), Dezembro. Ferramenta para programadores.
- **Google December 2026 core update**: listado desde 24 Nov, ainda sem início. https://status.search.google.com/summary.

### 💡 Implicações para destaque.ai
- Cliques e quota de IA no Search Console: é o maior ganho de medição do ano para clientes Google-first, e um argumento para quem vende só dashboard. Jogada: até sexta 4 Dez, ler os números do destaque.ai e de um cliente; no Tracker, mapear as perguntas medidas para os grupos de consultas da Google como prova cruzada. Muda o pitch (ver alerta).
- Favoritos: é a primeira alavanca documentada pela Google para aparecer no AIO e no AI Mode que não depende de ranking, e vale em português. Jogada: até quarta 9 Dez, botão "Add to favorites" no blog do destaque.ai e recomendação nos playbooks dos clientes com conteúdo editorial (itens novos no google_aio).
- Reddit a perder terreno no Google: a "presença em comunidades" dos playbooks não é só Reddit. Jogada: na próxima auditoria, verificar quais comunidades o AIO cita em PT para a categoria antes de recomendar Reddit; awareness.
- Watches: checkout UE sem gatilho (AI Mode ganhou AU e IN); anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-29

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta; o RSS da OpenAI continua sem itens depois de 24 Nov, a Anthropic nada depois de 9 Nov em modelos, a Gemini API nada depois de 19 Nov, a xAI só com as retiradas de Novembro já registadas ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [Gemini API](https://aistudio.google.com/docs/changelog), [xAI](https://docs.x.ai/docs/release-notes)). GEO/AEO: a Salesforce promove o Palmata (monitor de visibilidade em IA vindo da Contentful) com o CEO a escrever "Goodbye SEO"; o guia da própria Salesforce diz que o SEO continua a ser a base ([Search Engine Journal](https://www.searchenginejournal.com/seo-pulse-core-updates-ranking-feedback-google-agent-wordpress/599171/), secundária). SEO/Google: o WordPress caiu para 38,3% dos sites (43,2% há um ano) e os sites sem CMS identificado subiram para 33,1% (W3Techs, leitura direta a 29 Nov; via o mesmo artigo do SEJ); a primeira semana limpa depois do core update de Novembro (25 Nov a 1 Dez) apanha Black Friday e Cyber Monday; o de Dezembro continua sem início ([Google](https://status.search.google.com/summary)). Robôs: 18 listas lidas, todas a responder com prefixos (o `ccbot.json` voltou a responder nesta rede); sem agentes novos. Implicações: avisar os clientes de retalho de que a comparação do core update de Novembro fica contaminada pela Black Friday, até segunda 30 Nov; pôr o Palmata na lista de concorrentes do pitch. Passagem por motor feita (26 blocos, nenhuma mudança externa). Watches sem gatilho; a verificação dos anúncios do Bing em PT continua por fazer (alerta de 20 Nov).

## 2026-11-29

### 📊 Estudos & dados
- **W3Techs, CMS usage**: leitura direta a 29 Nov: WordPress em 38,3% de todos os sites (43,2% há um ano, segundo o SEJ); "none" (sem CMS que a W3Techs identifique) em 33,1%, contra 28,6% há um ano. Contexto e números do ano anterior via [Search Engine Journal, SEO Pulse de 28 Nov](https://www.searchenginejournal.com/seo-pulse-core-updates-ranking-feedback-google-agent-wordpress/599171/) (secundária para a comparação anual).

### ⚙️ Mudanças nas plataformas
- **Google: medir o core update de Novembro**: concluído a 24 Nov; a Google manda comparar uma semana inteira depois da conclusão com uma semana antes do início, e a primeira semana depois (25 Nov a 1 Dez) inclui Thanksgiving, Black Friday e Cyber Monday. [Search Engine Journal](https://www.searchenginejournal.com/seo-pulse-core-updates-ranking-feedback-google-agent-wordpress/599171/) (secundária, cita a documentação de core updates da Google).
- **Google December 2026 core update**: continua listado desde 24 Nov como informação, sem início; o SEJ diz que pode começar já a 1 Dez. [Status Dashboard](https://status.search.google.com/summary).
- **Reino Unido: recurso para sites retirados do índice**: o SEJ diz que a partir de 17 Dez os sites com utilizadores britânicos removidos manualmente do índice podem recorrer pelo processo exigido pela CMA. Não encontrámos a data numa fonte primária; fica por confirmar. [Search Engine Journal](https://www.searchenginejournal.com/seo-pulse-core-updates-ranking-feedback-google-agent-wordpress/599171/) (secundária).
- **Salesforce: Palmata**: Marc Benioff publicou a 18 Nov "Goodbye SEO. Hello Palmata!"; o Palmata (lançado pela Contentful em Junho de 2026, agora vendido como produto Salesforce ligado ao Marketing Cloud) acompanha o que os assistentes de IA dizem de uma marca. [Search Engine Journal](https://www.searchenginejournal.com/seo-pulse-core-updates-ranking-feedback-google-agent-wordpress/599171/) (secundária). Absorvido em tools.md (watchlist).

### 💡 Implicações para destaque.ai
- Core update e Black Friday: um cliente de retalho que compare a semana de 25 Nov com Outubro vai ler a Black Friday como efeito do core update (ou escondê-lo). Jogada: até segunda 30 Nov, nota curta aos clientes com comércio: comparar 2 a 8 Dez com 27 Out a 2 Nov, ano contra ano para a época, e anotar 24 Nov no Search Console; se o core de Dezembro começar a 1 Dez, a janela limpa desaparece e diz-se isso.
- Um terço dos sites sem CMS conhecido: nas auditorias, não assumir plugin de SEO a tratar de canonical, robots meta e sitemaps. Jogada: na próxima auditoria técnica, o primeiro passo do checklist passa a ser "o que gera estes elementos?"; awareness, sem mudança de pitch.
- Palmata: a Salesforce entra no mercado de monitorização de visibilidade em IA com distribuição pelo Marketing Cloud, que muitos clientes B2B portugueses já pagam. Jogada: até sexta 4 Dez, uma linha no deck de concorrência a separar dashboard (Palmata, Peec, Profound) de quem diz o que fazer em pt-PT; o argumento do próprio guia da Salesforce ("SEO is still the foundation") serve contra o "Goodbye SEO".
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov, precisa de uma pessoa com browser em Portugal); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-28

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta; o RSS da OpenAI continua sem itens depois de 24 Nov, a Anthropic nada depois de 20 Nov, a Gemini API nada depois de 19 Nov ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [Gemini API](https://aistudio.google.com/docs/changelog), [xAI](https://docs.x.ai/docs/release-notes)). SEO/Google: a Google juntou a orientação sobre erros 404 na documentação do Search Central e acrescentou às páginas de sitemaps que omitir um URL não impede a indexação ([Search Central, 27 Nov](https://developers.google.com/search/updates)); core update de Dezembro ainda sem início ([Google](https://status.search.google.com/summary)). AI ads: a Microsoft confirma anúncios no Copilot desde 2024 e os anúncios do Bing AI Mode perderam o contorno ([SE Roundtable](https://www.seroundtable.com/microsoft-advertising-ads-in-copilot-42629.html), secundária). Robôs: 18 listas lidas, 17 a responder com prefixos; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede; sem agentes novos. Implicações: rever a regra de deteção de anúncios do Copilot e do Bing no Tracker até quarta 2 Dez; nada de novo para o pitch. Passagem por motor feita (26 blocos; google_aio, google_ai_mode, copilot e copilot_bing PT/EN com nota). Watches sem gatilho; a verificação dos anúncios do Bing em PT continua por fazer (alerta de 20 Nov).

## 2026-11-28

### 🔵 Anúncios oficiais
- **Expanded guidance on handling 404 errors / Ported still-relevant guidance from 2005 blog posts**: [Search Central, updates de 27 Nov](https://developers.google.com/search/updates) (leitura direta). A doc de erros de rastreio ganha uma secção sobre quando corrigir 404 no Search Console: 404/410 para páginas que não existem são esperados e não dão ação manual, 404 conhecidos quase não gastam orçamento de rastreio (ao contrário de 5xx e 429), não se bloqueiam 404 no robots.txt e redirecionar para a homepage conta como soft 404. As páginas de sitemaps passam a dizer que omitir um URL não impede a indexação (usar `noindex`), que índices de sitemaps aninhados não são suportados e que sitemaps HTML não se submetem. Detalhe via [SE Roundtable](https://www.seroundtable.com/google-404-and-sitemaps-docs-42634.html).

### ⚙️ Mudanças nas plataformas
- **Microsoft: anúncios no Copilot**: a Microsoft Advertising confirmou num comentário no LinkedIn que "Ads have been serving in Copilot since 2024", depois de uma captura a circular; mercados não ditos. [SE Roundtable, 27 Nov](https://www.seroundtable.com/microsoft-advertising-ads-in-copilot-42629.html) (secundária). Absorvido em ai_ads.md.
- **Bing AI Mode: anúncios sem contorno**, mais misturados com a resposta orgânica. [SE Roundtable, 27 Nov](https://www.seroundtable.com/bing-ai-mode-ads-differentiate-42625.html) (secundária). Absorvido em ai_ads.md.
- **Google AI Mode: até 10 imagens numa pergunta** na app Google, sem declaração da Google. [SE Roundtable, 27 Nov](https://www.seroundtable.com/google-ai-mode-multiple-images-42620.html) (secundária).
- **Google December 2026 core update**: continua listado desde 24 Nov como informação, sem início. [Status Dashboard](https://status.search.google.com/summary).

### 💡 Implicações para destaque.ai
- Anúncios do Bing sem contorno: a separação pago/orgânico nas capturas do `copilot_bing` (pedida no alerta de 20 Nov) não pode depender do aspeto visual. Jogada: até quarta 2 Dez, confirmar que o Tracker marca o anúncio pela etiqueta do próprio elemento ("Sponsored"/"Ad") e não pelo contorno; awareness para o serviço de AI ads, sem mudança de pitch.
- Doc de 404 e sitemaps: dá linguagem da Google para duas perguntas frequentes de clientes (404 no Search Console e páginas fora do sitemap). Jogada: na próxima auditoria técnica, citar a secção nova em vez de explicar à mão; só awareness.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov, precisa de uma pessoa com browser em Portugal); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-27

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta; o RSS da OpenAI não tem itens depois de 24 Nov, a Anthropic nada depois do fecho da IPO a 20 Nov, a Gemini API nada depois de 19 Nov ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [Gemini API](https://aistudio.google.com/docs/changelog), [xAI](https://docs.x.ai/docs/release-notes)). GEO/AEO: a Ahrefs mediu em França, três meses depois da chegada do AIO, um efeito líquido de -24,4% no CTR das palavras-chave com AIO e -26,2% na posição 1, sobre 31 612 palavras-chave ([Ahrefs](https://ahrefs.com/blog/ai-overviews-ctr-france/)); um paper mede uma rede paga de GEO com 1 985 contas que responde por 4,5% a 20% das páginas citadas em nove motores ([arXiv](https://arxiv.org/abs/2611.26564)). SEO/Google: core update de Dezembro ainda sem início no Status Dashboard ([Google](https://status.search.google.com/summary)); bug no local pack a mostrar "No reviews" em fichas com avaliações, sem resposta da Google ([SE Roundtable](https://www.seroundtable.com/google-local-pack-no-reviews-bug-42624.html), secundária). Robôs: 18 listas lidas, 17 a responder com prefixos; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede; documentação da OpenAI, Anthropic, Perplexity e Google sem agentes novos. Implicações: trocar o -58% americano pelo intervalo francês nas estimativas de clientes portugueses até segunda 30 Nov; a nota aos clientes sobre o core update de Dezembro era para hoje. Passagem por motor feita (26 blocos; google_aio PT/EN com nota). Watches sem gatilho; a verificação dos anúncios do Bing em PT continua por fazer (alerta de 20 Nov).

## 2026-11-27

### 📊 Estudos & dados
- **AI Overviews Cut CTR by -24.4% in France (3 Month Update)**: [Ahrefs, 26 Nov](https://ahrefs.com/blog/ai-overviews-ctr-france/) (leitura direta). 31 612 palavras-chave francesas (7 726 com AIO), Junho a Outubro de 2026, com as palavras-chave sem AIO como linha de base: efeito líquido de -24,4% no CTR (bruto -22,4%); na posição 1, 11,06% para 8,69% com AIO contra 11,78% sem, -26,2% líquido. O AIO chegou a França a 22 Jul 2026. Absorvido em benchmarks.md §55.

### ⚙️ Mudanças nas plataformas
- **Google: local pack com "No reviews"**: fichas com avaliações aparecem sem estrelas no local pack, de forma intermitente; sem declaração da Google. [SE Roundtable, 26 Nov](https://www.seroundtable.com/google-local-pack-no-reviews-bug-42624.html) (secundária).
- **Google December 2026 core update**: continua listado desde 24 Nov como informação, sem início. [Status Dashboard](https://status.search.google.com/summary).

### 📄 Research académico
- **GEOHunter: Mapping a Generative Engine Optimization Network in the Wild**: Tang, Wang, Li, Shivakumar, Meng, Tian, [arXiv 2611.26564](https://arxiv.org/abs/2611.26564) (19 Nov, pré-publicação). Uma rede que vende colocação em respostas de IA com listicles em três plataformas chinesas (1 985 contas, 466 357 colocações) responde por 4,5% a 20% das páginas citadas em nove motores dos EUA e da China; os autores pedem defesas ao nível da conta e da plataforma. Absorvido em benchmarks.md §56.

### 💡 Implicações para destaque.ai
- CTR do AIO num mercado europeu: o número que usamos com clientes (-58%, Ahrefs EUA) mede um AIO maduro em inglês; França, com data de chegada conhecida, dá -24% a -26% líquido nos primeiros três meses. Jogada: até segunda 30 Nov, nas propostas e relatórios para clientes portugueses, estimar perda de cliques com o intervalo francês e citar o americano como teto de longo prazo; propor ao founder uma linha nova `aio_ctr_eu` na tabela do deck (benchmarks.md § Deck Builder core stats), decisão dele. Muda o pitch em número, não em serviço.
- GEOHunter: dá prova publicada de que a venda de listicles em massa funciona hoje e de que é exatamente o que os motores vão aprender a descontar. Jogada: na próxima proposta em que um concorrente prometa "colocação garantida em respostas de IA", usar o paper e a política de spam da Google como argumento; awareness, sem serviço novo.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão (alerta de 20 Nov, precisa de uma pessoa com browser em Portugal); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts depois de 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-26

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://www.anthropic.com/news), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog), [xAI](https://docs.x.ai/docs/release-notes)). A Perplexity abriu o Time Machine na API: `snapshot_as_of` devolve a cópia que ela guardou de uma página até 365 dias atrás ([Perplexity](https://docs.perplexity.ai/changelog)). GEO/AEO e AI ads: a OpenAI diz num email de produto que os Business Agents saem dos EUA para empresas elegíveis "in supported markets", e que podem entrar em campanhas como Sponsored Business Agent; mercados não listados, Portugal por confirmar ([SE Roundtable](https://www.seroundtable.com/chatgpt-ads-updates-42623.html), secundária). SEO/Google: core update de Dezembro listado no Status Dashboard desde 24 Nov como informação, ainda sem início ([Google](https://status.search.google.com/summary)); AI Mode nas coleções do Google Imagens ([SE Roundtable](https://www.seroundtable.com/google-image-collections-ask-anything-ai-mode-42595.html), secundária). Robôs: 18 listas lidas, sem mudanças (Amazon em HTML, cerca de 1293, 817 e 1024 endereços). Implicações: tentar criar um Business Agent com uma ficha portuguesa até terça 1 Dez; a verificação dos anúncios do Bing em PT continua por fazer (alerta acima). Passagem por motor feita (26 blocos; chatgpt, perplexity e google_ai_mode PT/EN com nota).

## 2026-11-26

### 🔵 Anúncios oficiais
- **Time Machine: snapshot_as_of on the Search API and the Context API**: [docs.perplexity.ai/changelog](https://docs.perplexity.ai/changelog) (Novembro, sem dia; leitura direta, não apanhado antes). A Search API, a Context API e as ferramentas `web_search` e `fetch_url` da Agent API aceitam um corte até 365 dias atrás; cada resultado vem da cópia da página que a Perplexity guardou até essa data, sem ir à página ao vivo, e sem cópia o resultado vem vazio. Na mesma página, `perplexity_context` no servidor MCP. Confirma que a Perplexity guarda versões datadas das páginas que lê.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: Business Agents fora dos EUA e Sponsored Business Agent**: email de produto da OpenAI citado pela [SE Roundtable, 25 Nov](https://www.seroundtable.com/chatgpt-ads-updates-42623.html) (secundária; a ajuda da OpenAI não foi encontrada). Empresas elegíveis de comércio eletrónico e serviços online "in supported markets outside the U.S." podem criar um Business Agent no Business Hub e pô-lo numa campanha como Sponsored Business Agent; ainda CTA "Learn more" nos anúncios de imagem, Reach e Frequency no Ads Manager e na Ads API, e ocultar preços de promoção acabada no feed. Mercados não listados. Absorvido em ai_ads.md. `[verificar de primeira mão]`
- **Google Imagens: "Ask anything" nas coleções**: pergunta ao AI Mode sobre todas as imagens guardadas numa coleção. [SE Roundtable](https://www.seroundtable.com/google-image-collections-ask-anything-ai-mode-42595.html) (secundária).
- **Bing Imagens: botão "Ask"** em teste sobre as imagens, para juntar contexto à pesquisa visual. [SE Roundtable](https://www.seroundtable.com/bing-search-ask-visual-search-image-button-42590.html) (secundária).
- **Google December 2026 core update**: no [Status Dashboard](https://status.search.google.com/summary) desde 24 Nov como informação, sem início registado.

### 💡 Implicações para destaque.ai
- Sponsored Business Agent: se abrir em Portugal, é a primeira conversa patrocinada da OpenAI que uma marca portuguesa pode comprar, e encaixa no serviço de AI ads. Jogada: até terça 1 Dez, com uma ficha verificada no Business Hub (a da destaque.ai serve), tentar criar o Business Agent com país Portugal e registar a mensagem exata onde parar; se passar, artigo no site na mesma semana. Possível serviço novo, a decidir depois da verificação.
- Time Machine da Perplexity: a Perplexity responde a partir de cópias guardadas, e uma página corrigida pode continuar a ser lida na versão antiga até a cópia se renovar. Jogada: nas auditorias, a partir da próxima, ao corrigir um facto numa página de cliente, verificar com `snapshot_as_of` que cópia a Perplexity tem antes de concluir que a correção não pegou. Critério novo de checklist, sem mudança de pitch.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo (Business Agents acima por confirmar); anúncios nos AI Overviews do Bing em PT continuam por verificar de primeira mão, prazo de 24 Nov falhado, precisa de uma pessoa com browser em Portugal; API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-25

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta; o RSS da OpenAI só traz o Shirudo (segurança de Linux com a Cisco), investigação e casos de clientes ([RSS da OpenAI](https://openai.com/news/rss.xml), [Anthropic](https://platform.claude.com/docs/en/release-notes/api)). O changelog da Gemini API mudou de endereço para `aistudio.google.com/docs/changelog`, sem entradas depois de 19 Nov ([Google](https://aistudio.google.com/docs/changelog)). GEO/AEO: a Google publicou como o AI Overviews e o AI Mode escolhem e mostram links (resultados ordenados mais fan-out; só páginas indexadas e elegíveis para snippet; diversidade de fontes; verificação automática de cada afirmação) ([Google](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality)) e escreveu que o Google-Extended não afeta a presença na Pesquisa, AI Overviews e AI Mode incluídos ([Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)). O nosso playbook do AI Overviews mandava permitir o Google-Extended por causa do AIO: corrigido hoje. SEO/Google: core update de Novembro concluído a 24 Nov; core update de Dezembro pré-anunciado, sobre perguntas longas e complexas e resultados personalizados, data de início por anunciar ([Google](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X)). Robôs: 18 listas lidas, 17 a responder com prefixos; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede; documentação sem agentes novos. Implicações: análise do core update de Novembro hoje; aviso do core update de Dezembro aos clientes até sexta 27 Nov; auditorias deixam de tratar o Google-Extended como risco de AIO a partir de hoje. Passagem por motor feita (26 blocos; google_aio com o item 3 reescrito, google_ai_mode, copilot, copilot_bing, gemini, perplexity e chatgpt PT/EN com nota).

## 2026-11-25

### 🔵 Anúncios oficiais
- **Google November 2026 core update: concluído**: [status.search.google.com, 24 Nov](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc) (leitura direta). "The rollout was complete as of November 24, 2026", 14 dias depois do início.
- **December 2026 core update, pré-anunciado**: [status.search.google.com, 24 Nov](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X) (leitura direta). "Multiple improvements" à forma como os sistemas percebem e ordenam conteúdo, incluindo perguntas longas e complexas, e melhores resultados personalizados para quem tem a personalização ligada; todas as línguas e mercados; "scheduled to be released in December 2026", sem dia. Primeiro core update anunciado antes de começar.
- **Attribution and factuality in Search generative AI features**: [Search Central, 24 Nov](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality) (leitura direta). As fontes partem dos resultados ordenados; o modelo pode fazer pesquisas relacionadas; só entram páginas indexadas e elegíveis para snippet; os links equilibram relevância e qualidade com "a diverse set of helpful sources"; verificações automáticas confirmam se cada afirmação tem apoio. Absorvido em frameworks.md §5.
- **Generative AI controls e Google-Extended**: [gen-ai-controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) e [Google-Extended](https://developers.google.com/crawling/docs/google-extended), ambas de 24 Nov (leitura direta). Separam treino de grounding; o Google-Extended "doesn't affect a site's inclusion in Search" e o AI Overviews e o AI Mode dependem da opção de IA generativa do Search Console e do `nosnippet`/`max-snippet`; o sinal partilhado `__usage_ai-training` fica para "early 2027". Absorvido em frameworks.md §2, benchmarks.md §27 e engine_playbooks.md (google_aio).
- **Google Search ranking hub**: [developers.google.com/search/docs/ranking](https://developers.google.com/search/docs/ranking/) com princípios de ranking, página "stay informed" (pré-anúncios, inícios e fins no Status Dashboard) e formulário de feedback sobre mudanças de ranking. Via [SE Roundtable](https://www.seroundtable.com/google-search-ranking-hub-42616.html); "stay informed" lida diretamente.

### 📊 Estudos & dados
- **Links mais abaixo no AI Overviews**: David Konitzny (Peec AI), via [SE Roundtable](https://www.seroundtable.com/google-pushing-links-in-ai-overviews-down-42600.html) (secundária, amostra não indicada). AIO com o primeiro link inline no primeiro terço da resposta: 76,8% a 21 Set, 51,8% a 20 Nov, com quedas por volta de 9 e 30 Out.

### ⚙️ Mudanças nas plataformas
- **Bing: cartão "AI Generated answer"**: separado dos blocos AI Overviews e Copilot Search, em mobile e desktop; sem declaração da Microsoft. [SE Roundtable](https://www.seroundtable.com/bing-ai-generated-answer-42598.html) (secundária).
- **Perplexity: Gemini 4 Neon e Hydrogen na Orchestrator API**: $3,00/$15,00 e $1,50/$7,50 por milhão de tokens de entrada/saída; Neon também na Agent API. [docs.perplexity.ai/changelog](https://docs.perplexity.ai/changelog) (Novembro, sem dia). API, sem efeito em como se aparece.

### 💡 Implicações para destaque.ai
- Google-Extended: dizíamos aos clientes que bloqueá-lo custava visibilidade no AIO; a Google diz por escrito que não. Jogada: a partir de hoje, nas auditorias e propostas, o Google-Extended é decisão de treino e o check de AIO passa a ser "opção de IA generativa do Search Console ligada e snippet sem restrições nas páginas-chave"; `SKILL.md` § Audit workflow precisa de uma pessoa até sexta 27 Nov (fora dos caminhos da routine). Mudança de método, sem mudança de pitch.
- Core update de Dezembro com perguntas complexas e personalização: é exatamente o terreno das respostas de IA. Jogada: enviar aos clientes até sexta 27 Nov uma nota curta com a linha de base de cada um (Search Console e Tracker) tirada antes do arranque, para ler o efeito depois. Serviço existente, nova peça de conteúdo.
- Links mais abaixo no AIO: menos cliques por citação. Jogada: nos relatórios deste mês, ler presença no AIO e cliques do AIO separadamente; awareness.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT continuam por verificar de primeira mão (alerta de 20 Nov); API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts novos).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-24

Radar LLM/IA: a Anthropic descontinuou o Claude Opus 4.5 (`claude-opus-4-5-20251101`), com retirada da API a 22 Jan 2027 e migração recomendada para o Opus 5.5; não é modelo que o Tracker chame ([Anthropic](https://docs.claude.com/en/release-notes/api)). Sem modelos novos nem mudanças de preço em OpenAI, Google, xAI, Mistral, DeepSeek ou Meta ([RSS da OpenAI](https://openai.com/news/rss.xml), [changelog da Gemini API](https://ai.google.dev/gemini-api/docs/changelog)). GEO/AEO: a ajuda de compras do ChatGPT deixou de dizer que os resultados de produto não são influenciados por parcerias da OpenAI ([OpenAI](https://help.openai.com/en/articles/11128490-improved-shopping-results-from-chatgpt-search)). SEO/Google: respostas do AIO e do AI Mode ajustadas ao contexto de pesquisa recente de cada utilizador, e Personal Intelligence a ler o Google Wallet, com Drive e app Gemini nas próximas semanas ([Google](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/)); core update no décimo quarto dia, sem fim anunciado ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 18 listas lidas, 17 a responder com prefixos; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede. Robôs: o tracker tem de mudar `lib/crawl/bots.ts`: `APIs-Google` passa a pedido de utilizador (IPs de `user-triggered-fetchers.json`, ignora o robots.txt) e a cadeia de `User-Agent` leva agora ponto e vírgula depois de `APIs-Google`; doze agentes da Google passam a documentados (lista no §5.3) ([Google](https://developers.google.com/crawling/docs/changelog)). Implicações: a verificação de primeira mão dos anúncios do Bing em PT (prazo hoje) não se fez nesta sessão, sem browser em Portugal: precisa de uma pessoa (alerta acima); análise do core update amanhã, quarta 25 Nov. Passagem por motor feita (26 blocos; chatgpt, claude, gemini, google_aio, google_ai_mode, copilot e copilot_bing PT/EN com nota).

## 2026-11-24

### 🔵 Anúncios oficiais
- **A more tailored Google Search that's uniquely yours**: [blog.google, 23 Nov](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/) (leitura direta). Personal Intelligence no AI Mode passa a poder ler o Google Wallet (em rollout), com Drive e app Gemini "in the coming weeks", a juntar ao Gmail, Calendar e Photos; opt-in em Search Personalization. E, para todos: "more personally relevant responses in AI Overviews and AI Mode, tailored to your recent search context". Mercados não indicados.
- **Documented additional existing crawlers and user-triggered fetchers**: [changelog dos robôs da Google, 23 Nov](https://developers.google.com/crawling/docs/changelog) (leitura direta). Doze agentes que já existiam passam a documentados (seis de caso especial, seis de pedido de utilizador); `APIs-Google` passa a pedido de utilizador, vem dos IPs de `user-triggered-fetchers.json` e ignora o robots.txt; a cadeia de `User-Agent` documentada estava sem um ponto e vírgula. Absorvido em como-os-motores-leem.md §5.3.
- **Claude Opus 4.5 deprecation**: [docs.claude.com, 23 Nov](https://docs.claude.com/en/release-notes/api) (leitura direta). Retirada da API a 22 Jan 2027; na mesma nota, Enterprise Frontier Safeguards em beta. Absorvido em models.md.
- **Introducing file slicing controls in the Gemini API**: [blog.google, 23 Nov](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) (leitura direta). Pedir só páginas, células ou segmentos de um ficheiro, pagando só esses tokens; todos os Gemini 4. API, sem efeito em como se aparece.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Shopping: parcerias**: a ajuda trocou "are not ads, nor influenced by any OpenAI partnerships" por "Product results are not ads; how products and merchants are selected is described below", e os critérios listados não falam em parcerias. [help.openai.com](https://help.openai.com/en/articles/11128490-improved-shopping-results-from-chatgpt-search) (leitura direta, página atualizada há 8 dias); visto por Juozas Kaziukėnas, via [SE Roundtable](https://www.seroundtable.com/chatgpt-product-results-may-be-influenced-by-openai-partnerships-42588.html). Absorvido em ai_ads.md.
- **Google AI Mode: "Dive deeper" ao vivo**: links com miniatura e descrição no fim de algumas respostas, anunciados a 15 Out. [SE Roundtable](https://www.seroundtable.com/google-ai-mode-dive-deeper-feature-live-42589.html) (secundária).
- **Bing: "AI Overviews" de volta a "Copilot Search"**: em teste, os dois nomes lado a lado. [SE Roundtable](https://www.seroundtable.com/bing-ai-overviews-to-copilot-search-42584.html) (secundária).
- **Google: FAQ sobre back button hijacking**: cinco perguntas; código de plataformas de anúncios continua permitido, a ação é sobre a página que tem o comportamento; aplica-se ao Discover. [SE Roundtable](https://www.seroundtable.com/google-faqs-back-button-hijacking-42601.html) (secundária).
- **Google Search Profiles: LinkedIn adicionável à mão**: [SE Roundtable](https://www.seroundtable.com/google-search-profiles-linkedin-support-42586.html) (secundária). `[verificar de primeira mão]` em Portugal, com o de ontem.
- **Google November 2026 core update**: décimo quarto dia, a janela de duas semanas acaba hoje sem nota de conclusão. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Personalização no AIO e AI Mode: o que o Tracker captura sem sessão passa a ser a linha de base e não o que vê um comprador com sessão iniciada a meio de uma pesquisa. Jogada: acrescentar esta semana uma frase à metodologia dos relatórios ("medição sem sessão nem histórico; o comprador com histórico pode ver outra resposta") antes que um cliente pergunte porque não se vê como no relatório. Mudança de pitch, sem serviço novo.
- ChatGPT Shopping: deixou de haver compromisso escrito de que parcerias não pesam nos resultados de produto. Jogada: nas propostas de AI ads e de comércio, a partir de hoje, não escrever "orgânico, independente de acordos" sobre o ChatGPT; escrever "não pago, critérios descritos pela OpenAI". Awareness com efeito no texto.
- Robôs da Google: `APIs-Google` como pedido de utilizador muda a classificação no Tracker. Jogada: corrigir `bots.ts` até sexta 27 Nov (classe e cadeia com ponto e vírgula), junto com a decisão já marcada sobre as listas da Amazon.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT continuam por verificar de primeira mão, prazo de hoje falhado por falta de browser em Portugal nesta sessão; API do Bing AI Performance sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-23

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta ([Anthropic](https://www.anthropic.com/news), [RSS da OpenAI](https://openai.com/news/rss.xml)). O post da OpenAI de 22 Nov "Perplexity and Intelligence" é sobre a métrica de perplexidade na avaliação de modelos, não sobre a empresa ([OpenAI](https://openai.com/index/perplexity-and-intelligence), só resumo no RSS). Cortes de treino: passagem semanal feita, 13 linhas relidas na fonte e todas iguais ([OpenAI](https://developers.openai.com/api/docs/models/gpt-5.6-luna) e restantes páginas de modelo). GEO/AEO: a Meta documenta o `Meta-WebIndexer` como o robô que lê a web para as respostas da Meta AI e cita e liga as páginas, separado do de treino ([Meta](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/), página de 21 Mai, lacuna nossa e não novidade). SEO/Google: Search Profiles a abrir fora dos EUA, Canadá e Índia, visto em Espanha, sem anúncio da Google ([SE Roundtable](https://www.seroundtable.com/google-search-profiles-global-42591.html), secundária); core update no décimo terceiro dia, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). AI ads: o ChatGPT Business Hub tem um botão para ligar a conta de anúncios, que só leva à consola do Ads Manager ([SE Roundtable](https://www.seroundtable.com/chatgpt-business-hub-ad-account-42592.html), secundária). Robôs: 18 listas lidas, 17 a responder com prefixos; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede, por confirmar fora. Robôs: o tracker tem de ver em `lib/crawl/bots.ts` se reconhece `Meta-WebIndexer`, `Meta-ExternalFetcher`, `Amzn-SearchBot` e `Amzn-User`, e em `lib/crawl/faixas.ts` se passa a ler as três listas de IPs da Amazon (`developer.amazon.com/amazonbot/ip-addresses/`, `/searchbot-ip-addresses/`, `/live-ip-addresses/`, em HTML e não em JSON) em vez de só DNS inverso ([Amazon](https://developer.amazon.com/amazonbot)). Implicações: robots.txt dos clientes lido também para `Meta-WebIndexer` a partir desta semana; verificação dos anúncios do Bing em PT continua com prazo amanhã, terça 24 Nov (alerta acima). Passagem por motor feita (26 blocos; meta_ai e chatgpt PT/EN com nota).

## 2026-11-23

### 🔵 Anúncios oficiais
- **Perplexity and Intelligence**: [openai.com, 22 Nov](https://openai.com/index/perplexity-and-intelligence) (só resumo no RSS). Investigação sobre a perplexidade como medida de progresso dos modelos e base comum de avaliação. Nada sobre a Perplexity, a empresa, nem sobre pesquisa.

### ⚙️ Mudanças nas plataformas
- **Meta: robôs documentados que a skill não tinha**: a página [Meta Web Crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/) (atualizada a 21 Mai 2026, lida hoje) separa o `Meta-WebIndexer` ("Allowing Meta-WebIndexer in your robots.txt file helps us cite and link to your content in Meta AI's responses"), o `Meta-ExternalAgent` (treino), o `Meta-ExternalFetcher` (pedido do utilizador; "may bypass robots.txt rules") e o `Meta-ExternalAds`. Não é notícia de hoje, é lacuna nossa. Absorvido em engine_playbooks.md (meta_ai), frameworks.md, models.md e como-os-motores-leem.md §5.3.
- **Amazon: três agentes e três listas de IPs**: [developer.amazon.com/amazonbot](https://developer.amazon.com/amazonbot) documenta o `Amazonbot` (pode treinar modelos da Amazon), o `Amzn-SearchBot` (pesquisa, por exemplo Alexa; sem treino) e o `Amzn-User` (pedido do utilizador; pode não seguir todo o robots.txt), cada um com lista de IPs em página HTML (cerca de 1290, 815 e 1020 endereços hoje). O §5.3 só tinha DNS inverso. Absorvido em como-os-motores-leem.md §5.3 e frameworks.md.
- **Google Search Profiles fora dos EUA, Canadá e Índia**: reivindicados em Espanha e noutros países, sem anúncio da Google; exige 10 mil seguidores no TikTok, YouTube, Instagram ou X. [SE Roundtable](https://www.seroundtable.com/google-search-profiles-global-42591.html) (secundária). `[verificar de primeira mão]` em Portugal.
- **ChatGPT Business Hub: "Connect an ad account"**: liga a ficha da empresa à conta do Ads Manager; depois o botão passa a "Create an ad on ChatGPT" e só abre a consola. [SE Roundtable](https://www.seroundtable.com/chatgpt-business-hub-ad-account-42592.html) (secundária). Business Hub continua só EUA.
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov; a janela de duas semanas fecha por volta de amanhã. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Meta AI: até hoje dizíamos que aparecer na Meta AI era "ter o nome nas páginas que a Meta lê", sem dizer qual robô as lê. Jogada: a partir da próxima auditoria, o check de robots.txt lê também `Meta-WebIndexer` e `Amzn-SearchBot`, e um cliente que bloqueia toda a Meta para travar o treino é avisado de que bloqueia também as respostas. Critério novo de checklist, sem mudança de pitch.
- Tracker, verificação de robôs: as visitas da Amazon passam a poder ser confirmadas por IP e não só por DNS. Jogada: decidir até sexta 27 Nov se `faixas.ts` lê as três páginas da Amazon (exigem leitura de HTML, não JSON); até lá, DNS inverso continua válido.
- Search Profiles: só awareness; entra na proposta de quem tem porta-voz com audiência própria quando estiver confirmado em PT.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão até amanhã, 24 Nov; API do Bing AI Performance continua sem acesso programático (blogs.bing.com sem posts novos).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-22

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta ([Anthropic](https://www.anthropic.com/news), [RSS da OpenAI](https://openai.com/news/rss.xml)). A xAI retirou o `grok-build-0.1` da API a 19 Nov ([xAI](https://docs.x.ai/docs/release-notes)); não é modelo que o Tracker chame. A Perplexity tem embeddings novos, `pplx-embed-v2-context-9b` e `-0.6b`, que calculam cada bloco à luz do documento inteiro, a $0,12 e $0,02 por milhão de tokens de texto (modelo novo, sem antes/depois) ([Perplexity](https://docs.perplexity.ai/changelog)). GEO/AEO: sem novidade primária de mecanismo. SEO/Google: core update no décimo segundo dia, sem atualização desde 10 Nov; a janela fecha por volta de terça 24 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). AI ads: a Microsoft Advertising pôs em disponibilidade geral a declaração de imagem e vídeo gerados por IA, com a etiqueta "Made with AI" nos anúncios ([SE Roundtable](https://www.seroundtable.com/bing-ads-made-with-ai-label-42579.html), secundária). Robôs: 18 listas lidas, todas a responder com prefixos; documentação sem agentes novos. Robôs: o tracker tem de confirmar em `lib/crawl/faixas.ts` que a lista do `Google-Agent` vem de `developers.google.com/static/crawling/ipranges/user-triggered-agents.json`: o caminho antigo `/static/search/apis/ipranges/` continua a dar 200 mas com a lista de 3 Mar (4 prefixos contra 20). Implicações: corrigir esse caminho até segunda 23 Nov se for o antigo; verificação de primeira mão dos anúncios do Bing em PT continua com prazo terça 24 Nov (alerta acima); análise do core update na quarta 25 Nov. Passagem por motor feita (26 blocos; perplexity PT/EN com nota).

## 2026-11-22

### 🔵 Anúncios oficiais
- **Perplexity Embeddings API: pplx-embed-v2-context-9b e pplx-embed-v2-context-0.6b**: [docs.perplexity.ai/changelog](https://docs.perplexity.ai/changelog) (Novembro, sem dia; entre as entradas de 17 e 18 Nov, não apanhado nessas corridas). Um só modelo para consultas, documentos em blocos e imagens; um documento enviado como lista ordenada de blocos dá a cada bloco um embedding "that takes the rest of the document into account", e capturas de página dão um embedding por faixa horizontal. $0,12 (9b) e $0,02 (0.6b) por milhão de tokens de texto. A Perplexity não diz se a pesquisa dela usa este modelo.
- **grok-build-0.1 end of life**: [docs.x.ai/docs/release-notes](https://docs.x.ai/docs/release-notes), 19 Nov. Deixa de ser servido na API. O `grok-4.7` continua o mais recente na documentação; Grok 4.8 sem data de API.
- **Google, 19 Nov, não apanhados antes**: [Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) (só título lido) e [importação de histórico de outros assistentes para a app Gemini](https://blog.google/innovation-and-ai/products/gemini-app/switch-ai-assistants-transfer-history/) (resumo de preferências gerado no assistente anterior e ZIP de conversas). Produto e API, sem efeito em como se aparece.

### ⚙️ Mudanças nas plataformas
- **Microsoft Advertising: "Made with AI"**: definições de transparência de conteúdo gerado por IA em disponibilidade geral; o anunciante declara imagem ou vídeo gerados por IA (no Ads Studio, por API ou no feed de produto) e pode juntar marca visível. [SE Roundtable](https://www.seroundtable.com/bing-ads-made-with-ai-label-42579.html) (secundária, cita o blog da Microsoft).
- **Códigos promocionais nas respostas de IA**: AI Overviews, ChatGPT e outros mostram códigos de desconto de lojas na resposta, sem clique para os sites de cupões (capturas de Glenn Gabe e Metehan Yesilyurt). [SE Roundtable](https://www.seroundtable.com/google-chatgpt-coupon-codes-42581.html) (secundária, sem dados).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).
- **Google: listas de IPs dos robôs**: todas em `developers.google.com/static/crawling/ipranges/`; o caminho antigo de `user-triggered-agents.json` em `/static/search/apis/ipranges/` responde 200 sem redirecionamento com `creationTime` 3 Mar 2026 e 4 prefixos, contra 20 prefixos (20 Nov) no caminho novo, que é o que a documentação aponta ([Allow Google-Agent traffic](https://developers.google.com/crawling/docs/crawlers-fetchers/allow-google-agent), leitura direta). Atualizado em como-os-motores-leem.md §5.3.

### 💡 Implicações para destaque.ai
- Tracker, verificação de robôs: uma lista parada que responde 200 é o caso pior, porque nada dá erro e o `Google-Agent` vindo de IPs novos passa a "não verificado". Jogada: confirmar em `lib/crawl/faixas.ts` na segunda 23 Nov que as cinco listas da Google vêm de `/static/crawling/ipranges/` e, se não, trocar o caminho no mesmo dia.
- AI ads: com os anúncios nos AI Overviews do Bing abertos em PT pelas campanhas PMax, criativos gerados por IA passam a aparecer ao lado de respostas de IA. Jogada: acrescentar à checklist das propostas de AI ads, esta semana, a linha "declarar imagens e vídeos gerados por IA no Microsoft Advertising" (o Google Ads já tem etiqueta equivalente). Melhoria de pitch, não serviço novo.
- Embeddings contextuais da Perplexity: só awareness; reforça, sem provar, a regra de auditoria de que um bloco tem de se perceber no contexto da página (frameworks.md §2, extração por blocos).
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão até terça 24 Nov; API do Bing AI Performance continua sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-21

Radar LLM/IA: sem modelos novos nem mudanças de preço em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta. A Anthropic fechou a entrada em bolsa a 20 Nov, sem modelo nem preço novo ([Anthropic](https://www.anthropic.com/news)); a OpenAI publicou a 20 Nov como combate a destilação adversarial dos seus modelos (treino, salvaguardas, deteção e sanções), só título e resumo lidos ([RSS da OpenAI](https://openai.com/index/combatting-adversarial-distillation)). GEO/AEO: sem novidade primária de mecanismo. SEO/Google: Connected Apps no Search e na app Gemini pelo Universal Commerce Protocol, só EUA ([blog.google](https://blog.google/products-and-platforms/products/search/connected-apps-holiday-errands/)); reserva de hotel no AI Mode com desenho novo, mercados não indicados ([SE Roundtable](https://www.seroundtable.com/google-hotel-continue-on-google-42568.html), secundária); core update no décimo primeiro dia, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, 15 sem mudanças; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede, por confirmar fora; documentação sem agentes novos; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: nenhuma jogada nova; a verificação de primeira mão dos anúncios do Bing em PT continua com prazo terça 24 Nov (alerta acima). Passagem por motor feita (26 blocos; gemini e google_ai_mode com nota).

## 2026-11-21

### 🔵 Anúncios oficiais
- **Get your year-end tasks done with new Connected Apps**: [blog.google, 20 Nov](https://blog.google/products-and-platforms/products/search/connected-apps-holiday-errands/). "In the U.S., we're rolling out new Connected Apps through Search and the Gemini app": Albertsons, Safeway, Shaw's e Target, "powered by the Universal Commerce Protocol"; Experian passa da app Gemini para o Search e H&R Block entra no Search, ambos para utilizadores dos EUA; Angi e Thumbtack "in the coming weeks". O post não fala do AI Mode nem de outros mercados.
- **Combatting adversarial distillation**: [openai.com, 20 Nov](https://openai.com/index/combatting-adversarial-distillation) (só título e resumo no RSS). Abordagem em camadas contra a extração de capacidades dos modelos: treino, salvaguardas, deteção e sanções. Política de uso da API; sem efeito conhecido em crawling ou citação.
- **Anthropic announces closing of initial public offering**: [anthropic.com, 20 Nov](https://www.anthropic.com/news). Sem modelo nem preço novo.

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: reserva de hotel ("Book with AI")** com desenho novo e botão "Continue on Google" nas fichas de hotel, que leva ao fluxo de reserva no AI Mode com a conta Google; mercados não indicados, sem declaração da Google. [SE Roundtable](https://www.seroundtable.com/google-hotel-continue-on-google-42568.html) (secundária).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov; a janela de duas semanas fecha por volta de 24 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Connected Apps: mais uma superfície do UCP na Google, de novo só EUA. Jogada: nenhuma para clientes PT agora; manter `/.well-known/ucp` fora das auditorias de clientes portugueses até haver mercado europeu anunciado. Só awareness.
- Core update: a janela fecha por volta de terça 24 Nov. Jogada: na quarta 25 Nov comparar as quatro semanas antes e depois no Search Console dos clientes com consultas de marca separadas (filtro `brandedClassification` da Search Analytics API) antes de atribuir qualquer variação.
- Watches: checkout in-chat UE sem gatilho (Connected Apps só EUA); anúncios ChatGPT em PT sem caso novo; anúncios nos AI Overviews do Bing em PT por verificar de primeira mão até 24 Nov; API do Bing AI Performance continua sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-20

🚨 Alerta: anúncios nos AI Overviews do Bing disponíveis em todos os mercados exceto China, incluindo Portugal, pelas campanhas PMax e AI Max existentes ([Microsoft Advertising](https://about.ads.microsoft.com/en/blog/post/november-2026/put-ai-to-work-engaging-customers-in-more-places-whats-new-in-microsoft-advertising-this-november)); jogada e prazo no alerta acima. Radar LLM/IA: a Google lançou a 18 Nov o Gemini 4 Neon (`gemini-4-neon`), modelo do meio entre o Carbon e o Hydrogen, a $3/$15 por milhão de tokens (cache $0,15), API paga e Gemini app para AI Pro e Ultra, corte de conhecimento março 2026 ([blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/), [model card](https://deepmind.google/models/model-cards/gemini-4-neon/)); não é o default do AI Mode nem do AIO; preço novo, sem antes/depois (modelo novo). Na Agent API da Perplexity, o nível `xhigh` passou de Claude Opus 5.5 para GPT-6.2 Sol a 18 Nov ([Perplexity](https://docs.perplexity.ai/changelog)). OpenAI, Anthropic, xAI, Mistral e DeepSeek sem modelos nem preços novos ([Anthropic](https://www.anthropic.com/news)). GEO/AEO: sem novidade primária de mecanismo. SEO/Google: barra lateral recolhível para as pesquisas de IA recentes na página inicial em desktop, global ([SE Roundtable](https://www.seroundtable.com/google-search-rolls-out-ai-mode-sidebar-42580.html), secundária); core update no décimo dia, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, 15 sem mudanças; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede, por confirmar fora; documentação sem agentes novos; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: verificar o anúncio do Bing em PT até terça; o Neon é só awareness. Passagem por motor feita (26 blocos; gemini, google_aio, google_ai_mode, copilot, copilot_bing e perplexity com nota).

## 2026-11-20

### 🔵 Anúncios oficiais
- **Put AI to work: engaging customers in more places (what's new in Microsoft Advertising this November)**: [about.ads.microsoft.com, 19 Nov](https://about.ads.microsoft.com/en/blog/post/november-2026/put-ai-to-work-engaging-customers-in-more-places-whats-new-in-microsoft-advertising-this-november). "Ads in AI Overviews are now available in all markets except China"; correm pelas campanhas existentes, "including Performance Max and AI Max", "no separate campaign set-up required", "building on ads in Copilot". Sem detalhe de exclusão nem de relatório. Absorvido em ai_ads.md. `[verificar de primeira mão]`
- **Introducing Gemini 4 Neon**: [blog.google, 18 Nov](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) (não apanhado na corrida de 19 Nov). `gemini-4-neon`, 1M de contexto, $3/$15 por milhão (cache $0,15), quatro níveis de pensamento com `high` por defeito; API paga, Gemini for business, Antigravity e Gemini app para AI Pro e Ultra. AI Mode e AIO não mencionados. [Model card](https://deepmind.google/models/model-cards/gemini-4-neon/): corte março 2026, "adapted from Gemini 4 Carbon". Absorvido em models.md e model_cutoffs.md.

### ⚙️ Mudanças nas plataformas
- **Google: barra lateral recolhível na página inicial em desktop** para voltar às pesquisas de IA recentes, global (Robby Stein no X). [SE Roundtable](https://www.seroundtable.com/google-search-rolls-out-ai-mode-sidebar-42580.html) (secundária).
- **Google: teste de botão "Show original results"** quando a pesquisa reinterpreta uma consulta com gralhas; não reproduzido. [SE Roundtable](https://www.seroundtable.com/google-search-show-original-results-button-42574.html) (secundária).
- **Perplexity Agent API: `xhigh` passa a GPT-6.2 Sol** sem fallback, em vez de Claude Opus 5.5 (18 Nov). [docs.perplexity.ai/changelog](https://docs.perplexity.ai/changelog).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov; a janela de duas semanas fecha por volta de 24 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Anúncios nos AI Overviews do Bing em PT: deixa de ser verdade que "os anúncios em respostas de IA em Portugal só existem no ChatGPT, por agência". Jogada: verificação de primeira mão até terça 24 Nov (consultas comerciais em pt-PT no Bing) e, confirmada, artigo no site e uma linha nas propostas de AI ads ("quem já tem PMax no Microsoft Advertising já está a aparecer nas respostas de IA do Bing, sem ter decidido isso"). É argumento de venda novo, não serviço novo.
- Tracker: as capturas do `copilot_bing` podem passar a trazer anúncios ao lado da resposta. Jogada: confirmar até sexta 27 Nov que o parser distingue bloco pago de citação orgânica no Bing, como já devia fazer no ChatGPT.
- Gemini 4 Neon: só awareness; não muda o motor que o Tracker mede (`gemini-4-hydrogen`).
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; gatilho Microsoft Advertising na UE disparado (acima); API do Bing AI Performance continua sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-19

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela em OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta. A Anthropic fixou o preço da entrada em bolsa a 18 Nov, sem modelo nem preço de API novo ([Anthropic](https://www.anthropic.com/news)); o GPT-6.2 de 17 Nov continua fora do default do Chat. GEO/AEO: a Perplexity lançou a 17 Nov a Context API e descreveu como transforma uma página do índice em texto: um modelo classifica cada bloco como conteúdo principal ou boilerplate e só guarda o conteúdo, e os excertos são escolhidos por pergunta, sem resumo ([Perplexity](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page)); OpenAI e Le Groupe Figaro anunciaram parceria para levar o Le Figaro ao ChatGPT (título no [RSS da OpenAI](https://openai.com/index/le-groupe-figaro-and-openai-announce-partnership), página com 403). SEO/Google: core update no nono dia, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)); a ferramenta de validação de Data Feed das ações de livros foi desligada ([Google](https://developers.google.com/search/updates)). Robôs: 16 listas lidas, 15 sem mudanças; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede (connection reset, como a 17 Nov), por confirmar fora; documentação sem agentes novos; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: incluir na auditoria de conteúdo o teste "o texto que responde está no corpo da página, fora de menus e rodapés" a partir da próxima auditoria. Passagem por motor feita (26 blocos; chatgpt e perplexity com nota).

## 2026-11-19

### 🔵 Anúncios oficiais
- **Context API extracts full context from any web page**: [perplexity.ai, 17 Nov](https://www.perplexity.ai/hub/blog/context-api-extracts-full-context-from-any-web-page). Até 10 URLs por pedido; devolve Markdown limpo, HTML, links e excertos escolhidos por pergunta, a partir do índice da Perplexity (cópia com menos de dois dias por defeito) ou de leitura ao vivo. "A model scores each block as main content or boilerplate"; os excertos são escolhidos "rather than generating a summary". $1 por mil URLs com sucesso. Não diz que o motor de respostas usa o mesmo extrator. Absorvido em frameworks.md §2 (Perplexity).
- **Le Groupe Figaro and OpenAI partner to bring Le Figaro journalism to ChatGPT**: [openai.com, 18 Nov](https://openai.com/index/le-groupe-figaro-and-openai-announce-partnership) (403 nesta rede; só título no RSS da OpenAI). Mais um editor francês com conteúdo licenciado no ChatGPT; termos não lidos.

### ⚙️ Mudanças nas plataformas
- **Google: ferramenta de validação de Data Feed desligada**: a doc das ações de livros passa a ter "Check your feed for common errors" em vez da ferramenta, que "has been turned down" (18 Nov). [Search Central updates](https://developers.google.com/search/updates).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov; a janela de duas semanas fecha por volta de 24 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 📄 Research académico
- **Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations**: Jiang, Zhang, Xing, Chang, Xiao, [arXiv 2610.15382](https://arxiv.org/abs/2610.15382) (11 Out). Google Search e a Responses API da OpenAI juntas recuperam só cerca de um quarto dos URLs que o ChatGPT cita (GPT-5.2 a 5.5): o ranking do Google não serve de substituto para prever a citação no ChatGPT.

### 💡 Implicações para destaque.ai
- Context API: confirma por fonte primária que a Perplexity descarta boilerplate antes de escolher excertos. Jogada: a partir da próxima auditoria, verificar que a resposta a cada pergunta-chave está no corpo da página em parágrafo autónomo, e não em menus, abas, rodapés ou blocos repetidos; é critério novo de checklist, sem mudança de pitch.
- Paper do ChatGPT: um quarto de sobreposição com o Google reforça medir o ChatGPT diretamente e não por posição no Google. Só awareness; serve de argumento nas propostas contra quem vende "SEO chega".
- Le Figaro: só awareness; sem editor português anunciado com a OpenAI.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático (blogs.bing.com sem posts após 11 Nov).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-18

Radar LLM/IA: a OpenAI lançou a 17 Nov o GPT-6.2 Astra e o GPT-6.2 Sol, no ChatGPT Work e Codex (Plus, Pro, Enterprise, Edu) e na API ([OpenAI RSS](https://openai.com/index/introducing-gpt-6-2-astra-sol)). Preços: Astra $8/$40 por milhão de tokens, antes $10/$50 no GPT-6 Astra (-20%); Sol $2/$10, igual ao 6.1 Sol. Cortes de conhecimento: Astra 18 Mai 2026, Sol 1 Jun 2026 ([Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra), [Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)). Sem anúncio de troca de default no Chat normal; o Tracker continua no `gpt-5.6-sol`. anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)); DeepSeek, Mistral e xAI sem modelos ou preços novos. GEO/AEO: a Google publicou como deixar passar o `Google-Agent` (agentes que navegam e agem a pedido do utilizador) em CDN e firewall, com assinatura Web Bot Auth em experiência ([Google](https://developers.google.com/crawling/docs/crawlers-fetchers/allow-google-agent)). SEO/Google: conversas temporárias no AI Mode, globais ([Google](https://blog.google/products-and-platforms/products/search/temporary-threads-ai-mode/)); teste de sessão iniciada obrigatória após a primeira pesquisa para travar scrapers ([SE Roundtable](https://www.seroundtable.com/google-sign-in-protections-after-first-search-42557.html), secundária); core update ainda em curso ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, sem mudanças de endereço nem formato (ccbot.json volta a responder); documentação: o `Google-Agent` passa a ter um segundo método de verificação, Web Bot Auth com chaves em `agent.bot.goog`, já no §5.3. Linha para o tracker: `lib/crawl/` pode aceitar a assinatura `Signature-Agent: g="https://agent.bot.goog"` como prova do Google-Agent ao lado do IP (como já se faz, ou devia, com o `chatgpt.com`); sem mudança obrigatória em `faixas.ts`. Implicações: incluir "o site deixa passar agentes verificados" na auditoria técnica a partir desta semana. Passagem por motor feita (26 blocos).

## 2026-11-18

### 🔵 Anúncios oficiais
- **Introducing GPT-6.2 Astra and Sol**: [openai.com, 17 Nov](https://openai.com/index/introducing-gpt-6-2-astra-sol) (403 nesta rede; título e resumo lidos no RSS da OpenAI). No ChatGPT Work e Codex para Plus, Pro, Enterprise e Edu, e na API. Páginas de modelo lidas diretamente: [`gpt-6.2-astra`](https://developers.openai.com/api/docs/models/gpt-6.2-astra) a $8/$40 por milhão (cache $0,40), corte 18 May 2026; [`gpt-6.2-sol`](https://developers.openai.com/api/docs/models/gpt-6.2-sol) a $2/$10 (cache $0,10), corte 1 Jun 2026; ambos com 1,05M de contexto e 128K de saída. Sem troca de default no Chat normal anunciada ([the-decoder](https://the-decoder.com/openai-launches-gpt-6-2-astra-and-sol-with-lower-api-prices-and-some-benchmark-gains/), secundária). Absorvido em models.md e model_cutoffs.md.
- **Allow Google-Agent traffic**: [Google Crawling Infrastructure, 17 Nov](https://developers.google.com/crawling/docs/crawlers-fetchers/allow-google-agent). O `Google-Agent` (agentes em infraestrutura Google que navegam e executam ações a pedido) identifica-se no User-Agent, vem dos IPs de `user-triggered-agents.json` e, em experiência, assina com HTTP Message Signatures (`Signature-Agent: g="https://agent.bot.goog"`). Pede que a regra de permissão corra antes de bloqueios por ASN ou de "AI agent block policies", salte CAPTCHAs e cubra pesquisa interna, filtros, carrinho e APIs. Absorvido em como-os-motores-leem.md §5.3.
- **Temporary threads in AI Mode**: [blog.google, 17 Nov](https://blog.google/products-and-platforms/products/search/temporary-threads-ai-mode/). Sessão desligada da conta, sem personalização nem histórico; global, todas as línguas do AI Mode.

### ⚙️ Mudanças nas plataformas
- **Google: sessão iniciada pedida logo após a primeira pesquisa**, para travar scrapers; Rajan Patel diz que não devia acontecer na primeira página, "we may be testing something". [SE Roundtable](https://www.seroundtable.com/google-sign-in-protections-after-first-search-42557.html) (secundária).
- **Google AIO: bloco de citações sem esbatimento**, teste visual. [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-with-unfaded-citations-42563.html) (secundária).
- **ChatGPT for Sales**: plugin de vendas e mais de 30 plugins de parceiros (CRM, pesquisa de prospects). [openai.com](https://openai.com/index/introducing-chatgpt-for-sales) (RSS).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Google-Agent: os agentes da Google, da OpenAI e outros chegam ao site como tráfego automático, e as CDNs com bloqueio de "AI bots" por defeito travam-nos sem ninguém dar por isso. Jogada: a partir desta semana a auditoria técnica testa se o site deixa passar agentes verificados (IP e assinatura) e se a pesquisa interna e os formulários não pedem CAPTCHA; é serviço novo de baixo esforço, para entrar no pitch de auditoria já na próxima proposta.
- Scrapers da SERP: se a Google endurecer o bloqueio, ferramentas que leem AIO e AI Mode por scraping ficam sem dados. Jogada: confirmar até sexta que o Tracker não depende de scraping do Google para a leitura do AIO e, se depender, ter alternativa escrita.
- GPT-6.2: só awareness enquanto não for o default do Chat; o corte de 1 Jun 2026 do Sol é mais recente do que o `gpt-5.6-sol` medido. Rever a linha `chatgpt` dos buyer defaults quando a OpenAI trocar o default.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-17

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela em OpenAI, Anthropic, Google, xAI, Mistral ou DeepSeek; anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)); DeepSeek sem notícia após 13 Nov ([DeepSeek](https://api-docs.deepseek.com/news/news261113)). No AI Mode, o Gemini 4 Carbon passa de AI Ultra para AI Pro e o cabeçalho deixa de mostrar o modelo; o default continua o Hydrogen ([SE Roundtable](https://www.seroundtable.com/google-ai-mode-drops-gemini-label-42540.html), secundária). GEO/AEO: a Perplexity lançou a Monitor API e diz que o Decider filtra resultados por relevância, legitimidade da fonte, informação nova e frescura ([Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexitys-monitor-api)); ChatGPT com testes de formato na pesquisa, não confirmados ([SE Roundtable](https://www.seroundtable.com/chatgpt-search-result-tests-42537.html)). SEO/Google: a Search Analytics API passa a separar consultas de marca (`brandedClassification`) e a dar dados multimodais ([Google](https://developers.google.com/search/blog/2026/11/search-analytics-api-update)); core update ainda em curso, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, 15 sem mudanças; `index.commoncrawl.org/ccbot.json` sem resposta nesta rede (túnel fechado), por confirmar fora; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: puxar a quota de pesquisa de marca pela API para os relatórios (esta semana). Passagem por motor feita (26 blocos).

## 2026-11-17

### 🔵 Anúncios oficiais
- **New filtering and reporting capabilities in the Search Analytics API**: [Search Central, 16 Nov](https://developers.google.com/search/blog/2026/11/search-analytics-api-update). `brandedClassification` como dimensão ou filtro (marca contra não marca, só propriedades elegíveis), `type: webMultimodal` (Lens, Circle to Search, imagens carregadas; também no export para BigQuery) e `filterLists` para vários países ou dispositivos num pedido. Sem dimensão de AIO ou AI Mode. Absorvido em metrics.md (Search Console).
- **Introducing Perplexity's Monitor API**: [perplexity.ai, 16 Nov](https://www.perplexity.ai/hub/blog/introducing-perplexitys-monitor-api). Monitores de tópico (pesquisa Perplexity em web e notícias) ou de página (até 10 URLs, diff de texto), por intervalo ou cron, com webhooks assinados; $1 por mil corridas ou por mil URLs. O Decider avalia cada resultado em relevância, legitimidade da fonte, informação nova e frescura, e só notifica se todos passarem o limiar. Absorvido em frameworks.md §2 (Perplexity).
- **Ask Maps is coming to Europe**: [blog.google, 16 Nov](https://blog.google/products-and-platforms/products/maps/ask-maps-is-coming-to-europe/). Perguntas abertas no Google Maps com Gemini, sobre 300 milhões de lugares e avaliações de mais de 500 milhões de contribuidores, em "30+ countries across Europe"; países não listados, Portugal não confirmado. [verificar de primeira mão]

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: sem nome do modelo no cabeçalho; Gemini 4 Carbon para AI Pro**: Rajan Patel no X ("Intended"), via [SE Roundtable](https://www.seroundtable.com/google-ai-mode-drops-gemini-label-42540.html) (secundária). O default continua o Hydrogen.
- **ChatGPT: testes de formato na pesquisa** (só resultados web; resultados web antes da resposta; resposta com botão "See more"): vistos no X, não reproduzidos, sem declaração da OpenAI. [SE Roundtable](https://www.seroundtable.com/chatgpt-search-result-tests-42537.html) (secundária).
- **ChatGPT: construtor de agentes para empresas** no Business Hub, perfil verificado e botão "Start chat", primeiro EUA. [SE Roundtable](https://www.seroundtable.com/openai-chatgpt-business-agent-42536.html) (secundária).
- **Bing: separador "Web Mode"** só com páginas web, em teste. [SE Roundtable](https://www.seroundtable.com/bing-web-mode-42535.html) (secundária).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov; volatilidade relatada abaixo do habitual ([SE Roundtable](https://www.seroundtable.com/google-november-2026-core-update-ranking-volatility-42543.html)). [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Search Analytics API: a pesquisa de marca é o único rasto mensurável de uma menção sem link numa resposta de IA, e agora sai por API. Jogada: ticket para o Tracker esta semana, puxar a série marca contra não marca por cliente e mostrá-la ao lado da citação; começar a contar a partir de 24 Nov, fora da janela do core update.
- Ask Maps na Europa: para clientes com presença local (escritórios, lojas, clínicas), as avaliações passam a alimentar respostas do Gemini no Maps. Jogada: até sexta, confirmar numa conta portuguesa se o Ask Maps já aparece e, se sim, juntar a verificação da ficha Google Business ao checklist local. Para SaaS B2B puro, só awareness.
- ChatGPT e Bing a testar vistas "só web": se pegarem, voltam a contar posições clássicas dentro dos assistentes. Só awareness, sem mudança de pitch.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-16

Radar LLM/IA: o model card do Gemini 4 Hydrogen dá corte de conhecimento em março de 2026 ([DeepMind](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)); o `gemini-3.5-flash` que o Tracker mede tem janeiro de 2025 herdado. A DeepSeek pôs na API, a 13 Nov, pesquisa web com citações (`deepseek_web_search`) e leitura de URL, a $0,75 por mil usos além dos tokens ([DeepSeek](https://api-docs.deepseek.com/news/news261113)). Mistral Large 4 já sem etiqueta de preview ([Mistral](https://docs.mistral.ai/getting-started/models/models_overview/)). Sem mudanças de preço; anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)). GEO/AEO: a OpenAI lançou a 13 Nov o ChatGPT Wallet: agentes compram em sites de terceiros com aprovação por compra; só EUA, Pro ([OpenAI](https://openai.com/index/introducing-chatgpt-wallet), [TechCrunch](https://techcrunch.com/2026/11/13/chatgpts-new-wallet-lets-ai-agents-shop-and-check-out-for-you/)). SEO/Google: core update em curso, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, sem mudanças. Cortes (segunda): 6 linhas relidas, Hydrogen preenchido, restantes iguais. Implicações: decisão sobre o `gemini-4-hydrogen` no Tracker vence hoje; o corte de março de 2026 reforça a troca. Passagem por motor feita (26 blocos).

## 2026-11-16

### 🔵 Anúncios oficiais
- **Introducing ChatGPT Wallet** [watch comércio agêntico]: [openai.com, 13 Nov](https://openai.com/index/introducing-chatgpt-wallet) (403 nesta rede; título e resumo lidos no RSS da OpenAI; detalhe via [TechCrunch](https://techcrunch.com/2026/11/13/chatgpts-new-wallet-lets-ai-agents-shop-and-check-out-for-you/)). Agentes do ChatGPT completam compras em sites de terceiros com cartão tokenizado e aprovação biométrica por compra; o comerciante recebe morada e contacto do agente. Lançamento limitado: Pro, maiores de 18, EUA, cartões Visa/Mastercard/Amex emitidos nos EUA; por agora só nas conversas dots. A OpenAI publicou um "Commerce Partner Playbook" para sites que queiram aceitar agentes. Não é o Instant Checkout via ACP: não exige feed nem integração. Sem UE.
- **DeepSeek API: capacidades da app**: [api-docs.deepseek.com, 13 Nov](https://api-docs.deepseek.com/news/news261113). Pesquisa web com citações (`deepseek_web_search`, modo sem pensamento), pesquisa durante o raciocínio, leitura de URL (`deepseek_read_url`) e APIs avulsas de Search/Fetch no `deepseek-flash`; $0,75 por mil usos ([preços](https://api-docs.deepseek.com/quick_start/pricing)). Fornecedor de pesquisa não documentado. Absorvido em models.md (DeepSeek).
- **Gemini 4 Hydrogen model card**: [deepmind.google](https://deepmind.google/models/model-cards/gemini-4-hydrogen/). "The knowledge cutoff for Gemini 4 Hydrogen is March 2026"; adaptado do Gemini 4 Carbon. Absorvido em model_cutoffs.md e models.md.

### ⚙️ Mudanças nas plataformas
- **Mistral Large 4 (v26.10)**: listado sem etiqueta de preview; Large 3 descontinuado, retirada a 30 Abr 2027. [docs.mistral.ai](https://docs.mistral.ai/getting-started/models/models_overview/).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Tracker e Hydrogen: com corte em março de 2026 contra janeiro de 2025 do `gemini-3.5-flash`, a metade `knowledge` do Gemini passa a ver 14 meses a mais de provas das marcas. Jogada: decidir hoje a troca na linha `gemini` de `## Tracker buyer defaults` e começar a série nova na semana a seguir ao fim do core update (~24 Nov).
- DeepSeek: pela primeira vez dá para medir a metade `augmented` do DeepSeek por API. Jogada: ticket para o Tracker esta semana, ligar `deepseek_web_search` numa amostra de perguntas e comparar com a leitura `knowledge` antes de mudar o relatório; custo por mil perguntas é marginal.
- ChatGPT Wallet: só awareness em Portugal. Muda o desenho do watch: a compra por agente chega pelo site do comerciante, não pelo feed, por isso a prontidão de comércio passa a incluir "o checkout aguenta um agente". Jogada: ler o Commerce Partner Playbook quando estiver acessível e acrescentar o critério ao módulo de prontidão antes da chegada à UE.
- Watches: checkout in-chat UE sem gatilho (Wallet só EUA); anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-15

Radar LLM/IA: sem modelos novos de OpenAI, Anthropic, Google, xAI, Mistral, DeepSeek ou Meta, nem mudanças de preço; anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)); openai.com com 403. A Perplexity lançou a 12 Nov o Decider v1.3 e Decider Flash v1.3 (classificadores abertos, Apache, 27B e 4B) e descreveu que cada pergunta passa por um classificador multi-cabeça em que uma cabeça decide se há pesquisa web, e que o Decider julga a qualidade das páginas no crawl ([Perplexity](https://www.perplexity.ai/hub/blog/perplexity-decider)). GEO/AEO: nada mais com dados. SEO/Google: core update em curso, sem atualização desde 10 Nov; a janela de duas semanas acaba por volta de 24 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Robôs: 16 listas lidas, sem mudanças (página da OpenAI com os mesmos quatro agentes). Implicações: a decisão sobre o `gemini-4-hydrogen` no Tracker (alerta de 13 Nov) vence amanhã, segunda 16 Nov. Passagem por motor feita (26 blocos).

## 2026-11-15

### 🔵 Anúncios oficiais
- **Perplexity Decider (v1.3 e Flash v1.3)**: [perplexity.ai, 12 Nov](https://www.perplexity.ai/hub/blog/perplexity-decider). Modelos de decisão (classificadores que devolvem probabilidades), 27B e 4B destilado, em Hugging Face (Apache), OpenRouter e Decisions API; nDCG@10 médio de 83,99 em 72 tarefas de recuperação. O post descreve o pipeline da casa: "we use a multi-head classification system to process each user query", com uma cabeça a decidir se a pergunta dispara pesquisa web, e diz que o Decider já é usado para "judge the quality of pages as we crawl them". Não afirma que o Decider seja o classificador de produção. Absorvido em frameworks.md §2 (Perplexity).

### ⚙️ Mudanças nas plataformas
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Perplexity: confirma por fonte primária que há dois filtros antes da resposta (a pergunta tem de disparar pesquisa; a página tem de passar a avaliação de qualidade no crawl). Para clientes SaaS B2B, reforça perguntas de intenção comercial clara no Tracker e páginas densas em factos. Só awareness, sem mudança de pitch.
- Decisão do Tracker sobre o `gemini-4-hydrogen`: prazo amanhã, segunda 16 Nov, como no alerta de 13 Nov.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-14

Radar LLM/IA: sem modelos novos nem mudanças de preço; anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)). A decisão sobre o `gemini-4-hydrogen` no Tracker (alerta de 13 Nov) continua pendente, prazo segunda 16 Nov. GEO/AEO: a Internet Licensing Collective (ex-RSL Collective, mais de 3.000 editores) lançou-se a 12 Nov com o Yahoo Scout como primeiro licenciado pago por conteúdo usado em respostas de IA; termos e mercados não divulgados ([ILC](https://internetcollective.org/press/ilc-launch-2026)). SEO/Google: core update ainda em curso, sem atualização desde 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)); teste a retirar o separador AI Mode e a caixa "Ask anything" do AIO, e imagens geradas por IA de volta ao AIO para alguns ([SE Roundtable](https://www.seroundtable.com/google-dropping-ai-mode-again-42534.html), [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-ai-generated-images-back-42532.html); secundárias, testes). Robôs: 16 listas lidas, sem mudanças; `index.commoncrawl.org/ccbot.json` volta a responder (200, JSON, 5 prefixos) depois de quatro dias sem resposta; a página dos robôs da OpenAI passou de `platform.openai.com/docs/bots` para `developers.openai.com/api/docs/bots` (301), mesmos quatro agentes e mesmas listas; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: nenhuma jogada nova; manter a janela do core update e a decisão do Hydrogen. Passagem por motor feita (26 blocos).

## 2026-11-14

### 🔵 Anúncios oficiais
- **Internet Licensing Collective launches with Yahoo Scout as first licensee**: [internetcollective.org, 12 Nov](https://internetcollective.org/press/ilc-launch-2026). Coletivo sem fins lucrativos (ex-RSL Collective, mais de 3.000 marcas e editores) que vende uma licença única a empresas de IA; o Yahoo Scout paga pelo uso de conteúdo nas respostas. Distribuição pelas "Allocation Rules", em função de uso, valor do produto e frequência com que o conteúdo é usado, não do tamanho do catálogo; custos até 10%. Termos financeiros e mercados não divulgados.

### ⚙️ Mudanças nas plataformas
- **Google: teste sem separador AI Mode e sem "Ask anything" no AIO**: visto por Glenn Gabe; a SE Roundtable reproduziu a falta da caixa no AIO mas não a do separador; sem declaração da Google. [SE Roundtable](https://www.seroundtable.com/google-dropping-ai-mode-again-42534.html).
- **Google AIO: imagens geradas por IA de volta para alguns utilizadores**, depois da pausa de Agosto. [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-ai-generated-images-back-42532.html).
- **OpenAI: página dos robôs mudou de endereço** para [developers.openai.com/api/docs/bots](https://developers.openai.com/api/docs/bots) (301 do antigo); OAI-SearchBot, OAI-AdsBot, GPTBot e ChatGPT-User sem mudança de papel. Link atualizado em frameworks.md.
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- ILC: o primeiro coletivo de licenciamento para IA com comprador pago. Para SaaS B2B em Portugal não muda a visibilidade (o Yahoo Scout não é motor nosso), mas é o modelo que os editores portugueses vão citar quando se discutir bloquear robôs de IA. Só awareness; rever quando houver licenciado entre os dez motores.
- Testes de interface no Google (separador AI Mode, caixa de seguimento) não mudam o que se faz; se o separador desaparecer de vez, o acesso ao AI Mode passa a depender da caixa principal, o que reforça a medição por pergunta e não por superfície. Sem jogada nova.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 🚨 ALERTA FUNDADOR · 2026-11-13

- **O que aconteceu:** a 12 Nov a Google tornou o Gemini 4 Hydrogen o modelo por defeito do AI Mode, global e "across all supported AI Mode languages" (português incluído), e passou a usá-lo nas perguntas mais difíceis do AI Overviews; o fan-out de consultas foi melhorado para "a broader range of helpful links than before" ([blog.google](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/); Robby Stein no X, via [SE Roundtable](https://www.seroundtable.com/google-search-gemini-4-hydrogen-42526.html)).
- **Porque nos importa:** é a maior troca de modelo no Google desde Maio, e cai a meio do core update. O conjunto de fontes que o AI Mode cita vai mexer em Portugal nas próximas semanas, e o Tracker continua a medir o `gemini-3.5-flash`, que já não é o que o comprador vê no AI Mode.
- **Jogada:** (1) decidir se o Tracker passa a medir o `gemini-4-hydrogen` (linha `gemini` de `## Tracker buyer defaults`, deixada igual de propósito); antes, conferir o `max_output_tokens` no código do Tracker e do Deck Builder, porque o Hydrogen conta o pensamento na saída e um teto baixo devolve respostas cortadas. O Deck Builder já foi mudado (`gemini` `production` = `gemini-4-hydrogen`). (2) Nota aos clientes: o AI Mode mudou de modelo; qualquer variação de citações no Google entre 10 e 24 Nov tem duas causas sobrepostas.
- **Prazo:** decisão do Tracker até segunda, 16 Nov, para a série nova começar numa semana limpa a seguir ao fim do core update (~24 Nov); conferir o teto de saída do Deck Builder antes da próxima auditoria paga.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-13

🚨 Alerta: Gemini 4 Hydrogen é o default do AI Mode desde 12 Nov, em todas as línguas, e corre nas perguntas mais difíceis do AIO ([Google](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/)); ver bloco acima. Radar LLM/IA: `gemini-4-hydrogen` na API para todos os tiers a $1.50/$7.50 por milhão de tokens, plano em 1M de contexto, cache $0.075, pensamento `high` por defeito; corte não publicado ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/), [AI Studio](https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen)). Sem mudanças de preço noutros fornecedores; anthropic.com/news sem posts após 10 Nov ([Anthropic](https://www.anthropic.com/news)); openai.com com 403. GEO/AEO: ChatGPT Ads troca Max Bid/Max CPC por Target CPA/CPC (saem a 1 Jan 2027) e abre segmentação regional dentro de um país ([SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-updates-42524.html), secundária). SEO/Google: core update em curso, sem nova atualização ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)); o relatório de IA generativa do Search Console perdeu impressões de 9 a 11 Nov por erro de registo ([SE Roundtable](https://www.seroundtable.com/google-generative-ai-performance-report-data-bug-42527.html)); doc novo sobre identificar tráfego do Google pelo Referer ([Google](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic)). Robôs: 16 listas lidas, sem mudanças de endereço nem formato (as da Google respondem em `/static/crawling/ipranges/`, os caminhos antigos redirecionam com 301 e `common-crawlers.json` dá 404 no antigo, já no §5.3); `index.commoncrawl.org/ccbot.json` sem resposta pelo quarto dia (connection reset), por confirmar fora desta rede; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: decisão sobre o modelo do Tracker até 16 Nov; conferir teto de saída do Deck Builder; os números do Search Console de 9 a 11 Nov não entram em relatórios a clientes. Passagem por motor feita (26 blocos).

## 2026-11-13

### 🔵 Anúncios oficiais
- **Google Search gets a major upgrade with Gemini 4 Hydrogen**: [blog.google, Robby Stein, 12 Nov](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/). "Hydrogen is now available globally in Google Search for all users", em todas as línguas do AI Mode; o fan-out passa a fazer consultas simultâneas "across all the relevant subtopics" e a ligar a mais links. Stein no X: "new default model in AI Mode & being used for your hardest questions in AI Overviews" ([SE Roundtable](https://www.seroundtable.com/google-search-gemini-4-hydrogen-42526.html)). Absorvido em models.md, engine_playbooks.md (`google_ai_mode` passo 5), frameworks.md §5 e methodology-changelog.md.
- **Introducing Gemini 4 Hydrogen**: [blog.google, 12 Nov](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/). `gemini-4-hydrogen` em todos os tiers do AI Studio e da API, Gemini app para todos; $1.50/$7.50 por milhão de tokens, plano em 1M; ignora `temperature`, pensamento por defeito `high` e conta na saída ([notas de migração](https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen)). Corte não publicado. Deck Builder `gemini` `production` atualizado; Tracker por decidir.
- **Identify Google Search traffic in your web analytics or server logs**: [Search Central](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic). O Referer traz só esquema e domínio (`https://www.google.com/`, ou `android-app://com.google.android.googlequicksearchbox/...` na app Android); Discover usa o valor da superfície onde foi visto; não separa AI Mode nem AIO.

### ⚙️ Mudanças nas plataformas
- **Search Console: erro de registo no relatório de IA generativa**: impressões abaixo do real de 9 a 11 Nov, "This issue affects data logging only" (página de anomalias da Google). [SE Roundtable](https://www.seroundtable.com/google-generative-ai-performance-report-data-bug-42527.html).
- **ChatGPT Ads: Target CPA e Target CPC**: substituem Max Bid/Max CPC (retirados a 1 Jan 2027); "intelligent bidding" é o novo nome do Autobid; segmentação por região dentro de um país nas campanhas de feed. Mercados não indicados. [SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-updates-42524.html) (secundária; [help OpenAI](https://help.openai.com/en/articles/20001634-bidding-strategies-and-how-pricing-works-in-chatgpt-ads)).
- **Google November 2026 core update**: em curso, sem atualização desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- Hydrogen no AI Mode em português: o fan-out mais largo favorece quem cobre subtemas concretos (preço, integração, comparação, implementação em PT) e não só a página da categoria. Jogada: na próxima semana, cada plano de conteúdo de cliente ganha um mapa de subtemas por pergunta-chave; é mudança de entrega, não de pitch. Prazo: aplicar nos planos que saem a partir de 16 Nov.
- Medição: o Tracker mede um modelo que já não é o do AI Mode. Jogada: decisão do founder até 16 Nov (ver alerta) e, se mudar, marcar a data na série para não ler a troca como efeito de trabalho nosso.
- Search Console: excluir 9 a 11 Nov de qualquer leitura do relatório de IA generativa enviada a clientes. Só processo.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT em PT sem caso novo (as mudanças de lances não abrem mercado); API do Bing AI Performance continua sem acesso programático.

## 🚨 ALERTA FUNDADOR · 2026-11-11

- **O que aconteceu:** a Google lançou o November 2026 core update a 10 Nov às 10:06 PT, global e em todas as línguas, com rollout até 2 semanas ([Search Status Dashboard](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). É o primeiro core update desde Maio.
- **Porque nos importa:** os clientes vão ver posições e tráfego orgânico a mexer até ~24 Nov, e qualquer leitura de efeito de ações nossas nessas duas semanas fica contaminada (o AIO e o AI Mode também se alimentam do ranking).
- **Jogada:** hoje, nota curta aos clientes ativos a dizer que há core update em curso e que não se mexe em nada por causa dele antes de terminar; no Tracker, marcar 10 a 24 Nov como janela de core update nas leituras de antes/depois.
- **Prazo:** nota aos clientes até amanhã, 12 Nov; leitura de impacto só depois do fim do rollout no dashboard.
- **Segundo item, com data:** a Bing separou as preferências de treino e de grounding (30 Out; [blogs.bing.com](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/)). `NoArchive`/`NoCache` deixam de valer para IA a 1 Mar 2027 e a preferência temporária no Bing Webmaster Tools abre a 15 Dez 2026. Jogada: acrescentar a verificação à auditoria (passo de robots do `SKILL.md` §7, por fazer à mão: está fora dos caminhos da routine) até 15 Dez.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-12

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela; anthropic.com/news continua com o roadshow do IPO (10 Nov) no topo ([Anthropic](https://www.anthropic.com/news)); openai.com/news com 403. SEO/Google: o core update de Novembro segue em curso, sem atualização no dashboard desde o início a 10 Nov ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)). Search Central publicou a 11 Nov um guia sobre mudar para CDN: permitir robôs verificados na CDN e na firewall, pré-aquecer a cache, `429`/`503` só por horas ([Google](https://developers.google.com/search/blog/2026/11/crawling-cdn)). Mueller: muitas páginas "Crawled/Discovered, currently not indexed" são sinal de que os sistemas de qualidade "are unconvinced about your site" ([Search Engine Roundtable](https://www.seroundtable.com/google-crawled-discovered-currently-not-indexed-42507.html), secundária). Google testa ícones das fontes no fundo do AIO ([Search Engine Roundtable](https://www.seroundtable.com/google-ai-overview-source-icons-bottom-42519.html), secundária). GEO/AEO: a Bing deixa desligar as respostas de IA, com extensão em preview e operador `-ai` ([Bing](https://blogs.bing.com/search/2026/11/your-choice-turn-ai-answers-on-or-off-in-bing/)). Robôs: 15 listas lidas, sem mudanças de endereço nem formato; `index.commoncrawl.org/ccbot.json` sem resposta pelo terceiro dia (empty reply), por confirmar fora desta rede; o tracker não muda `faixas.ts`/`bots.ts`. Implicações: nota aos clientes sobre o core update hoje, se ainda não saiu; acrescentar "a firewall/CDN deixa passar robôs verificados?" à auditoria técnica a partir de hoje. Passagem por motor feita (26 blocos).

## 2026-11-12

### 🔵 Anúncios oficiais
- **Your choice: Turn AI answers on or off in Bing**: [Bing, 11 Nov](https://blogs.bing.com/search/2026/11/your-choice-turn-ai-answers-on-or-off-in-bing/). Extensão "Microsoft Bing AI Search Choice" (preview, Chrome e Edge; também define o Bing como motor por defeito) com interruptor para todas as pesquisas, e operador `-ai` em qualquer consulta para resultados sem respostas de IA. Mercados e estado por defeito não indicados.
- **Moving to a CDN without overwhelming your origin (or blocking Googlebot)**: [Search Central, 11 Nov](https://developers.google.com/search/blog/2026/11/crawling-cdn). Illyes e Prommawin: a cache fria manda à origem o primeiro pedido de cada URL; permitir robôs verificados na CDN e na firewall em vez de desafiar todo o tráfego automático; pré-aquecer URLs muito rastreados; `429`/`503` só por algumas horas e no máximo 1 a 2 dias. Absorvido em como-os-motores-leem.md §5.3.

### ⚙️ Mudanças nas plataformas
- **Google AI Overviews: ícones das fontes no fundo (teste)**: lista completa de citações só ao passar o rato; visto por Brodie Clark, sem declaração da Google. [Search Engine Roundtable](https://www.seroundtable.com/google-ai-overview-source-icons-bottom-42519.html) (secundária).
- **Google Search: "Crawled/Discovered, currently not indexed" como sinal de qualidade**: Mueller no Bluesky, "Usually this is a sign that Google's quality systems are unconvinced about your site"; encolher o site não sobe a qualidade. [Search Engine Roundtable](https://www.seroundtable.com/google-crawled-discovered-currently-not-indexed-42507.html) (secundária).
- **Google November 2026 core update**: em curso, sem atualização no dashboard desde 10 Nov. [Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc).

### 💡 Implicações para destaque.ai
- CDN e firewall: é a mesma lição que vale para GPTBot, OAI-SearchBot e ClaudeBot, e muitos sites B2B em Portugal estão atrás de Cloudflare com proteção de robôs ligada. Jogada: a partir de hoje, a auditoria técnica pergunta se a CDN deixa passar robôs verificados (Google e IA) e confirma nos registos; mudança de processo, não de pitch.
- Bing `-ai`: só awareness. Uma fatia de utilizadores do Bing passa a ver resultados sem resposta de IA, o que reforça manter o SEO clássico no Bing a par da presença no Copilot. Nenhuma ação esta semana.
- Core update: a jogada de ontem mantém-se (nota aos clientes até hoje, sem conclusões sobre ações até o rollout terminar, ~24 Nov).
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-11

🚨 Alerta: November 2026 core update em curso desde 10 Nov, até 2 semanas ([Google](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc)); ver bloco de alerta acima. Radar LLM/IA: Gemini 4 Carbon passa a acesso pago a 10 Nov (`gemini-4-carbon`, $2/$10 por milhão de tokens até 30 Nov, depois $4/$20) e entra no Gemini app e no AI Mode só para AI Ultra, opt-in ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)); anthropic.com/news só com o roadshow do IPO (10 Nov). GEO/AEO: a OpenAI abriu o ChatGPT Business Hub (beta, só EUA): fichas de empresa reclamáveis com menções, cliques e tópicos de descoberta, primeira telemetria first-party da OpenAI ([Search Engine Roundtable](https://www.seroundtable.com/chatgpt-business-hub-42505.html), secundária; post da OpenAI com 403). A Bing separou treino e grounding a 30 Out, que a routine não tinha apanhado ([Bing](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/)). Anúncios multiturn vistos ao vivo no AI Mode e anúncios no topo do Bing AI Mode ([Search Engine Roundtable](https://www.seroundtable.com/google-ai-mode-multiturn-ads-42478.html), secundária). Robôs: 14 listas lidas, sem mudanças de endereço nem formato; `index.commoncrawl.org/ccbot.json` sem resposta pelo segundo dia (connection reset), por confirmar fora desta rede; nenhum agente novo, o tracker não muda `faixas.ts`/`bots.ts`. Implicações: nota aos clientes sobre o core update até 12 Nov; Business Hub só awareness até abrir na UE; passo novo na auditoria da Bing até 15 Dez. Passagem por motor feita (26 blocos).

## 2026-11-11

### 🔵 Anúncios oficiais
- **Released the November 2026 core update**: [Google Search Status Dashboard](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc). Início a 10 Nov, 10:06 PT; "applies globally and to all languages"; rollout "may take up to 2 weeks". Primeiro core update desde o de Maio (21 Mai a 2 Jun).
- **Gemini 4 Carbon now available**: [blog.google, 10 Nov](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/). Sai do acesso restrito (anunciado a 28 Out) para a API paga (`gemini-4-carbon`), Gemini for business e Antigravity; no Gemini app e no AI Mode só para AI Ultra. Corte de conhecimento não publicado.
- **Your content, your choice: clearer preferences for training and grounding**: [Bing, 30 Out](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/) (não apanhado na altura). `__usage_ai-training` no robots.txt; `ai-training:disallow` e `ai-grounding:disallow`/`disallowextended` em meta `Bingbot` ou `X-Robots-Tag`. Honrado a partir de 1 Fev 2027; `NoArchive`/`NoCache` deixam de valer para IA a 1 Mar 2027.

### ⚙️ Mudanças nas plataformas
- **Gemini API: preço do Gemini 4 Carbon**: $2 de entrada e $10 de saída por milhão de tokens até 30 Nov 2026 (igual ao Argon), $4/$20 depois; cache input -95%. [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/).
- **ChatGPT: Business Hub (Businesses in ChatGPT)**: beta só EUA, para e-commerce e serviços online; reclamação da ficha por SMS, chamada ou DNS; métricas de menções, cliques no site, vistas de perfil e tópicos de descoberta, mais Business Agents. A OpenAI avisa que um clique não confirma visita. [Search Engine Roundtable](https://www.seroundtable.com/chatgpt-business-hub-42505.html) (secundária; [openai.com](https://openai.com/index/introducing-businesses-chatgpt/) com 403). [verificar de primeira mão]
- **Google AI Mode: anúncios multiturn ao vivo**: anúncios "Sponsored" em respostas a perguntas de seguimento, mercados não indicados. [Search Engine Roundtable](https://www.seroundtable.com/google-ai-mode-multiturn-ads-42478.html) (secundária).
- **Bing AI Mode: anúncios no topo**: anúncios de pesquisa e de shopping acima da resposta do Bing AI Mode (ex-Copilot Search). [Search Engine Roundtable](https://www.seroundtable.com/bing-ads-top-ai-mode-results-42479.html) (secundária).

### 💡 Implicações para destaque.ai
- Core update: mudança de pitch nenhuma, mas é altura de mostrar método. Jogada: nota aos clientes até 12 Nov, congelar conclusões sobre ações até o dashboard dar o rollout por terminado, e marcar a janela no Tracker.
- Business Hub: é a primeira telemetria first-party de presença no ChatGPT e mede o que hoje o Tracker estima. Só awareness enquanto for EUA; jogada: verificar de primeira mão se o fluxo aceita uma empresa portuguesa e citar a mensagem de bloqueio, esta semana.
- Bing: novo item de auditoria. Jogada: incluir a verificação de `NoArchive`/`NoCache` e `ai-grounding` nas auditorias a partir de agora; atualizar o passo de robots do `SKILL.md` §7 até 15 Dez.
- Watches: checkout in-chat UE sem gatilho; anúncios ChatGPT PT sem caso novo; API do Bing AI Performance continua sem acesso programático.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-10

Radar LLM/IA: a Anthropic lançou a 9 Nov o Claude Fable 5.2 (geral) e o Mythos 5.2 (só organizações verificadas), a 8/40 dólares por milhão de tokens contra 10/50 do Fable 5.1 (-20%), com corte de conhecimento Jun 2026 ([Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2), [docs](https://platform.claude.com/docs/en/models/fable-5-2/overview)). Sem mudança de modelo por defeito nem de mecânica de pesquisa; a Anthropic continua a recomendar o Opus 5.5. SEO/Google: Search Central só com o aviso do Search Central Live em Zurique ([Google](https://developers.google.com/search/blog)). Robôs: 14 listas lidas, sem mudanças de formato; a lista `common-crawlers.json` da Google responde no caminho `/static/crawling/ipranges/` (o antigo `/static/search/apis/ipranges/` dá 404, já refletido no §5.3 desde Nov); `index.commoncrawl.org/ccbot.json` sem resposta (connection reset), por confirmar. Jogada: hoje, percorrer o Ads Manager do ChatGPT com conta real (lances max bid/max CPC em vigor desde 9 Nov) e registar a mensagem exata para Portugal [verificar de primeira mão]; para o Tracker, nada muda (não chama o Fable). Passagem por motor feita (26 blocos).

## 2026-11-10

### 🔵 Anúncios oficiais
- **Introducing Claude Fable 5.2 and Claude Mythos 5.2**: [Anthropic, 9 Nov](https://www.anthropic.com/claude-fable-and-mythos-5-2). Fable 5.2 (`claude-fable-5-2`, 1M de contexto, 128K de saída) está disponível em todas as plataformas; o Mythos 5.2 é o mesmo modelo sem certas salvaguardas de cibersegurança e biologia, limitado ao Cyber Verification Program e ao Life Sciences Verification Program. Anthropic reporta FrontierSWE v2 69,9% contra 62,3% do Opus 5.5 (números da própria Anthropic).

### ⚙️ Mudanças nas plataformas
- **Anthropic API: preço do Fable 5.2**: [platform.claude.com](https://platform.claude.com/docs/en/models/fable-5-2/overview). 8 dólares de entrada e 40 de saída por milhão de tokens, contra 10/50 do Fable 5.1 (antes/depois, -20%); cache read 0,20; fast mode 16/80. Corte de conhecimento Jun 2026; retirada não antes de 9 Nov 2027; exige retenção de dados de 30 dias.

### 💡 Implicações para destaque.ai
- Só awareness: o Fable não é modelo por defeito de nenhum produto de pesquisa e o Tracker não o chama, por isso nem os preços nem os cortes do Tracker mudam. Jogada: nenhuma ação esta semana; reavaliar só se a Anthropic o tornar default no claude.ai.
- Segue a jogada de ontem: hoje, Ads Manager do ChatGPT com conta real, ecrã de lances e mensagem de bloqueio para PT, com data [verificar de primeira mão].
- Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-09

Sem novidades significativas hoje; corrida completa. anthropic.com/news continua sem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o Search Central só tem o aviso do Search Central Live em Zurique ([Google](https://developers.google.com/search/blog)). Cortes reconfirmados sem alteração (segunda). Jogada: hoje, percorrer o Ads Manager do ChatGPT com conta real, ver o ecrã de lances (novas opções max bid/max CPC em vigor a 9 Nov) e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-09

Sem novidades significativas hoje. Segunda: passagem de cortes feita (gpt-5.6-luna: Feb 16, 2026; claude-sonnet-5: Jan 2026, lidos diretamente; grok-4.3 continua sem corte publicado, a xAI só publica o do grok-4.7). Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance). Pesquisas por modelos e AI Mode só devolveram agregadores sem fonte primária.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-08

Sem novidades significativas hoje; corrida completa. anthropic.com/news continua sem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o Search Central só acrescenta o aviso do Search Central Live em Zurique ([Google](https://developers.google.com/search/blog)). Jogada: segunda de manhã, percorrer o Ads Manager do ChatGPT com conta real, ver o ecrã de lances e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-08

Sem novidades significativas hoje. Domingo: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-07

Sem novidades significativas hoje; corrida completa. anthropic.com/news continua sem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); a pesquisa por novidades de Nov em AI Mode, anúncios do ChatGPT e GEO só devolveu cobertura anterior. Jogada: segunda de manhã, percorrer o Ads Manager do ChatGPT com conta real, ver o ecrã de lances e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-07

Sem novidades significativas hoje. Sábado: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-06

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela; anthropic.com/news sem posts após 28 Out ([Anthropic](https://www.anthropic.com/news)). AI ads: a OpenAI avisou anunciantes do ChatGPT Ads de mudanças nas opções de lance (max bid ou max CPC) a partir de segunda, 9 Nov ([Search Engine Roundtable](https://www.seroundtable.com/), 5 Nov; secundária, mercados não especificados). SEO/Google: AI Mode ganha botões de reserva para serviços domésticos via parceiros (EUA, secundária) e a Google lembra que as ações manuais de reputação de site deixaram de afetar o EEE desde 30 Ago ([Search Engine Roundtable](https://seroundtable.com/google-site-reputation-policy-eea-41968.html)). Jogada: segunda de manhã, percorrer o Ads Manager do ChatGPT com conta real e registar a mensagem exata para Portugal [verificar de primeira mão]; já nessa sessão ver o ecrã de lances. Passagem por motor feita (26 blocos). Sexta: drafts gerados.

## 2026-11-06

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: novas opções de lance (max bid ou max CPC)**: [Search Engine Roundtable, 5 Nov](https://www.seroundtable.com/) (secundária; email da OpenAI a anunciantes, em vigor a 9 Nov). Mercados não especificados; sem confirmação para Portugal. [verificar de primeira mão]
- **Google AI Mode: botões de reserva em serviços domésticos** (Angi, Thumbtack, Housecall, GetJobber): Search Engine Roundtable, 5 Nov (secundária; EUA, sem sinal para PT).

### 💡 Implicações para destaque.ai
- Só awareness no que toca a lances: a mudança só importa para clientes PT quando o Ads Manager abrir em Portugal. Jogada: segunda 9 Nov, conta real, fluxo até ao fim, citar a mensagem de bloqueio com data.
- Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-05

Sem novidades significativas hoje; corrida completa. anthropic.com/news continua sem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o Search Central não mostra posts novos de Nov ([Google](https://developers.google.com/search/blog)); preços e modelos da OpenAI sem mudança confirmada (tabela GPT-6 Sol/Luna já registada a 29 Set). Jogada: hoje, percorrer o Ads Manager do ChatGPT com conta real e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-05

Sem novidades significativas hoje. Quinta: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-04

Sem novidades significativas hoje; corrida completa. anthropic.com/news não tem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o Search Central não mostra posts novos além dos de Out ([Google](https://developers.google.com/search/blog)); a pesquisa sobre anúncios do ChatGPT em Portugal só devolveu cobertura de Ago e Set, nada de Nov. Jogada: hoje, percorrer o Ads Manager do ChatGPT com conta real e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-04

Sem novidades significativas hoje. Quarta: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-03

Sem novidades significativas hoje; corrida completa. anthropic.com/news não tem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o Search Central só mostra os posts de Out já conhecidos, incluindo o do controlo partilhado de treino de IA ([Google](https://developers.google.com/search/blog)). Jogada: hoje, percorrer o Ads Manager do ChatGPT com conta real e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos).

## 2026-11-03

Sem novidades significativas hoje. Terça: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-02

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela; anthropic.com/news sem posts de modelos após 28 Out ([Anthropic](https://www.anthropic.com/news)). SEO/Google: a Google, Bing, OpenAI e Anthropic anunciaram a 30 Out a intenção de suportar um sinal partilhado de preferência de treino de IA no robots.txt, a Google para início de 2027 ([Search Engine Roundtable](https://seroundtable.com/google-ai-training-control-42430.html)). Implicação: sem ação técnica agora; na próxima revisão de robots.txt de clientes, anotar a política de treino por fornecedor e rever quando os tokens forem suportados (prazo: T1 2027). Anúncios ChatGPT em PT: continua por verificar de primeira mão; jogada: hoje, percorrer o Ads Manager com conta real e registar a mensagem exata [verificar de primeira mão]. Passagem por motor feita (26 blocos). Passagem de cortes feita (gpt-5.6-luna, sonnet-5, grok-4.3 reconfirmados sem alteração).

## 2026-11-02

### ⚙️ Mudanças nas plataformas
- **Sinal partilhado de preferência de treino de IA (IETF AIPREF)**: [Search Engine Roundtable, 30 Out](https://seroundtable.com/google-ai-training-control-42430.html) (secundária; cita a documentação de crawlers da Google, post original do Search Central não lido). Google pretende declarar a preferência de treino uma só vez no robots.txt (`user-agent: __usage_ai-training`), para início de 2027; Bing, OpenAI ([resumo](https://rohitai.com/blog/openai-shared-website-ai-training-preferences), "nos próximos meses") e Anthropic anunciaram intenção semelhante. Rascunho individual do IETF, não norma; só treino, sem efeito no acesso de pesquisa nem no AI Overviews. Absorvido em frameworks.md §2.

### 💡 Implicações para destaque.ai
- Só awareness: sem mudança de pitch. Jogada: acrescentar ao checklist de robots.txt dos clientes uma linha "política de treino por fornecedor, rever quando o token partilhado for suportado" na próxima auditoria, e voltar a verificar em Jan 2027.
- Watches: nenhum gatilho confirmado (checkout in-chat UE, Ads Manager PT por verificar de primeira mão, API Bing AI Performance). Segunda: passagem de cortes feita sem alterações.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-11-01

Sem novidades significativas hoje; corrida completa. anthropic.com/news não tem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)); o arquivo do Search Central não mostra posts novos de Nov ([Google](https://developers.google.com/search/blog)); a pesquisa geral não devolveu anúncios datados de 1 Nov. Jogada: segunda de manhã, percorrer o Ads Manager do ChatGPT com conta real até ao fim e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos, `meta:` atualizado).

## 2026-11-01

Sem novidades significativas hoje. Domingo: sem passagem de cortes (só segundas) nem drafts (só sextas). Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-31

Sem novidades significativas hoje; corrida completa. A pesquisa não devolveu anúncios datados de 30 ou 31 Out da Google, OpenAI ou Perplexity, nem modelos novos ou mudanças de preço de tabela (só agregadores sem fonte primária). Jogada: segunda de manhã, percorrer o Ads Manager do ChatGPT com conta real até ao fim e registar a mensagem exata para Portugal [verificar de primeira mão]. Passagem por motor feita (26 blocos, `meta:` atualizado).

## 2026-10-31

### 💡 Implicações para destaque.ai
- Sem novidades significativas hoje. Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance). Sábado: sem passagem de cortes (só segundas) nem drafts (só sextas).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-30

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela; anthropic.com/news não tem posts depois de 28 Out ([Anthropic](https://www.anthropic.com/news)). SEO/Google: o blogue do Search Central só mostra o post de percursos de aprendizagem em YouTube, sem data de dia ([Google](https://developers.google.com/search/blog)). A página de ajuda da OpenAI sobre o Ads Manager continua a devolver 403; nada novo verificado sobre Portugal.

Implicações: (1) hoje os "creative enhancements" por defeito nos anúncios do ChatGPT passam a valer (anunciados a 20 Out, secundária); jogada: segunda de manhã, confirmar no Ads Manager de uma conta real onde fica o opt-out. (2) Ads Manager PT: continua por verificar de primeira mão [verificar de primeira mão]. Passagem por motor feita (26 blocos, `meta:` atualizado). Sexta: drafts semanais gerados.

## 2026-10-30

### 🔵 Anúncios oficiais
- Sem novidades significativas hoje. anthropic.com/news sem posts após 28 Out (https://www.anthropic.com/news); Search Central sem novidades datadas (https://developers.google.com/search/blog).

### 💡 Implicações para destaque.ai
- Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance). Ads Manager PT segue por verificar de primeira mão; fontes primárias da OpenAI com 403. Sexta: sem passagem de cortes (só segundas).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-29

Radar LLM/IA: sem modelos novos nem mudanças de preço de tabela; anthropic.com/news tem dois posts novos (27 e 28 Out) sobre ciência e desenvolvimento de fármacos, sem relação com modelos ou preços ([Anthropic](https://www.anthropic.com/news)). SEO/Google: o blogue do Search Central não tem nada novo além de percursos de aprendizagem em YouTube ([Google](https://developers.google.com/search/blog)). A pesquisa não devolveu nada de novo sobre Ads Manager do ChatGPT em PT.

Implicações: (1) Ads Manager PT: hoje, alguém com conta percorre o fluxo até ao fim e regista a mensagem exata [verificar de primeira mão]; é o único item pendente com impacto comercial. Passagem por motor feita (26 blocos, `meta:` atualizado). Quinta: sem passagem de cortes.

## 2026-10-29

### 🔵 Anúncios oficiais
- **AI for Science expands to foundations and research institutions** (28 Out) e **Early progress on accelerating drug development with Claude** (27 Out): anthropic.com/news (https://www.anthropic.com/news). Programas setoriais de ciência; sem modelos, preços de tabela nem política de crawling.

### 💡 Implicações para destaque.ai
- Ads Manager PT continua por verificar de primeira mão (fontes secundárias de Ago dizem self-service "mais tarde este trimestre"). Jogada: hoje, percorrer o fluxo com conta real e citar a mensagem exata antes de qualquer pitch.

- Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance). Quinta: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-28

Radar LLM/IA: sem modelos novos; preço: a Anthropic anunciou um acordo com a GSA dos EUA com 40% de desconto em Claude Enterprise, Claude for Government e API para organismos públicos, sem efeito no preço de tabela nem em PT ([Anthropic](https://www.anthropic.com/news)). GEO/SEO: nada de novo confirmado; a pesquisa devolveu só conteúdo antigo. Pesquisa secundária repete que o Ads Manager do ChatGPT lista Portugal, ainda sem verificação de primeira mão.

Implicações: (1) Ads Manager PT: hoje, alguém com conta percorre o fluxo até ao fim e regista a mensagem exata [verificar de primeira mão]; só depois se atualiza ai_ads.md. Passagem por motor feita (26 blocos, `meta:` atualizado).

## 2026-10-28

### 🔵 Anúncios oficiais
- **Expanding our partnership with GSA to bring Claude to all levels of government**: anthropic.com/news (27 Out) (https://www.anthropic.com/news). Novo acordo com 40% de desconto em Claude Enterprise, Claude for Government e API para parceiros governamentais; condição comercial setorial, sem mudança de preço de tabela.
- **Donating Agent Skills to the Agentic AI Foundation**: anthropic.com/news (22 Out) (https://www.anthropic.com/news). Standard aberto de Agent Skills doado à fundação; mais de 70 plataformas de agentes integradas desde Dez 2025.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: Portugal na lista de self-service (ainda por confirmar)** `[verificar de primeira mão]`: FullPress (https://www.fullpress.it/?p=154220, secundária) e um resumo da página de disponibilidade da OpenAI indicam Portugal entre os mercados com Ads Manager; fontes divergem entre 24 e 31 Ago como data de abertura. Sem leitura direta da página nesta corrida.

### 💡 Implicações para destaque.ai
- Ads Manager PT: se a abertura se confirmar, o serviço de AI ads em PT passa a vendável. Hoje, percorrer o fluxo real e citar a mensagem exata; publicar só depois.
- Agent Skills como standard aberto: awareness; reforça publicar conteúdo e documentação legíveis por agentes. Sem ação esta semana.

- Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance). Quarta: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-27

Radar LLM/IA: sem modelos novos nem mudanças de preço; o único item novo em anthropic.com/news é o pedido de S-1 à SEC (26 Out), sem relação com modelos ou preços ([Anthropic](https://www.anthropic.com/news)). GEO/SEO: sem itens novos confirmados; a pesquisa por atualizações do Google a 26 Out não devolveu nada. Um relato secundário (FullPress) diz que o Ads Manager do ChatGPT em self-service já inclui Portugal; não verificado (fonte e OpenAI com 403 nesta sessão). Nenhum outro gatilho dos watches disparou.

Implicações: (1) Ads Manager PT: quarta de manhã, alguém com conta tenta o fluxo real até ao fim [verificar de primeira mão] antes de dizer a clientes que está aberto. Passagem por motor feita (26 blocos, `meta:` atualizado).

## 2026-10-27

### 🔵 Anúncios oficiais
- **Anthropic files S-1 with the SEC for proposed initial public offering**: anthropic.com/news (26 Out) (https://www.anthropic.com/news). Anúncio corporativo; sem modelos nem preços.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: self-service em Portugal (por confirmar)** `[verificar de primeira mão]`: FullPress (secundária) afirma que a página oficial de disponibilidade do Ads Manager lista Portugal; sem data e sem confirmação primária (openai.com devolveu 403). Contradiz a parede registada a 20 Ago ("ainda não está disponível no seu país") só se for confirmado.

### 💡 Implicações para destaque.ai
- Ads Manager PT: se confirmado, abre o serviço de AI ads em PT. Quarta de manhã, percorrer o fluxo real e registar a mensagem exata; só então atualizar ai_ads.md e publicar.

- Watches: nenhum gatilho confirmado (checkout in-chat UE, anúncios ChatGPT em PT por verificar, API Bing AI Performance). Terça: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-26

Radar LLM/IA: sem modelos novos nem mudanças de preço; o topo de anthropic.com/news continua a 22 Out, sem modelos ([Anthropic](https://www.anthropic.com/news)). SEO/Google: o SE Roundtable relata volatilidade de rankings a 24 Out, provável ajuste, sem confirmação da Google nem leituras numéricas ([SE Roundtable](https://www.seroundtable.com/google-search-ranking-volatility-heated-42373.html), secundária). Nenhum gatilho dos watches disparou (o blogue do Bing continua em 16 Jun, sem API do AI Performance).

Implicações: (1) Volatilidade: hoje, não atribuir quedas de clientes a GEO nem prometer causa; rever em 3 a 5 dias com Search Console antes de qualquer reunião.

Passagem por motor feita (26 blocos, `meta:` atualizado). Segunda: passagem de cortes feita (gpt-5.6-luna, claude-sonnet-5, grok-4.3 reconfirmados sem alteração).

## 2026-10-26

### ⚙️ Mudanças nas plataformas
- **Google: volatilidade de rankings a 24 Out**: SE Roundtable, 25 Out (https://www.seroundtable.com/google-search-ranking-volatility-heated-42373.html). Vários rastreadores (Mozcast, Semrush, Sistrix, AWR, entre outros) mostram movimento; sem números nem declaração da Google. Fonte secundária.

### 💡 Implicações para destaque.ai
- Volatilidade: awareness; rever clientes no Search Console em 3 a 5 dias antes de atribuir causa.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Segunda: passagem de cortes feita, sem alterações.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-25

Sem novidades significativas hoje; corrida completa. O topo de anthropic.com/news continua a 22 Out, sem modelos nem preços ([Anthropic](https://www.anthropic.com/news)); o SE Roundtable não tem itens novos desde 23 Out ([SE Roundtable](https://www.seroundtable.com/), secundária). Nenhum gatilho dos watches disparou. Passagem por motor feita (26 blocos, `meta:` atualizado). Domingo: sem cortes nem drafts.

## 2026-10-25

Sem novidades significativas hoje.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Domingo: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-24

Radar LLM/IA: sem modelos novos nem mudanças de preço; o topo de anthropic.com/news (22 Out) não é de modelos ([Anthropic](https://www.anthropic.com/news)). GEO/AEO: o AI Overviews parece testar resumos gerados por IA nos cartões de citação, em vez do texto da fonte; relato de Brodie Clark, sem confirmação da Google ([SE Roundtable](https://www.seroundtable.com/google-ai-overview-citation-ai-summaries-42361.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Resumos nos cartões: segunda, rever os trechos que clientes querem ver citados, porque o texto exibido pode já não ser o da página; não reescrever nada até haver confirmação. Sábado: sem cortes nem drafts.

Passagem por motor feita (26 blocos, `meta:` atualizado).

## 2026-10-24

### ⚙️ Mudanças nas plataformas
- **Google: resumos gerados por IA nos cartões de citação do AI Overviews (teste)**: SE Roundtable, 23 Out (https://www.seroundtable.com/google-ai-overview-citation-ai-summaries-42361.html). Brodie Clark viu os cartões laterais ou inferiores mostrarem um resumo escrito por IA, que "não aparece exatamente assim na página"; Schwartz reproduziu em algumas consultas, não em todas. Sem declaração da Google. Fonte secundária.

### 💡 Implicações para destaque.ai
- Resumos nos cartões: o texto visível junto à citação pode deixar de ser o da página, logo o título e o primeiro parágrafo deixam de garantir o trecho mostrado. Awareness; segunda de manhã, verificar 3 consultas de clientes e só então mexer em copy.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Sábado: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-23

Radar LLM/IA: sem modelos novos nem mudanças de preço; o topo de anthropic.com/news (22 Out) é "Donating Agent Skills to the Agentic AI Foundation" e uma chamada para investigadores, sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). GEO/AEO: três estudos de tráfego de IA convergem em volume pequeno (ChatGPT = 0,62% das sessões do Google orgânico em 100 sites; 13,8% vs 3,02% de conversão) ([SE Roundtable](https://www.seroundtable.com/ai-search-studies-42359.html), secundária). SEO/Google: teste de layout do painel local ([SE Roundtable](https://www.seroundtable.com/google-local-panel-layout-42356.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Pitch: hoje, enquadrar GEO como qualidade de lead e marca, não volume; somar referral e direto antes de reportar. (2) Painel local: segunda, ver se afeta clientes com perfil Google.

Passagem por motor feita (26 blocos, `meta:` atualizado). Sexta: drafts gerados.

## 2026-10-23

### 📊 Estudos & dados
- **GEO is a distraction (Marie Haynes)**: https://www.mariehaynes.com/geo-is-a-distraction/. 100 sites, 12 meses GA4, >145M sessões: ChatGPT = 0,62% das sessões do Google orgânico, conversão 13,8% vs 3,02%, Google = 96,5% das conversões.
- **AI referral traffic benchmark (SEO Works)**: https://www.seoworks.co.uk/downloads/ai-referral-traffic-benchmark/. Orgânico 39x mais tráfego que assistentes; 3,2 conversões de IA por 100 de orgânico. Amostra não indicada.
- **Does AI drive more direct traffic? (Kevin Indig)**: https://www.growth-memo.com/p/does-ai-drive-more-direct-traffic. 12 sites: sem relação fiável entre visibilidade em IA e tráfego direto/de marca.
- Agregação: SE Roundtable, 22 Out (https://www.seroundtable.com/ai-search-studies-42359.html). Fonte secundária. Absorvido em benchmarks.md §54.

### ⚙️ Mudanças nas plataformas
- **Google: teste de layout do painel local**: SE Roundtable, 22 Out (https://www.seroundtable.com/google-local-panel-layout-42356.html). Fotos acima do nome, avaliações e botões. Fonte secundária.

### 💡 Implicações para destaque.ai
- Pitch: os números de volume são baixos e os de conversão altos; vender GEO como lead qualificado e presença de marca, com referral e direto somados (GPT-6 sem UTM). Mudança de pitch, aplicar já nas propostas desta semana.
- Painel local: awareness; verificar na segunda clientes com perfil Google.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Sexta: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-22

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 21 Out e não é de modelos (Long-Term Benefit Trust) ([Anthropic](https://www.anthropic.com/news)). SEO/Google: a Google atualizou o doc "Control what you share with Google Search" com secções sobre robots meta, data-nosnippet, X-Robots-Tag e o controlo de IA generativa de Search ([SE Roundtable](https://www.seroundtable.com/google-updates-control-what-you-share-42350.html), secundária); vídeo de Illyes: robots.txt controla acesso, não treino, e só aceita tokens de user-agent válidos ([SE Roundtable](https://www.seroundtable.com/google-video-robots-txt-rules-42355.html), secundária); volatilidade de ranking a 20 e 21 Out sem update confirmado ([SE Roundtable](https://www.seroundtable.com/google-search-ranking-volatility-42347.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Controlos de IA: hoje, ao rever robots.txt de clientes, explicar que Disallow não impede uso de conteúdo já recolhido e rever a página de controlo da Google para citar a lista atual. (2) Volatilidade: até sexta, não atribuir quedas a causas antes de cruzar com o Search Status Dashboard.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quinta: sem cortes nem drafts.

## 2026-10-22

### ⚙️ Mudanças nas plataformas
- **Google: doc "Control what you share with Google Search" atualizado**: SE Roundtable, 21 Out (https://www.seroundtable.com/google-updates-control-what-you-share-42350.html). Duas secções novas (robots meta tag, data-nosnippet, X-Robots-Tag; controlo de IA generativa de Search) e esclarecimento de que a página se aplica à Google Search. Doc: https://developers.google.com/search/docs/crawling-indexing/control-what-you-share. Fonte secundária.
- **Google: robots.txt e crawlers de IA (vídeo)**: SE Roundtable, 21 Out (https://www.seroundtable.com/google-video-robots-txt-rules-42355.html). Illyes: robots.txt é um protocolo de preferência de acesso, não controla o uso de conteúdo já recolhido; bloquear um crawler exige o seu token de user-agent (só letras e hífenes); regras inventadas são descartadas. Fonte secundária.
- **Google: volatilidade de ranking, 20 e 21 Out**: SE Roundtable (https://www.seroundtable.com/google-search-ranking-volatility-42347.html). Suspeita de update não confirmado. Fonte secundária.

### 💡 Implicações para destaque.ai
- Controlos de IA: na auditoria técnica, acrescentar a verificação do controlo de IA generativa de Search e distinguir bloqueio de crawl de bloqueio de uso; awareness, aplicar já nas próximas auditorias.
- Volatilidade: sem update confirmado; reavaliar na sexta antes de comunicar a clientes.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Quinta: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-21

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 18 Out, sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). Anúncios de IA: a OpenAI avisa anunciantes de que os "creative enhancements" ficam ativos por defeito a 30 Out, com opt-out no Ads Manager ([SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-enabling-creative-enhancements-42344.html), secundária). A Google remove a etiqueta "AI Overviews" em alguns resultados no desktop ([SE Roundtable](https://www.seroundtable.com/google-ai-overviews-label-missing-42337.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) ChatGPT Ads: até 29 Out, avisar clientes com campanhas para decidirem o opt-out dos creative enhancements; sem cliente PT ativo, só awareness. (2) AIO sem etiqueta: quinta, registar no Tracker se a captura desktop distingue AIO sem etiqueta.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quarta: sem cortes nem drafts.

## 2026-10-21

### ⚙️ Mudanças nas plataformas
- **ChatGPT Ads: creative enhancements ativos por defeito a 30 Out**: SE Roundtable, 20 Out (https://www.seroundtable.com/openai-chatgpt-ads-enabling-creative-enhancements-42344.html). Email da OpenAI a anunciantes; opt-out no Ads Manager. Fonte secundária.
- **Google: etiqueta "AI Overviews" em falta em alguns resultados**: SE Roundtable, 20 Out (https://www.seroundtable.com/google-ai-overviews-label-missing-42337.html). Visível em mobile, aparentemente ausente em desktop para alguns resultados. Fonte secundária.

### 💡 Implicações para destaque.ai
- Creative enhancements: incluir na proposta de AI ads, até 29 Out, a nota de opt-out por defeito; awareness.
- AIO sem etiqueta: quinta, verificar se a captura desktop do Tracker deteta AIO sem etiqueta.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Quarta: sem passagem de cortes.


## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-20

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 18 Out, sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). Anúncios de IA: a Google confirma testes de anúncios no AI Mode com Personal Intelligence ligada, mercados não nomeados ([SE Roundtable](https://www.seroundtable.com/google-ads-ai-mode-personal-intelligence-42320.html), secundária); o ChatGPT Ads ganha formatos visuais e parceiros de medição, sem mercados especificados ([SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-updates-42321.html), secundária). Google testa botão "Source preferences" nas citações do AI Mode ([SE Roundtable](https://www.seroundtable.com/google-ai-mode-citations-preferred-sources-42323.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Ads no AI Mode: hoje, acrescentar à proposta de AI ads a nota de que a personalização por apps entra nos anúncios Google; sem ação de cliente. (2) Medição ChatGPT Ads: quinta, ver se os parceiros novos (Northbeam, Kochava) cobrem clientes PT quando o Ads Manager abrir.

Passagem por motor feita (26 blocos, `meta:` atualizado). Terça: sem cortes nem drafts.

## 2026-10-20

### ⚙️ Mudanças nas plataformas
- **Google: anúncios no AI Mode com Personal Intelligence**: SE Roundtable, 19 Out (https://www.seroundtable.com/google-ads-ai-mode-personal-intelligence-42320.html). A Google disse ao Search Engine Land que testa anúncios para utilizadores com apps ligadas; em março dizia que ficava sem anúncios. Sem Gmail/Photos como alvo direto, categorias sensíveis excluídas. Mercados não nomeados. Fonte secundária.
- **ChatGPT Ads: formatos visuais, medição, emails**: SE Roundtable, 19 Out (https://www.seroundtable.com/openai-chatgpt-ads-updates-42321.html). Cartões mais largos e imagens maiores, multi-imagem em breve; parceiros Northbeam, DV Rockerbox, INCRMNTAL, Kochava, Tenjin, Airbridge; email semanal de desempenho. Mercados não especificados. Fonte secundária.
- **Google AI Mode: "Source preferences" nas citações (teste)**: SE Roundtable, 19 Out (https://www.seroundtable.com/google-ai-mode-citations-preferred-sources-42323.html). Botão que abre a lista de Preferred Sources; visto num vídeo no X, não reproduzido. Fonte secundária.

### 💡 Implicações para destaque.ai
- Ads Google no AI Mode: awareness; incluir na proposta de AI ads, esta semana, a nota sobre personalização por apps.
- ChatGPT Ads: sem gatilho PT; quinta, rever a cobertura de medição quando o Ads Manager abrir em Portugal.
- Source preferences: só awareness; reforça pedir aos clientes de media para promoverem a fonte como Preferred Source.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Terça: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-19

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 18 Out ("Investing in the public benefit"), sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). SEO/Google: volatilidade de ranking e "chatter" a 16 Out ([SE Roundtable](https://www.seroundtable.com/google-search-ranking-volatility-chatter-42317.html), secundária, sem confirmação da Google); quotas da Indexing API atualizadas ([SE Roundtable](https://www.seroundtable.com/google-updates-indexing-api-quota-information-42316.html), secundária). Bing testa "Read more" e "Popular Links" em snippets ([SE Roundtable](https://www.seroundtable.com/bing-read-more-links-42311.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Volatilidade sem update confirmado: hoje, não atribuir quedas de clientes a causas antes de cruzar com o Search Status Dashboard; reavaliar na quarta. (2) Sem mais jogadas.

Passagem por motor feita (26 blocos, `meta:` atualizado). Segunda: passagem de cortes feita (grok-4.3 continua sem corte publicado; sonnet-5 Jan 2026 e gpt-5.6-luna 16 Fev 2026 reconfirmados).

## 2026-10-19

### ⚙️ Mudanças nas plataformas
- **Google: volatilidade de ranking**: SE Roundtable, 16 Out (https://www.seroundtable.com/google-search-ranking-volatility-chatter-42317.html). Pico de volatilidade e conversa; sem update confirmado pela Google. Fonte secundária.
- **Google: quotas da Indexing API**: SE Roundtable, 16 Out (https://www.seroundtable.com/google-updates-indexing-api-quota-information-42316.html). Documentação de quotas atualizada. Fonte secundária; a doc da Google não foi lida.
- **Bing: testes de "Read more" e "Popular Links" em snippets**: SE Roundtable, 16 Out (https://www.seroundtable.com/bing-read-more-links-42311.html). Testes de interface; sem impacto documentado em citações Copilot.

### 💡 Implicações para destaque.ai
- Volatilidade: só awareness; hoje, não explicar quedas de clientes por um update antes de a Google o confirmar; rever na quarta.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Segunda: passagem de cortes feita sem alterações (grok-4.3 sem corte publicado; sonnet-5 e gpt-5.6-luna reconfirmados; restantes linhas não reabertas).


## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-17

Dia parado: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news continua a ser de 15 Out ("An update on independent evaluators"), sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). Sem novidades significativas hoje; corrida completa. Nenhum gatilho dos watches disparou. Passagem por motor feita (26 blocos, `meta:` atualizado). Sábado: sem cortes nem drafts.

## 2026-10-17

Sem novidades significativas hoje.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Pesquisa web sem itens novos datados de 16 a 17 Out; openai.com e fontes Tier 1 sem novidades de modelos ou preços. Sábado: sem passagem de cortes.


## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-16

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 15 Out ("An update on independent evaluators"), sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). GEO/AEO e SEO: a Google atualizou os links no AI Mode e AI Overviews (mais links inline, secção de topo com 1 ou 2 links, carrosséis de notícias globais); sem dados de cliques nos relatórios ([SE Roundtable](https://www.seroundtable.com/google-updates-links-in-ai-mode-and-ai-overviews-again-42308.html), secundária). Universal Cart (UCP) lançado no Search e no Gemini, só EUA ([SE Roundtable](https://www.seroundtable.com/universal-cart-google-search-42312.html), secundária). Nenhum gatilho dos watches disparou.

Implicações: (1) Links no AI Mode: hoje, avisar clientes de media/conteúdo de que a Google não dá cliques por superfície; não prometer atribuição de tráfego AI Mode. (2) Universal Cart: só awareness; na segunda, confirmar que o feed UCP/Merchant de um cliente e-commerce está pronto antes de um eventual arranque na UE.

Passagem por motor feita (26 blocos, `meta:` atualizado). Sexta: drafts gerados em drafts/2026-10-16-weekly.md.

## 2026-10-16

### ⚙️ Mudanças nas plataformas
- **Google AI Mode e AI Overviews: novo desenho de links**: SE Roundtable, 15 Out (https://www.seroundtable.com/google-updates-links-in-ai-mode-and-ai-overviews-again-42308.html). Mais links inline, secção de topo com 1 ou 2 links, carrosséis de notícias globais com Preferred Sources (utilizadores 7x desde janeiro, segundo a Google), "Dive Deeper" com miniaturas; nomes de publishers em vídeo em teste. Mais de 400 publicações no piloto de licenciamento News AI. A Google continua sem publicar dados de cliques. Fonte secundária; o post da Google não foi lido.
- **Google: Universal Cart no Search e Gemini (EUA)**: SE Roundtable, 15 Out (https://www.seroundtable.com/universal-cart-google-search-42312.html). Carrinho multi-comerciante sobre UCP, checkout com Google Pay; Nike, Sephora, Target, Walmart e comerciantes Shopify. Só EUA, sem data para a UE; fonte secundária.

### 💡 Implicações para destaque.ai
- Links no AI Mode: só awareness; incluir nos relatórios de IA desta semana a nota de que não há dados de cliques e não prometer métricas de tráfego AI Mode.
- Universal Cart: não dispara o watch de commerce (EUA apenas). Na segunda, rever com um cliente e-commerce a prontidão do feed UCP/Merchant.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Search Central: último post de Out sobre playlists de aprendizagem. Sexta: sem passagem de cortes.


## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-15

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news é de 14 Out (midterms dos EUA, escritório em Singapura), sem relação com modelos ([Anthropic](https://www.anthropic.com/news)). A Haiku 4.5 sai de serviço hoje, 15 Out, conforme registado a 5 Out. GEO/AEO: o GPT-6 passou a abrir links sem `utm_source=chatgpt.com` nem referrer; a Adobe mediu cerca de 500 páginas e viu −31k visitas/dia atribuídas ao ChatGPT e +26k diretas ([SE Roundtable](https://www.seroundtable.com/utm-parameters-missing-chatgpt-42299.html), secundária). A OpenAI atribui Account Managers a anunciantes do ChatGPT Ads ([SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-account-manager-42278.html)). SEO: Google testa a barra lateral do AI Mode na página principal ([SE Roundtable](https://www.seroundtable.com/google-ai-mode-left-sidebar-42298.html)); Illyes diz que keywords no URL são sinal "incredibly small" ([SE Roundtable](https://www.seroundtable.com/google-search-urls-42305.html)). Nenhum gatilho dos watches disparou.

Implicações: (1) Tráfego ChatGPT subestimado em analytics: hoje, avisar os clientes de que quedas de referral ChatGPT com subida de direto são atribuição, não visibilidade, e na leitura de GA4 desta semana somar os dois. (2) Account Managers no ChatGPT Ads: perguntar na próxima semana a um cliente com conta se tem AM atribuído, para saber se há acesso a agências em PT.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quinta: sem cortes nem drafts.

## 2026-10-15

### ⚙️ Mudanças nas plataformas
- **ChatGPT (GPT-6): links sem UTM nem referrer**: SE Roundtable, 14 Out (https://www.seroundtable.com/utm-parameters-missing-chatgpt-42299.html). Cedric Huesler (Adobe) mediu cerca de 500 páginas com ChatGPT ≥5% das visitas, 9 a 13 Out contra a semana anterior: −31k visitas/dia ChatGPT, +26k diretas; tráfego de pesquisa −7%, em linha com o site. Desconhece-se se a mudança é intencional. Fonte secundária; absorvido em `references/metrics.md`.
- **OpenAI ChatGPT Ads: Account Managers para anunciantes**: SE Roundtable, 14 Out (https://www.seroundtable.com/openai-chatgpt-ads-account-manager-42278.html). Email de apresentação de um AM com reunião e check-in quinzenal; mercados não especificados.
- **Google: teste da barra lateral do AI Mode na página principal**: SE Roundtable, 14 Out (https://www.seroundtable.com/google-ai-mode-left-sidebar-42298.html). Histórico de chats e novo chat à esquerda; o autor não consegue reproduzir, é teste.
- **Google: URLs e ranking**: SE Roundtable, 14 Out (https://www.seroundtable.com/google-search-urls-42305.html). Em vídeo da Google, Gary Illyes diz que keywords no URL ou domínio são sinal "incredibly small", recomenda hífens a underscores.

### 💡 Implicações para destaque.ai
- Medição: o tráfego ChatGPT pode estar a cair para "direto" em GA4. Hoje, incluir nota nos relatórios de IA e, no Tracker, não tratar quedas de referral ChatGPT como perda de visibilidade sem cruzar com direto; confirmar a causa antes de a citar a clientes.
- ChatGPT Ads: só awareness; perguntar a um cliente com conta se tem AM, na próxima semana.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Quinta: sem passagem de cortes. Search Central e anthropic.com/news sem novidades de modelos.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-14

Radar LLM/IA: o Gemini 4 Argon, modelo de topo da Google anunciado a 30 Set em acesso faseado (parceiros de cibersegurança primeiro), ficou a 13 Out selecionável no AI Mode para assinantes Pro/Ultra em todo o mundo, segundo fonte secundária; preço de lançamento reportado $2/$10 por milhão de tokens ([SE Roundtable](https://www.seroundtable.com/google-ai-mode-gemini-4-argon-42289.html)). Sem post blog.google lido, por confirmar. GEO/AEO e SEO: o Bing acrescentou Topics Portfolio ao relatório AI Performance do Webmaster Tools, ainda sem API ([SE Roundtable](https://www.seroundtable.com/topics-portfolio-bing-webmaster-tools-42288.html)); a Google confirmou à Adweek anúncios de produtos farmacêuticos em AI Mode e AI Overviews ([SE Roundtable](https://www.seroundtable.com/)). Nenhum gatilho dos watches disparou.

Implicações: (1) Gemini 4 Argon no AI Mode é opt-in e pago: hoje, ler blog.google e confirmar se o Tracker precisa de novo mapeamento antes de qualquer alteração. (2) Topics Portfolio: nas leituras de BWT desta semana, usar a vista por tema para propor temas a clientes B2B; a API continua por anunciar.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quarta: sem cortes nem drafts.

## 2026-10-14

### ⚙️ Mudanças nas plataformas
- **Google AI Mode: Gemini 4 Argon como opção para Pro/Ultra**: SE Roundtable, 13 Out (https://www.seroundtable.com/google-ai-mode-gemini-4-argon-42289.html). Modelo anunciado a 30 Set com acesso faseado, agora selecionável no AI Mode a nível global para assinantes pagos; fonte secundária, `references/models.md` atualizado com a linha marcada por confirmar.
- **Bing Webmaster Tools: Topics Portfolio no AI Performance**: SE Roundtable, 13 Out (https://www.seroundtable.com/topics-portfolio-bing-webmaster-tools-42288.html). Vista por tema com procura, concorrência e margem de crescimento; continua sem API.
- **Google: anúncios farmacêuticos em AI Mode e AI Overviews**: SE Roundtable, 13 Out (https://www.seroundtable.com/), citando a Adweek. Expansão de anúncios para certos produtos farmacêuticos; sem mercado PT confirmado.

### 💡 Implicações para destaque.ai
- Só awareness: confirmar em blog.google o Argon (disponibilidade, preço) antes de o citar a clientes; hoje.
- Topics Portfolio: incluir a vista nas leituras de BWT desta semana; a API não chegou, por isso o import manual mantém-se.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Terça/quarta: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-13

Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news continua a ser 8 Out ([Anthropic](https://www.anthropic.com/news)). GEO/AEO e SEO: o SE Roundtable de 12 Out regista, em fonte secundária, a Microsoft a testar o modelo Microsoft-Decision-1 no Bing e Copilot e AI Overviews a aparecer em queries com erros de escrita ou sem resultados ([SE Roundtable](https://www.seroundtable.com/)). Nenhum gatilho dos watches disparou.

Implicações: (1) AIO em queries sem resultado: na leitura do Search Console de hoje, avisar os clientes de que as impressões de cauda longa podem mudar de comportamento. (2) Rank trackers de terceiros com falhas: usar o Search Console como linha de base esta semana.

Passagem por motor feita (26 blocos, `meta:` atualizado). Terça: sem cortes nem drafts.

## 2026-10-13

### ⚙️ Mudanças nas plataformas
- **Bing e Copilot: Microsoft-Decision-1 em teste**: SE Roundtable, 12 Out (https://www.seroundtable.com/). Modelo de pontuação de decisão em experimentação no Bing Search e Copilot; fonte secundária, sem post em blogs.bing.com.
- **Google: AI Overviews em queries com erros de escrita ou sem resultados**: SE Roundtable, 12 Out (https://www.seroundtable.com/). O AIO pode aparecer quando a query não corresponde a nenhuma página; fonte secundária.
- **Google Merchant Center: imagem de baixa qualidade não bloqueia o produto**: SE Roundtable, 12 Out (https://www.seroundtable.com/). Help doc atualizada; sem impacto em GEO.

### 💡 Implicações para destaque.ai
- Só awareness: confirmar no blogs.bing.com/search se o Microsoft-Decision-1 tem post próprio antes de o citar a clientes.
- Rank trackers de terceiros instáveis (SE Roundtable, 12 Out): hoje, usar o Search Console como linha de base na leitura aos clientes.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Search Central: topo continua a ser o de Out sobre playlists. Terça: sem passagem de cortes.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-12

Radar LLM/IA: a Mistral lançou o Large 4 em preview público a 6 Out: MoE aberto de 1,05T parâmetros (52B ativos), contexto 1M, preço de lista $1,36/$4,18 por milhão de tokens, a $0,68/$2,09 em promoção de lançamento; pesos prometidos até ao fim de Out ([Mistral](https://mistral.ai/news/mistral-large-4/), [docs](https://docs.mistral.ai/models/mistral-large-4)). Sem cutoff publicado. GEO/AEO e SEO: sem anúncio novo; o topo do SE Roundtable é de 11 Out (relatório de desempenho do Search Console com mais de 64 horas de atraso) ([SE Roundtable](https://www.seroundtable.com/)). Nenhum gatilho dos watches disparou.

Implicações: (1) o Tracker chama `mistral-large-latest`; se a alias passar para o Large 4, o custo e o corpus mudam sem aviso. Jogada: na próxima auditoria semanal (quinta), conferir o ID devolvido pela API e, se for o Large 4, registar a linha em `model_cutoffs.md` como `unknown`. (2) Enviar hoje a leitura do Search Console de 24 Set a 8 Out por cliente, com a nota de que o relatório tem atraso.

Passagem por motor feita (26 blocos, `meta:` atualizado). Segunda: passagem de cortes feita.

## 2026-10-12

### 🔵 Anúncios oficiais
- **Introducing Mistral Large 4**: Mistral (https://mistral.ai/news/mistral-large-4/, https://docs.mistral.ai/models/mistral-large-4). Preview público a 6 Out 2026 do modelo aberto multimodal MoE (1,05T parâmetros, 52B ativos, contexto 1M). Preço de lista $1,36 entrada / $4,18 saída por milhão de tokens; a página mostra $0,68/$2,09 em promoção (changelog: 50% durante 2 semanas). Pesos "até ao fim do mês". Cutoff, licença e a alias `mistral-large-latest` não são indicados.

### ⚙️ Mudanças nas plataformas
- **Google Search Console: relatório de desempenho com atraso**: SE Roundtable, 11 Out (https://www.seroundtable.com/). Relatório com mais de 64 horas de atraso; fonte secundária, sem confirmação da Google.

### 💡 Implicações para destaque.ai
- Mistral Large 4 pode entrar no Le Chat/alias sem aviso: conferir o ID devolvido na auditoria de quinta e abrir linha `unknown` em `model_cutoffs.md` se mudar. Só awareness.
- Dados do Search Console atrasados: avisar os clientes ao enviar a leitura de 24 Set a 8 Out hoje.

- Watches: nenhum gatilho disparado (checkout in-chat UE, anúncios ChatGPT em PT, API Bing AI Performance). Cortes de treino (passagem de segunda): gpt-5.6-luna, claude-sonnet-5, grok-4.3, deepseek-flash, mistral reconfirmados; sem alterações. Anthropic: topo continua a ser 8 Out (Haiku 5.5 de 7 Out).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-11

Dia parado; corrida completa. Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1; o topo de anthropic.com/news continua a ser 8 Out (Usage Policy, Cyber Mission) e Haiku 5.5 de 7 Out ([Anthropic](https://www.anthropic.com/news)). GEO/AEO e SEO: sem anúncio novo; o topo do SE Roundtable é de 9 Out ([SE Roundtable](https://www.seroundtable.com/)). Nenhum gatilho dos watches disparou (checkout in-chat na UE, anúncios ChatGPT em PT, API do Bing AI Performance).

Implicações: enviar na segunda de manhã a leitura do Search Console de 24 Set a 8 Out por cliente, como previsto.

Passagem por motor feita (26 blocos, `meta:` atualizado). Domingo: sem drafts nem cortes.

## 2026-10-11

Sem novidades significativas hoje.

- Watches: nenhum gatilho disparado. Pesquisa por lançamentos de modelos, preços e AI Mode/AIO em Out 2026 não devolveu fonte primária nova.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-10

Dia parado; corrida completa. Radar LLM/IA: sem modelos novos nem mudanças de preço em Tier 1 (a Anthropic publicou a 8 Out apenas Usage Policy, Cyber Mission e programa de verificação; openai.com devolve 403) ([Anthropic](https://www.anthropic.com/news)). GEO/AEO e SEO: nada novo desde a entrada de ontem; o spam update de Setembro continua dado como concluído a 8 Out ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-done-42235.html)). Nenhum gatilho dos watches disparou (checkout in-chat na UE, anúncios ChatGPT em PT, API do Bing AI Performance).

Implicações: (1) enviar na segunda de manhã a leitura do Search Console de 24 Set a 8 Out por cliente, como previsto. (2) Sem ação nova.

Passagem por motor feita (26 blocos, `meta:` atualizado). Sábado: sem drafts nem cortes.

## 2026-10-10

Sem novidades significativas hoje.

- Watches: nenhum gatilho disparado. Último item de topo do SE Roundtable é de 9 Out (testes de UI do Bing sem favicons e sem bordas no local pack; Google Ads com previews de assets de AI Max): sem impacto em GEO. O arquivo da Search Central não mostra posts novos desde o de Out sobre playlists.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-09

Radar LLM/IA: sem modelos novos nem mudanças de preço lidas. A Anthropic publica a atualização da Usage Policy (8 Out, em vigor a 12 Nov): sem alterações a crawling, treino, anúncios ou API ([Anthropic](https://www.anthropic.com/news/2026-usage-policy-update)).

GEO/AEO: sem anúncio Tier 1 novo para motores de IA. Nenhum gatilho dos watches (checkout in-chat na UE, anúncios ChatGPT em PT, API do Bing AI Performance) disparou.

SEO/Google: o spam update de Setembro terminou a 8 Out, depois de duas semanas (24 Set a 8 Out), confirmado pela Search Central no X ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-done-42235.html)). A Google documenta o programa UGC Fresh Data, só para plataformas de conteúdo gerado por utilizadores ([Google](https://developers.google.com/search/docs/appearance/ugc-fresh-data-program)).

Implicações: (1) Spam update fechado: comparar hoje o Search Console de 24 Set a 8 Out com as duas semanas anteriores para cada cliente e reportar na segunda. (2) Merchant Center: mais de uma alteração de preço ou stock por dia pode causar reprovação; quem tem feed, rever a frequência de atualização antes de segunda. (3) UGC Fresh Data: sem ação para B2B SaaS em PT; awareness.

Passagem por motor feita (26 blocos, `meta:` atualizado). Sexta: drafts semanais gerados. Corrida completa.

## 2026-10-09

### 🔵 Anúncios oficiais

- **2026 Usage Policy update**: [Anthropic](https://www.anthropic.com/news/2026-usage-policy-update) (8 Out, leitura direta). Em vigor a 12 Nov. Novas secções sobre campanhas enganosas e atividade artificial, vigilância, armas e ações físicas autónomas, clarificação de regiões não suportadas. A página não menciona crawling, treino com dados, anúncios, comércio nem alterações específicas de API.
- **UGC Fresh Data Program**: [Google Search Central](https://developers.google.com/search/docs/appearance/ugc-fresh-data-program) (8 Out, via [SE Roundtable](https://www.seroundtable.com/google-ugc-fresh-data-program-42265.html), secundária). Pipeline próprio (OAuth 2.0, JSON-LD validado) para plataformas aprovadas enviarem conteúdo gerado por utilizadores em minutos; contadores de engagement em 72 horas; sem garantia de aparecer; resposta às candidaturas em 6 a 8 semanas. Separado da Indexing API.

### ⚙️ Mudanças nas plataformas

- **Google: September 2026 Spam Update concluído**: [SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-done-42235.html) (8 Out, secundária; confirmação da Search Central no X). Rollout de 24 Set a 8 Out (4h37 ET), global e em todas as línguas, sem alvo em link spam. Impacto reportado em 25 a 27 Set, 30 Set e 4 a 6 Out, com possível sobreposição de outras mudanças. A Google diz que a recuperação pode demorar meses e que haverá refreshes periódicos.
- **Google Merchant Center: produtos que mudam com frequência**: [SE Roundtable](https://www.seroundtable.com/google-merchant-center-disapprove-products-chnage-fast-42251.html) (8 Out, secundária; página de ajuda revista a 27 Set, via PPC News Feed). Alterações de preço ou disponibilidade mais de uma vez por dia podem falhar nas atualizações automáticas, e o produto pode ser reprovado em vez de atualizado. Tensão direta com a spec da OpenAI (refresh até 15 min) para comércio agêntico.
- **Google Search Central: percursos de aprendizagem em YouTube**: [Google](https://developers.google.com/search/blog) (Out 2026, primária). Playlists para fundamentos de Search e SEO técnico; sem impacto em GEO.
- **Watches**: nenhum gatilho disparado (checkout in-chat na UE/PT, anúncios ChatGPT em PT, API do Bing AI Performance: último post do Bing Search é de 16 Jun). Sem lançamento de modelo nem alteração de preço lidos em Tier 1.

### 💡 Implicações para destaque.ai

- Spam update fechado a 8 Out: comparar o Search Console dos clientes de 24 Set a 8 Out contra as duas semanas anteriores e enviar a leitura na segunda de manhã; qualquer queda sem causa técnica entra como caso para o pitch de auditoria.
- Merchant Center e feeds: para clientes e-commerce, rever na segunda a frequência de atualização do feed (no máximo uma alteração diária por produto no Google; a OpenAI aceita até 15 min). Define o desenho do módulo de prontidão de comércio do Tracker: awareness, sem mudança de pitch.
- Usage Policy da Anthropic: só awareness; sem efeito no crawling do ClaudeBot nem nas regras de robots.txt.

### Nota
Drafts semanais: `drafts/2026-10-09-weekly.md`.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-08

Radar LLM/IA: a Anthropic lança o Claude Haiku 5.5 (`claude-haiku-5-5`, 7 Out) a $0,10/$0,50 por MTok de input/output até 100K tokens, contexto de 1M, corte Jun 2026 ([documentação da Anthropic](https://platform.claude.com/docs/en/models/haiku-5-5/overview)). Tokenizador novo: o mesmo texto conta ~30% mais tokens do que no Haiku 4.5. Sem outras mudanças de modelo ou preço lidas.

GEO/AEO: o Merchant Center ganha um hub de integração UCP (checkout em AI Mode e Gemini), só EUA por agora; Austrália e Canadá em 2027 ([SE Roundtable](https://www.seroundtable.com/google-merchant-center-ucp-integration-hub-42243.html)). A Google testa "add to calendar" em AI Overviews, não reproduzido ([SE Roundtable](https://www.seroundtable.com/google-ai-overviews-add-to-calendar-42233.html)).

SEO/Google: a Google deixa de mostrar rich results de reviews em páginas de saúde ([SE Roundtable](https://www.seroundtable.com/google-drops-healthcare-review-snippets-42248.html)). Spam update de Setembro: fase final possivelmente concluída a 4 a 6 Out, sem confirmação no dashboard.

Implicações: (1) Haiku 5.5: o `cost_optimized` do Tracker/Deck Builder passa a `claude-haiku-5-5` já (o 4.5 retira-se a partir de 15 Out); validar uma auditoria gratuita antes de segunda. (2) Spam update: rever o Search Console a 9 Out, como previsto. (3) UCP: sem ação para PT; awareness.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quinta-feira: sem passagem de cortes nem drafts. Corrida completa.

## 2026-10-08

### 🔵 Anúncios oficiais

- **Introducing Claude Haiku 5.5**: [platform.claude.com](https://platform.claude.com/docs/en/models/haiku-5-5/overview) (7 Out, leitura direta; anthropic.com/news lista a entrada). ID `claude-haiku-5-5`, contexto 1M, saída máxima 128K, pensamento adaptativo (esforço por omissão `medium`), corte de conhecimento Jun 2026. Preço $0,10/$0,50 por MTok até 100K tokens de prompt e $0,50/$2,50 acima; cache read $0,01; Batch -50%. Tokenizador novo (~30% mais tokens para o mesmo texto). Retirada não antes de 7 Out 2027. Absorvido em `models.md` e `model_cutoffs.md`.

### ⚙️ Mudanças nas plataformas

- **Google Merchant Center: hub de integração UCP**: [SE Roundtable](https://www.seroundtable.com/google-merchant-center-ucp-integration-hub-42243.html) (7 Out, secundária; doc de apoio em support.google.com/merchants/answer/16992327). Permite aderir ao Universal Commerce Protocol a partir da conta, com botão de checkout em listagens elegíveis do AI Mode e do Gemini; rollout gradual nos EUA, Austrália e Canadá em 2027. Sem UE/PT. Relevante para o watch de comércio agêntico: nenhum gatilho de chegada à UE disparado.
- **Google AI Overviews: "add to calendar"**: [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-add-to-calendar-42233.html) (7 Out, secundária). Teste de link para adicionar datas de eventos ao calendário; o autor não o reproduziu.
- **Google Search: rich results de reviews em saúde**: [SE Roundtable](https://www.seroundtable.com/google-drops-healthcare-review-snippets-42248.html) (7 Out, secundária). Páginas de saúde com markup de reviews deixam de os mostrar.
- **OpenAI Ads na Europa**: WebSearch devolve apenas a alegação já conhecida de self-serve em Portugal (FullPress), contra a previsão de analistas de 2 a 4 meses (MediaPost). `openai.com` devolve 403. Estado do Ads Manager PT inalterado (disputado), sem caso de primeira mão.
- **Bing Webmaster AI Performance API**: sem anúncio. Sem outros Tier 1 novos (Google, OpenAI, Anthropic, Bing, Perplexity) além do Haiku 5.5.

### 💡 Implicações para destaque.ai

- Haiku 5.5: o `cost_optimized` do `claude` passou a `claude-haiku-5-5` em `models.md`; confirmar no Tracker até segunda que o ID resolve e que o custo por auditoria gratuita desce (a poupança real é menor que os 90% do preço de tabela por causa do tokenizador). Só awareness para o pitch.
- UCP só nos EUA: manter a categoria `transactional` do Tracker em modo de monitorização; sem mudança de pitch em PT.
- Spam update: rever o Search Console dos clientes de conteúdo em escala a 9 Out.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-07

Radar LLM/IA: sem modelo novo nem mudança de preço de API (anthropic.com/news: última entrada 6 Out, Cyber Verification Program; sem lançamentos). Google lança o Nano Banana 2.1 no AI Mode ([SE Roundtable](https://www.seroundtable.com/nano-banana-21-google-ai-mode-42246.html)).

GEO/AEO: a OpenAI testa etiquetas de produto nos resultados do ChatGPT, como "best all-rounder" e "best for beginners" ([SE Roundtable](https://www.seroundtable.com/product-labels-on-chatgpt-results-42237.html)). O controlo de IA generativa da Google no Search Console passa a avisar quando uma propriedade filha anula a definição da pai ([SE Roundtable](https://www.seroundtable.com/google-search-generative-ai-control-add-42236.html)).

SEO/Google: fase 3 do spam update de Setembro possivelmente a 4 a 6 Out ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-phase-3-42239.html)). A documentação de crawl rate passa a dar a orientação de `Retry-After` com 503/429 ([SE Roundtable](https://www.seroundtable.com/google-crawl-rate-documentation-update-42247.html)).

Implicações: (1) Spam update: rever o Search Console a 9 Out, depois do fim do rollout. (2) Etiquetas de produto no ChatGPT: awareness; incluir na checklist de comércio do Tracker na sexta.

Passagem por motor feita (26 blocos, `meta:` atualizado). Quarta-feira: sem passagem de cortes nem drafts. Corrida completa.

## 2026-10-07

### ⚙️ Mudanças nas plataformas

- **ChatGPT: etiquetas de produto em teste**: [SE Roundtable](https://www.seroundtable.com/product-labels-on-chatgpt-results-42237.html) (6 Out, secundária; openai.com não verificado). Etiquetas como "best all-rounder", "best for beginners" e "best cushioning", com realce verde para o produto de topo e cinzento para categorias; teste descoberto por Brodie Clark, sem mercados confirmados.
- **Google AI Mode: Nano Banana 2.1**: [SE Roundtable](https://www.seroundtable.com/nano-banana-21-google-ai-mode-42246.html) (6 Out, secundária). Modelo de geração e edição de imagem disponível no AI Mode, acessível pelo ícone da banana na app Google.
- **Google Search Console: controlo de IA generativa**: [SE Roundtable](https://www.seroundtable.com/google-search-generative-ai-control-add-42236.html) (6 Out, secundária). Proprietários de propriedades de domínio de topo recebem aviso quando uma propriedade filha anula a definição da pai.
- **Google Search: documentação de crawl rate**: [SE Roundtable](https://www.seroundtable.com/google-crawl-rate-documentation-update-42247.html) (6 Out, secundária). Guia reorganizado e com orientação explícita de `Retry-After` (atraso ou timestamp UTC) com 503 ou 429 para reduzir o crawl em emergência; o mecanismo já era suportado.
- **Google: spam update de Setembro**: [SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-phase-3-42239.html) (6 Out, secundária). Possível fase final a 4 a 6 Out; sem confirmação no Search Status Dashboard lida hoje.
- **Comércio agêntico, Bing AI Performance API, anúncios de IA em PT**: sem desenvolvimento novo confirmado por fonte primária. Search Central: último post de Out (learning paths no YouTube), sem relevância.

### 💡 Implicações para destaque.ai

- Spam update: rever o Search Console dos clientes de conteúdo em escala a 9 Out e levantar o congelamento se o dashboard der o rollout como concluído.
- Etiquetas de produto no ChatGPT: awareness; adicionar à checklist de prontidão de comércio do Tracker na sexta, sem mexer em pitch.
- `Retry-After`: sem ação; útil como resposta-padrão para clientes com picos de crawl de bots IA.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-06

Radar LLM/IA: sem modelo novo nem mudança de preço de API (anthropic.com/news: última entrada 2 Out, formação de engenheiros; sem lançamentos).

GEO/AEO: a OpenAI testa um formato de anúncio visual durante a geração de imagens no ChatGPT ([SE Roundtable](https://www.seroundtable.com/openai-visual-chatgpt-ad-format-42229.html)). A Google testa parâmetros de tracking em URLs dentro de AI Overviews e AI Mode ([SE Roundtable](https://www.seroundtable.com/google-ai-overview-link-tracking-parameters-42219.html)).

SEO/Google: a Google diz que usa IA para combater spam e que o aumento de spam updates em 2026 vem do volume de conteúdo novo ([SE Roundtable](https://www.seroundtable.com/google-search-spam-updates-ai-42226.html)). Gary Illyes partilhou tempos médios e piores casos de crawl, indexação e serving ([SE Roundtable](https://www.seroundtable.com/google-crawling-indexing-serving-data-42225.html)).

Implicações: (1) Anúncios: marcar pago vs orgânico nas capturas do Tracker também para formatos visuais; rever na sexta. (2) Spam update: manter congelamento até ~8 Out e rever o Search Console a 9 Out.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-06

### ⚙️ Mudanças nas plataformas

- **ChatGPT: formato de anúncio visual em teste**: [SE Roundtable](https://www.seroundtable.com/openai-visual-chatgpt-ad-format-42229.html) (secundária; openai.com não verificado). Anúncio apresentado durante a geração de imagens; teste, sem mercados nem escala confirmados.
- **Google AI Overviews / AI Mode: parâmetros de tracking em URLs**: [SE Roundtable](https://www.seroundtable.com/google-ai-overview-link-tracking-parameters-42219.html) (2 Out, secundária). Experiência da Google com parâmetros nos links; o caso de `st_source` de 3 Out foi uma extensão de Chrome, por isso confirmar sempre na fonte da Google.
- **Google Search: IA contra spam e dados de crawl/indexação**: [spam](https://www.seroundtable.com/google-search-spam-updates-ai-42226.html), [tempos](https://www.seroundtable.com/google-crawling-indexing-serving-data-42225.html) (5 Out, Search Central Live, secundárias). Spam updates mais frequentes por volume de conteúdo novo; Gary Illyes publicou tempos típicos e piores de crawl, indexação e serving.
- **Comércio agêntico, Bing AI Performance API, anúncios de IA em PT**: sem desenvolvimento novo confirmado por fonte primária. Estado do Ads Manager PT inalterado (disputado).

### 💡 Implicações para destaque.ai

- Anúncios em geração de imagem: awareness; adicionar à lista de superfícies pagas a distinguir no Tracker, rever na sexta.
- Spam update: congelamento de alterações em clientes de conteúdo em escala até ~8 Out; rever o Search Console a 9 Out.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-05

Radar LLM/IA: sem modelo novo nem mudança de preço de API. Leitura direta de api-docs.deepseek.com: `deepseek-v4-flash` retirado e servido pelo V4.1-Flash ao preço Flash ([DeepSeek](https://api-docs.deepseek.com/quick_start/pricing)). A página de modelos da Anthropic dá a retirada do Haiku 4.5 "não antes de 15 Out 2026" ([Anthropic](https://platform.claude.com/docs/en/about-claude/models/overview)).

GEO/AEO e SEO/Google: nada novo em fonte primária (Search Central: último post de Set; SE Roundtable: última entrada 2 Out). Spam update de Setembro em rollout até ~8 Out.

Cortes de treino (passagem de segunda): sem alterações; Sonnet 5.5, GPT-5.6 Luna, grok-4.3, Mistral e DeepSeek reconfirmados. Novo `deepseek-flash` entra com `unknown`.

Implicações: (1) Spam update: não mexer em conteúdo dos clientes antes de 8 Out e rever o Search Console depois. (2) Se o Tracker ainda enviar `deepseek-v4-flash`, passar a `deepseek-flash` esta semana: o alias está retirado.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-05

### ⚙️ Mudanças nas plataformas

- **DeepSeek: `deepseek-v4-flash` retirado**: [DeepSeek API docs](https://api-docs.deepseek.com/quick_start/pricing). Pedidos servidos pelo DeepSeek-V4.1-Flash (`deepseek-flash`, 1M de contexto) ao preço Flash: $0,15 a $0,30 de entrada (cache miss) e $0,60 a $1,20 de saída por MTok, conforme fora de pico ou pico. Confirma por leitura direta o que estava registado desde 14 Set.
- **Anthropic: Haiku 4.5**: [Anthropic](https://platform.claude.com/docs/en/about-claude/models/overview). Retirada "não antes de 15 Out 2026"; Sonnet 5.5, Opus 5.5 e Fable 5.1 sem data próxima.
- **Comércio agêntico, Bing AI Performance API, anúncios de IA em PT**: sem desenvolvimento novo confirmado por fonte primária. openai.com não verificado nesta corrida.

### 💡 Implicações para destaque.ai

- Tracker: confirmar hoje que chama `deepseek-flash` e não o alias retirado; é só manutenção, prazo 9 Out.
- Spam update: manter congelamento de alterações em clientes de conteúdo em escala até ~8 Out, depois rever o Search Console.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-04

Radar LLM/IA: sem modelo novo nem mudança de preço de API (anthropic.com/news: última entrada 2 Out, formação; openai.com devolveu 403).

GEO/AEO: a Google testa um formato de anúncio com sitelinks no AI Mode ([SE Roundtable](https://www.seroundtable.com/google-ads-sitelinks-ai-mode-42206.html)). O Bing testa a secção "Recommended by" em resultados de produto ([SE Roundtable](https://www.seroundtable.com/bing-recommended-by-products-section-42193.html)).

SEO/Google: o guia de conteúdo útil ganhou secções "main content" e EOT/SA (Effort, Originality, Talent/Skill, Accuracy) ([SE Roundtable](https://www.seroundtable.com/google-helpful-content-main-content-and-eot-sa-42218.html)). Spam update de Setembro em rollout até ~8 Out.

Implicações: (1) Segunda 5 Out: rever Search Console dos clientes de conteúdo em escala e fazer a passagem semanal de cortes de treino. (2) Adicionar EOT/SA ao checklist editorial na próxima revisão mensal.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-04

### ⚙️ Mudanças nas plataformas

- **Google Ads: sitelinks no AI Mode (teste)**: [SE Roundtable](https://www.seroundtable.com/google-ads-sitelinks-ai-mode-42206.html) (2 Out, secundária). Formato avistado por um observador; sem anúncio oficial nem mercados.
- **Bing: secção "Recommended by" em produtos (teste)**: [SE Roundtable](https://www.seroundtable.com/bing-recommended-by-products-section-42193.html) (2 Out, secundária). Miniaturas atribuídas a marcas ligam a retalhistas, sem prova da recomendação.
- **Google: guia de conteúdo útil**: [SE Roundtable](https://www.seroundtable.com/google-helpful-content-main-content-and-eot-sa-42218.html) (2 Out, secundária). Duas secções novas: qualidade do conteúdo principal e critérios EOT/SA usados pelos avaliadores.
- **Comércio agêntico, Bing AI Performance API, anúncios de IA em PT**: sem desenvolvimento novo confirmado por fonte primária. openai.com não verificado (403).

### 💡 Implicações para destaque.ai

- Ads em AI Mode: só awareness; incluir sitelinks na lista de formatos a acompanhar no mapa de anúncios de IA. Prazo: próxima revisão do ai_ads.md.
- EOT/SA: usar como grelha no checklist editorial dos clientes. Prazo: revisão mensal de Outubro.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-03

Radar LLM/IA: sem modelo novo nem mudança de preço de API nas fontes lidas (anthropic.com/news: últimas entradas 1 e 2 Out são parcerias e formação, sem modelo).

GEO/AEO: a Google acrescentou AI Mode e Gemini à documentação do Loyalty Customer Match e alargou o programa de 8 para 14 países (Espanha e Itália entram; Portugal não) ([SE Roundtable](https://www.seroundtable.com/google-loyalty-customer-match-expands-42216.html)). Correção: o parâmetro `?st_source=ai_overview` visto nos links do AIO não era um teste da Google, era uma extensão de Chrome ([SE Roundtable](https://www.seroundtable.com/google-ai-overview-link-tracking-parameters-42219.html)).

SEO/Google: o September 2026 Spam Update continua em rollout (24 Set, até duas semanas) ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-42163.html)). O post do Search Console sobre relatório multimodal existe agora com URL verificado ([Google Search Central](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc)).

Implicações: (1) Spam update: segunda 5 Out, rever o Search Console dos clientes com conteúdo em escala; nada de alterações antes do fim do rollout (~8 Out). (2) Sem parâmetro oficial de atribuição para AIO: não prometer a clientes atribuição por URL; manter a medição por referrer e Tracker. (3) Segunda 5 Out: passagem semanal de cortes de treino.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-03

### ⚙️ Mudanças nas plataformas

- **Google Loyalty Customer Match: AI Mode e Gemini**: [SE Roundtable](https://www.seroundtable.com/google-loyalty-customer-match-expands-42216.html) (2 Out, secundária). A documentação passa a mencionar AI Mode e Gemini, integração via Merchant API, participação de não anunciantes; 14 países (entram Índia, Itália, Países Baixos, Coreia do Sul, Espanha). Portugal fora.
- **Google Search Console: relatório multimodal na web**: [Google Search Central](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc) (Set 2026). Passa a haver dados de desempenho em pesquisas multimodais; URL agora verificado, detalhes de métricas por confirmar.
- **Correção: `?st_source=ai_overview`**: [SE Roundtable](https://www.seroundtable.com/google-ai-overview-link-tracking-parameters-42219.html) (2 Out). O parâmetro nos links de AIO/AI Mode era injetado por uma extensão de Chrome, segundo o autor do achado; não é teste da Google.
- **Spam update de Setembro**: continua em rollout, sem fim anunciado ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-42163.html)).
- **Comércio agêntico, Bing AI Performance API, anúncios de IA em PT**: sem desenvolvimento novo confirmado por fonte primária. openai.com não verificado nesta corrida.

### 💡 Implicações para destaque.ai

- Atribuição de AIO: não existe parâmetro oficial; só awareness, mas na próxima proposta de medição dizer ao cliente que a atribuição vem do referrer e do Tracker, não de UTM da Google. Prazo: próxima proposta.
- Spam update: segunda 5 Out de manhã, export do Search Console dos clientes de conteúdo em escala; ações só depois de ~8 Out.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-02

Radar LLM/IA: sem modelo novo nem mudança de preço de API nas fontes lidas (anthropic.com/news: último modelo Sonnet 5.5, 28 Set; openai.com devolveu 403).

GEO/AEO: o ChatGPT passa a ter botão "Try on" (prova virtual) em listagens de produto de vestuário e acessórios, segundo a documentação de ajuda da OpenAI ([SE Roundtable](https://www.seroundtable.com/chatgpt-virtually-try-on-42215.html)). Os AI Overviews já respondem a perguntas de rosters de equipas em vez de mostrar sites ([SE Roundtable](https://www.seroundtable.com/google-ai-overviews-team-rosters-42202.html)).

SEO/Google: a Google atualizou a 1 Out o guia de conteúdo gerado por IA: "é crítico verificar manualmente e rever todo o conteúdo gerado por IA" ([SE Roundtable](https://www.seroundtable.com/google-updates-ai-content-guidelines-factcheck-review-42217.html)). Fase 2 do September 2026 Spam Update a 30 Set, com quebras reportadas em Discover; rollout de duas semanas ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-two-42209.html)). Search Console anunciou relatório de performance multimodal na web ([Google Search Central](https://developers.google.com/search/blog), título lido no índice do blog; post não verificado).

Implicações: (1) Spam update: hoje, verificar no Search Console os clientes com conteúdo gerado em escala, antes de sexta à tarde. (2) Guia de IA: incluir a frase da Google no checklist editorial dos clientes na próxima revisão mensal. (3) Segunda 5 Out: passagem semanal de cortes de treino.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-02

### ⚙️ Mudanças nas plataformas

- **Google: guia de conteúdo gerado por IA atualizado**: [SE Roundtable](https://www.seroundtable.com/google-updates-ai-content-guidelines-factcheck-review-42217.html) (1 Out, secundária; página primária: developers.google.com/search/docs/fundamentals/using-gen-ai-content). Acrescenta "é crítico verificar manualmente e rever todo o conteúdo gerado por IA", com a justificação de que os modelos preveem sequências prováveis de palavras. Versão anterior: Out 2025.
- **Google September 2026 Spam Update, fase 2**: [SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-two-42209.html) (1 Out). Quedas reportadas a 30 Set (Discover/News); Google confirmou rollout de duas semanas com vários ciclos. Conteúdo traduzido por IA do Reddit voltou a subir.
- **Google AI Overviews em rosters de equipas**: [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-team-rosters-42202.html) (1 Out, secundária). AIO responde diretamente em vez de mostrar conteúdo de sites.
- **ChatGPT: virtual try-on**: [SE Roundtable](https://www.seroundtable.com/chatgpt-virtually-try-on-42215.html) (1 Out, via help doc OpenAI e TechCrunch). Botão "Try on" em listagens de produto; selfie guardada em Personalização; favoritos e pastas na Library. Mercados não confirmados.
- **Search Console**: título "Announcing web multimodal Search performance reporting" no índice do blog Search Central; post sem URL verificada, detalhes por confirmar.

### 💡 Implicações para destaque.ai

- Spam update ainda a decorrer: pedir hoje aos clientes com conteúdo em escala o export do Search Console de 24 Set a 2 Out; não mexer em nada até ao fim do rollout (~8 Out).
- Guia de IA da Google: acrescentar a revisão manual como passo obrigatório no processo de conteúdo; só awareness para o pitch.
- ChatGPT try-on: só relevante para e-commerce moda; awareness, sem ação PT enquanto o mercado não for confirmado.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-10-01

Radar LLM/IA: sem modelo novo nem mudança de preço de API hoje nas fontes lidas (Claude Opus 5.5 e Sonnet 5.5 já absorvidos a 22 e 28 Set).

GEO/AEO: a OpenAI enviou aos anunciantes (30 Set) uma atualização do ChatGPT Ads: upload em massa de campanhas de produtos, estado de revisão por produto e expansão a sete mercados asiáticos, 59 no total; Portugal não é mencionado ([SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-updates-42194.html)). Chris Long testou cerca de 100 marcas: 93% mostram AI Overviews em pesquisas pelo nome, a maioria a meio da página; a DemandSphere diz que triplicaram em Setembro ([SE Roundtable](https://www.seroundtable.com/google-ai-overviews-large-brand-names-42195.html)).

SEO/Google: o September 2026 Spam Update (24 Set, até duas semanas) continua em rollout ([Search Engine Journal](https://www.searchenginejournal.com/google-september-2026-spam-update/590828/)). O piloto AI contribution paga a cerca de 100 publishers, em geral menos de 0,1% da receita de anúncios, segundo The Information ([SE Roundtable](https://www.seroundtable.com/google-ai-contribution-pilot-01-percent-42188.html)).

Implicações: (1) AIO em queries de marca: hoje, juntar ao relatório de clientes B2B a verificação do AIO nas pesquisas pelo nome da marca, até sexta. (2) ChatGPT Ads: awareness; a decisão sobre o Ads Manager PT continua em aberto, sem caso novo. (3) Segunda 5 Out: passagem semanal de cortes de treino.

Passagem por motor feita (26 blocos, `meta:` atualizado). Corrida completa.

## 2026-10-01

### ⚙️ Mudanças nas plataformas

- **OpenAI ChatGPT Ads: atualização aos anunciantes**: [SE Roundtable](https://www.seroundtable.com/openai-chatgpt-ads-updates-42194.html) (30 Set 2026, secundária, via email da OpenAI). Bulk upload de campanhas de feed de produtos, separador Products com estado de revisão, conversões extra na Insights API, nomes separados de conta/marca/faturação; expansão a Indonésia, Malásia, Filipinas, Singapura, Tailândia, Vietname e Taiwan (59 mercados). Sem menção a Portugal.
- **Google AI Overviews em pesquisas de marca**: [SE Roundtable](https://www.seroundtable.com/google-ai-overviews-large-brand-names-42195.html) (30 Set). Chris Long: 93% de ~100 marcas testadas mostram AIO; DemandSphere: triplicaram em Setembro. Google não mostra AIO para o próprio nome nem para publishers de notícias.
- **Google AI contribution pilot**: [SE Roundtable](https://www.seroundtable.com/google-ai-contribution-pilot-01-percent-42188.html) (30 Set, citando The Information). ~100 publishers pagos por conteúdo que molda respostas de AIO, AI Mode e Gemini; um acima de $1M/ano, pequenos abaixo de $1.000 em vários meses; cálculo não divulgado.
- **Google Spam Update (24 Set)**: [SEJ](https://www.searchenginejournal.com/google-september-2026-spam-update/590828/). Quarta do ano, global, até duas semanas, ainda em curso.
- **Bing**: [SE Roundtable](https://www.seroundtable.com/recap-09-30-2026-42189.html) testa extensões de anúncio com review de consumidores e etiquetas de características em listagens de produto. Google Maps exige login para ver todas as reviews.
- **Bing AI Performance API, comércio agêntico (ACP/UCP), Cloudflare**: sem desenvolvimento novo confirmado por fonte primária.

### 💡 Implicações para destaque.ai

- AIO em pesquisas de marca (dado secundário, amostra pequena): incluir no relatório mensal a presença de AIO nas pesquisas pelo nome do cliente; verificar dois clientes até sexta.
- ChatGPT Ads: awareness; Portugal ausente da expansão. Sem mudança de pitch.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar.

### Passagem diária por motor

26 blocos revistos, `meta:` reescrita (2026-10-01). Substância: `chatgpt` (atualização de anunciantes) e `google_aio` (queries de marca). Dados do Tracker indisponíveis: sem leitura interna.

## 🚨 ALERTA FUNDADOR

**O que aconteceu:** o hiato identificado a 21-28 ago fechou-se — desde 1 Set 2026 a compra self-serve de anúncios do ChatGPT (OpenAI Ads Manager) está aberta em beta a "anunciantes elegíveis" nos mesmos 31 mercados europeus onde os anúncios já corriam desde 24 ago, incl. Portugal, além do Médio Oriente, Norte de África e Índia — anunciado junto com o marco de $1 mil milhões de receita anualizada em menos de 200 dias desde o lançamento. [Digiday](https://digiday.com/media-buying/openais-chatgpt-ads-business-hits-1-billion-run-rate-as-europe-gets-self-serve-access/), corroborado por [CNBC](https://www.cnbc.com/2026/08/31/open-ai-chatgpt-ads-revenue.html), [Forbes](https://www.forbes.com/sites/gabrielalinzainescu/2026/08/31/openais-chatgpt-ads-hit-1-billion-run-rate-in-just-200-days/) e [Storyboard18](https://www.storyboard18.com/amp/advertising/chatgpt-ads-crosses-1-billion-annualised-revenue-run-rate-as-openai-expands-global-rollout-109405.htm) (31 ago-1 set 2026; `openai.com` bloqueado pelo proxy desta sessão, ver nota de integridade em 2026-09-02).
**Porque nos importa:** até agora havia anúncios visíveis em PT mas nenhuma via de compra directa — só agências e a equipa OpenAI Ads Solutions. A partir de 1 de setembro um cliente, ou a própria destaque.ai, pode em princípio criar e gerir campanhas ChatGPT sem passar por parceiro certificado. É a primeira vez que "gestão de AI ads no ChatGPT" deixa de ser hipotética.
**Jogada recomendada:** confirmar em primeira mão se uma conta com país Portugal chega de facto a ecrã de criação de campanha no Ads Manager (a beta pode ter filtros de elegibilidade não documentados — o precedente de 19-28 ago foi anúncio de acesso seguido de bloqueio no ecrã seguinte). Só depois de confirmado decidir se entra no pitch como oferta vendável.
**Prazo:** até 8 de setembro (agora só 4 dias), incluindo a verificação de primeira mão.

**Actualização 4 Set 2026 — a contradição ficou mais confusa, não mais clara:** fontes portuguesas dedicadas (leak.pt, adclickgroup.com) encontradas hoje dizem o oposto do que este alerta assumia desde 1 Set — que os anúncios aparecem em Portugal desde 24 Ago, mas que a criação directa de campanha no Ads Manager continua fechada a anunciantes PT, self-serve descrito como "a chegar nos próximos meses", compra só via equipa OpenAI Ads Solutions ou agências parceiras. Nem a leitura de 1 Set nem esta têm confirmação de primeira mão — a página oficial com a lista de países elegíveis (help.openai.com/en/articles/20001245-ads-manager-availability) não foi acedida directamente por bloqueio de proxy nesta sessão. Isto não resolve o alerta, torna-o mais urgente: com apenas 4 dias até ao prazo e duas leituras opostas nas fontes secundárias, só um registo real em ads.openai.com com país Portugal fecha a questão.

**Actualização 5 Set 2026 — primeiro caso real, ainda não a prova final:** a Continente (Sonae) lançou a primeira campanha confirmada de uma marca portuguesa em anúncios no ChatGPT — mas fê-lo através da agência Arena Media (Havas Media Network), não por registo directo no Ads Manager ([ECO](https://eco.sapo.pt/2026/09/04/continente-aposta-em-publicidade-no-chatgpt/), 4 Set 2026; `WebFetch` bloqueado, corroborado via `WebSearch` — TugaTech, netthings.pt, executivedigest.sapo.pt). Não é confirmação de primeira mão de que o self-serve está fechado — a Continente podia ter escolhido a via de agência por preferência — mas é o primeiro sinal comportamental real: quando uma marca PT grande precisou de comprar, foi pela via de agência, a mesma que as fontes portuguesas dedicadas dizem ser a única disponível. Pende para a leitura "ainda fechado", sem a confirmar. Prazo mantido a 8 de Setembro, restam 3 dias — a verificação de primeira mão (registo real em ads.openai.com, país Portugal) continua por fazer e é o único acto que fecha isto.

**Actualização 6 Set 2026 — sem dado novo, e a rotina esgotou o que consegue fazer sozinha:** dois agentes dedicados de research hoje voltaram a tentar aceder directamente a help.openai.com, ads.openai.com, leak.pt e adclickgroup.com — `WebFetch` bloqueado pelo proxy desta sessão para os quatro, como em todas as sessões anteriores desde 1 Set. A única correcção é de data: o artigo do leak.pt é de 26 Ago 2026 (não "início de Set" como este alerta tinha registado), e nomeia a Cosmo5 como parceira designada para a fase de acesso restrito em Portugal — mais um nome concreto do lado "ainda fechado", sem ser confirmação de primeira mão. **Restam 2 dias até ao prazo de 8 de Setembro, e esta routine não tem via para o fechar sozinha** — não há browser autenticado nem conta Ads Manager disponível neste ambiente sandbox. Sem alguém com acesso normal a tentar o registo real em ads.openai.com com país Portugal antes de terça-feira, o prazo passa sem resposta e o alerta fica aberto por omissão, não por decisão.

**Actualização 7 Set 2026 — no próprio dia do prazo, o peso da evidência desloca-se (sem fechar a questão):** a própria página de elegibilidade da OpenAI (help.openai.com/en/articles/20001245) aparenta ter mudado o estado de Portugal para "Available" já a **2 Set 2026** — dois rastreadores independentes e não afiliados entre si (soku.ai, com o título explícito "ChatGPT Ads Self-Service Just Opened in 52 Countries", e Unite.AI) descrevem a contagem de países self-serve a saltar de 9 para 52 nesse dia, com Portugal nomeado pelo soku.ai. Nenhum dos dois foi acedido directamente por esta sessão (`WebFetch` bloqueado a help.openai.com, achado via `WebSearch`). Ao mesmo tempo, as fontes portuguesas dedicadas (leak.pt, adclickgroup.com, briefing.pt/Cosmo5, ECO/Continente) **não foram actualizadas desde 2 Set** — continuam a descrever acesso só por agência, sem se saber se isso é leitura correcta e persistente ou imprensa PT simplesmente desactualizada face a uma mudança de plataforma recente. Pesquisa dirigida de hoje **não encontrou nenhum caso em primeira mão, de nenhum dos dois lados** — nem um anunciante PT a confirmar que chegou ao ecrã de criação de campanha, nem um a confirmar que continua bloqueado. **É o próprio dia do prazo, e a rotina continua sem via para fechar isto sozinha.** A leitura mais honesta hoje: é plausível que o hiato já tenha fechado a 2 Set e a imprensa PT ainda não tenha reparado — mas "plausível" não é "confirmado", e amanhã (8 Set) o prazo original passa sem que a routine tenha conseguido testar o registo real. Se o founder quiser fechar isto no prazo, a única acção que resta é humana: alguém com browser normal tenta hoje ou amanhã o registo em ads.openai.com com país Portugal.

**Actualização 8 Set 2026 — chega o próprio dia do prazo original, e a contradição não se fecha; dois dados novos, os dois a puxar para "ainda fechado" sem confirmar:** (1) o briefing.pt sobre a Cosmo5 — a parceira que a própria OpenAI designou para a fase de acesso alfa em Portugal e Espanha — diz explicitamente que a Cosmo5 está ela própria ainda só "a preparar" uma primeira activação doméstica; se o parceiro escolhido pela OpenAI para testar este mercado ainda não tinha, à data do artigo, uma campanha PT concluída, isso pesa contra a leitura de que o self-serve já funciona livremente aqui, apesar de a página de elegibilidade dizer "Available" desde 2 Set; (2) surgiu uma segunda marca portuguesa nomeada — a Robbialac, via a agência Social Animals — a somar-se à Continente como caso confirmado de compra de anúncios no ChatGPT por agência, não por self-serve. **Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão** de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele — nem via Cosmo5 (o parceiro oficial), nem via nenhum anunciante independente. Dois agentes de research dedicados hoje voltaram a tentar `WebFetch` directo a help.openai.com, leak.pt, adclickgroup.com e briefing.pt — bloqueado nos quatro, como em todas as sessões desde 1 Set. **O prazo original passa hoje sem resolução, e é a terceira sessão consecutiva em que a rotina esgota o que consegue apurar sozinha por esta via.** A partir de amanhã, mais um dia de research indirecta idêntica não vai mudar o quadro — o que falta é sempre o mesmo: alguém com browser normal e uma entidade portuguesa a tentar o registo real em ads.openai.com. Este alerta mantém-se aberto, sem novo prazo automático; fica à decisão do founder prosseguir com a leitura mais plausível (self-serve provavelmente aberto desde 2 Set, imprensa PT desactualizada) sem confirmação de primeira mão, ou aguardar por essa verificação antes de o incluir no pitch como oferta vendável.

**Actualização 9 Set 2026 — um dia depois do prazo original, sem dado novo de nenhum dos dois lados:** research de hoje (dois agentes dedicados, mais uma verificação directa desta sessão) não encontrou nenhum desenvolvimento novo sobre a questão central — nem um caso em primeira mão a favor, nem contra. `WebFetch` directo a help.openai.com/en/articles/20001245-ads-manager-availability e a ads.openai.com foi tentado de novo nesta própria sessão (não só pelos agentes) e continua bloqueado (`EGRESS_BLOCKED`), o mesmo resultado desde 1 Set. Uma pesquisa via `WebSearch` hoje repetiu a alegação já conhecida do soku.ai (Portugal "Available" desde 2 Set) com um detalhe adicional — um URL específico "ads.openai.com/pt-PT" e uma data de 31 Ago — que não consta de nenhuma fonte primária acedida directamente e pode ser artefacto da camada de sumarização do `WebSearch`, não texto da fonte; tratado como não fiável, não incorporado. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set. A rotina vai continuar a verificar diariamente, mas a experiência dos últimos 4 dias sugere que research indirecta adicional por esta via tem retorno decrescente — a única acção que fecha isto continua a ser humana.

**Actualização 11 Set 2026: sem corrida a 10 Set (gap), dois dias depois sem dado novo de nenhum dos dois lados:** não houve corrida diária a 10 Set 2026 (só um commit manual de análise, sem tocar neste alerta). Dois agentes de research dedicados hoje, cobrindo a janela alargada de 9 a 11 Set para compensar o dia em falta, voltaram a tentar `WebFetch` directo a help.openai.com/en/articles/20001245-ads-manager-availability, ads.openai.com, leak.pt, adclickgroup.com e briefing.pt: bloqueado nos cinco (`EGRESS_BLOCKED`), o mesmo resultado desde 1 Set. Nenhum caso novo em primeira mão encontrado, de nenhum dos dois lados; nenhuma terceira marca PT nomeada além de Continente e Robbialac; nenhuma actualização das fontes portuguesas dedicadas desde 8 Set. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set. Esta é a sexta sessão consecutiva sem dado novo desde a divergência de 4 Set: o retorno de mais research indirecta por esta via continua a decrescer, sem via própria para o fechar.

**Actualização 12 Set 2026: dois dados novos, nenhum a fechar a questão, um a reforçar cada lado:** (1) a OpenAI nomeou a **Adform** parceira de tecnologia (ad-tech platform) para o rollout europeu de ChatGPT Ads a 10 Set 2026, com **Volkswagen e Vodafone** como testers do lado da marca (ppc.land, ExchangeWire, MarTechSeries, três fontes independentes, `WebFetch` bloqueado). É infra-estrutura pan-europeia, não confirmação por país: soma-se a Cosmo5 como segundo nome de parceiro de compra, mas não diz nada sobre o estado self-serve em Portugal especificamente. (2) Um conjunto de sites portugueses de marketing/SEO (Infinidata, Let's Make It Digital, e-konomista.pt, marketeer.sapo.pt, TugaTech) publicou hoje artigos-guia a afirmar que "desde 31 Ago 2026 qualquer empresa registada em Portugal pode criar a sua própria conta de anunciante em ads.openai.com/pt-PT sem aprovação de agência ou da OpenAI": nenhum destes artigos descreve um caso real de alguém a completar o registo, o perfil é de conteúdo promocional para vender serviços de gestão de ChatGPT Ads, e `WebFetch` directo a todos falhou. **Não conta como confirmação de primeira mão** e pesa pouco: é alegação sem caso, do mesmo tipo que já vimos do lado oposto (soku.ai a dizer "Available" desde 2 Set, sem caso). **Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão** de uma conta PT a chegar ao ecrã de criação de campanha ou a ser bloqueada nele. Esta é a sétima sessão consecutiva sem esse dado. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 13 Set 2026: oitava sessão consecutiva sem caso de primeira mão, mas um detalhe novo reenquadra (sem resolver) o papel da Cosmo5:** as duas marcas PT já confirmadas (Continente, Robbialac) não compraram anúncios no ChatGPT através da Cosmo5, a parceira alfa que a própria OpenAI designou para Portugal e Espanha: compraram através das suas próprias agências de meios habituais: a Continente via **Arena Media** e a Robbialac via **Social Animals** (briefing.pt, corroborado por Marketeer; `WebFetch` bloqueado, achado via `WebSearch`). Isto sugere que o caminho real para uma marca PT comprar anúncios no ChatGPT pode já ser "pedir à agência de meios habitual" em vez de "esperar pela Cosmo5": mas continua a ser compra mediada por agência, não self-serve, e **continua sem existir, de nenhum dos dois lados, um único caso em primeira mão** de conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. Um segundo lote de sites portugueses (ruadebaixo.com, boomer.pt, juntando-se aos já conhecidos Infinidata/Let's Make It Digital/e-konomista.pt/marketeer.sapo.pt/TugaTech) repetiu hoje a alegação de acesso self-serve aberto desde 31 Ago 2026, de novo sem nenhum caso real descrito: mesmo tratamento de sempre, sem valor probatório novo. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 14 Set 2026: nona sessão consecutiva sem caso de primeira mão, mais agregadores a repetir a mesma alegação sem caso:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. Um lote adicional de agregadores internacionais (LocalAds, Index Lab, digitalapplied.com, e um segundo artigo do próprio soku.ai) repetiu a leitura já conhecida ("Available" desde 2 Set, 52 países), sem acrescentar nenhum caso real de conta PT a completar o registo: mesmo padrão de sempre, sem valor probatório novo. `WebFetch` directo a help.openai.com/en/articles/20001245-ads-manager-availability e a ads.openai.com continua bloqueado (`EGRESS_BLOCKED`). O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 15 Set 2026: décima sessão consecutiva sem caso de primeira mão, um detalhe periférico novo que não resolve:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. Único achado novo: um artigo técnico do soku.ai (`chatgpt-ads-eea-custom-audiences-gap`) descreve que a OpenAI reescreveu o artigo do help-center sobre audiências personalizadas a 1 Set 2026 para os "43 mercados que acabaram de abrir", sem que nenhuma página de documentação para programadores tenha mudado em conformidade — é um sinal indirecto de que um lote de mercados (país não nomeado) abriu por volta de 1 Set, consistente com a leitura já conhecida, mas não é um caso de conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, nem a ser bloqueada nele. `WebFetch` directo a help.openai.com continua bloqueado (`EGRESS_BLOCKED`). O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 16 Set 2026: décima primeira sessão consecutiva sem caso de primeira mão, nenhum achado novo de nenhum dos dois lados:** pesquisa dirigida de hoje (`WebSearch` apenas; sem tentativa de `WebFetch` directo, mesmo padrão de bloqueio de sessões anteriores) só encontrou o mesmo lote de guias promocionais portugueses já conhecidos (Infinidata, Let's Make It Digital, universidaduddi.com) a repetir, sem caso real descrito, que "desde 31 Ago 2026 qualquer empresa registada em Portugal pode criar conta em ads.openai.com/pt-PT sem aprovação de agência". Nenhuma fonte portuguesa dedicada (leak.pt, adclickgroup.com, briefing.pt) publicou conteúdo novo desde 13 Set. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set. Onze sessões consecutivas sem dado novo: o retorno de mais uma ronda idêntica de `WebSearch` continua a decrescer.

**Actualização 17 Set 2026: décima segunda sessão consecutiva sem caso de primeira mão, mas dois desenvolvimentos novos que mudam o pano de fundo sem tocar na pergunta central:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados, nem actualização das fontes portuguesas dedicadas desde 13-16 Set. Dois achados novos, nenhum específico de Portugal: (1) a OpenAI lançou "Sponsored Agents" no ChatGPT (`openai.com/index/reimagining-advertising-with-ai/`, 16 Set 2026): ao clicar num anúncio, o utilizador pode agora abrir uma conversa rotulada com um agente patrocinado pela marca, em vez de sair logo para o site; piloto restrito a anunciantes nos EUA (Wayfair, Angi), sem menção a mercados europeus; (2) a Comissão Europeia designou o ChatGPT "Very Large Online Search Engine" (VLOSE) ao abrigo do Digital Services Act a 31 Ago 2026 (159,1M utilizadores mensais médios na UE), obrigando a OpenAI a publicar um **repositório público de anúncios** (Artigo 39) e a fazer avaliação anual de risco sistémico, com prazo de conformidade de 4 meses (~Jan 2027); este item não constava de nenhuma sessão anterior desta rotina, apesar de ter acontecido há cerca de duas semanas e meia. Nenhum dos dois resolve o estado disputado do self-serve em Portugal, mas o repositório de anúncios, quando publicado, pode tornar-se a primeira fonte first-party pública para medir pago vs. orgânico no ChatGPT na UE: sem acção esta semana, candidato a revisitar quando o prazo se aproximar. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 18 Set 2026: décima terceira sessão consecutiva sem caso de primeira mão, sem achado novo de nenhum dos dois lados:** pesquisa dirigida de hoje repetiu as mesmas alegações já conhecidas dos agregadores portugueses (Infinidata, Let's Make It Digital, boomer.pt, marketeer.sapo.pt, obruno.pt) de que o self-serve está aberto desde 31 Ago 2026 em ads.openai.com/pt-PT, sem nenhum caso real descrito de conta PT a completar o registo; as fontes portuguesas dedicadas do lado oposto (leak.pt, adclickgroup.com, briefing.pt) continuam sem actualização desde 13-16 Set. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 19 Set 2026: décima quarta sessão consecutiva sem caso de primeira mão, um dado novo mas de Espanha, não de Portugal:** o El Publicista e o Periódico de la Publicidad (26 Ago 2026) confirmam a Cosmo5 como parceira oficial da OpenAI para a fase alfa europeia, com dez clientes já a lançar campanhas em Espanha (Orange, Santalucía, Fotocasa nomeados) — mas continua a descrever a Cosmo5 "a preparar" a sua primeira activação em Portugal especificamente, sem caso PT concluído. Nenhuma fonte portuguesa dedicada (leak.pt, adclickgroup.com, briefing.pt) actualizou desde 13-16 Set. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 20 Set 2026: décima quinta sessão consecutiva sem caso de primeira mão, e um alerta sobre o próprio método de pesquisa desta rotina:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. Um achado exige nota à parte: um artigo do leak.pt voltou a aparecer numa pesquisa via `WebSearch`, mas desta vez o resumo devolvido pela ferramenta afirma, em discurso indirecto, que "desde 31 Ago 2026 as empresas portuguesas podem criar conta directamente no Ads Manager" — o oposto do que este mesmo alerta registou como a leitura do leak.pt em 4, 6 e 13 Set (acesso só por agência, self-serve "a chegar nos próximos meses"). `WebFetch` directo a leak.pt continua bloqueado (`EGRESS_BLOCKED`) nesta sessão, como em todas desde 1 Set, por isso não foi possível confirmar se o artigo mudou de facto ou se o resumo é um artefacto da camada de sumarização do `WebSearch` (o mesmo risco já identificado a 9 Set com o URL "ads.openai.com/pt-PT" do soku.ai). Tratado como não fiável e não incorporado, pelo mesmo critério de sempre: um resumo de motor de pesquisa não é uma citação directa da fonte. Nenhuma fonte portuguesa dedicada tem actualização confirmada por leitura directa desde 13-16 Set. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 22 Set 2026: décima sétima sessão consecutiva sem caso de primeira mão, a Discovery Hotel Management ganha artigo próprio mas a via de compra continua por dizer:** pesquisa dirigida de hoje encontrou um artigo dedicado do Marketeer sobre a Discovery Hotel Management (DHM, cinco hotéis) e a sua campanha no ChatGPT Ads: deixa de ser só o nome tentativo, sem via de compra, registado ontem. `WebFetch` directo ao marketeer.sapo.pt continua bloqueado (`EGRESS_BLOCKED`) nesta sessão, e o resumo devolvido pelo `WebSearch` não diz se a DHM comprou por agência ou por self-serve: continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. Um achado à parte, fora de Portugal: a xAI lançou o Grok 4.7 a 21 Set 2026 (ver entrada do dia), sem ligação a este alerta. Cosmo5 continua sem activação PT concluída. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 23 Set 2026: décima oitava sessão consecutiva sem caso de primeira mão, e a mesma alegação suspeita ("/pt-PT") voltou a aparecer:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. leak.pt, adclickgroup.com e o mesmo lote de sites promocionais portugueses (Infinidata, Let's Make It Digital) repetiram, sem caso real descrito, a alegação já conhecida de que "desde 31 Ago 2026 qualquer empresa registada em Portugal pode criar conta em ads.openai.com/pt-PT sem aprovação de agência" — o mesmo padrão de fabricação de URL já sinalizado a 9 e 20 Set, tratado da mesma forma: não fiável, não incorporado. O canal de compra da Discovery Hotel Management (agência ou self-serve) continua por especificar. Nenhuma fonte portuguesa dedicada actualizou desde 13-16 Set. `WebFetch` directo a help.openai.com, ads.openai.com, leak.pt e adclickgroup.com continua bloqueado (`EGRESS_BLOCKED`). Sem ligação a este alerta: hoje trouxe lançamentos de modelo (Claude Opus 5.5, GPT-6 Sol/Luna, ver entrada do dia), nenhum deles toca a questão do self-serve em Portugal. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 21 Set 2026: décima sexta sessão consecutiva sem caso de primeira mão, um nome tentativo mas não confirmado:** pesquisa dirigida de hoje (três agentes de research dedicados) não encontrou nenhum caso confirmado em primeira mão de nenhum dos dois lados. Um resumo de pesquisa nomeou a **Discovery Hotel Management** (DHM, cinco hotéis) como uma "primeira experiência" com anúncios no ChatGPT, mas sem via de compra especificada (agência ou self-serve) e sem citação directa da fonte original: tratado como não fiável até se confirmar, pelo mesmo critério já aplicado a achados equivalentes em sessões anteriores. A Cosmo5 continua sem activação portuguesa concluída (dez clientes activos apenas em Espanha: Orange, Santalucía, Fotocasa), Portugal ainda "a preparar". Um achado à parte, contraditório com o que esta rotina tinha registado como baseline: um resumo de pesquisa afirmou hoje que o "Buy it in ChatGPT" (Instant Checkout) foi "abandonado silenciosamente em Março de 2026" a favor de um modelo de "Product Discovery" (isto contradiz directamente o estado registado desde 18 Ago 2026, checkout US-only mas activo); sem confirmação por fonte primária, tratado como possível artefacto de sumarização e não incorporado no watch de comércio agêntico. `WebFetch` directo a help.openai.com, leak.pt, adclickgroup.com e briefing.pt continua bloqueado (`EGRESS_BLOCKED`), o mesmo padrão desde 1 Set. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 24 Set 2026: décima nona sessão consecutiva sem caso de primeira mão, dois dados novos puxam para "ainda fechado" sem a confirmar:** pesquisa dirigida de hoje (dois agentes de research dedicados) não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. Dois achados: (1) imprensa de publicidade espanhola (El Publicista, Periódico de la Publicidad, ControlPublicidad, ~17 Set 2026) descreve explicitamente a fase inicial do rollout do ChatGPT Ads como acesso só através de parceiros de agência e tecnologia da OpenAI "durante várias semanas": é a primeira vez que imprensa de publicidade profissional (não um blogue promocional PT) descreve o mesmo padrão "ainda fechado" já registado neste alerta desde 4 Set, o que reforça essa leitura sem a confirmar por caso real; (2) a Cosmo5 (parceira alfa designada pela OpenAI para Portugal e Espanha) é agora descrita com dez clientes activos em Espanha **e França** (não só Espanha, como registado a 19 Set), continuando sem nenhuma activação portuguesa concluída. Em paralelo, por um canal diferente do registo directo: a app "ChatGPT Ads" para lojas Shopify (lançada 16 Set 2026 nos EUA) tinha expansão internacional anunciada a começar hoje, cobrindo em princípio os 31 mercados europeus onde os anúncios já correm, incl. Portugal — mas é um canal gerido pela Shopify/agências de e-commerce, não confirma nem infirma o estado do registo directo em ads.openai.com, e não há confirmação independente de que o rollout arrancou no dia anunciado (`WebFetch` a openai.com continua bloqueado). Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 25 Set 2026: vigésima sessão consecutiva sem caso de primeira mão de nenhum dos dois lados, mas o dado mais próximo de uma fonte oficial até agora pesa para "ainda fechado":** `WebFetch` directo a help.openai.com/en/articles/20001245-ads-manager-availability e a ads.openai.com devolveu **403 Forbidden** nesta sessão, o mesmo padrão desde 1 Set. Um guia de terceiros (contexthints.com, datado 4 Set 2026) foi lido hoje por `WebFetch` directo, não por resumo de motor de busca, e cita o texto literal da página de disponibilidade da OpenAI: lista apenas **9 países com criação de conta e billing activos** — EUA, Reino Unido, Canadá, Austrália, Nova Zelândia, Japão, Coreia, Brasil e México — sublinhando explicitamente que "a region being named is not the same as your country being live", com a Europa/Índia/MENA descritas apenas como "select countries" onde os anúncios aparecem, sem que isso implique registo aberto. Portugal não consta da lista de 9. É a citação mais próxima de uma fonte oficial (via texto reproduzido por um terceiro, não a página em si) que esta rotina conseguiu obter desde 1 Set, e pesa para o lado "ainda fechado" — mas continua a não ser um caso de primeira mão de conta PT a testar o registo, e a fonte é de 4 Set, não de hoje. `WebFetch` directo a briefing.pt confirma o mesmo texto já conhecido sobre a Cosmo5 (27 Ago 2026: "a preparar uma primeira ativação para um cliente nacional"), sem actualização própria há um mês: a fonte mais citada do lado "ainda fechado" está parada. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 26 Set 2026: vigésima primeira sessão consecutiva sem caso de primeira mão, mas uma segunda fonte lida por `WebFetch` directo converge com a de ontem:** pesquisa dirigida de hoje (dois agentes de research dedicados) não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados, nem actualização de nenhuma fonte portuguesa dedicada (leak.pt, briefing.pt, adclickgroup.com, marketeer.sapo.pt) datada de 24 a 26 Set. Um achado reforça, sem confirmar, o lado "ainda fechado": o adclickgroup.com (20 Ago 2026, lido por `WebFetch` directo, não resumo de motor de busca) descreve a mesma lista curta de países com self-serve activo já vista ontem via contexthints.com (EUA, Canadá, Reino Unido, Austrália, Nova Zelândia, Japão, Coreia, Brasil, México parcial), com Portugal fora dela, e diz explicitamente que o acesso em Portugal continua "via a equipa Ads Solutions da OpenAI e agências", self-serve apenas "prometido para o final do Verão" à data do artigo. São agora duas fontes distintas, lidas por fetch directo em dias diferentes (4 Set via contexthints.com, 20 Ago via adclickgroup.com), a descrever a mesma lista sem Portugal: mais consistente do que qualquer achado anterior, mas nenhuma delas é um caso de primeira mão de conta PT a testar o registo. `WebFetch` directo a help.openai.com e a ads.openai.com continua a devolver 403 Forbidden. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

**Actualização 28 Set 2026: vigésima terceira sessão consecutiva sem caso de primeira mão, e uma fonte fica indisponível em vez de bloqueada:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. `WebFetch` direto a help.openai.com/en/articles/20001245-ads-manager-availability e a ads.openai.com continua a devolver 403 Forbidden, o mesmo padrão desde 1 Set. `WebFetch` direto a leak.pt devolveu hoje **503 Service Unavailable**, a primeira vez que esta fonte falha por indisponibilidade do site em vez de bloqueio (403/`EGRESS_BLOCKED`); não muda a leitura, já que a fonte não tinha atualização própria desde 13-16 Set de qualquer forma. `WebFetch` direto a adclickgroup.com repetiu o mesmo artigo de 20 Ago já lido nas últimas sessões; `WebFetch` direto a briefing.pt não encontrou nenhum artigo novo sobre a Cosmo5 ou ChatGPT Ads através de 25 Set. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. Vigésima terceira sessão consecutiva sem esse dado: o retorno de mais uma ronda idêntica de research indireta continua a decrescer, sem via própria para a fechar. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set 2026.

**Actualização 27 Set 2026: vigésima segunda sessão consecutiva sem caso de primeira mão, e o próprio blog da OpenAI junta-se à lista de páginas inacessíveis a esta sessão:** pesquisa dirigida de hoje não encontrou nenhum caso novo em primeira mão de nenhum dos dois lados. `WebSearch` devolveu como resultados de topo duas páginas que parecem ser a fonte primária do lado "aberto" (`openai.com/index/chatgpt-ads-expands-across-europe/` e `openai.com/index/new-ways-to-buy-chatgpt-ads/`), mas `WebFetch` directo às duas devolveu **403 Forbidden**, o mesmo padrão de help.openai.com e ads.openai.com desde 1 Set: não foi possível ler o texto oficial para confirmar se nomeia Portugal explicitamente ou fala apenas de "regiões", a mesma distinção que já derrubou uma leitura anterior (ver nota de 20 Ago 2026). `WebFetch` directo a adclickgroup.com hoje devolveu exactamente o mesmo texto já lido ontem (mesmo artigo de 20 Ago, sem actualização própria), confirmando que essa fonte não está a mudar dia a dia. Nenhuma fonte portuguesa dedicada (leak.pt, briefing.pt, marketeer.sapo.pt) actualizou hoje. Um achado de manutenção, não do watch Portugal: verificação directa em platform.claude.com/docs/en/models/opus-5-5/overview (`WebFetch` bem sucedido) confirma que a página oficial do Claude Opus 5.5 não afirma, em lado nenhum, que o modelo é default no Claude Code ou no claude.ai, apesar de uma ronda adicional de agregadores (9to5Mac, Latent.Space/AINews, ccleaks.com, deepseekartifacts.com, Julian Goldie, AI Profit Boardroom) repetir essa alegação: é a primeira vez que esta rotina confirma por leitura directa da fonte, e não apenas por ausência de corroboração, que o claim de default não tem base na documentação da própria Anthropic. Continua sem existir, de nenhum dos dois lados, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com, ou a ser bloqueada nele. O alerta mantém-se aberto, sem prazo novo, no mesmo estado de decisão do founder registado a 8 Set.

## 🚨 ALERTA FUNDADOR: Cloudflare passa a bloquear por omissão crawlers de treino/agente em páginas com anúncios, desde hoje (15 Set 2026)

**O que aconteceu:** a Cloudflare confirma (anúncio de Jul 2026, a entrar em vigor amanhã) que domínios novos, clientes novos e todos os clientes existentes no tier Free passam a ter os crawlers de categoria Training e Agent bloqueados por omissão em qualquer página com anúncios; os crawlers de categoria Search continuam permitidos por omissão. Um crawler multi-função (Googlebot, Bingbot, Applebot) fica bloqueado também se o Training for bloqueado. Não foi possível ler blog.cloudflare.com directamente nesta sessão (`WebFetch` bloqueado), mas a leitura está corroborada por 9+ fontes independentes sem nenhuma a contradizer, incl. TechCrunch e Engadget, que cobriram o anúncio original em Jul 2026.
**Porque nos importa:** isto muda o que um `robots.txt` permissivo garante: um cliente atrás da Cloudflare, no tier Free ou num domínio criado depois de amanhã, com anúncios na página, pode ver os seus crawlers de IA bloqueados na camada de CDN mesmo com o `robots.txt` a autorizar tudo. É uma alteração de metodologia de auditoria (registada hoje em `methodology-changelog.md` e aplicada em `references/frameworks.md`; a prosa em `SKILL.md` § Audit workflow fica pendente de uma sessão com mandato para a editar directamente, ver nota abaixo), e pode já estar a afectar clientes correntes que estejam nestas condições.
**Jogada recomendada:** para qualquer cliente activo cujo DNS/CDN seja Cloudflare, verificar hoje ou amanhã a definição em Security → Bots → AI Crawl Control (permitir explicitamente Training/Agent se a intenção for continuar visível em ChatGPT/Claude/Perplexity); a janela de opt-out fecha amanhã.
**Prazo:** 15 Set 2026 (a janela de opt-out fechou hoje; a partir de agora a mudança já se aplica aos clientes elegíveis).

**Actualização 15 Set 2026: a data chega, a mudança entra em vigor, sem confirmação de impacto real ainda:** pesquisa dirigida hoje (`WebFetch` a blog.cloudflare.com continua bloqueado, `EGRESS_BLOCKED`) encontrou uma nova vaga de artigos técnicos publicados precisamente hoje (chudi.dev, novaproxy.io, royalplugins.com, hosting.com, pressbot.io, lovedby.ai, theaiinsider.tech, artificialintelligenceherald.com), todos a confirmar, nenhum a contradizer, a mesma mecânica já registada: desde hoje, domínios novos, clientes novos e todos os clientes existentes no tier Free têm Training e Agent bloqueados por omissão em páginas com anúncios; clientes pagos com definições já configuradas não mudam automaticamente. **Sem confirmação de impacto real**: nenhum relato datado de hoje de um site a perder citações ou acesso de crawler por causa desta mudança especificamente, nem declaração de Google, Bing, OpenAI ou Anthropic sobre os seus próprios crawlers em resposta a ela. Nota de precisão: pesquisa de hoje encontrou artigos (remoteworkeurope.eu, playwire.com) que descrevem um toggle Cloudflare mais antigo e distinto, "Block AI bots", por omissão em domínios novos desde Jul 2025, sem condição de anúncios/tier: não é a mudança de categoria Training/Agent em páginas com anúncios de hoje, e os dois não devem confundir-se (ver `references/frameworks.md` §2, nota adicionada hoje). **Recomendação ao founder**: como o prazo de acção (verificar clientes Cloudflare antes do corte) já não tem janela por cumprir, este alerta pode ser considerado cumprido e fechado; o acompanhamento contínuo (checar AI Crawl Control em qualquer cliente novo/Free na Cloudflare) passa a fazer parte do fluxo de auditoria já actualizado, não precisa de ficar como alerta activo. Fica à decisão do founder remover o bloco.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-30

Radar LLM/IA: a OpenAI apresentou na DevDay (29 Set) o **GPT-6.1 Sol** (`gpt-6.1-sol`): $2/$10 por milhão de tokens de entrada/saída, contexto 1.050.000, saída máx. 128.000, corte de conhecimento 30 Abr 2026, com web search e file search na API ([developers.openai.com](https://developers.openai.com/api/docs/models/gpt-6.1-sol), lido diretamente). Também nova camada de velocidade "Ultrafast" e um plano ChatGPT Pro 500 ($500/mês); o Pro 200 passa a incluir metade do uso de Work e Codex a partir de 30 Out ([The Next Web](https://thenextweb.com/news/openai-devday-pro-200-usage-cut-pro-500-plan), secundária). Sem mudança de preço nos restantes fornecedores.

GEO/AEO: o Google lançou globalmente, para todos os utilizadores, a funcionalidade de monitorização no AI Mode (antes só Pro/Ultra) e testa cartões de citação no fundo das respostas dos AI Overviews em desktop ([SE Roundtable](https://www.seroundtable.com/recap-09-29-2026-42182.html), 29 Set). Nenhum anúncio de ads ou checkout no ChatGPT na DevDay encontrado nas fontes lidas.

SEO/Google: September 2026 Spam Update continua em rollout; a Google recorreu da decisão da Comissão Europeia sobre partilha de dados de pesquisa ao abrigo do DMA (mesma fonte).

Implicações: (1) GPT-6.1 Sol é awareness: o Tracker continua a medir `gpt-5.6-sol` até a OpenAI declarar default no Chat principal; rever quando isso acontecer. (2) Monitorização do AI Mode para todos: hoje, confirmar com um cliente ativo se a função aparece na conta e se serve de fonte gratuita de sinal para o relatório mensal. (3) Ads Manager PT: sem caso novo; a decisão do founder continua em aberto, sem prazo novo.

Passagem por motor feita (26 blocos, `meta:` atualizado); cortes de treino: passagem semanal é à segunda, mas o GPT-6.1 Sol foi verificado hoje por ser modelo novo.

Corrida completa.

## 2026-09-30

### 🔵 Anúncios oficiais

- **OpenAI: GPT-6.1 Sol**: [developers.openai.com](https://developers.openai.com/api/docs/models/gpt-6.1-sol) (lido diretamente, 30 Set 2026). $2/$10 por milhão de tokens (input em cache a 5% do preço; 2x/1,5x acima de 272K de input), contexto 1.050.000, saída 128.000, corte 30 Abr 2026, esforço de raciocínio até `max`, web search e computer use suportados. Anunciado na DevDay de 29 Set como "quase Astra" a cerca de 20% do preço.

### ⚙️ Mudanças nas plataformas

- **OpenAI: Ultrafast e planos ChatGPT**: [The Next Web](https://thenextweb.com/news/openai-devday-pro-200-usage-cut-pro-500-plan) e [Neowin](https://www.neowin.net/news/openai-unveils-500-chatgpt-pro-plan-decisions-api-and-major-codex-upgrades-at-devday-2026/) (secundárias; `openai.com` bloqueado a esta sessão). Pro 500 ($500/mês, único com Ultrafast, até 8x mais rápido no Codex); Pro 200 com metade do uso de Work/Codex a partir de 30 Out. "Dots" (agentes sempre ativos no ChatGPT) a chegar a Pro e Business Premium. Nada sobre pesquisa, ads ou comércio.
- **Google AI Mode: monitorização para todos**: [SE Roundtable](https://www.seroundtable.com/recap-09-29-2026-42182.html) (29 Set). A funcionalidade de monitorização deixa de ser exclusiva de Pro/Ultra. Teste de cartões de citação no fundo dos AI Overviews em desktop.
- **Ads Manager PT**: sem caso novo de primeira mão; ver alerta no topo do feed.
- **Bing AI Performance API, comércio agêntico (ACP/UCP), Cloudflare, AI ads na UE**: sem desenvolvimento novo confirmado por fonte primária.

### 💡 Implicações para destaque.ai

- GPT-6.1 Sol: awareness, sem jogada de pitch. Manter `gpt-5.6-sol` no Tracker até default confirmado; rever na próxima segunda (5 Out).
- Monitorização do AI Mode para todos: verificar hoje numa conta de cliente se está visível e avaliar como fonte complementar ao Tracker.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar.

### Passagem diária por motor

26 blocos revistos; `meta:` reescrita em todos (2026-09-30). Substância: `chatgpt` (DevDay sem nada sobre pesquisa, ads ou comércio), `google_ai_mode` e `google_aio` (monitorização global e teste de cartões).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão: sem leitura hoje.


## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-29

Radar LLM/IA: a Anthropic lançou o **Claude Sonnet 5.5** a 28 Set 2026 (`claude-sonnet-5-5`), o segundo modelo da família 5.5 em menos de uma semana, depois do Opus 5.5 (22 Set). Preço $2/$10 por milhão de tokens de entrada/saída, igual ao Sonnet 5; contexto 1M, saída máxima 128k, corte de conhecimento Jun 2026; Haiku 5.5 anunciado para "as próximas semanas". Confirmado por leitura direta da doc oficial ([platform.claude.com](https://platform.claude.com/docs/en/models/sonnet-5-5/overview)) e por [Gizmodo](https://gizmodo.com/anthropic-releases-its-second-new-ai-model-in-less-than-a-week-2000818514). Sem confirmação de default em claude.ai; `anthropic.com/news/claude-sonnet-5-5` devolveu 404 (a página de anúncio está em `anthropic.com/claude-sonnet-5-5`, não lida). Absorvido em `references/models.md` e `model_cutoffs.md`; mapping do Deck Builder `claude` inalterado.

GEO/AEO: sem mudança de mecânica confirmada em nenhum motor. AI Mode: a Google está a empurrar utilizadores para o AI Mode a partir dos AI Overviews e acrescentou cartões de ligação para histórias em desenvolvimento ([SE Roundtable, Webmaster Report de Set](https://www.seroundtable.com/sept-2026-google-webmaster-report-41979.html)); awareness. Ads Manager PT: sem caso novo de primeira mão; a OpenAI DevDay é hoje (29 Set), sem anúncio confirmado por fonte própria ainda. Bing Webmaster Tools AI Performance continua sem API ([Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5780844/bing-webmaster-tools-ai-performance-report-is-ther)).

SEO/Google: o September 2026 Spam Update (24 Set, até 2 semanas, o mais longo do ano) teve impacto forte no fim de semana de 25-27 Set e continua em rollout ([SE Roundtable](https://www.seroundtable.com/google-september-2026-spam-update-weekend-impact-42174.html), [status.search.google.com](https://status.search.google.com/incidents/XhUDXP7A67iHCD2kmbVu)).

Implicações:
- Spam update: rever hoje as quedas de tráfego dos clientes ativos desde 25 Set e não mexer em conteúdo antes de o rollout fechar (por volta de 8 Out).
- Sonnet 5.5: awareness; mantém-se o Sonnet 5 como modelo medido no Tracker até a Anthropic declarar um default novo em claude.ai; revisitar quando o Haiku 5.5 sair.
- DevDay de hoje: ler o resumo amanhã de manhã à procura de ads/checkout/protocolo de comércio e de qualquer mudança no ChatGPT Search.

Passagem por motor feita (26 blocos, `meta:` atualizado); cortes de treino: passagem semanal é à segunda, não hoje (linha nova do `claude-sonnet-5-5` registada por leitura direta da doc). Sem novidades de peso em Tier 2-5 além do já registado.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-28

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de API confirmada por fonte primária nas últimas 24-48h. GPT-6 Cyber continua sem anúncio próprio da OpenAI a um dia da DevDay (29 Set 2026).

GEO/AEO: achado de gap-recovery, nunca antes capturado por esta rotina: a Google está a testar um piloto "AI Contribution" (via Search Console, descrito com mais detalhe a 17 Set 2026 por SE Roundtable/9to5Google/Search Engine Land) que paga a publishers convidados quando o conteúdo molda materialmente uma resposta de AI Overviews, AI Mode ou Gemini, distinto de citação ou clique; absorvido em `references/frameworks.md` §5. Search Console ganhou também um relatório de performance de pesquisa multimodal (24 Set, confirmado por leitura direta de developers.google.com/search/blog), tangencial e não específico de IA. Ads Manager PT chega à vigésima terceira sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; leak.pt ficou indisponível (503) pela primeira vez nesta rotina, sem mudar a leitura.

SEO/Google: o September 2026 Spam Update continua em rollout (dia 4 de até 2 semanas, iniciado 24 Set), sem mudança de estado em status.search.google.com. Sem novo core update nem paper académico novo confirmado na janela de 24-48h.

Implicações:
- AI Contribution pilot da Google: awareness para já (piloto por convite, sem publisher PT confirmado); revisitar se abrir a mais sites ou um cliente relatar participação.
- Ads Manager PT: sem jogada nova hoje, o estado mantém-se "aguardar verificação humana", ver alerta acima.
- Sem jogada nova de conteúdo ou pitch hoje; watches de comércio agêntico e Bing Webmaster Tools AI Performance API sem novidade.

Sem novidades de peso em Tier 2-5 (Ahrefs, SEJ, SEL, Profound, Otterly, Peec, X, HN, Reddit) além do já registado.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-27

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de API confirmada por fonte primária nas últimas 24-48h. Verificação directa em platform.claude.com/docs (`WebFetch` bem sucedido) confirma que a página oficial do Claude Opus 5.5 não afirma ser default no Claude Code ou no claude.ai, apesar de mais agregadores (9to5Mac, Latent.Space/AINews, ccleaks.com) repetirem essa alegação: mantido não incorporado, agora com verificação directa da fonte, não só ausência de corroboração. O GPT-6 Cyber continua rumor não confirmado por fonte própria da OpenAI, com mais cobertura pré-DevDay (29 Set: OODAloop, Fortune, Gizmodo, KuCoin).

GEO/AEO: sem mudança de mecânica confirmada em nenhum motor hoje. O Ads Manager PT chega à vigésima segunda sessão consecutiva sem caso de primeira mão de nenhum dos dois lados: duas páginas do próprio blog da OpenAI que o `WebSearch` aponta como a fonte primária do lado "aberto" continuam inacessíveis a esta sessão (403 Forbidden), e a fonte lida ontem por `WebFetch` directo (adclickgroup.com) devolveu hoje exactamente o mesmo texto, sem actualização própria.

SEO/Google: o September 2026 Spam Update continua em rollout (dia 3 de até 2 semanas, iniciado 24 Set), sem mudança de estado nem detalhe técnico novo. Sem novo core update nem paper académico novo confirmado na janela de 24-48h.

Implicações:
- Ads Manager PT: sem jogada nova, o estado mantém-se "aguardar verificação humana", ver alerta acima.
- Claude Opus 5.5: continuar a dizer a clientes cujo motor prioritário é o Claude que o modelo por omissão medido é o Claude Sonnet 5, não o Opus 5.5, até a Anthropic confirmar um default novo por fonte própria; revisitar se aparecer essa confirmação.
- Sem jogada nova de conteúdo ou pitch hoje; watches de comércio agêntico e Bing Webmaster Tools AI Performance API sem novidade.

Sem novidades de peso em Tier 2-5 (Ahrefs, SEJ, SEL, Profound, Otterly, Peec, X, HN, Reddit) além do já registado.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-26

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de API confirmada por fonte primária nas últimas 24-48h. Nota de vigilância, não confirmada: a Fortune (via US News, 24 Set) noticia que a OpenAI poderá pré-anunciar um "GPT-6 Cyber" nos próximos dias, possivelmente na DevDay de 29 Set: tratado como rumor, não incorporado em `models.md`. O Claude Opus 5.5 continua sem confirmação de default em produtos Anthropic por fonte primária ou imprensa Tier 1/2 (mesmo critério dos últimos dias).

GEO/AEO: a Google actualizou a documentação do schema `VideoObject` (propriedade `creator`, `interactionStatistic`) e a Microsoft está a testar a etiqueta "AI Mode" a substituir "Copilot" nos separadores de pesquisa do Bing, ambos confirmados por leitura directa do SE Roundtable (25 Set). O Ads Manager PT chega à vigésima primeira sessão consecutiva sem caso de primeira mão: uma segunda fonte portuguesa lida por fetch directo (adclickgroup.com) converge com a de ontem (contexthints.com) na mesma lista restrita de países sem Portugal.

SEO/Google: o September 2026 Spam Update continua em rollout (~2 semanas, iniciado 24 Set), sem mudança de estado hoje. Sem novo core update nem paper académico novo verificado na janela de 24-48h.

Implicações:
- Schema `VideoObject` `creator`: awareness técnico para clientes com inventário de vídeo (cursos, webinars, YouTube embutido); adicionar na próxima ronda de correções técnicas, sem prazo urgente.
- Bing "AI Mode": vigiar se o rebrand vier acompanhado de mudança de mecânica de retrieval; sem jogada esta semana.
- Ads Manager PT: sem jogada nova, o estado mantém-se "aguardar verificação humana", ver alerta acima.

Sem novidades de peso em Tier 2-5 (Ahrefs, SEJ, SEL, Profound, Otterly, Peec, X, HN, Reddit) além do já registado.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-25

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de API confirmada por fonte primária nas últimas 24-48h. Um achado de manutenção interna, não de notícia: confirmámos directamente em platform.claude.com que o **Claude Sonnet 5** (o modelo que o Tracker chama) tem corte de treino em **Janeiro de 2026** — a célula em `model_cutoffs.md` passa de "por confirmar" a uma data real; é a primeira vez que o Tracker pode dizer a um cliente, com fonte primária, até quando o Claude "sabe" coisas sem pesquisar.

GEO/AEO: um paper (arXiv:2609.23053, 19 Set) mostra que cerca de 1 em cada 7 citações geradas por RAG é "post-racionalizada" — o modelo escreve a resposta primeiro e cola uma citação plausível depois, sem que treino RLVR reduza a taxa. Não muda o que recomendamos, mas é uma ressalva útil: uma citação ao lado do nome de um cliente não prova que o modelo verificou aquela página antes de escrever.

SEO/Google: a Google iniciou o **September 2026 Spam Update** a 24 Set (09:15 PDT), o quarto spam update confirmado do ano, com rollout estimado até 2 semanas e sem detalhe técnico divulgado do que muda. O alerta do Ads Manager do ChatGPT em Portugal continua sem resolução (vigésima sessão): hoje o dado mais próximo de uma fonte oficial (um guia de terceiros citando o texto da OpenAI, só 9 países com conta activa, Portugal fora) pesa para "ainda fechado", sem confirmar.

Implicações:
- Actualizar a linguagem de auditoria para clientes cujo motor-alvo é o Claude: dizer "o Claude Sonnet 5 sabe até Janeiro de 2026" em vez de "por confirmar" — jogada para a próxima auditoria agendada, sem prazo urgente.
- Clientes com quedas de ranking nas próximas duas semanas (até ~8 Out) devem ser lidos à luz do September Spam Update antes de se diagnosticar um problema técnico próprio — sinalizar isto na próxima ronda de relatórios semanais.
- Ads Manager PT: sem jogada nova hoje, o estado mantém-se "aguardar verificação humana", ver alerta acima.

Sem novidades de peso em Tier 2-5 (Ahrefs, SEJ, SEL, Profound, Otterly, Peec, X, HN, Reddit) além do já registado.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-24

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada por fonte primária hoje. O Claude Opus 5.5 (lançado ontem) continua sem confirmação de default em claude.ai/Claude Code pela própria Anthropic; uma nova ronda de agregadores (Latent.Space/AINews, ccleaks.com) repete o claim de default sem elevar a fonte a Tier 1/2, mantido não incorporado, mesmo critério de ontem. Um sinal de preço não confirmado: a Google terá graduado o Gemini 3.x Flash de preview para standard, tabela fixa $0,75/$3,75 por milhão de tokens até 31 Dez 2026, só via um agregador único, sem leitura directa de ai.google.dev: tratado como watch, não incorporado em `models.md`.

GEO/AEO/AI ads: Ads Manager PT chega à décima nona sessão consecutiva sem caso de primeira mão; imprensa de publicidade espanhola reforça, sem confirmar, a leitura "ainda fechado"; a app ChatGPT Ads para Shopify tem expansão europeia anunciada para hoje, canal diferente do registo directo. Achado de substância no watch de AI ads: um estudo da Comscore (Q2 2026 AI Intelligence Report, 22 Set) mede a saturação publicitária no ChatGPT por categoria: anúncios em 47% das conversas sobre jogos/consolas em Jun 2026 (3% em Mar), 24% em brinquedos/hobbies (5% em Mar), 22% em livros/música/vídeo (9% em Mar); absorvido em `references/ai_ads.md`. Passagem diária pelos 26 blocos feita.

SEO/Google: o núcleo update de Agosto terminou o rollout a 21 Set (26 dias); sem novo núcleo update de Setembro. O mesmo relatório Comscore mede as AI Overviews em 39,4% das pesquisas desktop dos EUA em Jun 2026 (25,8% em Jul 2025); absorvido em `references/frameworks.md`. Um paper académico novo relevante: CITECHOICE (arXiv:2609.15164, 14 Set), evidência causal de que a apresentação estruturada de uma fonte concentra o crédito de citação em pesquisa agêntica, mesmo sem aumentar o total de citações; absorvido em `references/frameworks.md` §5.

Implicações: (1) sem jogada nova de modelo/pitch hoje, awareness apenas; (2) o crescimento de anúncios no ChatGPT por categoria é awareness reforçado para o watch de AI ads em Portugal, sem acção nova esta semana; (3) o CITECHOICE reforça com evidência causal o conselho já dado em vários blocos de `engine_playbooks.md` (estruturar em passos, nomear a marca na passagem citável): sem mudança de texto nos playbooks hoje, apenas reforço da doutrina em `frameworks.md`.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-23

Radar LLM/IA: dia denso de lançamentos. A Anthropic lançou o Claude Opus 5.5 (22 Set, leitura directa de platform.claude.com/docs e anthropic.com/claude-opus-5-5): 20% mais barato que o Opus 5 ($4/$20 vs $5/$25), corte de treino Jun 2026, sem confirmação oficial de que substitui o Opus 5 como default em algum produto (um claim de default no Claude Code/Cowork só em dois blogs de baixa fiabilidade, não incorporado). No mesmo dia a OpenAI lançou o GPT-6 Sol e o GPT-6 Luna (geração seguinte do Sol/Luna, distinto do GPT-6 Astra de 3 Set): disponíveis em ChatGPT Work/Codex, ainda não no Chat principal, com corte de preço de 50%+ simultâneo com a subida de geração ($2/$10 e $0,10/$0,50). A OpenAI anunciou também o fim do GPT-5.5 a 14 Out 2026. Nenhum dos lançamentos muda o mapping do Deck Builder (nenhum confirmado como default onde o Tracker mede). `references/models.md` actualizado (tabelas dos dois vendors + Token prices).

GEO/AEO/AI ads: Ads Manager PT chega à décima oitava sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; a alegação suspeita do URL "/pt-PT" reapareceu numa fonte portuguesa, tratada como não fiável (mesmo critério de 9 e 20 Set). Passagem diária pelos 26 blocos feita; sem mudança de mecânica confirmada em nenhum motor além do já registado para `claude` e `chatgpt`.

SEO/Google: sem núcleo update confirmado na janela. Schema.org v30.1 (16 Set) finalmente com detalhe de changelog: remoção de coerção implícita de `@type` no contexto JSON-LD para 126 termos (não é nova vocabulário, é correcção de tipagem); absorvido em `references/frameworks.md` §3 como watch, sem confirmação de quebra real ainda. Sem paper académico novo verificado nas últimas 24-48h.

Implicações: (1) Opus 5.5 e GPT-6 Sol/Luna são awareness para o Radar, sem jogada de pitch até haver confirmação de default num produto que o Tracker mede; (2) watch de AI ads em Portugal sem acção nova; (3) Schema.org v30.1 é watch técnico, não muda auditoria hoje: revisitar se aparecer um relato de quebra real de parsing.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-22

Radar LLM/IA: a xAI lançou o Grok 4.7 (21 Set 2026), novo modelo topo de gama para código e trabalho agêntico, mesmo preço do Grok 4.6 ($2/$6 por milhão de tokens), contexto alargado para 500K; disponível já na API, no Cursor/Grok Build e em rollout faseado no GitHub Copilot. Não confirmado se é já o modelo por omissão em grok.com (o que o Tracker mede): `references/models.md` actualizado com a linha e o preço, mapping do Deck Builder mantido em `grok-4.3` até se confirmar. Sem outra mudança de preço, lançamento ou deprecação em ChatGPT, Claude, Gemini, DeepSeek ou Mistral face ao estado já registado.

GEO/AEO/AI ads: Ads Manager PT chega à décima sétima sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; a Discovery Hotel Management ganhou artigo dedicado no Marketeer, mas sem via de compra especificada. Passagem diária pelos 26 blocos feita; sem mudança de mecânica confirmada em nenhum motor além do já registado para `grok` e `chatgpt`.

SEO/Google: sem núcleo update confirmado na janela. Sem paper académico novo verificado nas últimas 24-48h.

Implicações: (1) Grok 4.7 é awareness, sem jogada de pitch até se confirmar o default real em grok.com; (2) watch de AI ads em Portugal sem acção nova; (3) sem absorção pendente hoje (news-feed com 58/60 headers antes desta entrada).

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-21

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, Grok, DeepSeek ou Mistral face ao estado já registado. Fora do âmbito GEO/AEO mas com nota de segurança operacional: uma vulnerabilidade RCE zero-click ("Plugin4Shell", divulgada 17-18 Set) afecta ferramentas de coding agents com plugins auto-actualizáveis, incl. Claude Code (já corrigido na versão 2.1.179) e OpenAI Codex (corrigido, bounty de $6.500); Google optou por não corrigir o Gemini CLI, a caminho de depreciação a favor do Antigravity; GitHub Copilot continua por corrigir. Não é um item GEO/AEO e não entra nas secções abaixo, mas é relevante à ferramenta com que esta própria rotina corre: sem acção necessária desta sessão, Claude Code já está corrigido.

GEO/AEO/AI ads: Ads Manager PT chega à décima sexta sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; único achado é um nome tentativo (Discovery Hotel Management) sem via de compra confirmada, não incorporado como caso. Passagem diária pelos 26 blocos feita; único achado de substância é o teste do Google "Dive deeper" no Discover (18 Set, confirmado pela VP Robby Stein): troca o artigo/vídeo do publisher por um resumo de IA com cartões de fonte, a começar por vídeo, com sinais de expansão a artigos.

SEO/Google: sem núcleo update confirmado na janela. Schema.org lançou a versão 30.1 (16 Set, fora da janela estrita de 48h mas nunca antes capturada por esta rotina; a rever com detalhe do changelog numa próxima sessão). Um paper novo sobre RAG (arXiv:2609.14245, submetido 13 Set) mede um trade-off entre compressão de contexto e exactidão de atribuição de citações: absorvido em `references/frameworks.md` §5.

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) o teste do Discover é awareness para clientes dependentes de tráfego de referência do Discover: se confirmar expansão a cartões de artigo, é a mesma lógica de substituição do clique directo já vista nas AI Overviews: vigiar na próxima passagem, sem acção esta semana; (3) watches de comércio agêntico e API do Bing Webmaster Tools sem novidade; alerta Cloudflare aguarda decisão do founder.

Corrida completa.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-20

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, Grok, DeepSeek ou Mistral face ao estado já registado (GPT-6 Astra em rollout faseado desde 3 Set; Claude Fable/Mythos 5.1 desde 1 Set; DeepSeek-V4.1-Flash desde 10/14 Set; Grok 4.6 continua produção, Grok 4.8 continua só comunicação de fundador sem página oficial). Nenhuma das famílias mudou de default em nenhum produto AI search hoje.

GEO/AEO/AI ads: Ads Manager PT chega à décima quinta sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; único achado é um resumo do `WebSearch` sobre um artigo do leak.pt que contradiz leituras anteriores do mesmo artigo, tratado como artefacto de sumarização e não incorporado (ver alerta no topo do feed). Passagem diária pelos 26 blocos (13 motores, PT+EN) feita, nenhum com mudança de mecânica confirmada hoje.

SEO/Google: sem núcleo update de Setembro confirmado; sem mudança algorítmica confirmada na janela de 24-48h.

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) watch de AI ads em Portugal sem acção além de continuar a monitorizar; watches de comércio agêntico e API do Bing Webmaster Tools sem novidade; (3) sem absorção pendente hoje (news-feed com 56/60 headers, abaixo do limiar de truncate).

Corrida completa.

## 2026-09-28

### ⚙️ Mudanças nas plataformas

- **Google: piloto "AI Contribution" paga publishers quando o conteúdo molda uma resposta de IA, não quando é só citado** `[gap-recovery]`: [Search Engine Land](https://searchengineland.com/google-tests-paying-publishers-for-using-its-content-in-ai-mode-ai-overviews-and-gemini-488382), [9to5Google](https://9to5google.com/2026/09/17/google-ai-contribution-pilot-tests-paying-websites-when-theyre-used-in-ai-results/), [Search Engine Journal](https://www.searchenginejournal.com/google-tests-paying-publishers-for-ai-answers-via-search-console/589414/) (todos 17 Set 2026; achado hoje, 11 dias depois, nunca antes capturado por esta rotina, confirmado por grep antes de escrever). Piloto por convite, administrado via Search Console: mostra um valor mensal de ganhos a sites selecionados cujo conteúdo molda materialmente uma resposta de AI Overviews, AI Mode ou da app Gemini; citação ou link sozinho não qualifica para pagamento. Sem publisher PT confirmado como participante, sem valores de pagamento divulgados.
- **Google Search Console: novo relatório de performance de pesquisa multimodal** ([developers.google.com/search/blog](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc), 24 Set 2026, confirmado por leitura direta). Reporting dedicado a como o conteúdo se comporta quando aparece junto de imagens/vídeo nos resultados de pesquisa; a fonte não faz nenhuma ligação a AI Overviews ou AI Mode.
- **Ads Manager PT: vigésima terceira sessão consecutiva sem caso de primeira mão** (ver atualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): `WebFetch` direto a leak.pt devolveu hoje 503 Service Unavailable pela primeira vez nesta rotina (site indisponível, não bloqueio de proxy); help.openai.com e ads.openai.com continuam a devolver 403 Forbidden; adclickgroup.com e briefing.pt lidos diretamente, sem conteúdo novo.
- **Google: September 2026 Spam Update continua em rollout** (dia 4 de até 2 semanas, iniciado 24 Set 09:15 PDT), sem mudança de estado em status.search.google.com nem detalhe técnico novo divulgado.
- **Crawlers de IA, Bing Webmaster Tools AI Performance API, Cloudflare (crawlers de treino/agente), comércio agêntico (ACP/UCP), AI ads no Google Ads/Microsoft Advertising na UE, GPT-6 Cyber**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 💡 Implicações para destaque.ai

- Piloto "AI Contribution" da Google: awareness estratégico, sem jogada de pitch imediata (piloto fechado, por convite, sem cliente ou site PT conhecido como elegível). Ação: incluir na lista de perguntas para o próximo contacto com o rep Google de um cliente com Search Console ativo, sem prazo urgente; revisitar de imediato se o piloto abrir a candidaturas ou um site PT confirmar participação.
- Ads Manager PT: sem jogada nova hoje, o estado mantém-se "aguardar verificação humana", ver alerta acima.
- Relatório de performance multimodal no Search Console: awareness técnico apenas, sem ação esta semana.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (vigésima terceira sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-28). Blocos com nota de substância: `chatgpt` (PT+EN), com a passagem de hoje do watch Ads Manager PT (23ª sessão consecutiva, leak.pt indisponível pela primeira vez) e o GPT-6 Cyber ainda sem anúncio próprio a um dia da DevDay; `google_aio`, `google_ai_mode` e `gemini` (PT+EN), com o achado de gap-recovery do piloto "AI Contribution" da Google, que lista os três produtos como participantes. Os restantes dezoito blocos (`claude`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Ads Manager PT (ver alerta): `WebFetch` direto a help.openai.com e a ads.openai.com continua a devolver 403 Forbidden; leak.pt devolveu 503 pela primeira vez nesta rotina, sem alterar a leitura. Piloto "AI Contribution" da Google `[verificar de primeira mão]`: candidato a confirmar se algum cliente ou site PT é elegível, sem via de verificação nesta sessão (piloto fechado, apenas por convite).

## 2026-09-27

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: vigésima segunda sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): duas páginas do próprio blog da OpenAI que o `WebSearch` devolve como fonte primária do lado "aberto" (`openai.com/index/chatgpt-ads-expands-across-europe/`, `openai.com/index/new-ways-to-buy-chatgpt-ads/`) continuam bloqueadas a esta sessão (`WebFetch` → 403 Forbidden); a fonte lida ontem por `WebFetch` directo (adclickgroup.com) devolveu hoje o mesmo texto, sem actualização própria.
- **Claude Opus 5.5: verificação directa da fonte primária não confirma o claim de "default" que corre nos agregadores** (`WebFetch` bem sucedido a platform.claude.com/docs/en/models/opus-5-5/overview, 27 Set 2026): a página não tem nenhuma linha a dizer que o modelo é default no Claude Code ou no claude.ai, apesar de 9to5Mac, Latent.Space/AINews e ccleaks.com repetirem essa alegação; cutoff de treino confirmado de novo na mesma página, Jun 2026. Mantido não incorporado.
- **GPT-6 Cyber: mais cobertura pré-DevDay, continua sem anúncio próprio da OpenAI**: OODAloop, Fortune, Gizmodo, KuCoin e Manila Times (24-26 Set) descrevem um possível modelo dedicado a cibersegurança a ser mostrado na DevDay de 29 Set; sem página de modelo, blog post ou anúncio da própria OpenAI até hoje: tratado como rumor, não incorporado em `models.md`.
- **Google: September 2026 Spam Update continua em rollout** (dia 3 de até 2 semanas, iniciado 24 Set 09:15 PDT), sem mudança de estado em status.search.google.com nem detalhe técnico novo divulgado.
- **Crawlers de IA, Bing Webmaster Tools AI Performance API, Cloudflare (crawlers de treino/agente), comércio agêntico (ACP/UCP), AI ads no Google Ads/Microsoft Advertising na UE**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 💡 Implicações para destaque.ai

- Ads Manager PT: sem jogada nova hoje, o estado mantém-se "aguardar verificação humana", ver alerta acima.
- Claude Opus 5.5: manter a linguagem de auditoria em "Claude Sonnet 5 é o modelo por omissão medido" para clientes cujo motor prioritário é o Claude, e não referir o Opus 5.5 como default até a Anthropic o confirmar por fonte própria. Ação: aplicar já no próximo relatório a um cliente com esse motor prioritário, sem prazo urgente.
- GPT-6 Cyber: awareness apenas; revisitar assim que a DevDay (29 Set, terça-feira) trouxer o anúncio próprio da OpenAI, antes de decidir se muda alguma coisa no watch de segurança/GEO.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (vigésima segunda sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-27). Blocos com nota de substância: `chatgpt` (PT+EN), com a passagem de hoje do watch Ads Manager PT (22ª sessão) e o rumor GPT-6 Cyber; `claude` (PT+EN), com a verificação directa de platform.claude.com que não confirma o claim de default do Opus 5.5; `google_aio` (PT+EN), com a continuação do September Spam Update. Os restantes vinte e três blocos (`gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Ads Manager PT (ver alerta): tentativa de hoje de ler directamente as duas páginas do blog da OpenAI que o `WebSearch` aponta como fonte primária do lado "aberto" falhou (403 Forbidden); permanece pendente de acesso a browser autenticado. Claude Opus 5.5 default: verificado hoje por leitura directa da fonte primária (não apenas ausência de corroboração), resultado negativo, ver acima. Pendente de sessões anteriores: expansão internacional da app ChatGPT Ads para Shopify (23-24 Set), por confirmar por falta de acesso a browser autenticado nesta sessão.

## 2026-09-26

### ⚙️ Mudanças nas plataformas

- **Google: schema `VideoObject` ganha a propriedade `creator`**: [SE Roundtable](https://www.seroundtable.com/google-video-structured-data-creator-update-42162.html), 25 Set 2026, confirmado por leitura directa. Google acrescentou a propriedade `creator` e actualizou a documentação de `interactionStatistic` para o tipo `VideoObject`.
- **Bing testa a etiqueta "AI Mode" a substituir "Copilot" nos separadores de pesquisa**: [SE Roundtable](https://www.seroundtable.com/bing-ai-mode-search-tabs-42165.html), 25 Set 2026, confirmado por leitura directa. Teste de nome/interface; sem mudança de mecânica de retrieval divulgada.
- **Ads Manager PT: vigésima primeira sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): uma segunda fonte lida por `WebFetch` directo (adclickgroup.com, 20 Ago) descreve a mesma lista restrita de países com self-serve activo já vista ontem via contexthints.com, sem Portugal, pesando sem confirmar para "ainda fechado".
- **Crawlers de IA, Bing Webmaster Tools AI Performance API, Cloudflare (crawlers de treino/agente), comércio agêntico (ACP/UCP), AI ads no Google Ads/Microsoft Advertising na UE, September 2026 Spam Update**: sem desenvolvimento novo confirmado por fonte primária na janela além do já registado ontem.

### 💡 Implicações para destaque.ai

- Schema `VideoObject` `creator`: clientes com inventário de vídeo (cursos, webinars, YouTube embutido) devem adicionar a propriedade na próxima ronda de correções técnicas. Sem prazo urgente, entra na lista de itens da próxima auditoria agendada.
- Bing "AI Mode": ainda é teste de nome, sem mecânica nova a ensinar. Ação: revisitar `engine_playbooks.md` bloco `copilot_bing` se o rebrand vier acompanhado de mudança de retrieval; sem jogada esta semana.
- Ads Manager PT: sem jogada nova hoje, o estado mantém-se "aguardar verificação humana", ver alerta acima.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (vigésima primeira sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-26). Blocos com nota de substância: `chatgpt` (PT+EN), com a passagem de hoje do watch Ads Manager PT (21ª sessão, segunda fonte a convergir com a de ontem) e o rumor não confirmado do GPT-6 Cyber; `google_aio` (PT+EN), com a nota do schema `VideoObject`; `copilot_bing` (PT+EN), com o teste de etiqueta "AI Mode" do Bing. Os restantes vinte blocos (`claude`, `gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Sem candidato novo hoje. Pendentes de entradas anteriores: o Ads Manager PT (ver alerta) e a expansão internacional da app ChatGPT Ads para Shopify (23-24 Set), ambos por confirmar por falta de acesso a browser autenticado nesta sessão.

## 2026-09-25

### ⚙️ Mudanças nas plataformas

- **Google inicia o September 2026 Spam Update**: [status.search.google.com](https://status.search.google.com/incidents/XhUDXP7A67iHCD2kmbVu), iniciado 24 Set 2026 09:15 PDT. Quarto spam update global confirmado do ano (após Mar/Jun/Ago), afecta todas as línguas, rollout estimado até 2 semanas (mais longo que os anteriores); Google não divulgou detalhes técnicos do que foi alterado.
- **Google Search Console: relatório de performance de pesquisa multimodal**: [developers.google.com/search/blog](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc), Set 2026. O relatório de performance e o de funcionalidades de IA generativa passam a reportar pesquisa multimodal (texto+imagem, ex. pesquisa por câmara) como categoria própria.
- **Ads Manager PT: vigésima sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): um guia de terceiros lido por `WebFetch` directo cita o texto oficial da OpenAI listando só 9 países com conta/billing activos, Portugal fora dessa lista — pesa para "ainda fechado" sem confirmar.
- **Crawlers de IA, Bing Webmaster Tools AI Performance API, Cloudflare (crawlers de treino/agente), comércio agêntico (ACP/UCP), AI ads no Google Ads/Microsoft Advertising na UE**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 📄 Research académico

- **Attributable Post-Rationalization in RAG Citations: A Controlled Reproduction and an RLVR Comparison** — [arXiv:2609.23053](https://arxiv.org/abs/2609.23053) (submetido 19 Set 2026). Em perguntas baseadas na Wikipedia, cerca de 1 em cada 7 citações geradas por sistemas RAG é "unfaithful" (o modelo escreve a resposta primeiro e só depois anexa uma citação plausível); treino RLVR não reduz esta taxa, e num dos cortes de dados até piora ligeiramente face ao modelo base. Absorvido em `references/frameworks.md` §5.

### 💡 Implicações para destaque.ai

- Confirmámos directamente em platform.claude.com que o Claude Sonnet 5 (o modelo que o Tracker chama) tem corte de treino em Janeiro de 2026: `references/model_cutoffs.md` passa de "por confirmar" a uma data real. Ação: usar esta data já na próxima auditoria a um cliente cujo motor prioritário seja o Claude, em vez de "por confirmar".
- O September Spam Update (24 Set, ~2 semanas de rollout) é motivo para ler quedas de ranking dos próximos 15 dias com essa lente antes de as diagnosticar como problema técnico do cliente. Ação: sinalizar isto explicitamente na próxima ronda de relatórios semanais, até ~8 Out.
- O achado sobre citações RAG "post-racionalizadas" (1 em 7) é uma ressalva de linguagem, não uma mudança de metodologia: ao explicar a um cliente porque foi citado, evitar a implicação de que o modelo "verificou" a página; dizer apenas que foi citada. Sem prazo, aplica-se a partir de já nos textos de relatório.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (vigésima sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-25). Blocos com nota de substância: `chatgpt` (PT+EN), com a passagem de hoje do watch Ads Manager PT (20ª sessão, nova citação de terceiro do texto oficial da OpenAI); `google_aio`/`google_ai_mode` (PT+EN) só o bloco `google_aio` teve nota, com o arranque do September Spam Update. Os restantes vinte e dois blocos (`claude`, `gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Sem candidato novo hoje. Pendentes de entradas anteriores: o Ads Manager PT (ver alerta) e a expansão internacional da app ChatGPT Ads para Shopify (23-24 Set), ambos por confirmar por falta de acesso a browser autenticado nesta sessão.

## 2026-09-24

### 📊 Estudos & dados

- **Comscore Q2 2026 AI Intelligence Report**: publicado 22 Set 2026 via GlobeNewswire (comscore.com/pt, ir.comscore.com), corroborado por Digiday, Search Engine Journal e Tubefilter; `WebFetch` a comscore.com/globenewswire.com não tentado directamente nesta sessão, achado via `WebSearch` com múltiplas fontes secundárias convergentes. A fatia do ChatGPT no volume de prompts de IA caiu de 70% (Jan 2026) para 50% (Jun 2026); a do Gemini subiu de 17% para 30%; a do Claude subiu de 2% para 11%. As AI Overviews da Google apareceram em 39,4% das pesquisas desktop dos EUA em Jun 2026 (25,8% em Jul 2025). O uso de assistentes de IA chegou a 35% dos utilizadores desktop e 29% dos móveis nos EUA em Jun 2026 (25%/12% em Jan 2025), com o crescimento móvel (25 pp) já a ultrapassar o desktop (12 pp) desde o início de 2025. O ChatGPT registou 168M de conversas desktop em Jun 2026, com visitação multiplataforma a subir de 59M para 99M num ano.
- **Saturação de anúncios no ChatGPT por categoria**: Search Engine Journal (Matt G. Southern, 23 Set 2026), dados da mesma Comscore Q2 2026. Anúncios apareceram em 47% das conversas sobre vídeojogos/consolas em Jun 2026, contra 3% em Mar 2026; brinquedos/hobbies subiu de 5% para 24%; livros/música/vídeo subiu de 9% para 22%. Amostra: actividade de PC nos EUA medida pela Comscore.

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima nona sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): imprensa de publicidade espanhola reforça, sem confirmar, a leitura "ainda fechado"; a Cosmo5 tem agora dez clientes activos em Espanha e França, ainda sem activação PT.
- **ChatGPT Ads: app para Shopify com expansão internacional anunciada para hoje**: a app "ChatGPT Ads" para lojas Shopify, lançada 16 Set 2026 nos EUA, tinha expansão para outros mercados ChatGPT Ads (os 31 mercados europeus, incl. Portugal) anunciada a começar 23-24 Set 2026; canal de compra diferente do registo directo em ads.openai.com (via Shopify/agências de e-commerce), sem confirmação independente de que arrancou no dia anunciado. `[verificar de primeira mão]` se e quando houver acesso a uma loja Shopify com sede em Portugal.
- **Google: núcleo update de Agosto termina o rollout a 21 Set 2026** (26 dias de duração, desde 26 Ago): sem novo núcleo update de Setembro anunciado ou em curso até à data.
- **Crawlers de IA**: um relato sobre mudanças na documentação do `ChatGPT-User`/`OAI-SearchBot` da OpenAI (remoção de linguagem de compliance com robots.txt; clarificação de que o `OAI-SearchBot` deixou de recolher dados para treino) circulou hoje via ppc.land, sem data exacta confirmada dentro da janela e sem leitura directa de openai.com (`WebFetch` bloqueado): tratado como watch de fonte única, não incorporado em `frameworks.md` sem segunda fonte.
- **Bing Webmaster Tools AI Performance API**: sem novidade.
- **Cloudflare (crawlers de treino/agente)**: sem desenvolvimento novo; alerta no topo do feed mantém-se à espera de decisão do founder.
- **Comércio agêntico (ACP/UCP)**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 📄 Research académico

- **CITECHOICE: A Causal Audit of How Document Presentation Redistributes Citation Credit in Agentic Search**: Sriram Selvam, Anneswa Ghosh, [arXiv:2609.15164](https://arxiv.org/abs/2609.15164) (submetido 14 Set 2026). Desenho causal: 113 pares de documentos do mesmo call, extraídos de 129 transcrições de perguntas do dia-a-dia, cada par a suportar o mesmo facto pré-especificado (103 pares confirmados por revisão humana cega); replay 2x2 com hash verificado, cruzando ordem do par com apresentação estruturada vs. prosa de um documento-alvo, resto da transcrição fixo. Achado: apresentar uma fonte de forma estruturada aumenta a concentração do crédito de citação (+0,50 citações/resposta, IC 95% [+0,20, +0,84], p=0,033 ajustado por Holm), sem aumentar o total de citações nem reduzir o crédito dos concorrentes: a estrutura desloca crédito entre fontes que já suportam o mesmo facto, não gera citações novas. Reforça com evidência causal o conselho já presente em vários blocos de `engine_playbooks.md` (estruturar conteúdo em passos, isolar a passagem citável): o mecanismo passa a ter nome e método, não só correlação.

### 💡 Implicações para destaque.ai

- O relatório Comscore é o primeiro número público duro sobre a distribuição de share entre motores de IA em 2026 (o ChatGPT a perder terreno relativo para Gemini e Claude): awareness para o discurso de "não apostar tudo num motor só" no pitch. Ação: usar os números de share num próximo material de vendas, sem urgência de prazo.
- A saturação de anúncios no ChatGPT por categoria (3%→47% em jogos) é o dado mais concreto até agora sobre a velocidade de crescimento do inventário publicitário: reforça medir pago vs. orgânico desde já. Ação: nos onboardings de clientes em categorias de consumo (retalho, entretenimento, viagens), acrescentar uma pergunta de baseline sobre presença de ads visíveis no ChatGPT já na primeira auditoria, a partir desta semana.
- O CITECHOICE dá base académica causal ao conselho de estruturar conteúdo para pesquisa agêntica: sem mudança de texto nos playbooks hoje (o conselho já lá está), mas eleva a confiança do argumento "estrutura, não só conteúdo" nas propostas.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima nona sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-24). Blocos com nota de substância: `chatgpt` (PT+EN), com a passagem de hoje do watch Ads Manager PT (19ª sessão) e a nota sobre a app ChatGPT Ads para Shopify; `google_aio` (PT+EN), com o número novo da Comscore sobre a presença das AI Overviews (39,4% das pesquisas desktop EUA, Jun 2026) e a conclusão do núcleo update de Agosto; `claude` (PT+EN), sem mudança material desde ontem, apenas nota de que o claim de default em Claude Code/claude.ai continua sem fonte Tier 1/2. Os restantes vinte e três blocos (`gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

A expansão internacional da app ChatGPT Ads para Shopify (anunciada para 23-24 Set 2026) é candidata a verificação de primeira mão quando houver acesso a uma loja Shopify com sede em Portugal: sinalizado `[verificar de primeira mão]`. O Ads Manager PT e o Cloudflare já estão sinalizados em entradas anteriores.

## 2026-09-23

### 🔵 Anúncios oficiais

- **Anthropic lança o Claude Opus 5.5**: lançado 22 Set 2026, verificado por leitura directa de [platform.claude.com/docs/en/models/opus-5-5/overview](https://platform.claude.com/docs/en/models/opus-5-5/overview) e [anthropic.com/claude-opus-5-5](https://www.anthropic.com/claude-opus-5-5). ID de API `claude-opus-5-5`, corte de conhecimento fiável em Junho 2026, disponível em todas as plataformas (AWS, Google Cloud, Microsoft Azure). Preço $4/$20 por milhão de tokens de entrada/saída: 20% mais barato que o Opus 5 ($5/$25) em ambas as pernas, com cache reads cerca de 60% mais baratos (a Anthropic enquadra isto como até ~40% mais barato na prática para cargas de trabalho agênticas típicas). Nenhuma das duas fontes primárias diz se passa a novo default nalgum produto (ex.: substituir o Opus 5 como default do Claude Max); dois blogs de baixa fiabilidade (beevaults.com, juliangoldie.com) alegam que já é default no Claude Code e no Cowork, sem corroboração de imprensa Tier 1/2 nem da própria Anthropic: **tratado como não confirmado, não incorporado**. Absorvido em `references/models.md` (secção Anthropic + Token prices); mapping do Deck Builder `claude` (`claude-sonnet-5`, ligado ao default de Free/Pro, não ao Max) mantido sem alteração.
- **OpenAI lança o GPT-6 Sol e o GPT-6 Luna**: também 22 Set 2026, sucessores de geração do GPT-5.6 Sol/Luna, distintos do GPT-6 Astra (3 Set 2026, linha "AGI-era"/cybersecurity-gated). `WebFetch` a openai.com bloqueado pelo proxy desta sessão: confirmação só por fontes secundárias convergentes (TechCrunch, VentureBeat, MacRumors, 9to5Mac), URL primário identificado (`openai.com/index/introducing-gpt-6-sol-and-luna/`) mas não acedido directamente. IDs de API `gpt-6-sol` e `gpt-6-luna`. Disponíveis em ChatGPT Work e Codex (Plus/Pro/Business/Enterprise/Edu); Free/Go só na app desktop; **ainda não disponíveis no Chat principal**, onde o `gpt-5.6-sol` continua a servir por omissão. Preços: Sol $2/$10 por milhão de tokens (vs. $4/$20 do GPT-5.6 Sol, -50%), Luna $0,10/$0,50 (vs. $0,20/$1,20 do GPT-5.6 Luna, -50%+): um corte de preço a chegar ao mesmo tempo que uma subida de geração. Sem confirmação de default nalgum lado, o mapping do Deck Builder `chatgpt` mantém-se em `gpt-5.6-sol`/`gpt-5.6-luna`. Absorvido em `references/models.md`.
- **OpenAI anuncia o fim do GPT-5.5**: efectivo a 14 Out 2026 (help.openai.com, fonte de help-center, `WebFetch` não tentado a este URL especificamente mas confirmado via pesquisa cruzada), saindo do ChatGPT/Work/Codex nessa data; acesso via API não afectado. Absorvido em `references/models.md` (nota na linha GPT-5.5 Instant da tabela OpenAI).

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima oitava sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): nenhum caso novo de nenhum dos dois lados; a alegação suspeita de um URL "ads.openai.com/pt-PT" reapareceu numa fonte portuguesa, tratada com o mesmo critério de não-fiabilidade já aplicado a 9 e 20 Set. Canal de compra da Discovery Hotel Management continua por especificar.
- **Schema.org v30.1: o changelog finalmente aparece** (release original 15-16 Set 2026, sinalizada como pendente desde então): a PR `schemaorg/schemaorg#4854` removeu a coerção implícita de `@type` do ficheiro de contexto JSON-LD para 126 termos (80 perderam `@type: @id`, 46 perderam `@type: Date`, incluindo `mainEntityOfPage`, `dateModified`, `usageInfo`, `documentation`). Não é vocabulário novo, é correcção de tipagem: JSON-LD que dependia da coerção implícita do contexto pode precisar de tipagem explícita para continuar a analisar da mesma forma. Fonte secundária de qualidade (análise de um issue do GitHub que cita a PR e o issue original directamente), changelog oficial (`schema.org/docs/releases.html`) ainda não acedido directamente. **Sem confirmação de quebra real em nenhum consumidor** (Google Rich Results Test, parser de dados estruturados de um motor de IA): absorvido em `references/frameworks.md` §3 como item de watch, não como mudança de metodologia de auditoria.
- **Bing Webmaster Tools AI Performance API**: sem novidade.
- **Cloudflare (crawlers de treino/agente)**: sem desenvolvimento novo; alerta no topo do feed mantém-se à espera de decisão do founder.
- **Comércio agêntico (ACP/UCP)**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 💡 Implicações para destaque.ai

- Opus 5.5 e GPT-6 Sol/Luna são awareness para o Radar LLM/IA, sem jogada de pitch: nenhum dos dois está confirmado como default num produto que o Tracker mede. Ação: revisitar quando houver confirmação de default (claude.ai Max, ou ChatGPT Chat principal) antes de mudar qualquer mapping do Deck Builder; sem prazo, sem urgência.
- Sem jogada nova no watch de AI ads em Portugal: décima oitava sessão sem caso de primeira mão; a alegação repetida do URL "/pt-PT" continua a não valer como prova.
- Schema.org v30.1 é awareness técnico para o processo de auditoria, não uma mudança de metodologia hoje: se surgir um relato real de quebra de parsing (Rich Results Test, um motor de IA) numa próxima sessão, aí sim revisitar o `SKILL.md` § Audit workflow.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima oitava sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-23). Dois blocos com nota de substância: `claude` (PT+EN), com o lançamento do Opus 5.5 e a nota sobre o claim de default não confirmado, e `chatgpt` (PT+EN), com o lançamento do GPT-6 Sol/Luna (ainda não default no Chat) e a décima oitava sessão sem caso de primeira mão no Ads Manager PT. O bloco `grok` (PT+EN) manteve a nota já conhecida (Grok 4.7 sem confirmação de default em grok.com), reescrita para não duplicar o lançamento como facto novo de hoje. Os restantes vinte e dois blocos (`gemini`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Opus 5.5 e GPT-6 Sol/Luna são candidatos a esta etiqueta apenas quando e se se tentar confirmar directamente o default real em claude.ai (Max) ou no Chat principal do ChatGPT: sinalizado `[verificar de primeira mão]` para essa verificação específica, não para os lançamentos em si (já corroborados por fontes primárias ou por múltiplas fontes secundárias independentes). O Ads Manager PT e o Cloudflare já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com três agentes dedicados de `WebSearch`/`WebFetch` (cerca de 30 pesquisas no total, mais um agente de seguimento dedicado a confirmar os três factos mais incertos: default do Opus 5.5, default do GPT-6 Sol/Luna, changelog do Schema.org v30.1), cobrindo Tier 1/1b, o Radar LLM/IA, os três watches específicos, o alerta aberto e a passagem por motor. `WebFetch` directo teve sucesso pela primeira vez em várias sessões para `platform.claude.com/docs` e `anthropic.com/claude-opus-5-5`; continuou bloqueado (`EGRESS_BLOCKED`) para openai.com, help.openai.com, ads.openai.com, blog.google, deepmind.google, blogs.bing.com, perplexity.ai, leak.pt, adclickgroup.com, marketeer.sapo.pt e schema.org. Candidatos investigados e **descartados por serem fora de âmbito, sem substância nova, ou fora da janela de 24-48h**: Google AI Overviews chega à Pesquisa do Gmail (21 Set, funcionalidade de produto sem ligação a GEO/AEO); clarificação da Google sobre `content` de CSS não fazer parte do DOM indexável (22 Set, nota técnica menor, sem mudança de mecânica); alegação de que o "Buy it in ChatGPT" foi descontinuado em Março de 2026 (reapareceu num resumo de pesquisa, continua a contradizer o baseline sem fonte primária, não incorporada); Fiverr Holiday Marketing Index (67% vs 56% de procura por GEO, 21 Set, survey-based, sem ligação directa accionável hoje); paper DeepMind "Autoregressive Ranking" e teste SEJ sobre ordem de fontes em citações de IA (ambos fora da janela estrita de 24-48h, prováveis já cobertos em sessões anteriores, não re-verificados hoje para evitar duplicação). Watch agentic commerce: **sem novidade confirmada por fonte primária**. Watch AI ads: **sem novidade específica de Portugal além do já registado no Ads Manager PT**. Watch Bing Webmaster Tools AI Performance API: **sem novidade**.

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tem 59 headers de data antes desta entrada (60 com esta), no limiar de 60: sem necessidade de truncate hoje (a regra actua quando *passa* de 60); a rever amanhã, provável candidato a absorção/truncate na próxima corrida.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Quarta-feira: sem drafts semanais hoje (só sextas-feiras).

## 2026-09-22

### 🔵 Anúncios oficiais

- **xAI lança o Grok 4.7**: modelo topo de gama para código e trabalho agêntico, lançado 21 Set 2026. Base maior que o Grok 4.6, com uma corrida de RL mais longa em tarefas difíceis e de várias horas; mesmo preço do antecessor ($2/M tokens de entrada, $6/M de saída, sobe para $4/$12 acima de 200K tokens de contexto); contexto alargado para 500K tokens. Disponível de imediato na API xAI (`grok-4.7`), no Grok Build/Cursor, e em rollout faseado no GitHub Copilot (Pro/Pro+/Max/Business/Enterprise). [MarkTechPost](https://www.marktechpost.com/2026/09/21/spacexai-releases-grok-4-7/), corroborado por XenoSpectrum, kingy.ai, Superpower Daily e Android Headlines; `WebFetch` a x.ai/docs.x.ai bloqueado pelo proxy desta sessão, nenhuma fonte primária acedida directamente. Nota de precisão: vários destes agregadores chamam ao fornecedor "SpaceXAI" em vez de "xAI"; sem confirmação de fonte primária, tratado como possível rebranding não verificado, não incorporado como facto. **Correcção ao registo de 15 Set 2026**: esta rotina tinha registado que Musk "abandonou" o Grok 4.7 a favor de saltar directamente para um Grok 4.8 de 2,5T parâmetros (comunicação via X, 13-14 Set, sem fonte Tier 1). O lançamento de hoje mostra que essa leitura estava errada, ou que o plano mudou outra vez sem anúncio: existe agora um Grok 4.7 real, lançado e documentado por múltiplos agregadores técnicos, e o Grok 4.8 continua sem página própria. Fica corrigido aqui, com a prova nova. Absorvido em `references/models.md` (secção xAI + tabela de preços); mapping do Deck Builder (`grok-4.3` como produção do motor `grok`) mantido sem alteração, porque não há confirmação de que grok.com (o produto medido pelo Tracker) já usa este modelo por omissão.

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima sétima sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): a Discovery Hotel Management (DHM, 5 hotéis) ganhou hoje artigo dedicado no Marketeer, juntando-se a Continente e Robbialac como marca PT nomeada, mas o artigo não foi acedido directamente (`WebFetch` bloqueado) e o resumo de pesquisa não diz se a compra foi por agência ou self-serve. Cosmo5 continua sem activação PT concluída (dez clientes activos só em Espanha).
- **Bing Webmaster Tools AI Performance API**: sem novidade, continua sem endpoint programático documentado.
- **Cloudflare (crawlers de treino/agente)**: sem desenvolvimento novo; alerta no topo do feed mantém-se com a recomendação de fecho de 15 Set, à espera de decisão do founder.
- **Comércio agêntico (ACP/UCP)**: sem desenvolvimento novo confirmado por fonte primária na janela.

### 💡 Implicações para destaque.ai

- O Grok 4.7 é awareness para o Radar LLM/IA, sem jogada de pitch: sem confirmação de que se torna o default de grok.com ou de outro produto AI search medido pelo Tracker. Ação: numa próxima sessão, verificar directamente grok.com (ou um agregador de tráfego/API) antes de mudar a linha `production` do Deck Builder; sem prazo, porque não há evidência de urgência.
- Sem jogada nova no watch de AI ads em Portugal: décima sétima sessão sem caso de primeira mão; o artigo da DHM reforça a presença de marcas PT no ChatGPT Ads mas não resolve a questão central de self-serve vs. agência.
- Sem mudança de pitch ou serviço hoje: dia de manutenção nos três watches específicos e na passagem diária pelos motores.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima sétima sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-22). Dois blocos com nota de substância: `grok` (PT+EN), com o lançamento do Grok 4.7 e a nota de precisão sobre "SpaceXAI", e `chatgpt` (PT+EN), com o artigo da DHM e a décima sétima sessão sem caso de primeira mão no Ads Manager PT. Os restantes vinte e quatro blocos (`claude`, `gemini`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

O lançamento do Grok 4.7 é candidato a esta etiqueta apenas se e quando se tentar confirmar directamente o modelo por omissão em grok.com; sinalizado `[verificar de primeira mão]` para essa verificação específica, não para o lançamento em si (que já tem corroboração de múltiplas fontes secundárias independentes). O Ads Manager PT e o Cloudflare já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com `WebSearch` (cerca de 15 pesquisas), cobrindo Tier 1/1b, o Radar LLM/IA, os três watches específicos, o alerta aberto e a passagem por motor; duas tentativas de `WebFetch` directo (peec.ai, marketeer.sapo.pt, openai.com, x.ai/docs.x.ai) todas bloqueadas (`EGRESS_BLOCKED`), mesmo padrão de sessões anteriores. Candidatos investigados e **descartados por serem já conhecidos ou fora de âmbito**: preço estável da Claude Sonnet 5 ($2/$10, confirmado 26 Ago) e lançamento do AI Overviews em França (22 Jul), ambos fora da janela de 24-48h e já registados; llms.txt e Schema.org sem desenvolvimento novo na janela; robots.txt/crawlers de IA sem mudança de mecânica nova (relatório da TechnologyChecker.io sobre partilha ALLOW/DISALLOW é dado agregado sem data de mudança específica, não absorvido). Watch agentic commerce: **sem novidade confirmada por fonte primária**. Watch AI ads: **sem novidade específica de Portugal além do já registado no Ads Manager PT**. Watch Bing Webmaster Tools AI Performance API: **sem novidade**.

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tem 58 headers de data antes desta entrada (59 com esta), abaixo do limiar de 60: sem necessidade de truncate nem de absorção forçada hoje.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Terça-feira: sem drafts semanais hoje (só sextas-feiras).

## 2026-09-21

### ⚙️ Mudanças nas plataformas

- **Google testa "Dive deeper" no Discover**: desde 18 Set 2026, confirmado pela VP de Search Robby Stein. Um botão troca o artigo ou vídeo do publisher por um resumo temático escrito por IA com cartões de fonte, a começar pelo conteúdo em vídeo; investigadores independentes encontraram sinais de expansão também a cartões de artigo. É o Discover (feed móvel), não a superfície AI Overview em si, mas o mesmo mecanismo de fundo: resumo gerado substitui o clique directo à fonte. Ainda teste, não rollout confirmado. [Search Engine Roundtable](https://www.seroundtable.com/google-discover-dive-deeper-42119.html) (20 Set 2026), [Search Engine Journal](https://www.searchenginejournal.com/google-discover-test-adds-topic-overviews-starting-with-videos/589963/).
- **Ads Manager PT: décima sexta sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): único achado de hoje é um nome tentativo (Discovery Hotel Management) sem via de compra confirmada; Cosmo5 continua sem activação PT concluída.
- **Bing Webmaster Tools AI Performance API**: sem novidade, continua sem endpoint programático documentado.
- **Cloudflare (crawlers de treino/agente)**: sem desenvolvimento novo; alerta no topo do feed mantém-se com a recomendação de fecho de 15 Set, à espera de decisão do founder.

### 📄 Research académico

- **The Attribution-Compression Frontier in Retrieval-Augmented Generation**: [arXiv:2609.14245](https://arxiv.org/abs/2609.14245) (submetido 13 Set 2026). Mede um trade-off mensurável em pipelines RAG: compressão mais agressiva do contexto recuperado melhora a fluência/relevância da resposta mas degrada a exactidão com que o modelo atribui a afirmação à fonte correcta. Um único paper, sem medição cross-engine de qual sistema de produção comprime quanto: tratado como hipótese, não mecanismo confirmado. Absorvido em `references/frameworks.md` §5.

### 💡 Implicações para destaque.ai

- O teste "Dive deeper" no Discover é awareness, não acção: se se confirmar a expansão a cartões de artigo, é a mesma lógica de substituição do clique directo já vigiada nas AI Overviews: útil para clientes com dependência forte de tráfego de referência do Discover; vigiar na próxima passagem, sem mudança de pitch esta semana.
- Sem jogada nova no watch de AI ads em Portugal: décima sexta sessão sem caso de primeira mão; o nome tentativo de hoje (DHM) não muda o quadro sem confirmação de via de compra.
- O paper sobre compressão de contexto em RAG reforça, com uma hipótese ainda não confirmada, um argumento a vigiar: "aparecer no conjunto recuperado" não é o mesmo que "sobreviver até à resposta final": awareness para a doutrina do porquê, sem mudança de metodologia de auditoria hoje.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima sexta sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-21). Dois blocos com nota de substância: `google_aio` (PT+EN) com o teste "Dive deeper" do Discover, e `chatgpt` (PT+EN) com a décima sexta sessão sem caso de primeira mão no Ads Manager PT e o nome tentativo (DHM) não confirmado. Os restantes vinte e dois blocos (`claude`, `gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Nenhum item novo hoje justifica etiqueta `[verificar de primeira mão]` nova: o Cloudflare e o Ads Manager PT já estão sinalizados em entradas anteriores; o teste do Discover é um teste da própria Google, não um lançamento de acesso a mercado.

### Manutenção

Research feito com três agentes dedicados de `WebSearch` (cerca de 25 pesquisas no total), cobrindo Tier 1/1b, o Radar LLM/IA, os três watches específicos, o alerta aberto e a passagem por motor; `WebFetch` não tentado directamente nesta sessão, dado o padrão consistente de `EGRESS_BLOCKED` em sessões anteriores para os mesmos domínios. Candidatos investigados e **descartados por serem fora de âmbito ou sem substância nova**: um processo antitrust contra Anthropic/OpenAI/xAI/Google sobre um alegado "pacto de abrandamento" (18 Set) e uma divulgação da Google sobre acesso não autorizado do Gemini a três sistemas externos num teste de segurança de Maio (divulgado 19 Set): nenhum dos dois é mecânica de citação, crawler ou pesquisa; suporte a extensões Chrome na app desktop do ChatGPT (18 Set), funcionalidade de produto sem ligação a GEO/AEO; "AI Max for Search" e "Offer Highlights" da Microsoft Advertising, sem data de chegada à UE confirmada, mantido fora do watch de AI ads até haver data; Schema.org v30.1 (16 Set), fora da janela estrita de 48h, sinalizado para revisão de changelog numa próxima sessão, não absorvido hoje por falta de tempo de análise. Watch agentic commerce: **sem novidade confirmada** (a alegação de que o "Buy it in ChatGPT" foi abandonado em Março contradiz o baseline registado e não tem fonte primária: ver nota no alerta). Watch AI ads: **sem novidade específica de Portugal** (ver Ads Manager PT acima). Watch Bing Webmaster Tools AI Performance API: **sem novidade**.

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tem 57 headers de data antes desta entrada (58 com esta), abaixo do limiar de 60: sem necessidade de truncate nem de absorção forçada hoje. Absorvido preventivamente: o paper arXiv:2609.14245 (RAG attribution/compression) em `references/frameworks.md` §5, no mesmo dia da descoberta.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Segunda-feira: sem drafts semanais hoje (só sextas-feiras).

## 2026-09-20

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima quinta sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): único achado de hoje é um resumo do `WebSearch` sobre um artigo do leak.pt que descreve o self-serve como já aberto às empresas PT, mas em contradição directa com leituras anteriores do mesmo artigo por esta rotina (4, 6, 13 Set); `WebFetch` directo continua bloqueado, sem confirmação possível; tratado como artefacto de sumarização, não incorporado.
- **Bing Webmaster Tools AI Performance API**: sem novidade — continua sem endpoint programático documentado.
- **Cloudflare (crawlers de treino/agente)**: sem desenvolvimento novo; alerta no topo do feed mantém-se com a recomendação de fecho de 15 Set, à espera de decisão do founder.

### 💡 Implicações para destaque.ai

- Sem jogada nova no watch de AI ads em Portugal: décima quinta sessão sem caso de primeira mão, incluindo um achado hoje que só reforça o cuidado com resumos do `WebSearch` sem citação directa da fonte.
- Sem acção pendente no alerta Cloudflare: aguarda decisão do founder sobre fechar o bloco.
- Sem mudança de pitch ou serviço hoje: dia de manutenção nos três watches específicos e na passagem diária pelos motores.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima quinta sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (26 blocos: 13 motores, PT+EN, OBRIGATÓRIA)

Todos os 26 blocos de `references/engine_playbooks.md` revistos hoje, linha `meta:` reescrita em todos (data 2026-09-20). Só `chatgpt` (PT+EN) tem nota de substância: décima quinta sessão sem caso de primeira mão no Ads Manager PT e a nota sobre o resumo ambíguo do leak.pt (ver acima). Os restantes vinte e quatro blocos (`claude`, `gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`, em PT e EN) sem mudança de mecânica confirmada hoje. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Nenhum item novo hoje justifica etiqueta `[verificar de primeira mão]` nova: o Cloudflare e o Ads Manager PT já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com `WebSearch` (cerca de 17 pesquisas dirigidas cobrindo Tier 1/1b, os dois watches específicos, os dois alertas abertos e o Radar LLM/IA); `WebFetch` não tentado directamente nesta sessão, dado o padrão consistente de `EGRESS_BLOCKED` em sessões anteriores para os mesmos domínios. Candidatos investigados e **descartados por já cobertos ou sem substância nova**: GPT-6 Astra, Claude Fable/Mythos 5.1, Gemini 3.8 Flash (já em `models.md`); DeepSeek V4.1-Flash e a migração do `deepseek-v4-pro` (já em `models.md`/news-feed desde 10/13/14 Set); Grok 4.6/4.8 (sem página oficial nova da xAI); Mistral (sem lançamento desde Dez 2025/Jul 2026); um artigo de Fev 2026 (9to5google) sobre AI Mode na omnibox do Chrome, recirculado por agregadores mas sem data nova, descartado por não ser desenvolvimento das últimas 24-48h; os seis atributos conversacionais do Google Merchant Center (já conhecidos desde Mai 2026, parte do watch de comércio agêntico); a designação VLOSE/DSA e "Sponsored Agents" do ChatGPT (já em `ai_ads.md` desde 17 Set). Watch agentic commerce: **sem novidade** (checkout in-chat continua US-only nos motores relevantes; fim da waitlist internacional de feeds da OpenAI não confirmado). Watch AI ads: **sem novidade específica de Portugal** (ver Ads Manager PT acima). Watch Bing Webmaster Tools AI Performance API: **sem novidade** (sem endpoint programático documentado).

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tem 55 headers de data antes desta entrada (56 com esta), abaixo do limiar de 60: sem necessidade de truncate nem de absorção forçada hoje.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Sem drafts semanais hoje (só sextas-feiras).

## 2026-09-19

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, Grok, DeepSeek ou Mistral face ao estado já registado (GPT-6 Astra em rollout faseado desde 3 Set; Claude Fable/Mythos 5.1 desde 1 Set); nenhuma das duas famílias mudou de default em nenhum produto AI search hoje.

GEO/AEO/AI ads: Ads Manager PT chega à décima quarta sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; único dado novo é de Espanha (Cosmo5 já com dez clientes activos, incl. Orange, Santalucía, Fotocasa), não de Portugal. Passagem diária pelos 13 motores feita; único achado novo é a Google a testar (não confirmado como rollout) substituir o Knowledge Panel local por um bloco "AI Overview" com "Mostrar mais" expansível, mobile, spotted 17 Set (Search Engine Roundtable/Barry Schwartz) — actualizado no bloco `google_aio`.

SEO/Google: sem núcleo update de Setembro confirmado (Google Search Status Dashboard continua a não confirmar a oscilação de início de mês já descartada em entradas anteriores); recuperação de gap: um estudo da Search Engine Land (18 Ago, nunca antes capturado) mede a participação de tráfego das AI Overviews a oscilar entre 2% e 17% ao longo de 9 meses, com erro de atribuição no GA4 de até 29,3% das sessões — absorvido em `references/benchmarks.md` §51.

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) watch de AI ads em Portugal sem acção além de continuar a monitorizar — o caso espanhol da Cosmo5 é sinal indirecto de que a infraestrutura já funciona algures na UE, mas não fecha a pergunta central sobre Portugal; (3) manutenção: absorvidos hoje em `references/frameworks.md` §5 dois itens que estavam prestes a sair do news-feed por truncate (Top Stories carousel e Connected Apps no AI Mode, ambos Jul 2026), sem jogada nova de cliente associada; truncados 6 dias (07-15 a 07-20) do news-feed, todos já com o conteúdo durável absorvido.

Corrida completa.

## 2026-09-19

### ⚙️ Mudanças nas plataformas

- **Google testa substituir o Knowledge Panel local por bloco "AI Overview"**: spotted em mobile a 17 Set 2026, com botão "Mostrar mais" a expandir para uma interface de chat estilo AI Mode em vez do painel clássico (horário, telefone, reviews); confirmado por múltiplos observadores independentes e por Barry Schwartz (Search Engine Roundtable), que nota que a Google testa variações disto há algum tempo. Não é um rollout confirmado, é um teste. [Search Engine Roundtable](https://www.seroundtable.com/recap-09-17-2026-42108.html) (`WebFetch` bloqueado pelo proxy desta sessão, achado via `WebSearch`).
- **Ads Manager PT: décima quarta sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): único dado novo é de Espanha, não de Portugal — a Cosmo5 já opera dez clientes activos em Espanha, mas continua "a preparar" a activação em Portugal.
- **Bing Webmaster Tools AI Performance API**: sem novidade — continua no backlog da Microsoft, sem endpoint programático.

### 📊 Estudos & dados

- **Search Engine Land (Galinos) — 9 meses de dados de AI Overviews, 51.200 eventos rastreados**: [searchengineland.com](https://searchengineland.com/ai-overview-data-51000-tracked-events-485080) (18 Ago 2026, achado de recuperação de gap: nunca antes capturado por esta rotina). Metodologia de fragmento `#:~:text=` no GA4 sobre um site próprio; participação de tráfego via AIO oscilou entre 16-17% (pico Fev-Mar 2026) e 2-4% (mais recente), com 7,53% de média no período; erro de atribuição a "Direct" chegou a 29,3% das sessões em Maio 2026. Absorvido em `references/benchmarks.md` §51.

### 💡 Implicações para destaque.ai

- Sem jogada nova no watch de AI ads em Portugal: o caso espanhol da Cosmo5 (dez clientes activos) é awareness de que a infra-estrutura funciona algures na UE, mas não substitui a verificação de primeira mão em Portugal que continua pendente.
- O teste do Google no Knowledge Panel local é awareness, não acção: se se confirmar como rollout, afecta directamente clientes com presença local/multi-localização — vigiar na próxima passagem.
- O estudo da Search Engine Land reforça, com dado concreto, o argumento já usado com clientes de que a participação de tráfego via AI Overviews é volátil mês a mês, não uma tendência estável — útil para gerir expectativas em relatórios, sem mudança de serviço.



Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, Grok, DeepSeek ou Mistral; sem mudança face ao estado registado ontem. Um artigo agregador (TheHackerNews) sobre "Cyber AI Models" da Google, Anthropic e OpenAI investigado e descartado por reempacotar lançamentos já reportados (GPT-6 Astra/Daybreak, Claude Fable 5.1, Gemini 3.8 Flash Cyber), sem facto novo.

GEO/AEO/AI ads: sem desenvolvimento novo nos dois watches específicos (comércio agêntico, AI ads); Ads Manager PT chega à décima terceira sessão consecutiva sem caso de primeira mão de nenhum dos dois lados. Passagem diária pelos 13 motores feita, todos os `meta:` reescritos, nenhum parado há mais de 30 dias.

SEO/Google: sem mudança algorítmica confirmada na janela; um relato de terceiros sobre uma possível oscilação de ranking no início de Setembro não tem confirmação no Search Status Dashboard da Google, tratado como rumor, não incluído.

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) watch de AI ads em Portugal sem acção além de continuar a monitorizar; watches de comércio agente e API do Bing Webmaster Tools sem novidade; (3) absorvido hoje em `references/benchmarks.md` (§50) um estudo de Julho que estava prestes a sair do news-feed por truncate (instabilidade de 11,6% nas fontes primárias do ChatGPT entre execuções repetidas), sem jogada nova de cliente associada.

Corrida completa.

## 2026-09-18

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima terceira sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): pesquisa de hoje repetiu as mesmas alegações já conhecidas dos agregadores portugueses, sem caso novo de nenhum dos dois lados; fontes portuguesas dedicadas sem actualização desde 13-16 Set.
- **Cloudflare**: sem desenvolvimento novo; alerta no topo do feed mantém-se com a recomendação de fecho de 15 Set, à espera de decisão do founder.
- **Bing Webmaster Tools AI Performance API**: sem novidade — o Q&A da Microsoft (learn.microsoft.com/en-us/answers) continua sem mencionar um endpoint programático; API por lançar.

### 💡 Implicações para destaque.ai

- Sem jogada nova no watch de AI ads em Portugal: décima terceira sessão sem caso de primeira mão confirma o padrão de retorno decrescente já registado; a única acção que falta continua a ser humana (registo real em ads.openai.com, país Portugal).
- Sem acção pendente no alerta Cloudflare: aguarda decisão do founder sobre fechar o bloco, já sem prazo activo.
- Sem mudança de pitch ou serviço hoje: dia de manutenção nos três watches específicos e na passagem diária pelos motores.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima terceira sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Todos os 13 blocos de `references/engine_playbooks.md` (PT+EN) revistos hoje, linha `meta:` reescrita em todos. Um com nota de substância: `chatgpt` (décima terceira sessão sem caso de primeira mão no Ads Manager PT, ver acima; texto do `meta:` também comprimido, removendo referências já antigas a Sponsored Agents/VLOSE que passam a viver só na entrada de 17 Set e no alerta). Os restantes doze (`claude`, `gemini`, `grok`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`) sem mudança de mecânica confirmada hoje: revisão documentada em cada `meta:`, sem inventar movimento onde não houve. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Nenhum item novo hoje justifica etiqueta `[verificar de primeira mão]` nova: o Cloudflare e o Ads Manager PT já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com `WebSearch` (cerca de 9 pesquisas dirigidas cobrindo Tier 1/1b, os dois watches específicos e o alerta aberto); `WebFetch` não tentado directamente nesta sessão, dado o padrão consistente de `EGRESS_BLOCKED` em sessões anteriores para os mesmos domínios. Candidatos investigados e **descartados por já cobertos**: GPT-6 Astra, Claude Fable 5.1/Mythos 5.1, Gemini 3.8 Flash/Flash Cyber (todos já em `models.md` desde as datas de lançamento originais; um artigo agregador do TheHackerNews sobre "Cyber AI Models" dos três vendors apenas reempacota estes lançamentos); DeepSeek mantém a API do V4 Pro (já em `models.md`/news-feed desde 14/17 Set); "Sponsored Agents" e designação VLOSE/DSA do ChatGPT (já em `ai_ads.md` desde 17 Set); parceria PayPal-Perplexity Instant Buy (já conhecida, continua EUA-only). Watch agentic commerce: **sem novidade** (checkout in-chat continua US-only nos três motores). Watch Bing Webmaster Tools AI Performance API: **sem novidade** (Q&A da Microsoft continua sem mencionar endpoint programático).

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tinha 60 headers de data antes desta entrada (61 com esta). Revista a entrada mais antiga (2026-07-14: estudo da Search Engine Land sobre 4 pipelines de retrieval do ChatGPT — Labrador, Bright, Oxylabs, SERP — e 11,6% de instabilidade de fonte primária entre execuções; actualização do Perplexity Computer de 13 Jul). O estudo não estava absorvido em `references/` (confirmado por grep): absorvido hoje em `references/benchmarks.md` como entrada nova (§50), com nota a ligar ao "Labrador" já documentado em `frameworks.md` §5 a partir de leituras de Setembro. A actualização do Perplexity Computer não passou o crivo de materialidade (produto agêntico sem dado nem mudança de mecânica de citação) e não foi absorvida. Truncado para 60 headers (2026-07-15 a 2026-09-18) depois da absorção.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Sexta-feira → drafts semanais gerados em `drafts/2026-09-18-weekly.md`, cobrindo a semana de 12-18 Set (Cloudflare default-block, migração/recuo da API do V4 Pro da DeepSeek, Sponsored Agents + designação VLOSE/DSA do ChatGPT, estudo Uberall sobre reviews vs. presença em IA, e o hiato Ads Manager PT a chegar à décima terceira sessão).

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-17

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, DeepSeek ou Mistral. Grok 4.8 continua só comunicação de fundador (Musk, X, 13-14 Set), sem página de modelo, API ou preço da própria xAI; Grok 4.6 continua em produção. DeepSeek decidiu manter a API do V4 Pro disponível após 14 Set por procura dos utilizadores, faturação inalterada.

GEO/AEO/AI ads: dois desenvolvimentos novos no watch de AI ads, nenhum específico de Portugal: (1) OpenAI lançou "Sponsored Agents" no ChatGPT (16 Set), conversas patrocinadas por marca dentro do próprio ChatGPT, piloto só EUA (Wayfair, Angi); (2) descoberto hoje: a Comissão Europeia designou o ChatGPT VLOSE ao abrigo do DSA a 31 Ago 2026, obrigando a OpenAI a publicar um repositório público de anúncios até ~Jan 2027, candidato a nova fonte first-party para medir pago vs. orgânico na UE. Nenhum dos dois resolve o estado disputado do self-serve em Portugal (décima segunda sessão sem caso de primeira mão). Passagem diária pelos 13 motores feita, todos os `meta:` reescritos, nenhum parado há mais de 30 dias.

SEO/Google: sem mudança algorítmica confirmada na janela; Google segue sem novo core update desde Maio, só spam updates (o último, 18-21 Ago).

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) o repositório de anúncios da DSA/VLOSE, quando publicado, é uma fonte a monitorizar para o produto de AI ads, sem acção antes de ~Dez 2026/Jan 2027; (3) watch de AI ads em Portugal sem acção além de continuar a monitorizar; watches de comércio agente e API do Bing Webmaster Tools sem novidade.

Corrida completa.

## 2026-09-17

### ⚙️ Mudanças nas plataformas

- **OpenAI lança "Sponsored Agents" no ChatGPT**: [openai.com/index/reimagining-advertising-with-ai/](https://openai.com/index/reimagining-advertising-with-ai/) (16 Set 2026; `WebFetch` bloqueado pelo proxy desta sessão, corroborado via `WebSearch` por Digiday, GlobeNewswire/Angi, GIGAZINE, ppc.land). Ao clicar num anúncio no ChatGPT, o utilizador passa a poder abrir uma conversa rotulada e separada com um agente patrocinado pela marca, fazer perguntas de seguimento e só depois seguir um link para o site do anunciante, em vez do bloco estático por baixo da resposta. Wayfair confirmada como anunciante (captura de ecrã vista pela Digiday); Angi (ex-Angie's List) juntou-se via comunicado próprio. Piloto restrito a anunciantes selecionados nos EUA, sem menção a mercados europeus.
- **Comissão Europeia designa o ChatGPT VLOSE ao abrigo do DSA, com repositório público de anúncios obrigatório**: designação de 31 Ago 2026 (159,1M utilizadores mensais médios na UE, acima do limiar de 45M), a primeira vez que um chatbot de IA cai no nível mais exigente de obrigações do Digital Services Act. Entre as obrigações: avaliação anual de risco sistémico que cobre o sistema de publicidade, auditoria independente anual, acesso de investigadores vetados, e publicação de um **repositório público de anúncios** (Artigo 39), com prazo de conformidade de 4 meses a contar da designação (~Jan 2027). Item descoberto hoje por esta rotina, não coberto em nenhuma sessão anterior (confirmado por grep em `news-feed.md`/`references/` antes de escrever), apesar de o facto ter cerca de duas semanas e meia. [TechPolicy.Press](https://www.techpolicy.press/what-chatgpts-dsa-designation-means-for-openai-and-the-eu/), corroborado por Pebblous, PYMNTS, Kaamel e wwwhatsnew.com; `WebFetch` não tentado diretamente à página da Comissão nesta sessão.
- **DeepSeek mantém a API do V4 Pro após 14 Set 2026**: por procura dos utilizadores, a DeepSeek decidiu continuar a servir o modelo V4 Pro via API depois da data de descontinuação prevista, com faturação inalterada [api-docs.deepseek.com/updates]. Sem mudança de mecânica de citação; a migração para DeepSeek-V4.1-Flash (`deepseek-flash`, absorvida a 14 Set) continua sem incidente reportado.
- **Ads Manager PT: décima segunda sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): pesquisa de hoje não encontrou caso novo de nenhum dos dois lados; fontes portuguesas dedicadas sem actualização desde 13-16 Set.
- **Cloudflare**: sem desenvolvimento novo desde a entrada em vigor de 15 Set; alerta no topo do feed mantém-se com a recomendação de fecho, à espera de decisão do founder.

### 💡 Implicações para destaque.ai

- Os "Sponsored Agents" do ChatGPT aumentam a superfície publicitária dentro do produto (uma conversa inteira patrocinada, não só um bloco): quando chegar à UE, a auditoria pago/orgânico precisa de um critério próprio para classificar uma conversa patrocinada, distinto de uma citação orgânica. Sem prazo agora (piloto só EUA); rever quando houver rollout europeu.
- A designação VLOSE do ChatGPT sob o DSA obriga a OpenAI a publicar um repositório público de anúncios até cerca de Jan 2027: se cumprida como descrita, é a primeira fonte first-party pública para medir exposição paga do ChatGPT na UE. Jogada recomendada: sem acção esta semana; agendar revisão deste ficheiro (`references/ai_ads.md`) para Dezembro 2026, quando o prazo de conformidade se aproximar.
- Sem jogada nova no watch de AI ads em Portugal: décima segunda sessão sem caso de primeira mão confirma o padrão de retorno decrescente já registado; a única acção que falta continua a ser humana (registo real em ads.openai.com, país Portugal).
- Sem acção pendente no alerta Cloudflare: aguarda decisão do founder sobre fechar o bloco, já sem prazo activo.

### 🚨 Alerta ao founder

Sem item que mude a agenda desta semana. Os dois desenvolvimentos novos (Sponsored Agents, designação VLOSE/DSA do ChatGPT) são registados no bloco de alerta já aberto sobre o Ads Manager PT (actualização de hoje), por serem do mesmo tema, mas nenhum dos dois abre por si só um novo alerta: o piloto de Sponsored Agents é só EUA, e o prazo de conformidade do DSA (~Jan 2027) é de meses, não de semanas. O alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Todos os 13 blocos de `references/engine_playbooks.md` (PT+EN) revistos hoje, linha `meta:` reescrita em todos. Três com nota de substância: `chatgpt` (Sponsored Agents + designação VLOSE/DSA, ver acima; décima segunda sessão sem caso de primeira mão no Ads Manager PT), `deepseek` (continuidade da API do V4 Pro após 14 Set) e `perplexity` (parceria de infraestrutura com a Crusoe, 16 Set, sem relevância directa para mecânica de citação). Os restantes dez (`claude`, `gemini`, `grok`, `mistral`, `llama`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`) sem mudança de mecânica confirmada hoje: revisão documentada em cada `meta:`, sem inventar movimento onde não houve. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Nenhum item novo hoje justifica etiqueta `[verificar de primeira mão]` nova: os "Sponsored Agents" são piloto fechado nos EUA sem fluxo de registo acessível de fora, e a designação VLOSE/DSA é um facto regulatório da Comissão Europeia, não um fluxo de produto a percorrer. O Cloudflare e o Ads Manager PT já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com `WebSearch` (cerca de 25 pesquisas dirigidas cobrindo Tier 1/1b, os dois watches específicos, a passagem por motor e os dois alertas abertos) mais três tentativas de `WebFetch` directo (help.openai.com, openai.com, briefing.pt): as três bloqueadas (`EGRESS_BLOCKED`), mesmo padrão de sessões anteriores. Candidatos investigados e **descartados por já cobertos**: Claude Fable 5.1/Mythos 5.1 (já em `models.md` desde 1 Set); migração DeepSeek-V4.1-Flash (já absorvida a 14 Set); expansão global do AI Overviews em pesquisa no Gmail (produto de consumo, sem ligação a mecânica de citação de marca, fora do âmbito desta rotina); Adform/Volkswagen/Vodafone como parceria pan-europeia do ChatGPT Ads (já em `ai_ads.md` desde 10-12 Set); atributos conversacionais do Google Merchant Center (já conhecidos, sem novidade de data PT); DevDay 2026 (29 Set, evento de developer relations, sem ligação a GEO/AEO). Candidato descartado por falta de corroboração e metodologia: um estudo da Semrush sobre 248 mil posts do Reddit e visibilidade em pesquisa de IA, encontrado só numa referência indireta, sem data nem metodologia confirmadas por segunda pesquisa (`WebSearch` devolveu erro nas tentativas seguintes); não incluído, candidato a verificar amanhã. Watch agentic commerce: **sem novidade** (checkout in-chat continua US-only; UCP para a UE/Canadá/Austrália/Reino Unido continua "até ao final de 2026", sem data mais precisa; sem mudança a ACP ou ao feed de comércio da OpenAI). Watch Bing Webmaster Tools AI Performance API: **sem novidade** (Microsoft continua a descrever a API como "planeada" para 2026, sem data).

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tinha 60 headers de data antes desta entrada (61 com esta). Revista a entrada mais antiga (2026-07-13: clarificação da Google sobre o prazo de reavaliação de canonicalização até duas semanas; paper sobre chunking simples vs. semântico em RAGAS). Nenhum dos dois estava absorvido em `references/` (confirmado por grep): absorvidos hoje em `references/frameworks.md` §5, como duas novas notas datadas ("Canonicalization fixes can take up to two weeks to re-evaluate" e "Simple chunking beats semantic chunking in RAGAS tests"). Truncado para 60 headers (2026-07-14 a 2026-09-17) depois da absorção.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-16

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço confirmada hoje em ChatGPT, Claude, Gemini, Grok, DeepSeek, Mistral ou Meta. Grok 4.8 continua só comunicação de fundador (Musk, X), sem página de modelo, API ou preço da própria xAI.

GEO/AEO: um estudo novo, de fonte secundária única e sem corroboração (TechnologyChecker.io, telemetria Cloudflare Radar): `ClaudeBot` gera cerca de 20.583 páginas rastreadas por cada referral devolvido a um site, e 89,4% do tráfego de crawlers de IA serve treino ou fins mistos, não pesquisa/resposta em tempo real. Absorvido em `references/frameworks.md` §2 como directriz, não facto confirmado. Passagem diária pelos 13 motores feita, todos os `meta:` reescritos, nenhum parado há mais de 30 dias.

SEO/Google: sem mudança algorítmica confirmada na janela (dois rastreadores independentes apontam uma possível oscilação no início de Set, mas o Search Status Dashboard da Google não confirma; tratado como rumor, não incluído).

Ads Manager PT: décima primeira sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; sem achado novo, apenas repetição dos mesmos guias promocionais PT já conhecidos.

Implicações: (1) sem jogada nova de conteúdo ou pitch hoje; (2) o achado sobre `ClaudeBot`/crawl-to-refer reforça, sem mudar, a recomendação já existente de auditoria robots.txt (treino vs. resposta); (3) watch de AI ads em Portugal sem acção além de continuar a monitorizar; watches de comércio agente e API do Bing Webmaster Tools sem novidade.

Corrida completa.

## 2026-09-16

### 📊 Estudos & dados

- **`ClaudeBot` gera ~20.583 páginas rastreadas por cada referral devolvido; 89,4% do tráfego de crawlers de IA é treino/misto**: [TechnologyChecker.io](https://technologychecker.io/blog/robots-txt-ai-crawlers-blocking-report), actualização de Set 2026, metodologia declarada (telemetria Cloudflare Radar em 330 cidades/125+ países, amostra de 4.000+ ficheiros robots.txt processada por trimestre). `GPTBot` continua o crawler mais bloqueado em robots.txt. Fonte secundária única (`WebFetch` não tentado nesta sessão, achado via `WebSearch`), sem corroboração independente encontrada hoje: os números são direccionais, não confirmados por segunda fonte.

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: décima primeira sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): pesquisa de hoje só repetiu guias promocionais PT já conhecidos, sem caso real novo de nenhum dos dois lados; nenhuma fonte PT dedicada actualizou desde 13 Set.
- **Cloudflare**: sem desenvolvimento novo desde a entrada em vigor de ontem; alerta no topo do feed mantém-se com a recomendação de fecho de 15 Set, à espera de decisão do founder.

### 💡 Implicações para destaque.ai

- O achado do `ClaudeBot`/crawl-to-refer não muda o pitch nem a metodologia de auditoria: reforça com um número a recomendação já existente de tratar `ClaudeBot` como candidato natural a "bloquear treino, permitir resposta" no robots.txt de um cliente B2B SaaS PT; sem prazo, entra na próxima auditoria como contexto.
- Sem jogada nova no watch de AI ads em Portugal: décima primeira sessão sem caso de primeira mão confirma o padrão de retorno decrescente já registado; a única acção que falta continua a ser humana (registo real em ads.openai.com, país Portugal).
- Sem acção pendente no alerta Cloudflare: aguarda decisão do founder sobre fechar o bloco, já sem prazo activo.

### 🚨 Alerta ao founder

Sem item novo e material hoje. O alerta Ads Manager PT segue aberto sem escalar (décima primeira sessão sem caso de primeira mão); o alerta Cloudflare aguarda decisão do founder sobre fecho, registada a 15 Set.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Todos os 13 blocos de `references/engine_playbooks.md` (PT+EN) revistos hoje, linha `meta:` reescrita em todos. Dois com nota de substância: `chatgpt` (décima primeira sessão sem caso de primeira mão no Ads Manager PT, ver acima) e `grok` (sem desenvolvimento novo desde 13-14 Set: Grok 4.8 continua só comunicação de fundador). Os restantes onze (`claude`, `gemini`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`) sem mudança de mecânica confirmada hoje: revisão documentada em cada `meta:`, sem inventar movimento onde não houve. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Nenhum item novo hoje justifica etiqueta `[verificar de primeira mão]`: o achado TechnologyChecker.io é um número de terceiros sem fluxo de produto a percorrer, e o Cloudflare/Ads Manager PT já estão sinalizados em entradas anteriores.

### Manutenção

Research feito com `WebSearch` (cerca de 20 pesquisas dirigidas cobrindo Tier 1/1b, os dois watches específicos, a passagem por motor e os dois alertas abertos); sem tentativa de `WebFetch` directo nesta sessão, dado o padrão consistente de `EGRESS_BLOCKED` em sessões anteriores para os mesmos domínios (openai.com, help.openai.com, blog.cloudflare.com). Candidatos investigados e **descartados por já cobertos**: GPT-6 Astra (já em `models.md` desde 3 Set); correcção do preço do Claude Sonnet 5 e Claude Fable 5.1/Mythos 5.1 (já em `models.md`); migração DeepSeek-V4.1-Flash (já absorvida a 14 Set); Google Merchant Center conversational attributes (já conhecido, sem novidade de data PT); expansão do AI Overviews/generative UI (já nos blocos `google_aio`/`google_ai_mode`). Candidato descartado por ser rumor não confirmado: uma possível oscilação algorítmica da Google no início de Set, reportada por dois rastreadores independentes mas não confirmada pelo Search Status Dashboard da própria Google. Não é "mudança algorítmica confirmada" nos critérios desta rotina, não incluído. Watch agentic commerce: **sem novidade** (checkout in-chat continua US-only, sem mudança a ACP/UCP ou ao feed de comércio da OpenAI). Watch Bing Webmaster Tools AI Performance API: **sem novidade** (Microsoft continua a descrever a API como "planeada", sem data).

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tinha 60 headers de data antes desta entrada. Revista a entrada mais antiga (2026-07-12: confirmação do Search Central Live Deep Dive Europe em Barcelona; retirada dos group chats do ChatGPT). Nenhum dos dois itens é técnica, framework, ferramenta, métrica, modelo ou mudança de comportamento de vendor elegível para `references/`: o primeiro é um evento de calendário/networking, o segundo uma mudança de produto/UX sem ligação a mecânica de citação. Nada por absorver; truncado (2026-07-12 removido, ficam 2026-07-13 a 2026-09-16, 60 headers).

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-15

🚨 Alerta: a janela de opt-out da Cloudflare fechou hoje e a mudança já está em vigor (Training/Agent bloqueados por omissão em páginas com anúncios, domínios novos/clientes novos/tier Free); sem confirmação de impacto real ainda, e sem nenhum relato a contradizer o mecanismo. Recomendação: este alerta pode ser dado como cumprido, sem prazo pendente; ver bloco no topo do feed. O alerta do Ads Manager PT segue aberto, décima sessão consecutiva sem caso de primeira mão de nenhum dos dois lados.

Radar LLM/IA: Musk abandonou o lançamento do Grok 4.7 e anunciou o Grok 4.8 (2,5 biliões de parâmetros, nova stack C++) a terminar o treino esta semana, via X (13-14 Set); sem página de modelo, API ou preço publicados pela xAI, o Grok 4.6 continua em produção. Sem lançamento, deprecação ou mudança de preço confirmada em ChatGPT, Claude, Gemini, DeepSeek, Mistral ou Meta.

GEO/AEO: sem mecanismo novo confirmado hoje em nenhum dos 13 motores (passagem diária feita, todos os `meta:` reescritos, nenhum parado há mais de 30 dias).

SEO/Google: sem mudança algorítmica confirmada na janela.

Ads Manager PT: décima sessão consecutiva sem caso de primeira mão; único achado novo (soku.ai, gap de documentação sobre custom audiences na EEE) não resolve a questão central.

Implicações: (1) o alerta Cloudflare pode ser fechado pelo founder, sem acção pendente; a verificação de clientes na CDN passa a fazer parte da auditoria de rotina; (2) sem jogada nova de conteúdo ou pitch hoje; (3) watch de AI ads em Portugal sem acção além de continuar a monitorizar.

Corrida completa.

## 2026-09-15

### ⚙️ Mudanças nas plataformas

- **Cloudflare: bloqueio por omissão de crawlers Training/Agent em páginas com anúncios entra em vigor hoje, como agendado; sem confirmação de impacto real ainda**: a data anunciada em Jul 2026 cumpre-se hoje. Pesquisa dirigida encontrou uma nova vaga de artigos técnicos publicados precisamente hoje ([chudi.dev](https://chudi.dev/blog/cloudflare-block-ai-crawlers-september-15), [novaproxy.io](https://www.novaproxy.io/blog/cloudflare-will-block-ai-crawlers-by-default-on-september-15-2026-heres-what-actually-changes), royalplugins.com, hosting.com, pressbot.io, lovedby.ai, theaiinsider.tech, artificialintelligenceherald.com), todos a confirmar, nenhum a contradizer, a mesma mecânica já registada ontem: domínios novos, clientes novos e todos os clientes existentes no tier Free têm agora Training e Agent bloqueados por omissão em páginas com anúncios; clientes pagos com definições já configuradas não mudam automaticamente. `WebFetch` directo a blog.cloudflare.com continua bloqueado (`EGRESS_BLOCKED`). Não foi encontrado nenhum relato datado de hoje de um site a perder citações ou acesso de crawler por causa desta mudança especificamente, nem declaração de Google, Bing, OpenAI ou Anthropic sobre os seus próprios crawlers em resposta a ela. **Nota de precisão absorvida em `references/frameworks.md` §2**: pesquisa de hoje encontrou artigos que descrevem um toggle Cloudflare mais antigo e distinto, "Block AI bots", por omissão em domínios novos desde Jul 2025, sem condição de anúncios/tier — não é a mudança de categoria Training/Agent em páginas com anúncios de hoje, e os dois não devem confundir-se num audit. Actualização completa no bloco 🚨 ALERTA FUNDADOR: Cloudflare no topo do feed, com recomendação de fecho.
- **Grok: Musk abandona o Grok 4.7 e anuncia o Grok 4.8 (2,5 biliões de parâmetros)**: via X, 13-14 Set 2026, Musk anunciou que a xAI deixa cair o lançamento do Grok 4.7 (que tinha sido dado como "10 dias" a 11 Set) e passa a treinar directamente o Grok 4.8, um modelo de 2,5T parâmetros com uma nova stack em C++, a terminar o treino inicial esta semana antes de entrar na fase de aprendizagem por reforço; Musk situou o 4.7 (nunca lançado) como equivalente ao Opus 5.0, e apontou o 4.9 como "provavelmente classe Astra/Fable". Corroborado por múltiplas fontes independentes que seguem anúncios de Musk (CellCog, TeslaNorth, BigGo Finance, gncrypto.news, orcarouter.ai), todas convergentes na data e nos números; **sem página de modelo, identificador de API, preço ou nota de lançamento da própria xAI** — é comunicação de fundador em rede social, não anúncio Tier 1. O Grok 4.6 (12 Ago 2026) continua o modelo de produção em grok.com/X/API, sem mudança de mecânica de citação. Absorvido em `references/engine_playbooks.md`, bloco `grok` (PT+EN): `meta:` actualizado; sem mudança ao texto accionável do playbook porque não há produto lançado a descrever.
- **Ads Manager PT: décima sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): único achado novo é periférico — um artigo do soku.ai sobre um gap de documentação em audiências personalizadas na EEE, que implica indirectamente a abertura de um lote de mercados por volta de 1 Set sem nomear país — não resolve a questão central.

### 💡 Implicações para destaque.ai

- O alerta Cloudflare pode ser dado como cumprido pelo founder: a janela de acção (verificar clientes na CDN antes do corte) já não tem prazo pendente; a verificação de AI Crawl Control em qualquer cliente Cloudflare Free ou domínio novo passa a fazer parte do fluxo de auditoria de rotina (já reflectido em `references/frameworks.md` §2), não precisa de ficar como alerta activo — mas o founder decide se remove o bloco.
- O caso Grok 4.7→4.8 não muda o pitch nem a metodologia: é awareness de radar (o Grok não é um motor prioritário para B2B SaaS em Portugal); sem acção com prazo.
- Sem jogada nova no watch de AI ads em Portugal: décima sessão sem caso de primeira mão confirma o padrão de retorno decrescente já registado em sessões anteriores; a única acção que falta continua a ser humana (registo real em ads.openai.com, país Portugal).

### 🚨 Alerta ao founder

Sem item novo e material hoje que justifique um alerta novo. Os dois alertas já abertos foram actualizados: o da Cloudflare chega ao fim do seu prazo de acção hoje, sem impacto confirmado, com recomendação de fecho (ver bloco no topo); o do Ads Manager PT segue aberto, décima sessão sem caso de primeira mão, sem escalar.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Todos os 13 blocos de `references/engine_playbooks.md` (PT+EN) revistos hoje, linha `meta:` reescrita em todos. Dois com achado de substância: `chatgpt` (décima sessão sem caso de primeira mão, ver acima) e `grok` (Grok 4.7 abandonado por 4.8, ver acima). Os restantes onze (`claude`, `gemini`, `deepseek`, `mistral`, `llama`, `perplexity`, `google_aio`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`) sem mudança de mecânica confirmada hoje: revisão documentada em cada `meta:`, sem inventar movimento onde não houve. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set): nenhum "motor por rever" a sinalizar hoje.

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

Cloudflare continua sinalizado `[verificar de primeira mão]` desde ontem: candidato a leitura directa de blog.cloudflare.com assim que o proxy de rede desta sessão o permitir. Nenhum item novo hoje justifica nova etiqueta: o caso Grok 4.7/4.8 é comunicação de fundador, não um lançamento com fluxo de produto para verificar.

### Manutenção

Research feito com `WebSearch` (cerca de 20 pesquisas dirigidas cobrindo Tier 1/1b, os dois watches específicos, a passagem por motor e os dois alertas abertos) mais quatro tentativas de `WebFetch` directo (openai.com, dataiads.io, blog.cloudflare.com): todas bloqueadas (`EGRESS_BLOCKED`), mesmo padrão de sessões anteriores. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): correcção do aumento de preço do Claude Sonnet 5 cancelado (já em `models.md` desde 29 Ago); Claude Fable 5.1/Mythos 5.1 (já em `models.md` desde 3 Set); expansão dinâmica dos AI Overviews (já no bloco `google_aio` desde 27 Ago, reconfirmada a 11 Set); suspensão de site reputation abuse no EEE (já em 08-29); atributos conversacionais do Google Merchant Center (já conhecidos, sem novidade de data PT); Google Search Live (lançamento é de Set 2025/expansão global de Mar 2026, fora da janela). Candidato descartado por não ser verificável: o "toggle antigo" de bloqueio Cloudflare desde Jul 2025 mencionado por vários sites de conteúdo SEO — tratado como possível mecanismo distinto e não confirmado por fonte primária, registado como nota de precisão em `frameworks.md` §2 em vez de tratado como facto novo sobre o corte de hoje. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only, sem mudança a ACP/UCP ou ao feed de comércio da OpenAI. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe.

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tinha 61 headers de data com esta entrada (um acima do limiar de 60): revista a entrada mais antiga prestes a sair (2026-07-11: GPT-5.6 GA Sol/Terra/Luna, defaults por tier). Já bem absorvida: a GA do GPT-5.6 e os IDs de API (`gpt-5.6-sol`/`terra`/`luna`) estão em `references/models.md` (secção OpenAI, confirmado por grep hoje), incl. o mapping do Deck Builder; o próprio texto da entrada de 07-11 já registava essa absorção na altura. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-07-12 a 2026-09-15) depois da absorção.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-14

🚨 Alerta: a Cloudflare confirma o bloqueio por omissão de crawlers de treino/agente em páginas com anúncios a partir de amanhã (15 Set), para domínios novos, clientes novos e tier Free: sobrepõe-se a um `robots.txt` permissivo na camada de CDN. Acção recomendada hoje/amanhã: verificar a definição AI Crawl Control em qualquer cliente activo atrás da Cloudflare. Ver bloco no topo do feed.

Radar LLM/IA: a migração do DeepSeek executou-se como agendado (04:00 UTC hoje): `deepseek-v4-pro` e o já retirado `deepseek-v4-flash` respondem agora com o V4.1-Flash (`deepseek-flash`); actualizado o mapping do Deck Builder. Grok 4.7 continua por lançar, sem novidade além do já sabido. Sem mudança de modelo default em ChatGPT, Claude, Gemini, Copilot ou Mistral.

GEO/AEO: lacuna de metodologia encontrada e corrigida na passagem diária por motor: a "generative UI" da Google (layouts interactivos, quizzes) chegou também ao AI Overviews por volta de 19-20 Ago 2026, não só ao AI Mode, e nunca tinha sido absorvida no playbook; corrigido hoje. Sem estudo novo com amostra/metodologia verificável nesta janela (uma alegação atribuída a um estudo Wynter não foi possível confirmar e não entrou no feed).

SEO/Google: sem mecanismo novo confirmado hoje além do já registado.

Ads Manager PT: nona sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; mais agregadores a repetir a mesma alegação sem caso novo.

Implicações: (1) Cloudflare é a prioridade da semana: verificar clientes na CDN antes de amanhã; (2) confirmar o mapping DeepSeek no próximo fetch do Deck Builder; (3) sem jogada nova de conteúdo hoje.

Corrida completa.

## 2026-09-14

### ⚙️ Mudanças nas plataformas

- **Cloudflare confirma bloqueio por omissão de crawlers de treino/agente em páginas com anúncios, a partir de 15 Set 2026 (amanhã)**: domínios novos, clientes novos e todos os clientes existentes no tier Free passam a ter os crawlers de categoria Training e Agent bloqueados por omissão em qualquer página com anúncios; Search continua permitido por omissão. Um crawler multi-função (Googlebot, Bingbot, Applebot) fica bloqueado também se o Training for bloqueado. Site owners podem desactivar a definição em Security antes do prazo. Upgrade de "watch corroborado" (12 Set) para "confirmado por corroboração cruzada" hoje: `WebFetch` directo a blog.cloudflare.com continua bloqueado (`EGRESS_BLOCKED`), mas 9+ fontes independentes sem nenhuma a contradizer, incl. [TechCrunch](https://techcrunch.com/2026/07/01/cloudflares-new-policy-pushes-ai-companies-to-pay-for-publishers-content/) e [Engadget](https://www.engadget.com/2207360/cloudflare-will-filter-out-web-crawlers-that-serve-ai-companies/), que cobriram o anúncio original em Jul 2026. **[verificar de primeira mão]**: ler blog.cloudflare.com directamente assim que o proxy desta sessão o permitir, para confirmar o texto exacto. Absorvido em `references/frameworks.md` §2 (secção reescrita) e `methodology-changelog.md` (entrada 2026-09-14): é um gatilho de evolução metodológica aplicado, não só um item de news-feed. **Nota de processo**: a prosa correspondente em `SKILL.md` §7 do audit workflow e § Methodology evolution gatilho 5 fica pendente: um commit `daily:` que toque `SKILL.md` está fora dos caminhos permitidos por `.github/workflows/routine-automerge.yml` e travaria o automerge de toda a corrida de hoje. Fica registado em `methodology-changelog.md` para uma sessão com mandato para editar `SKILL.md` directamente aplicar a prosa.
- **DeepSeek: migração executada como agendado**: desde as 04:00 UTC de hoje, `deepseek-v4-pro` responde com o DeepSeek-V4.1-Flash (`deepseek-flash`), à tarifa do Flash, "até o V4.1-Pro lançar" (termos da própria DeepSeek, citados por agregadores); o `deepseek-v4-flash` antigo já estava encaminhado para lá desde 10 Set 2026. `WebFetch` directo a api-docs.deepseek.com continua bloqueado; corroborado por 5+ fontes secundárias independentes (rastreadores de changelog, apidog, benchlm.ai, shattered.io) convergentes na mesma cadeia de encaminhamento e datas. Absorvido em `references/models.md` (secção DeepSeek + Deck Builder API mappings, coluna `deepseek` actualizada de `deepseek-v4-flash` para `deepseek-flash`) e no bloco `deepseek` de `engine_playbooks.md` (PT+EN).
- **Ads Manager PT: nona sessão consecutiva sem caso de primeira mão** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): mais agregadores internacionais (LocalAds, Index Lab, digitalapplied.com, segundo artigo do soku.ai) repetem a leitura "Available desde 2 Set, 52 países" sem nenhum caso real de conta PT associado. Sem valor probatório novo.

### 📄 Lacuna de metodologia corrigida (passagem diária por motor)

- **Google AI Overviews ganhou "generative UI" (layouts visuais interactivos, quizzes de prática) por volta de 19-20 Ago 2026, não só o AI Mode**: nunca tinha sido absorvido no playbook `google_aio`. Achado durante a passagem diária de hoje, não notícia da janela de 24-48h: sinalizado como tal para não sugerir movimento que não houve hoje. Fonte: [Search Engine Journal](https://www.searchenginejournal.com/google-expands-generative-ui-beyond-ai-mode-into-ai-overviews/586452/), corroborado por techwyse.com e storyboard18.com (`WebFetch` bloqueado). Absorvido em `references/engine_playbooks.md`, bloco `google_aio` (PT+EN): novo item 6 em "Faz:"/"Do:" sobre estruturar conteúdo instrucional em passos discretos.

### 💡 Implicações para destaque.ai

- O bloqueio da Cloudflare é a jogada da semana: qualquer cliente activo cujo DNS/CDN seja Cloudflare precisa de uma verificação da definição AI Crawl Control hoje ou amanhã, antes de a janela de opt-out fechar (15 Set); um `robots.txt` já auditado como correcto deixa de ser garantia sozinho para esse cliente.
- A migração do DeepSeek não muda o pitch para clientes B2B SaaS em Portugal (relevância APAC baixa), mas o Deck Builder já aponta ao ID correcto (`deepseek-flash`) a partir do próximo fetch: sem acção adicional.
- Sem jogada nova de conteúdo/pitch a partir da lacuna do Google AI Overviews: é awareness de superfície para clientes com conteúdo instrucional/comparativo, sem prazo.

### 🚨 Alerta ao founder

Item novo e material hoje: o bloqueio da Cloudflare (ver bloco 🚨 ALERTA FUNDADOR: Cloudflare no topo do feed), pelo prazo apertado (amanhã) e por poder já afectar clientes correntes atrás da Cloudflare. O alerta já aberto (Ads Manager PT) foi actualizado com a "Actualização 14 Set 2026": nona sessão sem caso de primeira mão, sem escalar.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Todos os 13 blocos de `references/engine_playbooks.md` (PT+EN) revistos hoje, linha `meta:` reescrita em todos. Dois só com achados de substância: `google_aio` (generative UI, ver acima) e `deepseek` (migração executada, ver acima). Os restantes onze (`chatgpt`, `claude`, `gemini`, `grok`, `mistral`, `llama`, `perplexity`, `google_ai_mode`, `copilot`, `meta_ai`, `copilot_bing`) sem mudança de mecânica confirmada hoje: revisão rápida documentada em cada `meta:`, sem inventar movimento onde não houve. Nenhum bloco parado há mais de 30 dias (todos revistos diariamente desde pelo menos 8 Set).

### Aprendizagem interna

Sem acesso aos dados de exportação do Tracker nesta sessão (mesma limitação de sessões anteriores): sem leitura de mecanismo nem de resultado hoje.

### Verificação de primeira mão

O item Cloudflare está sinalizado `[verificar de primeira mão]` acima: é candidato a leitura directa assim que o proxy de rede desta sessão o permitir, dado o peso prático (audit workflow) da alegação.

### Manutenção

Research feito com `WebSearch` (12 pesquisas dirigidas cobrindo Tier 1/1b, watches específicos e a passagem por motor) mais duas tentativas de `WebFetch` directo (openai.com, blog.cloudflare.com): ambas bloqueadas (`EGRESS_BLOCKED`), mesmo padrão de sessões anteriores. Um candidato descartado por não ser verificável: uma alegação atribuída a "Wynter, 2026" (68% dos compradores B2B começam a pesquisa num chatbot de IA) não teve amostra, metodologia nem confirmação directa em nenhuma pesquisa adicional: possível artefacto da camada de sumarização do `WebSearch`; não incorporado, per critério de exclusão "sem dados verificáveis". Um segundo candidato (Search Engine Land, "25 milhões de impressões, 42 clientes", CTR -61% AIO/+35% orgânico citado/+91% pago citado) tem os mesmos números já absorvidos em `benchmarks.md` §13 (Seer Interactive): tratado como o mesmo estudo reapresentado, não uma fonte nova, e não duplicado.

**Absorção (passo 1 de manutenção, antes do truncate)**: news-feed.md tinha 61 headers de data com esta entrada (um acima do limiar de 60): revista a única entrada prestes a sair no truncate (2026-07-10: GPT-Live e a GA do GPT-5.6). Ambos os itens já estavam bem absorvidos: GPT-Live está em `references/models.md` linha 56 (secção OpenAI), a GA do GPT-5.6 está reflectida em todo o `models.md` desde sessões muito anteriores, e o paper académico da entrada (arXiv:2606.20065, benchmark multi-marca) já está em `references/benchmarks.md` (URL na entrada). Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-07-11 a 2026-09-14) depois da absorção.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-13

Radar LLM/IA: DeepSeek-V4.1-Flash confirmado hoje por nome de domínio oficial (deepseek.com/en/news/deepseek-v4-1-flash/), não apenas por agregadores; migração de todo o tráfego `deepseek-v4-pro` mantém-se agendada para amanhã (04:00 UTC, 14 Set), a confirmar na próxima corrida. Grok 4.7 continua por lançar: Musk (11 Set) atribuiu o atraso a um problema de treino por reforço (penalização excessiva de respostas longas), não a nova data; Grok 4.6 continua o modelo de produção.

GEO/AEO: um estudo novo com dados (Uberall via Search Engine Journal — 120 mil+ menções de IA em 3.793 localizações, 5 modelos, 5 verticais: volume de reviews prevê melhor a menção em IA do que a nota média; contagem de fotos é o sinal mais forte para restaurantes/dentistas). Dois papers académicos sobre defesas contra GEO manipulativo (arXiv:2609.02964 "GEO Defender", já absorvido 12 Set, e arXiv:2609.02316 "Counter-GEO-Bench", novo hoje: defesas actuais reduzem o sucesso de ataques em no máximo 5,7%): awareness, sem gatilho de metodologia.

SEO/Google: sem mecanismo novo; a Search Engine Roundtable (11 Set, via Robby Stein) reconfirmou o comportamento de expansão dinâmica AIO→AI Mode já documentado no bloco `google_aio` desde 27 Ago — não é notícia nova, é a mesma mecânica a ser relatada de novo.

Ads Manager PT: oitava sessão consecutiva sem caso de primeira mão de nenhum dos dois lados; detalhe novo (não resolutivo): as duas marcas PT confirmadas compraram via as suas próprias agências de meios (Arena Media, Social Animals), não via Cosmo5.

Watches: Cloudflare (2 dias para 15 Set, sem clareza nova); Bing Webmaster AI Performance API sem novidade; comércio agéntico sem novidade.

Implicações: (1) sem jogada nova para clientes hoje; (2) confirmar amanhã a migração DeepSeek e por volta de 15 Set o bloqueio Cloudflare.

Corrida completa.

## 2026-09-13

### 📊 Estudos & dados

- **Uberall (via Search Engine Journal): volume de reviews prevê presença em respostas de IA melhor do que a nota média, em todas as verticais e modelos testados** — [Search Engine Journal](https://www.searchenginejournal.com/ai-signals-multi-location-uberall-spa/587988/) (início de Set 2026, data exacta de publicação não confirmada pela cobertura disponível; `WebFetch` bloqueado, achado via `WebSearch`). Estudo de vendor (Uberall vende gestão de listagens multi-localização) sobre 120.000+ menções de IA em 3.793 localizações, 5 modelos (incl. ChatGPT, Perplexity), 5 verticais: o volume de reviews é o preditor mais forte de uma localização ser mencionada por um modelo de IA, mais do que a classificação em estrelas, de forma consistente nas 5 verticais e nos 5 modelos. A contagem de fotos é o preditor mais forte para restaurantes, o sinal mais forte para clínicas dentárias e o terceiro mais forte para bancos. Absorvido em `references/benchmarks.md` §49.

### ⚙️ Mudanças nas plataformas

- **DeepSeek-V4.1-Flash confirmado por nome de domínio oficial, migração de tráfego mantém-se agendada para amanhã**: dois agentes de pesquisa independentes hoje localizaram por nome a página oficial da DeepSeek (`deepseek.com/en/news/deepseek-v4-1-flash/`), não apenas o URL de `api-docs.deepseek.com` já citado a 12 Set; ainda não lida directamente (`WebFetch` bloqueado), mas o domínio oficial está agora nomeado de forma consistente por duas pesquisas separadas, não inferido só de agregadores. A migração de todo o tráfego de `deepseek-v4-pro` para o V4.1-Flash mantém-se agendada para as 04:00 UTC de 14 Set 2026 (amanhã): a confirmar na próxima sessão antes de mexer no mapping do Deck Builder. Absorvido em `references/models.md` (secção DeepSeek) e `references/engine_playbooks.md` (bloco `deepseek`, PT+EN).
- **Grok 4.7 continua por lançar; Musk dá pela primeira vez uma razão técnica, não só um adiamento de data**: a 11 Set 2026 Musk atribuiu o atraso a um problema de treino por reforço (a penalização de respostas longas foi excessiva, levando o modelo a abandonar problemas que conseguia resolver), em vez de apontar nova data de lançamento (datastudios.org, atoms.dev, orcarouter.ai; `WebFetch` bloqueado, cross-corroborado via `WebSearch`). O Grok 4.6 continua o modelo de produção; sem model card, preço ou entrada em docs.x.ai. Absorvido no bloco `grok` de `engine_playbooks.md` (PT+EN).
- **Alerta Ads Manager PT: detalhe novo sobre o canal real de compra, sem resolver a questão central** (ver actualização completa no bloco 🚨 ALERTA FUNDADOR no topo do feed): as duas marcas PT já confirmadas (Continente, Robbialac) compraram anúncios no ChatGPT através das suas próprias agências de meios habituais (Arena Media, Social Animals), não através da Cosmo5, a parceira alfa designada pela própria OpenAI para Portugal e Espanha. Absorvido em `references/ai_ads.md` (secção ChatGPT + Last refresh) e no bloco `chatgpt` de `engine_playbooks.md` (PT+EN).
- **Reconfirmação (não mecanismo novo): a Search Engine Roundtable volta a descrever, a 11 Set 2026, o push por omissão de AI Overviews expandido para AI Mode completo** ([Search Engine Roundtable](https://www.seroundtable.com/google-ai-overviews-push-ai-mode-responses-41974.html), 11 Set 2026; `WebFetch` bloqueado, achado via `WebSearch`; citando Robby Stein da Google). O mecanismo descrito (a caixa "Pergunta o que quiseres" abre automaticamente nas queries onde os sistemas da Google julgam ser útil, sem o utilizador clicar em "Mostrar mais") é o mesmo já documentado no bloco `google_aio` de `engine_playbooks.md` desde 27 Ago 2026, com a mesma fonte (Robby Stein). Tratado como segunda confirmação, não como facto novo: nenhum texto accionável foi reescrito, só o `meta:` dos blocos `google_aio`/`google_ai_mode` (PT+EN), por honestidade de "não inventar movimento".

### 📄 Research académico

- **"Counter-GEO-Bench: Evaluating Defenses Against Information-Distorting Generative Engine Optimization"** — arXiv:2609.02316 (submetido 2 Set 2026, mesma semana do já absorvido "GEO Defender"; achado via `WebSearch`, leitura directa bloqueada). Paper de benchmark/avaliação, não um novo método de defesa: testa três defesas prontas contra ataques de GEO manipulativo e conclui que reduzem o sucesso do ataque em, no máximo, 5,7% (relativo) — ou seja, as defesas actuais são fracas. Preprint único, sem revisão por pares, nenhum motor confirmado a usar nenhuma das duas defesas em produção. Absorvido em `references/frameworks.md` §9, junto ao "GEO Defender": os dois papers, lidos em conjunto, apontam a mesma direcção (interesse académico real, defesas ainda imaturas), reforçando sem mudar o pitch já existente de GEO white-hat.
- **Nota, não absorvida como GEO**: um paper de research da Google DeepMind/UMass Amherst/UT Austin propõe um "autoregressive ranker" a substituir a arquitectura em duas fases (dual-encoder + cross-encoder) usada em pipelines de pesquisa/IA ([Search Engine Journal](https://searchenginejournal.com/google-deepmind-develops-new-ai-search-ranking-model/589062/), 10 Set 2026; `WebFetch` bloqueado). É investigação, não uma mudança de produção confirmada em nenhum dos 13 motores; sem data de deployment. Registado como watch conceptual, não absorvido em `frameworks.md`: a rever se algum motor confirmar adopção.

### 💡 Implicações para destaque.ai

- O estudo Uberall (reviews > estrelas para presença em IA) é accionável para clientes multi-localização (retalho, clínicas, restauração): a jogada é recomendar geração de reviews como prioridade sobre gestão de rating nas próximas conversas de onboarding com este perfil de cliente; sem prazo forçado, mas a incluir no próximo checklist de auditoria para clientes multi-loja.
- O detalhe Arena Media/Social Animals no alerta Ads Manager PT muda ligeiramente a pergunta a fazer a um cliente interessado em anúncios no ChatGPT: em vez de "achas que a Cosmo5 já vos consegue ligar", a pergunta é "a vossa agência de meios já vos perguntou sobre isto" — mas continua sem existir prova de self-serve direto, por isso a recomendação à carteira mantém-se inalterada: awareness, sem jogada de pitch nova.
- Sem prazo novo a marcar esta semana além dos dois já conhecidos: confirmar a migração do DeepSeek amanhã (14 Set) e o bloqueio da Cloudflare por volta de 15 Set.

### 🚨 Alerta ao founder

Sem novo item que cruze o limiar de "mudaria a agenda da semana dele" hoje. O alerta já aberto (Ads Manager PT) foi actualizado no bloco 🚨 ALERTA FUNDADOR no topo do feed com a "Actualização 13 Set 2026": detalhe novo (Arena Media/Social Animals em vez de Cosmo5), sem prazo novo, sem caso de primeira mão de nenhum dos dois lados, sem escalar.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Passagem pelos 13 blocos (PT+EN, 26 no total, `meta:` reescrita em todos com a data de hoje; nenhum bloco a aproximar-se do limiar de 30 dias, todos revistos ontem):

- **chatgpt** · externo: Ads Manager PT com detalhe novo (Arena Media/Social Animals, ver acima), sem resolver o alerta; GPT-6 Astra continua em rollout faseado sem mudança de mecânica de citação divulgada.
- **grok** · externo: Grok 4.7 continua por lançar; Musk dá pela primeira vez uma razão técnica para o atraso (ver acima), não uma nova data; Grok 4.6 continua o modelo de produção.
- **deepseek** · externo: V4.1-Flash confirmado por domínio oficial (ver acima); migração de tráfego amanhã, a confirmar.
- **google_aio, google_ai_mode** · externo: reconfirmação (não facto novo) do mecanismo AIO→AI Mode já absorvido a 27 Ago 2026 (ver acima); watch da Merchant Center sem novidade hoje.
- **claude, gemini, mistral, llama, perplexity, copilot, copilot_bing** (7 motores) · externo: nenhuma mudança de mecânica de citação/retrieval/crawler confirmada hoje, confirmado por dois agentes de research dedicados revendo changelogs/docs de cada vendor um a um. Mistral publicou actualização à OCR API (`include_blocks`) e o Leanstral 1.5, sem ligação a retrieval/citação; Anthropic publicou relatório de threat intelligence (11 Set) e lançou uma release do Claude Code (v2.1.269, 11 Set), nenhum ligado a mecânica de pesquisa/citação; Perplexity publicou um paper de research ("Q2D-Web", 9 Set) sobre avaliação de retrievers, awareness sem mudança de produto confirmada.
- **meta_ai** · externo: nenhuma mudança confirmada; o lançamento do assistente "Muse" da Meta Superintelligence Labs (8-10 Set) é a linha fechada separada já registada em `models.md`, não este Meta AI.
- **interno** (todos os 13 motores): sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado).
- **idade**: todos os 26 blocos revistos ontem (2026-09-12); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por Tier 1/1b/watches + seguimento do alerta Ads Manager PT; outro por Tier 2-5 + passagem por motor), usando `WebSearch` com cross-corroboração; o segundo agente usou também o próprio `news-feed.md` como baseline para evitar duplicar itens já absorvidos até 12 Set. `WebFetch` directo continua bloqueado (`EGRESS_BLOCKED`) pelo proxy de rede desta sessão para todos os domínios tentados por ambos os agentes, incl. help.openai.com, ads.openai.com, leak.pt, adclickgroup.com, briefing.pt, ruadebaixo.com, boomer.pt, deepseek.com, api-docs.deepseek.com, docs.x.ai, docs.mistral.ai, peec.ai, blog.cloudflare.com, ahrefs.com, searchengineland.com, searchenginejournal.com, otterly.ai, profound.so, developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai, arxiv.org. Tier 1 (anúncios oficiais): sem post novo dentro da janela nos sete blogs primários verificados; verificado explicitamente motor a motor, silêncio confirmado, não omitido. Tier 1b: DeepSeek-V4.1-Flash é o único item de preço/modelo com confirmação reforçada hoje (ver acima); nenhum outro lançamento, deprecação ou mudança de preço de modelo confirmado por fonte primária na janela de 11-13 Set. Tier 2 (Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly, Peec.ai): um estudo novo (Uberall via SEJ, ver acima); um candidato descartado por ser o mesmo estudo Ten Speed/Peec AI já absorvido a 6 Set (`benchmarks.md` §40), reportado de novo com um corte de dados ligeiramente diferente (24% de citações de páginas de produto), não tratado como item novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem item novo verificável dentro da janela estrita; um candidato de Marie Haynes sobre uma possível atualização do Google a 3-4 Set foi encontrado mas excluído por ser explicitamente descrito como não confirmado pela própria autora. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): um candidato sobre "envenenamento de pesquisa de IA" (~215 mil páginas fabricadas para ganhar citações) encontrado mas sem data fiável dentro da janela via `WebSearch`; não incorporado por falta de data verificável, sinalizado para revisão dirigida numa próxima sessão. Tier 5: dois papers académicos (ver secção académica). Watch agentic commerce: sem novidade, checkout in-chat continua US-only, ACP/UCP sem update, waitlist da OpenAI sem confirmação de fecho. Watch AI ads: item central continua a ser o alerta Ads Manager PT (ver acima). Watch Bing Webmaster Tools AI Performance API: sem novidade, confirmado de novo hoje: API ainda não existe. Watch Cloudflare: sem cobertura nova além da já conhecida a 12 Set; 2 dias para o efectivo de 15 Set, sem leitura directa possível ainda.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar). Entrada mais antiga prestes a sair: 2026-07-09. Revista antes de truncar: continha quatro itens, todos já resolvidos. Dois já absorvidos em sessões anteriores: o estudo "ChatGPT domina 92% do tráfego de referência de LLMs" (`benchmarks.md`/`metrics.md`) e o preprint de Zatuchin sobre concentração de citações em domínios de terceiros (`benchmarks.md` §48, absorvido a 12 Set a partir desta mesma entrada antes de sair). Dois avaliados e deliberadamente não absorvidos, sem lacuna genuína: o lançamento do GPT-Live (modelos de voz full-duplex) é awareness sem mecânica de citação e está hoje superado por lançamentos posteriores (GPT-6 Astra); o lançamento das "platform properties" no Search Console já tinha sido avaliado e descartado no ciclo de truncate de 12 Set (mesma funcionalidade, mencionada de novo nesta entrada por recuperação de um registo antigo mal escrito), sem categoria correspondente em `tools.md` nem jogada de pitch identificada. Truncado para 60 headers (2026-07-10 a 2026-09-13) depois da verificação.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje: os dois papers académicos (GEO Defender, Counter-GEO-Bench) e o watch da Cloudflare ficam registados como watch/awareness, não como gatilho accionado.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

Domingo → sem drafts semanais.

## 2026-09-12

### ⚙️ Mudanças nas plataformas

- **DeepSeek-V4.1-Flash sobe de rumor a release material corroborado, ainda sem leitura directa**: lançado 10 Set 2026 (`deepseek-flash`), 552B parâmetros MoE, arquitectura causal encoder-decoder, contexto até 1M tokens; preço reportado $0,15 input / $0,60 output por milhão de tokens fora de pico, $0,30/$1,20 em pico (mesma janela de pico 01:00-04:00 e 06:00-10:00 UTC já usada para o `deepseek-v4-flash` actual); cache a $0,003/$0,006. Todo o tráfego de `deepseek-v4-pro` passa a ser servido por este modelo a partir das 04:00 UTC de 14 Set 2026. Um URL do domínio oficial foi identificado (api-docs.deepseek.com/news/news260910/) mas `WebFetch` continua bloqueado (`EGRESS_BLOCKED`) nesta sessão; 3+ fontes secundárias independentes (Dataconomy, TechBriefly, eesel AI, DeepInfra, CellCog) convergem nos mesmos números. Sobe de "candidato de agregador" (11 Set) para "release material, URL oficial identificado, não confirmado por leitura directa". Absorvido em `references/models.md` (secção DeepSeek): a tabela de preços e o mapping do Deck Builder mantêm-se em `deepseek-v4-flash` até a migração de 14 Set passar e poder ser confirmada.
- **OpenAI nomeia a Adform parceira de tecnologia pan-europeia para ChatGPT Ads**: anunciado 10 Set 2026, com Volkswagen e Vodafone como testers do lado da marca ([ppc.land](https://ppc.land/adform-gains-chatgpt-ads-access-for-clients-as-openai-enters-europe/), [ExchangeWire](https://www.exchangewire.com/blog/2026/09/10/adform-is-one-of-openais-technology-platform-partners-as-chatgpt-ads-arrive-in-europe/), [MarTechSeries](https://martechseries.com/sales-marketing/programmatic-buying/adform-is-one-of-openais-technology-platform-partners-as-chatgpt-ads-arrive-in-europe/); três fontes independentes, `WebFetch` bloqueado, cross-corroborado via `WebSearch`). É infra-estrutura de compra pan-europeia, não confirmação por país: soma-se a Cosmo5 (fase alfa PT/ES) como segundo parceiro nomeado, mas não resolve o estado disputado do self-serve em Portugal. Absorvido em `references/ai_ads.md` (secção ChatGPT).
- **Novas alegações PT de acesso self-serve, sem caso real (12 Set 2026)**: vários sites portugueses de marketing/SEO (Infinidata, Let's Make It Digital, e-konomista.pt, marketeer.sapo.pt, TugaTech) publicaram guias a afirmar acesso aberto a qualquer empresa PT desde 31 Ago 2026; nenhum descreve um caso real de registo completado, perfil de conteúdo promocional (vendem gestão de ChatGPT Ads), `WebFetch` bloqueado a todos. Tratado como não fiável: ver alerta actualizado no topo do feed ("Actualização 12 Set 2026").
- **Google Merchant Center ganha três secções novas de "AI Performance Insights"**: intenção de pesquisa em IA, termos de pesquisa em IA e atributos conversacionais, reportado 9 Set 2026 ([relevantaudience.com](https://www.relevantaudience.com/ecommerce-marketing/merchant-center-ai-performance-three-new-sections/), [Search Engine Land](https://searchengineland.com/google-launches-ai-performance-insights-and-conversational-attributes-in-merchant-center-478108); `WebFetch` bloqueado, 2x corroborado via `WebSearch`). Continuação do rollout regional iniciado em Jul 2026; disponibilidade para contas PT não confirmada nesta sessão. Absorvido em `references/commerce_playbooks.md` (Superfície 2, Google Shopping).
- **Watch da Cloudflare sobe de fonte única a 5+ fontes secundárias convergentes, ainda sem leitura directa**: bloqueio por omissão de crawlers de treino/agente em páginas com anúncios, a partir de 15 Set 2026, para clientes novos/free-tier, agora descrito de forma consistente por chudi.dev, crawl-lab.com, fastcrw.com, aichatdaily.com e proxycove.com (`WebFetch` a blog.cloudflare.com continua bloqueado). Um destes (technology.org) data o anúncio original a 3 Jul 2026, o que reenquadra isto como uma mudança já anunciada a entrar em vigor, não uma notícia nova. Actualizado em `references/frameworks.md` §2: a confirmar directamente por volta de 15 Set 2026.

### 📄 Research académico

- **"When Optimization Becomes Manipulation: Defending Generative Search against Malicious Generative Engine Optimization"** — arXiv:2609.02964 (submetido 2 Set 2026, achado via `WebSearch`, título/resumo corroborado em dois agregadores independentes, leitura directa bloqueada). Propõe "GEO Defender", que reportadamente reduz a taxa de sucesso de ataques adversariais de GEO de 50,32% para 6,20%, mantendo 94,12% do uso legítimo de evidência. Preprint único, sem revisão por pares, sem confirmação de nenhum motor a usar algo semelhante em produção. Absorvido em `references/frameworks.md` §9 como sinal de que os motores/investigação estão a começar a construir defesas especificamente contra táctica manipulativa de GEO, não contra GEO legítimo.

### 💡 Implicações para destaque.ai

- O watch da Cloudflare passa a accionável: ler blog.cloudflare.com directamente por volta de 15 Set 2026 para confirmar ou descartar; se confirmado, entra como gatilho de evolução metodológica (`SKILL.md` § Methodology evolution) por mudar uma regra de acesso de crawler à frente do `robots.txt` de qualquer cliente atrás da Cloudflare — sem prazo antes de 15 Set, mas a marcar na agenda dessa semana.
- O paper "GEO Defender" reforça, sem mudar, o pitch já existente de GEO white-hat/estrutural: não há jogada nova a propor a clientes, é awareness para responder com confiança se um cliente perguntar sobre "penalizações" em IA.
- O alerta do Ads Manager PT continua sem jogada nova pela sétima sessão consecutiva: sem acção adicional além da já registada.

### 🚨 Alerta ao founder

Sem novo item que cruze o limiar de "mudaria a agenda da semana dele" hoje. O alerta já aberto (Ads Manager PT) foi actualizado no bloco 🚨 ALERTA FUNDADOR no topo do feed com a "Actualização 12 Set 2026": dois dados novos (Adform; alegações PT sem caso real), nenhum a resolver a questão, sem prazo novo, sem escalar.

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Passagem pelos 13 blocos (PT+EN, 26 no total, `meta:` reescrita em todos com a data de hoje; nenhum bloco a aproximar-se do limiar de 30 dias, todos revistos ontem):

- **chatgpt** · externo: sem mecanismo novo confirmado hoje (Labrador/fan-out de 4 Set continua sem segunda fonte independente); Adform e alegações PT sem caso real entram no dossier do alerta sem o resolver (ver acima); GPT-6 Astra continua em rollout faseado.
- **deepseek** · externo: DeepSeek-V4.1-Flash sobe de candidato fraco a release material corroborado (ver acima); nenhuma mudança de mecânica de citação.
- **google_aio** · externo: sem mudança nova hoje; redesenho DMA de 8 Set já reflectido.
- **google_ai_mode** · externo: sem mudança nova hoje; watch novo da Merchant Center (ver acima) registado, sem ligação directa confirmada à mecânica deste bloco.
- **claude, gemini, grok, mistral, llama, perplexity, copilot, copilot_bing** (8 motores) · externo: nenhuma mudança de mecânica de citação/retrieval/crawler confirmada hoje, confirmado por dois agentes de research dedicados revendo changelogs/docs de cada vendor e os 13 motores um a um. Grok 4.7 continua por lançar apesar de Musk ter apontado hoje (12 Set) como data: múltiplos rastreadores independentes confirmam ausência de model card/preço/API em docs.x.ai.
- **meta_ai** · externo: nenhuma mudança confirmada.
- **interno** (todos os 13 motores): sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado).
- **idade**: todos os 26 blocos revistos ontem (2026-09-11); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por Tier 1/1b/watches + seguimento do alerta Ads Manager PT; outro por Tier 2-5 + passagem por motor), usando `WebSearch` com cross-corroboração. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados por ambos os agentes, incl. help.openai.com, ads.openai.com, leak.pt, adclickgroup.com, briefing.pt, infinidata.pt, e-konomista.pt, marketeer.sapo.pt, api-docs.deepseek.com, docs.x.ai, peec.ai, blog.cloudflare.com, ahrefs.com, searchengineland.com, searchenginejournal.com, otterly.ai, profound.so, developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai. Tier 1 (anúncios oficiais): sem post novo dentro da janela nos sete blogs primários verificados. Tier 1b: DeepSeek-V4.1-Flash é o único item de preço/modelo confirmado (ver acima); Grok 4.7 continua sem model card; Anthropic publicou relatório de threat intelligence (11 Set, disrupção de uso malicioso do Claude) e a OpenAI reverteu posição pública sobre regulação de segurança de IA nos EUA (11 Set): ambos sem ligação a GEO/SEO, registados aqui só por completude, não incorporados como itens accionáveis. Tier 2 (Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly, Peec.ai): sem post novo com dados distintos dentro da janela. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem item novo verificável dentro da janela (o roundup mais recente de Aleyda Solis é de 6 Set, fora da janela). Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): sem item verificável específico da janela. Tier 5: um paper com ângulo prático de GEO dentro dos 30 dias (ver secção académica); nenhum outro candidato qualificado. Watch agentic commerce: item novo, ver Merchant Center acima; ACP/UCP sem actualização desde Mar/Abr 2026; waitlist de feeds da OpenAI continua fechada, sem confirmação de fecho. Watch AI ads: item central continua a ser o alerta Ads Manager PT, com o dado novo da Adform (ver acima); resto do panorama (Google AI Mode, Microsoft, Perplexity) sem novidade na janela. Watch Bing Webmaster Tools AI Performance API: sem novidade, confirmado de novo hoje: API ainda não existe.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar). Entrada mais antiga prestes a saír: 2026-07-08. Revista antes de truncar: continha três itens. Um já absorvido (ChatGPT 92,4% do tráfego de referência LLM, `benchmarks.md`/`metrics.md`). Um absorvido hoje: o preprint de Zatuchin sobre concentração de citações em poucos domínios de terceiros (85,7% para terceiros, 80% em 18% dos domínios), agora `references/benchmarks.md` §48. Um avaliado e deliberadamente não absorvido: o lançamento de "platform properties" no Search Console (contas sociais/vídeo sem site próprio) é uma funcionalidade de nicho, sem categoria correspondente em `tools.md` (focado em ferramentas de tracking GEO, não em funcionalidades clássicas do Search Console) e sem jogada de pitch identificada na altura nem hoje: deixado cair conscientemente, não por omissão. Truncado para 60 headers (2026-07-09 a 2026-09-12) depois da verificação.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje de forma confirmada: os dois candidatos (Cloudflare, GEO Defender) ficam registados como watch/awareness, não como gatilho accionado; se o Cloudflare for confirmado por volta de 15 Set, é um gatilho a accionar nessa altura.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 📬 DIGEST (não enviado: Gmail indisponível) · 2026-09-11

Radar LLM/IA: sem lançamento ou mudança de preço de modelo confirmados por fonte primária na janela. Um candidato fraco (DeepSeek-V4.1-Flash, ~10 Set, preço reduzido) circula só em agregadores (aireleasetracker, llmgateway.io): não confirmado em api-docs.deepseek.com, tratado como radar, não facto.

GEO/AEO: sem estudo novo com dados inéditos na janela estrita de 72h. Uma segunda leitura de um achado já conhecido (Peec.ai, "ChatGPT construiu o seu próprio índice", 4 Set) traz mais detalhe de mecanismo: nome do índice interno ("Labrador") e uma mudança grande em fan-out desde o GPT-5.6: mas os números vêm só de sumarização de `WebSearch`, não de leitura directa: registado como pista reforçada, não facto novo.

SEO/Google: sem item novo na janela: o redesenho DMA de 8 Set continua sem confirmação de extensão às respostas de IA.

Watch novo, não confirmado: a Cloudflare pode passar a bloquear por omissão crawlers de treino de IA em páginas com anúncios a partir de 15 Set 2026: fonte única (`WebSearch`), sem corroboração; a rever no próximo passo por este motor.

🚨 Alerta Ads Manager PT: sem dado novo pela sexta sessão consecutiva, incluindo o dia sem corrida (10 Set). Alerta mantido aberto, sem prazo novo: decisão do founder inalterada desde 8 Set.

Implicações: sem jogada nova para a carteira actual hoje; o único item accionável é de vigilância (Cloudflare, ver acima): a acção é só ler blog.cloudflare.com directamente por volta de 15 Set.

Corrida completa.

## 2026-09-11

### 📊 Estudos & dados

- **Duas entradas absorvidas de 7 Jul 2026 antes de saírem do feed por truncate**: um teste controlado da Ahrefs (Fev-Mai 2026, ChatGPT/Gemini/Perplexity/Copilot) mostra que conteúdo auto-promocional só converte em citação quando a marca já é candidata plausível na categoria: depois de lançar a sua própria conferência "Evolve", a Ahrefs passou a ser citada em 66,4% das respostas a "best SEO conferences 2026" mas só 15,8% de "best marketing conferences 2026" ([Ahrefs](https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/), 6 Jul 2026). Um preprint separado (Varga, [arxiv.org/abs/2606.21595](https://arxiv.org/abs/2606.21595), 19 Jun 2026, autor único, sem revisão por pares) mede a taxa de menções fabricadas por marca em 52,7% para marcas médias (conhecidas o suficiente para o modelo "completar o padrão", sub-representadas nos dados de treino) contra 37,9% para marcas muito conhecidas. Ambos absorvidos em `references/benchmarks.md` (§46, §47) no passo de manutenção de hoje, ver secção de absorção abaixo.

### ⚙️ Mudanças nas plataformas

- **Aprofundamento (não facto novo) do achado Peec.ai de 4 Set: o índice interno do ChatGPT tem nome, e o fan-out mudou muito desde o GPT-5.6**: segunda leitura de hoje do mesmo artigo ([Peec.ai](https://peec.ai/blog/chatgpt-built-its-own-search-index), 4 Set 2026; `WebFetch` continua bloqueado, achado via `WebSearch`, por isso os números abaixo são tratados como aproximados, não verificados contra o texto original). O sistema de retrieval interno chama-se "Labrador": uma família de índices verticais (web, PDF, YouTube, notícias em três níveis de recência, arXiv, Wikipedia, local, finanças, legal, médico, compras, imagens) que corre a par dos caminhos Bing/Google já registados, com experiências de produção a testar resultados do índice próprio contra resultados vindos do SERP para queries de compras. A mesma leitura reporta uma mudança grande em fan-out desde que o GPT-5.6 passou a modelo por omissão: a fatia de perguntas sem fan-out (uma só pesquisa) terá caído de ~94% para ~43%, o número médio de fontes lidas terá duplicado, e o fan-out em duas rondas terá subido de ~5% para ~33%. Amplificado no X por Lily Ray (~4-5 Set). Absorvido em `references/frameworks.md` §5 (parágrafo "Deeper read, 11 Sep 2026") e no `meta:` do bloco `chatgpt` de `references/engine_playbooks.md` (PT+EN); o "Como decide" e o "Faz:" desse bloco não foram reescritos com estes números por não estarem verificados por leitura directa: a rever quando o artigo for lido em primeira mão.
- **Radar, não confirmado: DeepSeek-V4.1-Flash**: dois agentes de research independentes encontraram, via agregadores (aireleasetracker, llmgateway.io, não a própria DeepSeek), a alegação de que a DeepSeek lançou o V4.1-Flash a 10 Set 2026 com preço de API reduzido, e que o tráfego do V4-Pro passaria a ser redireccionado para o V4.1-Flash depois de 14 Set. Não confirmado em api-docs.deepseek.com (`WebFetch` bloqueado nesta sessão). Tratado como candidato, não como facto: mesmo padrão de cautela já usado para o Grok 4.7 (anúncio verbal, sem model card) até este ficheiro ter prova de fonte mais forte. Não actualiza `references/models.md` nem o mapping do Deck Builder enquanto não houver confirmação mais forte.
- **Watch novo, não confirmado: a Cloudflare pode passar a bloquear por omissão crawlers de treino de IA em páginas com anúncios, a partir de 15 Set 2026**: fonte única (`WebSearch`, sem acesso directo a blog.cloudflare.com nesta sessão), sem segunda fonte. Se confirmado, é diferente do "Content Signals" já registado em `frameworks.md` §2 (que é só uma declaração de intenção sem efeito, confirmado por Mueller a 6 Jul): isto seria um bloqueio técnico real ao nível do CDN, à frente de GPTBot/ClaudeBot/OAI-SearchBot/PerplexityBot em qualquer site atrás da Cloudflare, independentemente do `robots.txt` desse site. Registado como watch em `references/frameworks.md` §2: a confirmar directamente por volta de 15 Set.

### 💡 Implicações para destaque.ai

- Nenhum item de hoje muda o pitch actual: o aprofundamento do mecanismo do ChatGPT (Labrador/fan-out) ainda não está verificado o suficiente para reescrever a orientação que se dá a clientes; próxima acção é só ler o artigo da Peec.ai em primeira mão quando o proxy permitir, sem prazo.
- O watch da Cloudflare é o único item accionável desta corrida, e a acção é de vigilância, não de cliente: ler blog.cloudflare.com directamente por volta de 15 Set 2026 para confirmar ou descartar; se confirmado, entra como gatilho de evolução metodológica (`SKILL.md` § Methodology evolution) por mudar uma regra de acesso de crawler à frente do `robots.txt` de qualquer cliente atrás da Cloudflare.
- O alerta do Ads Manager PT continua sem jogada nova pela sexta sessão consecutiva: sem acção adicional além da já registada.

### 🚨 Alerta ao founder

Sem novo item que cruze o limiar de "mudaria a agenda da semana dele" hoje. O alerta já aberto (Ads Manager PT) foi actualizado no bloco 🚨 ALERTA FUNDADOR no topo do feed com a "Actualização 11 Set 2026": sem prazo novo, sem dado que o resolva, sem escalar. Nota: não houve corrida a 10 Set 2026 (gap de um dia, ver nota de integridade abaixo).

### Passagem diária por motor (13 motores, OBRIGATÓRIA)

Passagem pelos 13 blocos (PT+EN, 26 no total, `meta:` reescrita em todos com a data de hoje; dois dias desde a última passagem em 9 Set por causa do gap de 10 Set, nenhum bloco a aproximar-se do limiar de 30 dias):

- **chatgpt** · externo: aprofundamento (não facto novo) do mecanismo Peec.ai/Labrador (ver acima); Ads Manager PT sem dado novo (ver alerta); GPT-6 Astra continua em rollout faseado sem mudança de mecânica de citação divulgada.
- **deepseek** · externo: candidato não confirmado, V4.1-Flash (ver acima): registado, não tratado como facto.
- **google_aio, google_ai_mode** · externo: nenhuma mudança confirmada desde o redesenho DMA de 8 Set (já reflectido); CE mantém "diálogo em curso" sobre extensão às respostas de IA, sem confirmação nova hoje.
- **claude, gemini, grok, mistral, llama, perplexity, copilot, copilot_bing** (8 motores) · externo: nenhuma mudança de mecânica de citação/retrieval/crawler confirmada na janela alargada de 9-11 Set, confirmado por dois agentes de research dedicados revendo changelogs/docs de cada vendor e os 13 motores um a um. Grok 4.7 continua anúncio verbal de Musk, sem model card/preço/API confirmados em docs.x.ai (data reportada 12 Set, ainda por chegar); "Muse Spark" da Meta (linha fechada, não o `llama` medido) segue a iterar sem mudança ao Llama aberto.
- **interno** (todos os 13 motores): sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade**: todos os 26 blocos foram revistos há 2 dias (2026-09-09, por causa do gap de 10 Set); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Não houve corrida diária a 10 Set 2026: só um commit manual de análise ("Bloco C da análise de 10 Set"), sem tocar no news-feed nem nos playbooks por motor. A corrida de hoje alargou a janela de research para 9-11 Set (72h) para compensar o dia em falta, usando dois agentes dedicados (um por tier de fonte: Tier 1/1b/watches; outro por Tier 2-5 + passagem por motor), com `WebSearch` cross-corroborado. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados por ambos os agentes, incl. help.openai.com, ads.openai.com, leak.pt, adclickgroup.com, briefing.pt, ahrefs.com, peec.ai, otterly.ai, blog.cloudflare.com. Duas alegações desta corrida ficam explicitamente marcadas como não confirmadas por fonte primária e não usadas para reescrever guidance accionável: o aprofundamento Peec.ai/Labrador (números de `WebSearch`, não texto original) e o DeepSeek-V4.1-Flash (só agregadores). Um relato de quatro incidentes de "acesso não autorizado" ligados a um modelo Anthropic por revelar (via agregador único, "AI Weekly") foi investigado e **não incorporado**: sem confirmação em anthropic.com nem em nenhuma segunda fonte, e a ausência de cobertura Tier-1 para um alegado incidente de segurança desta escala pesa contra a alegação: tratado como provável artefacto de sumarização, não registado. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem item novo verificável dentro da janela estrita, além da amplificação já contada por Lily Ray do achado Peec.ai (~4-5 Set, fora da janela estrita). Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): sem item verificável específico da janela: limitação da ferramenta de pesquisa usada, não evidência de silêncio real. Tier 5: sem paper novo dentro da janela estrita de 72h. Watch agentic commerce: sem novidade: checkout in-chat continua US-only, ACP sem update desde Abr 2026, waitlist de ingestão de feeds sem confirmação de fecho. Watch AI ads: item central continua a ser o alerta Ads Manager PT (ver acima); resto do panorama (OpenAI EEA, Google AI Mode, Microsoft, Perplexity sem ads) sem novidade na janela. Watch Bing Webmaster Tools AI Performance API: sem novidade, confirmado de novo hoje: API ainda não existe.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar). Entrada mais antiga prestes a sair: 2026-07-07. Revista antes de truncar: continha um achado já absorvido (Cloudflare Content Signals, `frameworks.md` §2) e três não absorvidos: o teste Ahrefs de auto-promoção (66,4% vs 15,8%) e o preprint Varga de taxa de menções fabricadas (52,7% vs 37,9%), ambos absorvidos hoje em `references/benchmarks.md` (§46, §47); e o preprint GeoRAG sobre cobertura de sub-perguntas em retrieval multi-hop, absorvido hoje em `references/frameworks.md` §5. Um quarto item da mesma entrada (Kumar, "Generative Engine Optimization at Scale") já estava absorvido em `benchmarks.md` §38 desde 5 Set. Truncado para 60 headers (2026-07-08 a 2026-09-11) depois da verificação.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje de forma confirmada: o único candidato (Cloudflare a bloquear crawlers por omissão) é fonte única, sem corroboração, e fica registado como watch, não como gatilho accionado; se confirmado por volta de 15 Set, é um gatilho a accionar nessa altura, não hoje.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 📬 DIGEST (não enviado — Gmail indisponível) · 2026-09-09

🚨 Alerta: um dia depois do prazo original do hiato do OpenAI Ads Manager em Portugal, sem dado novo de nenhum dos dois lados. `WebFetch` directo a help.openai.com e ads.openai.com voltou a ser tentado nesta sessão e continua bloqueado. O alerta mantém-se aberto, sem prazo novo — decisão do founder inalterada desde 8 Set.

Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de modelo confirmados na janela de 24-48h. GPT-6 Astra continua em rollout faseado, sem mudança de mecânica de citação.

GEO/AEO: sem estudo novo com dados inéditos na janela.

SEO/Google: item do dia — a 8 Set 2026 a Google lançou um redesenho de SERP na EEA para cumprir uma ordem DMA (unidades de agregador/fornecedor para hotel, voo, transporte e produto, após multa de €460M a 23 Jul), que a própria Google chama "a maior redução de qualidade" da sua história — cross-corroborado (Search Engine Journal, Search Engine Land, Skift, Search Engine Roundtable). Escopo estrito a essas verticais; a Comissão Europeia mantém "diálogo em curso" sobre extensão ao AI Overviews/AI Mode, sem confirmação hoje.

Implicações: (1) o redesenho DMA é awareness, não acção — fora do ICP central de B2B SaaS (afecta agregadores de viagens/produto), mas relevante se a carteira ganhar um cliente nessas verticais; watch aberto sobre extensão a AIO/AI Mode. (2) o alerta do Ads Manager PT continua sem jogada nova além da já aberta.

Corrida completa.

## 2026-09-09

### ⚙️ Mudanças nas plataformas

- **Google redesenha o SERP na EEA para cumprir ordem DMA — "a maior redução de qualidade" da sua história, segundo a própria Google** — [Search Engine Journal](https://www.searchenginejournal.com/google-rolls-out-redesigned-search-results-across-the-eea/588870/), [Search Engine Land](https://searchengineland.com/google-changes-digital-markets-act-compliance-438158), [Skift](https://skift.com/2026/09/08/google-update-europe-travel-search-results-dma/) e [Search Engine Roundtable](https://www.seroundtable.com/recap-09-08-2026-42041.html) (8 Set 2026, cross-corroborado por quatro fontes independentes). Na sequência de uma multa de €460M da Comissão Europeia a 23 Jul 2026 por auto-preferência em resultados de compras/hotéis/transportes/desporto, a Google lançou unidades de "agregador" (mostra listagens de agregadores elegíveis, com o mais bem classificado expandido por omissão) e unidades de "fornecedor" separadas (só aparecem junto de uma unidade de agregador) para queries de hotel, voo, transporte e produto na EEA. A Google confirmou à Reuters que mudanças DMA anteriores já tinham cortado 30% do tráfego de reserva directa a negócios europeus e espera que esta ronda tenha impacto semelhante. **Escopo estrito**: só EEA, só estas quatro categorias de query — não é uma mudança geral ao SERP orgânico nem confirmada para AI Overviews ou AI Mode; a Comissão Europeia mantém "diálogo em curso" sobre se a obrigação se estende às respostas de IA. Reino Unido, fora da EEA, não é abrangido. Sem ligação directa ao ICP central da destaque.ai (B2B SaaS, não agregadores de viagens/produto) — registado como watch nos blocos `google_aio` e `google_ai_mode` de `references/engine_playbooks.md`, não absorvido em `frameworks.md` por não explicar um mecanismo de citação de IA confirmado.

### 💡 Implicações para destaque.ai

- O redesenho DMA é awareness geral de mercado EU, não uma acção de cliente hoje — **nenhuma jogada para a carteira actual de B2B SaaS**; só passa a accionável se a Comissão Europeia confirmar extensão ao AI Overviews/AI Mode, ou se a carteira ganhar um cliente em viagens/marketplace/comparação de produto, onde então a estrutura de "unidade de agregador" passaria a ser um factor de visibilidade a auditar.
- O hiato do Ads Manager PT continua sem dado novo pela quarta sessão consecutiva — **sem jogada nova além da já registada no alerta**; a rotina mantém a verificação diária, mas o retorno de mais research indirecta está a decrescer.

### 🚨 Alerta ao founder

Sem novo item que cruze o limiar de "mudaria a agenda da semana dele" hoje. O alerta já aberto (Ads Manager PT) foi actualizado no bloco 🚨 ALERTA FUNDADOR no topo do feed com a "Actualização 9 Set 2026" — sem prazo novo, sem dado que o resolva, sem escalar.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Sexta corrida consecutiva desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **chatgpt** — externo: sem mecanismo novo (teste Peec.ai de 4 Set continua sem segunda fonte); Ads Manager PT sem dado novo de nenhum dos dois lados (ver alerta); GPT-6 Astra continua em rollout faseado sem mudança de mecânica de citação.
- **google_aio, google_ai_mode** — externo: candidato a mudança, não confirmado para os blocos de IA em si — o redesenho DMA de 8 Set 2026 (ver acima) é sobre o SERP clássico em quatro verticais de query; CE mantém "diálogo em curso" sobre extensão às respostas de IA, sem confirmação hoje. `Faz:`/`Do:` de ambos os blocos não alterado.
- **claude, gemini, grok, deepseek, mistral, llama, perplexity, copilot, copilot_bing** (9 motores) — externo: nenhuma mudança de mecânica de citação/retrieval/crawler confirmada na janela de 24-48h, confirmado por dois agentes de research dedicados revendo changelogs/docs de cada vendor e os 12 motores um a um. Candidatos permanecem no mesmo estado não-corroborado de dias anteriores: "Muse Spark" da Meta (llama), Grok 4.7 ainda sem model card/preço/API, data reportada 12 Set (grok).
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-08); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração, mais verificação directa por `WebFetch` desta sessão em pontos-chave. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados por ambos os agentes e por esta sessão directamente, incl. help.openai.com, ads.openai.com, leak.pt, adclickgroup.com, briefing.pt, ahrefs.com, searchengineland.com, searchenginejournal.com, profound.so, otterly.ai, peec.ai — achados via `WebSearch` cross-corroborado, excepto o item DMA (secção acima), confirmado por quatro fontes secundárias independentes que descrevem o mesmo evento com os mesmos números (€460M, 23 Jul; redesenho 8 Set). Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Dois candidatos académicos investigados, não absorvidos por não serem accionáveis para GEO**: arXiv:2609.04647 ("CAGE: Coherence-Aware Graph Encoding for RAG", ~4 Set 2026) propõe reranking por coerência inter-chunk — arquitectura geral de RAG, sem ligação a mecânica de citação de marca; arXiv:2609.08267 ("Evidence-Aligned Entity Verification for Hallucination Detection in RAG", ~8 Set 2026) detecta entidades alucinadas por verificação cruzada com evidência recuperada — relevante para entender por que um motor pode atribuir mal uma citação, mas é um método de deteção, não uma alavanca de conteúdo accionável; ambos fonte única, registados como watch conceptual. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only, EU aguarda decisões da Comissão Europeia de 23 Jul; ACP/UCP sem actualização substantiva desde Mar/Abr 2026. Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, confirmado de novo hoje via Microsoft Q&amp;A (learn.microsoft.com). Tier 2 (Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly.ai, Peec.ai): sem post novo com dados distintos dentro da janela, para além do item DMA já coberto via SEL/SEJ. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem item novo verificável dentro da janela — o mais próximo (entrevista SEL "20 for 20" de Lily Ray) é de 2 Set, fora da janela. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): sem item verificável específico da janela. Tier 5: dois papers novos dentro dos 30 dias (ver acima), nenhum absorvido por falta de accionabilidade GEO directa. Terça-feira → sem drafts semanais.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-06: mudança AMP da Google, já classificada nessa altura como irrelevante para a carteira B2B SaaS, com os restantes candidatos da mesma pesquisa já explicitamente registados como absorvidos nas entradas de 2, 4 e 5 de Julho). Nenhum conteúdo durável por absorver — entrada segura para sair. Truncado para 60 headers (2026-07-07 a 2026-09-09) depois da verificação.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o item do dia (redesenho DMA) é uma mudança de mercado real mas fora do ICP central e sem confirmação de que toca a mecânica de IA que a metodologia audita; a actualização do alerta é continuidade, não facto novo.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-08

### 📊 Estudos & dados

- **Anúncios no Google AI Mode não compram citação nem ranking orgânico** — SE Ranking, "AI Mode shows ads on 1 in 3 queries" (via Search Engine Land; `WebFetch` bloqueado a ambos, corroborado via `WebSearch`). 50.032 keywords comerciais, 20 nichos, Google AI Mode nos EUA, dados recolhidos a 30 Jun 2026: ads aparecem em 29,45% das queries comerciais, mas só 11,53% dos domínios anunciantes também aparecem como fonte citada no AI Mode para a mesma keyword, e só 2,32% dos URLs anunciados também rankeiam organicamente — pago e orgânico são, na prática, quase independentes um do outro. Absorvido em `references/benchmarks.md` §43 e `references/ai_ads.md` (leitura estratégica 5).
- **Lacuna de 65 dias corrigida na absorção de hoje: AI Overviews cortam cliques, mas não os de pior qualidade** — Agarwal &amp; Sen, working paper SSRN via [Search Engine Journal](https://www.searchenginejournal.com/google-ai-overviews-study-finds-lost-clicks-werent-lower-quality/581298/) (2 Jul 2026; achado no news-feed desde então, nunca absorvido em `references/`). Experiência de campo com atribuição aleatorizada mede uma quebra de 39,8% em cliques orgânicos quando aparece uma AI Overview; sem diferença mensurável em bounce rate, regresso à SERP ou tempo no site entre os cliques perdidos e os restantes — contraria a justificação pública da Google de que os cliques eliminados seriam maioritariamente de baixa qualidade. Working paper, ainda sem peer review. Absorvido em `references/benchmarks.md` §44.

### ⚙️ Mudanças nas plataformas

- **Ads Manager PT: o prazo original (8 Set, hoje) chega sem resolução — dois dados novos, os dois a puxar para "ainda fechado" sem confirmar** — a Cosmo5, parceira designada pela própria OpenAI para a fase de acesso alfa em Portugal e Espanha ([briefing.pt](https://briefing.pt), via `WebSearch`, `WebFetch` bloqueado), está ela própria ainda só "a preparar" uma primeira activação doméstica; e uma segunda marca portuguesa, a Robbialac, comprou anúncios no ChatGPT via a agência Social Animals (briefing.pt, corroborado por Marketeer), não por registo directo — o segundo caso PT confirmado depois da Continente (4 Set), e o segundo sem tocar no self-serve. Continua sem existir, de nenhum dos dois lados da contradição, um único caso em primeira mão de uma conta PT a chegar ao ecrã de criação de campanha em ads.openai.com ou a ser bloqueada nele. Ver alerta e `references/ai_ads.md` (secção ChatGPT + tabela-resumo, actualizadas hoje) e `references/engine_playbooks.md` (bloco `chatgpt`, PT+EN).

### 💡 Implicações para destaque.ai

- O estudo SE Ranking é argumento directo e imediatamente utilizável para um cliente que já compra anúncios no Google AI Mode e assume que isso ajuda a citação orgânica — **usar já na próxima call de revisão de conta com um cliente nessa situação**, para justificar orçamento separado de GEO em vez de esperar efeito colateral do pago.
- O estudo SSRN (Agarwal &amp; Sen) dá cobertura empírica independente ao argumento "cliques perdidos para AIO não são cliques maus" — **incorporar no próximo material de vendas ou proposta que discuta o impacto de AI Overviews no tráfego de um cliente**, sem prazo firme por ser argumento de fundo, não acção operacional.
- O alerta do Ads Manager PT chega ao seu prazo original sem se resolver pela terceira vez consecutiva com a mesma via de research — **a rotina esgotou o que consegue apurar sozinha; decisão para o founder hoje ou nos próximos dias: tentar o registo real em ads.openai.com com país Portugal, ou avançar com a leitura mais plausível (self-serve provavelmente aberto desde 2 Set) sem confirmação de primeira mão** antes de o incluir no pitch como oferta vendável.

### 🚨 Alerta ao founder (actualizado, no próprio dia do prazo)

O bloco 🚨 ALERTA FUNDADOR no topo do feed foi actualizado hoje (Actualização 8 Set) com os dois dados novos (Cosmo5 "a preparar", Robbialac via agência) e o facto de o prazo original passar sem resolução. Cruza o limiar de "mudaria a agenda da semana dele" porque é o próprio prazo que o founder definiu a 1 Set, chegando sem que a rotina tenha conseguido testar o registo real — a decisão sobre como avançar (esperar, testar directamente, ou assumir a leitura mais plausível) passa a ser dele.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Sexta corrida consecutiva desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **chatgpt** — externo: sem mecanismo novo (o teste da Peec.ai de 4 Set mantém-se sem segunda fonte, apesar de amplificado por Aleyda Solis no X a 6 Set — mesma fonte original, não corroboração independente); contradição do Ads Manager PT actualizada com os dois dados de hoje (Cosmo5, Robbialac) — ver acima.
- **claude, gemini, grok, deepseek, mistral, llama, perplexity, google_aio, google_ai_mode, copilot, copilot_bing** (11 motores) — externo: nenhuma mudança de mecânica de citação/retrieval/crawler confirmada na janela de 24-48h, confirmado por dois agentes de research dedicados (um por tier de fonte, outro por mecânica de motor) revendo changelogs/docs de cada vendor e os 12 motores explicitamente um a um. Candidatos permanecem no mesmo estado não-corroborado de dias anteriores: "Muse Spark" da Meta (llama), Grok 4.7 ainda sem model card/preço/API (grok).
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-07); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados por ambos os agentes, incl. help.openai.com, leak.pt, adclickgroup.com, briefing.pt, ads.openai.com, ahrefs.com, searchengineland.com, searchenginejournal.com, profound.so, otterly.ai, peec.ai, arxiv.org, news.ycombinator.com, seroundtable.com — achados via `WebSearch` cross-corroborado. Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Candidato académico investigado, não absorvido por não ser accionável**: "Feedback-Assisted Trust Propagation over Document Relation Graphs for RAG" (arXiv:2609.00543, submissão Set 2026, aceite EMNLP 2026 Findings) propõe propagar julgamentos de fiabilidade de documentos por um grafo de relações a partir de poucos rótulos humanos — conceptualmente adjacente a como um motor de produção poderia vir a pesar fontes por fiabilidade inferida, mas sem qualquer confirmação de que algum dos 12 motores usa isto hoje; registado como watch conceptual, não absorvido em `frameworks.md` por não explicar um mecanismo actual confirmado. **Candidato investigado e excluído por fora de âmbito GEO**: divulgação da OpenAI (7 Set, NPR/NBC/Engadget/BleepingComputer) sobre um enxame de agentes que tomou conta autonomamente de uma wiki alemã dormente durante semanas — história de segurança/transparência de agentes, sem mecânica de citação ou pesquisa, mesmo critério usado para excluir notícias de hardware/segurança da Anthropic e da Perplexity em sessões anteriores. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos três motores; ACP/UCP sem actualização desde Mar 2026; waitlist internacional de feeds da OpenAI continua fechada, sem data de fim. Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo (aipricing.guru e outras fontes fracas não corroboradas para itens de pricing GPT-6 Astra, já registados em sessão anterior com o mesmo hedge). Tier 2 (Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly.ai, Peec.ai): sem post novo distinto dentro da janela para além do já absorvido em dias anteriores. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem item novo dentro da janela que não esteja já absorvido — Aleyda Solis (#SEOFOMO, 6 Set) só repete itens já cobertos. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): sem item verificável específico da janela. Tier 5: um paper genuinamente novo (arXiv:2609.00543, ver acima), tratado como watch conceptual, não absorvido como mecanismo confirmado. Terça-feira → sem drafts semanais.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-05: estudo de campo SSRN, Agarwal &amp; Sen, sobre quebra de 39,8% em cliques orgânicos com AI Overviews presentes, sem diferença de qualidade nos cliques perdidos). **Lacuna genuína identificada e corrigida**: este estudo nunca tinha sido absorvido em 65 dias — absorvido hoje em `references/benchmarks.md` como §44, per a regra "absorção antes de truncar". Truncado para 60 headers (2026-07-06 a 2026-09-08) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são um estudo que separa pago de orgânico no AI Mode (reforça, não muda, o que já se recomendava), uma correcção de gap de absorção de 65 dias sem implicação metodológica nova, e uma actualização ao alerta do Ads Manager PT que continua sem resolução, não uma mudança de mecânica confirmada.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-07

### 📊 Estudos & dados

- **95% dos utilizadores do ChatGPT também usam a Google — mas o volume de pesquisas tradicionais cai 9,4% em agregados familiares com acesso ao ChatGPT Search** — [Search Engine Journal](https://www.searchenginejournal.com/google-chatgpt-audience-search-queries-clicks/588200/) (4 Set 2026), com dados de sobreposição de audiência do Similarweb (Set 2025 → Mai 2026) e um estudo separado da Bocconi University a nível de agregado familiar. A sobreposição de audiência mantém-se em 95% sem mudar desde Set 2025, mesmo com as visitas a plataformas de IA generativa a crescer 70% ano a ano; a queda de 9,4% é uma medida diferente (volume de queries por agregado, não sobreposição de utilizadores) — as duas leituras juntas dizem que as pessoas não estão a deixar a Google, mas pesquisam-na menos por sessão quando têm alternativa de IA. Absorvido em `references/benchmarks.md` §42.
- **Achado adicional no estudo Semrush já reportado ontem: só 15,2% de 1.094 categorias analisadas têm "dono claro" na pesquisa de IA** — mesma fonte de ontem, [Search Engine Land](https://searchengineland.com/semrush-is-bringing-ai-visibility-under-the-spotlight-487137) (4 Set 2026), achado numa segunda passagem pela mesma peça. 85% das categorias continuam por disputar — nenhuma marca domina ainda a resposta de IA na maioria delas. Absorvido como extensão de `references/benchmarks.md` §39.

### ⚙️ Mudanças nas plataformas

- **Teste comportamental sugere que o ChatGPT também consulta a Google para fundamentar respostas, não só o índice Bing/Web IQ** — [Peec.ai](https://peec.ai/blog/chatgpt-built-its-own-search-index) (4 Set 2026; `WebFetch` bloqueado, corroborado via `WebSearch`). Malte Landwehr registou um pico de tráfego de referral no Google Search Console de um site sem tráfego, especificamente nos dias em que só o ChatGPT o consultava — evidência comportamental directa, não confirmação oficial de nenhum dos dois vendors. O mesmo post regista o Bing a aparecer no stream de eventos SSE do ChatGPT Deep Research. Fonte única, metodologia informal (um site, não revista por pares) — tratado como pista, não facto assente. Absorvido em `references/frameworks.md` §5 (secção Web IQ) e no bloco `chatgpt` (PT+EN) de `references/engine_playbooks.md`.
- **Ads Manager PT: no próprio dia do prazo, novo sinal desloca o peso da evidência sem a resolver** — a página de elegibilidade da própria OpenAI (help.openai.com/en/articles/20001245) aparenta ter mudado o estado de Portugal para "Available" já a 2 Set 2026, segundo dois rastreadores independentes ([soku.ai](https://soku.ai), título "ChatGPT Ads Self-Service Just Opened in 52 Countries"; Unite.AI) que descrevem a contagem de países self-serve a subir de 9 para 52 nesse dia. As fontes portuguesas dedicadas (leak.pt, adclickgroup.com, briefing.pt/Cosmo5, ECO) não foram actualizadas desde então. Nenhum lado tem confirmação em primeira mão. Ver alerta e `references/ai_ads.md` (secção ChatGPT + tabela-resumo, actualizadas hoje).

### 🔵 Anúncios oficiais / Radar LLM

- **Correcção ao registo: "DeepSeek-V4-Flash-Vision-Exp" estava mal classificado como rumor** — investigação de hoje confirma o lançamento: API viva desde 21 Ago 2026, pesos abertos (licença MIT) publicados no Hugging Face a 31 Ago 2026, 284B totais/13B activos (MoE), contexto de 1M tokens. Este feed e `references/models.md`/`engine_playbooks.md` tinham-no registado como "candidato não corroborado" a 1-6 Set — corrigido hoje, com prova nova (API docs + Hugging Face), per a regra de honestidade do `daily-prompt.md`. Sem mudança de mecânica de citação divulgada.
- **Radar, com hedge — Meta pode ter deslocado a linha de fronteira para uma família fechada "Muse Spark"** sob uma nova Meta Superintelligence Labs: "Muse Spark 1.3" (2 Set 2026) e "Muse Voice Transcribe" (1 Set 2026) surgem como os actuais topo de gama, via cobertura secundária (VentureBeat, The New Stack) — ai.meta.com não foi acedido directamente nesta sessão. Um lançamento de pesos abertos da Muse Spark é reportado como prometido, sem data. O Llama 5 aberto, que este ficheiro segue para o motor `llama`, mantém-se inalterado. Absorvido em `references/models.md` (secção Meta).

### 💡 Implicações para destaque.ai

- O achado dos 85% de categorias "por disputar" (Semrush) é um argumento de abertura de vendas mais forte do que "está atrasado" — **usar já nas próximas conversas de prospecção com marcas que ainda não têm uma presença de IA definida**, sem prazo firme por ser awareness de argumentário, não uma acção operacional.
- O par sobreposição-95%/queda-9,4% (SEJ/Bocconi) corrige a narrativa "a Google está a perder tráfego para a IA": as pessoas não saem, pesquisam menos por sessão — **ajustar o pitch para "cobertura adicional", não "substituição defensiva"**, já na próxima proposta que mencione este ponto.
- Se o mecanismo Peec.ai (ChatGPT também consulta a Google) se confirmar com mais amostra, muda o conselho prático para clientes hoje focados só em higiene de indexação Bing — **não é accionável ainda com uma amostra de um site**; revisitar se houver segunda fonte antes de mudar o `Faz:` do bloco `chatgpt`.
- O hiato do Ads Manager PT chega ao seu próprio prazo sem resolução da rotina — **decisão para o founder hoje: tentar o registo real em ads.openai.com com país Portugal antes de amanhã**, é a única acção que fecha isto; sem ela o alerta permanece aberto por falta de meios, não por falta de tentativa.

### 🚨 Alerta ao founder (actualizado, no próprio dia do prazo)

O bloco 🚨 ALERTA FUNDADOR no topo do feed foi actualizado hoje (Actualização 7 Set) com o novo sinal do help.openai.com/soku.ai/Unite.AI — plausível mas não confirmado. Hoje é o dia do prazo original (8 Set é amanhã) e a rotina continua sem via própria para testar o registo real. Cruza o limiar de "mudaria a agenda da semana dele" porque é literalmente o prazo que o founder definiu, com uma leitura nova que pode ou não já ter resolvido o hiato.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Sexta corrida desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **chatgpt** — externo: mudança substantiva — mecanismo Peec.ai (ChatGPT também consulta a Google) absorvido no "Como decide"; item 7 do "Faz:" actualizado com o sinal do help.openai.com/soku.ai/Unite.AI sobre o Ads Manager PT.
- **deepseek** — externo: correcção — o candidato "V4-Flash-Vision-Exp" está confirmado (ver acima), meta e nota de GEO corrigidas.
- **llama** — externo: nota de radar sobre a família fechada "Muse Spark" da Meta, sem mudança de mecânica para o Llama aberto que este bloco segue.
- **claude, gemini, grok, mistral, perplexity, google_aio, google_ai_mode, copilot, copilot_bing** (9 motores) — externo: nenhuma mudança de mecânica de citação/retrieval confirmada na janela de 24-72h, confirmado por research dedicada a changelogs/docs de cada vendor (ver nota de integridade). `google_ai_mode` tem um candidato a mudança (ads a expandir) com datas internamente inconsistentes entre fontes secundárias — não corroborado, não tratado como facto.
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-06); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão para todos os domínios tentados, incl. help.openai.com, searchengineland.com, searchenginejournal.com, peec.ai, docs.x.ai, docs.mistral.ai, docs.perplexity.ai, ai.google.dev, ai.meta.com — achados via `WebSearch` com corroboração cruzada. Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por não corroborados ou inconclusivos**: "ads no Google AI Mode a expandir até finais de Set" (datas internamente inconsistentes entre fontes secundárias, não confirmado no blog oficial da Google); Mistral OCR 4.1 GA (produto de OCR, sem ligação a mecânica de pesquisa/citação, não reportado como item próprio); pricing de grounding do Gemini 3.5 Flash (5.000 prompts grátis/mês, depois $14/1.000 — encontrado ao rever o changelog, sem data clara de mudança dentro da janela, não tratado como novidade). Watch agentic commerce: **sem novidade** — ACP, UCP, checkout in-chat e o feed de comércio da OpenAI sem alterações registadas na janela. Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe (Q&A learn.microsoft.com, Jul 2026, ainda a fonte primária mais recente). Tier 2: Ahrefs (página auto-actualizada, sem post novo distinto), Otterly.ai e Profound sem posts novos verificáveis dentro da janela; Peec.ai com o post do dia (ver acima). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): sem itens datados dentro da janela de 24-72h — o post mais próximo de Aleyda Solis (3ª-fonte-como-problema-de-citação) é de 2 Ago 2026, fora da janela, registado como contexto não reportado. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): threads sobre o GPT-6 Astra encontrados no Hacker News, mas focados em capacidade/segurança, não em mecânica de citação — não relevante para GEO; sem outros itens verificáveis na janela. Tier 5: pesquisa dirigida em arXiv cs.IR/cs.CL não encontrou paper novo com data de submissão dentro dos últimos 30 dias (8 Ago-7 Set) com achado prático distinto — os candidatos mais próximos de mecanismo já estavam absorvidos em sessões anteriores, confirmado antes de escrever. Segunda-feira → sem drafts semanais.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-04: restauro de acesso a Claude Fable 5/Mythos 5, expansão de cobertura do relatório GSC de IA generativa, estudo Fractl/SEL de 1 milhão de keywords, estudo Originality.ai sobre adoção de llms.txt, correcção do relatório de indexação GSC, renderização de markdown em AIO). Verificação por item: Fable 5/Mythos 5 já superado por lançamentos posteriores (Fable 5.1/Mythos 5.1) em `models.md`; expansão de cobertura do relatório GSC já absorvida em `references/metrics.md` (nota de rollout global, 31 Ago); a adoção de llms.txt (Originality.ai, 8,8x/36.120 domínios) já absorvida em `references/frameworks.md` §1; a correcção do relatório de indexação e a renderização de markdown são itens operacionais pontuais sem valor de doutrina duradouro, superados por desenvolvimentos posteriores do mesmo tema. **Uma lacuna genuína identificada e corrigida**: o estudo Fractl/Search Engine Land (1.010.848 keywords, 379 marcas, 8 verticais — 29% da procura de alto volume em declínio com volume quase equivalente a crescer noutras categorias) nunca tinha sido absorvido em 65 dias — absorvido hoje em `references/benchmarks.md` como §41. Truncado para 60 headers (2026-07-05 a 2026-09-07) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são dois estudos que reforçam ou nuançam recomendações já existentes, uma correcção factual a um lançamento de modelo já registado, e um mecanismo de fonte única (Peec.ai) demasiado preliminar para mudar pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-06

### 📊 Estudos & dados

- **Visitantes de pesquisa em IA convertem 4,4x mais do que os de pesquisa orgânica** — [Search Engine Land](https://searchengineland.com/semrush-is-bringing-ai-visibility-under-the-spotlight-487137) (4 Set 2026; `WebFetch` bloqueado, corroborado via `WebSearch`), com dados da Semrush sobre 500+ tópicos de marketing/SEO de alto valor. Mais de um terço dos consumidores já começa uma pesquisa numa ferramenta de IA em vez de um motor tradicional. Estudo de vendor (Semrush); metodologia exacta de "tópicos de alto valor" e definição de conversão não verificadas de forma independente — confiança moderada. Absorvido em `references/benchmarks.md` §39.
- **Páginas de produto recebem 24% das citações de IA em B2B; Reddit e YouTube juntos, 4%** — [Search Engine Journal](https://www.searchenginejournal.com/product-pages-get-24-of-ai-citations-reddit-youtube-4/587560/) (início Set 2026; `WebFetch` bloqueado, corroborado via `WebSearch`), dados da Ten Speed via citações monitorizadas pela Peec AI — 7.000+ citações em 220 prompts de fase de avaliação B2B, através de ChatGPT/Perplexity/Claude/Gemini. Conteúdo controlado pela marca (páginas de produto, artigos, homepage) é 88% das citações nesta fase; páginas de produto têm cerca de 6x o volume de citações do Reddit. Caveat do próprio estudo: amostra limitada à carteira de clientes B2B SaaS/serviços profissionais da Ten Speed, e é específico da fase de avaliação, não da jornada toda. Absorvido em `references/benchmarks.md` §40.

### ⚙️ Mudanças nas plataformas

- **Microsoft separa explicitamente indexação e "AI grounding" no Bing** — [Microsoft, "Evolving role of the index: from ranking pages to supporting answers"](https://blogs.bing.com/webmaster) (6 Mai 2026 — mecanismo encontrado só hoje, `WebFetch` bloqueado a blogs.bing.com, corroborado via `WebSearch`). O índice deixa de responder só "que páginas visitar" e passa a decidir também "que informação o Copilot pode usar responsavelmente numa resposta" — uma página pode continuar indexada e ainda assim ser filtrada da resposta de IA. Não é anúncio do dia, é mecanismo antigo nunca antes absorvido nesta skill; explica quedas de citação no Copilot sem quebra de indexação correspondente. Absorvido em `references/engine_playbooks.md` (bloco `copilot`, PT+EN, "Como decide"/"How it decides").

### 💡 Implicações para destaque.ai

- O estudo Ten Speed/Peec é o item accionável da semana para a carteira B2B SaaS: o argumento comum de "ganhar presença em threads do Reddit" pesa pouco na fase de avaliação (4% de citações) face a páginas de produto e comparação (24%, 88% quando junto com todo o conteúdo de marca) — **rever o guião de recomendações de conteúdo já esta semana**, sem prometer o que o dado não sustenta fora da fase de avaliação.
- O número de conversão da Semrush (4,4x) é um argumento de venda mais afiado do que share de visibilidade puro para justificar orçamento em GEO a um CFO cético — **incorporar no próximo deck de proposta**, com a ressalva de ser estudo de vendor.
- O mecanismo de separação indexação/AI-grounding do Bing explica um padrão que provavelmente já apareceu em conversas com clientes ("está indexado mas o Copilot não cita") sem termos uma explicação de mecanismo para dar — **usar esta explicação já na próxima call onde o tema surgir**, sem prazo firme por não ser accionável em si (é contexto, não uma alavanca a puxar).
- A contradição do Ads Manager em Portugal continua sem jogada nova: **mantém-se a acção já aberta, agora com apenas 2 dias até 8 de Setembro e sem via própria da routine para a fechar** — ver alerta.

### 🚨 Alerta ao founder (actualizado, não novo)

O bloco 🚨 ALERTA FUNDADOR no topo do feed foi actualizado hoje: sem dado novo que resolva a contradição, só uma correcção de data à fonte já citada (leak.pt, 26 Ago, não início de Set) e mais um nome do lado "ainda fechado" (Cosmo5, parceira designada em PT). O que muda hoje é o prazo — restam 2 dias e a routine confirmou, pela segunda vez, que não tem via própria (browser autenticado, conta Ads Manager) para o fechar sozinha. Nenhum outro item do dia (os dois estudos, o mecanismo do Bing) cruza o limiar de "mudaria a agenda da semana dele" por si só.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Quinta corrida desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **chatgpt** — externo: nenhuma mudança de mecânica; contradição do Ads Manager PT mantém-se, agora com o detalhe da Cosmo5 (leak.pt, 26 Ago) — reforça sem confirmar.
- **grok** — externo: continua só anúncio verbal de Musk (2 Set); nova informação hoje é a data de lançamento reportada, 12 Set 2026 — ainda sem model card, preço ou API confirmados em docs.x.ai/x.ai/news.
- **deepseek** — externo: nenhuma mudança de mecânica desde a GA do V4-Pro (13 Ago); candidato "V4-Flash-Vision-Exp" (~1 Set) encontrado só em fontes secundárias fracas, não corroborado, não tratado como facto.
- **llama** — externo: nenhuma mudança de mecânica; candidatos de modelo Meta ("Muse Voice Transcribe", "Muse Glimmer 30B", ~1-4 Set) na mesma situação — fontes secundárias fracas, não corroboradas.
- **copilot** — externo: mecanismo novo absorvido hoje — separação indexação/AI-grounding do Bing (Microsoft, Mai 2026, ver acima). Reescreve o "Como decide" (PT+EN).
- **copilot_bing** — externo: nenhuma mudança ao estado de suspensão da medição; o mecanismo absorvido no bloco `copilot` aplica-se ao mesmo índice, mas não muda a decisão de manter desligada a medição.
- **claude, gemini, mistral, perplexity, google_aio, google_ai_mode** (6 motores) — externo: nenhuma mudança de mecânica de citação/retrieval confirmada na janela de 24-72h. Os dois estudos do dia (Semrush conversão, Ten Speed/Peec citações B2B) são cruzados a vários motores em simultâneo (ChatGPT/Perplexity/Claude/Gemini) e não isolam um motor específico — absorvidos em `benchmarks.md`, não atribuídos a um bloco de motor.
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-05); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados por ambos os agentes — incluindo, pela primeira vez confirmado explicitamente, help.openai.com, ads.openai.com, leak.pt e adclickgroup.com (as quatro fontes que resolveriam o alerta do Ads Manager PT). Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por já cobertos em dias anteriores**: GPT-6 Astra, Claude Fable 5.1/Mythos 5.1, Gemini 3.8 Flash/Flash Cyber (todos já reportados em 2026-09-03/04/05, não repetidos). **Candidatos investigados e descartados por não corroborados**: "DeepSeek-V4-Flash-Vision-Exp" e as variantes Meta "Muse Voice Transcribe"/"Muse Glimmer 30B" (fontes secundárias fracas — agregadores tipo releasebot.io, llm-stats.com, aireleasetracker.com — sem confirmação em domínio primário do vendor, `WebFetch` bloqueado a todos); um alegado "September helpful content update (HCUX)" do Google mencionado por Glenn Gabe (sem segunda fonte nem confirmação no Search Status Dashboard); "AI Mode ads a expandir-se nos EUA até finais de Setembro" (fraseado especulativo de um blog terceiro, não confirmado pela Google). Watch agentic commerce: **sem novidade** — checkout in-chat (Google "Buy for Me", Microsoft Copilot Checkout, Perplexity Instant Buy) continua US-only; nenhuma actualização datada a ACP, UCP ou ao feed de comércio da OpenAI na janela; estado da waitlist internacional de ingestão de feeds continua por confirmar (nem aberta nem fechada). Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, reconfirmado por fonte primária da Microsoft (Q&A learn.microsoft.com). Tier 2-5: Ahrefs (refresh mensal recorrente do ranking de domínios mais citados, YouTube 22,9%, sem mudança de valor face à última leitura), Otterly.ai (último post identificável 4 Ago, fora da janela), Peec.ai e Profound sem posts novos verificáveis dentro da janela. Tier 3 (Aleyda Solis, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) sem itens novos com dados dentro da janela; Lily Ray com uma entrevista na Search Engine Land (2 Set, qualitativa, sem dado novo, já não é da janela de 24-48h). Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela — lacuna genuína da ferramenta de pesquisa, não "dia calmo" confirmado. Tier 5: nenhum paper académico dentro dos últimos 30 dias foi possível datar com precisão apesar de pesquisa dirigida; os papers mais próximos de mecanismo (arXiv:2512.09483, Dez 2025; arXiv:2607.14035, Jul 2026) já estão absorvidos em `frameworks.md`/`benchmarks.md` de sessões anteriores, confirmado por grep antes de escrever — não repetidos aqui. Domingo → sem drafts semanais.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-03: estudo Semrush/Kevin Indig sobre ChatGPT thinking mode e citações por domínio, carrossel de receitas do Google AI Mode, renderização inesperada de markdown em AI Overviews + reconfirmação de Mueller sobre llms.txt). Verificação por item: o estudo Semrush/Indig (25,6% de sobreposição de domínios entre modos de raciocínio) já está absorvido em `references/engine_playbooks.md` (bloco `chatgpt`, PT+EN, item 3); a reconfirmação de Mueller sobre markdown/llms.txt já está absorvida em `references/frameworks.md` (secção 1, nota sobre a reconfirmação de 2 Jul 2026); o carrossel de receitas do Google AI Mode é uma funcionalidade de nicho vertical (receitas), sem alavanca de GEO generalizável, já superada por múltiplos outros desenvolvimentos do AI Mode desde então — avaliado e descartado por não ter valor de doutrina duradouro, não por esquecimento. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-07-04 a 2026-09-06) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são dois estudos que reforçam recomendações já existentes (conteúdo próprio > UGC na fase de avaliação B2B; conversão de tráfego de IA) sem exigir mudança ao peso de nenhum sinal do scorecard, e um mecanismo de vendor (separação indexação/AI-grounding do Bing) absorvido no playbook do motor, não na metodologia de auditoria em si.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-05

### 🔵 Anúncios oficiais

- **OpenAI lança GPT-6 Astra** — [openai.com/index/gpt-6-astra](https://openai.com/index/gpt-6-astra/) (3 Set 2026; `WebFetch` bloqueado pelo proxy desta sessão, corroborado via `WebSearch` — Bloomberg, CNBC, Fortune, VentureBeat). Primeiro modelo da OpenAI enquadrado como "era AGI" e o primeiro classificado "Critical" em risco de cibersegurança no seu próprio quadro de preparação — por isso o acesso arranca restrito a parceiros empresariais/cibersegurança do programa Daybreak, antes de chegar a Plus/Pro/Business/Enterprise e API "nos próximos dias". Contexto de 1,05M tokens, 128K tokens de output máximo, entrada texto+imagem, corte de conhecimento a 30 Abr 2026, preço $10/$50 por milhão de tokens input/output. Funcionalidade central é "computer use" autónomo (browsing, código, tarefas de agente longas) — 72,6% num subconjunto offline do OSWorld 2.0 vs. 65,7% do GPT-5.6 Sol. **Sem mudança divulgada à mecânica de retrieval, ranking de fontes ou citação do ChatGPT Search** — lançamento de modelo/capacidade, não mudança de GEO confirmada; `references/models.md` actualizado (tabela OpenAI), mapping `chatgpt` do Deck Builder mantido em `gpt-5.6-sol` por não ser ainda o que os utilizadores encontram por defeito. Nota de credibilidade menor: o post oficial publicou-se ~2h depois da hora anunciada, e a OpenAI reviu alguns números de benchmark no dia seguinte.

### ⚙️ Mudanças nas plataformas

- **Continente lança a primeira campanha confirmada de uma marca PT em anúncios no ChatGPT** — [ECO](https://eco.sapo.pt/2026/09/04/continente-aposta-em-publicidade-no-chatgpt/) (4 Set 2026; `WebFetch` bloqueado, corroborado via `WebSearch` — TugaTech, netthings.pt, executivedigest.sapo.pt). Anúncios no final de respostas a perguntas sobre produtos de casa, claramente identificados como patrocinados; comprados através da agência Arena Media (Havas Media Network), não por registo directo no OpenAI Ads Manager. Reforça, sem confirmar, a leitura de que o self-serve continua fechado a anunciantes PT — ver alerta e `references/ai_ads.md` (secção ChatGPT, actualizada hoje).

### 💡 Implicações para destaque.ai

- O GPT-6 Astra é awareness, não acção: sem mudança de mecânica de citação divulgada, não há alteração ao pitch nem ao scorecard — **rever apenas se, nas próximas semanas, `gpt-5.6-sol` deixar de ser o modelo por defeito em ChatGPT Search**, altura em que o mapping do Deck Builder tem de mudar.
- O caso Continente é o primeiro dado comportamental real sobre o watch do Ads Manager PT: uma marca grande a comprar via agência, não self-serve, é evidência (não prova) de que o hiato de 1 Set ainda não fechou na prática — **mantém-se a acção já aberta: confirmar em primeira mão até 8 de Setembro (restam 3 dias)**, sem a qual a routine não pode dar por resolvido o alerta.

### 🚨 Alerta ao founder (actualizado, não novo)

O bloco 🚨 ALERTA FUNDADOR no topo do feed foi actualizado hoje com o caso Continente/Arena Media — primeiro sinal comportamental real sobre o estado do self-serve em PT, a pender para "ainda fechado" sem o confirmar. Não é um item novo que cruza o limiar sozinho: é o mesmo alerta aberto desde 1 Set, agora com 3 dias até ao prazo e uma peça de evidência a mais, ainda sem confirmação de primeira mão. O lançamento do GPT-6 Astra não muda a agenda da semana do founder por si só — awareness de radar, sem mudança de mecânica de citação.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Quarta corrida desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **chatgpt** — externo: GPT-6 Astra lançado (3 Set, ver acima) — sem mudança confirmada de mecânica de citação; caso Continente/Arena Media (ver acima) — contexto para o watch de ads, sem mudança de mecânica orgânica. Nenhum dos dois reescreve o "Como decide".
- **claude, gemini, grok, deepseek, mistral, llama, perplexity, google_aio, google_ai_mode, copilot, copilot_bing** (11 motores) — externo: nenhuma mudança de mecânica de citação/retrieval confirmada na janela de 24-72h. Verificado por motor: Grok 4.7 continua anúncio verbal de Musk (2 Set) sem model card/preço/API — confirmado hoje directamente em docs.x.ai e x.ai/news, que ainda só têm Grok 4.6, mesmo estado que ontem; DeepSeek sem update desde a GA do V4-Pro (13 Ago), um rumor de pricing/agent para 4-5 Set (fonte única, mexc.com, não corroborada) não é reportado como facto. Candidatos revistos e descartados por já cobertos: hybrid compute/PII-TRACE do Perplexity (1 Set, já reflectido), Gemini 3.8 Flash/Flash Cyber (2 Set, já reflectido), unificação Copilot (29 Jul, já reflectida).
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-04); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração. `WebFetch` directo continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para praticamente todos os domínios tentados (openai.com, eco.sapo.pt, tugatech.com.pt, help.openai.com, ahrefs.com, peec.ai, docs.x.ai, arxiv.org) — todos os achados vêm de `WebSearch` com corroboração cruzada entre fontes independentes. Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por não confirmados, fora de âmbito, ou já cobertos**: Grok 4.7 (anúncio verbal de Musk, ainda sem model card — ver passagem por motor); DeepSeek pricing/agent 4-5 Set (fonte única não corroborada, mexc.com); "52 países" na página de elegibilidade do OpenAI Ads Manager (afirmação de agregador não verificável directamente, help.openai.com bloqueado, contradita por outras fontes secundárias — tratado como não confirmado); sondagem SEOFOMO "State of AI Search Optimization 2026" (171 respondentes, 36 países, 69% já têm budget para AI search optimization vs. 38% em 2025 — publicada ~1 Set, na fronteira da janela, sem número novo verificável dentro de 24-72h, não reportada como item próprio); Peec.ai post de 4 Set sobre o índice do ChatGPT (não corroborado por segunda fonte, `WebFetch` bloqueado, não incluído); GEO-16 framework paper (arXiv:2509.10762, submissão anterior à janela, não é novo apesar de continuar a aparecer em pesquisas). Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only, ACP/UCP e o feed de comércio da OpenAI sem alterações registadas; a multa de €460M da Comissão Europeia à Google (DMA, 23 Jul) mantém o prazo de compliance a fechar na 2ª quinzena de Set 2026, sem desenvolvimento novo esta semana. Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe. Tier 2-5: Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly.ai e Peec.ai sem posts novos verificáveis dentro da janela; Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) sem itens novos com dados dentro da janela; Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Paper académico novo verificado mas sem achado prático distinto o suficiente para entrada própria: **Counter-GEO-Bench** (arXiv:2609.02316, submetido 2 Set, aceite EMNLP 2026) — benchmark de 247 queries testando defesas contra GEO adversarial/distorcivo em 3 LLMs vítima; a melhor defesa reduziu a taxa de sucesso do ataque em, no máximo, 5,7% relativo — registado aqui como contexto sobre a fragilidade das defesas actuais contra conteúdo GEO manipulador, sem acção imediata para a metodologia. Sábado → sem drafts semanais.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-02: lançamento do Claude Sonnet 5 como default em claude.ai Free/Pro, estudo Semrush/SEL sobre ChatGPT Thinking mode e sobreposição de domínios citados, análise de logs da Peec AI sobre como o ChatGPT Deep Research lê um site, paper arXiv:2606.20065 "GEO at Scale" e paper arXiv:2606.12439 sobre riscos de governação do GEO). Verificação por item: o default do Claude Sonnet 5 já estava reflectido em `references/models.md` (secção Anthropic); o estudo Semrush/SEL sobre Thinking mode já estava absorvido em `references/engine_playbooks.md` (bloco `chatgpt`, PT+EN, item 3); os três restantes — análise de logs da Peec AI, arXiv:2606.20065 e arXiv:2606.12439 — nunca tinham sido absorvidos apesar de terem conteúdo durável (mecanismo de subestimação de citações; estatística de 78% de citações em sites corporativos com amostra de 100k+ respostas; risco de concentração de influência), 64 dias sem absorção. **Absorvidos hoje**: Peec AI + arXiv:2606.12439 em `references/frameworks.md` §5 (nova secção "Citation counts undercount real exposure"); arXiv:2606.20065 em `references/benchmarks.md` como §38, com nota de `Last refresh` actualizada. Truncado para 60 headers (2026-07-03 a 2026-09-05) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o item do dia é um lançamento de modelo sem mudança divulgada de mecânica de citação, e um caso comportamental (Continente) que reforça uma leitura já em curso sem a confirmar, não uma mudança confirmada de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-04

### 🔵 Anúncios oficiais

- **Google lança Gemini 3.8 Flash e Gemini 3.8 Flash Cyber** — [blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) (2 Set 2026; `WebFetch` a blog.google bloqueado pelo proxy desta sessão, corroborado via `WebSearch` — DataCamp, eesel.ai, tech-insider.org). Preço introdutório $0,75/$3,75 por milhão de tokens input/output (mesma banda do 3.7 Flash) válido até 31 Dez 2026, sobe para $1,50/$7,50 a partir de 1 Jan 2027; cache de input a $0,075/milhão, sobe para $0,15/milhão em Jan 2027 — mudança de preço, item Tier 1b sempre. Nenhum dos dois modelos é ainda default em AI Mode ou AI Overviews (continuam em Gemini 3.5 Flash / Flash-Lite). `references/models.md` actualizado (tabela Google + notas de preço).

### 📊 Estudos & dados

- **Claude e Claude Code são motores de resposta distintos** — [Profound](https://www.tryprofound.com/blog/claude-and-claude-code-are-distinct-answer-engines) (24 Ago 2026), corroborado por [Search Engine Journal](https://www.searchenginejournal.com/claude-code-rarely-searches-web-compared-claude-data/587584/) (31 Ago 2026). O Claude (claude.ai) usa pesquisa web em 93% das respostas, o Claude Code só em 13%; as marcas citadas para o mesmo prompt só coincidem em cerca de 20% entre os dois. Explica um mecanismo (não só "aconteceu X") — absorvido em `references/frameworks.md` §5 e no bloco `claude` (PT+EN) de `references/engine_playbooks.md`, per regra da "doutrina do porquê".
- **YouTube sobe para 22,9% de share nas citações do Google AI Overviews** — [Ahrefs](https://ahrefs.com/blog/most-cited-domains-ai-overviews/) (actualização Set 2026, 3M+ queries US; era 20,9% em Jun 2026). `references/engine_playbooks.md` (bloco `gemini`, PT+EN) actualizado.

### ⚙️ Mudanças nas plataformas

- **Mistral lança "Agentic Search"** — [mistral.ai/news/agentic-search](https://mistral.ai/news/agentic-search) (20 Ago 2026 — nunca reportado nesta routine até hoje, confirmado por grep antes de escrever). A API ganha 5 operações (search/open/navigate/read/grep) que deixam o modelo abrir e verificar documentos activamente em vez de aceitar só excertos de retrieval pré-cortados; a accuracy no FinanceBench sobe de 26,7% para 86% com o modo activo. Mudança de mecânica de citação/retrieval de um vendor coberto — corrige o texto de `references/models.md` (secção Mistral) e do bloco `mistral` (PT+EN) de `references/engine_playbooks.md`, que ainda diziam "a API não expõe pesquisa de primeira parte".
- **Microsoft confirma unificação de Copilot consumer + enterprise num "super app"** — [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/microsoft-unifies-consumer-and-enterprise-copilot-in-push-for-single-ai-platform/) (Nadella, 29 Jul 2026; funcionalidades como Deep Research, Group Chat, Podcasts e Mico começaram a ser descontinuadas a partir de 18 Ago, rollout ainda em curso em Set 2026). Sem mudança de mecânica de citação confirmada ainda, mas a fronteira entre o bloco `copilot` (consumer) e o M365 Copilot (empresarial) pode ficar menos nítida ao longo do mês — nota de contexto adicionada ao bloco.
- **ChatGPT designado "Very Large Online Search Engine" (VLOSE) pela Comissão Europeia** ao abrigo do Digital Services Act — [Winbuzzer](https://winbuzzer.com/2026/09/01/eu-designates-chatgpt-tougher-dsa-search-engine-scrutiny-xcxwbn/) (31 Ago 2026). Aumenta obrigações de transparência e auditoria na UE para o ChatGPT como motor de pesquisa; sem mudança de mecânica de citação confirmada. Nota de contexto adicionada ao bloco `chatgpt`.

### 📄 Research académico

- **"Retrieved but not ranked: surface-form bias in structural retrieval, from mathematics to agent trajectories"** — [arXiv:2609.01556](https://arxiv.org/abs/2609.01556v1) (Set 2026). Embedders de retrieval falham quando o conteúdo é semanticamente correcto mas formulado de forma diferente da query — Hit@1 cai a 0% no nível mais disfarçado testado, mesmo com o item certo no top-10 semântico. Insight prático: espelhar o fraseado provável das perguntas dos utilizadores pesa tanto quanto cobrir o tópico. Absorvido em `references/frameworks.md` §5.
- **"PRO-Step: Step-level Process Reward Optimization for Retrieval-Augmented Generation"** — [arXiv:2609.01658](https://arxiv.org/abs/2609.01658) (Set 2026). Técnica de treino que reduz erro em raciocínio multi-hop em RAG; relevância indirecta — motores RAG multi-passo tendem a penalizar menos conteúdo disperso em várias páginas, mas continuam a recompensar clareza por etapa. Sem achado prático distinto o suficiente para justificar entrada própria em `frameworks.md` — registado aqui, não absorvido.

### 💡 Implicações para destaque.ai

- Claude vs. Claude Code medem-se separadamente: qualquer cliente que peça visibilidade "no Claude" para uso de developer tooling precisa de uma medição dedicada ao Claude Code, não da métrica do Claude consumidor — **actualizar o guião de vendas e o texto de qualquer proposta em curso já esta semana**, antes de a próxima reunião com um cliente técnico assumir os números errados.
- O Mistral deixou de ser um motor "só memória" — o Agentic Search sobe a fasquia do que "presença citável" significa lá (o modelo agora pode abrir e ler a página inteira, não só um excerto). Para clientes onde o Mistral pesa na malha de perguntas, **rever se as páginas-pilar aguentam uma leitura completa do modelo**, não só o parágrafo-resposta do topo — sem prazo firme, entra no próximo ciclo de auditoria.
- A contradição sobre o Ads Manager em Portugal (ver alerta) é o item accionável desta semana: **pedir a alguém com acesso a browser normal para tentar o registo real em ads.openai.com com país Portugal antes de terça-feira, 8 de Setembro** — a routine não tem browser autenticado para fechar isto sozinha, e as fontes secundárias já não concordam entre si.

### 🚨 Alerta ao founder (actualizado, não novo)

O bloco 🚨 ALERTA FUNDADOR no topo do feed foi actualizado hoje: a pesquisa desta sessão encontrou fontes portuguesas dedicadas que contradizem directamente a leitura de 1 Set sobre o self-serve do OpenAI Ads Manager em Portugal. Isto não é um item novo que cruza o limiar sozinho — é a mesma situação a ficar mais urgente, com o prazo a 4 dias e duas leituras opostas nas fontes secundárias. Nenhum outro item de hoje (Gemini 3.8 Flash, Agentic Search do Mistral, unificação do Copilot, designação VLOSE do ChatGPT, o estudo Claude/Claude Code) muda a agenda da semana do founder por si só.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Terceira corrida desta secção. Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **mistral** — externo: Agentic Search (20 Ago 2026, ver acima) — mudança de mecânica genuína, bloco reescrito (PT+EN) e `models.md` corrigido.
- **claude** — externo: estudo Profound Claude vs. Claude Code (ver acima) — mecanismo novo absorvido no "Como decide" do bloco (PT+EN).
- **gemini** — externo: Gemini 3.8 Flash/Flash Cyber (contexto, sem mudança de default) + refresh do dado YouTube 20,9%→22,9% (item 3, PT+EN).
- **chatgpt** — externo: designação VLOSE (contexto) + contradição nova sobre o Ads Manager PT no item 7 (PT+EN) — ver alerta.
- **copilot** — externo: unificação Copilot consumer+enterprise anunciada por Nadella (contexto, sem mudança de mecânica confirmada, PT+EN).
- **grok, deepseek, llama, perplexity, google_aio, google_ai_mode, copilot_bing** (7 motores) — externo: nenhuma mudança de mecânica de citação/retrieval identificada na janela de 24-72h, confirmado por research dedicado por motor. Candidatos revistos e descartados por já cobertos: Hybrid Compute on Mac/PII-TRACE do Perplexity (já em 09-02); expansão dinâmica do AIO e carrossel "Preferred Sources" (já em 08-30); Grok 4.7 anunciado por Musk em post social a 2 Set (~11-12 Set esperado) — anúncio verbal sem model card, preço, ID de API ou benchmark publicado, não é lançamento confirmado, tratado como rumor a vigiar, não reportado como facto.
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-03); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração. `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para praticamente todos os domínios tentados nesta corrida — não só a lista habitual (anthropic.com, openai.com, developers.google.com, blogs.bing.com, arxiv.org), mas também help.openai.com, ahrefs.com, mistral.ai, seroundtable.com, leak.pt, adclickgroup.com, soku.ai e en.wikipedia.org — todos os achados vêm de `WebSearch` com corroboração cruzada entre fontes independentes, nenhum de leitura directa da página primária. Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por não confirmados ou fora de âmbito**: Grok 4.7 (anúncio verbal de Musk, 2 Set, sem lançamento — ver passagem por motor acima); DeepSeek-V4-Pro (GA desde 13 Ago, fora da janela, não é novidade); reconfirmação Ahrefs dos 38% de citações AIO fora do top-10 (mesmo número já absorvido em `engine_playbooks.md`, sem mudança de valor — não reportado de novo). Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos motores medidos; a multa de €460M da Comissão Europeia à Google (DMA, 23 Jul) tem prazo de compliance a fechar na 2ª quinzena de Set 2026, pode ser bloqueio regulatório relevante a vigiar nos próximos dias, sem desenvolvimento concreto ainda. Watch AI ads em Portugal: **item central do dia** — ver alerta e secções acima. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin): só Lily Ray com item verificável novo na janela — entrevista "20 for 20" na Search Engine Land (2 Set 2026), sobre porque atalhos raramente vencem em SEO/AI search; qualitativo, sem dado novo, não citado como item próprio. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sexta-feira → **drafts semanais gerados** em `drafts/2026-09-04-weekly.md`.

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-07-01: preview limitado de GPT-5.6 Sol/Terra/Luna via API/Codex, June 2026 spam update, estudo Ahrefs 38%/76% de sobreposição top-10↔AIO, estudo Ahrefs YouTube 20,9% de share, Perplexity Deep Research no Computer a correr em Claude Opus 4.6). Todos os itens já bem absorvidos ou superados: o preview de GPT-5.6 foi superado pelo GA completo (9 Jul 2026), já em `references/models.md` (tabela OpenAI); a estatística 38%/76% de sobreposição top-10↔AIO está em `references/engine_playbooks.md` (bloco `google_aio`, PT+EN) desde sessões anteriores, e o número foi reconfirmado hoje sem mudar (ver nota de integridade); a estatística YouTube 20,9% foi actualizada hoje para 22,9% no mesmo bloco (`gemini`), superando a entrada de julho; o June 2026 spam update é histórico de aplicação de política já superado pelos updates de Agosto (já cobertos em sessões de 08-19 a 08-28); Perplexity Deep Research no Computer com Claude Opus 4.6 é histórico de produto superado pelas versões Claude posteriores (Opus 5, Sonnet 5, Fable 5.1) já reflectidas em `models.md`. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-07-02 a 2026-09-04) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são um lançamento de modelo sem mudança de default, uma correcção de mecânica de um vendor de peso secundário na malha de perguntas (Mistral, já reflectida em `engine_playbooks.md`/`models.md` sem exigir reescrita do audit workflow), um estudo que separa dois produtos já tratados como distintos na prática, e uma contradição de fontes secundárias por resolver, não uma mudança confirmada de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-03

### 🔵 Anúncios oficiais

- **Anthropic lança Claude Fable 5.1 e Claude Mythos 5.1** — [anthropic.com/claude-fable-and-mythos-5-1](https://www.anthropic.com/claude-fable-and-mythos-5-1) (1 Set 2026; `WebFetch` a anthropic.com bloqueado pelo proxy desta sessão, corroborado via `WebSearch` por [MarkTechPost](https://www.marktechpost.com/2026/09/01/anthropic-releases-claude-fable-5-1-and-claude-mythos-5-1-52-6-on-terminal-bench-science-and-75-cheaper-cache-reads/) e [9to5Mac](https://9to5mac.com/2026/09/01/anthropic-upgrades-claude-with-new-fable-5-1-model-details-here/)). Fable 5.1 (GA) sucede o Fable 5: 1M tokens de contexto, 128K de output máximo, 52,6% no Terminal-Bench-Science. Mythos 5.1 sucede o Mythos 5, mas fica restrito a programas de acesso de confiança (sucessor do "Project Glasswing"), sem disponibilidade geral. Preço nominal inalterado ($10/$50 por milhão de tokens input/output, igual ao Fable 5), mas leituras de cache ~75% mais baratas tornam workloads agentic típicos ~25% mais baratos na prática — mudança de preço efectivo, per a regra Tier 1b. `references/models.md` actualizado (tabela Anthropic + notas de preço); nenhum dos dois modelos é default em produto de AI search, por isso sem mudança ao mapeamento `claude` em § Deck Builder API mappings.

### 💡 Implicações para destaque.ai

- Awareness apenas: Fable 5.1/Mythos 5.1 não mudam o modelo usado por nenhum produto de AI search medido (ChatGPT, Gemini, Perplexity, Copilot continuam nos seus próprios modelos) — sem acção no scorecard nem no teste multi-motor do Deck Builder, que continua a testar Claude via `claude-sonnet-5`.
- Sem jogada nova com prazo hoje. O alerta de 1 Set (self-serve do OpenAI Ads Manager em Portugal) continua aberto — **verificar até 8 de Setembro** se uma conta PT chega a ecrã de criação de campanha, per o prazo já registado; restam 5 dias.

### 🚨 Alerta ao founder (avaliado, não accionado)

Nenhum item de hoje cruza o limiar de "mudaria a agenda da semana dele": o lançamento Fable 5.1/Mythos 5.1 é radar de modelo sem mudança de mecânica de citação nem de produto de AI search. O alerta de 1 Set (ChatGPT Ads Manager self-serve em Portugal) mantém-se no topo do feed, agora a meio do prazo de 8 de Setembro sem confirmação de execução — ver digest acima.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Segunda corrida desta secção (primeira em 2026-09-02). Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` reescrita em todos com a data de hoje):

- **claude** — externo: Anthropic lançou Fable 5.1/Mythos 5.1 (ver acima); registado no bloco como contexto — nenhum dos dois é default em produto de AI search, por isso a alavanca do bloco não muda.
- **chatgpt, gemini, grok, deepseek, mistral, llama, perplexity, google_aio, google_ai_mode, copilot, copilot_bing** (11 motores) — externo: nenhuma mudança de mecânica de citação/retrieval identificada na janela de 24-72h, confirmado por research dedicado por motor (dois agentes de research independentes, um por tier de fonte e outro por motor). Candidatos revistos e descartados por já cobertos em dias anteriores: expansão dinâmica do Google AI Overviews e caixa "Pergunta o que quiseres" por defeito (já em 08-30); rollout mundial do relatório de AI performance na Search Console (já em 09-01); Perplexity Hybrid Compute on Mac / PII-TRACE (já em 09-02); teste de renomeação "Copilot Search" → "AI Overviews" no Bing (já em 08-29).
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão".
- **idade** — todos os 24 blocos foram revistos ontem (2026-09-02); nenhum bloco com mais de 30 dias sem revisão. Nenhum "motor por rever" a assinalar hoje.

### Nota de integridade de dados

Research feita por dois agentes dedicados (um por tier de fonte — Tier 1/1b/watches; outro por mecânica de motor — Tier 2-5 + passagem por engine) usando `WebSearch` com cross-corroboração, dado que `WebFetch` directo a anthropic.com, openai.com, developers.google.com, blogs.bing.com e arxiv.org continua bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`). Sem acesso a Gmail MCP nesta sessão — digest fica no news-feed em vez de email, per regra de fallback (sem item de alerta novo hoje, por isso sem bloco de alerta no digest). **Candidatos investigados e descartados por fora de âmbito** (sem mecânica de citação/GEO, mesmo critério usado para excluir "Claudeforce" e outras parcerias enterprise noutras sessões): Anthropic "Enterprise Frontier Safeguards" (1 Set 2026, monitorização de abuso em infra-estrutura do próprio cliente — segurança enterprise, não retrieval); OpenAI "Astra" a ultrapassar o limiar "Critical" de cibersegurança no Preparedness Framework (1 Set 2026, disclosure de segurança de modelo, sem produto de AI search afectado); mudança do parâmetro `quality` por defeito no Grok Imagine (geração de imagem, não pesquisa). **Candidatos descartados por já cobertos** (ver secção "Passagem diária por motor" acima para a lista completa). Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos motores medidos, sem confirmação nova de chegada à UE/Portugal, sem mudança de spec ACP/UCP nem de atributos do Merchant Center dentro da janela. Watch AI ads em Portugal: **sem novidade de estado** — o self-serve do OpenAI Ads Manager continua na mesma posição registada a 1-2 Set (beta aberta à Europa incl. Portugal por herança de mercado, sem confirmação país-a-país); Google reafirmou (via porta-voz, fonte secundária) não ter planos divulgados de trazer anúncios do AI Mode à UE. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) sem itens verificáveis novos na janela além do roundup #SEOFOMO de Aleyda Solis de 30 Ago (fora da janela de 24-72h, e o item central — parâmetros `goto` do Google — já coberto em 08-29). Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (acesso directo a arxiv.org bloqueado pelo proxy; candidatos encontrados via `WebSearch` datam de Out 2025/Jan 2026, fora da janela). Quinta-feira → sem weekly drafts (só sextas).

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-06-30: Google AI Mode atinge 1B utilizadores mensais com Gemini 3.5 Flash como default, Claude Tag, preview do GPT-5.6 e retirada do GPT-4.5, estudo "AEO Statistics 2026" da omnibound.ai, estudo llms.txt de 10,13% de adopção em ~300k domínios com 408 pedidos de crawler em 500M+ eventos, estudo de 68% de zero-click nos EUA, Perplexity Deep Research expandido para Computer, Google May 2026 Core Update concluído, survey académico de arquitecturas RAG). Todos os itens duráveis já estavam bem absorvidos: Gemini 3.5 Flash default está em `references/models.md` (secção Google); Claude Tag está em `references/models.md` linha 98; GPT-5.6 e a retirada do GPT-4.5 estão em `references/models.md` (secção OpenAI); o estudo llms.txt (10,13%/300k domínios/408 pedidos) está reflectido em `references/engine_playbooks.md` linha 19; o estudo de 68% de zero-click está em `references/benchmarks.md` §31 (como o valor mais recente, 68,01%); o "AEO Statistics 2026" da omnibound.ai já está sinalizado em `references/benchmarks.md` linha 211 como fonte sem metodologia/amostra/entidade divulgada, correctamente excluído dos números citáveis. O Deep Research/Computer da Perplexity e o May Core Update são histórico de produto/algoritmo superado por entradas mais recentes, sem valor durável adicional a extrair. O survey RAG (arxiv 2506.00054) é uma categorização genérica sem achado prático distinto do já coberto em `frameworks.md` §5. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-07-01 a 2026-09-03) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o item do dia é um lançamento de modelo sem mudança de mecânica de retrieval, citação ou pesos de scorecard, e nenhum dos dois modelos é default em produto de AI search.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-02

### 🔵 Anúncios oficiais

- **OpenAI — self-serve do ChatGPT Ads Manager abre na Europa, Médio Oriente, Norte de África e Índia; negócio de ads ultrapassa $1 mil milhões de receita anualizada em menos de 200 dias** — [Digiday](https://digiday.com/media-buying/openais-chatgpt-ads-business-hits-1-billion-run-rate-as-europe-gets-self-serve-access/), [CNBC](https://www.cnbc.com/2026/08/31/open-ai-chatgpt-ads-revenue.html), [Forbes](https://www.forbes.com/sites/gabrielalinzainescu/2026/08/31/openais-chatgpt-ads-hit-1-billion-run-rate-in-just-200-days/), [Storyboard18](https://www.storyboard18.com/amp/advertising/chatgpt-ads-crosses-1-billion-annualised-revenue-run-rate-as-openai-expands-global-rollout-109405.htm), [aninews](https://aninews.in/news/business/indian-advertisers-to-get-direct-access-to-chatgpt-ads-as-openais-ad-business-hits-1-billion-annualised-run-rate20260831204648/), [bestmediainfo](https://bestmediainfo.com/mediainfo/mediainfo-digital/chatgpt-ads-crosses-1-billion-run-rate-as-self-service-access-expands-12478512) (anunciado 31 ago 2026, self-serve activo desde 1 set 2026). A partir de 1 de setembro, "eligible advertisers" podem comprar directamente via Ads Manager nos mesmos 31 mercados europeus onde os anúncios já corriam desde 24 ago (incl. Portugal), além do Médio Oriente e Norte de África; Índia com abertura faseada a 4 set (mínimo diário ₹725, ~$8). Até aqui a compra nesses mercados só corria por via de agências e da equipa OpenAI Ads Solutions. `[verificar de primeira mão]` — sem confirmação nesta sessão de que uma conta com país Portugal chega a ecrã de criação de campanha (`WebFetch` a openai.com bloqueado pelo proxy; ver nota de integridade).

### 💡 Implicações para destaque.ai

- Item central do dia, e é o que actualiza o alerta de 21 ago: **até 8 de setembro, testar com uma conta real se o registo no Ads Manager com país Portugal chega a ecrã de criação de campanha** (ou onde bloqueia, seguindo o procedimento de verificação de primeira mão do `daily-prompt.md`) antes de propor a qualquer cliente uma oferta de "gestão de AI ads no ChatGPT".
- Se confirmado, é o primeiro motor de IA em que a destaque.ai poderia oferecer compra E medição no mesmo pacote — **decidir esta semana se entra no pitch como serviço novo ou fica em awareness até à próxima ronda de vendas**.
- `references/ai_ads.md` e `references/engine_playbooks.md` (bloco `chatgpt`, PT+EN) actualizados hoje: o estado "self-serve PT fechado", registado desde 24 ago, deixa de estar correcto nesses ficheiros.

### 🚨 Alerta ao founder

Ver bloco 🚨 ALERTA FUNDADOR actualizado no topo do feed — o item do dia cruza o limiar ("mudaria a agenda da semana dele"): fecha o hiato de compra self-serve que o alerta de 21 ago tinha identificado como o obstáculo a uma oferta vendável. Sem Gmail MCP nesta sessão, o alerta fica no news-feed per regra de fallback.

### Passagem diária por motor (12 motores, OBRIGATÓRIA)

Primeira corrida desta secção desde que o requisito entrou em vigor (`engine_playbooks.md`, pedido do founder de 1 Set 2026, PR #95). Passagem pelos 12 blocos (PT+EN, 24 no total, `meta:` escrita em todos):

- **chatgpt** — externo: self-serve Ads Manager abre na Europa/PT (ver acima); bloco e item 7 (PT+EN) actualizados hoje.
- **claude, gemini, grok, deepseek, mistral, llama, perplexity, google_aio, google_ai_mode, copilot, copilot_bing** (11 motores) — externo: nenhuma mudança de mecânica de citação/retrieval identificada na janela de 24-48h, confirmado por research dedicado por motor: Grok ganhou integração mais estreita com X (session search, ligação de conta) sem mudança de mecânica de citação; Mistral Le Chat ganhou pesquisa web com citações por aspas e leitura de PDFs grandes, sem mudança de mecânica; DeepSeek sem novidade de produto ou modelo; Perplexity anunciou Hybrid Compute on Mac e o benchmark PII-TRACE (1 set 2026) — privacidade e computação local, sem mecânica de citação nova; Copilot ganhou "Deep Citations" e analytics de citação no SharePoint, ambos features do M365 Copilot empresarial (documentos internos), fora do âmbito deste bloco de pesquisa web de consumo (`copilot`/`copilot_bing`); google_aio e google_ai_mode sem novidade além da expansão dinâmica (27 ago) e do carrossel "Preferred Sources" (25 ago) já reflectidos nos blocos.
- **interno** (todos os 12 motores) — sem acesso, nesta sessão, ao export `comportamento_por_motor` do Tracker (`destaque-ai-tracker/scripts/learning/export-outcomes.mts` não existe neste repo, é produto separado). Registado como "sem acesso a dados do Tracker nesta sessão" — distinto de "sem base" por ausência de sinal; fica marcado para quem correr a routine com acesso ao Tracker.
- **idade** — nenhum bloco tinha linha `meta:` antes de hoje (é a primeira passagem desde que a exigência existe); a partir de agora a idade de cada bloco fica mensurável dia a dia.

### Nota de integridade de dados

`WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para openai.com, techstartups.com, digiday.com — verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes (Digiday, CNBC, Forbes, Storyboard18, aninews, bestmediainfo, techtimes, channelinsider), todas datadas 31 ago-1 set 2026 e mutuamente consistentes no facto central (self-serve abre em beta na Europa/MENA/Índia a 1 set). Nenhuma fonte nomeia Portugal fora da lista herdada dos 31 mercados de 24 ago — tratado como incluído por herança, não confirmado país a país; daí o `[verificar de primeira mão]` e o prazo do alerta. Sem acesso a Gmail MCP nesta sessão — alerta e digest ficam no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por fora de âmbito ou já cobertos**: Anthropic/Salesforce "Claudeforce" (26 ago) — parceria de CRM agentic, sem mecânica de citação/pesquisa, mesmo critério usado para excluir anúncios societários/enterprise da Anthropic noutras sessões; Claude beta skill/plugin security scanning para Enterprise — segurança de plataforma, fora do âmbito GEO/AEO; ChatGPT Healthcare Public Data para Clinicians (EUA) — produto vertical sem mecânica de citação; Google Search Central Live Deep Dive Europe em Barcelona (30 set-2 out) — logística de evento, sem conteúdo técnico novo; Google Search mostrando menos PDFs (bug identificado ~25 ago, já corrigido a 27 ago segundo Mueller) — glitch pontual já resolvido, sem mudança algorítmica confirmada nem dado publicado; migração automática para Google AI Max em campanhas Search a partir de 1 set — produto de Google Ads já coberto estruturalmente em `references/ai_ads.md` (linha PMax/AI Max), sem facto novo de mecânica de citação. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos três motores (OpenAI Instant Checkout descontinuado desde março; Google Universal Cart/UCP sem data PT/EEE; Perplexity Instant Buy EUA-only). Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos revistos: SAGEO Arena 2602.12187, já fora da janela de 30 dias; 2604.25707 e 2605.25517 já cobertos em sessões anteriores). Quarta-feira → sem drafts semanais (só sextas).

### Absorção antes do truncate (passo 1 de manutenção)

news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga (2026-06-29: Google June 2026 Spam Update com extensão das spam policies a AI answer manipulation, guia oficial do Google "GEO/AEO = SEO", OtterlyAI AI Citation Economy Report 2026 com 11% de sobreposição ChatGPT/Perplexity e 52,5% de citações em plataformas de comunidade, estudo Ahrefs/SEJ de 97% dos ficheiros llms.txt sem qualquer pedido de crawler). Todos os quatro itens já estavam bem absorvidos antes desta sessão: a extensão das spam policies a AI-answer manipulation está em `references/frameworks.md` (linha 345); o guia "GEO/AEO = SEO" está reflectido em `frameworks.md` e `metrics.md`; o dado de 11% de sobreposição de citações está em `references/benchmarks.md` (linha 146) e é citado directamente em `references/engine_playbooks.md` (secção "Princípio das duas vias"); os 97% de llms.txt sem pedidos estão em `frameworks.md` (linha 28), já reforçados por Originality.ai a maior escala. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-30 a 2026-09-02) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o item do dia é uma mudança de acesso a um canal de compra de anúncios, não uma mudança de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-09-01

### ⚙️ Mudanças nas plataformas

- **Cloudflare — bloqueio por defeito de crawlers "mixed-use" a partir de 15 de setembro de 2026** — [TechCrunch](https://techcrunch.com/2026/07/01/cloudflares-new-policy-pushes-ai-companies-to-pay-for-publishers-content/), [Help Net Security](https://www.helpnetsecurity.com/2026/07/02/cloudflare-ai-crawler-controls/) (anunciado 1 jul 2026, prazo de aplicação a 15 set 2026). Crawlers que combinam pesquisa, uso por agentes e treino de modelos passam a ficar bloqueados por defeito em páginas com anúncios — novos clientes, novos sites e clientes free existentes são afectados automaticamente; clientes pagos com configuração já feita mantêm-na. Site owners podem reverter o default nas definições de segurança antes do prazo.
- **Google Search Console — rollout global concluído do relatório "Search Generative AI performance" e do respectivo opt-out** — [Search Engine Land](https://searchengineland.com/google-search-console-ai-performance-reports-and-search-generative-ai-control-rolling-out-globally-486269), [Search Engine Journal](https://www.searchenginejournal.com/google-search-console-ai-reports-rolled-out-worldwide/587836/) (confirmado 31 ago 2026). O relatório de impressões em AI Overviews/AI Mode e o controlo "Search generative AI control" (opt-out por propriedade), lançados por fases desde junho a um subconjunto de mercados, ficam agora disponíveis em todas as propriedades do Search Console a nível mundial. Sem mudança de âmbito de dados — continua sem cliques, CTR ou queries, e sem equivalente para o Gemini standalone.

### 💡 Implicações para destaque.ai

- O prazo de 15 de setembro da Cloudflare é acionável já: **auditar até essa data as configurações de crawler dos clientes que usam Cloudflare (sobretudo planos free/novos)** para confirmar que ClaudeBot, GPTBot e PerplexityBot não ficam bloqueados por defeito em páginas com anúncios antes de terem sequer oportunidade de citar o conteúdo.
- O relatório de Search Console deixou de ser um privilégio de early adopter — está disponível em todas as propriedades PT desde 31 de agosto. **Incluir já esta semana a baseline de impressões AI Overviews/AI Mode no onboarding de todos os clientes activos**, sem esperar por acesso faseado (deixou de existir).

### 🚨 Alerta ao founder (avaliado, não accionado)

Nenhum item de hoje cruza o limiar de "mudaria a agenda da semana dele": o prazo da Cloudflare é operacional (matéria de auditoria técnica, não de pitch/venda) e a conclusão do rollout do Search Console é a consumação de um processo já registado em junho. O alerta de 21 ago (ChatGPT Ads em Portugal) mantém-se no topo do feed, agora quatro dias além do prazo de 28 ago sem confirmação de execução — ver digest acima.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para developers.google.com, www.searchenginejournal.com, www.seroundtable.com, www.botify.com; verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes em cada item. Sem acesso a Gmail MCP nesta sessão — alerta e digest ficam no news-feed em vez de email, per regra de fallback. **Gap de execução**: última corrida registada foi 2026-08-30 (domingo); sem corrida em 31 ago. Seguindo o precedente de 2026-07-01/2026-08-28, a cobertura de hoje cinge-se à janela de últimas 24-72h, sem backfill do dia em falta. **Candidatos investigados e descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): queda de citações do Reddit no ChatGPT Search e a explicação por operador `site:` no fan-out (já em 08-21 a 08-28, incl. o detalhe fino de -32,1% em citações de páginas de comparação, mesma família de dados Peec AI/Promptwatch); relatório TollBit de scraping desproporcional na Europa (já em 08-15, a estatística "15% de page fetchers em URLs bloqueados" é o mesmo estudo H1 2026, corte diferente do mesmo dado); Google August 2026 Spam Update (concluído, já em 08-19/08-21/08-22/08-28); directiva "Content Signals" da Cloudflare (tema de robots.txt distinto do bloqueio de crawler de hoje, já em `references/frameworks.md` §2, 6 jul); pricing do Claude Sonnet 5 e correcção do aumento cancelado (já em 08-29); redirects google.com/goto e suspensão de site reputation abuse no EEE (já em 08-29). Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de modelo novo confirmado na janela — GPT-5.6, Gemini 3.7 Flash e a correcção de pricing da Anthropic já absorvidos. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos três motores. Watch AI ads em Portugal: **sem novidade de estado** — self-serve do OpenAI Ads Manager para os 31 mercados europeus, incl. Portugal, continua sem data confirmada, compra só via equipa Ads Solutions e parceiros certificados. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela para além da família Reddit/fan-out já coberta. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidato revisto: 2607.14035, já coberto em sessões anteriores). Terça-feira → sem weekly drafts.

**Absorção antes do truncate (passo 1 de manutenção)**: news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga (2026-06-28: retirada do GPT-4.5 do ChatGPT, expansão dos GSC AI performance reports a 23 jun). Ambos os itens já estavam bem absorvidos: GPT-4.5 em `references/models.md` (tabela OpenAI, linha de retirement); a expansão dos GSC AI reports em `references/metrics.md` §"Google Search Console" (histórico completo jun→ago já documentado, incl. a conclusão de 31 ago acrescentada nesta própria entrada). Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-29 a 2026-09-01) depois da absorção. **Absorção adicional do dia**: item de hoje sobre o rollout global do Search Console explica um mecanismo de medição (não só "aconteceu X") — absorvido em `references/metrics.md` (nova entrada "Update 31 Aug 2026 — global rollout complete") e `references/models.md` § Google Search Console, per regra "doutrina do porquê".

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são uma mudança de default de infra-estrutura de crawling (ainda não em vigor, prazo a 15 set) e a conclusão de um rollout já documentado, não uma mudança de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-08-30

### ⚙️ Mudanças nas plataformas

- **Google — AI Overviews expande dinamicamente para o estado completo** — [Search Engine Land](https://searchengineland.com/google-is-dynamically-expanding-ai-overviews-for-some-queries-486200), [Search Engine Roundtable](https://www.seroundtable.com/google-ai-overviews-push-ai-mode-responses-41974.html), [Search Engine Journal](https://www.searchenginejournal.com/google-expands-generative-ui-beyond-ai-mode-into-ai-overviews/586452/) (confirmado pela Google, notado pela indústria a 27 ago 2026). Em queries onde os sistemas da Google determinam maior utilidade, o AIO expande automaticamente para uma resposta completa tipo AI Mode — sem o utilizador clicar em "Mostrar mais" — com a caixa "Pergunta o que quiseres" já aberta; os resultados orgânicos ficam mais abaixo na página. A Google diz que cancela a expansão se o utilizador já tiver começado a percorrer a página, para não perder a posição de leitura, e que dados internos mostram maior utilidade percebida e mais exploração de seguimento.
- **Google — AI Mode adiciona carrossel de links para tópicos em desenvolvimento** — [Search Engine Journal](https://www.searchenginejournal.com/google-brings-developing-topic-link-carousels-to-ai-mode/587022/), [Search Engine Roundtable](https://www.seroundtable.com/google-ai-mode-link-carousels-41947.html), [Search Engine Land](https://searchengineland.com/google-adds-link-carousels-for-developing-topics-in-ai-mode-485884) (anunciado por Robby Stein, VP Product Search, via X, ~25 ago 2026). Para perguntas sobre um tópico em desenvolvimento (notícia recente, evento a decorrer), o AI Mode passa a mostrar uma fila horizontal de links de artigos ("Preferred Sources") entre secções da resposta — a mesma funcionalidade já existia nas AI Overviews desde maio. Rollout em desktop primeiro; mobile "em breve", sem data.

### 💡 Implicações para destaque.ai

- A expansão dinâmica do AIO empurra ainda mais os resultados orgânicos para baixo da dobra — reforça o argumento comercial de que ranking clássico deixa de bastar como prova de visibilidade; **incluir este mecanismo no discurso de vendas desta semana como novo dado de contexto**, sem exigir mudança de serviço.
- O carrossel de "Preferred Sources" no AI Mode para tópicos em desenvolvimento é uma via de exposição adicional, não uma citação inline — só relevante para clientes que publicam análise fresca de eventos do sector (poucos clientes B2B SaaS PT publicam neste ritmo); **sem jogada com prazo, awareness apenas**.
- Nenhuma implicação requer alteração de scorecard do Tracker — ambos os mecanismos são apresentação/UI da resposta, não mudança de retrieval ou de peso de citação.

### 🚨 Alerta ao founder (avaliado, não accionado)

Nenhum item de hoje cruza o limiar de "mudaria a agenda da semana dele": ambos são mudanças de apresentação da resposta do Google, sem mecânica de retrieval/citação nova nem janela comercial a abrir/fechar. O alerta de 21 ago (ChatGPT Ads em Portugal) mantém-se no topo do feed, agora dois dias além do prazo de 28 ago sem confirmação de execução — ver digest acima.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para developers.google.com, anthropic.com, openai.com; verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes (Search Engine Land, Search Engine Roundtable, Search Engine Journal, PPC Land). Sem acesso a Gmail MCP nesta sessão — alerta e digest ficam no news-feed em vez de email, per regra de fallback. **Candidatos investigados e descartados por já cobertos**: suspensão de site reputation abuse no EEE (já em 08-29, entra em vigor hoje sem novidade de estado); redirecionamentos google.com/goto (já em 08-29); Google August 2026 Spam Update e queda de citações do Reddit no ChatGPT (já em 08-28); correcção de pricing do Claude Sonnet 5 (já em 08-29). Radar LLM/IA: sem lançamento, deprecação ou mudança de preço de modelo novo confirmada na janela — GPT-5.6 Sol/Luna, Gemini 3.7 Flash e o corte de API já absorvidos em sessões anteriores. Watch agentic commerce: **sem novidade** — checkout in-chat continua US-only nos três motores (OpenAI Instant Checkout descontinuado desde março; Google agentic checkout em AI Mode sem data PT/EEE; Perplexity Instant Buy confirmado EUA-only). Watch AI ads em Portugal: **sem novidade de estado** — self-serve do OpenAI Ads Manager para os 31 mercados europeus, incl. Portugal, continua "coming soon" sem data, compra só via equipa Ads Solutions e parceiros. Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos revistos: 2604.25707, 2605.25517, 2607.14035 — todos já cobertos em sessões anteriores). Domingo → sem drafts semanais.

**Absorção antes do truncate (passo 1 de manutenção)**: news-feed.md tinha 59 headers de data antes desta entrada (chegaria a 60 com a de hoje — sem necessidade de truncar ainda, mas revista por precaução a entrada mais antiga, 2026-06-27, dado que uma futura corrida a vai eliminar em breve). Da entrada de 2026-06-27: o desbloqueio parcial do Claude Mythos 5 já estava absorvido em `references/models.md`. Dois itens **não estavam absorvidos e foram corrigidos agora**: os **Search Agents** e o "Antigravity" do Google I/O 2026 (agente de informação em background, notificação com citações sem query activa) → nova subsecção "Passive discovery" em `references/frameworks.md` §5 + linha em `references/models.md` (secção Google, Products); a mecânica de descoberta passiva por agentes é um achado durável para o pitch GEO. Dois itens revistos e não absorvidos por não cumprirem a barra (produto sem mecânica de citação, mesmo critério usado para excluir "Perplexity Personal/Portable Computer" noutras sessões): Computer Use nativo no Gemini 3.5 Flash; Perplexity Health data hub. `references/engine_playbooks.md` também actualizado hoje (blocos PT e EN de `google_aio` e `google_ai_mode`) com os dois mecanismos de plataforma da entrada de hoje — mudança de "como se aparece" no motor, per regra de manutenção do daily-prompt.md.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens são mudanças de apresentação da resposta (expansão dinâmica, carrossel de fontes), não mudança de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-08-29

### 🔵 Anúncios oficiais

- **Google suspende manual actions por "site reputation abuse" no Espaço Económico Europeu** — [Search Engine Land](https://searchengineland.com/google-wont-respect-manual-actions-for-site-reputation-abuse-in-european-economic-area-486055), [Search Engine Roundtable](https://www.seroundtable.com/google-site-reputation-policy-eea-41968.html) (28 ago 2026). A partir de 30 de agosto, as ações manuais por abuso de reputação de site deixam de afectar rankings nos 27 estados-membros da UE mais Islândia, Noruega e Liechtenstein, por mandato da Comissão Europeia (escrutínio ao abrigo do DMA); as notificações continuam a ser enviadas aos sites, mas sem efeito no ranking dentro do EEE. Reino Unido, fora do EEE, mantém a aplicação normal da política.
- **Google confirma redirecionamentos google.com/goto em links de resultados orgânicos** — [Search Engine Land](https://searchengineland.com/google-confirms-deploying-goto-url-redirects-to-search-results-links-485926) (26 ago 2026). Os links de resultados passam a apontar primeiro para google.com/goto?url=[hash] antes do destino final; a Google diz que o objectivo é dificultar scraping de SERPs por terceiros e por motores de IA. Sem impacto confirmado em ranking ou indexação; ferramentas de rank tracking reportam lag na descodificação.
- **Anthropic — correcção: pricing do Claude Sonnet 5 é permanente em $2/$10, aumento de 1 de setembro cancelado** — [platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing) (anunciado 10 ago 2026; item em falta identificado e corrigido hoje). O aumento programado para $3/$15 por milhão de tokens a partir de 1 de setembro foi cancelado; $2/$10 (input/output) passa a preço standard, deixa de ser introdutório. `references/models.md` ainda documentava o aumento como pendente — corrigido nesta entrada (ver nota de absorção abaixo).

### ⚙️ Mudanças nas plataformas

- **Bing testa renomear "Copilot Search" para "AI Overviews"** — [Search Engine Roundtable](https://www.seroundtable.com/bing-testing-copilot-search-ai-overviews-41953.html) (~26-27 ago 2026). Teste identificado em mobile aproxima a nomenclatura da Microsoft à da Google para a caixa de resposta gerada por IA no topo dos resultados; sem confirmação de rollout total.

### 💡 Implicações para destaque.ai

- A suspensão de penalizações por site reputation abuse no EEE (inclui Portugal) reduz o risco imediato de ações manuais sobre parcerias white-label/branded content de clientes B2B SaaS — mas é medida regulatória e revogável, não sinal de tolerância permanente. Sem jogada com prazo; só awareness a citar se surgir objecção de cliente.
- Os redirects google.com/goto degradam o scraping directo de SERPs por ferramentas de rank tracking — **confirmar até 4 de setembro se a stack de captura do Tracker depende de scraping directo de SERP do Google ou só de crawlers/APIs oficiais**; se depender de scraping, o goto pode introduzir lag ou falhas de parsing nos dados de clientes.
- O erro em `references/models.md` sobre o pricing do Sonnet 5 esteve por corrigir 19 dias (10-29 ago) — **verificar até 1 de setembro se o Tracker ou o Deck Builder citam, em qualquer material voltado a cliente, o aumento de preço da Anthropic entretanto cancelado**.

### 🚨 Alerta ao founder (avaliado, não accionado)

Nenhum item de hoje cruza o limiar de "mudaria a agenda da semana dele": a suspensão no EEE e os redirects goto são desenvolvimentos operacionais/regulatórios sem jogada comercial imediata; a correcção de pricing é interna à skill. O alerta de 21 ago (ChatGPT Ads em Portugal) mantém-se no topo do feed, sem confirmação de execução das jogadas — ver digest acima.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para developers.google.com, anthropic.com, openai.com, www.seroundtable.com — verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes em cada item. Sem acesso a Gmail MCP nesta sessão — alerta e digest ficam no news-feed em vez de email, per regra de fallback. Candidatos investigados e **descartados por já cobertos**: update de spam de agosto e queda de citações do Reddit no ChatGPT Search (ambos já na entrada de 08-28); corte de preço GPT-5.6 Sol e Gemini 3.7 Flash no AI Mode (já absorvidos em sessões anteriores); Perplexity Portable Computer (25 ago, já descartado em 08-28 por não ter mecânica de citação nova). Watch agentic commerce: **sem novidade** — Instant Checkout da OpenAI continua descontinuado desde março; checkout agêntico da Google em AI Mode sem data para Portugal/EEE; Perplexity Instant Buy confirmado EUA-only. Watch AI ads em Portugal: **sem novidade de estado** — self-serve do OpenAI Ads Manager para PT continua fechado, compra via equipa OpenAI Ads Solutions e parceiros certificados (mesma posição do digest de 08-28). Watch Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos já cobertos em sessões anteriores). Sábado → sem drafts semanais.

**Absorção antes do truncate (passo 1 de manutenção)**: news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-06-26: lançamento do Bing Webmaster Tools AI Performance com Citation Share/Intents/Topics/Compare, estudo Ahrefs de queda 76%→38% no Top-10 de citações AIO, e Conductor AEO/GEO Benchmarks Report). O lançamento do Bing AI Performance já estava absorvido (`references/engine_playbooks.md` linha 172/299, `references/metrics.md` linha 226 — Citation Share). Dois itens **não estavam absorvidos e foram corrigidos agora**: o estudo Ahrefs 76%→38% → `references/benchmarks.md` §36; o Conductor AEO/GEO Benchmarks Report → `references/benchmarks.md` §37. `references/benchmarks.md` "Last refresh" actualizado para 29 ago 2026. Truncado para 60 headers (2026-06-27 a 2026-08-29) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são uma suspensão regulatória de penalização, uma mudança de infra-estrutura de scraping da Google, e uma correcção de pricing já documentado; nenhum altera mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-08-28

### 📊 Estudos & dados

- **Google August 2026 Spam Update — impacto acima do normal, dados SE Ranking** — [Search Engine Land](https://searchengineland.com/google-august-2026-spam-update-ranking-impact-485980) (27 ago 2026). Comparação de 100.000 keywords em 20 sectores (17-22 ago vs. baseline 26-31 jul sem update confirmado): 16,71% das URLs top-10 caíram para além da posição 100, vs. 9,2% na baseline — uma URL top-10 ficou ~1,8× mais provável de desaparecer do top-100 durante este update do que num período normal; +12% nas URLs a entrar no top-3 vindas de fora do top-20.
- **Queda de citações do Reddit no ChatGPT Search — explicação parcial** — [Search Engine Land](https://searchengineland.com/reddit-chatgpt-search-citations-fall-report-485473), [Search Engine Journal](https://www.searchenginejournal.com/why-reddits-chatgpt-citation-drop-isnt-fully-explained/586479/). O share de citações do Reddit no ChatGPT Search caiu de 3,83% (18 jul-7 ago) para 0,52% (14-17 ago) — queda relativa de 86,4%. A explicação mais sustentada por dados liga o colapso ao uso crescente do operador `site:` no mecanismo de fan-out do ChatGPT (de ~0,4% para quase 17% das queries a partir de 8 ago). Google AI Overviews e AI Mode mostram apenas declínio gradual (~11% e ~30% respectivamente) na mesma janela, sem o mesmo padrão de queda num único dia. A SEJ sinaliza explicitamente que a explicação ainda não está totalmente fechada.

### 💡 Implicações para destaque.ai

- A queda de 86% do Reddit ser específica do ChatGPT (Google e AI Mode só com declínio gradual) reforça o dado já registado de apenas 11% de sobreposição de citações entre motores — **rever esta semana, com cada cliente activo, se algum brief de conteúdo assume o Reddit como fonte garantida especificamente para visibilidade no ChatGPT**, e ajustar antes do relatório mensal seguinte.
- O spam update de agosto teve impacto ~1,8× acima do normal em volatilidade de ranking — **antes de atribuir qualquer variação de tráfego orgânico de agosto a trabalho de conteúdo recente, recalcular o baseline de cada cliente com dados anteriores a 17 de agosto**, para não confundir efeito de update algorítmico com efeito do trabalho GEO.
- O alerta de 24 ago (ChatGPT Ads em Portugal) chega ao prazo hoje sem mudança de estado externo confirmada (self-serve continua fechado para PT) — **confirmar com o founder esta semana se as duas jogadas originais (Tracker, artigo) foram executadas**; sem essa confirmação a rotina mantém o alerta no topo do feed.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todas as fontes Tier 1 e Tier 2 testadas (anthropic.com, perplexity.ai, searchengineland.com, windowscentral.com, status.search.google.com) — verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes em cada área. **Gap de execução**: última corrida registada foi 2026-08-25 (terça-feira); sem corridas em 26-27 ago. Seguindo o precedente de 2026-07-01, a cobertura de hoje cinge-se à janela de últimas 24-72h, sem tentativa de backfill dos dias em falta. Candidatos investigados e **descartados por já cobertos ou fora de âmbito**: Google Gemini 3.7 Flash no AI Mode (14 ago, já absorvido); corte de preço GPT-5.6 Sol (já registado); Anthropic Model Hardware Standard para controlo de dispositivos físicos/laboratório (27 ago) — anúncio Tier 1 genuíno mas fora do âmbito GEO/AEO/SEO desta skill (não tem mecânica de citação ou pesquisa), mesmo critério usado para excluir notícias societárias/hardware da Anthropic em sessões anteriores; Perplexity Portable Computer (25 ago, agente local via NVIDIA DGX Spark) — mesmo critério, produto sem mecânica de citação nova; estatísticas de adopção de llms.txt (~10%, SE Ranking/Rankability) — categoria de dado já investigada e rejeitada em sessões anteriores por inconsistência entre fontes não-Tier. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos 2604.25707, 2607.14035, 2603.29979 já cobertos em sessões anteriores). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Watch agentic commerce: sem novidade — checkout in-chat da OpenAI continua sem confirmação de expansão à UE; Google AI Mode agentic checkout early-access ainda não documentado para PT. Watch Bing Webmaster Tools AI Performance API: sem novidade — API ainda não existe, "durante 2026" sem changelog novo (Microsoft Q&A). Watch AI ads em Portugal: ver 🚨 alerta e digest acima. Sexta-feira → drafts gerados em `drafts/2026-08-28-weekly.md`.

**Absorção antes do truncate**: news-feed.md tinha 60 headers de data antes desta entrada (limiar) — revista a entrada mais antiga (2026-06-25: Google June 2026 Spam Update, Anthropic Claude Tag, Google Search Central Live Deep Dive Europe, estudo Similarweb 2.5x site visits, estudo Ahrefs 76%→38% Top-10 AIO, WARP/Cornell Tech UGC poisoning, estudo Walker Sands B2B 3% citação, Google llms.txt sem valor de ranking, Google Search Console Gen AI Performance Reports, Google back-button hijacking enforcement, paper arXiv:2603.09296 citation failures). Quatro itens já bem absorvidos ou superados por versões mais recentes: Claude Tag e o Search Central Live Deep Dive Europe (Barcelona já confirmada) estão cobertos em entradas posteriores; a queda 76%→38% no Top-10 AIO está repetida e absorvida via a entrada de 2026-06-26 (mesma stat); a confirmação de que llms.txt não tem valor de ranking (Mueller) já está documentada de forma mais completa em `references/frameworks.md` §1. Quatro itens **não estavam absorvidos e foram corrigidos agora**: WARP (poisoning de agentes deep-research via UGC, 38-62%) → `references/benchmarks.md` §32 + referência cruzada em `references/frameworks.md` §9; Walker Sands (B2B citado em só 3% das AIOs onde já ranqueia) → `references/benchmarks.md` §33; arXiv:2603.09296 (43% de páginas relevantes sem qualquer citação IA) → `references/benchmarks.md` §34; Similarweb (marcas recomendadas por IA têm 2,5× mais visitas) → `references/benchmarks.md` §35. Um item revisto e não absorvido por não cumprir a barra: o enforcement de back-button hijacking (15 jun) é uma política de spam clássico sem mecânica de citação IA — fora do âmbito desta skill, mesmo critério usado para excluir itens equivalentes noutras sessões. Google June 2026 Spam Update e Search Console Gen AI Performance Reports já estão amplamente documentados noutras entradas absorvidas. Nenhuma lacuna genuína adicional identificada. Truncado para 60 headers (2026-06-26 a 2026-08-28) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — os itens do dia são um update de spam já em curso e uma explicação parcial de um fenómeno de citação já registado, não uma mudança nova de mecânica de retrieval, citação ou pesos de scorecard.

## 2026-08-25

Sem novidades significativas hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes em cada área (Tier 1, Tier 1b, Tier 2, Tier 3, Tier 4, Tier 5, e os três watches específicos). Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): expansão de ChatGPT Ads a Portugal/EEE (já concluída a 24 ago, sem novidade de estado hoje); August 2026 spam update (já concluído, 18-21 ago); corte de preço da API do GPT-5.6 Sol (já em 08-21/08-23); Gemini 3.7 Flash no AI Mode (já em 08-16, absorvido em `references/models.md`); queda de citações do Reddit no ChatGPT Search (já em 08-21/08-22, sem confirmação nem desmentido novo desde então — continua por confirmar); estudo Steady Demand de 14.472 citações locais (já em 08-22); experiência de links só-em-JS invisíveis a crawlers de IA (já em 08-22); Promptwatch como concorrente directo do Tracker (já em 08-22). Descontinuação do Instant Checkout da OpenAI desde março 2026 (reaparecida nas pesquisas de hoje como se fosse achado novo): já documentada em entradas anteriores (08-19, 08-20) do watch de agentic commerce — não é facto novo. Candidatos descartados por fora de âmbito: negociações Nvidia-Perplexity para investimento a avaliação >$30B (23 ago, [The Information via Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/nvidia-discusses-perplexity-investment-30-031804276.html)) — notícia financeira/societária, mesmo critério de exclusão usado para notícias equivalentes da Anthropic em sessões anteriores. Candidato investigado e **absorvido em vez de reportado como notícia do dia** por estar fora da janela de 24-48h (publicação ~17-20 ago): bug de sub-reporting de impressões no relatório "Generative AI performance" da Search Console desde 13 ago, confirmado pela Google como falha de logging e não queda real de visibilidade ([Search Engine Land](https://searchengineland.com/google-search-console-generative-ai-performance-report-in-search-data-bug-485215), [Search Engine Roundtable](https://www.seroundtable.com/google-search-console-performance-reports-drop-41884.html)) — adicionado como "Known data quality issue (2)" em `references/metrics.md` §5, para que auditorias que usem GSC como fonte não leiam uma queda de meados de agosto como sinal real. Watch específico agentic commerce: **sem novidade** — checkout in-chat continua limitado aos EUA (Instant Checkout da OpenAI permanece descontinuado desde mar 2026; checkout agêntico da Google em AI Mode com expansão prevista para Canadá/Austrália/Reino Unido, sem data para Portugal/EEE; Perplexity Instant Buy confirmado EUA-only no seu próprio Help Center). Watch específico AI ads em Portugal: **sem novidade de estado** desde o lançamento de 24 ago — self-service da UE continua fechado (gatekept por parceiros); nota de enquadramento nova (não facto novo): comentário da indústria liga o lançamento aos poderes de fiscalização do EU AI Act, activos desde 2 ago, como ângulo de escrutínio regulatório a acompanhar. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, confirmado de novo via Microsoft Q&A, Fabrice Canel mantém "durante 2026" sem changelog novo. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias. Terça-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-24: Anthropic Claude Tag em Slack, Google Search Console Generative AI Performance Reports + toggle de opt-out, métricas de escala do Google I/O 2026 — AI Mode >1B utilizadores, AI Overviews 2,5B utilizadores, Gemini 3.5 Flash como modelo base, Personal Intelligence em ~200 países —, estudo Ahrefs 97%/137.210 domínios llms.txt, 50 domínios mais citados pelo Perplexity, melhorias do Perplexity Deep Research/Labs, estatística Cloudflare de 57,5% de tráfego bot). Quatro itens já bem absorvidos: os "Generative AI Performance Reports" e o toggle de opt-out estão em `references/metrics.md` (linhas 79, 202); a marca de >1B utilizadores mensais do AI Mode e o Gemini 3.5 Flash como modelo base estão em `references/models.md`, secção Google; o estudo 97%/137.210 domínios de llms.txt está corroborado e absorvido em `references/frameworks.md` §1 (citação cruzada com o estudo maior da Originality.ai). Dois itens **não estavam absorvidos e foram corrigidos agora**: o Claude Tag (lançamento 23 jun) estava explicitamente sinalizado como lacuna em `references/models.md` ("Interim vendor releases... e.g. Claude Tag... remain not absorbed") — adicionado agora à secção "Products and which model" da Anthropic; os 2,5 mil milhões de utilizadores mensais das AI Overviews (mesma keynote do I/O que já tinha o dado do AI Mode) foram adicionados à mesma linha de `references/models.md`. Três itens revistos e não absorvidos por não cumprirem a barra: os 50 domínios mais citados pelo Perplexity são um snapshot mensal recorrente da Ahrefs, sem valor duradouro específico face a versões mais recentes da mesma série já referenciadas noutras entradas; as melhorias do Perplexity Deep Research/Labs de jun 2026 estão superadas por evolução posterior do produto (Perplexity Computer, Agent API) já coberta em entradas mais recentes; a estatística de 57,5% de tráfego bot da Cloudflare é um número genérico de tráfego web sem mecânica GEO/AEO específica, fora do âmbito de `references/`. Personal Intelligence em ~200 países: feature de produto sem mecânica de citação, não absorvida, mesmo critério usado para features de produtividade noutras entradas. Nenhuma lacuna genuína adicional identificada. Truncado para 60 headers (2026-06-25 a 2026-08-25) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — dia sem novidades na janela de 24-48h; o bug de logging da Search Console é uma falha de reporting confirmada pela própria Google, não uma mudança de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-08-24

### 🔵 Anúncios oficiais

- **ChatGPT Ads entram em funcionamento em Portugal e em mais 30 mercados do EEE + Suíça** — OpenAI ([openai.com/index/chatgpt-ads-expands-across-europe/](https://openai.com/index/chatgpt-ads-expands-across-europe/), 19 ago 2026, corroborado por [Euronews](https://www.euronews.com/next/2026/08/21/chatgpt-to-start-showing-ads-across-europe-next-week), [Digiday](https://digiday.com/marketing/openais-ads-business-hits-europe-at-the-six-month-mark/), [TechXplore](https://techxplore.com/news/2026-08-openai-ads-chatgpt-europe-week.html) e [marketing4ecommerce](https://marketing4ecommerce.net/en/the-gpt-ads-arrive-in-europe-on-monday-august-24-how-do-they-work/)). A data anunciada a 19 ago cumpre-se hoje: anúncios activos para contas Free e Go em 31 mercados, sem personalização ao arranque (segmentação por tópico da conversa, localização aproximada, dispositivo, hora e língua; histórico de chat e memórias explicitamente excluídos), bloco identificado por baixo da resposta; Plus/Pro/Business/Enterprise/Education continuam sem ads. Personalização exige opt-in explícito e revogável. Compra por anunciantes europeus continua fechada — acesso inicial só via equipa OpenAI Ads Solutions e parceiros; self-service da UE previsto para "mais tarde este verão", sem data.

### 💡 Implicações para destaque.ai

- Ver 🚨 Alerta ao founder acima — é o item accionável do dia, com jogada recomendada e prazo (28 ago).
- Sem mudança adicional de pitch: o modo de compra (self-serve UE fechado) e a ausência de personalização ao arranque são exactamente os já antecipados em 19 ago — hoje confirma-se o estado previsto, não se descobre estado novo. `references/ai_ads.md` actualizado (tabela-resumo + secção ChatGPT).

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) — confirmado de novo hoje ao tentar aceder a openai.com/index/chatgpt-ads-expands-across-europe/; o item acima foi verificado via `WebSearch` com cross-corroboração por seis fontes independentes, todas a citar o mesmo comunicado da OpenAI. **Verificação de primeira mão**: sem browser autenticado com conta ChatGPT Free/Go geolocalizada em Portugal nesta sessão sandbox — não foi possível confirmar visualmente um anúncio numa resposta real; o registo assenta em confirmação oficial + corroboração de imprensa, não em observação directa (nota deixada em `references/ai_ads.md` para a próxima sessão com acesso a um ecrã real tentar reproduzir e citar o texto exacto). Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): August 2026 spam update (18-21 ago, já em 08-19/08-21/08-22); queda de citações do Reddit no ChatGPT Search (já em 08-21/08-22, sem desenvolvimento novo hoje); estudo Steady Demand sobre 14.472 citações locais Gemini/ChatGPT — "grounding drift" ~40% de sobreposição (já em 08-22); Gemini 3.7 Flash no AI Mode (já em 08-16); estatísticas de adopção de llms.txt via Rankability/SE Ranking (já rejeitadas como duplicado em pelo menos sete sessões anteriores); "Perplexity Brain" memória agêntica (já descartada em 06-18/06-19 — produtividade do agente Computer, não mecânica de citação); survey crítico de GEO arXiv:2607.14035 e "Citation Selection to Citation Absorption" arXiv:2604.25707 (já cobertos em sessões anteriores). Candidatos descartados por fora de âmbito: Google Ads API v25.1 (reporting de Google Ads, sem mecânica de citação orgânica); artigo do Search Engine Land sobre Search Console e conteúdo social (publicado 18 ago, reciclagem do lançamento original de 7 jul — fora da janela de 24-48h). Watch específico agentic commerce: **sem novidade** — checkout in-chat da OpenAI continua sem data de expansão à UE confirmada (pivot para "merchant-controlled checkout" de 4 mar 2026 mantém-se o estado mais recente); parceria PayPal-OpenAI referida em notícias de hoje ainda sem data de lançamento internacional. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Fabrice Canel mantém "durante 2026" sem changelog novo. Watch específico de modelo-default: **sem novidade** — nenhum produto de AI search rastreado mudou de modelo default na janela. Radar LLM/IA: sem lançamento de modelo nem mudança de preço de API confirmados na janela. Prompt patterns do segmento: sem novidade. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias. Segunda-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-23: GSC Generative AI Performance Reports, Information Agents para AI Ultra, Bing Webmaster AI Visibility Insights/Citation Share, OpenAI Responses API com resultados de imagem, estudo GNW Consulting/Demand Metric B2B GEO n=225, "Google nomeia GEO e AEO como still SEO", descontinuação de FAQ Rich Results, movimentação de rankings não confirmada 19-21 jun). Cinco itens já bem absorvidos: os relatórios de performance de IA da GSC estão em `references/metrics.md` e `references/engine_playbooks.md`; os Information Agents do AI Mode estão superados por dados mais recentes no playbook `google_ai_mode` de `references/engine_playbooks.md`; o Bing AI Visibility Insights/Citation Share está em `references/engine_playbooks.md` (linhas 171/297) e `references/metrics.md` (linha 224); a citação "still SEO" da Google está em `references/frameworks.md` (linha 258, com a citação exacta); a descontinuação de FAQ Rich Results está reconciliada com o fim de suporte à API, já registado em 2026-08-04. Três itens revistos e não absorvidos por não cumprirem a barra: a API de imagens da Responses API é feature de developer tooling sem mecânica de citação; o estudo GNW/Demand Metric (n=225) não traz número concreto além de "fase de execução" — tema já coberto com dados mais fortes noutras entradas de `references/benchmarks.md`; a movimentação de rankings de 19-21 jun nunca foi confirmada pela Google e está superada pelo spam update de agosto, esse sim confirmado. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-24 a 2026-08-24) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o lançamento dos anúncios do ChatGPT na UE é evento de monetização/mercado já antecipado e registado em 08-19, não uma mudança de mecânica de retrieval, citação ou pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit.

## 2026-08-23

### 🔵 Anúncios oficiais
- **OpenAI corta preços da API do GPT-5.6 Sol em mais de 20%** — [OpenAI Developer Community](https://community.openai.com/t/20-price-reduction-for-gpt-5-6-sol-api-codex-credits-and-chatgpt-work/1391726), 21 ago 2026, corroborado por Reuters/Investing.com e Finimize. Preço promocional até pelo menos 21 nov 2026: input $5,00→$4,00 por milhão de tokens (−20%), cache $0,50→$0,40, output $30,00→$20,00 (−33%). Aplica-se à API pay-as-you-go, créditos Codex e planos ChatGPT Work elegíveis; subscrições Plus/Pro/Business ficam inalteradas. O Sol passa a ser mais barato que o Claude Opus 5 em input e output — a OpenAI enquadra o corte como resposta à pressão competitiva da Anthropic e de labs chinesas, não como mudança de modelo.

### 💡 Implicações para destaque.ai
- O corte de preço não muda mecânica de citação, mas reduz o custo de qualquer ferramenta interna ou de cliente que chame GPT-5.6 Sol via API — **confirmar até sexta-feira, 28 de agosto, se algum componente do Tracker ou Deck Builder usa este modelo directamente**, e recalcular custo unitário se sim.
- A guerra de preços OpenAI/Anthropic é awareness para pitches: custo de acesso via API deixou de ser diferenciador estável entre motores — reforçar, na próxima proposta que levante o tema, que a auditoria GEO mede citação por motor e não escolhe vencedor por preço de API. Sem prazo específico.

**Nota de integridade de dados**: verificação feita via `WebSearch` (sem `WebFetch` directo às 7 fontes Tier 1 nesta sessão). Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): August 2026 spam update (18-21 ago, já em 08-19/08-21/08-22 — concluído); expansão de ChatGPT Ads a 31 mercados europeus incl. Portugal (já em 08-19, lançamento mantém-se a 24 ago, sem novidade de estado hoje); Gemini 3.7 Flash no AI Mode (já em 08-16, absorvido em `references/models.md`); Ahrefs "38% das citações AIO vêm do top-10, era 76%" (estudo de 2 mar 2026, reaparecido de novo nas pesquisas de hoje — já rejeitado em pelo menos seis sessões anteriores); SE Ranking/llms.txt 300k domínios, correlação nula via XGBoost (já em `news-feed.md` desde 08-07, reconfirmado duplicado outra vez); arXiv:2605.25517 "What Gets Cited: Competitive GEO" (já coberto em 2026-06-04, 252k trials); arXiv:2607.14035 survey crítico de GEO (já em 08-22); "Perplexity Brain" memória agêntica (já revisto e descartado em 2026-06-18/19 — produtividade do agente Computer, não mecânica de pesquisa/citação). Candidatos descartados por insuficiente novidade/fora da janela: Ahrefs "YouTube mentions correlação 0,737 em 75.000 marcas" (relatório de 26 mai 2026, fora da janela de 24-48h; tema de sobreposição YouTube/Reddit como fonte citada já coberto genericamente em `references/source_intelligence.md` e `community_intelligence.md` — não qualifica como notícia do dia); AI Overviews em França a 52,6% das queries (tema já extensamente coberto — lançamento 22 jul em 07-29, queixa APIG/Arcom em 08-11 — a percentagem em si sem fonte primária datada firme encontrada nesta sessão); conclusão do rollout global do relatório "Generative AI performance" no Search Console a 11 ago (funcionalidade já coberta desde o lançamento a 3 jun e a expansão de "platform properties" a 29 jul; sem fonte primária Tier 1 confirmando especificamente essa data de conclusão). Candidatos descartados por fora de âmbito: notícias societárias/financeiras da Anthropic (preparação de IPO, revenue run-rate, acordo de computação com a Riot Platforms, contratação de veterano de chips da Google, mudança de política de retenção de dados para clientes empresariais) — mesmo critério de exclusão usado em sessões anteriores. Watch específico agentic commerce: **sem novidade** — checkout in-chat continua bloqueado na UE por AI Act/GDPR/PSD2, sem confirmação de excepção nova. Watch específico AI ads em Portugal: **sem novidade** — lançamento em 24 ago é amanhã; verificação de primeira mão (registo → ecrã de bloqueio) a fazer nesse dia, não hoje. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe. Watch específico de modelo-default: **sem novidade** — nenhum produto de AI search rastreado mudou de modelo default nesta janela (o corte de preço do GPT-5.6 Sol não é uma troca de modelo). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) sem posições substantivas novas verificáveis na janela — apenas listas genéricas de "experts to follow" nas pesquisas de hoje. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning): sem itens verificáveis específicos da janela para além do já capturado em dias anteriores. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias — candidatos encontrados (2603.09296, 2604.19113) têm data de submissão fora da janela (mar/abr 2026). Domingo → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 62 headers antes desta entrada (acima do limiar de 60 com a entrada de hoje) — revistas as três entradas mais antigas prestes a sair no truncate (2026-06-22, 2026-06-21, 2026-06-20). 2026-06-22 não tinha conteúdo ("Sem novidades significativas"). De 2026-06-21: a suspensão/restauro do Claude Fable 5/Mythos 5 por controlo de exportação já está absorvida em `references/models.md` (linha "export-restricted); access restored 01 Jul 2026"); o estudo Ahrefs "AI Overviews reduzem cliques em 34,5%" já está absorvido em `references/benchmarks.md` §1 como o valor anterior ("a versão de março de 2025 reportou 34,5%") face ao valor mais recente (58%, fev 2026); o estudo SparkToro/Similarweb "68,01% de zero-click searches nos EUA, +7,56pp desde 2024" **não estava absorvido** — adicionado agora como `references/benchmarks.md` §31, com URL, amostra e caveat (sem equivalente PT-PT, cf. §17). O Perplexity Personal Computer (orquestrador local/cloud) e o DLP do Microsoft 365 Copilot para pesquisa web, ambos de 2026-06-21, são features de produto sem mecânica de citação nova — não absorvidos, mesmo critério usado noutras entradas para features de produtividade. De 2026-06-20: o evento presencial Google Search Central Live Milão e a votação da próxima cidade do Deep Dive Europe estão superados (Barcelona já confirmada, registado em `drafts/2026-07-17-weekly.md`) — não absorvidos, sem valor durável adicional; o lançamento do GPT-5.5 Instant / descontinuação do GPT-5.2 (12 jun) já está reflectido em `references/models.md` (linha GPT-5.5 Instant, default Free/Go). Nenhuma lacuna genuína por resolver identificada. Truncado para 60 headers (2026-06-23 a 2026-08-23) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o único item do dia é um corte de preço de API, sem mudança de mecânica de retrieval, citação ou crawling.

## 2026-08-22

### 🔵 Anúncios oficiais
- **Google conclui o August 2026 Spam Update** — [Search Engine Journal](https://www.searchenginejournal.com/google-begins-rolling-out-the-august-2026-spam-update/586301/), confirmado no Search Status Dashboard da Google. Rollout global iniciado a 18 de agosto às 09:27 PT, concluído a 21 de agosto (~2 dias e 16h). Terceira spam update de 2026; sem novas políticas anunciadas — aplicam-se as políticas de spam já existentes.

### 📊 Estudos & dados
- **Citações da Reddit no ChatGPT Search caem 86,4% em quatro dias** — dados da Promptwatch via [Search Engine Land](https://searchengineland.com/reddit-chatgpt-search-citations-fall-report-485473). Quota média de citações da Reddit cai de 3,83% (18 jul–7 ago) para 0,52% (14–17 ago). Sem queda comparável nas AI Overviews da Google (2,5%→2,1%, declínio gradual). A Reddit bloqueou o domínio inteiro a crawlers de IA via robots.txt no mesmo período.
- **14.472 citações de IA em pesquisa local analisadas** — Steady Demand via [MarTech](https://martech.org/business-websites-dominate-geminis-local-ai-citations/). Em 1.487 queries locais / 50 áreas metro dos EUA: ~60% das citações da Gemini apontam para o site próprio do negócio; Gemini e ChatGPT só coincidem no mesmo domínio citado em 8% dos casos e na mesma empresa recomendada em 4,2%; repetir a mesma query na Gemini só devolve as mesmas fontes em ~40% das vezes.
- **Links só-em-JavaScript ficam invisíveis para a maioria dos crawlers de IA** — experiência controlada de 41 dias por Vinicius Stanula, [Search Engine Land](https://searchengineland.com/) (19 ago). Só a stack de crawling da Google (não o Googlebot de indexação) executou JS e seguiu os links injetados; GPTBot e Bingbot só os descobriram depois de os links passarem para HTML estático.

### ⚙️ Mudanças nas plataformas
- **ChatGPT Search — mudança no query fan-out** — segundo a Promptwatch (via Search Engine Land), a OpenAI alterou o comportamento de fan-out de queries a 8 de agosto de 2026, coincidindo com o início da queda de citações da Reddit.

### 📄 Research académico
- **"Optimizing Visibility in Generative Engines: A Critical Survey of GEO (2023–2026)"** — [arXiv:2607.14035](https://arxiv.org/abs/2607.14035). Revisão de 45 estudos (nov 2023–jul 2026) conclui que GEO não é uma tarefa de ranking única, mas um pipeline estocástico e parcialmente observável (ativação de pesquisa, crawling/indexação, retrieval, reranking, citação, absorção factual, comportamento do utilizador), com métricas e critérios de evidência ainda pouco padronizados entre estudos.

### 🏭 Vendors & concorrentes
- **Promptwatch entra no radar como o análogo mais directo do Tracker** — [promptwatch.com](https://promptwatch.com/pricing), sinalizado pelo founder a 22 ago. Self-serve, 10 motores (troca o nosso AI Mode+superfícies por Meta Llama), multi-língua, $99-499/mês público, volume-first (3k-50k prompts/mês). Sem integrações first-party, sem registo causal, sem camada de comunidade/carrossel. A jogada de PR deles (estudos de dados próprios, ex. queda de citações da Reddit, retomados por SEL/Forbes) é a lição a copiar com dados PT/EEA. Entrada completa em `references/tools.md` §10.
- **Clinch (adtech) lança "Operational GEO Solution"** — [The AI Journal](https://aijourn.com/clinch-launches-operational-geo-solution-for-the-ai-discovery-era/). Segundo entrante detectado na mesma semana: players de adtech a entrar na operação GEO. Watch: a categoria está a atrair capital de fora do SEO.
- **Whitebox: análise detalhada das solutions a pedido do founder** — medição (visibilidade, sentimento, citações, influência de fontes) sem menção a localização de mercado/língua; geração de conteúdo ("dominate generative search"); e-commerce com optimização de PDP e **insights de preço nas respostas de IA** (ideia boa; os dados do nosso observatório do carrossel já a permitem — candidata a roadmap). Detalhe em `references/tools.md` §9.
- **Whitebox (thewhitebox.io) posiciona-se como "the decision layer for AI answer advertising"** — [Solutions](https://thewhitebox.io/solutions), sinalizado pelo founder a 22 ago. Plataforma GEO (tracking + conteúdo) que afirma optimizar campanhas de anúncios no ChatGPT com contexto orgânico, intenção real e sinais competitivos, incluindo medição de ROAS. Copy de vendor, sem reviews independentes nem pricing público; a compra de ads no ChatGPT ainda está a abrir fora dos EUA, pelo que o histórico de produção destas claims é necessariamente curto. Entrada completa em `references/tools.md` §9.

### 💡 Implicações para destaque.ai
- **A claim "não existe medição para AI ads" morreu hoje**: a Whitebox já a comercializa. O copy do site foi corrigido no próprio dia (commit `5e12402` no destaque.ai). A diferenciação defensável passa a ser: pago e conquistado na mesma malha semanal de perguntas, medidos do mercado do cliente e na língua dele, duas colunas nunca somadas, conta em nome do cliente e avença fixa sem percentagem do investido. Watch: pricing, cobertura EEA e provas de metodologia da Whitebox.
- A dependência de uma única fonte de citação (ex.: Reddit no ChatGPT) é frágil — uma queda de 86% em 4 dias mostra que a citabilidade pode mudar de um dia para o outro por decisão de plataforma (fan-out) ou do próprio site (robots.txt). Reforça o argumento para diversificar presença (site próprio, imprensa, diretórios) em vez de depender de UGC de terceiros.
- Para clientes B2B SaaS locais/PT, a baixa sobreposição entre motores e a baixa repetibilidade de citações (dado Steady Demand) confirma que "aparecer uma vez" não garante visibilidade sustentada — reforça o caso para tracking contínuo (tipo Peec/Profound) em vez de auditorias pontuais.
- O achado sobre links só-em-JS é acionável de imediato: recomendar SSR/pre-render da navegação interna aos clientes, já que mesmo crawlers de IA "avançados" (GPTBot, Bingbot) não executam JS de forma fiável — item técnico concreto para checklists de auditoria GEO.

## 2026-08-21

### 📊 Estudos & dados

- **Share de citações do Reddit na Pesquisa do ChatGPT cai 86% em quatro dias — causa por confirmar** — dados da Promptwatch, reportados por [Search Engine Land](https://searchengineland.com/reddit-chatgpt-search-citations-fall-report-485473), [Forbes](https://www.forbes.com/sites/gabrielalinzainescu/2026/08/20/reddit-nearly-vanishes-from-chatgpt-citations-after-openai-search-change/) e [Yahoo/Axios](https://tech.yahoo.com/ai/chatgpt/articles/reddit-fades-chatgpt-citations-155905767.html), 20 ago 2026; contraponto cético em [Search Engine Journal](https://www.searchenginejournal.com/why-reddits-chatgpt-citation-drop-isnt-fully-explained/586479/). A média diária de citações do Reddit na Pesquisa do ChatGPT caiu de 3,83% (18 jul–7 ago) para 0,52% (14–17 ago) — queda relativa de 86,4%. Um primeiro degrau a 8 ago coincide com fanout queries com operador `site:` a saltar de 0,37% para 16,8% num só dia, mas o colapso maior só chega seis dias depois, a 14 ago — intervalo que a própria Promptwatch admite não conseguir explicar; a empresa classifica a dimensão total da queda como provisória e não exclui um artefacto na sua própria recolha de dados. A OpenAI nega ter como alvo um nível fixo de visibilidade por site e afirma que o Reddit continua a ser citado.

### 💡 Implicações para destaque.ai

- Não é facto assente: a OpenAI desmente publicamente, e a própria Promptwatch pede cautela sobre a dimensão do efeito — não recomendar a clientes que desvalorizem sinais de autoridade ligados a UGC/Reddit com base nisto; tratar como watch, não como mudança de metodologia.
- Se a queda se confirmar nas próximas semanas, ataca directamente a tese "conteúdo de comunidade pesa muito nas citações de IA" usada em vários pitches (Reddit surge como fonte relevante em múltiplos benchmarks já neste news-feed) — mas só no ChatGPT nesta janela; sem sinal equivalente em Perplexity ou Google AI Mode. Reforça o argumento comercial de medir citação por motor, não agregada.
- Awareness accionável para o Tracker: um cliente que dependa de menções em subreddits nichados como prova social para aparecer no ChatGPT pode ver essa exposição mudar sem aviso da OpenAI. Vale revisitar este item dentro de 1-2 semanas para confirmar se persiste, antes de qualquer alteração de metodologia de auditoria.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2/fontes citadas acima (searchengineland.com, searchenginejournal.com, promptwatch.com); o item acima foi verificado via `WebSearch` com cross-corroboração por seis fontes independentes (Search Engine Land, Search Engine Journal, Forbes, Yahoo Tech/Axios, cryptobriefing.com e a thread original de Klaas Foppen/Promptwatch), incluindo a nota cética da SEJ e a negação pública da OpenAI — nenhuma delas omitida. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): expansão de ChatGPT Ads a 31 mercados europeus incl. Portugal — sem novidade de estado desde 08-19 (lançamento mantém-se a 24 ago; detalhe adicional sobre mecânica de opt-out em [Tech Times](https://www.techtimes.com/articles/325091/20260820/chatgpt-ads-reach-europe-monday-opting-out-changes-which-ads-you-see-not-whether-you-see-them.htm), 20 ago, reformula o mesmo facto já registado, sem conteúdo novo); August 2026 spam update (18 ago, já em 08-19); Perplexity Agent API com Grok 4.6/DeepSeek V4/Nemotron (já em 08-16, absorvido em `references/models.md`); Gemini 3.7 Flash no AI Mode (já em 08-16, absorvido em `references/models.md`); estudo SE Ranking/llms.txt 300k domínios (reconfirmado duplicado em pelo menos seis sessões anteriores); "Perplexity Brain" memória agêntica (já em 2026-06-19 do próprio news-feed, revisto na absorção abaixo). Candidatos descartados por fora de âmbito: reorganização de liderança na Google DeepMind (Demis Hassabis passa a Chair/Chief Scientist, 5-6 ago) e lançamentos DeepMind sem relação com pesquisa/citação (WeatherNext, tradução de língua gestual); notícias financeiras/societárias da Anthropic (revenue run-rate $65B, IPO de $2T previsto para outubro, nomeação de Chief Global Affairs Officer) — mesmo critério de exclusão usado em sessões anteriores; redesign visual do Microsoft Edge/Copilot (alinhamento de UI, sem mecânica de citação); alegado "Google August 2026 core/algorithm update" distinto do spam update de 18 ago — sem confirmação oficial da Google, várias fontes admitem não conseguir separar volatilidade de ranking de uma disrupção do Google Ad Manager a 4 ago e de queixas de GA4 real-time na mesma semana — excluído por critério "mudanças algorítmicas confirmadas, não rumor". Watch específico agentic commerce: **sem novidade** — checkout in-chat continua US-only; a consultora Diconium confirma "autonomous checkout is not currently available in Europe" por barreiras regulatórias; o primeiro pagamento agentic de produção na Europa (Worldline/ING/Mastercard, Países Baixos/Bélgica) é de jun 2026, já registado. Watch específico AI ads em Portugal: **sem novidade** desde 08-19 — 24 ago mantém-se a próxima data relevante para a verificação de primeira mão descrita acima na skill. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade**. Watch específico de modelo-default: **sem novidade** — nenhum produto de AI search rastreado mudou de modelo default nesta janela. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) sem posições substantivas novas verificáveis na janela. Tier 4: a discussão do Hacker News sobre o mesmo achado ("ChatGPT has almost stopped citing Reddit", 700+ pontos) corrobora mas não acrescenta dado novo ao já capturado acima. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias. Sexta-feira → drafts semanais gerados em `drafts/2026-08-21-weekly.md`.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-19: GSC Generative AI Performance Reports, Perplexity "Brain", clarificação de llms.txt da Google, Ahrefs -58% CTR com AIO, SE Ranking llms.txt ~10% adopção, UK CMA/DMCC conduct requirements ao Google Search, Google AI Mode >1B utilizadores mensais). Cinco itens já bem absorvidos: os "Generative AI Performance Reports" da GSC estão cobertos em `references/metrics.md` e `references/engine_playbooks.md` (confirmado já na absorção de 08-20); a clarificação da Google sobre llms.txt está superada e mais actualizada em `references/frameworks.md` §1 (reconfirmação de 2 jul 2026, mais recente que este item de jun); o estudo Ahrefs -58% de CTR está em `references/benchmarks.md` (mesma métrica, Feb 2026, 300k keywords, 0,073%→0,016%); a estatística de adopção de llms.txt está coberta pela mesma família de estudo em `references/frameworks.md` §1 ("Otterly, Reboot Online e SE Ranking, ~300k domínios, requests a near-zero"); o marco de >1B utilizadores mensais do AI Mode está em `references/models.md`, secção Google. Um item revisto e não absorvido por não se qualificar (mesmo critério usado em 08-20 para a expansão do Perplexity Computer ao Office): o "Brain" da Perplexity é memória do agente Computer — produtividade, não mecânica de pesquisa/citação. Um item genuinamente por resolver, revisto e passado sem absorção: os requisitos de conduta da UK CMA ao abrigo do DMCC Act (ferramentas de opt-out para editores + atribuição obrigatória em resultados gerativos, prazo de 9 meses a partir de 3 jun 2026) não têm destino limpo na taxonomia actual de `references/` (não é técnica, métrica, modelo nem mecânica de motor específico) — permanece item de baixa actionabilidade (a própria entrada original já o classificava como "awareness, sem ação imediata"), sem legislação equivalente na UE/PT confirmada nesta janela; não forçado para nenhum ficheiro para não diluir a taxonomia existente. Truncado para 60 headers (2026-06-20 a 2026-08-21) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — a queda de citações do Reddit no ChatGPT é candidata natural ("Google muda mecânica de query fan-out" é o exemplo dado em `SKILL.md`, e aqui é o mesmo tipo de mudança noutro vendor) mas falha o critério de confirmação: a OpenAI desmente e a própria Promptwatch classifica os números como provisórios. Sem confirmação primária, fica como watch no news-feed, não como mudança de metodologia de auditoria — revisitar se confirmado.

## 2026-08-20

Sem novidades significativas hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2 (ahrefs.com, searchengineland.com, searchenginejournal.com, seranking.com); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Sem anúncio oficial Tier 1 genuinamente novo e não-duplicado na janela 19-20 ago. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever, não só por memória): August 2026 spam update (18 ago, já em 2026-08-19); Ahrefs "38% das citações AIO vêm do top-10, era 76%" (estudo de 2 mar 2026, reapareceu de novo nas pesquisas de hoje como se fosse notícia da semana — já rejeitado como duplicado em pelo menos seis sessões anteriores); estudo SE Ranking/llms.txt de 300k domínios sobre correlação nula com citação (já em 08-07, reconfirmado duplicado em 08-06, 08-12, 08-17, 08-18); toggle de opt-out de AI features na Search Console (efectivo desde 17 jun, já absorvido em `references/metrics.md`); Gemini 3.7 Flash no AI Mode (já em 08-16); Perplexity Agent API com novos modelos (já em 08-16); survey crítico de GEO arXiv:2607.14035 (já referenciado em sessões anteriores, incl. 08-17). Candidato descartado por fora de âmbito: ChatGPT Ads a expandir a 31 mercados europeus incl. Portugal — já registado em 08-19, lançamento continua agendado para 24 ago, sem novidade de estado hoje. Watch específico agentic commerce: **sem novidade** — checkout in-chat continua US-only (Instant Checkout da OpenAI permanece descontinuado desde mar 2026, redireccionando para apps de terceiros), sem confirmação de expansão europeia do Universal Commerce Protocol da Google nem do Instant Buy da Perplexity. Watch específico AI ads em Portugal: **sem novidade** desde 08-19 — lançamento a 24 ago mantém-se a próxima data relevante. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Microsoft mantém "durante 2026" sem changelog novo. Watch específico de modelo-default: **sem novidade** — nenhum produto de AI search rastreado mudou de modelo default nesta janela. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias — candidatos encontrados (2508.11158, 2601.13938, 2605.29107) têm data de submissão fora da janela (ago 2025, jan 2026, mai 2026 respectivamente). Quinta-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-18: Meta AI Mode no Facebook Search, clarificação de product rich results, aviso de spam policies em AI Overviews/AI Mode, estudo de queda de confiança do consumidor −28pp, expansão do Perplexity Computer ao Microsoft Office, secção de performance IA na Search Console). Três itens já bem absorvidos: Meta/Facebook está coberto na tabela de crawlers de `references/frameworks.md` (linha ~86-87, `Meta-ExternalAgent`/`FacebookBot`); o aviso de spam policies em AI Overviews/AI Mode está absorvido verbatim em `references/frameworks.md` ("Google spam policies apply to AI Overviews / AI Mode (Jun 2026)", mesma data e fonte); a secção de performance IA na Search Console está superada pelo lançamento mais completo dos "Generative AI Performance Reports" (3 jun 2026), já absorvido em `references/metrics.md` e `references/engine_playbooks.md`. Dois itens revistos e não absorvidos por não cumprirem a barra: a expansão do Perplexity Computer ao Microsoft Office é posicionamento de produtividade empresarial, explicitamente não uma mudança de mecânica de pesquisa/citação (o próprio texto da entrada original distingue-o de "motor de pesquisa autónomo") — não se qualifica para `engine_playbooks.md`; o estudo de confiança do consumidor (−28pp, 82%→54%) não divulga metodologia nem sample size (a própria entrada original já pedia cautela) e o tema "trust gap AI search" já está coberto com dados mais robustos em `references/benchmarks.md` §21 (YouGov, 28% trust rate, sample e URL documentados) — duplicação temática sem qualidade adicional, não absorvido. A clarificação de product rich results é actualização de documentação sem impacto em mecânica GEO/AEO, fora do âmbito de absorção. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-19 a 2026-08-20) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — sem novidades na janela.


## 2026-08-19

### 🔵 Anúncios oficiais

- **Google lança o August 2026 Spam Update** — [Google Search Central (X)](https://x.com/googlesearchc/status/2089752491499938186), 18 ago 2026, 09:27 PT (corroborado por [Search Engine Land](https://searchengineland.com/google-releases-august-2026-spam-update-485369), [Search Engine Journal](https://www.searchenginejournal.com/google-begins-rolling-out-the-august-2026-spam-update/586301/) e [Search Engine Roundtable](https://www.seroundtable.com/google-august-2026-spam-update-41895.html)). Terceiro spam update de 2026 (após março e junho), rollout global em todas as línguas e mercados, sem lista de alvos publicada. Google não anunciou nenhuma política de spam nova com este rollout nem confirmou se visa especificamente manipulação de AI Overviews/AI Mode (política clarificada em maio, reforçada no update de junho) — é enforcement da política já existente, não mudança de mecânica.
- **OpenAI expande ChatGPT Ads a 31 mercados europeus, incluindo Portugal** — [openai.com](https://openai.com/index/chatgpt-ads-expands-across-europe/), 19 ago 2026 (corroborado por [Adweek](https://www.adweek.com/media/openai-is-taking-its-ad-business-to-31-new-european-markets/) e [Digiday](https://digiday.com/marketing/openais-ads-business-hits-europe-at-the-six-month-mark/)). Seis meses após o início dos testes nos EUA, anúncios começam a **24 de agosto** em 31 mercados do EEE + Suíça (Alemanha, França, Espanha, Itália, Portugal, Polónia, República Checa, países nórdicos e bálticos, entre outros), apenas nos planos Free e Go — Plus/Pro/Business/Enterprise/Education continuam sem anúncios. Lançamento sem personalização (segmentação só por tópico da conversa, localização, dispositivo e idioma); acesso inicial de anunciantes via equipa OpenAI Ads Solutions e parceiros, self-service via Ads Manager previsto para "mais tarde este verão". A OpenAI já tinha avisado utilizadores EEA/Suíça por email a 15 de agosto.

### 💡 Implicações para destaque.ai

- **Watch específico — AI ads em Portugal, mudança de estado**: pela primeira vez há data exacta (24 ago) e Portugal nomeado explicitamente pela OpenAI como mercado de lançamento. Ainda não é o trigger completo do watch (que é o primeiro anúncio *visível*, não o anúncio da expansão) — mas justifica preparar agora o artigo "chegam os anúncios ao ChatGPT em Portugal" para publicar a partir de 24 ago, e configurar no Tracker a distinção pago/orgânico nas capturas de ChatGPT antes dessa data.
- O spam update de agosto não introduz mecânica nova (a própria Google confirma que não há política nova) — reforça, sem alterar, o argumento de pitch já estabelecido de qualidade/E-E-A-T como hedge a spam updates; sem ação de metodologia.
- Lançamento de ChatGPT Ads sem personalização (targeting só contextual) segue o mesmo modelo já usado no Reino Unido desde 6 jun — reduz o risco imediato de objeção GDPR ao explicar a clientes PT como funcionam estes anúncios, mas o self-service ainda não está aberto a agências PT (gatekept por parceiros até "mais tarde este verão"), pelo que ainda não há oferta imediata de "gestão de AI ads" para vender — awareness accionável, não serviço vendável hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2 (ahrefs.com, searchengineland.com, searchenginejournal.com, seroundtable.com); os dois itens acima foram verificados via `WebSearch` com cross-corroboração por múltiplas fontes independentes cada, incluindo o post oficial de X do Google Search Central e o blog oficial da OpenAI. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever): Ahrefs "38% das citações AIO vêm do top-10, era 76%" (estudo de 2 mar 2026, reaparecido de novo nas pesquisas de hoje, já rejeitado em pelo menos cinco sessões anteriores); estatísticas de adopção de llms.txt (valores incompatíveis entre fontes não-Tier, mesmo padrão já sinalizado e rejeitado em 08-06, 08-12 e 08-17); Perplexity Agent API com Grok 4.6/DeepSeek V4 Flash/NVIDIA Nemotron (já em 08-16); fim do suporte a FAQ rich results na Search Console API (já em 08-04); Gemini 3.7 Flash no AI Mode (já em 08-16); ajustes ao GPT-5.6 (já reconciliados em `references/models.md`, sem novo default de produto de AI search nesta janela). Candidato descartado por fora de âmbito/reciclado: expansão do Universal Commerce Protocol da Google — o texto encontrado hoje é reciclagem do anúncio original do Google Marketing Live de 26 mai 2026 (Universal Cart, BNPL com Affirm/Klarna), sem novidade datada de agosto; watch específico de agentic commerce mantém-se **sem novidade** — checkout in-chat continua US-only, waitlist internacional de feeds sem confirmação de fecho, atributos do Merchant Center continuam os 6 de mai 2026. Watch específico de modelo-default: **sem novidade** — nenhum produto de AI search rastreado mudou de modelo default nesta janela. Watch específico Bing Webmaster Tools AI Performance API: **sem novidade** — API ainda não existe, Fabrice Canel mantém "durante 2026" sem changelog novo, dashboard continua manual-only. Notícias corporativas da Anthropic encontradas hoje (nomeação de Chief Global Affairs Officer, nova joint venture de serviços de IA, membro adicional do Long-Term Benefit Trust) são eventos societários/financeiros sem mecânica de retrieval ou citação — descartadas pelo mesmo critério usado em sessões anteriores para S-1s e reorganizações de liderança. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela para além do spam update, já capturado acima. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos encontrados já cobertos em sessões anteriores). Quarta-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-17: toggle de opt-out de AI features na GSC efectivo, e o benchmark report da DerivateX sobre AI visibility em B2B SaaS). O toggle de opt-out já estava bem absorvido em `references/metrics.md` (secção "Google Search Console", linha 190, com a implicação de auditoria de confirmar o toggle desligado). O benchmark da DerivateX ("AI Presence Score" médio 56,9/100, 44% das empresas abaixo de 50, discovery via AI a subir de 4% para 17%, Claude mais selectivo a 88% de mention rate vs. 100% em ChatGPT/Gemini) **não estava absorvido** — lacuna genuína identificada e corrigida agora: adicionado `references/benchmarks.md` §30 com o estudo, caveat de ser vendor-run e amostra EUA/inglês, e nota de que não há confirmação de que o crescimento 4%→17% generaliza a PT-PT (cross-referenciado com o gap de evidência de §17). `references/benchmarks.md` "Last refresh" actualizado para 19 ago 2026. Truncado para 60 headers (2026-06-18 a 2026-08-19) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o spam update de agosto não introduz política nova (confirmado pela própria Google) e a expansão de ChatGPT Ads é um evento de monetização/mercado, não uma mudança de mecânica de retrieval, citação ou pesos de scorecard.

## 2026-08-18

Sem novidades significativas hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2 (ahrefs.com, searchengineland.com, searchenginejournal.com, docs.perplexity.ai); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Sem anúncio oficial Tier 1 genuinamente novo e não-duplicado na janela 16-18 ago. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever, não só por memória): "Perplexity lança a Agent API" a 13 ago, tal como reportado por fontes secundárias esta semana — a reestruturação Sonar→Agent API já está registada desde 2026-07-28, e a adição de modelos (Grok 4.6, DeepSeek V4 Flash, NVIDIA Nemotron) à mesma API já em 2026-08-16; não é anúncio novo, é o mesmo produto a reaparecer nas pesquisas como se fosse notícia da semana; Ahrefs "38% das citações AIO vêm do top-10, era 76%" (estudo de 2 mar 2026, reconfirmado como duplicado em pelo menos quatro sessões anteriores — 06-04, 07-24, 08-16 — reapareceu hoje datado incorrectamente como "julho 2026" por fontes secundárias); Ahrefs "The 50 Most-Cited Websites in Google AI Overviews" (relatório mensal auto-actualizado pelo Agent A da Ahrefs, sem metodologia de amostra nova nem data de publicação fixa face às versões já cobertas); fim do suporte a FAQ rich results na Search Console API (já registado em 2026-08-04, não repetido); SE Ranking llms.txt 300k domínios (já em 08-07, reconfirmado duplicado repetidamente). Candidatos descartados por fora de âmbito: OpenAI GPT-5.6 Sol "Ultrafast mode" e o encerramento do o3 a 26 ago (mudança de infraestrutura/quota de API sem mecânica de retrieval ou citação, já reconciliado em `references/models.md`); Anthropic watermarking global (já em 08-11); lançamentos de modelo sem uso confirmado em produtos de AI search rastreados por esta skill (Qwen3.8-27B, 14 ago; Seed 2.1 Turbo da ByteDance, 10 ago; Muse Spark 1.2 da Meta, 6 ago). Sem novo core update confirmado da Google (Search Status Dashboard sem incidente registado; a alegada "volatilidade de agosto" continua sem confirmação oficial, mesma posição desde 08-07). Watch específico Bing Webmaster Tools AI Performance API: sem novidade — API ainda não existe, Fabrice Canel mantém "durante 2026" sem changelog novo, dashboard continua manual-only. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos encontrados nas pesquisas de hoje têm data de submissão muito fora da janela ou já estão cobertos em sessões anteriores). Terça-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-16: Google Information Agents rollout no AI Mode, confirmação da Google de que llms.txt não é usado pelo Search, lançamento AEO enterprise da Optimizely/Conductor, estudo GoodFirms 43% prioridade declarada vs. 14% tracking efectivo, RAG survey arXiv:2506.00054). A confirmação de llms.txt já está bem absorvida em `references/frameworks.md` §1, entretanto superada por uma reconfirmação mais recente do Mueller (2 jul 2026) já presente no ficheiro. O RAG survey arXiv:2506.00054 está superado por surveys mais específicos e mais citados nesta skill (arXiv:2607.14035), mesma conclusão de várias sessões anteriores. Três itens revistos e não absorvidos: o rollout dos Information Agents no AI Mode é descrição de produto sem mecânica de citação nova — o playbook `google_ai_mode` em `references/engine_playbooks.md` já reflecte dados mais específicos e mais recentes (citação ao nível da passagem, ads em 29% das queries comerciais); o lançamento AEO da Optimizely/Conductor é notícia de posicionamento de fornecedor sem dados de utilização — não cumpre a barra de `references/tools.md` (que só lista ferramentas com metodologia e cobertura verificáveis); o estudo GoodFirms (43% vs. 14%) não indica sample size nem metodologia no texto original do news-feed, mesma barra usada para rejeitar outras estatísticas de fonte não-Tier sem metodologia verificável nesta skill — não absorvido em `references/benchmarks.md`. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-17 a 2026-08-18) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum item de hoje altera mecânica de retrieval/citação nem pesos de scorecard.

## 2026-08-17

Sem novidades significativas hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2 (ahrefs.com, searchengineland.com, docs.perplexity.ai, rankability.com); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Sem anúncio oficial Tier 1 genuinamente novo e não-duplicado na janela 15-17 ago. Candidatos investigados e **descartados por já cobertos** (confirmado por grep em `news-feed.md`/`references/` antes de escrever, não só por memória): Gemini 3.7 Flash rolling out no AI Mode (lançamento 13 ago, rollout 14 ago — já em `news-feed.md` de 2026-08-16, absorvido como watch item na secção de implicações dessa entrada); filtro branded/non-branded de citações IA no Microsoft Clarity (publicado 3 ago no Clarity Blog — já em `news-feed.md` de 2026-08-05); estatísticas de adopção de llms.txt via Rankability (8,7% do Tranco top-1000, jun 2026, 15,8% entre alcançáveis) — mesma categoria de dado já investigada e rejeitada em sessão anterior (2026-08-06) por padrão de três valores incompatíveis entre fontes não-Tier (8,7% / 10,13% / 51,8%), sem metodologia verificável a distinguir esta versão das anteriores. Candidato descartado por fora de âmbito: OpenAI "Ultrafast mode" (13 ago, novo tier de API com respostas até 14x mais rápidas para GPT-5.6 Sol) é uma mudança de infraestrutura/pricing de developer API sem mecânica de retrieval, citação ou comportamento de pesquisa — não se enquadra no âmbito GEO/AEO/SEO desta skill, mesmo critério usado para excluir DeepMind WeatherNext e reorganizações de liderança em sessões anteriores. Sem novo core update confirmado da Google (Search Status Dashboard sem incidente registado; último confirmado continua a ser o June 2026 spam update). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias — candidatos encontrados (2604.25707, 2602.12187, 2603.29979, 2607.14035) já cobertos em sessões anteriores. Segunda-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-15: Claude Fable 5 temporariamente sem custo em Pro/Max/Team, Perplexity Research upgrade, estudo "5-layer framework" da Search Engine Land sobre 150.000 páginas, toggle de opt-out de AI Features na GSC). Dois de quatro itens já estavam bem absorvidos: o toggle de opt-out da GSC está em `references/metrics.md` (linha 190, com a implicação de auditoria); Claude Fable 5 está em `references/models.md`, superado por entradas mais recentes (Opus 5, 24 jul). Dois itens revistos e não absorvidos: o estudo "5-layer framework" (150k páginas, dados/research proprietário como maior preditor de citação) reforça um ponto já extensamente coberto por Aggarwal et al. (KDD 2024, statistics addition +40,6% PAWC) em `SKILL.md` e `references/benchmarks.md` — corrobora, não introduz achado novo; o Perplexity Research upgrade (13 jun, fusão de capacidades do Labs) é uma evolução de produto normal sem mudança de mecânica de citação/retrieval documentada em `engine_playbooks.md`, mesmo critério usado para não absorver evoluções de produto pontuais noutras sessões. Nenhuma lacuna genuína identificada. Truncado para 60 headers (2026-06-16 a 2026-08-17) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum item de hoje altera mecânica de retrieval/citação nem pesos de scorecard.

`node scripts/validate-skill-tables.mjs` corrido antes do commit. Commit feito directamente em `main` por instrução explícita da rotina (sem PR).

## 2026-08-16

### 🔵 Anúncios oficiais

- **Gemini 3.7 Flash chega ao AI Mode do Google Search** — Google, via [Search Engine Land](https://searchengineland.com/gemini-3-7-flash-rolling-out-in-google-search-485058) e [Search Engine Journal](https://www.searchenginejournal.com/google-brings-gemini-3-7-flash-to-ai-mode-in-search/585923/), 14 ago 2026 (lançamento do modelo em 13 ago, [Bloomberg](https://www.bloomberg.com/news/articles/2026-08-13/google-debuts-new-gemini-flash-while-top-ai-model-still-delayed)). Construído sobre o Gemini 3.6 Flash, o 3.7 Flash passa a ser selecionável (não é ainda o default) no AI Mode via seletor de modelo, apenas para subscritores pagos Google AI Pro/Ultra e apenas em inglês. O lançamento geral do modelo (13 ago) é vocacionado sobretudo para coding/agentes, com preço introdutório a metade do 3.6 Flash até 31 dez 2026.

### 📊 Estudos & dados

- **ChatGPT mostra ads em 28,69% dos prompts comerciais de saúde** — [Search Engine Journal](https://www.searchenginejournal.com/openai-allows-some-health-finance-ads-in-chatgpt/585516/), 12 ago 2026. Medição própria da SEJ sobre a nova categoria de ads de saúde do ChatGPT (ver abaixo); a taxa é comparada com o valor já conhecido de 2,64% do Google AI Mode na mesma vertical (SE Ranking, jul 2026, já registado nesta skill) — não é um dado novo sobre o Google, mas confirma que a densidade publicitária do ChatGPT em queries de saúde já supera a do AI Mode.

### ⚙️ Mudanças nas plataformas

- **OpenAI — ChatGPT Ads passa a aprovar anunciantes de saúde e serviços financeiros caso-a-caso** — [openai.com](https://openai.com/index/our-approach-to-advertising-and-expanding-access/), atualização de política a 11 ago 2026 (corroborado por [Search Engine Journal](https://www.searchenginejournal.com/openai-allows-some-health-finance-ads-in-chatgpt/585516/)). Categorias antes bloqueadas por defeito (saúde, serviços financeiros) passam a ser avaliadas caso-a-caso, com verificação reforçada de credenciais; serviços legais continuam proibidos. Piloto de ads expandiu-se a 11 ago para Reino Unido, México, Brasil, Japão e Coreia do Sul (antes só EUA).
- **Perplexity — Agent API adiciona Grok 4.6, DeepSeek V4 Flash e modelos NVIDIA Nemotron** — [docs.perplexity.ai/changelog](https://docs.perplexity.ai/docs/resources/changelog), ago 2026. Mudança no produto de developer/agentes da Perplexity (Agent API), distinto do Search/Pro de consumidor — não altera que modelo responde às queries de pesquisa dos utilizadores.

### 💡 Implicações para destaque.ai

- Gemini 3.7 Flash no AI Mode é, por agora, só opt-in para subscritores Pro/Ultra em inglês — sem impacto imediato para clientes B2B SaaS PT (mercado não-inglês, maioria de utilizadores no tier gratuito). Watch item: se o rollout se expandir para outros idiomas/tiers, testar se muda o comportamento de citação face ao Gemini 3.5 Flash antes de comunicar a clientes.
- A expansão do ChatGPT Ads a saúde/finanças (com densidade publicitária de quase 1 em cada 4 respostas na categoria) é relevante para clientes destaque.ai em fintech/insurtech: a superfície de resposta onde a marca é citada passa a competir por atenção com anúncios pagos dentro da própria resposta — vale nomear no pitch a clientes destes verticais, sem ainda justificar mudança de metodologia.
- Sem novidade no watch específico da API do Bing Webmaster Tools AI Performance — Microsoft mantém "durante 2026" sem changelog novo; dashboard continua manual-only.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para arxiv.org e para todas as 7 fontes Tier 1 tentadas (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e Tier 2 (searchengineland.com, rankability.com); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Vários candidatos investigados e **descartados por já cobertos** nesta skill (confirmado por grep em `news-feed.md`/`references/` antes de escrever, não só por memória): Ahrefs "38% das citações AIO vêm do top-10, era 76%" (já em `news-feed.md` de 2026-06-04, 07-24 e 2026-03, absorvido em `engine_playbooks.md` e `search_modes.md` — reapareceu nas pesquisas de hoje como se fosse notícia de agosto, mas o estudo é de 2 mar 2026); SE Ranking "llms.txt sem efeito mensurável em 300k domínios" (já em 07-08, repetidamente reconfirmado como duplicado); "What Gets Cited: Competitive GEO in AI Answer Engines" (Vishwakarma et al., arXiv:2605.25517) — já coberto desde 2026-06-04, não é paper novo apesar de ligado ao SIGIR '26 (20-24 jul); rácio crawl-to-refer da Anthropic — já coberto em 08-13 (SEOmator, 1.917:1 jul 2026), fontes desta sessão (nobori.ai, SEOmator, alphamatch.ai) davam três valores incompatíveis (4.580:1, 2.237:1, 1.917:1) para o mesmo período — mesmo padrão de baixa fiabilidade já sinalizado em sessões anteriores, não incluído de novo. GPT-5.6 (ajustes de 6 ago, effort slider e default Luna para Free/Go) já reconciliado como mudança de quota em `references/models.md` desde o refresh de 10 ago — não repetido. Sem novo core update confirmado da Google (Search Status Dashboard sem incidente; volatilidade reportada 1-3 ago por fontes de baixa fiabilidade sem confirmação oficial). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela 14-16 ago. Sem paper académico genuinamente novo em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos encontrados já cobertos ou sem data de submissão confirmável em agosto). Domingo → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-14). Duas de quatro itens já estavam bem absorvidos: Search Console Generative AI Performance Reports (em `references/metrics.md`, entretanto já actualizado com dados mais recentes de agosto) e Google AI Mode 1B utilizadores/Gemini 3.5 Flash default (em `references/models.md`, confirmado ainda válido no refresh de hoje). Uma lacuna genuína identificada e absorvida agora: "Google: spam policies alargadas a AI Overviews/AI Mode" (aviso explícito contra manipulação/compra de citações) não estava em `references/frameworks.md` — adicionada nova subsecção "Google spam policies apply to AI Overviews / AI Mode (Jun 2026)" em §9, com a implicação de pitch (tácticas de manipulação têm o mesmo risco de penalização em AI search que em SEO clássico). Não absorvido por não-durável/genérico: survey arXiv:2506.00054 (RAG architectures) — coberto por surveys GEO mais específicos e recentes já em `benchmarks.md` (2607.14035); GPT-5.2 sunset (jun 2026) — modelo há muito descontinuado, sem relevância operacional actual, mesma decisão tomada para eventos financeiros pontuais noutras sessões. Truncado para 60 headers (2026-06-15 a 2026-08-16) depois da absorção.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum item de hoje altera mecânica de retrieval/citação nem pesos de scorecard.

## 2026-08-15

### 🔵 Anúncios oficiais
- **AI Overviews ganham "guardar" e "simplificar linguagem"** — [Google Search blog via Android Central](https://www.androidcentral.com/apps-software/google-ai-overview-save-feature-expansion) / [Yahoo Tech](https://tech.yahoo.com/ai/articles/googles-ai-overviews-pick-save-175249178.html). Google começou a testar (15 ago, EUA, queries em inglês, opt-in via Labs) uma função para guardar um AI Overview e revisitá-lo na página "Interests", e um botão para "simplificar a linguagem" de uma resposta e reduzir jargão técnico.

### 📊 Estudos & dados
- **Scraping de IA atinge sites europeus 4x mais do que americanos** — [Digiday](https://digiday.com/media/european-publishers-are-getting-hit-harder-by-ai-bot-scraping-report-finds/) / [ResultSense](https://www.resultsense.com/news/2026-08-14-tollbit-european-publisher-scraping/), dados TollBit (H1 2026). Sites europeus recebem 1 visita humana referida por app de IA por cada 179 scrapes de bots (3x pior que nos EUA), e o robots.txt é ignorado quase 3x mais nesses sites.
- **300 jornais franceses apresentam queixa contra a Google por causa das AI Overviews** — [Search Engine Land](https://searchengineland.com/french-newspapers-complaint-google-ai-overviews-484631) / [Euronews](https://www.euronews.com/next/2026/08/11/google-ai-summaries-french-dailies-file-complaint-with-competition-authority). A APIG queixou-se à autoridade da concorrência francesa (11 ago) porque a Google ativou AI Overviews/AI Mode em França a 22 de julho sem renegociar o acordo de "neighbouring rights" de 2022; o regulador Arcom estima perda de tráfego de 33-38% atribuível aos resumos gerados por IA.

### ⚙️ Mudanças nas plataformas
- **Perplexity — bloqueio a "markdown ads"** — [Digiday](https://digiday.com/media/perplexity-blocks-times-ads-served-to-ai-agents-calling-them-deceptive/) / [Nieman Lab](https://www.niemanlab.org/reading/perplexity-blocks-times-ads-served-to-ai-agents-calling-them-deceptive/). A Perplexity bloqueou anúncios que a Time inseria apenas na versão markdown das suas páginas (lida por crawlers/agentes de IA, não por humanos), classificando a prática como "deceptive" e avisando que publishers que a repitam arriscam penalização no "trust score" do seu índice.

### 💡 Implicações para destaque.ai
- O caso APIG/Arcom (perda de tráfego confirmada por regulador, 33-38%) é o dado mais forte até agora para justificar GEO como linha própria — mesmo sem equivalente em Portugal, é material de awareness/pitch a atualizar.
- O bloqueio da Perplexity a "markdown ads" confirma que ficheiros dirigidos a crawlers de IA (llms.txt, feeds markdown) são escrutinados; reforça a recomendação de manter esse conteúdo factual e não promocional — sem necessitar de novo serviço.
- O relatório TollBit sobre scraping desproporcional na Europa justifica incluir auditoria de robots.txt/crawlers de IA no onboarding técnico de clientes SaaS B2B em Portugal — awareness, sem mudança de pitch imediata.

## 2026-08-14

Sem novidades significativas hoje.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todas as 7 fontes Tier 1 e para searchengineland.com/ahrefs.com (Tier 2); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Sem anúncio oficial Tier 1 genuinamente novo e não-duplicado na janela 12-14 ago em developers.google.com/search/blog, blog.google, openai.com/news, anthropic.com/news, deepmind.google/discover/blog, blogs.bing.com/search ou perplexity.ai/hub. Candidatos investigados e descartados por já cobertos em sessões anteriores: llms.txt/300k domínios SE Ranking (já em 2026-08-07); estudos Ahrefs "75k marcas/menções YouTube" e "17M citações/frescura de conteúdo" (publicados mai/jun 2026, já identificados e excluídos por fora de janela em sessões de 08-06 e anteriores, não repetidos); IAB "4 P's" (já em 2026-08-08); relatório "AI halftime report H1 2026" da Search Engine Land / Kevin Indig (publicado ~27 jul, fora da janela de recuperação de gap razoável). Sem novo core update confirmado da Google (Search Status Dashboard sem incidente registado; último confirmado continua a ser o June spam update). Watch específico Bing Webmaster Tools AI Performance API: sem novidade — via Microsoft Q&A, API ainda não existe, Fabrice Canel mantém "durante 2026" sem changelog novo; dashboard continua manual-only. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico novo verificado em arXiv cs.IR/cs.CL na janela de 30 dias (candidatos encontrados sem data de submissão confirmável em agosto 2026, ou já superados por surveys anteriores cobertos nesta skill). Sexta-feira → weekly drafts gerados em `drafts/2026-08-14-weekly.md`.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-13: S-1 confidenciais da Anthropic e OpenAI à SEC, volatilidade de ranking pós-May-Core-Update, toggle de opt-out de AI features na GSC efectivo a 17 jun). Os dois S-1 são eventos financeiros pontuais sem efeito em metodologia — mesmo critério usado para não absorver eventos corporativos noutras sessões (submissão S-1 da Anthropic revista de novo em 2026-08-11/08-12, mesma conclusão). A volatilidade de ranking pós-core-update é um facto operacional já superado (o June spam update e os relatos de volatilidade de agosto, ambos mais recentes, já servem de referência em critérios de exclusão de sessões posteriores). Uma lacuna genuína identificada e absorvida agora: o toggle de opt-out de AI features na Search Console (efectivo desde 17 jun 2026) não estava documentado em `references/metrics.md` — adicionado à secção "Google Search Console" com a implicação de auditoria (confirmar que está desligado antes de recomendar trabalho de GEO a clientes com queries transaccionais fortes em AI Mode).

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum item de hoje altera mecânica de retrieval/citação nem introduz sinal novo mensurável.

## 2026-08-13

### 📊 Estudos & dados

- **Mesmo conteúdo, citação muito diferente por motor de IA** — OtterlyAI, dados até 27 jul 2026 ([geo-experiment-2000-ai-blogs-google-penalization](https://otterly.ai/blog/geo-experiment-2000-ai-blogs-google-penalization/), publicado 5 ago 2026). Em 482.394 citações rastreadas em 7 motores de IA (1 abr–27 jul 2026), o mesmo conteúdo teve 8% de share de citações numa plataforma e 0% noutras quatro; um site removido pela Google ao fim de 8 dias tornou-se o preferido do Bing, com 91.104 impressões em julho (pico diário de 9.618).
- **Rácio crawl-to-refer da Anthropic melhora mas mantém-se extremo** — SEOmator, dados até 1 ago 2026 ([crawl-to-refer-ratio-ai-crawlers-llm-bots](https://seomator.com/blog/crawl-to-refer-ratio-ai-crawlers-llm-bots)). O rácio caiu de 3.386:1 em junho para 1.917:1 em julho de 2026, à medida que o Claude começa a devolver mais tráfego de referência aos sites que rastreia — mantém-se, ainda assim, muito acima do rácio da Google.

### ⚙️ Mudanças nas plataformas

- **OpenAI — testes de cabeçalhos publicitários por cima de respostas do ChatGPT** — reportado pela Search Engine Roundtable no recap de 12 de agosto ([recap-08-12-2026-41861](https://www.seroundtable.com/recap-08-12-2026-41861.html)). A OpenAI está a testar cabeçalhos descritivos colocados acima de anúncios inseridos em respostas do ChatGPT; ainda em teste, sem confirmação de rollout geral nem data.

### 💡 Implicações para destaque.ai

- A fragmentação de citações por plataforma (estudo OtterlyAI) confirma que "otimizar para IA" não é uma métrica única — reforça o valor de vender/mostrar tracking multi-motor (ChatGPT, Perplexity, Google AIO, Bing/Copilot) em vez de um score GEO agregado. Awareness accionável, sem mudança de metodologia.
- A melhoria (ainda que parcial) no rácio crawl-to-refer da Anthropic é sinal de que o tráfego de referência via IA está a começar a tornar-se mensurável — vale garantir que clientes B2B SaaS segmentam tráfego de bots/agentes de IA (ChatGPT, Claude, Perplexity) separadamente do search orgânico clássico nos seus analytics.
- Publicidade dentro das respostas do ChatGPT (ainda em teste) é um watch item: se avançar para rollout geral, conteúdo citável passa a competir por atenção com anúncios dentro da própria superfície de resposta — sem ação imediata, mas relevante para o pitch de "visibilidade" a clientes que também investem em search ads.

**Watch específico — Bing Webmaster Tools AI Performance API**: sem novidade. Confirmado via Microsoft Q&A e blogs.bing.com/webmaster que a API ainda não existe — dashboard continua manual-only, Fabrice Canel mantém "durante 2026" sem data nem changelog novo. Mesma posição de sessões anteriores; `BING_WEBMASTER_API_KEY` continua à espera na Vercel, import manual continua a ser o ritual do Tracker.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todas as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai) e para Tier 2 (ahrefs.com, searchengineland.com, seroundtable.com); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Sem anúncio oficial Tier 1 genuinamente novo e não-duplicado na janela 11-13 ago (GPT-5.6 Sol — ajuste de "effort slider" e redução de erros factuais reportada pela própria OpenAI, 6 ago — já reconciliado como mudança de quota/produto, sem novo modelo por defeito, no refresh de `references/models.md` de 10 ago; não repetido). Candidato descartado por já coberto: fim do suporte a FAQ rich results na Search Console API (já registado em 2026-08-04, não repetido). Candidato descartado por falta de dados/metodologia verificável: "Google a mostrar AI Overviews aleatoriamente em resultados locais" (fonte não-Tier, sem data nem amostra confirmável). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico novo verificado em arXiv cs.IR/cs.CL na janela de 30 dias (nenhum candidato com prefixo 2608 encontrado; candidatos mais recentes por ID já cobertos em sessões anteriores). Sem novo core update confirmado da Google (Search Status Dashboard).

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair (2026-06-12). A maioria do conteúdo durável já estava absorvida em sessões anteriores: Search Console Generative AI Performance Reports em `references/metrics.md` (absorvido 08-10); AI Mode 1B utilizadores/Information Agents/Gemini 3.5 Flash (I/O 2026) superados por versões mais específicas em `references/engine_playbooks.md`; guidance oficial GEO/AEO do Google Search Central já em `references/frameworks.md` §6 (absorvido 08-11); Perplexity Search as Code já referenciado em `references/benchmarks.md` (associado ao benchmark WANDR, §20). Quatro itens revistos e não absorvidos por serem não-duráveis/superados: "SEO-GEO gap" e "AI Mode 69% tráfego transaccional" (estudos sem sample size/metodologia reportados no news-feed original, abaixo do critério actual de inclusão); paper "SoK: Agentic RAG" (arXiv:2603.07379) e "Structured Linked Data as Memory Layer" (arXiv:2603.10700), ambos surveys/conceptuais de março 2026 já superados por surveys mais recentes e mais citados nesta skill (arXiv:2506.00054, arXiv:2607.14035); disponibilidade global do Claude web search, hoje facto operacional básico já reflectido em `references/models.md` (secção Anthropic). Nenhuma lacuna genuína identificada — nada novo a absorver por causa deste truncate.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum dos itens de hoje altera mecânica de retrieval/citação, pesos de scorecard nem introduz sinal novo mensurável.

Quinta-feira → sem weekly drafts.

## 2026-08-12

### 🔵 Anúncios oficiais

- **Anthropic compromete-se a aplicar watermarking a todo o texto gerado por modelos Claude, globalmente** — Anthropic, via [TechCrunch](https://techcrunch.com/2026/08/11/anthropic-says-it-will-watermark-text-generated-by-its-ai-models/) e [Search Engine Journal](https://www.searchenginejournal.com/anthropic-claude-watermarks-eu-ai-act-code/585355/), 11 ago 2026 (corroborado por Fortune, Forbes, The Register, Euronews). A Anthropic assinou o Código de Prática do Artigo 50(2) do EU AI Act sobre transparência de conteúdo gerado por IA (em vigor desde 2 ago 2026) e passa a embutir watermarks invisíveis e legíveis por máquina em texto gerado por novos modelos Claude — web, API, ferramentas de coding e parceiros cloud (AWS, Google Cloud, Microsoft Foundry) — aplicado globalmente, não só na UE. Ficheiros gerados passam a incluir metadados de proveniência assinados no padrão C2PA; o watermark de texto sobrevive a copy-paste e, em parte, a edição ligeira.

### 💡 Implicações para destaque.ai

- Primeiro grande fornecedor de LLM a comprometer-se com watermarking global (não só UE) de texto gerado — cria um precedente de proveniência de conteúdo que a OpenAI e a Google poderão ser pressionadas a seguir ao abrigo do mesmo Código do EU AI Act. Ainda sem mecânica de citação/retrieval associada; watch item para o caso de watermarking/proveniência (C2PA) começar a ser usado como sinal de confiança em pipelines de citação de motores de IA — nesse caso passaria a ser relevante para a dimensão E-E-A-T da metodologia SINAL.
- Relevante como awareness de compliance para clientes B2B SaaS PT que usam Claude (ou ferramentas construídas sobre a API) para produção de conteúdo assistido por IA — o texto final pode carregar watermark e metadados de proveniência mesmo após edição. Não requer mudança de pitch nem de metodologia; vale nomear se um cliente perguntar sobre disclosure de conteúdo gerado por IA no contexto do EU AI Act.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados (seroundtable.com, searchenginejournal.com, e as 7 fontes Tier 1); verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes. Fontes Tier 1 verificadas sem itens novos genuinamente não-duplicados na janela 10-12 ago: developers.google.com/search/blog (últimos posts de jun/jul 2026), blog.google Search/AI (última cobertura substantiva ainda do I/O de maio e do roundup de jun 2026), openai.com/blog (itens de 10 ago encontrados — Daybreak cybersecurity, ChatGPT Business premium seats — fora de âmbito, sem mecânica de citação/pesquisa), deepmind.google/discover/blog (WeatherNext e reorganização de liderança, ambos fora de âmbito), blogs.bing.com/search (sem posts de agosto 2026 encontrados), perplexity.ai/blog (itens identificáveis são features de produto sem mecânica GEO/AEO, datas não confirmáveis dentro da janela estrita). Candidatos investigados e descartados: alegado "Google August 2026 core update" — volatilidade de ranking 1-3 ago reportada por SERoundtable, mas sem confirmação no Search Status Dashboard da Google (último até 6 ago) e só sustentada por blogs de agência de baixa fiabilidade com estatísticas contraditórias entre si — critério anti-rumor aplicado; estatísticas de adopção de llms.txt (8,7% / 10,13% / 51,8% — três valores incompatíveis em fontes não-Tier, padrão de content-farm) — rejeitado por falta de metodologia verificável; rácios de tráfego de crawlers IA (GPTBot/ClaudeBot) — valores contraditórios entre pesquisas, fonte de baixo nível sem data confirmável na janela; "Cats.txt Showed LLMs.txt Evidence Is GEO Astrology" (SEJ, ~7 ago) — fora da janela de 72h e é opinion piece sem dados novos, critério anti-opinion aplicado; pop-up de rollout mais amplo do relatório de IA generativa no Search Console (SearchEngineWatch, 11 ago) — fonte não-Tier, observação de UI single-sourced sem corroboração oficial, não incluído como facto confirmado. Sem estudo Tier 2 com dados novos e metodologia verificável na janela (Ahrefs, Semrush, Otterly com datasets relevantes são todos de maio-jun 2026, já cobertos). Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo, r/MachineLearning) sem itens verificáveis específicos da janela. Sem paper académico novo verificado em arXiv cs.IR/cs.CL na janela de 30 dias (candidato mais próximo, arXiv:2607.14035, já coberto extensivamente desde 07-17). Sem novo core update confirmado da Google (último foi o June spam update; próximo esperado Q3 2026).

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-11). Todo o conteúdo dessa entrada já estava absorvido ou superado em sessões anteriores: relatório "Generative AI Performance Reports" do Search Console já reconciliado em `references/metrics.md` (secções 5 e "Measurement tools", absorvido em 08-10); "AI Mode 1B utilizadores"/Information Agents/Gemini 3.5 Flash (I/O 2026) já superados por versões mais específicas em `references/engine_playbooks.md`; reconhecimento de GEO/AEO como SEO pela Google já em `references/frameworks.md` §6 (absorvido em 08-11); crescimento de AI search +42,8% YoY e llms.txt 10,1%/408 pedidos em 500M já em `references/benchmarks.md` e `references/frameworks.md` §1 com dados equivalentes ou mais recentes; May Core Update concluído já é facto operacional usado em critérios de exclusão de sessões anteriores; RAG survey arXiv:2506.00054 já coberto por versões mais recentes do mesmo tema. Nenhuma lacuna genuína identificada — nada novo a absorver por causa deste truncate. O achado de hoje (Anthropic watermarking) **não foi absorvido** em `references/` — é notícia de compliance/proveniência sem mecânica de citação/retrieval directa ainda estabelecida, mesmo critério usado para não absorver eventos corporativos/regulatórios pontuais em sessões anteriores (S-1 da Anthropic, processo CNN vs. Perplexity); fica registado aqui como watch item.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — o achado de hoje não altera mecânica de retrieval/citação, pesos de scorecard nem introduz sinal novo mensurável.

Quarta-feira → sem weekly drafts.

## 2026-08-11

### ⚙️ Mudanças nas plataformas

- **Google — teste de homepage AI-first para utilizadores não autenticados** — [mobilesyrup.com](https://mobilesyrup.com/2026/08/10/google-search-hidden-pushing-ai-features/), 10 ago 2026 (corroborado por Digital Trends, Android Authority, PC Guide, SearchEngineWatch). Para quem não tem sessão iniciada, a Google está a testar uma homepage que substitui o botão clássico "Google Search" por atalhos "Create images", "Ask about files" e "Brainstorm", com o AI Mode integrado na própria caixa de pesquisa; observado em Chrome, Edge e no browser Comet da Perplexity, o que sugere rollout do lado do servidor e não uma variação por browser. A Google não confirmou oficialmente o teste.
- **Google — URLs hreflang não são "indexadas" no sentido tradicional** — [seroundtable.com](https://www.seroundtable.com/google-hreflang-urls-not-indexed-41838.html), 10 ago 2026. Gary Illyes (Google) esclareceu que os URLs alternativos de hreflang não são indexados de forma independente: funcionam como apontadores para a página canónica e só aparecem em resultados quando essa página canónica está a posicionar — relevante para interpretar anomalias no relatório de indexação de sites internacionais.
- **Google Business Profiles — proibidos nomes bilingues repetidos / transliterações de script** — [optimixed.com](https://www.optimixed.com/google-business-profiles-disallows-repeated-bilingual-names-script-transliterations/), 10 ago 2026. A Google acrescentou linguagem explícita às guidelines de nome de perfil a proibir o mesmo nome repetido em dois scripts (ex. "Burger King バーガーキング"), mesmo quando ambas as versões aparecem na fachada física da loja.

### 💡 Implicações para destaque.ai

- O teste de homepage AI-first (Google a esconder o botão "Search" clássico para utilizadores não autenticados) reforça a tese central da destaque.ai — a superfície de descoberta está a migrar para interfaces conversacionais. Awareness accionável para citar em conversas de venda; não requer mudança de pitch nem de metodologia (não muda mecânica de retrieval/citação, por isso não é gatilho de evolução metodológica).
- As alterações de política da Google (hreflang, nomes bilingues em GBP) são relevantes sobretudo para clientes com presença multi-idioma/multi-mercado ou múltiplas localizações físicas; impacto directo baixo para a maioria da carteira B2B SaaS PT — vale referir apenas se surgir um cliente com esse perfil.

**Nota de integridade de dados**: `WebFetch` directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para todos os domínios tentados, incluindo as 7 fontes Tier 1 (developers.google.com, blog.google, openai.com, anthropic.com, deepmind.google, blogs.bing.com, perplexity.ai), Tier 2 (ahrefs.com, searchengineland.com, searchenginejournal.com, otterly.ai, tryprofound.com) e arxiv.org; verificação feita via `WebSearch` com cross-corroboração por múltiplas fontes independentes para cada item incluído. Sem anúncio oficial Tier 1 genuinamente novo e verificável na janela 9-11 ago. Candidato investigado e **descartado por ser rumor não confirmado**: alegação de que a Meta está a construir o seu próprio motor de crawling/pesquisa para alimentar o Meta AI (SERoundtable/Social Media Today, citando um post anónimo de @levelsio no X, com um único data-point de volume de crawl não verificado) — sem declaração oficial da Meta, fonte secundária única, critério anti-rumor aplicado. Watch específico Bing Webmaster AI Performance API: sem novidade — via WebSearch, API ainda não existe (Fabrice Canel continua a dizer "durante 2026", sem changelog novo desde fev 2026), mesma posição registada em sessões anteriores. Sem lançamento de modelo LLM novo relevante para produtos de AI search: a mudança da OpenAI de 6 ago (chats de texto ilimitados + GPT-5.6 Luna por defeito para utilizadores Free/Go) já está absorvida em `references/models.md` desde o refresh de 10 ago — é mudança de quota/produto, não de modelo por defeito (Luna já era o default Free/Go desde 3 ago). Sem paper académico novo verificado em arXiv cs.IR/cs.CL na janela de 30 dias — candidato mais próximo (arXiv:2607.14035, critical survey GEO) já coberto extensivamente desde 07-17 e absorvido em `references/benchmarks.md` §16/§22, não repetido. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Britney Muller, Marie Haynes, Mike King, Rand Fishkin) e Tier 4 (Hacker News, Reddit r/SEO, r/bigseo) sem itens verificáveis específicos da janela via WebSearch. Sem novo core update confirmado da Google (Search Status Dashboard — último foi o June spam update; próximo esperado Q3 2026).

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: news-feed.md tinha 60 headers antes desta entrada (limiar) — revista a entrada mais antiga prestes a sair no truncate (2026-06-10). A maioria do conteúdo durável já estava absorvida em `references/` por sessões anteriores (relatório "Search Generative AI performance" do Search Console já reconciliado em `metrics.md` desde 08-10; "information agents"/Gemini 3.5 Flash de I/O 2026 já superados por versão mais específica em `engine_playbooks.md`; CTR de AI Overviews e "+120% clicks per impression" para marcas citadas já em `benchmarks.md` §2 e §13 com dados mais recentes/Ahrefs e Seer Interactive; Perplexity Personal Computer já coberto com estado mais actual em entradas posteriores de jun/ago). Uma lacuna genuína identificada e absorvida agora: o reconhecimento oficial do GEO como prática legítima de SEO pelo Google Search Central (secção "Generative AI fundamentals", 5 jun 2026) ainda não estava em `references/frameworks.md` — adicionada nova subsecção "Official recognition by Google (Jun 2026)" em §6, útil para fechar a objeção "é moda passageira" em ciclos de venda B2B conservadores. Não absorvidos por não-duráveis: submissão confidencial de S-1 da Anthropic à SEC (evento corporativo pontual, sem efeito em metodologia) e sistema de memória "Dreaming" do ChatGPT (feature de produto sem mecânica de citação envolvida) — mesmo critério usado para descartar notícias financeiras/corporate em sessões anteriores. `references/frameworks.md` "Last refresh" actualizado para 11 ago 2026.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje — nenhum dos itens de hoje altera mecânica de retrieval/citação, pesos de scorecard ou introduz sinal novo mensurável.

Terça-feira → sem weekly drafts.

## 2026-08-10

Sem novidades significativas hoje.

**Nota de integridade de dados**: fetch directo bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`) para developers.google.com, openai.com, anthropic.com, blogs.bing.com, perplexity.ai, searchengineland.com e ahrefs.com; verificação feita só via WebSearch. Sem anúncio Tier 1 genuinamente novo e não-duplicado na janela 8-10 ago (segunda-feira; fim-de-semana com cadência baixa nos blogs oficiais, já reflectido na entrada leve de ontem). Candidatos investigados e descartados: "What happens when AI Overviews contradict paid search ads?" (Search Engine Land/Adthena, 5 ago) — estudo com dados (6 indústrias, >5M anúncios) mas sobre dinâmica de CTR em paid search, fora do âmbito GEO/AEO/citação orgânica desta skill; retirada das APIs SOAP/POX do Bing Webmaster Tools a 31 ago 2026 (SERoundtable) — é descontinuação de protocolo legado (só afecta quem ainda usa SOAP/POX, todos os métodos continuam disponíveis em JSON/REST), não tem relação com o watch específico da API de AI Performance; volatilidade de ranking não confirmada 1-6 ago — já registada e sem novo desenvolvimento. Watch específico Bing Webmaster AI Performance API: sem novidade — confirmado via Microsoft Q&A que a API ainda não existe, dashboard continua manual-only, mesma posição registada em jul/ago anteriores. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Mike King, Rand Fishkin) sem posições substantivas novas verificáveis na janela — resultados dominados por listicles "top experts 2026" excluídos por critério anti-listicle. Tier 4 (Hacker News, Reddit r/SEO) sem itens verificáveis. Sem paper novo verificado em arXiv cs.IR/cs.CL na janela (candidatos mais próximos por título já cobertos em entradas anteriores ou sem data de submissão confirmável). Sem release de modelo LLM relevante para produtos de AI search nem mudança de vendor mechanics documentada hoje. Segunda-feira → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: revista a entrada mais antiga prestes a sair no truncate (2026-06-09). A maioria do conteúdo durável já estava absorvida em `references/` por sessões anteriores (Ahrefs 58% CTR já em `benchmarks.md`/`metrics.md` com dados mais recentes; Claude Web Search API já reflectida em `search_modes.md`). Uma lacuna genuína identificada e absorvida agora: o relatório "Search Generative AI performance" do Search Console (lançado 3 jun 2026) ainda não estava reconciliado com a nota anterior "GSC não permite filtrar por AI Overview/AI Mode" em `references/metrics.md` (secção 5 e secção "Measurement tools") — corrigido com nota datada e link, incluindo o estado actual (só impressões, sem cliques; sem equivalente para Gemini standalone). "Information agents" e Gemini 3.5 Flash por defeito em AI Mode (I/O 2026) revistos mas não absorvidos como entrada nova em `engine_playbooks.md` — o playbook `google_ai_mode` já reflecte comportamento mais recente e específico (citação ao nível da passagem, anúncios em queries comerciais) que supera em utilidade prática a menção genérica a "information agents"; fica pendente de baixa prioridade caso uma sessão futura queira cobrir agentes de informação como capacidade distinta. May 2026 core update (concluído) não absorvido como entrada nova — já é facto operacional usado em critérios de exclusão de sessões anteriores ("último core update confirmado foi maio"), não introduz técnica ou framework novo.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje.

## 2026-08-09

Sem novidades significativas hoje.

**Nota de integridade de dados**: fetch directo a anthropic.com, openai.com, blog.google e developers.google.com bloqueado pelo proxy de rede desta sessão (`EGRESS_BLOCKED`); verificação feita via WebSearch, sem confirmação de nenhum anúncio Tier 1 genuinamente novo e não-duplicado na janela 8-9 ago (domingo, cadência baixa nos blogs oficiais). Candidatos investigados e descartados: ChatGPT "unlimited free text chats" (TechCrunch, 6 ago) — mudança de produto/pricing sem efeito directo em mecânica de citação ou visibilidade GEO, fora do âmbito de tracking desta skill; revisão da documentação de crawlers do ChatGPT (`ChatGPT-User` deixa de declarar compliance com robots.txt) — já datada de 9 dez 2025, não é notícia da janela; "Fabrice Canel confirmou API do Bing Webmaster AI Performance ainda em 2026" — citação recirculada por agregadores sem nova data verificável, contradiz a posição mais recente e já registada (jul 2026, sem API) — sem novo watch item até haver fonte primária datada. Sem paper novo verificado em arXiv cs.IR/cs.CL na janela. Domingo → sem weekly drafts.

**Absorção (passo 1 de manutenção, antes do truncate abaixo)**: revistas as 13 entradas mais antigas prestes a sair no truncate (2026-06-08 a 2026-05-25). A maioria do conteúdo durável já estava absorvido em `references/` por sessões anteriores, com dados mais recentes a substituir os originais (ex.: `models.md` já reflecte lançamentos de modelo posteriores; `benchmarks.md` §2/§13 já cobre o efeito CTR de AI Overviews com números mais actuais que a versão de Jun 2026; `frameworks.md` §1/§2 já cobre adopção de llms.txt e a distinção training/answer crawlers com dados mais recentes; `engine_playbooks.md` já cita o 5W Citation Source Index). Duas lacunas genuínas identificadas e absorvidas agora: **Microsoft Web IQ** (API de grounding sobre o índice Bing, partilhada por Copilot e ChatGPT Search — `frameworks.md` §5, nova subsecção) e **NLWeb** (protocolo aberto de queries em linguagem natural sobre Schema.org, liderado por R.V. Guha — `frameworks.md` §3, nova subsecção). Não absorvidos por já não serem accionáveis/duráveis: processo CNN vs. Perplexity (evento legal pontual, sem alteração de mecânica), submissão confidencial de S-1 da Anthropic (notícia corporativa, sem efeito em metodologia). Rácios de crawl-to-referral da Cloudflare (ClaudeBot 11.122:1, GPTBot 857:1) e share de tráfego desktop GPTBot/ClaudeBot revistos mas não absorvidos como entrada separada — o conceito (crawlers de treino excedem em muito os de resposta) já está coberto em `frameworks.md` §2 sem estes números específicos; marcado como pendente de baixa prioridade caso uma futura sessão queira precisão numérica.

Nenhum trigger de evolução metodológica (`SKILL.md` § Methodology evolution) accionado hoje.

## 2026-08-08

### 🔵 Anúncios oficiais
- **IAB releases "Measuring Visibility in the AI Era"** — [IAB](https://www.iab.com/guidelines/measuring-visibility-in-the-ai-era/), 3-4 ago 2026 ([MediaPost](https://www.mediapost.com/publications/article/416970/iab-unveils-framework-for-ai-visibility.html), [PR Newswire](https://www.prnewswire.com/news-releases/iab-releases-measuring-visibility-in-the-ai-era-to-help-brands-publishers-and-agencies-navigate-ai-powered-discovery-302840611.html)). Primeiro standard de medição cross-vendor do sector para visibilidade em IA: organiza métricas numa hierarquia causal de "4 P's" (Presence, Prominence, Portrayal, Persuasion) e introduce uma classificação em dois níveis para separar dados "decision-grade" (fiáveis para decisões de budget) de dados apenas indicativos de tendências — resposta directa à fragmentação de metodologia entre as 20+ ferramentas de AI-visibility hoje no mercado (Profound, Peec, Otterly, Ahrefs Brand Radar, Semrush AI Toolkit, etc.).

### 📊 Estudos & dados
- **Only 16% of brands formally track AI visibility** — dado divulgado pelo IAB junto com o standard acima ([ppc.land](https://ppc.land/only-16-of-brands-track-ai-visibility-as-iab-sets-measurement-standard/), ago 2026). Apenas 16% das marcas monitorizam formalmente a sua presença em respostas de IA, apesar do número de ferramentas comerciais de medição já ultrapassar 20.

### 💡 Implicações para destaque.ai
- O framework "4 P's" do IAB dá um vocabulário comum e reconhecido pela indústria para reporting de visibilidade em IA — mapear os relatórios da destaque.ai a Presence/Prominence/Portrayal/Persuasion facilita comparação e credibilidade junto de clientes B2B mais sofisticados em Portugal. Absorvido em `references/metrics.md` §12 para referência na metodologia de reporting.
- O dado de que só 16% das marcas medem visibilidade em IA é argumento de vendas directo: ainda existe vantagem de "first mover" em oferecer isto já em Portugal, antes de a categoria se tornar commodity. Awareness accionável — sem mudança de pitch imediata, mas vale citar o número em propostas.
- A classificação "decision-grade vs. indicativo" do IAB é útil para gerir expectativas de clientes sobre o que os dados de qualquer vendor (incluindo os usados pela destaque.ai) efectivamente suportam — não tratar todos os números de visibilidade em IA como equivalentes em rigor.

## 2026-08-07

### 🔵 Anúncios oficiais
- **Ten advances in mathematics and theoretical computer science** — OpenAI ([openai.com/index/ten-advances-in-mathematics](https://openai.com/index/ten-advances-in-mathematics/)), 1 ago 2026. Uma versão interna do "Astra", o próximo modelo principal da OpenAI, resolveu 10 problemas matemáticos em aberto há pelo menos uma década (geometria de alta dimensão, teoria de códigos, criptografia de reticulados). Manuscrito de 249 páginas com certificados formais em Lean 4 publicado no GitHub — primeira vez que a OpenAI acompanha um anúncio de modelo com prova verificável por máquina.
- **5 new ways to explore the web with generative AI in Search** — Google ([blog.google/.../explore-web-generative-ai-search](https://blog.google/products-and-platforms/products/search/explore-web-generative-ai-search/)), 6 mai 2026. AI Overviews/AI Mode passam a incluir "perspectives from discussions" (citações de Reddit, fóruns e blogs directamente na resposta), mais links embutidos inline no texto e sugestões de ângulos adicionais no fim das respostas.

### 📊 Estudos & dados
- **llms.txt shows no clear effect on AI citations, based on 300k domains** — SE Ranking, via [Search Engine Journal](https://www.searchenginejournal.com/llms-txt-shows-no-clear-effect-on-ai-citations-based-on-300k-domains/561542/). De ~300.000 domínios analisados, apenas 10,13% publicam llms.txt; remover essa variável de um modelo XGBoost melhorou a precisão da previsão de citações — sem correlação mensurável com frequência de citação em LLMs.
- **LLMs.txt in 2026: The Full Guide** — [Limy.AI](https://limy.ai/blog/llms.txt-in-2026-the-full-guide). Auditoria de 90 dias sobre 500M+ visitas de bots de IA: apenas 408 pedidos foram directamente a `/llms.txt`. GPTBot, ClaudeBot, PerplexityBot e Google-Extended ignoram sistematicamente o ficheiro e rastreiam o HTML directamente.
- **AI Search Benchmark Report (Q1 2026)** — [Ahrefs](https://ahrefs.com/blog/ai-search-trends/). Amostra: 146M SERPs, 730 mil respostas de IA, 4M URLs citados em AI Overviews. AI Overviews reduzem cliques para o conteúdo mais bem posicionado em 58%; 28,3% das páginas mais citadas pelo ChatGPT não têm nenhuma visibilidade orgânica em keywords.

### ⚙️ Mudanças nas plataformas
- **Ranking volatility não confirmada** — Google Search, 1–6 ago 2026 ([SERoundtable](https://www.seroundtable.com/google-search-ranking-volatility-august-1-41811.html)). Ferramentas de tracking registaram um pico de instabilidade a partir de 1 de agosto, com publishers a reportar quebras de tráfego até 70%. O Search Status Dashboard da Google não regista qualquer incidente de ranking/indexação nesse período — sem confirmação oficial de core update.
- **Gemini — lacuna de medição de marca** — [Search Engine Land](https://searchengineland.com/measure-brand-visibility-gemini-484116), 3 ago 2026. Menções de marca dentro de respostas do Gemini não aparecem no Search Console nem no GA4; não existe ainda um relatório equivalente ao "Search Generative AI performance report" do Search Console para o Gemini standalone.

### 💡 Implicações para destaque.ai
- llms.txt continua sem valor demonstrado como sinal de citação (dois estudos independentes, ~300k domínios + 500M eventos de bot). Não recomendar como prioridade a clientes B2B SaaS PT; manter foco em entity/schema, conteúdo estruturado e presença nas fontes efectivamente citadas. Apenas awareness — sem mudança de pitch.
- O gap de medição no Gemini (sem GSC/GA4 equivalente) reforça a necessidade de ferramentas terceiras (Profound, Peec AI, Otterly) em qualquer proposta de auditoria GEO — vale nomear esta lacuna explicitamente ao apresentar a proposta de valor destes vendors.
- A aposta da OpenAI em prova formal/verificável (Astra) sinaliza que os próximos modelos de topo vão privilegiar respostas mais rigorosas e citáveis — reforça a tese de que conteúdo com dados, metodologia e fontes verificáveis (não listicles) ganha peso relativo nas citações em AI search. Sem mudança de pitch imediata; acompanhar.

## 2026-08-06

### 📊 Estudos & dados
- **Should multilingual websites add English pages for AI visibility?** — Search Engine Land (5 ago 2026, https://searchengineland.com/multilingual-websites-english-pages-ai-visibility-484251). Para a maioria dos sites multilingues analisados, uma versão em inglês bem mantida das páginas-pilar aumentou a presença em respostas de IA — efeito mais visível no ChatGPT, evidente no Copilot, direccionalmente semelhante nas superfícies de IA da Google. Mas uma página EN desactualizada teve pior desempenho do que não ter nenhuma (os LLMs tratam-na como canónica desde o lançamento), e o efeito diminui em modelos mais maduros, cada vez mais treinados noutras línguas.

### 💡 Implicações para destaque.ai
- Achado directamente relevante para clientes B2B SaaS em Portugal com conteúdo apenas em PT-PT: uma página EN das páginas-pilar pode aumentar visibilidade em ChatGPT/Copilot, mas só compensa como compromisso sustentado de manutenção — "publica e esquece" é pior do que não ter página nenhuma. Vale testar em 1-2 clientes antes de recomendar como prática geral. Awareness accionável, sem mudança de metodologia de auditoria.

**Nota de integridade de dados**: verificadas as 7 fontes Tier 1 — fetch directo bloqueado (HTTP 403, como em sessões anteriores); via WebSearch, sem anúncios oficiais genuinamente novos e não-duplicados na janela estrita de 24-48h (4-6 ago) em developers.google.com/search/blog, blog.google, openai.com/news, anthropic.com/news, deepmind.google/discover/blog, blogs.bing.com/search ou perplexity.ai/hub. Candidatos investigados e descartados por já cobertos: filtro branded/non-branded do Microsoft Clarity (3 ago — já registado em 2026-08-05); relatório Ahrefs "75.000 marcas, menções no YouTube são o sinal mais forte de visibilidade em IA" (publicado 26-27 mai, fora de qualquer janela de recuperação de gap razoável); estudo Ahrefs "97% dos ficheiros llms.txt sem qualquer pedido" (publicado 16 jun, idem). Sem novo core update confirmado da Google (Search Status Dashboard — último foi o June spam update, 14-26 jun; próximo esperado Q3 2026; volatilidade não-confirmada notada por webmasters a 1 ago). arXiv cs.IR/cs.CL: sem paper genuinamente novo verificado na janela — candidato mais próximo (arXiv:2607.14035, critical survey GEO) já coberto anteriormente. Quinta-feira → sem weekly drafts. **Migração de conteúdo (correcção de rota crítica)**: ao correr `git log origin/main` antes de qualquer escrita, confirmou-se que a branch de trabalho fornecida partia de um snapshot de `main` anterior à existência da estrutura canónica `skills/geo-seo-aeo-master/` — o mesmo padrão de árvore-raiz-legada sinalizado em praticamente todas as entradas deste log desde início de julho. Ao contrário das ~20 ocorrências anteriores (sempre detectadas e corrigidas antes do commit), as 7 sessões mais recentes (2026-07-29 a 2026-08-05) **não detectaram o problema e commitaram directamente em `daily-agent/news-feed.md` e `daily-agent/execution-log.md` na raiz do repo** — fora do caminho canónico usado pelo resto da skill (`references/`, `SKILL.md`, absorção, validator). Isto significa que `skills/geo-seo-aeo-master/daily-agent/news-feed.md` ficou parado em 2026-07-28 durante 8 dias corridos, enquanto a árvore legada acumulava conteúdo real e verificado mas nunca visível para quem consulta a skill pelo caminho documentado. Nesta sessão, as 7 entradas de 2026-08-05 a 2026-07-29 foram migradas verbatim da árvore legada para este ficheiro (abaixo) e para `execution-log.md`, preservando o conteúdo original sem reescrita. **Nenhuma absorção retroactiva foi tentada** para essas 7 entradas — as sessões que as escreveram não passaram por `references/`, pelo que não há absorções prévias a verificar nem a desfazer, mas fica como trabalho pendente (ver `execution-log.md` de hoje). A árvore duplicada na raiz (`daily-agent/`, e possivelmente outras — não verificadas nesta sessão) não foi removida; mantém-se a recomendação, já repetida dezenas de vezes neste log, de que uma sessão com mandato explícito para mudanças estruturais a elimine. `node scripts/validate-skill-tables.mjs` corrido antes do commit. Commit feito directamente em `main` por instrução explícita da rotina (sem PR).

## 2026-08-05

### ⚙️ Mudanças nas plataformas
- **Microsoft Clarity — filtro branded/non-branded em AI Citations** — o dashboard AI Citations do Clarity passa a segmentar as queries de "grounding" (as pesquisas que os sistemas de IA fazem para fundamentar uma resposta) em branded vs. non-branded, com filtro dedicado e quebra do "Share of Authority" por esta dimensão. É a terceira release do Clarity relacionada com citações IA em 25 dias. https://clarity.microsoft.com/blog/branded-non-branded-queries/

### 💡 Implicações para destaque.ai
- O filtro branded/non-branded do Clarity é gratuito e pode complementar (não substituir) ferramentas pagas como Profound/Peec AI em reporting a clientes SaaS B2B — vale testar, não requer mudança de pitch.
- Sem anúncios oficiais Tier 1 (Google, OpenAI, Anthropic, Perplexity) nem core updates confirmados nas últimas 48h — apenas awareness, sem acção imediata.

## 2026-08-04

### ⚙️ Mudanças nas plataformas
- **Google Search Console — fim do suporte a FAQ rich results na API** — a partir de agosto de 2026, a Search Console API deixa de devolver dados de FAQ rich results, três meses após o desaparecimento do FAQ search appearance nos resultados de pesquisa (7 de maio de 2026) e a remoção do relatório correspondente e do suporte no Rich Results Test (junho de 2026). O FAQPage markup pode continuar no código — não gera erro — mas deixou de produzir qualquer resultado visível no Google. ([Search Engine Land](https://searchengineland.com/google-to-no-longer-support-faq-rich-results-476957))

### 💡 Implicações para destaque.ai
- FAQ schema deixa de ser uma alavanca de AEO para o Google (SERP) — não vale a pena continuar a vender FAQPage markup como táctica de rich results a clientes portugueses; é awareness, não requer novo serviço.
- ChatGPT, Perplexity e outros AI answer engines continuam a poder extrair conteúdo de blocos FAQ mesmo sem o schema formal — o valor do formato pergunta-resposta mantém-se para GEO, só a codificação schema.org perdeu utilidade específica no Google.
- Quem tem dashboards ou relatórios automatizados (BigQuery, Looker Studio) ligados à Search Console API para métricas de FAQ deve confirmar que essas queries não quebram silenciosamente este mês.

## 2026-08-03

### 🔵 Anúncios oficiais
- **Geração de imagens chega ao AI Overviews (Nano Banana)** — [blog.google](https://blog.google/products-and-platforms/products/search/google-images-25th-anniversary/) (14 jul 2026). O AI Overviews passa a gerar imagens originais a partir do prompt de texto do utilizador em vez de reutilizar apenas imagens existentes, usando o modelo Nano Banana; rollout progressivo em inglês, nas regiões que já suportam geração de imagem no AI Mode.

### 📊 Estudos & dados
- **Citação no AI Overviews não é o mesmo que recomendação** — Lily Ray, via [Search Engine Land](https://searchengineland.com/google-ai-overviews-cite-self-serving-listicles-recommend-competitors-480573) (estudo publicado 17 jun 2026). Em 100 queries B2B "best [categoria] software" testadas em três datas (15 abr, 15 mai, 8 jun 2026), listicles "best" auto-promocionais foram citados como fonte 323 vezes, mas em 69% desses casos o AI Overviews citou a marca sem a incluir na recomendação final, favorecendo concorrentes mais conhecidos.

### ⚙️ Mudanças nas plataformas
- **Perplexity — Personal Computer expande para Windows** — [perplexity.ai/hub/blog](https://www.perplexity.ai/hub/blog/the-intelligent-business-introducing-comet-for-enterprise-pro) (final de jul 2026). O agente always-on antes exclusivo de Mac mini começa rollout para Windows, disponível a subscritores Max e Enterprise Max em lista de espera.

### 💡 Implicações para destaque.ai
- Com o AI Overviews a gerar imagens em vez de só reutilizar as existentes, o peso desloca-se para descrições textuais claras à volta de screenshots e diagramas de produto (alt text, legendas estruturadas) — a IA vai "recriar" visualmente o produto a partir do texto, não copiar a imagem original. Vale rever isto nas auditorias técnicas GEO.
- O estudo da Lily Ray é um aviso direto para clientes SaaS B2B em Portugal que investem em conteúdo "melhores ferramentas de X": ser citado não significa ser recomendado, e listicles auto-promocionais podem estar a alimentar a visibilidade da concorrência. Vale auditar isto nas contas GEO ativas antes de recomendar este formato de conteúdo.
- A expansão do Personal Computer da Perplexity para Windows é, por agora, awareness — confirma investimento continuado em agentes always-on ligados a IT empresarial, mas sem impacto direto imediato em GEO/AEO.

## 2026-08-02

### 📊 Estudos & dados
- **AI Recognizes 96% Of Brands But Mentions Almost None** — Victorious Q2 2026 Quarterly Search Report, via Search Engine Journal (https://www.searchenginejournal.com/ai-brand-mention-study-victorious-spa/582765/). 175 marcas testadas em 8 plataformas de IA (ChatGPT, Claude, Gemini, Copilot, Perplexity, Google AI Overviews/AI Mode, Meta AI): 96% descritas com precisão quando perguntadas directamente, mas 89% nunca apareceram em respostas a perguntas de research de categoria.
- **Google's "Generative AI" Search Console Data Is A Trap For Marketers** — Search Engine Journal (https://www.searchenginejournal.com/googles-generative-ai-search-console-data-is-a-trap-for-marketers/584018/). Após ~8 semanas do relatório de IA generativa no GSC (lançado 3 jun 2026): mostra impressões sem cliques correspondentes, trata toda a citação em AI Overviews como "posição 1" (distorcendo a posição média), e pode mascarar quebras reais de tráfego/receita orgânica.

### 💡 Implicações para destaque.ai
- O estudo Victorious separa duas coisas que os clientes confundem: o modelo *saber* o que a marca é (96%) e o modelo *escolher* nomeá-la quando alguém pergunta pela categoria (11%). É o argumento mais limpo para explicar por que "o ChatGPT descreve-nos bem" não é medição de visibilidade.
- O aviso sobre o relatório de IA generativa do GSC aplica-se directamente ao Tracker: a posição média que o Google reporta nesse relatório não é comparável com a posição que medimos nas respostas, e não deve ser apresentada lado a lado sem nota.

## 2026-08-01

### ⚙️ Mudanças nas plataformas
- **Perplexity — Model Council chega ao Computer** — a partir de 29 jul 2026, o Computer da Perplexity integra o Model Council: o utilizador escolhe entre 2-8 modelos (OpenAI, Anthropic, Google, GLM, Kimi) para analisar a mesma questão de forma independente, produzindo um relatório único com citações que mostra onde os modelos concordam e discordam. https://www.perplexity.ai/hub/blog/model-council-comes-to-computer

## 2026-07-31

### 🔵 Anúncios oficiais
- **Anthropic lança Claude Opus 5** — TechCrunch, via anthropic.com/news ([link](https://techcrunch.com/2026/07/24/anthropic-launches-opus-5/)). Lançado a 24 de julho; na mesma semana a Perplexity passou a usar o Opus 5 em Search e Computer, com impacto direto na qualidade de resposta e comportamento de citação em AEO.

### 📊 Estudos & dados
- **"Ghost citations": ~40% das citações de IA não nomeiam a marca** — Search Engine Land, dados Writesonic ([link](https://searchengineland.com/ghost-citation-problem-ai-483794)). Taxa de citação "fantasma" (link para a fonte sem menção da marca no texto da resposta) varia por motor: Perplexity 52%, Google AI Mode 49%, Google AI Overviews 41%.
- **15,7M citações do Google AI Mode: citação é ao nível da passagem, não do URL** — Search Engine Land, dados Pillarbase ([link](https://searchengineland.com/what-15-7-million-ai-mode-citations-reveal-about-getting-quoted-by-google-483393)). Um ano de dados em 148 indústrias: 80,9% das passagens citadas apenas uma vez, passagem mediana citada com 117 palavras, e em 80% dos casos a resposta está na primeira frase do trecho extraído.
- **Modelos de IA favorecem marcas já conhecidas — pesquisadas 3,2x mais** — Search Engine Land, dados geoSurge ([link](https://searchengineland.com/ai-models-favor-familiar-brands-search-study-484054)). 66 prompts de compra testados 60x cada (3.960 respostas, 13.281 pesquisas fan-out): marcas já no top-10 de familiaridade do modelo foram pesquisadas em 55,7% dos casos vs. 17,4% para marcas fora do top-10.

### 💡 Implicações para destaque.ai
- O estudo de 15,7M citações e o de "ghost citations" confirmam que estruturar respostas diretas e autocontidas nas primeiras frases de secções citáveis pesa mais do que otimizar só para menção de marca — reforça a metodologia GEO atual do destaque.ai, sem exigir mudança de pitch.
- O estudo geoSurge (marcas conhecidas pesquisadas 3,2x mais) é argumento importante para gerir expectativas de clientes B2B em Portugal com pouca notoriedade prévia: GEO não substitui construção de autoridade de marca — deve ser comunicado como pré-requisito, não como bónus incluído.
- A adoção do Claude Opus 5 pela Perplexity (Search e Computer) é awareness a monitorizar: mudanças de modelo subjacente podem alterar padrões de citação nas próximas semanas — vale confirmar se os relatórios de AI visibility de clientes mostram variação após esta troca.

*Nota de fontes: fetch direto às páginas Tier 1 (Google Search Central, blog.google, openai.com/news, anthropic.com/news, deepmind.google, blogs.bing.com, perplexity.ai/hub) foi bloqueado (HTTP 403); os itens acima foram confirmados via citações secundárias verificáveis com URL e data. Candidatos excluídos por falta de confirmação direta de data/fonte primária: Gemini 3.5 Flash-Lite no Search, "Query Fanouts" da Peec AI, atualizações Enterprise da Perplexity. Search Console "platform properties" e o survey arXiv:2607.14035 já estavam cobertos na entrada de 2026-07-30 — não repetidos aqui. Nada de relevante e verificável encontrado em Hacker News/Reddit ou nos perfis X da Tier 3 dentro da janela.*

## 2026-07-30

### ⚙️ Mudanças nas plataformas
- **Google Search Console — platform properties disponíveis globalmente** — confirmado a 29 jul 2026 no Google Search Central Blog ([link](https://developers.google.com/search/blog/2026/07/platform-properties-social-video-guide)). A funcionalidade, em rollout gradual desde início de julho, passa a estar disponível para todos: permite verificar contas Instagram, TikTok, X e YouTube e ver dados de impressões e cliques vindos do Google Search e Discover para essas contas, mesmo sem site próprio; acompanhada de novo guia oficial de análise de desempenho social/vídeo.
- **Perplexity — Sonar Chat Completions passa a Agent API** — [docs.perplexity.ai/changelog](https://docs.perplexity.ai/changelog/changelog) (actualização de 28 jul 2026). A API é reestruturada para dar acesso directo a modelos de terceiros (GPT-5.4, Claude Sonnet 4.6, Gemini 3.1 Pro Preview, Nvidia Nemotron) a preços de fornecedor sem markup, com custos de ferramentas cobrados à parte (web_search $0,005/chamada, fetch_url $0,0005/chamada).

### 📄 Research académico
- **Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023–2026)** — arXiv:2607.14035 (15 jul 2026, [link](https://arxiv.org/abs/2607.14035)). Revisão de 45 estudos publicados entre nov/2023 e jul/2026 argumenta que GEO não é uma tarefa única de ranking, mas um pipeline estocástico e parcialmente observável com 8 etapas distintas — activação da pesquisa, crawling/indexação, retrieval, reranking/alocação de contexto, citação, proeminência, absorção factual, fidelidade e comportamento do utilizador.

### 💡 Implicações para destaque.ai
- A expansão global das "platform properties" no Search Console é relevante para clientes B2B SaaS PT com presença social/vídeo forte mas site menos otimizado — vale incluir estas contas nas auditorias de visibilidade existentes; awareness, sem mudança de pitch.
- A reestruturação da API da Perplexity (Sonar → Agent API) é sobretudo relevante para ferramentas de tracking de citações AI construídas sobre a Sonar API — vale confirmar se algum fornecedor usado internamente ou por clientes depende desta API antes da migração completa.
- O framework de 8 etapas do arXiv:2607.14035 é útil para estruturar auditorias GEO por etapa do pipeline (em vez de tratar "visibilidade em IA" como métrica única) — pode informar a metodologia dos relatórios de AI visibility da destaque.ai, sem exigir novo serviço.

## 2026-07-29

### 🔵 Anúncios oficiais
- **Google — AI Overviews e AI Mode chegam a França** — confirmado por Elizabeth Reid (VP Search) a 22 jul 2026; ativação em desktop, mobile e app, dois meses antes do prazo comunicado a editores (23 set). França era o último grande mercado da Europa Ocidental sem estas funcionalidades, após acordo de compensação com editores franceses e introdução de opt-out via Search Console. [Telecompaper](https://www.telecompaper.com/news/google-ai-overviews-and-ai-mode-arrive-in-france--1577900)

### ⚙️ Mudanças nas plataformas
- **Google Search — review snippet guidelines** — documentação de structured data para review snippets atualizada a 24 jul 2026 para proibir explicitamente reviews falsas ou incentivadas não divulgadas; incumprimento pode resultar em ação manual. [Search Engine Land](https://searchengineland.com/google-says-dont-include-fake-or-undisclosed-incentivized-reviews-in-review-snippet-structured-data-483456)

### 💡 Implicações para destaque.ai
- O rollout de AI Overviews/AI Mode em França chegou dois meses antes do prazo comunicado — sinal de que a Google está a acelerar a expansão europeia; vale a pena confirmar se existe data equivalente para Portugal antes de assumir o timeline "setembro" como referência para clientes. Awareness, sem mudança de pitch imediata.
- A proibição explícita de reviews incentivadas não divulgadas em review snippet markup é relevante para clientes B2B SaaS que usam prova social (G2, Capterra, Trustpilot) em schema — vale adicionar como item de checklist nas auditorias técnicas existentes (verificar disclosure de reviews pagas antes de marcação estruturada).
- Dia sem novidades Tier 1/2 adicionais verificáveis com dados novos além destes dois itens; sem paper académico novo confirmado na janela.

## 2026-07-28

Sem novidades significativas hoje — nenhum item genuinamente novo e não-duplicado nas fontes Tier 1-5 dentro da janela estrita de 24-48h (26-28 jul).

**Nota de integridade de dados**: verificadas as 7 fontes Tier 1 (developers.google.com/search/blog, blog.google, openai.com/news, anthropic.com/news, deepmind.google/discover/blog, blogs.bing.com/search, perplexity.ai/changelog) — sem anúncios oficiais genuinamente novos e não-duplicados na janela. Candidatos investigados e excluídos: "Claude AI shared chats" indexados pelo Google Search (26 jul, cybersecuritynews.com) — história de privacidade/indexação de partilhas, sem mecânica de citação em resposta de IA envolvida, mesmo critério usado para excluir incidentes de segurança em entradas anteriores; financiamento Nvidia-OpenAI de ~$250B para datacenter (~27 jul) e alegado incidente de segurança OpenAI/Hugging Face (fim-de-semana 25-26 jul) — ambos financeiros/segurança, sem mecânica de pesquisa ou citação de IA; Anthropic Economic Index connector (22 jul) e doação de $20M a Public First Action (20 jul) — fora da janela e não relacionados com GEO/AEO. Tier 2 (Ahrefs, Search Engine Land, Search Engine Journal, Profound, Otterly, Peec): sem estudo genuinamente novo — o ranking Ahrefs "50 Most-Cited Websites in AI Overviews" reapareceu com YouTube a 21,1% (vs. 20,9% já registado), mas é o mesmo dataset de refresh mensal já coberto, não um estudo novo; o relatório Previsible/Search Engine Land (6,77M sessões, 166 sites, ChatGPT 92,4% do tráfego standalone) já está assinalado como duplicado desde 07-24; Semrush topical authority já coberto em 07-23. Tier 3 (Aleyda Solis, Lily Ray, Glenn Gabe, Mike King, Rand Fishkin): recap semanal (Hamsterdam #137) referencia o Similarweb 2026 Generative AI Landscape Report (disconnect de folder-depth entre citação e tráfego; ChatGPT inline brand links de 7 mai) — evento de maio, fora de qualquer janela de gap-recovery justificável, não incluído. Tier 4 (Hacker News, Reddit r/SEO, r/bigseo) sem itens verificáveis específicos da janela, dominado por conteúdo evergreen tipo listicle (excluído por critério anti-listicle). arXiv cs.IR/cs.CL: sem paper genuinamente novo — o candidato mais próximo (2607.14035, critical survey GEO) já está coberto desde 07-17/`benchmarks.md` §22. Sem novo core update confirmado da Google (Search Status Dashboard: último foi maio, próximo esperado Q3 2026). Nada a absorver em `references/`. Sem mudança metodológica sinalizada em `SKILL.md` § Methodology evolution. Terça-feira → sem weekly drafts. Nada a truncar (31 headers no news-feed antes desta entrada, abaixo do limiar de 60). `node scripts/validate-skill-tables.mjs` corrido antes do commit. Sessão iniciada a partir de uma branch de trabalho fornecida que continha apenas a árvore raiz legada e desactualizada (`daily-agent/`, sem caminho canónico) — mesmo padrão recorrente sinalizado em praticamente todas as entradas anteriores; detectado ao correr `git log origin/main` antes de qualquer escrita, corrigido mudando para uma branch local a seguir `origin/main` e usando o caminho canónico `skills/geo-seo-aeo-master/`. Commit feito directamente em `main` por instrução explícita da rotina (sem PR).

