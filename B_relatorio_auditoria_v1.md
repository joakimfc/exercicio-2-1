# Auditoria da v1: Ecossistema de atores do Seguro-Desemprego na URA da Caixa

**Auditor:** Claude (Anthropic), um modelo diferente do assistente 1 (Gemini).
**Escopo e limites da auditoria:**
- Li o relatório inteiro.
- Não abri as URLs citadas nem pude confirmar eventos de 2026 (decreto, rescisão da Oi, contrato da Infobip, ETP). Por isso cada falha vem com a base da afirmação. Fica marcado **[T]** quando é verificável no próprio texto do relatório e **[E]** quando depende de conhecimento externo, que deve ser conferido na fonte.
- Severidade: **P0** é grave (invalida uma conclusão ou ator central), **P1** é relevante e **P2** é menor.

**Resumo:** 19 falhas (2 P0, 14 P1, 3 P2). O relatório é honesto ao marcar `[NÃO ENCONTRADO]` e `[INFERÊNCIA]`, mas descumpre esse protocolo em pontos centrais, como a alçada dos operadores, quem opera a URA, o papel da VIMAR e o decreto do SAC.

---

## A. Erros factuais e contradições internas

**F1 (P0, [T]) Contradição sobre a alçada dos operadores.**
- Trechos: a abertura afirma que a URA "não detém alçada operacional nem acesso de escrita para habilitar benefícios". A seção 5.4 diz: "na URA da Caixa, o operador não possui permissão para corrigir vínculos, desbloquear parcelas ou receber recursos".
- Problema: a seção 2.4 declara que "os limites internos de alçada sistêmica dos operadores são [NÃO ENCONTRADO EM FONTE PÚBLICA]". Se os limites não foram encontrados, a seção 5.4 não pode afirmá-los como fato. As fontes citadas (Resolução 957, ETP, FAQ LGPD) tratam de competências do MTE e da Caixa como instituições, não de permissões de sistema. A tese central do "pingue-pongue" (6.4) depende disso. Deveria estar marcado como `[INFERÊNCIA]`.

**F2 (P1, [T]) Horário do atendimento humano: o relatório se contradiz.**
- Trechos: a seção 2.1 admite que "o horário exato de sábado provém de guia secundário, já que o trecho oficial de 2020 corta após 'e aos sábados'". A seção 6.3 afirma sem ressalva que o atendimento humano "interrompe-se às 21h nos dias úteis, às 16h aos sábados e não funciona aos domingos", citando o relatório de 2020 e o Plusdin.
- Problema: nenhuma fonte citada diz que "não funciona aos domingos". O Plusdin citado (nota 27) é a página "SAC da Caixa: telefone, horários…", ou seja, trata do SAC, não do 0800 726 0207. Uma fonte de 2020 sustenta uma afirmação sobre 2026. A seção 5.3 repete "ausente à noite e aos domingos".

**F3 (P2, [T]) Número de telefone errado.** Na seção 6.5, "além dos telefones 0800 726 0207 e **1111**". Em todo o resto do relatório o canal é o 111.

**F4 (P1, [T]) Citações de artigos inconsistentes e ambíguas.**
- O mesmo "art. 20" da Resolução CODEFAT 957 aparece sustentando assuntos distintos:
  - guarda de comprovantes por 5 anos (4.1: "arts. 20 e 64…");
  - contestação de não recebimento de parcelas (5.4: "(art. 20)");
  - redirecionamento para a Poupança Social Digital (6.4: "pelo art. 20 da Resolução…");
  - procedimento administrativo de contestação (2.4: "art. 205").
- É improvável que um único artigo cubra os três assuntos, então ao menos uma citação está errada.
- As notas de rodapé estão coladas ao número do artigo ("arts. 64–655", "art. 205", "art. 204", "art. 183"). O leitor não distingue "art. 65 + nota 5" de "art. 655". Isso impede a verificação, e não é só formatação.

**F5 (P2, [E] e [T]) Dois pontos a conferir.**
- A Resolução CMN 4.860 é descrita com "prazo máximo de resposta de 10 dias úteis" e "gravação obrigatória das ligações". Verifique se o prazo é prorrogável e se a gravação consta nessa norma.
- Na seção 6, "o total de ocorrências acolhidas no SAC (129.110 registros) e na Ouvidoria" não deixa claro a que canal o número se refere.

## B. Atribuições incorretas e fontes inadequadas

**F6 (P0, [T]) "Manual MO 43000" não trata de telesserviços.**
- Trechos: na introdução e no Ator 2, o "Manual MO 43000, 2022–2023 (nota 10)" é citado para sustentar a gestão da CEACR sobre roteiros, ocorrências e supervisão de contact center.
- Problema: a própria lista de referências identifica a nota 10 como "Normas de Financiamento Imobiliário CAIXA… MO43000-CONCESSAO-DE-CREDITO-IMOBILIARIO-PESSOA-FISICA", um documento de crédito imobiliário hospedado no Scribd. Ele não sustenta nada sobre a operação da CEACR. O Ator 2 fica apoiado só na planilha de execução contratual.

