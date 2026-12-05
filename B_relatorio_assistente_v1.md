# B_relatorio_assistente_v1

> Pesquisa original do assistente 1 (Gemini, Deep Research), colada na integra.
> Nomes de servidores substituidos pelo cargo entre colchetes (repositorio publico).

Ecossistema Institucional, Operacional e Tecnológico do Atendimento ao Seguro-Desemprego na URA da Caixa Econômica Federal
O atendimento telefônico do Programa do Seguro-Desemprego pela Unidade de Resposta Audível (URA) da Caixa Econômica Federal — operado oficialmente pelo canal Atendimento CAIXA ao Cidadão (0800 726 0207) (CAIXA Notícias, mar./20261; Portal Caixa2) — estrutura-se sobre uma arquitetura institucional bipartida que condiciona toda a experiência do cidadão. Enquanto a formulação normativa, a gestão orçamentária, a habilitação do requerimento e o julgamento de recursos administrativos pertencem ao Ministério do Trabalho e Emprego (MTE), ao Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT) e às bases operadas pela Dataprev, a Caixa Econômica Federal atua formalmente como agente pagador contratado pelo MTE com recursos do Fundo de Amparo ao Trabalhador (FAT) (Lei nº 7.998/19903; Resolução CODEFAT nº 957/2022, art. 64, § 1º5; Portal Dataprev6; ETP MTE/PNCP, 20267). Essa divisão de competências cria uma fronteira rígida no canal telefônico: a URA da Caixa informa sobre pagamentos, parcelas e meios de saque, mas não detém alçada operacional nem acesso de escrita para habilitar benefícios, corrigir divergências trabalhistas ou receber recursos administrativos (Resolução CODEFAT nº 957/20225; ETP MTE/PNCP, 20267; FAQ LGPD Caixa8).
Do ponto de vista contratual e tecnológico, a pesquisa documental em fontes primárias (2022–2026) revela uma assimetria crítica de transparência e governança. Embora o Estudo Técnico Preliminar (ETP) publicado pelo MTE no Portal Nacional de Contratações Públicas (PNCP) em 2026 para a nova contratação quinquenal da Caixa (vigência inicial a partir de 05/04/2026) discipline canais de pagamento, prazos de lotes semanais e tarifas unitárias diferenciadas, o trecho público examinado não contém cláusulas ou níveis de serviço (SLAs) específicos para atendimento telefônico ou URA (ETP MTE/PNCP, 20267). Em consequência, a URA do Seguro-Desemprego opera embarcada na infraestrutura corporativa geral de telesserviços, telecomunicações e processamento mainframe da Caixa — sustentada por uma cadeia de terceirização gerida pela Centralizadora Nacional de Atendimento em Telesserviços e Redes Sociais (CEACR) e sujeita à regulação transversal de atendimento bancário e proteção ao consumidor (Execução Contratual Caixa, fev./20249; Manual MO 43000, 2022–202310; Resolução CMN nº 4.860/2020, atualizada em 202412; Decreto nº 11.034/2022, revogado pelo Decreto nº 13.135/202613).
Este relatório consolida a base empírica e documental necessária para auditoria independente e modelagem de Mapa de Atores e Matriz RACI. Em observância à integridade epistêmica, todas as deduções técnicas estão sinalizadas com [INFERÊNCIA] e os elementos operacionais ausentes em bases públicas — como a árvore numérica atualizada de menus da URA, o fornecedor do motor de voz e os valores unitários das tarifas do contrato MTE–Caixa — estão registrados como [NÃO ENCONTRADO EM FONTE PÚBLICA].
1. Sumário de Verificação das Hipóteses
A tabela abaixo sintetiza a validação empírica das quatro premissas iniciais da pesquisa, confrontando-as com legislação vigente, atos normativos e registros públicos de contratação.

Hipótese Inicial
Veredito
Qualificação / Correção Empírica
Fontes Primárias de Validação
H1: O Seguro-Desemprego é política pública vinculada ao MTE, custeada pelo FAT, sob deliberação do CODEFAT.
Confirmada
Política prevista na CF/1988 (arts. 7º, II; 201, III/IV; 239) e regulada pela Lei nº 7.998/1990. O FAT é vinculado ao MTE (art. 10), custeia benefícios e despesas operacionais exceto pessoal (art. 21) e é gerido pelo CODEFAT, conselho tripartite e paritário cuja Secretaria-Executiva cabe ao MTE (arts. 18–20). No orçamento de 2026, integra a UO 40.901 (ação 00H4).
Constituição Federal (1988); Lei nº 7.998/19903; Notas Explicativas FAT 3T/202614; Relatório de Gestão do FAT 2024 (abr./2025)15.
H2: A Caixa atua como agente operador do pagamento e de parte do atendimento, incluindo central telefônica/URA.
Confirmada com qualificação jurídico-terminológica
Para o Seguro-Desemprego, a denominação normativa exata da Caixa é agente pagador (Resolução CODEFAT nº 957/2022, art. 64, § 1º; ETP MTE/PNCP, 2026), e não "agente operador" (designação típica do FGTS, ainda que a vice-presidência interna da Caixa se denomine Vice-Presidência Agente Operador – VIMAR). O canal telefônico oficial específico para o Seguro-Desemprego na Caixa é o 0800 726 0207 (Atendimento CAIXA ao Cidadão), complementado pelo 0800 726 2492 (deficiência auditiva), 0800 726 0101 (SAC) e 0800 725 7474 (Ouvidoria). O número 111 volta-se oficialmente ao Bolsa Família (historicamente Auxílio Emergencial), gerando confusão em guias de terceiros; dúvidas de habilitação pertencem à Central 158 (Alô Trabalho) do MTE.
Resolução CODEFAT nº 957/2022, art. 64, § 1º5; ETP MTE/PNCP (2026)7; CAIXA Notícias (mar./2026) e Portal Caixa1; MTE (2026)16.
H3: A jornada interage com outros canais e bases (gov.br, CTPS Digital, Dataprev, SINE), gerando dependências ou redirecionamentos a partir da URA.
Confirmada
A habilitação, o acompanhamento processual e os recursos administrativos ocorrem exclusivamente nos canais do MTE (portal gov.br, Carteira de Trabalho Digital, SRTEs e SINE), com validação em bases processadas pela Dataprev (como o CNIS) e transmissão semanal de lotes de Documentos de Seguro-Desemprego (DSD) à Caixa. Divergências cadastrais trabalhistas ou recursos não podem ser resolvidos na URA da Caixa, exigindo redirecionamento.
Resolução CODEFAT nº 957/2022, arts. 5º, 27–31 e 655; ETP MTE/PNCP (2026)7; Portal Dataprev (2023–2026)6.
H4: A operação da URA envolve fornecedores terceirizados de tecnologia e empresas contratadas de teleatendimento (contact center).
Confirmada parcialmente (na infraestrutura geral da Caixa)
Há evidência documental robusta de terceirização corporativa de telesserviços/contact center sob gestão da CEACR (ex.: contratos 5652/2021, contrato CEACRBH, Edital CECOT 186/2026, atuação histórica da Plansul e Indra), além de telecomunicações (contratos da Oi S.A. em processo de rescisão em set./2026), mensageria (Infobip, ago./2026), chatbot SaaS e mainframe (IBM Brasil). Contudo, os fornecedores específicos do motor de URA, reconhecimento de voz/NLP e da fila exclusiva do Seguro-Desemprego são [NÃO ENCONTRADO EM FONTE PÚBLICA].
Planilhas de Execução Contratual Caixa (2022–2024)9; Edital CECOT 186/202621; DOU/Atlas Público (ago.–set./2026)22.

2. Jornada do Cidadão na URA (Etapa por Etapa)
A reconstrução do fluxo ponta a ponta diferencia expressamente o que consta em normativos e documentação oficial da Caixa e do MTE daquilo que provém de guias de terceiros, registros sindicais ou relatos de usuários em plataformas de reclamação.
2.1 Pré-contato e acesso: fragmentação de canais telefônicos
Em comunicado oficial publicado pela Caixa em março de 2026 e nas páginas institucionais permanentes do banco e do MTE, o acesso telefônico voltado às informações de pagamento do Seguro-Desemprego ocorre pelo Atendimento CAIXA ao Cidadão (0800 726 0207) (CAIXA Notícias, mar./20261; Portal Caixa24; Portal MTE16). A chamada é gratuita em todo o território nacional a partir de telefones fixos e celulares (Guias setoriais e sindicais25). O escopo operacional do programa alcança as cinco modalidades previstas na legislação — trabalhador formal, empregado doméstico, pescador artesanal, trabalhador resgatado e bolsa de qualificação profissional —, dividindo o mesmo número 0800 726 0207 com consultas de PIS/Abono Salarial, FGTS, benefícios sociais e Cartão Social (ETP MTE/PNCP, 20267; Relatório de Gestão Caixa, 201728).
No tocante aos horários de operação, o atendimento eletrônico (URA) do 0800 726 0207 funciona 24 horas por dia, sete dias por semana (Imprensa e guias de atendimento25). O atendimento humano, segundo registro oficial no Relatório Institucional da Ouvidoria da Caixa (1º sem./2020)31 e replicado em guias de atendimento recentes (Plusdin27), opera de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h (com a ressalva de que o horário exato de sábado provém de guia secundário, já que o trecho oficial de 2020 corta após "e aos sábados"). Para pessoas com deficiência auditiva, o MTE divulga o telefone gratuito da Caixa 0800 726 2492 (Portal MTE16), cujo horário comercial detalhado em fonte oficial é [NÃO ENCONTRADO EM FONTE PÚBLICA] (citado genericamente como "horário comercial" em guia secundário de 202625).
Antes mesmo de navegar na URA, o cidadão se depara com uma malha telefônica fragmentada que induz erros de discagem:

Canal Telefônico
Entidade Gestora
Escopo Oficial na Jornada do Seguro-Desemprego
Gratuidade / Custo
Horário de Funcionamento
Natureza da Evidência
0800 726 0207 (Atendimento CAIXA ao Cidadão)
Caixa Econômica Federal
Canal principal da Caixa para consulta de pagamento, parcelas, calendário, PIS/NIS e Cartão Social.
Gratuito (fixo e celular).
URA: 24h/7d; Humano: seg–sex 8h–21h (oficial 2020) e sáb 10h–16h (guias secundários).
Oficial (Caixa 2020/2026; MTE)1 e guias27.
0800 726 2492 (Deficiência Auditiva)
Caixa Econômica Federal
Acessibilidade para trabalhadores com deficiência auditiva sobre benefícios pagos pela Caixa.
Gratuito.
Horário oficial exato [NÃO ENCONTRADO EM FONTE PÚBLICA] (citado como horário comercial em guia de 2026).
Oficial (MTE)16 e guia secundário25.
158 (Central Alô Trabalho)
Ministério do Trabalho e Emprego (MTE)
Regras de habilitação, requerimento, situação no MTE, dúvidas trabalhistas e agendamento em SRTEs.
Gratuito de fixo; cobrado de telefone celular.
7h às 19h (página MTE publicada em 2020); o MTE anunciou novo horário em mar./2024 cuja grade exata está [NÃO ENCONTRADO EM FONTE PÚBLICA].
Oficial (MTE, 2020–2026; Agência Gov, mar./2024)17.
111 (Benefícios Sociais)
Caixa Econômica Federal
Oficialmente voltado a dúvidas do Bolsa Família (e historicamente Auxílio Emergencial); guias de terceiros ainda o citam para Cartão Cidadão e benefícios sociais via NIS.
Gratuito.
URA eletrônica 24h/7d.
Oficial (Caixa, 2020)31 e guias de terceiros27.
4004 0104 / 0800 104 0104 (Alô CAIXA / WhatsApp)
Caixa Econômica Federal
Produtos bancários comerciais, conta corrente/poupança e suporte a apps/sites/caixas eletrônicos onde o benefício é movimentado.
4004 tarifado (capitais/RM); 0800 gratuito (demais regiões).
Varia por serviço (Agência Digital: dias úteis, 8h–18h, segundo guia).
Oficial (Caixa, 2026)2 e guia27.
0800 726 0101 (SAC CAIXA)
Caixa Econômica Federal
Reclamações, contestações, cancelamentos, erros no Caixa Tem e exercício de direitos da LGPD.
Gratuito (fixo e celular).
24h/7d (exigência do Decreto do SAC).
Oficial (Caixa, 2024)8; Decreto nº 11.034/2022, revogado pelo Decreto nº 13.135/202613.
0800 725 7474 (Ouvidoria CAIXA)
Caixa Econômica Federal
Última instância interna para reclamações não resolvidas no atendimento primário ou SAC.
Gratuito.
Dias úteis, das 9h às 18h.
Oficial (Caixa, 2024–2026)38.

