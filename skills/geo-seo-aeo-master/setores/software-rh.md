# Setor: Software de RH e gestão para consultoras

Id: `software-rh`. Formato e regras em `setores/README.md`. A metade medida
(o que os motores citam e consultam neste setor) é calculada pelo Tracker e
não vive aqui.

O comprador é uma consultora ou empresa de outsourcing de IT em Portugal
que gere consultores alocados a clientes: timesheets, férias, aprovação
das horas pelo cliente, faturação dos dias aprovados, contratos e
recrutamento.

## O que se sabe do setor

- Em Portugal, só se pode usar software de faturação certificado pela AT quando se verifica uma de três condições (por exemplo, volume de negócios do ano anterior acima de 50.000 euros, ou contabilidade organizada), ao abrigo do Decreto-Lei n.º 28/2019 ([Diário da República](https://diariodarepublica.pt/dr/detalhe/decreto-lei/28-2019-119622094), lido a 2026-11-01)
- A certificação exige, entre outros, exportação de SAF-T (PT) e assinatura digital dos registos (Portaria n.º 363/2010, alterada pela Portaria n.º 22-A/2012; [Diário da República](https://diariodarepublica.pt/dr/detalhe/portaria/22-a-2012-402697))
- O ATCUD e o código QR devem constar das faturas e documentos fiscalmente relevantes (Portaria n.º 195/2020; [Portal das Finanças](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Portaria_195_2020.pdf))
- A AT mantém no Portal das Finanças a lista de programas e versões certificados, pelo que uma integração com faturação tem de apontar a software certificado ([Portal das Finanças](https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/diplomas_legislativos/Documents/Portaria_363_2010.pdf))
- A Cegid, dona da Primavera desde a compra do Grupo Primavera em 2022, é o grande grupo nacional de software de gestão e RH com que o comprador compara ([Cegid](https://www.cegid.com/ib/pt/imprensa/cegid-aquisicao-grupo-primavera-lider-solucoes-gestao-cloud-peninsula-iberica/), lido a 2026-11-01)
- O registo de tempos de trabalho é obrigação do empregador (Código do Trabalho, artigo 202.º); o prazo de conservação e o enquadramento como contraordenação grave não ficaram confirmados no texto legal nesta corrida, só em fontes de fornecedores ([a confirmar no Diário da República](https://diariodarepublica.pt))
- A reforma laboral foi chumbada no Parlamento a 19 de junho de 2026: o banco de horas individual continua sem existir (só o grupal e o de contratação coletiva) e as férias mínimas continuam em 22 dias úteis, pelo que o software de tempos e férias não tem de mudar regras por essa via ([ECO, 2026-06-23](https://eco.sapo.pt/2026/06/23/banco-de-horas-individual-e-contratos-mais-longos-as-medidas-que-ficam-pelo-caminho-com-chumbo-laboral/), lido a 2026-11-15)
- A diretiva europeia de transparência salarial (Diretiva (UE) 2023/970) tinha de estar transposta até 7 de junho de 2026 e Portugal falhou o prazo; a 12 de novembro de 2026 o projeto do Governo ainda não tinha sido aprovado em Conselho de Ministros, e depois disso tem de passar pelo Parlamento e pelo Presidente ([ECO, 2026-11-12](https://eco.sapo.pt/2026/11/12/maioria-das-empresas-ainda-nao-esta-preparada-para-novas-regras-de-transparencia-salarial/), lido a 2026-11-22)
- O projeto de transposição não obriga a pôr o salário no anúncio de emprego (basta dá-lo antes da assinatura do contrato), proíbe perguntar ao candidato pelo historial salarial e dá às empresas 90 dias para justificar ou corrigir diferenças salariais; o texto ainda pode mudar ([ECO, 2026-08-07](https://eco.sapo.pt/2026/08/07/afinal-empresas-nao-vao-ser-obrigadas-a-revelar-salario-nos-anuncios-de-emprego/); [ECO, 2026-11-12](https://eco.sapo.pt/2026/11/12/maioria-das-empresas-ainda-nao-esta-preparada-para-novas-regras-de-transparencia-salarial/), lido a 2026-11-22)
- O salário mínimo nacional é de 920 euros em 2026 e é fixado por portaria do Governo, depois de ouvidos os parceiros sociais ([ECO, 2026-11-05](https://eco.sapo.pt/2026/11/05/salario-minimo-deve-mesmo-subir-para-970-euros-novo-acordo-nao-esta-em-cima-da-mesa-diz-ministra/), lido a 2026-11-22)

## Tendências

- **2026-11-24** · O Orçamento do Estado para 2027 foi aprovado em votação final global (a favor PSD e CDS-PP, abstenção do PS e do JPP); na especialidade ficou aprovada a atualização dos limites dos escalões de IRS em 3,88%, com as taxas iguais às de 2026, e uma retenção na fonte dos recibos verdes ajustada ao longo do ano com dados do e-fatura (a taxa de 23% fica no Código; regras por portaria), o que mexe nas tabelas de processamento salarial e na faturação de consultores independentes em 2027 ([RTP, votação final](https://www.rtp.pt/noticias/economia/orcamento-do-estado-para-2027-submetido-a-votacao-final-global-no-parlamento_e1781227); [RTP, votações do IRS](https://www.rtp.pt/noticias/economia/oe2027-chumbadas-propostas-da-oposicao-para-baixar-irs-e-aprovadas-as-descidas-do-governo_n1780303))
- **2026-11-12** · Um estudo OpinionWay para a Cegid conclui que 34% das empresas portuguesas oferecem formação em IA, e que 96% dos profissionais com acesso a formação já participaram ou querem participar ([Cegid](https://www.cegid.com/ib/pt/imprensa/empresas-portuguesas-aceleram-acesso-ia-mas-formacao-nao-acompanha/))
- **2026-11-12** · Um estudo da Coverflex (dados do verão de 2026) conclui que 34% das empresas portuguesas não conhecem em detalhe a diretiva de transparência salarial, 56% nunca analisaram a diferença salarial entre homens e mulheres e 32% não têm bandas salariais; na tecnologia o desconhecimento desce para 23% ([ECO](https://eco.sapo.pt/2026/11/12/maioria-das-empresas-ainda-nao-esta-preparada-para-novas-regras-de-transparencia-salarial/))
- **2026-11-05** · A ministra do Trabalho confirmou que o salário mínimo sobe de 920 para 970 euros em 2027, como previsto no acordo de Concertação Social e na proposta de Orçamento do Estado, e que um aumento maior só com novo acordo, que "não está em cima da mesa" ([ECO](https://eco.sapo.pt/2026/11/05/salario-minimo-deve-mesmo-subir-para-970-euros-novo-acordo-nao-esta-em-cima-da-mesa-diz-ministra/))
- **2026-09-29** · A Cegid reuniu mais de 700 parceiros no Partner Summit 2026 e apresentou a próxima geração de plataformas empresariais com IA ([Cegid](https://www.cegid.com/ib/pt/comunicados-de-imprensa/))
- **2026-09-09** · A Cegid e a Silae anunciaram que unem forças para criar um líder europeu em tecnologia empresarial baseada em IA ([Cegid](https://www.cegid.com/ib/pt/comunicados-de-imprensa/))

## Calendário

- Mapa de férias: o empregador tem de o elaborar e afixar até 15 de abril de cada ano e mantê-lo afixado até 31 de outubro (Código do Trabalho, artigo 241.º, n.º 9; [Ordem dos Contabilistas Certificados, guia prático de férias](https://occ.pt/sites/default/files/public/2023-09/Guia_Pratico_feriasb.pdf)); é o pico anual de marcação de férias no software de RH
- Salário mínimo: o valor do ano seguinte decide-se no outono (Concertação Social e Orçamento do Estado) e é fixado por portaria; em 2027 passa a 970 euros, o que obriga a atualizar tabelas salariais e processamento no software de RH na viragem do ano ([ECO, 2026-11-05](https://eco.sapo.pt/2026/11/05/salario-minimo-deve-mesmo-subir-para-970-euros-novo-acordo-nao-esta-em-cima-da-mesa-diz-ministra/))

## Fontes a vigiar

- ACT, Autoridade para as Condições do Trabalho (registo de tempos de trabalho, regras que o software tem de cumprir)
- Portal das Finanças e AT (faturação certificada, SAF-T, integrações com software de faturação como o TOC Online)
- Autenticação.gov (assinatura digital com Cartão de Cidadão e Chave Móvel Digital)
- Imprensa de RH: Human Resources Portugal, RH Magazine, ECO Pessoas
- Diretórios de software com avaliações: Capterra, G2
- Comunicados da Cegid ([cegid.com/ib/pt/comunicados-de-imprensa](https://www.cegid.com/ib/pt/comunicados-de-imprensa/)): estudos com números sobre empresas portuguesas
- RTP, ECO e Jornal de Negócios na semana da votação do Orçamento do Estado (fim de novembro): escalões de IRS, retenção na fonte e medidas que mexem no processamento salarial
- Guias práticos da Ordem dos Contabilistas Certificados (prazos laborais e fiscais)