**F7 (P1, [T]) FAQ de LGPD generalizado para "benefícios sociais".**
- Trechos: na seção 2.3, a "correção cadastral por centrais telefônicas se limita aos produtos cartão de crédito e habitação". Na 6.4 isso vira "a Caixa não permite corrigir cadastros de benefícios sociais por centrais telefônicas".
- Problema: a fonte é um FAQ sobre o exercício de direitos de titular da LGPD, não sobre as regras de cadastro do Seguro-Desemprego ou do Cartão Cidadão. A extrapolação não tem suporte.

**F8 (P1, [T]) Evidência de congestionamento é de outro serviço e outra data.**
- Trechos: na seção 6.1, "no canal 111… (R7, matéria atualizada em abr./2024)".
- Problema: a referência é "Telefone 111 só dá ocupado: como tirar dúvidas sobre o **auxílio**?". O 111 é, segundo o próprio relatório, o canal do Bolsa Família e do Auxílio, não do Seguro-Desemprego nem do 0800 726 0207. A URL traz a data 29/06/2022, que não bate com "atualizada em abr./2024". O fato usado para sustentar a tese de capacidade da URA do Seguro-Desemprego não é sobre ela.

**F9 (P1, [T]) Infobip e Oi usadas como evidência sem relação demonstrada.**
- Infobip: o relatório atribui "R$ 212,6 milhões para mensageria SMS e RCS". O título da fonte (nota 22) é "Caixa assina contratos para serviços de **atendimento e transporte de valores**", no plural, com vários contratos. Não está claro que o valor seja só da Infobip, nem que tenha relação com o Seguro-Desemprego.
- Oi: a tabela 4.4 reconhece que o "objeto exato dos 4 contratos não consta no resumo público". Mesmo assim, a 5.3 usa a rescisão como ilustração de vulnerabilidade da cadeia e a 6.1 diz que ela "evidencia risco operacional adicional na camada de telecomunicações". O relatório não demonstra que os contratos sustentam o 0800 726 0207.

**F10 (P1, [T]) Fornecedores de contact center sustentados por evidência frágil.**
- Plansul: o relatório diz que o contrato 7751/2019 aparece na execução contratual com "objeto truncado no trecho". O que sustenta a atuação em teleatendimento é uma notícia sindical sobre "**Telefonistas** Contrato Caixa". Telefonista de central não é operador receptivo de 0800.
- Indra: é "referência histórica de imprensa", sem data. Ainda assim figura no Ator 3 como "histórico Plansul/Indra".
- Ator 25: o grau "Médio-Alto" se apoia em uma **minuta** de ACT e num "ACT AeC 2023/2024", hospedado no Scribd. Nada mostra que a AeC atenda a Caixa.

## C. Lacunas de evidência e inferências mal-suportadas

**F11 (P1, [T]) ETP tratado como se fosse o contrato.**
- Trecho: o ETP "**fixa** regime de empreitada por preço unitário, vedação de cobrança… e estrutura tarifária escalonada".
- Problema: um Estudo Técnico Preliminar é documento de planejamento. A íntegra do contrato é listada como lacuna. As cláusulas deveriam estar como "o ETP prevê" ou "propõe". A identificação também é inconsistente: "compra nº 7/2026" na seção 7.2 e "Estudo Técnico Preliminar 2/2026" na lista numerada.

**F12 (P1, [T]) Quem opera o quê aparece como fato, sem a marca `[INFERÊNCIA]`.**
- A seção 4.4 diz: "Não foram encontrados contratos públicos exclusivos de URA ou contact center voltados unicamente ao Seguro-Desemprego", e a H4 é só "Confirmada parcialmente". A 5.3 diz sem ressalva que "A execução diária (R) é desempenhada pelas empresas terceirizadas de contact center".
- O Ator 11 (VIMAR) diz que "Entra na pactuação contratual… sai na prestação de contas mensal", com fontes que são organogramas e ata (RI Caixa, Rol de Responsáveis, Ata AGO 2023). A H2 diz que "agente operador" é terminologia do **FGTS**. Atribuir ao Seguro-Desemprego a VP "Agente Operador" é inferência, mas só a seção 5.2 leva a marca. Os Atores 11 e 12 aparecem com grau de evidência "Alto".

**F13 (P1, [T]) Obrigações do SAC baseadas em decreto cujo texto não foi lido.**
- Trechos: o Decreto 11.034/2022 é "revogado pelo Decreto 13.135/2026", cujo texto integral está `[NÃO ENCONTRADO]`. O detalhamento das obrigações vem de "síntese jurídica" e de nota do MJSP, e a tabela mantém o SAC como "24h/7d (exigência do Decreto do SAC)". A 6.3 conclui que as regras não se estendem "automaticamente às centrais informativas", só com guias de terceiros.
- Problema: não há análise jurídica de aplicabilidade. Cita-se uma norma revogada para a obrigação atual e se tira uma conclusão de alcance sem fonte.