A assimetria tarifária da Central 158 do MTE — cuja ligação é gratuita apenas de telefone fixo e cobrada em chamadas originadas de celular (Portal MTE33; Balanço MTE, 2023/202432) — opera como um indutor econômico silencioso: [INFERÊNCIA] trabalhadores desempregados de baixa renda, majoritariamente conectados por telefonia móvel pré-paga, tendem a discar para o 0800 726 0207 da Caixa (integralmente gratuito) mesmo quando a dúvida refere-se à habilitação ou recurso sob competência exclusiva do MTE.
2.2 Identificação e autenticação
Na documentação oficial da camada digital de acesso único da Caixa (sistema Single Sign-On acessoseguro.sso.caixa.gov.br, segmento CIDADAO01), a identificação do trabalhador para consulta ao Seguro-Desemprego utiliza o CPF ou o NIS (Número de Identificação Social / PIS / PASEP) e uma senha pessoal de no mínimo seis caracteres — havendo mensagem sistêmica oficial tratando especificamente casos de duplicidade de credencial entre CPF e NIS que obrigam o usuário a selecionar manualmente o identificador correto (Portal SSO Caixa42).
Para o canal telefônico específico, não existe manual técnico público da Caixa detalhando todas as etapas de autenticação vocal ou por teclado DTMF ([NÃO ENCONTRADO EM FONTE PÚBLICA]). Guias secundários do ecossistema financeiro (Serasa Experian e Banco Mercantil) descrevem que, durante a chamada para consulta de benefícios sociais ou pedido de Cartão Cidadão, o cidadão deve informar CPF, NIS/PIS/PASEP e confirmar dados cadastrais pessoais (Serasa Experian35; Banco Mercantil37). [INFERÊNCIA] Como a Caixa recebe do MTE lotes semanais de Documentos de Seguro-Desemprego (DSD) contendo dados cadastrais validados (ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, art. 655), a autenticação na URA cruza o CPF/NIS informado com o espelho interno desses lotes e com o Cadastro NIS mantido pela própria Caixa (Portal Caixa2). A eventual utilização de biometria de voz ou autenticação por reconhecimento de fala no 0800 726 0207 não foi confirmada em documentação oficial ([NÃO ENCONTRADO EM FONTE PÚBLICA]).
2.3 Navegação automatizada (menus de voz)
Em relatórios institucionais da Caixa, a URA integra a plataforma multicanal de autoatendimento destinada a prestar informações automatizadas sobre Seguro-Desemprego, PIS e Abono Salarial (Relatório de Sustentabilidade Caixa, 201844; CAIXA Notícias, mar./20261). Contudo, a árvore exata e atualizada de opções numéricas (ramais e submenus) da URA do 0800 726 0207 é [NÃO ENCONTRADO EM FONTE PÚBLICA] e, por rigor metodológico, não é estimada.
À luz da delimitação legal de atribuições da Caixa como agente pagador (Resolução CODEFAT nº 957/20225; ETP MTE/PNCP, 20267) e de comunicados oficiais de 20261, o escopo resolúvel na camada automatizada restringe-se a consultas informativas sobre o ciclo financeiro do benefício: confirmação da existência de parcelas liberadas no lote semanal recebido do MTE, datas previstas de disponibilização (iniciadas, em regra, na primeira terça-feira após o recebimento do lote, ou na segunda terça-feira para pescador artesanal7), status de crédito/saque (dentro do prazo de 67 dias de disponibilidade5), orientações sobre canais de recebimento (conta indicada, Poupança Social Digital/Caixa Tem, Lotéricas, terminais de autoatendimento7) e procedimentos básicos do Cartão Cidadão (Serasa Experian35).
Por outro lado, o cidadão não consegue realizar na URA da Caixa o requerimento inicial do Seguro-Desemprego, a interposição de recurso administrativo, a retificação de dados trabalhistas no eSocial/CNIS ou no Empregador Web, a alteração ampla de dados cadastrais pessoais (a Caixa informa oficialmente em seu FAQ da LGPD que a correção cadastral por centrais telefônicas se limita aos produtos cartão de crédito e habitação8), nem o cadastramento presencial de senha do Cartão Cidadão ou biometria para saque sem cartão (CAIXA Notícias, mar./20261; Serasa Experian35).
2.4 Transbordo para atendimento humano
O transbordo da URA para operadores humanos no 0800 726 0207 restringe-se à janela operacional diurna/noturna parcial (segunda a sexta das 8h às 21h; sábados das 10h às 16h, conforme registros oficiais de 2020 e guias recentes27). Os critérios algorítmicos de transbordo, a estratificação formal entre níveis de atendimento (N1/N2), as metas de tempo de fila (TMA/TME) e os limites internos de alçada sistêmica dos operadores são [NÃO ENCONTRADO EM FONTE PÚBLICA].
A documentação contratual e normativa, porém, evidencia duas características estruturais desse atendimento humano. Primeiro, a operação receptiva de telesserviços da Caixa é amplamente terceirizada a empresas especializadas de contact center em modelo multisites, geridas operacionalmente pela Centralizadora Nacional de Atendimento em Telesserviços e Redes Sociais (CEACR), com escopo que abrange o tratamento de ocorrências de produtos, serviços e sistemas sob gestão do banco (Execução Contratual Caixa, fev./20249; Manuais MO 43000, 2022–202310). Segundo, mesmo no atendimento humano, o operador permanece limitado pela fronteira de alçada institucional: [INFERÊNCIA] operadores de N1 podem consultar o detalhamento do lote de pagamento (identificando, por exemplo, redirecionamento automático da parcela para a Conta Poupança Social Digital por inconsistência nos dados bancários informados no requerimento5) e registrar ocorrências ou orientar sobre o Cartão Cidadão35, mas qualquer contestação de não recebimento depende de procedimento administrativo regulamentado pelo MTE (Resolução CODEFAT nº 957/2022, art. 205), e reclamações formais sobre falhas bancárias ou de aplicativo são escalonadas ao SAC (0800 726 0101) e, em última instância interna, à Ouvidoria (0800 725 7474) (Relatório Institucional da Ouvidoria Caixa, 1º sem./202440; Plusdin27).
2.5 Desfechos possíveis da interação
A chamada telefônica à URA da Caixa conduz a cinco desfechos principais, evidenciando a interdependência com o ecossistema multicanal:
Resolução informativa na própria ligação: o trabalhador confirma a liberação da parcela, a data de disponibilidade e a conta de destino (crédito em conta própria, TED/PIX para outro banco ou Poupança Social Digital no Caixa Tem) (ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, art. 205).
Redirecionamento para canais digitais da Caixa: encaminhamento para consulta ou movimentação no App CAIXA Tem, App Benefícios Sociais CAIXA, App CAIXA Trabalhador, Novo App CAIXA (superapp com consulta de Seguro-Desemprego e NIS via CPF e senha única) ou Portal Cidadão (cidadao.caixa.gov.br) (CAIXA Notícias, mar./20261; Portal SSO Caixa42; Google Play / Portal Caixa47).
Redirecionamento para canais digitais ou telefônicos do MTE: quando a pendência decorre de parcela não emitida no lote semanal, requerimento indeferido, divergência de vínculo/salário, suspensão por reemprego, necessidade de recurso administrativo (prazo de 120 dias) ou retomada de saldo de parcelas, o cidadão precisa migrar para o Portal gov.br, App Carteira de Trabalho Digital, App SINE Fácil ou Central Alô Trabalho 158 (Resolução CODEFAT nº 957/2022, arts. 5º e 275; Portal MTE, jul./202617; Guia Pontotel49).
Encaminhamento presencial (Agência Caixa, Lotéricas, Correspondentes Caixa Aqui ou SRTE/SINE): exigido para saque físico residual de trabalhadores não bancarizados, pagamento excepcional mediante documentação física em guichê, cadastro ou validação de senha do Cartão Cidadão (Lotérica ou Agência), cadastro biométrico para saque sem cartão, retificação cadastral na Caixa ou protocolo/recurso presencial no SINE/SRTE quando a via digital não resolve (ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, art. 5º5; CAIXA Notícias, mar./20261; FAQ LGPD Caixa8; Portal SEDESE-MG50; Serasa Experian35).
Desistência, abandono ou escalonamento em canais externos: relatos de usuários no Reclame Aqui (2024–2025) e coberturas jornalísticas (R7, atualizada em abr./2024) documentam abandono por dificuldade simultânea de contato com Caixa e MTE, falhas combinadas de aplicativo e telefone, e migração para Reclame Aqui, Consumidor.gov.br, PROCON, Banco Central ou Fala.BR40.
3. Mapeamento Exaustivo de Atores
O ecossistema que sustenta o atendimento telefônico ao Seguro-Desemprego na URA da Caixa mobiliza 25 atores distintos, distribuídos nas nove categorias analíticas e organizados em três camadas de visibilidade: frontstage (visível diretamente ao cidadão durante a interação), backstage operacional (infraestrutura técnica, contratual e financeira oculta na ligação) e camada institucional/invisível (formulação normativa, financiamento, proteção de dados, controle externo e representação social).

3.1 Caracterização analítica por categoria de atores
Categoria 1: Demandantes
Ator 1 — Trabalhador/Cidadão Solicitante do Seguro-Desemprego (incluindo recortes de vulnerabilidade digital, bancária e informacional): situado no frontstage (visível), corresponde à pessoa física dispensada sem justa causa (trabalhador formal ou empregado doméstico), ao pescador artesanal em período de defeso, ao trabalhador resgatado de condição análoga à de escravo ou ao beneficiário de bolsa de qualificação profissional (Lei nº 7.998/19903; ETP MTE/PNCP, 20267). A categoria abriga subgrupos com baixa literacia digital, trabalhadores não bancarizados (atendidos por abertura automática de Poupança Social Digital ou saque físico7) e pessoas com deficiência auditiva (canal 0800 726 249216). Seu ponto de entrada é a discagem ao 0800 726 0207 após a demissão/requerimento ou diante de dúvida/atraso no crédito; seu ponto de saída ocorre com a obtenção de informação sobre o pagamento, o redirecionamento a canal digital ou presencial, ou o abandono da chamada.
Categoria 2: Operadores de atendimento
Ator 2 — Centralizadora Nacional de Atendimento em Telesserviços e Redes Sociais (CEACR e unidades regionais como CEACRBH e CEACR BA — Caixa): atua no backstage operacional como unidade interna da Caixa encarregada da gestão operacional dos contratos de teleatendimento, roteiros, tratamento de ocorrências e supervisão das operações multisites (Execução Contratual Caixa, set./2022 e fev./20249; Manuais MO 43000, 2022–202310). Entra na jornada mediante a definição operacional de roteiros e supervisão das filas terceirizadas, saindo no encerramento das ocorrências registradas e no controle interno de desempenho dos contratos.
Ator 3 — Empresas Terceirizadas de Teleatendimento (Contact Center) contratadas pela Caixa: atuam no frontstage vocal (percebidas pelo cidadão como "a Caixa"), mas com vínculo contratual oculto no backstage. Fornecem a força de trabalho de atendimento humano em modelo multisites para transbordo da URA e tratamento de ocorrências de produtos e serviços geridos pela Caixa, conforme demonstram contratos corporativos gerais e certames recentes — incluindo a Plansul Planejamento e Consultoria Ltda. (contrato 7751/2019 executado em 2022 e atuação sindical registrada pelo SINTTEL-PR até 202419), o histórico de contratação da Indra em telesserviços55 e o Edital CECOT 186/2026 para serviços contínuos de teleatendimento21; a empresa específica alocada à fila do Seguro-Desemprego em 2026 é [NÃO ENCONTRADO EM FONTE PÚBLICA]. Entram na jornada no momento do transbordo da URA para atendente humano e saem ao finalizar a ligação com protocolo, orientação ou encaminhamento.
Ator 4 — Rede Presencial da Caixa (Agências, Casas Lotéricas e Correspondentes Caixa Aqui): opera no frontstage pós-URA para saque físico residual em espécie, pagamento excepcional mediante documentação física em guichê, cadastro ou validação de senha do Cartão Cidadão, cadastramento biométrico e retificação cadastral (ETP MTE/PNCP, 20267; CAIXA Notícias, mar./20261; FAQ LGPD Caixa8; Serasa Experian35). Entra quando o cidadão comparece presencialmente após orientação ou limitação da URA e sai na efetivação do saque ou da regularização cadastral.
Ator 5 — Rede de Atendimento do MTE e SINE (Central Alô Trabalho 158, Superintendências Regionais do Trabalho – SRTEs e Postos SINE/Órgãos Estaduais de Trabalho): constitui o frontstage externo à Caixa, reunindo o atendimento telefônico do MTE (158) e unidades presenciais estaduais e federais (como Funtrab/MS, SEDESE/MG, SETRE/BA e SEDET/DF) responsáveis por requerimentos presenciais, orientações de habilitação, agendamentos e protocolo de recursos administrativos (Resolução CODEFAT nº 957/2022, arts. 5º e 275; Portais MTE/Estados, 202633). Entra na jornada quando a URA da Caixa redireciona o cidadão por ausência de alçada bancária e sai na habilitação do pedido, no protocolo do recurso ou na instrução documental no sistema do MTE.
Categoria 3: Sistemas automatizados e integrações
Ator 6 — Plataforma de URA e Motores de Autoatendimento Telefônico da Caixa: ocupa interface híbrida (frontstage na interação vocal e backstage no motor lógico). Opera ininterruptamente (24h/7d) no 0800 726 0207, recepcionando chamadas, executando menus de voz, coletando identificadores (CPF/NIS), consultando bases espelho e roteando chamadas para filas humanas (Relatório de Sustentabilidade Caixa, 201844; Guias de atendimento27). Entra no instante da recepção da chamada pela operadora e sai na entrega da resposta automatizada, no transbordo ou na desconexão.
Ator 7 — Sistemas Corporativos Transacionais e Canais Digitais da Caixa (Mainframe, Cadastro NIS, SSO Cidadão, Portal Cidadão, App Caixa Trabalhador, Benefícios Sociais CAIXA, Caixa Tem e Novo App CAIXA): opera no backstage transacional e como frontstage digital alternativo. Recepciona semanalmente os lotes de DSD transmitidos pelo MTE, aplica a cascata automática de priorização de pagamento (conta indicada -> poupança Caixa -> conta corrente Caixa -> Poupança Social Digital -> canais presenciais), sustenta o Cadastro NIS e serve os dados consultados pela URA e aplicativos (ETP MTE/PNCP, 20267; CAIXA Notícias, mar./20261; Portal Caixa2). Entra na recepção do lote semanal e nas consultas disparadas pela URA; sai na efetivação do crédito, no retorno imediato de status de DSD pago ao MTE e na guarda eletrônica de comprovantes por no mínimo 5 anos (Resolução CODEFAT nº 957/2022, arts. 20 e 655; ETP MTE/PNCP, 20267).
Ator 8 — Dataprev (Empresa de Tecnologia e Informações da Previdência) e Bases Federais Integradas (CNIS, eSocial, Portal gov.br e Carteira de Trabalho Digital): atua no backstage operacional externo, invisível durante a ligação à Caixa. A Dataprev opera o Cadastro Nacional de Informações Sociais (CNIS) e processa integrações e verificações cadastrais para os sistemas de Seguro-Desemprego e Abono Salarial do MTE, suportando o ambiente digital do gov.br e da Carteira de Trabalho Digital (Revista Dataprev nº 17, 202318; Portal Dataprev6; Relatório de Gestão do FAT 202415). Entra antes da ligação à URA (no processamento do requerimento e na verificação de elegibilidade) e sai com a geração dos lotes semanais de pagamento enviados pelo MTE à Caixa ou com o registro de bloqueio/notificação no aplicativo oficial (Resolução CODEFAT nº 957/20225; ETP MTE/PNCP, 20267).
Ator 9 — Empregadores (via Empregador Web e eSocial): atuam no backstage externo de pré-jornada, emitindo o Requerimento do Seguro-Desemprego no sistema Empregador Web e transmitindo dados rescisórios e salariais que alimentam as bases consultadas pelo MTE/Dataprev (Portal SEDESE-MG50; Guia Pontotel49). Entram na dispensa sem justa causa e saem na transmissão regular ou na retificação de dados rescisórios que destravam a habilitação.
Categoria 4: Gestores da política e da operação
Ator 10 — Ministério do Trabalho e Emprego: Secretaria de Proteção ao Trabalhador (SPT), Departamento de Gestão de Benefícios (DGB), Coordenação-Geral do Seguro-Desemprego e Abono Salarial e Coordenação-Geral de Recursos do FAT: situados na camada institucional/invisível, exercem a Secretaria-Executiva do CODEFAT, a gestão técnico-administrativa do programa, o papel de contratante da Caixa, a execução orçamentária da ação 00H4, o envio de lotes semanais e o julgamento de recursos administrativos em única instância (Lei nº 7.998/1990, art. 204; Nota Técnica SEI nº 727/2026/MTE60; ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, art. 285; Notas Explicativas FAT 3T/202614). Entram na formulação operacional, habilitação e contratação da Caixa; saem na liquidação das tarifas contratuais, na decisão definitiva de recursos e na prestação de contas anual.
Ator 11 — Caixa Econômica Federal: Vice-Presidência Agente Operador (VIMAR): situada na camada institucional/invisível, constitui a diretoria corporativa da Caixa voltada à execução operacional e financeira de fundos e programas sociais delegados pela União (RI Caixa, 202661; Rol de Responsáveis Caixa62; Ata AGO Caixa, 202363). Entra na pactuação contratual e nas diretrizes de operacionalização dos recursos do FAT; sai na prestação de contas mensal das contas-suprimento, devolução de saldos não sacados após 67 dias e recolhimento da remuneração SELIC ao FAT (Resolução CODEFAT nº 957/2022, arts. 64–655).
Ator 12 — Caixa Econômica Federal: Vice-Presidência de Tecnologia e Digital (VITEC: Diretorias Executivas DESER e DESOL), Vice-Presidência de Rede de Varejo (DERED), Vice-Presidência de Sustentabilidade e Cidadania Digital (VISUC) e Centralizadora de Contratações (CECOT/GECOT): atuam no backstage gerencial e institucional. A VITEC gere serviços de TI (DESER), soluções digitais, arquitetura e segurança cibernética (DESOL); a área de Rede de Varejo (DERED) coordena a rede física de atendimento; a VISUC trata da cidadania digital; e a CECOT/GECOT conduz as licitações e contratações corporativas de teleatendimento e TIC (Governança Caixa, 2025–202664; Edital LC 024/202638; Edital CECOT 186/202621; PNCP/GECOT, 202467). Entram na especificação técnica, contratação de fornecedores e governança de canais; saem na sustentação contínua das plataformas e na gestão ou rescisão de contratos.
Categoria 5: Normatizadores e formuladores
Ator 13 — Congresso Nacional e Presidência da República: atuam na camada institucional/invisível, estabelecendo o arcabouço constitucional, legal e regulamentar que estrutura o Seguro-Desemprego, o FAT, a Poupança Social Digital, a LGPD, as licitações públicas e o SAC — destacando-se a CF/1988, as Leis nº 7.998/1990, 13.134/2015, 13.709/2018, 14.075/2020 e 14.133/2021, bem como o Decreto nº 11.034/2022 e o Decreto nº 13.135/2026 que o revogou (Planalto3; ETP MTE/PNCP, 20267). Entram no processo legislativo/regulatório e saem na vigência e eventual atualização dessas normas.
Ator 14 — Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT): situado na camada institucional/invisível, é o órgão colegiado tripartite e paritário responsável por gerir o FAT e expedir resoluções normativas sobre critérios de concessão, prazos, medidas emergenciais e designação do agente pagador — caso da Resolução CODEFAT nº 957/2022 e de atualizações de 2026 como as Resoluções CODEFAT/MTE nº 1.032, 1.033 e 1.043/2026 (Lei nº 7.998/1990, arts. 18–193; LegisWeb5; Notas Explicativas FAT 3T/202614). Entra na deliberação normativa e orçamentária e sai no acompanhamento do Plano de Trabalho Anual e das contas do fundo.
Ator 15 — Conselho Monetário Nacional (CMN), Banco Central do Brasil (BCB) e Secretaria Nacional do Consumidor (SENACON/MJSP): operam na camada institucional/invisível regulando a governança transversal do atendimento bancário e consumerista da Caixa — o CMN e o BCB pela Resolução CMN nº 4.860/2020 (atualizada em 2024 pelas Resoluções nº 5.117 e nº 5.182) sobre ouvidorias bancárias, e a SENACON pelas normas de SAC e acessibilidade (BCB, 2020–202412; Planalto/MJSP, 2022–202613). Entram na fixação de padrões mínimos de atendimento, prazos e obrigações de gravação, saindo na fiscalização regulatória e na divulgação de rankings de reclamações.
Categoria 6: Financiadores e arranjo econômico
Ator 16 — Fundo de Amparo ao Trabalhador (FAT — UO 40.901) e Orçamento da Seguridade Social / Arrecadação PIS/PASEP: ocupa a camada institucional/invisível, custeando integralmente as parcelas do Seguro-Desemprego (ação 00H4, dentro de uma dotação inicial global do FAT de R$ 120.397.969.759 em 2026) e as tarifas bancárias contratadas com a Caixa, mediante repasse antecipado às contas-suprimento com 3 dias úteis de antecedência e remuneração diária pela Taxa SELIC sobre saldos não desembolsados (Lei nº 7.998/1990, arts. 21–22 e 283; ETP MTE/PNCP, 20267; Notas Explicativas FAT 3T/202614). Entra na dotação orçamentária e na transferência antecipada dos recursos; sai no retorno das parcelas não sacadas após 67 dias e no recolhimento mensal da remuneração SELIC (Resolução CODEFAT nº 957/2022, arts. 21, 64 e 655).
Categoria 7: Fornecedores de tecnologia e infraestrutura
Ator 17 — Operadoras de Telecomunicações (Tráfego de Voz 0800 e Rede de Dados da Caixa): operam no backstage operacional, provendo a originação telefônica dos números gratuitos e a transmissão de dados entre unidades de atendimento e os centros de tecnologia da Caixa em Brasília e São Paulo (Execução Contratual Caixa, jul./2022 e fev./20249). No recorte corporativo recente, a Oi S.A. manteve os contratos 0005/2025, 0006/2025, 00013/2025 e 00016/2025 com a Caixa, objeto de processo de rescisão unilateral aberto em setembro de 2026 (DOU/Atlas Público, set./202623); a operadora específica detentora do tráfego do 0800 726 0207 em 2026 é [NÃO ENCONTRADO EM FONTE PÚBLICA]. Entram na originação e roteamento da ligação até a URA e saem na desconexão da chamada e bilhetagem.
Ator 18 — Fornecedores de Processamento Mainframe, Nuvem, Mensageria e Automação da Caixa (IBM Brasil, Infobip, Fornecedores de Chatbot SaaS e Plataforma de URA): atuam no backstage operacional sustentando a infraestrutura geral sobre a qual rodam as consultas do Seguro-Desemprego. A IBM Brasil Indústria, Máquinas e Serviços Ltda. sustenta o ambiente mainframe e IBM Cloud (contratos 8405/2021 e 8165/2021; licitação LC 024/2026 para software de gerenciamento de rede mainframe20); a Infobip foi contratada pela Caixa em agosto de 2026 por R$ 212,6 milhões para mensageria SMS e RCS22; e há registro de contratação de chatbot SaaS na execução contratual de 202219. O fornecedor específico do software/hardware da URA e eventual motor cognitivo de voz é [NÃO ENCONTRADO EM FONTE PÚBLICA]. Entram na sustentação contínua e no processamento transacional em tempo real; saem no retorno da consulta à URA, no disparo de SMS (notificações e pesquisas) e na gravação de logs.
Categoria 8: Órgãos de controle, auditoria e proteção de direitos
Ator 19 — Tribunal de Contas da União (TCU): atua na camada institucional/invisível, exercendo o controle externo contábil, financeiro e operacional sobre o MTE, o FAT (sob a IN TCU nº 84/2020, DN TCU nº 198/2022 e Portaria-TCU nº 52/2024), a Caixa e a Dataprev — com destaque para o Acórdão nº 978/2018-TCU-Plenário sobre créditos do FAT e auditoria de maturidade em LGPD na Dataprev (Relatório de Gestão do FAT 202415; Portal Dataprev70). Entra por meio de fiscalizações planejadas, denúncias ou análise de contas e sai na prolação de acórdãos, recomendações e determinações.
Ator 20 — Controladoria-Geral da União (CGU): atua na camada institucional/invisível como órgão de controle interno do Executivo Federal, realizando auditorias anuais de contas do FAT e da Caixa, fiscalizações sobre pagamentos potencialmente indevidos do Seguro-Desemprego e gestão da plataforma integrada Fala.BR (Relatório de Gestão CGU, 201971; Auditoria Anual de Contas FAT, 2021/202272; Notas Explicativas FAT 2T/202673; Portal MTE74). Entra nas auditorias anuais/especiais ou manifestações no Fala.BR e sai na emissão de relatórios de auditoria e revisões metodológicas.
Ator 21 — Autoridade Nacional de Proteção de Dados (ANPD) e Encarregados pelo Tratamento de Dados Pessoais (DPOs do MTE, Caixa e Dataprev): operam na camada institucional/invisível (com acesso direto ao cidadão pelos canais dos DPOs). A ANPD regulamenta e fiscaliza a LGPD e edita guias orientativos sobre agentes de tratamento e Poder Público (ANPD, 2021–202575). Os Encarregados — [Encarregado titular do MTE] (titular) e [Encarregado suplente do MTE] (suplente) no MTE (Portaria MTE nº 1.534, de 25/08/202674), o canal encarregado.lgpd@caixa.gov.br na Caixa77 e [Encarregado da Dataprev] na Dataprev70 — atuam como ponte entre titulares, órgãos e ANPD. Entram na conformidade preventiva, em requisições de titulares ou em incidentes de segurança, saindo na resposta ao titular ou em medidas corretivas/sancionatórias.
Ator 22 — Ouvidoria da Caixa, Ouvidoria do MTE (Fala.BR), Banco Central (Ranking de Reclamações), PROCONs e Plataforma Consumidor.gov.br: atuam no frontstage de escalonamento pós-falha, recepcionando e mediando demandas não resolvidas na URA, nos aplicativos ou no SAC (Relatório Institucional da Ouvidoria Caixa, 1º sem./202440; Aviso de Privacidade RI Caixa41; Portal MTE78). Entram no registro da reclamação após insucesso no atendimento primário e saem na emissão de resposta conclusiva (prazo máximo de 10 dias úteis na Ouvidoria da Caixa pela Resolução CMN nº 4.860/202079) e na publicação de índices públicos de resolutividade.
Categoria 9: Representação dos usuários e controle social
Ator 23 — Bancada dos Trabalhadores no CODEFAT (Centrais Sindicais: CUT, Força Sindical – FS, UGT, CTB, NCST e CSB): atua na camada institucional/invisível representando os trabalhadores beneficiários nas deliberações sobre regras, prazos, medidas emergenciais e orçamento do FAT (Lei nº 7.998/1990, art. 183; Relatório de Gestão do FAT 202415). Entra nas pautas deliberativas do colegiado e sai na aprovação ou proposição de revisões das resoluções do programa.
Ator 24 — Bancada dos Empregadores no CODEFAT (Confederações Patronais: CNI, CNC, CNA, CNT, CNTur e CONSIF): atua na camada institucional/invisível integrando a governança paritária do FAT e deliberando sobre sustentabilidade financeira e regras operacionais (Relatório de Gestão do FAT 202415). Entra nas reuniões e câmaras técnicas do conselho e sai na aprovação colegiada de resoluções e orçamentos.
Ator 25 — Sindicatos de Trabalhadores de Teleatendimento e Bancários (SINTTEL, SINTETEL e CONTEC): operam no backstage institucional e trabalhista, negociando Acordos e Convenções Coletivas de Trabalho (ACT/CCT) que disciplinam jornada (como 6h diárias / 36h semanais sob NR-17), pisos salariais, ergonomia e saúde ocupacional dos operadores de contact center terceirizados (como nos contratos da Plansul com a Caixa) e dos empregados próprios do banco (SINTTEL-PR, 2022–202654; ACT AeC 2023/202481; Minuta ACT CONTEC 2026/2028 CEF82). Entram nas negociações coletivas e na fiscalização das condições laborais nos sites de atendimento e saem na assinatura de instrumentos coletivos que afetam diretamente a rotatividade, a capacidade e a qualidade do transbordo humano.
3.2 Tabela Consolidada de Atores