**F14 (P1, [T]) Conclusões sobre failure demand sem dados.**
- Trechos: a seção 6.4 afirma que este vetor é "o **núcleo mais dispendioso** da failure demand". A 2.5 diz que relatos "documentam abandono". A 6.4 diz que "relatos… mostram trabalhadores que cadastraram sua conta corrente…".
- Problema: o próprio relatório declara volumetria, TME, taxa de abandono e custo como `[NÃO ENCONTRADO]`. Não há como ranquear vetores por custo. A plataforma de reclamações documenta queixas, não taxa de abandono. As evidências citadas são poucas páginas de Reclame Aqui, e o plural "relatos" vem de uma ou duas delas.

**F15 (P2, [T]) Evidência fraca para o que se diz dela.**
- Na seção 6.2, a mensagem de erro do portal de login (SSO) é chamada de "foco **recorrente** de falha" e usada para inferir loops na URA. Uma mensagem estática de outro canal não mostra recorrência nem comportamento da URA.
- Na 2.1, a inferência de que desempregados são "majoritariamente conectados por telefonia móvel pré-paga" não tem fonte.

**F16 (P1, [T]) Escopo temporal e tipo de fonte contradizem o que o relatório declara.**
- Trecho: "pesquisa documental em fontes primárias (2022–2026)".
- Problema: o relatório usa CGU 2005 e 2013, Relatório de Gestão Caixa 2017, Sustentabilidade 2018, CGU 2019, Ouvidoria 2020 e R7 2022. Há muito material de fontes secundárias: LegisWeb, Scribd, Atlas Público, buscarlicitacao.com.br, Pontotel, Plusdin, Serasa, Benefícios Brasil, Reclame Aqui. Afirmações sobre a URA em 2026 (por exemplo "opera 24h/7d", Ator 6) dependem de fontes de 2018 e 2020.
- Os atores TCU e CGU (19 e 20) aparecem com evidência "Alto". O texto reconhece que "não foi localizada auditoria operacional pública… dedicada especificamente à URA". O grau mede a existência do órgão, não o seu papel na jornada.

## D. Atores e normas omitidos, e granularidade

**F17 (P1, [E]) Atores omitidos relevantes.** O relatório não traz:
- **Intermediários** (contadores, advogados trabalhistas, sites de orientação paga e golpistas de "falso 0800", fraudes com o Caixa Tem). Os guias aparecem só como fonte, nunca como ator.
- **Judiciário e órgãos de defesa** (Justiça Federal e do Trabalho, AGU, DPU e Defensorias, MPF e MPT), embora a judicialização seja uma métrica relevante.
- **Gestão do gov.br** (MGI/SGD e Serpro). O Ator 8 diz que a Dataprev sustenta "o ambiente digital do gov.br" sem citar quem opera o login único. Confirme quem opera o quê.
- **Outros bancos** onde o trabalhador indica a conta (TED/PIX é citado, mas o banco não é ator), Tesouro Nacional/STN (aparece só como "informado" em 5.5) e BNDES.
- **O operador humano** como ator (efetivo ou terceirizado).
- **Controle social e vozes críticas** fora do CODEFAT (conselhos de usuários, organizações da sociedade civil, imprensa de dados, DIEESE). O CODEFAT é tripartite, mas o usuário não é representado.
- **INSS e Ministério da Pesca e Aquicultura.** O relatório lista o pescador artesanal entre as modalidades, mas mapeia a habilitação só no MTE. Confirme se a habilitação e o pagamento do seguro-defeso passam pelo INSS.

**F18 (P1, [T]) A contagem de "25 atores" é inflada e há duplicidade.**
- O Ator 12 agrupa VITEC, DERED, VISUC e CECOT. O 15 agrupa CMN, BCB e SENACON. O 21 reúne a ANPD e três DPOs. O 22 junta cinco entidades. O 18 inclui um "Motor URA" cujo fornecedor é desconhecido.
- O BCB aparece em dois atores (15 e 22).
- Para a RACI, atores compostos impedem atribuir R, A, C e I. A tabela final precisa de atores atômicos.

**F19 (P1, [E]) Normas omitidas que regem o serviço.**
- Não há menção à **Lei 13.460/2017** (direitos do usuário de serviço público, conselhos de usuários e ouvidorias), que se aplica a um serviço público prestado por banco público. O relatório aplica o regime de SAC consumerista, mas não a lei do usuário de serviço público.
- Também não há menção à Carta de Serviços ao Usuário nem à Lei 14.129/2021 (Governo Digital).

---

**Parecer:** v1 **não aprovada**. Restam F1 e F6 (P0) e vários P1. Prioridade para a v2: corrigir ou marcar como inferência F1, F2, F12 e F13, substituir a fonte de F6, remover ou requalificar F8, F9 e F10, e acrescentar os atores de F17 e F19.