#
Ator (Nome Oficial / Tipologia)
Categoria
Camada de Visibilidade
Papel Exato na Jornada da URA
Ponto de Entrada -> Ponto de Saída
Grau de Evidência
1
Trabalhador / Cidadão Beneficiário
Demandante
Frontstage
Origina a chamada, autentica-se com CPF/NIS, consulta parcelas ou busca solução de pendência.
Discagem ao 0800 726 0207 -> Resolução, migração de canal ou abandono.
Alto (Lei 7.998/1990; Res. 957/2022; Caixa 2026)1.
2
CEACR / CEACRBH (Caixa)
Operador de atendimento (gestão)
Backstage operacional
Gere operacionalmente os contratos de telesserviços, roteiros e ocorrências das centrais da Caixa.
Supervisão da fila/contratos -> Encerramento de ocorrências.
Alto (Execução Contratual Caixa 2022–2024; manuais MO)9.
3
Empresas de Contact Center Terceirizadas (histórico Plansul/Indra; Edital CECOT 186/2026)
Operador de atendimento
Frontstage (voz) / Backstage (vínculo)
Operam o atendimento humano no transbordo da URA e tratam ocorrências de serviços da Caixa.
Transbordo da URA -> Protocolo, orientação ou encaminhamento.
Médio-Alto (infraestrutura geral comprovada9; fila exclusiva SD [NÃO ENCONTRADO]).
4
Rede Presencial Caixa (Agências, Lotéricas, Caixa Aqui)
Operador de atendimento (pós-URA)
Frontstage
Realizam saque físico residual, cadastro/validação de senha do Cartão Cidadão, biometria e correção cadastral.
Encaminhamento da URA -> Saque ou regularização presencial.
Alto (ETP MTE 2026; Caixa 2026)1.
5
Central Alô Trabalho 158, SRTEs e Postos SINE
Operador externo (MTE/Estados)
Frontstage (fora da Caixa)
Atendem habilitação, agendamento presencial e recursos administrativos do benefício.
Redirecionamento por falta de alçada da Caixa -> Protocolo/recurso no MTE.
Alto (Res. 957/2022; MTE 2026)5.
6
Plataforma de URA do 0800 726 0207
Sistema automatizado
Frontstage / Backstage
Autoatendimento vocal 24/7 para consulta de status/parcelas e triagem de transbordo.
Recepção da ligação -> Resposta automatizada ou transferência humana.
Médio (existência e horário oficiais31; árvore exata [NÃO ENCONTRADO]).
7
Sistemas Transacionais e Apps Caixa (Mainframe, NIS, SSO, Caixa Tem, Novo App)
Sistema automatizado
Backstage / Frontstage digital
Processam lotes semanais de DSD, aplicam cascata de pagamento e servem dados à URA e apps.
Recepção do lote DSD / consulta URA -> Crédito, retorno de status e guarda 5 anos.
Alto (ETP MTE 2026; Res. 957/2022; Caixa 2026)1.
8
Dataprev (CNIS, eSocial, CTPS Digital, gov.br)
Sistema e integração externa
Backstage operacional
Valida requisitos cadastrais/trabalhistas e suporta os sistemas do MTE que originam os lotes.
Requerimento no gov.br/CTPS -> Emissão de lote ou bloqueio/notificação.
Alto (Portal Dataprev 2023–2026; Relatório FAT 2024)6.
9
Empregadores (Empregador Web / eSocial)
Alimentador externo de dados
Backstage externo
Emitem requerimento e informam vínculos/salários; erros geram bloqueios que levam à URA.
Demissão sem justa causa -> Envio ou retificação de dados rescisórios.
Alto (Portal SEDESE-MG; guias operacionais)49.
10
MTE (SPT, DGB, CG Seguro-Desemprego, CG Recursos do FAT)
Gestor da política
Institucional/invisível
Contrata a Caixa, emite lotes semanais, executa a ação 00H4 e julga recursos em instância única.
Habilitação e contratação -> Liquidação de tarifas e decisão de recursos.
Alto (Lei 7.998/1990; NT 727/2026; ETP 2026)4.
11
Caixa — VP Agente Operador (VIMAR)
Gestor da operação
Institucional/invisível
Dirige a execução operacional e financeira de programas sociais e contas-suprimento na Caixa.
Pactuação de diretrizes FAT -> Prestação de contas e devolução de saldos.
Alto (RI Caixa 2026; Rol de Responsáveis)61.
12
Caixa — VITEC (DESER/DESOL), Rede de Varejo (DERED), VISUC e CECOT/GECOT
Gestor de TI, rede e compras
Backstage gerencial
Gerem infraestrutura de TIC, canais digitais, rede de varejo e licitações de teleatendimento/TI.
Especificação técnica/edital -> Operação contínua e gestão contratual.
Alto (Governança Caixa 2025–2026; LC 024/2026)38.
13
Congresso Nacional e Presidência da República
Normatizador
Institucional/invisível
Editam leis e decretos que regem o programa, a LGPD, licitações e o SAC.
Processo legislativo/regulatório -> Vigência de leis e decretos.
Alto (Leis 7.998/1990, 14.075/2020, 14.133/2021; Dec. 13.135/2026)3.
14
CODEFAT
Normatizador / Formulador
Institucional/invisível
Delibera regras do Seguro-Desemprego, prazos, medidas emergenciais e designação da Caixa.
Deliberação colegiada -> Publicação de Resoluções (ex.: Res. 957/2022).
Alto (Lei 7.998/1990; Res. 957/2022 e 1.032–1.043/2026)4.
15
CMN, Banco Central e SENACON/MJSP
Normatizador setorial
Institucional/invisível
Regulam ouvidorias bancárias (Res. CMN 4.860/2020) e normas de SAC/acessibilidade.
Edição de normas de atendimento -> Fiscalização e rankings públicos.
Alto (BCB 2024; Planalto/MJSP 2026)12.
16
FAT (UO 40.901) / Orçamento da Seguridade Social
Financiador
Institucional/invisível
Custeia benefícios (ação 00H4) e tarifas de pagamento da Caixa; recebe rendimentos SELIC.
Repasse D-3 úteis à Caixa -> Devolução de saldos após 67 dias e SELIC.
Alto (Lei 7.998/1990; ETP 2026; Notas FAT 2026)4.
17
Operadoras de Telecomunicações (ex.: Oi S.A. com contratos em rescisão em set./2026)
Fornecedor de infraestrutura
Backstage operacional
Transportam tráfego de voz 0800 e dados entre unidades e centros de TI da Caixa.
Originação da ligação -> Encerramento da chamada e bilhetagem.
Médio-Alto (contratos corporativos gerais9; operadora específica do 0800 [NÃO ENCONTRADO]).
18
Fornecedores de TI, Mainframe e Mensageria (IBM Brasil, Infobip, Chatbot SaaS, Motor URA)
Fornecedor de tecnologia
Backstage operacional
Provêm capacidade mainframe/nuvem, SMS/RCS, chatbots e plataforma de telefonia/URA.
Processamento em tempo real -> Retorno à URA, logs e SMS.
Médio-Alto (IBM e Infobip confirmados no escopo geral20; fornecedor da URA [NÃO ENCONTRADO]).
19
Tribunal de Contas da União (TCU)
Controle externo
Institucional/invisível
Audita contas do MTE/FAT, legalidade contratual, remuneração e maturidade em LGPD.
Auditoria/prestação de contas -> Acórdãos e determinações.
Alto (Relatório FAT 2024; Portal Dataprev)15.
20
Controladoria-Geral da União (CGU)
Controle interno
Institucional/invisível
Audita controles internos do FAT/Seguro-Desemprego e Caixa; gere a plataforma Fala.BR.
Auditorias anuais / denúncia -> Relatórios e ajustes metodológicos.
Alto (Relatórios CGU 2019–2022; Notas FAT 2026)71.
21
ANPD e Encarregados de Dados (DPOs MTE, Caixa e Dataprev)
Proteção de dados
Institucional/invisível
Regulam LGPD, orientam papéis de tratamento e processam pedidos de titulares/incidentes.
Solicitação de titular ou auditoria -> Resposta ou medida corretiva.
Alto (Guias ANPD 2021–2025; Portaria MTE 1.534/2026; Caixa; Dataprev)8.
22
Ouvidoria Caixa, Ouvidoria MTE, BCB, PROCON e Consumidor.gov.br
Defesa de direitos / Escalonamento
Frontstage pós-falha
Mediam conflitos não resolvidos na URA/SAC e publicam estatísticas de reclamações.
Registro de reclamação -> Resposta conclusiva (até 10 dias úteis na Ouvidoria).
Alto (Relatório Ouvidoria Caixa 2024; Res. CMN 4.860/2020)12.
23
Centrais Sindicais no CODEFAT (CUT, FS, UGT, CTB, NCST, CSB)
Controle social
Institucional/invisível
Representam trabalhadores nas deliberações sobre regras e financiamento do FAT.
Reuniões do CODEFAT -> Aprovação/proposição de resoluções.
Alto (Relatório de Gestão do FAT 2024)15.
24
Confederações Patronais no CODEFAT (CNI, CNC, CNA, CNT, CNTur, CONSIF)
Controle social
Institucional/invisível
Representam empregadores na gestão tripartite e sustentabilidade do FAT.
Reuniões do CODEFAT -> Deliberação paritária.
Alto (Relatório de Gestão do FAT 2024)15.
25
Sindicatos de Teleatendimento e Bancários (SINTTEL, SINTETEL, CONTEC)
Representação laboral dos operadores
Backstage institucional
Negociam jornadas (NR-17), pisos e condições dos operadores que atendem o transbordo.
Negociação coletiva / fiscalização -> ACT/CCT vigentes.
Médio-Alto (SINTTEL-PR 2022–2026; ACT CONTEC 2026)54.

4. Atores "Invisíveis", Governança de Dados (LGPD) e Cadeia Contratual
4.1 Normatização, modelo econômico e lacuna de SLAs telefônicos
O arranjo jurídico-operacional que vincula o pagamento do Seguro-Desemprego à Caixa sustenta-se em três planos normativos sobrepostos. No plano da política pública, a Lei nº 7.998/1990 (arts. 15, 19 e 21) autoriza a contratação de bancos oficiais federais custeada pelo FAT4, enquanto a Resolução CODEFAT nº 957/2022 (arts. 64 a 66) designa expressamente a Caixa como agente pagador e vincula sua remuneração à quantidade de Documentos de Seguro-Desemprego (DSD) pagos no mês5.
No plano contratual específico entre MTE e Caixa (ciclo 2026–2031), o Estudo Técnico Preliminar (ETP) publicado no PNCP em 2026 — para contratação com vigência inicial de 5 anos a partir de 05/04/2026, prorrogável até 10 anos conforme os arts. 106 e 107 da Lei nº 14.133/2021 — fixa regime de empreitada por preço unitário, vedação de cobrança ou exigência de reciprocidade bancária ao trabalhador e estrutura tarifária escalonada, na qual o pagamento presencial em agência acarreta tarifa superior à dos canais eletrônicos e digitais (ETP MTE/PNCP, 20267). Todos os SLAs presentes no trecho público do ETP possuem natureza estritamente financeiro-operacional: início da validade de pagamento na primeira terça-feira após o recebimento dos lotes semanais (segunda terça-feira para pescador artesanal), repasse de recursos à Caixa com 3 dias úteis de antecedência, remuneração diária dos saldos das contas-suprimento pela Taxa SELIC (recolhida mensalmente ao FAT) e arquivamento de comprovantes por no mínimo 5 anos (ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, arts. 20 e 645).
No plano regulatório bancário e consumerista, diante da ausência de cláusulas ou SLAs dedicados à URA no trecho público do ETP MTE–Caixa7, a governança mínima do atendimento telefônico deriva indiretamente de normas transversais aplicáveis à Caixa enquanto instituição financeira regulada. Incidem a Resolução CMN nº 4.860/2020 (atualizada em 2024 pelas Resoluções CMN nº 5.117 e nº 5.182 — que impõe prazo máximo de resposta de 10 dias úteis na Ouvidoria, gravação obrigatória das ligações e guarda eletrônica das avaliações por 5 anos12), a norma de autorregulação bancária SARB nº 27/2023 da FEBRABAN40 e o regime federal do SAC — historicamente regido pelo Decreto nº 11.034/2022 (gratuidade 24/7, atendimento humano mínimo de 8 horas diárias, vedação de condicionar o acesso ao atendente ao fornecimento prévio de dados e prazo de resposta de 7 dias corridos segundo síntese jurídica13), norma revogada pelo Decreto nº 13.135, de 2026, que reforçou vedações contra o redirecionamento abusivo em menus de cancelamento (Planalto, 202613; MJSP, 202668; texto integral do Decreto nº 13.135/2026 [NÃO ENCONTRADO EM FONTE PÚBLICA]).
[INFERÊNCIA] Essa arquitetura contratual gera um desalinhamento de incentivos: a Caixa é remunerada por DSD pago (com incentivo econômico para evitar a agência física e priorizar o crédito automático/digital)5, sem que exista evidência pública de remuneração variável ou penalidade contratual direta atrelada à resolutividade na primeira chamada (First Call Resolution) ou ao tempo de espera no 0800 726 0207.
4.2 Fluxo de dados e papéis da LGPD (Lei nº 13.709/2018)
A atribuição de responsabilidades pelo tratamento de dados pessoais (CPF, NIS/PIS, nome, dados bancários, histórico de parcelas) e de registros de voz na URA do Seguro-Desemprego decorre da articulação entre a LGPD e as diretrizes publicadas pela Autoridade Nacional de Proteção de Dados no Guia Orientativo para Definições dos Agentes de Tratamento e do Encarregado (2021–2022) e no Guia de Tratamento de Dados pelo Poder Público (2024–2025)75.
Na camada da política pública de Seguro-Desemprego, a Controladora formal é a União, exercendo o Ministério do Trabalho e Emprego (MTE) as funções típicas de controlador por desconcentração administrativa, conforme orientação expressa da ANPD para órgãos despersonalizados da Administração Direta (Guia ANPD, 202175). O MTE formalizou sua Política de Privacidade e Proteção de Dados Pessoais pela Portaria MTE nº 1.966, de 24/11/202574. Já a Dataprev atua como Operadora de tecnologia do MTE no cruzamento de dados do CNIS e sistemas do benefício, assumindo o papel de controladora apenas quanto a seu próprio corpo funcional, prestadores e visitantes (Portal Dataprev70).
Para a Caixa Econômica Federal, aplica-se o critério funcional e fático adotado pela ANPD, segundo o qual uma mesma organização pode atuar como operadora em uma atividade e controladora em outra (Análise do Guia ANPD, 202183). [INFERÊNCIA] Assim, no processamento estrito dos lotes semanais de DSD e na consulta telefônica vinculada ao pagamento em nome do MTE, a Caixa atua como Operadora; porém, na abertura e movimentação da Conta Poupança Social Digital ou de contas bancárias próprias, na gestão de segurança antifraude e no atendimento de SAC e Ouvidoria, atua como Controladora autônoma — papel exemplificado pela própria instituição em seu FAQ oficial da LGPD8. Nas zonas híbridas, como a definição das regras de retenção de gravações de voz do 0800 726 0207, pode configurar-se controladoria singular complementar ou controladoria conjunta, cuja repartição contratual formal não consta no trecho público do ETP de 20267.
Na cadeia terceirizada, as empresas de contact center contratadas pela Caixa, as operadoras de telecomunicações e os fornecedores de plataformas de URA, gravação e mensageria enquadram-se como Suboperadores. Conforme o Guia da ANPD, embora o termo "suboperador" não apareça literalmente na LGPD, o terceiro contratado por um operador para auxiliá-lo no tratamento em nome do controlador equipara-se a operador, cabendo ao operador principal informar o controlador e, na medida do possível, obter autorização prévia83. Os atendentes humanos dessas terceirizadas caracterizam-se como indivíduos subordinados, não como agentes autônomos de tratamento83.
Quanto aos Encarregados pelo Tratamento de Dados Pessoais (DPOs), o MTE designou como titular [Encarregado titular do MTE] (Subsecretário de Análise Técnica – SAT) e como suplente [Encarregado suplente do MTE], conforme a Portaria MTE nº 1.534, de 25/08/2026, com contato pelo e-mail encarregadolgpd@trabalho.gov.br, telefone (61) 2021-6570 ou plataforma Fala.BR74. A Caixa divulga o endereço institucional encarregado.lgpd@caixa.gov.br (constante no Aviso de Privacidade da Caixa Seguridade77), além dos canais de atendimento aos direitos do titular via SAC (0800 726 0101), WhatsApp, Fale Conosco e Agências8; o nome da pessoa física designada como Encarregado da Caixa matriz em 2026 é [NÃO ENCONTRADO EM FONTE PÚBLICA] (tendo sido localizado apenas o Encarregado da subsidiária Caixa Cartões, [Encarregado da Caixa Cartoes]85). Na Dataprev, o Encarregado é [Encarregado da Dataprev], acionável via Ouvidoria da estatal70.
[INFERÊNCIA] No plano jurídico-doutrinário, o tratamento dos dados na jornada da URA fundamenta-se primordialmente no art. 7º, III c/c art. 23 da LGPD (execução de políticas públicas previstas em leis, regulamentos e contratos — Lei nº 7.998/1990 e Resolução CODEFAT nº 957/2022) e no art. 7º, II (cumprimento de obrigação legal ou regulatória, incluindo a guarda de comprovantes de pagamento por 5 anos e a gravação obrigatória de atendimentos de SAC/Ouvidoria5). Na abertura e movimentação da Poupança Social Digital ou conta bancária, soma-se o art. 7º, V (execução de contrato) e a autorização da Lei nº 14.075/20207. Na hipótese de utilização de biometria vocal para autenticação ou prevenção à fraude — uso [NÃO ENCONTRADO EM FONTE PÚBLICA] —, tratar-se-ia de dado pessoal sensível sujeito às hipóteses restritas do art. 11 da LGPD8. Um ponto de atenção para auditoria é que o trecho disponível do ETP MTE–Caixa (2026) não faz menção explícita à LGPD, referindo-se apenas à validação e transmissão securitizada de arquivos cadastrais7, o que impõe verificar o termo de contrato integral vigente desde abril de 2026 quanto às cláusulas de suboperadores e responsabilidade solidária (LGPD, art. 42, § 1º, II75).
4.3 Auditoria e fiscalização (TCU, CGU e FAT)
Os registros públicos dos órgãos de controle concentram-se na integridade contábil-financeira do FAT e na prevenção de pagamentos indevidos do Seguro-Desemprego; não foi localizada auditoria operacional pública recente dedicada especificamente à URA do 0800 726 0207 ([NÃO ENCONTRADO EM FONTE PÚBLICA]).
No âmbito do Tribunal de Contas da União (TCU), o Acórdão nº 978/2018 – TCU – Plenário (achado histórico com efeitos contínuos até 2024) recomendou a revisão da contabilização dos créditos tributários e da dívida ativa do PIS/PASEP no FAT, levando ao reconhecimento de cerca de R$ 38,6 bilhões no ativo do fundo ao final de 2024 (Relatório de Gestão do FAT 2024, abr./202515; BNDES TD 15886). Sob a Portaria-TCU nº 52/2024 (combinada com a IN TCU nº 84/2020 e a DN TCU nº 198/2022), o FAT divulga sua prestação de contas na internet de forma integrada ao processo do MTE15. O TCU também conduziu auditoria de maturidade em privacidade e proteção de dados pessoais envolvendo a Dataprev (Portal Dataprev70).
Na esfera da Controladoria-Geral da União (CGU), o Relatório de Gestão de 2019 (publicado em 2020) registrou atuação sobre 165 mil parcelas de Seguro-Desemprego potencialmente indevidas71. A Auditoria Anual de Contas do FAT (2021/2022) apontou fragilidades de controles internos e obrigações do Seguro-Desemprego assumidas acima dos parâmetros esperados72, enquanto as Notas Explicativas do FAT do 2º trimestre de 2026 confirmam a adoção de nova metodologia de cálculo em atendimento à auditoria da CGU73 (em registro histórico bem anterior, o Relatório de Auditoria CGU nº 175633, referente ao exercício de 2005, já havia reportado atrasos operacionais no FAT87).
Como precedente analítico sobre remuneração de serviços prestados pela Caixa à União, o Relatório de Auditoria Anual de Contas da Caixa elaborado pela CGU (exercício 2013) documentou descumprimento persistente de recomendação emitida pelo TCU em 2007 para que a remuneração da Caixa em Contratos de Repasse (Vice-Presidência de Governo – VIGOV) refletisse os custos efetivamente incorridos88. Embora diga respeito a outro programa e seja anterior ao recorte 2022–2026, o achado permanece relevante para auditar a transparência da composição de custos das tarifas unitárias de DSD pagas pelo FAT.
4.4 Cadeia de terceirização de TI, telecomunicações e contact center da Caixa
Não foram encontrados contratos públicos exclusivos de URA ou contact center voltados unicamente ao Seguro-Desemprego; a documentação comprova que o canal opera sobre a malha corporativa compartilhada da Caixa, cuja cadeia contratual pública é sintetizada abaixo:

Camada da Cadeia
Fornecedor / Certame Identificado
Escopo Contratual (Geral Caixa vs. Seguro-Desemprego)
Valores / Prazos Documentados
Fonte e Recorte Temporal
Teleatendimento / Contact Center
Edital CECOT 186/2026 (CAIXA, Brasília-DF)
Geral Caixa: prestação de serviços contínuos de teleatendimento e serviços correlatos.
Abertura em 25/08/2026 (valor adjudicado [NÃO ENCONTRADO]).
Portal de licitações (2026)21.
Teleatendimento (Multisites / CEACR)
Contratos sob gestão da CEACR / CEACRBH (Contrato 5652/2021, contrato multisites correlato e contrato AD020/CEACRBH)
Geral Caixa: prestação de telesserviços em modelo multisites (localidades interligadas) e tratamento de ocorrências de produtos, serviços e sistemas sob gestão da Caixa.
Contrato 5652/2021: R$ 69,48 milhões; contrato multisites correlato: R$ 58,00 milhões; contrato CEACRBH (24 meses): R$ 89,65 milhões.
Planilhas de Execução Contratual Caixa (2021–fev./2024)9.
Teleatendimento (Fornecedores nominais)
Plansul Planejamento e Consultoria Ltda. (Contrato 7751/2019); registro histórico de imprensa também para Indra
Geral Caixa: o contrato 7751/2019 com a Plansul figura na execução contratual da Caixa de jul./2022 (objeto truncado no trecho), enquanto registros sindicais (SINTTEL-PR, 2022–2024) e jurisprudência trabalhista confirmam a atuação da Plansul em teleatendimento/telefonistas da Caixa; a Indra aparece em reportagens de imprensa como fornecedora histórica de outsourcing/telesserviços. Vigência em 2026 [NÃO ENCONTRADO].
Plansul (7751/2019): R$ 139,99 milhões (execução em 2022); Indra: R$ 71 milhões (referência histórica de imprensa).
Execução Contratual Caixa (jul./2022)19; SINTTEL-PR (2022–2024)54; Exame / IT Forum55.
Telecomunicações (Voz e Dados)
Contratos corporativos de telecomunicações da Caixa; Oi S.A. (Contratos 0005/2025, 0006/2025, 00013/2025 e 00016/2025)
Geral Caixa: telecomunicações para canais de atendimento e transmissão de dados entre Pontos de Atendimento e Centros de TI (Brasília/SP). Os quatro contratos com a Oi S.A. entraram em processo de rescisão unilateral em set./2026 ([INFERÊNCIA] serviços de telecomunicações/conectividade; objeto exato dos 4 contratos não consta no resumo público).
Contratos de transmissão de dados/telecomunicações com faturamento mensal multimilionário (2022–2024); valores dos 4 contratos Oi/2025 [NÃO ENCONTRADO].
Execução Contratual Caixa (2022–2024)9; DOU/Atlas Público (set./2026)23.
Mensageria Omnicanal
Infobip
Geral Caixa: prestação de serviços de SMS e RCS (suporte a notificações e pesquisas de satisfação dos canais).
R$ 212,6 milhões (contrato assinado em ago./2026).
DOU/Atlas Público (ago./2026)22.
Automação / Chatbot
Fornecedor de Chatbot SaaS (razão social não exibida no trecho)
Geral Caixa: plataforma de chatbot em modalidade SaaS com integrações e serviços técnicos.
Executado em jul./2022 (vigência em 2026 [NÃO ENCONTRADO]).
Execução Contratual Caixa (jul./2022)19.
Infraestrutura Transacional (Mainframe/Nuvem)
IBM Brasil Indústria, Máquinas e Serviços Ltda. (Contratos 8405/2021 e 8165/2021) e Licitação LC 024/2026
Geral Caixa: processamento mainframe IBM, licenciamento MLC, IBM Cloud e software de gerenciamento de rede para plataforma mainframe nos Centros Computacionais da Caixa.
8405/2021: R$ 871,39 milhões; 8165/2021: R$ 849,41 milhões; LC 024/2026 (24 meses, abertura fev./2026).
Execução Contratual Caixa (set./2022)20; Edital LC 024/202638.
Plataforma de URA e Reconhecimento de Voz (NLP)
[NÃO ENCONTRADO EM FONTE PÚBLICA]
Não foi localizado edital ou contrato público da Caixa especificando o fornecedor do motor de URA ou reconhecimento cognitivo de voz do 0800 726 0207.
[NÃO ENCONTRADO EM FONTE PÚBLICA].
Lacuna declarada (demanda pedido LAI).

5. Relações entre Atores (Base para Matriz RACI)
A governança real do atendimento ao Seguro-Desemprego pela URA da Caixa caracteriza-se por acoplamento fraco entre quem formula e habilita a política e quem atende o trabalhador ao telefone. Enquanto a execução (Responsible – R) do atendimento telefônico concentra-se na Caixa e em seus contact centers terceirizados, a autoridade decisória (Accountable – A) sobre elegibilidade, correção de dados trabalhistas e julgamento de recursos pertence integralmente ao MTE e ao CODEFAT (Lei nº 7.998/19904; Resolução CODEFAT nº 957/20225; ETP MTE/PNCP, 20267).

Nos seis macroprocessos críticos abaixo, detalham-se os fluxos de autoridade, execução, consulta e informação, bem como os pontos de atrito institucional (sinalizando com [INFERÊNCIA] as atribuições internas entre áreas da Caixa deduzidas de seu organograma oficial quando não especificadas em ato público):
5.1 Definição das regras de elegibilidade e negócio do benefício
A autoridade decisória (A) recai sobre o Congresso Nacional em nível legal e sobre o CODEFAT em nível infralegal (resoluções como a nº 957/2022 e medidas emergenciais de 20263). A execução técnica (R) compete ao MTE (SPT, DGB e Coordenação-Geral do Seguro-Desemprego), que instrui notas técnicas, minutas de resolução, análises de impacto regulatório e normativos operacionais (Nota Técnica SEI nº 727/2026/MTE60). São consultados (C) as bancadas dos trabalhadores e empregadores no CODEFAT (que também deliberam em colegiado), a Dataprev (exequibilidade sistêmica de cruzamentos cadastrais) e a Caixa (VIMAR) (exequibilidade operacional de calendários e pagamentos emergenciais)1. São informados (I) a CEACR e os contact centers, a Rede SINE/SRTEs, os cidadãos e os órgãos de controle (TCU/CGU). O ponto de atrito reside na defasagem potencial entre a aprovação célere de regras extraordinárias — como parcelas extras por calamidade pública em março de 20261 — e a atualização sincronizada dos roteiros na ponta telefônica.
5.2 Desenho e atualização da árvore e do fluxo da URA
[INFERÊNCIA] A decisão e aprovação (A) cabem internamente à Caixa Econômica Federal (VIMAR e VITEC), visto que o trecho público do ETP MTE–Caixa de 2026 não prevê aprovação prévia do MTE sobre a árvore de menus do 0800 726 02077. A execução (R) envolve a VITEC (DESOL e DESER), a CEACR e os fornecedores de tecnologia da URA e telecomunicações [INFERÊNCIA], responsáveis pela manutenção de menus, gravações e regras de roteamento9. Atuam como consultados (C) o MTE (DGB) — quando mudanças normativas ou calendários emergenciais exigem ajuste nas mensagens informativas — e as áreas de Ouvidoria, Riscos (VICOR) e Privacidade (DPO) para conformidade com o Decreto do SAC e a LGPD [INFERÊNCIA]. São informados (I) as empresas terceirizadas de contact center (que recebem scripts atualizados) e os cidadãos. Configura-se aqui a Fragmentação Crítica 1: o desenho da URA obedece à lógica bancária corporativa de retenção automatizada sem SLAs de experiência vocal contratualizados pelo MTE no ETP público de 20267.
5.3 Operação diária do atendimento telefônico e transbordo humano
A gestão operacional decisória (A) compete à Caixa Econômica Federal (CEACR e diretoria de canais)9. A execução diária (R) é desempenhada pelas empresas terceirizadas de contact center (atendimento humano receptivo e tratamento de ocorrências multisites), pela plataforma de URA, pelas operadoras de telecomunicações e pela IBM Brasil / TI Caixa (disponibilidade de mainframe e consultas em tempo real)9. Em falhas sistêmicas de aplicativos ou contas digitais, consultam-se (C) as equipes técnicas de suporte da Caixa (N2 / VITEC) [INFERÊNCIA]. Ficam informados (I) o cidadão (protocolo/status), os sindicatos de teleatendimento (acompanhamento de jornada/NR-17) e o SAC/Ouvidoria em caso de escalonamento. O atrito operacional decorre tanto da limitação horária do atendimento humano (ausente à noite e aos domingos27) quanto da vulnerabilidade na cadeia de infraestrutura — ilustrada pela instauração de rescisão unilateral de quatro contratos com a Oi S.A. em setembro de 202623.
5.4 Tratamento de exceções, divergências cadastrais e recursos administrativos
Para mérito do benefício, a autoridade decisória (A) pertence exclusivamente ao MTE (Secretaria de Trabalho / SPT), que julga recursos administrativos em única instância (Resolução CODEFAT nº 957/2022, art. 28) e regulamenta a contestação de não recebimento de parcelas (art. 20)5; a Caixa decide apenas sobre exceções estritamente bancárias (erro de crédito ou trava em conta digital). A execução (R) divide-se entre MTE / SRTEs / SINE (recepção e análise de recursos), Dataprev (reprocessamento cadastral no CNIS e sistemas do MTE), Empregadores (retificação no eSocial/Empregador Web) e Agências da Caixa (correção de cadastro bancário ou regularização da Poupança Social Digital)5. A Caixa (agente pagador) é consultada (C) para apresentar comprovantes eletrônicos de pagamento (guardados por 5 anos) ou informar devolução de parcelas após 67 dias5. São informados (I) o cidadão (notificado no gov.br e na CTPS Digital, presumindo-se válida a notificação após 5 dias5) e a CEACR / contact center. Esta é a Fragmentação Crítica 2 (epicentro do "efeito pingue-pongue"): o art. 27 da Resolução CODEFAT nº 957/2022 veda a análise de mérito de recursos baseados em fatos não registrados nas bases consultadas, exigindo correção prévia nas fontes5; na URA da Caixa, o operador não possui permissão para corrigir vínculos, desbloquear parcelas ou receber recursos, remetendo o cidadão ao MTE (158, CTPS Digital ou SINE), enquanto o MTE não resolve bloqueios internos do Caixa Tem ou da Poupança Social Digital5.
5.5 Gestão contratual, pagamento de tarifas/remuneração e fiscalização de SLAs
No contrato principal do Seguro-Desemprego, decidem e aprovam (A) o MTE (como contratante) e o CODEFAT (orçamento do FAT e diretrizes de remuneração)4; já na cadeia subjacente de terceirização de contact center e TI, a autoridade contratante (A) é a Caixa (CECOT/GECOT e vice-presidências)21. Executam (R) o MTE (DGB e Coordenação-Geral de Recursos do FAT) — no repasse financeiro D-3 úteis e na fiscalização contratual — e a Caixa (VIMAR e áreas financeiras) — na apuração mensal de DSDs pagos, no envio dos extratos das contas-suprimento até o primeiro decêndio e no recolhimento da remuneração SELIC5. Atuam como consultados (C) a consultoria jurídica/AGU (nos processos de contratação do MTE) e a CEACR (na fiscalização técnica dos contratos de telesserviços da Caixa). São informados (I) o CODEFAT, o TCU, a CGU e o Tesouro Nacional / SIAFI. Instala-se aqui a Fragmentação Crítica 3: o MTE fiscaliza o pagamento de DSDs e a remuneração SELIC, enquanto a qualidade operacional dos subcontratos de telesserviços e telecomunicações é fiscalizada isoladamente pela Caixa7.
5.6 Auditoria, ouvidoria e tratamento de reclamações
A autoridade decisória (A) reparte-se entre TCU (controle externo), CGU (controle interno), ANPD (proteção de dados), Banco Central / SENACON (regulação de ouvidorias e SAC) e as Ouvidorias da Caixa e do MTE em última instância interna8. Executam (R) a Ouvidoria da Caixa (prazo regulamentar de até 10 dias úteis, com 69% das demandas respondidas em até 5 dias úteis no 1º sem./202440), o SAC Caixa (0800 726 0101), a Ouvidoria do MTE (Fala.BR), os DPOs e as auditorias internas. São consultados (C) as áreas operacionais da Caixa (CEACR, VITEC, Agências), o MTE (DGB) e a Dataprev, que fornecem logs e subsídios técnicos. Ficam informados (I) o cidadão, o Conselho de Administração da Caixa, o CODEFAT e a sociedade (via relatórios semestrais de ouvidoria, Consumidor.gov.br e rankings do BCB40). O atrito institucional decorre da cisão entre dois sistemas de escalonamento não integrados: o circuito bancário-consumerista (SAC Caixa -> Ouvidoria Caixa -> BCB/PROCON/Consumidor.gov.br) e o circuito da Administração Pública Federal (Alô Trabalho 158 -> Ouvidoria MTE / Fala.BR / CGU)40.
6. Pontos de Falha, Atrito e Demanda de Falha (Failure Demand)
Em Service Design, a demanda de falha (failure demand) designa os contatos gerados pela incapacidade do serviço de resolver a demanda no primeiro atendimento ou de ofertar informação íntegra e compreensível. No atendimento telefônico do Seguro-Desemprego pela Caixa, a triangulação entre relatórios oficiais de ouvidoria, registros regulatórios, imprensa qualificada e relatos públicos de usuários revela cinco vetores recorrentes de atrito.
Em nível macroestrutural, os indicadores oficiais do Relatório Institucional da Ouvidoria da Caixa (1º Semestre de 2024) expõem uma pressão clara de transbordamento para canais externos de reclamação (ressalva obrigatória de escopo: estatísticas referentes à totalidade dos produtos e serviços da Caixa, sem desagregação pública exclusiva para o Seguro-Desemprego)40.

Enquanto o total de ocorrências acolhidas no SAC (129.110 registros) e na Ouvidoria da Caixa caiu 11% no 1º semestre de 2024 frente ao mesmo período de 2023, o escalonamento externo avançou em todas as frentes regulatórias e de defesa do consumidor: +12% no Consumidor.gov.br, +11% no Banco Central (de 28.194 para 31.344 reclamações) e +10% nos PROCONs, diante de um crescimento de apenas 3% na base total de clientes (Relatório Institucional da Ouvidoria Caixa, 1º sem./202440). No recorte específico do Seguro-Desemprego e das centrais telefônicas de benefícios sociais, os cinco gargalos centrais são detalhados a seguir.
6.1 Tempo de espera, filas, congestionamento e quedas de ligação
A vulnerabilidade de capacidade telefônica nos picos de pagamento de benefícios sociais encontra registro jornalístico recorrente: no canal 111 da Caixa, relatos persistentes de linha ocupada levaram a própria assessoria de imprensa do banco a admitir a necessidade de ampliação da capacidade de atendimento (R7, matéria atualizada em abr./202451). No âmbito específico do Seguro-Desemprego, relatos públicos de usuários no Reclame Aqui (2024–2025 — usados apenas como evidência qualitativa de atrito) documentam repetidamente "dificuldade de contato com atendimento da Caixa e Ministério do Trabalho" diante de atrasos na liberação de parcelas52. Como os indicadores quantitativos de tempo médio de espera (TME) e taxa de abandono específicos do 0800 726 0207 são [NÃO ENCONTRADO EM FONTE PÚBLICA], não é possível aferir a fila média exata; todavia, o processo de rescisão unilateral de quatro contratos com a Oi S.A. em setembro de 202623 evidencia risco operacional adicional na camada de telecomunicações.
6.2 Loops na árvore de opções e falhas na autenticação
A indisponibilidade pública da árvore oficial de ramais impede auditar estaticamente os loops internos do menu de voz ([NÃO ENCONTRADO EM FONTE PÚBLICA]). Existe, contudo, evidência sistêmica oficial de um foco recorrente de falha na autenticação do trabalhador: o próprio portal unificado de login da Caixa (acessoseguro.sso.caixa.gov.br, segmento CIDADAO01) incorpora mensagem de erro específica para situações em que "sua credencial existe duplicidade de tipo, selecione a correta, sendo CPF ou NIS"42. [INFERÊNCIA] Em uma interação estritamente auditiva como a URA, cidadãos com registros duplicados, sem acesso imediato ao número do NIS/PIS ou com senha cidadão bloqueada após tentativas malsucedidas tendem a sofrer rejeições repetidas na validação automatizada, alimentando ciclos de reconexão e loops de menu.
6.3 Dificuldade de transbordo para atendente humano
Duas barreiras estruturais restringem o acesso ao operador humano. A primeira é a restrição horária: embora o 0800 726 0207 seja divulgado com operação 24 horas, o atendimento humano interrompe-se às 21h nos dias úteis, às 16h aos sábados e não funciona aos domingos (Relatório Ouvidoria Caixa, 1º sem./202031; Plusdin27). A segunda é a assimetria regulatória entre canais: as obrigações mais estritas de acesso direto ao atendente sem exigência prévia de dados e de opções obrigatórias no primeiro menu vinculam juridicamente o SAC (0800 726 0101) (Decreto nº 11.034/2022, substituído pelo Decreto nº 13.135/202613), não se estendendo automaticamente às centrais informativas de benefícios (0800 726 0207 e 111, sendo este último exclusivamente automatizado 24h segundo guias setoriais27). Em relatos de beneficiários no Reclame Aqui (2024–2025), a dificuldade de ultrapassar o autoatendimento telefônico e dos aplicativos desponta como gatilho recorrente de reclamação externa52.
6.4 Efeito pingue-pongue e encaminhamento desnecessário a agências físicas ou SINE
Este vetor representa o núcleo mais dispendioso da failure demand, produzindo retrabalho tanto para o cidadão quanto para o FAT. O primeiro mecanismo é o redirecionamento bancário inesperado para o Caixa Tem: pela regra de priorização do ETP MTE–Caixa (2026) e pelo art. 20 da Resolução CODEFAT nº 957/2022, qualquer inconsistência nos dados bancários informados no requerimento leva a Caixa a localizar outra conta ou abrir automaticamente uma Conta Poupança Social Digital5. Relatos de usuários no Reclame Aqui (2024–2025) mostram trabalhadores que cadastraram sua conta corrente, não receberam na data prevista, acionaram os canais telefônicos e somente então descobriram que o crédito fora direcionado ao Caixa Tem45.
O segundo mecanismo é a impotência cadastral do telefone: como a Caixa não permite corrigir cadastros de benefícios sociais por centrais telefônicas (restringindo a alteração telefônica a cartão de crédito e habitação8) e exige comparecimento físico em agência ou lotérica para validação de senha do Cartão Cidadão ou biometria1, demandas operacionais simples deslocam o cidadão às agências — exatamente o canal que gera maior tarifa unitária ao FAT segundo o ETP de 20267. O terceiro mecanismo é o jogo de empurra entre Caixa e MTE/SINE: diante de retenção por compensação automática (art. 25-A da Lei nº 7.998/19904), atraso na emissão do lote semanal ou indeferimento, o cidadão oscila entre a agência/telefone da Caixa e os canais do MTE (158, SINE e SRTEs)53, agravado pela cobrança de tarifa em ligações de celular ao 15833.
6.5 Descompasso entre URA, aplicativos da Caixa e Carteira de Trabalho Digital
A jornada sofre com a sobreposição de múltiplas interfaces digitais não unificadas: do lado da Caixa, coexistem redirecionamentos para o App CAIXA Trabalhador, App Benefícios Sociais CAIXA, App CAIXA Tem, Novo App CAIXA e Portal Cidadão (cidadao.caixa.gov.br), além dos telefones 0800 726 0207 e 1111; do lado do MTE, operam o Portal gov.br / Emprega Brasil, o App Carteira de Trabalho Digital e o App SINE Fácil5.
[INFERÊNCIA] Como a integração entre o MTE/Dataprev e a Caixa ocorre por envio semanal em lotes de DSD com validade iniciada apenas na terça-feira subsequente (ETP MTE/PNCP, 20267; Resolução CODEFAT nº 957/2022, art. 655), forma-se uma janela temporal de assincronia (latência de lote): o trabalhador visualiza a habilitação deferida na Carteira de Trabalho Digital antes que o lote semanal seja processado no mainframe da Caixa e refletido na URA 0800 726 0207 ou nos aplicativos bancários. Essa latência — somada à presunção automática de ciência em 5 dias nas notificações digitais do gov.br/CTPS Digital5 — induz chamadas repetitivas à URA motivadas por aparente contradição entre sistemas federais45.
7. Lacunas Declaradas, Limites de Verificabilidade e Referências
7.1 Lacunas declaradas e roteiro de verificação empírica e via LAI
Em conformidade com o protocolo de honestidade epistêmica, registram-se abaixo os elementos técnicos, operacionais e contratuais que constituem [NÃO ENCONTRADO EM FONTE PÚBLICA] e os procedimentos necessários para obtê-los na etapa subsequente de auditoria:
Árvore completa e atualizada de opções numéricas e comandos de voz da URA do 0800 726 0207 (bem como eventual adoção de URA cognitiva/NLP ou biometria vocal): ausente em manuais abertos da Caixa. Obtenção recomendada: teste empírico direto (discagens controladas em dias úteis, sábados e período noturno/domingo, registrando integralmente o fluxo de menus) somado a pedido via Lei de Acesso à Informação (LAI) à Caixa (Fala.BR).
Critérios internos de roteamento, estratificação N1/N2 e matriz de alçada dos operadores terceirizados na fila do Seguro-Desemprego: restritos a normativos internos da CEACR sem publicação aberta. Obtenção recomendada: pedido via LAI à Caixa solicitando os roteiros operacionais padrão (com eventual tarjamento de parâmetros de segurança) e os limites de alçada do 0800 726 0207.
Identificação nominal dos fornecedores do motor de URA, do gravador digital, da operadora detentora do tráfego do 0800 726 0207 e da(s) empresa(s) de contact center alocada(s) à fila do Seguro-Desemprego em 2026: os registros públicos confirmam a terceirização corporativa geral da Caixa (CEACR, Edital CECOT 186/2026, histórico Plansul/Indra, IBM, Infobip, Oi S.A.), sem discriminar a alocação por serviço ou linha 0800. Obtenção recomendada: pedido via LAI à Caixa requerendo a lista de contratos vigentes em 2026 vinculados à CEACR e à sustentação tecnológica do 0800 726 0207 (número, CNPJ, objeto e vigência).
Planilha de valores unitários por DSD pago (por canal eletrônico vs. presencial), íntegra do contrato MTE–Caixa vigente desde 05/04/2026, eventuais anexos de SLAs telefônicos e cláusulas contratuais de LGPD: o trecho público do ETP 2026 no PNCP não traz preços unitários, cláusulas expressas de LGPD nem metas de atendimento telefônico. Obtenção recomendada: pedido via LAI ao MTE solicitando a íntegra do Termo de Contrato celebrado com a Caixa em 2026 para o Seguro-Desemprego, aditivos e relatórios de fiscalização.
Indicadores operacionais desagregados do 0800 726 0207 para o Seguro-Desemprego (volumetria mensal, retenção na URA, TME, TMA, taxa de abandono e reclamações específicas no SAC/Ouvidoria/Consumidor.gov.br): o Relatório Institucional da Ouvidoria da Caixa (1º sem./2024) divulga dados agregados de todo o banco, sem recorte público exclusivo do Seguro-Desemprego por canal telefônico. Obtenção recomendada: pedido via LAI à Caixa (série 2023–2026 de KPIs do 0800 726 0207 filtrados pelo tema Seguro-Desemprego) e extração dos microdados abertos do Consumidor.gov.br.
Nome completo do Encarregado (DPO) titular da Caixa Econômica Federal matriz em 2026, íntegra da matriz de responsabilidade LGPD entre MTE, Caixa e Dataprev, e horário revisado exato da Central 158 (pós-mar./2024) e do 0800 726 2492: apenas o canal institucional encarregado.lgpd@caixa.gov.br e o DPO da subsidiária Caixa Cartões foram confirmados; o anúncio de março de 2024 sobre novo horário da Central 158 não exibiu a grade completa no trecho disponível. Obtenção recomendada: consulta formal via LAI à Caixa e ao MTE.
Texto integral do Decreto nº 13.135/2026 (novo Decreto do SAC) e eventuais relatórios de auditoria operacional do TCU ou CGU focados especificamente na URA do Seguro-Desemprego (2022–2026): os achados públicos recuperados tratam de controles financeiros do FAT e prevenção de pagamentos indevidos, sem auditoria pública dedicada à URA. Obtenção recomendada: consulta direta ao portal da legislação do Planalto, pesquisa avançada no Conecta-TCU e pedido LAI à CGU/SFC.
7.2 Referências Bibliográficas e Documentais
[Legislação] BRASIL. Lei nº 7.998, de 11 de janeiro de 1990. Regula o Programa do Seguro-Desemprego, o Abono Salarial, institui o Fundo de Amparo ao Trabalhador (FAT), e dá outras providências (texto compilado com alterações até 2025). Presidência da República / Casa Civil. Disponível em: https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm3.
[Legislação] BRASIL. Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT). Resolução CODEFAT nº 957, de 21 de setembro de 2022 (atualizada até a Resolução CODEFAT/MTE nº 1.043, de 26 de agosto de 2026). Dispõe sobre os procedimentos relativos à concessão do Seguro-Desemprego e designa a Caixa Econômica Federal como agente pagador. LegisWeb / CODEFAT, 2022–2026. Disponível em: https://www.legisweb.com.br/legislacao/?legislacao=4365955.
[Legislação] BRASIL. Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT). Resolução CODEFAT nº 754, de 26 de agosto de 2015. Regulamenta procedimentos do Seguro-Desemprego para empregados domésticos (normativo histórico precedente à consolidação de 2022). Portal eSocial / Gov.br, 2015. Disponível em: https://www.gov.br/esocial/pt-br/centrais-de-conteudo/legislacao/empresas/resolucao-codefat-no-754-de-26-08.201593.
[Legislação] BRASIL. Presidência da República. Decreto nº 11.034, de 5 de abril de 2022 (revogado pelo Decreto nº 13.135, de 2026). Regulamenta a Lei nº 8.078/1990 (CDC) para estabelecer diretrizes e normas sobre o Serviço de Atendimento ao Consumidor – SAC. Planalto, 2022/2026. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/decreto/d11034.htm13.
[Legislação] BRASIL. Ministério da Justiça e Segurança Pública (MJSP). Novo Decreto do SAC amplia proteção ao consumidor e estabelece regras de atendimento (revogação do Decreto nº 11.034/2022). Gov.br, 2026. Disponível em: https://www.gov.br/mj/pt-br/assuntos/noticias/novo-decreto-do-sac-amplia-protecao-ao-consumidor-e-estabelece-regras-de-atendimento68.
[Legislação] BRASIL. Conselho Monetário Nacional (CMN) / Banco Central do Brasil. Resolução CMN nº 4.860, de 23 de outubro de 2020 (atualizada em 1º/11/2024 pelas Resoluções CMN nº 5.117/2024 e nº 5.182/2024). Dispõe sobre a constituição e o funcionamento de componente organizacional de ouvidoria pelas instituições autorizadas pelo BCB. Banco Central do Brasil, 2020–2024. Disponível em: https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?tipo=Resolu%C3%A7%C3%A3o%20CMN&numero=486012.
[Controle e Contratação] BRASIL. Ministério do Trabalho e Emprego (MTE) / Fundo de Amparo ao Trabalhador. Estudo Técnico Preliminar (ETP) – Contratação da Caixa Econômica Federal para prestação dos serviços de pagamento dos recursos do FAT aos beneficiários do Programa do Seguro-Desemprego (vigência inicial de 5 anos a partir de 05/04/2026). Portal Nacional de Contratações Públicas (PNCP), compra nº 7/2026 (órgão CNPJ 23.612.685/0001-22), 2026. Disponível em: https://pncp.gov.br/pncp-api/v1/orgaos/23612685000122/compras/2026/7/arquivos/37.
[Controle e Contratação] BRASIL. Ministério do Trabalho e Emprego (MTE) / Secretaria de Proteção ao Trabalhador / Departamento de Gestão de Benefícios. Nota Técnica SEI nº 727/2026/MTE (estrutura organizacional SPT/DGB/CG Seguro-Desemprego e medidas emergenciais). Portal FAT, 26 fev. 2026. Disponível em: https://portalfat.trabalho.gov.br/wp-content/uploads/2026/03/SEI_7942380_Nota_Tecnica_727-DGB.pdf60.
[Controle e Contratação] BRASIL. Ministério do Trabalho e Emprego (MTE) / Fundo de Amparo ao Trabalhador (FAT). Relatório de Gestão do FAT – Exercício 2024 (composição tripartite do CODEFAT, normativos TCU e Acórdão nº 978/2018-TCU-Plenário). Portal FAT, abr. 2025. Disponível em: https://portalfat.mte.gov.br/wp-content/uploads/2025/04/Relatorio-de-Gestao-do-FAT-2024.pdf15.
[Controle e Contratação] BRASIL. Ministério do Trabalho e Emprego (MTE). Demonstrações Contábeis e Notas Explicativas – Fundo de Amparo ao Trabalhador (Órgão 38901 / UO 40.901) – 2º e 3º Trimestres de 2026. Gov.br, 2026. Disponíveis em: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/demonstracoes-contabeis/nota-explicativa-fat-orgao-38901-2026-2t.pdf e https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/demonstracoes-contabeis/nota-explicativa-fat-orgao-38901-2026-3t.pdf14.
[Controle e Contratação] BRASIL. Controladoria-Geral da União (CGU). Relatório de Gestão CGU – Ano-Base 2019 (atuação sobre 165 mil parcelas de Seguro-Desemprego potencialmente indevidas). Repositório CGU, 2020. Disponível em: https://repositorio.cgu.gov.br/bitstream/1/45915/8/1_Relatorio_de_Gestao_CGU_ano_base_2019.pdf71.
[Controle e Contratação] BRASIL. Controladoria-Geral da União (CGU). Auditoria Anual de Contas – FAT (2021/2022) e Relatório de Auditoria nº 175633 (exercício 2005). Base de Conhecimento CGU / Portal FAT. Disponíveis em: https://basedeconhecimento.cgu.gov.br/bitstreams/cdef9995-97df-4126-8426-1942e5b783f5/download e https://portalfat.trabalho.gov.br/wp-content/uploads/2022/10/1.1.-Relatorio_Auditoria.pdf72.
[Controle e Contratação] BRASIL. Controladoria-Geral da União (CGU) / CAIXA. Relatório de Auditoria Anual de Contas da Caixa Econômica Federal – Exercício 2013 (precedente histórico sobre remuneração da Caixa em Contratos de Repasse – recomendação TCU de 2007). Caixa, 2014. Disponível em: https://www.caixa.gov.br/Downloads/processos-contas-anuais-2013/relatorio-auditoria-anual-contas.pdf88.
[Controle e Contratação] CAIXA ECONÔMICA FEDERAL. Relatório Institucional da Ouvidoria CAIXA – 1º Semestre de 2024 (e edição histórica 1º Sem./2020). Caixa, 2020–2024. Disponíveis em: https://www.caixa.gov.br/Downloads/caixa-ouvidoria/Relatorio-Institucional-1-Sem-2024.pdf e https://www.caixa.gov.br/Downloads/caixa-ouvidoria/Relatorio_Institucional_1_SEM_2020.pdf31.
[Controle e Contratação] CAIXA ECONÔMICA FEDERAL. Planilhas de Execução Contratual (Julho/2022, Setembro/2022 e Fevereiro/2024 — contratos de telesserviços CEACR/5652-2021/7751-2019 Plansul, telecomunicações, chatbot SaaS e mainframe IBM 8405/2021 e 8165/2021). Transparência Caixa, 2022–2024. Disponíveis em: https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_2022_Julho.xlsx , https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_Setembro_2022.xlsx e https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_fev_2024.xlsx9.
[Controle e Contratação] CAIXA ECONÔMICA FEDERAL (CECOT/BR). Licitação CAIXA nº 024/2026 (software de gerenciamento de rede para plataforma mainframe IBM) e Edital CECOT 186/2026 (prestação de serviços contínuos de teleatendimento, abertura 25/08/2026). Portal Licitações Caixa / Buscar Licitação, 2026. Disponíveis em: https://licitacoes1.caixa.gov.br/sicve-anexo/uploadArquivo?getfile=MjAyNi8yLzQvYjdkM2U0ZWU1NWI2ZTE5ZGZiZTg0Mjk3M2Q2M2Q4MmVfMTc3MDIyMDQyNTQyMS5wZGYtXy1FRElUQUxfTENfMDI0XzIwMjYucGRm e https://buscarlicitacao.com.br/licitacao/df/brasilia/00360305000104-1-000580/2026/edital-no-cecot-186-202621.
[Controle e Contratação] ATLAS PÚBLICO (Indexador DOU). Caixa abre processo de rescisão unilateral de quatro contratos com a Oi (0005/2025, 0006/2025, 00013/2025 e 00016/2025) e Caixa assina contratos para serviços de atendimento e transporte de valores / Infobip (R$ 212,6 mi). Diário Oficial da União via Atlas Público, ago.–set. 2026. Disponíveis em: https://atlaspublico.com.br/noticias/caixa-abre-processo-de-rescisao-unilateral-de-quatro-88295 e https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-8321222.
[Documentação Oficial] CAIXA ECONÔMICA FEDERAL. CAIXA e Governo do Brasil antecipam o pagamento do Abono Salarial e liberam parcelas extras do Seguro-Desemprego (canais oficiais: 0800 726 0207, Portal Cidadão, Caixa Tem e Benefícios Sociais CAIXA). CAIXA Notícias, 10 mar. 2026. Disponível em: https://caixanoticias.caixa.gov.br/Paginas/Not%C3%ADcias/2026/03-MAR%C3%87O/CAIXA-e-Governo-do-Brasil-antecipam-o-pagamento-do-Abono-Salarial-e-liberam-parcelas-extras-do-Seguro-Desemprego-para-ating.aspx1.
[Documentação Oficial] CAIXA ECONÔMICA FEDERAL. Diretoria Executiva e Conselhos (VIMAR, VITEC, Rede de Varejo, VISUC), Privacidade e Proteção de Dados (FAQ LGPD), Aviso de Privacidade e Acesso Seguro Cidadão (SSO). Portal Caixa / RI Caixa, 2025–2026. Disponíveis em: https://ri.caixa.gov.br/conselhos-e-diretoria/ , https://www.caixa.gov.br/sobre-a-caixa/governanca-corporativa/diretoria-executiva/vice-previdencia-tecnologia-e-digital/Paginas/vp-tecnologia-digital.aspx , https://www.caixa.gov.br/privacidade/perguntas-frequentes/Paginas/default.aspx , https://ri.caixa.gov.br/aviso-de-privacidade/ e https://acessoseguro.sso.caixa.gov.br/portal?segmento=CIDADAO018.
[Documentação Oficial] CAIXA SEGURIDADE. Aviso de Privacidade (divulgação do canal encarregado.lgpd@caixa.gov.br da Caixa Econômica Federal). Caixa Seguridade. Disponível em: https://www.caixaseguridade.com.br/Paginas/AvisodePrivacidade.aspx77.
[Documentação Oficial] BRASIL. Ministério do Trabalho e Emprego (MTE). Tratamento de Dados Pessoais (LGPD – Portarias MTE nº 1.966/2025 e nº 1.534/2026), Central Alô Trabalho 158, Saiba como acessar os canais de atendimento do MTE (jul./2026), Novo horário Central 158 (Agência Gov, mar./2024) e Fale Conosco FGTS Digital (canais Caixa para o trabalhador). Gov.br, 2020–2026. Disponíveis em: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais , https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158 , https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/julho/saiba-como-acessar-os-canais-de-atendimento-do-ministerio-do-trabalho-e-emprego , https://agenciagov.ebc.com.br/noticias/202403/central-158-alo-trabalho-tem-novo-horario-de-atendimento e https://www.gov.br/trabalho-e-emprego/pt-br/servicos/empregador/fgtsdigital/fale-conosco16.
[Documentação Oficial] BRASIL. Autoridade Nacional de Proteção de Dados (ANPD). Guia Orientativo para Definições dos Agentes de Tratamento de Dados Pessoais e do Encarregado (2021/2022) e Guia Orientativo: Tratamento de Dados Pessoais pelo Poder Público (2024/2025). Gov.br / ANPD. Disponíveis em: http://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-agentes-de-tratamento-e-encarregado-versao-1-0-defeso-eleitoral.pdf/@@display-file/file e https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_tratamento_de_dados_pessoais_pelo_poder_publico75.
[Documentação Oficial] DATAPREV. Tratamento de Dados Pessoais (Encarregado/DPO e Auditoria TCU sobre LGPD), Revista Dataprev Resultados nº 17 e Artigos Institucionais (CNIS e Seguro-Desemprego). Portal Dataprev, 2023–2026. Disponíveis em: https://www.dataprev.gov.br/acesso-informacao/tratamento-de-dados-pessoais , https://www.dataprev.gov.br/sites/default/files/arquivos/publicacoes/revistadataprevresultados17_v02_finalweb.pdf e https://portal.dataprev.gov.br/acompanhe-dataprev/artigos6.
[Documentação Oficial] ESTADOS (Rede SINE / Órgãos Estaduais de Trabalho). Novos valores do Seguro-Desemprego entram em vigor (2026) (FUNTRAB-MS) e Receber o Seguro-Desemprego (SEDESE-MG). Disponíveis em: https://www.funtrab.ms.gov.br/novos-valores-do-seguro-desemprego-entram-em-vigor/ e https://www.mg.gov.br/servico/receber-o-seguro-desemprego50.
[Sindicatos e Relações de Trabalho] SINTTEL-PR / CONTEC. Notícias sobre Plansul – Telefonistas Contrato Caixa (2022–2024), CCT Teleatendimento 2026 e Minuta ACT CONTEC 2026/2028 CEF. Disponíveis em: https://www.sinttel.com.br/category/noticias/plansul/ , https://www.sinttel.com.br/cct-teleatendimento-2026-negociacoes-avancam-com-foco-em-clausulas-economicas-e-de-assistencia-a-saude/ e https://bancarios.org.br/wp-content/uploads/2026/09/ACT_CONTEC_2026_2028CEF-MINUTA.pdf54.
[Imprensa Qualificada] EXAME / IT FORUM / R7 NOTÍCIAS. Indra fornecerá serviços de atendimento para Caixa Econômica (referência histórica de outsourcing) e Telefone 111 só dá ocupado: como tirar dúvidas sobre o auxílio? (atualizado em abr./2024 — evidência de congestionamento telefônico). Disponíveis em: https://exame.com/negocios/indra-fornecera-servicos-de-atendimento-para-caixa-economica/ , https://itforum.com.br/caixa-economica-federal-fecha-contrato-de-outsourcing-de-r-71-milhoes-com-indra/ e https://noticias.r7.com/prisma/o-que-e-que-eu-faco-sophia/telefone-111-so-da-ocupado-como-tirar-duvidas-sobre-o-auxilio-29062022/51.
[Plataforma de Reclamações — Uso Qualificado para Atritos] RECLAME AQUI (2024–2025). Registros públicos de beneficiários sobre dificuldade de acesso via app e telefones, atraso de parcela, falta de contato simultâneo Caixa/MTE, retenção e direcionamento ao Caixa Tem. Disponíveis em: https://www.reclameaqui.com.br/caixa-economica-federal/dificuldade-de-acesso-ao-seguro-desemprego-via-app-e-telefones-da-caixa-economica_eRmG0uRG6m4NeBWB/ , https://www.reclameaqui.com.br/caixa-economica-federal/atraso-no-pagamento-do-seguro-desemprego-e-dificuldade-de-contato-com-atendimento-da-caixa-e-ministerio-do-trabalho_cdeNhMvLn8Nt28Tq/ , https://www.reclameaqui.com.br/caixa-economica-federal/pagamento-do-seguro-desemprego-direcionado-incorretamente-para-caixa-tem_6CFXd0fdZXvcxz43/ e https://www.reclameaqui.com.br/ministerio-do-trabalho-e-emprego/acusacao-indevida-e-retencao-de-seguro-desemprego-apos-pagamento_vXmwcW6XUmw8AzwS/46.
[Guias Secundários de Apoio — Uso Qualificado] SERASA EXPERIAN / PLUSDIN / PALMEIRA ADVOGADOS. Cartão Cidadão, SAC da Caixa: telefones oficiais e horários e Ouvidoria do banco não respondeu? Veja o prazo e o que fazer (usados apenas como complemento qualificado para práticas operacionais e síntese regulatória). Disponíveis em: https://www.serasaexperian.com.br/carreiras/blog-carreiras/cartao-cidadao/ , https://plusdin.com.br/sac-da-caixa/ e https://palmeiraadvogados.com/blog/ouvidoria-do-banco-nao-respondeu-qual-o-prazo-e-o-que-fazer/27.
Referências citadas
CAIXA e Governo do Brasil antecipam o pagamento do Abono, https://caixanoticias.caixa.gov.br/Paginas/Not%C3%ADcias/2026/03-MAR%C3%87O/CAIXA-e-Governo-do-Brasil-antecipam-o-pagamento-do-Abono-Salarial-e-liberam-parcelas-extras-do-Seguro-Desemprego-para-ating.aspx
Emprego decente e crescimento econômico - Sustentabilidade - Caixa, https://www.caixa.gov.br/sustentabilidade/objetivos-desenvolvimento-sustentavel/emprego-decente-crescimento-economico/Paginas/default.aspx
L7998 - Planalto, https://www.planalto.gov.br/ccivil_03/leis/l7998.htm
L7998compilado - Planalto, https://www.planalto.gov.br/ccivil_03/leis/l7998compilado.htm
Resolução CODEFAT Nº 957 DE 21/09/2022 - Federal - LegisWeb, https://www.legisweb.com.br/legislacao/?legislacao=436595
Artigos | Portal Dataprev, https://portal.dataprev.gov.br/acompanhe-dataprev/artigos
Estudo Técnico Preliminar 2/2026, https://pncp.gov.br/pncp-api/v1/orgaos/23612685000122/compras/2026/7/arquivos/3
Perguntas frequentes sobre LGPD - Caixa, https://www.caixa.gov.br/privacidade/perguntas-frequentes/Paginas/default.aspx
Planilha1 - Caixa, https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_fev_2024.xlsx
Normas de Financiamento Imobiliário CAIXA | PDF | Seguro - Scribd, https://pt.scribd.com/document/583252681/MO43000192
Normas de Financiamento Imobiliário CAIXA | PDF - Scribd, https://pt.scribd.com/document/643272992/MO43000-CONCESSAO-DE-CREDITO-IMOBILIARIO-PESSOA-FISICA-JAN23-pdf
Resolução CMN n° 4.860 de 23/10/2020 - Exibe Normativo, https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?tipo=Resolu%C3%A7%C3%A3o%20CMN&numero=4860
D11034 - Planalto, https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/decreto/d11034.htm
NOTAS EXPLICATIVAS ÀS DEMONSTRAÇÕES CONTÁBEIS, https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/demonstracoes-contabeis/nota-explicativa-fat-orgao-38901-2026-3t.pdf
Relatório de Gestão Exercício 2024, https://portalfat.mte.gov.br/wp-content/uploads/2025/04/Relatorio-de-Gestao-do-FAT-2024.pdf
Fale Conosco — Ministério do Trabalho e Emprego - Portal Gov.br, https://www.gov.br/trabalho-e-emprego/pt-br/servicos/empregador/fgtsdigital/fale-conosco
Saiba como acessar os canais de atendimento do Ministério do, https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/julho/saiba-como-acessar-os-canais-de-atendimento-do-ministerio-do-trabalho-e-emprego
INFRAESTRUTURA NACIONAL DE DADOS - Dataprev, https://www.dataprev.gov.br/sites/default/files/arquivos/publicacoes/revistadataprevresultados17_v02_finalweb.pdf
Planilha2 - Caixa, https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_2022_Julho.xlsx
Setembro2022 - Caixa, https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_Setembro_2022.xlsx
Edital nº CECOT 186/2026 — Brasília/DF - Buscar Licitação, https://buscarlicitacao.com.br/licitacao/df/brasilia/00360305000104-1-000580/2026/edital-no-cecot-186-2026
Caixa assina contratos para serviços de atendimento e transporte, https://atlaspublico.com.br/noticias/caixa-assina-contratos-para-servicos-de-atendimento-e-83212
Caixa abre processo de rescisão unilateral de quatro contratos com, https://atlaspublico.com.br/noticias/caixa-abre-processo-de-rescisao-unilateral-de-quatro-88295
Ações e Programas - Caixa, https://www.caixa.gov.br/acesso-a-informacao/Paginas/acoes-e-programas.aspx
Seguro-Desemprego Telefone: Guia Completo ... - Benefícios Brasil, https://beneficiosbr.com.br/seguro-desemprego-telefone-guia-completo-2026/
Caixa cria 0800 para FGTS, PIS e INSS, https://metalurgicos.org.br/noticias/caixa-cria-0800-para-fgts-pis-e-inss/
SAC da Caixa: telefone, horários e como falar com atendente humano, https://plusdin.com.br/sac-da-caixa/
PR MINISTÉRIO DA FAZENDA - MF CAIXA ECONÔMICA FEDERAL, https://www.caixa.gov.br/Downloads/Caixa-Processo-de-Contas-Anuais-2017/Relatorio_de_Gestao_2017.pdf
Caixa cria 0800 para tirar dúvidas sobre benefícios, como PIS e FGTS, https://stimepa.org.br/caixa-cria-0800-para-tirar-duvidas-sobre-beneficios-como-pis-e-fgts/
Caixa disponibiliza telefone para informar sobre FGTS e seguro, https://www.infomoney.com.br/carreira/caixa-disponibiliza-telefone-para-informar-sobre-fgts-e-seguro-desemprego/
relatório da ouvidoria - Caixa, https://www.caixa.gov.br/Downloads/caixa-ouvidoria/Relatorio_Institucional_1_SEM_2020.pdf
BALANÇO MTE 2023 - Portal Gov.br, https://www.gov.br/trabalho-e-emprego/pt-br/pdfs/balanco-mte-2023-23_04_24.pdf
Central Alô Trabalho 158 - Portal Gov.br, https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158
Central 158 Alô Trabalho tem novo horário de atendimento, https://agenciagov.ebc.com.br/noticias/202403/central-158-alo-trabalho-tem-novo-horario-de-atendimento
Cartão Cidadão: Como solicitar em 2026 e acessar benefícios, https://www.serasaexperian.com.br/carreiras/blog-carreiras/cartao-cidadao/
Bolsa Família começa a ser pago hoje (19) com novo valor. Veja o, https://jornalcontabil.com.br/noticia/bolsa-familia-comeca-a-ser-pago-hoje-19-com-novo-valor-veja-o-calendario/
Como consultar a situação do seu benefício pela Dataprev?, https://blog.bancomercantil.com.br/para-voce/consultar-situacao-dos-beneficios-pela-dataprev/
EDITAL LC 024_2026 - Licitações CAIXA, https://licitacoes1.caixa.gov.br/sicve-anexo/uploadArquivo?getfile=MjAyNi8yLzQvYjdkM2U0ZWU1NWI2ZTE5ZGZiZTg0Mjk3M2Q2M2Q4MmVfMTc3MDIyMDQyNTQyMS5wZGYtXy1FRElUQUxfTENfMDI0XzIwMjYucGRm
Programas da União - Caixa, https://www.caixa.gov.br/programas-da-uniao/Paginas/default.aspx
RELATÓRIO DA OUVIDORIA - Caixa, https://www.caixa.gov.br/Downloads/caixa-ouvidoria/Relatorio-Institucional-1-Sem-2024.pdf
Aviso de Privacidade - RI Caixa, https://ri.caixa.gov.br/aviso-de-privacidade/
PORTAL - Caixa, https://acessoseguro.sso.caixa.gov.br/portal?segmento=CIDADAO01
https://acessoseguro.sso.caixa.gov.br/media/portal/pages/login.html
RELATÓRIO DE SUSTENTABILIDADE - Caixa, https://www.caixa.gov.br/Downloads/caixa-relatorio-sustentabilidade/Relatorio_Sustentabilidade_Caixa_2018.pdf
Atraso no pagamento da primeira parcela do seguro-desemprego, https://www.reclameaqui.com.br/caixa-economica-federal/atraso-no-pagamento-da-primeira-parcela-do-seguro-desemprego_WcxvvMUP-9Lesb5p/
Pagamento do seguro desemprego direcionado incorretamente, https://www.reclameaqui.com.br/caixa-economica-federal/pagamento-do-seguro-desemprego-direcionado-incorretamente-para-caixa-tem_6CFXd0fdZXvcxz43/
Novo App CAIXA – Apps no Google Play, https://play.google.com/store/apps/details?id=br.gov.caixa.superapp&hl=pt_BR
Novo App CAIXA – Apps no Google Play, https://www.caixa.gov.br/novoappcaixa
Retomada do seguro-desemprego 2026: como reativar parcelas!, https://www.pontotel.com.br/retomada-do-seguro-desemprego/
Receber o Seguro-Desemprego - Portal MG, https://www.mg.gov.br/servico/receber-o-seguro-desemprego
Telefone 111 só dá ocupado, como tirar dúvidas sobre o auxílio?, https://noticias.r7.com/prisma/o-que-e-que-eu-faco-sophia/telefone-111-so-da-ocupado-como-tirar-duvidas-sobre-o-auxilio-29062022/
Dificuldade de acesso ao seguro desemprego via app e telefones, https://www.reclameaqui.com.br/caixa-economica-federal/dificuldade-de-acesso-ao-seguro-desemprego-via-app-e-telefones-da-caixa-economica_eRmG0uRG6m4NeBWB/
Atraso no pagamento do seguro desemprego e dificuldade de, https://www.reclameaqui.com.br/caixa-economica-federal/atraso-no-pagamento-do-seguro-desemprego-e-dificuldade-de-contato-com-atendimento-da-caixa-e-ministerio-do-trabalho_cdeNhMvLn8Nt28Tq/
Arquivo de PLANSUL - Sinttel PR, https://www.sinttel.com.br/category/noticias/plansul/
Caixa Econômica Federal fecha contrato de outsourcing de R$ 71, https://itforum.com.br/caixa-economica-federal-fecha-contrato-de-outsourcing-de-r-71-milhoes-com-indra/
Indra fornecerá serviços de atendimento para Caixa Econômica, https://exame.com/negocios/indra-fornecera-servicos-de-atendimento-para-caixa-economica/
Novos valores do Seguro-Desemprego entram em vigor - Funtrab, https://www.funtrab.ms.gov.br/novos-valores-do-seguro-desemprego-entram-em-vigor/
Guia de Serviços prestados pelo Estado da Bahia, https://servicos.ba.gov.br/detalhe/servico/2333
Agências, https://sedet.df.gov.br/agencias
Nota Técnica SEI nº 727/2026/MTE Assunto, https://portalfat.trabalho.gov.br/wp-content/uploads/2026/03/SEI_7942380_Nota_Tecnica_727-DGB.pdf
Diretoria Executiva - Caixa, https://ri.caixa.gov.br/conselhos-e-diretoria/
Rol de responsáveis - Caixa, https://www.caixa.gov.br/Downloads/caixa-governanca/Rol-de-Responsaveis.xlsx
Ata Assembleia Geral Ordinária, de 13 de junho de 2023 - Caixa, https://www.caixa.gov.br/Downloads/caixa-governanca/Ata_Assembleia_Geral_Ordinaria_13_06_2023.pdf
Vice-Presidência Varejo - Diretoria Executiva - Caixa, https://www.caixa.gov.br/sobre-a-caixa/governanca-corporativa/diretoria-executiva/vice-previdencia-varejo/Paginas/default.aspx
Vice-Presidência Sustentabilidade e Cidadania Digital - Caixa, https://www.caixa.gov.br/sobre-a-caixa/governanca-corporativa/diretoria-executiva/vp-sustentabilidade-cidadania-digital/Paginas/default.aspx
Vice-Presidência Tecnologia e Digital | Diretoria CAIXA, https://www.caixa.gov.br/sobre-a-caixa/governanca-corporativa/diretoria-executiva/vice-previdencia-tecnologia-e-digital/Paginas/vp-tecnologia-digital.aspx
Ato que autoriza a Contratação Direta nº 1500/2024, https://pncp.gov.br/app/editais/00360305000104/2024/1126
Novo decreto do SAC amplia proteção ao consumidor e estabelece, https://www.gov.br/mj/pt-br/assuntos/noticias/novo-decreto-do-sac-amplia-protecao-ao-consumidor-e-estabelece-regras-de-atendimento
licitação caixa nº 024/2026 – cecot/br, https://licitacoes1.caixa.gov.br/sicve-anexo/uploadArquivo?getfile=MjAyNi8yLzQvNzgxNDFlZWM0ZTllNWNmZWJmNjVhNDU5YTdhOWVkOTVfMTc3MDIyMDQxNTY5OS5wZGYtXy1UUl9MQzAyNF8yMDI2Xy5wZGY=
Tratamento de dados pessoais | Portal Dataprev, https://www.dataprev.gov.br/acesso-informacao/tratamento-de-dados-pessoais
RELATÓRIO DE GESTÃO - Base de Conhecimento da CGU, https://repositorio.cgu.gov.br/bitstream/1/45915/8/1_Relatorio_de_Gestao_CGU_ano_base_2019.pdf
RELATÓRIO DE GESTÃO - Base de Conhecimento da CGU, https://basedeconhecimento.cgu.gov.br/bitstreams/cdef9995-97df-4126-8426-1942e5b783f5/download
NOTAS EXPLICATIVAS ÀS DEMONSTRAÇÕES CONTÁBEIS, https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/demonstracoes-contabeis/nota-explicativa-fat-orgao-38901-2026-2t.pdf
Tratamento de Dados Pessoais — Ministério do Trabalho e Emprego, https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/tratamento-de-dados-pessoais
Guia orientativo para definições dos agentes de tratamento de, http://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-agentes-de-tratamento-e-encarregado-versao-1-0-defeso-eleitoral.pdf/@@display-file/file
Guia orientativo Tratamento de dados pessoais pelo Poder Público, https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia_orientativo_tratamento_de_dados_pessoais_pelo_poder_publico
Portal Seguridade Aviso de Privacidade, https://www.caixaseguridade.com.br/Paginas/AvisodePrivacidade.aspx
Formas de Acesso — Ministério do Trabalho e Emprego, https://www.gov.br/trabalho-e-emprego/pt-br/canais_atendimento/ouvidoria/ouvidoria/formas-de-acesso
Ouvidoria do Banco Não Respondeu: Qual o Prazo e o Que Fazer?, https://palmeiraadvogados.com/blog/ouvidoria-do-banco-nao-respondeu-qual-o-prazo-e-o-que-fazer/
CCT TELEATENDIMENTO 2026 – NEGOCIAÇÕES AVANÇAM, https://www.sinttel.com.br/cct-teleatendimento-2026-negociacoes-avancam-com-foco-em-clausulas-economicas-e-de-assistencia-a-saude/
Acordo Coletivo AEC 2023/2024 | PDF | Hora extra | Sindicato - Scribd, https://pt.scribd.com/document/700975842/ACT-2023-2024-AEC-CENTRO-DE-CONTATOS-SA
acordo coletivo de trabalho contec - 2026/2028 caixa econômica, https://bancarios.org.br/wp-content/uploads/2026/09/ACT_CONTEC_2026_2028CEF-MINUTA.pdf
Guia: Definições dos Agentes de Tratamento de Dados Pessoais e, https://baptistaluz.com.br/guia-definicoes-dos-agentes-de-tratamento-de-dados-pessoais-e-do-encarregado/
ANPD disponibiliza versão 2.0 do Guia dos Agentes de Tratamento, https://www.ibijus.com/blog/998-anpd-disponibiliza-versao-2-0-do-guia-dos-agentes-de-tratamento
Aviso de Privacidade - Caixa Cartões, https://www.caixacartoes.caixa.gov.br/aviso-de-privacidade/
textos para discussão - BNDES, https://web.bndes.gov.br/bib/jspui/bitstream/1408/24105/1/PRFol216044_TD%20158_FAT_a.pdf
RELATÓRIO DE AVALIAÇÃO, https://portalfat.trabalho.gov.br/wp-content/uploads/2022/10/1.1.-Relatorio_Auditoria.pdf
Unidade Auditada: CAIXA ECONÔMICA FEDERAL Exercício: 2013, https://www.caixa.gov.br/Downloads/processos-contas-anuais-2013/relatorio-auditoria-anual-contas.pdf
2021 - Caixa, https://www.caixa.gov.br/Downloads/caixa-documentacao-basica-21/Execucao_Contratual_2021.xlsx
Pagamento da parcela do seguro desemprego não creditado na, https://www.reclameaqui.com.br/caixa-economica-federal/pagamento-da-parcela-do-seguro-desemprego-nao-creditado-na-data-prevista_4p6ZoEDhNtVLBv2I/
Acusação indevida e retenção de seguro-desemprego após, https://www.reclameaqui.com.br/ministerio-do-trabalho-e-emprego/acusacao-indevida-e-retencao-de-seguro-desemprego-apos-pagamento_vXmwcW6XUmw8AzwS/
Seguro-desemprego: quem tem direito e como pedir - G1, https://g1.globo.com/trabalho-e-carreira/noticia/2021/11/24/seguro-desemprego-quem-tem-direito-e-como-pedir.ghtml
RESOLUÇÃO CODEFAT Nº 754 DE 26.08.2015 — eSocial, https://www.gov.br/esocial/pt-br/centrais-de-conteudo/legislacao/empresas/resolucao-codefat-no-754-de-26-08.2015
