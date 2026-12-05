# Auditoria v2 de `B_relatorio_assistente_v2.md`

## Veredito

A v2 corrigiu mais do que fingiu corrigir: 11 das 19 falhas estão resolvidas ou quase. Mas a tabela de tratamento afirma coisas que o texto não sustenta em quatro pontos: F3, F4, F16 e F18. A v2 também introduziu falhas novas, entre elas o RACI "completo" que não é completo e o inchaço do mapa.

**Nota:** não abri nenhum link e não consigo verificar fatos de 2026. Uso estas tags:
- **[T]** a falha é verificável no próprio texto da v2.
- **[E]** a falha depende de conhecimento externo e precisa de conferência.

## (a) Situação de F1–F19

| F | Sev. | Situação | Evidência |
|---|---|---|---|
| F1 | P0 | **Resolvida, com 2 resíduos** | As marcas `[INFERÊNCIA]` entraram em 5.2–5.4 e 6.4. Dois pontos escaparam: N5 e N7 abaixo. |
| F2 | P1 | **Resolvida (limite honesto)** | A grade de horário agora vem de relatórios de 2015–2019, e a conclusão está marcada como condicional ("caso essa grade tenha sido mantida"). Falta evidência de 2026. A lacuna é real e não pode ser fechada por texto. |
| F3 | P2 | **Não resolvida** | Linha 878: "telefones 0800 726 0207 e **11124**". É o número de nota de rodapé 24 colado em "111". A v2 diz ter corrigido "1111 → 111" e reproduziu a mesma classe de erro. |
| F4 | P1 | **Parcial** | A "defesa" do art. 20 não traz nenhuma citação literal. Ela se apoia na mesma compilação secundária (LegisWeb, ref. 5). Além disso, a v2 afirma ter "eliminado qualquer colagem", e há colagens por todo o texto (N1). |
| F5 | P2 | **Parcial** | Os números 208.457 / 129.110 / 11.882 foram desambiguados. Mas "Conferido o texto da Resolução CMN" é falso em parte (N6). |
| F6 | P0 | **Resolvida** | "MO 43000" e Scribd aparecem só na tabela de tratamento, não no corpo. |
| F7 | P1 | **Resolvida** | O FAQ de LGPD foi restrito ao escopo literal (cartão de crédito e habitação), e a extensão ao NIS está marcada como `[INFERÊNCIA]` (linhas 202 e 875). |
| F8 | P1 | **Resolvida no corpo** | O 111 do Auxílio Emergencial virou nota de exclusão em 6.1. A matéria do R7 continua em "Referências citadas" (item 1029), órfã. |
| F9 | P1 | **Parcial** | A Oi foi isolada. A Infobip está "comprovada via extrato específico", mas a fonte é o Atlas Público, um agregador secundário (ref. 15), e não o DOU. "Comprovado" é exagero. |
| F10 | P1 | **Resolvida** | Plansul e Indra foram requalificadas com cautela explícita (tabela 4.4). |
| F11 | P1 | **Resolvida** | Os verbos do ETP viraram "prevê/propõe". A única ocorrência restante de "estabelece" (linha 113) fala da separação de competências, não do ETP. |
| F12 | P1 | **Parcial** | A12 e A22–A26 foram recalibrados. Mas 5.6 e 4.2 têm atribuições novas sem marca (N5, N7). |
| F13 | P1 | **Resolvida no conteúdo, aberta na verificação** | O Decreto 13.135/2026 foi incorporado com análise de aplicabilidade. Os artigos citados precisam de conferência (N10 [E]). |
| F14 | P1 | **Resolvida** | O superlativo sumiu, o impacto financeiro virou `[INFERÊNCIA]`, e os 6 relatos do Reclame Aqui foram rotulados como qualitativos. |
| F15 | P2 | **Resolvida** | O "foco recorrente" e a "telefonia pré-paga" saíram. |
| F16 | P1 | **Não resolvida, com incoerência nova** | A rubrica foi escrita, mas as notas a violam (N2). Fontes de baixo grau continuam sustentando afirmações normativas (N6). |
| F17 | P1 | **Resolvida, com sobrecorreção** | Os 7 grupos entraram. O resultado inflou o mapa (N4). |
| F18 | P1 | **Não resolvida** | A v2 diz "eliminados todos os atores compostos". A59, A13, A54, A55 e A11 são compostos (N3). |
| F19 | P1 | **Resolvida** | A Lei 13.460 está bem aplicada. A ressalva da Lei 14.129 precisa de conferência (N10 [E]). |

## (b) Falhas novas introduzidas pela v2

### P1

**N1. Notas de rodapé coladas em URLs, anos e números [T].** A v2 afirma que isso foi eliminado, mas a seção 7.2 e o corpo estão cheios de casos:
- `.../compras/2026/7/arquivos/322`: é `arquivos/3` + nota 22. O mesmo vale para `legislacao=4365955` (436595+5) e `numero=48608` (4860+8).
- Também colados: `d13135.htm23`, `.../noticias/.../4012/...expirar28`, `CIDADAO0124`, `Resolucao...pdf122` e `1126` + `92`.
- No texto: "Res. 957/**20225**", "**20225**)", "**2026110**" e "11124".
- Consequência: no corpo e na 7.2, quem lê "20225" ou "2026110" não sabe se é ano ou nota, e as URLs da 7.2 não abrem. A lista "Referências citadas" no fim está limpa. Mesmo assim, o relatório diz ter resolvido o problema.

**N2. Grau de Evidência viola a rubrica da própria v2 [T].** A rubrica diz que "Alto" exige papel específico na jornada do Seguro-Desemprego pela URA. Casos que contradizem isso:
- A45 (Ouvidoria Caixa) e A30 (CMN) são "Alto" com nota "escopo global; recorte SD [NÃO ENCONTRADO]". Pela rubrica, isso é "Baixo–Médio".
- A31 (BCB) e A32 (SENACON) são "Alto" com "recorte SD [NÃO ENCONTRADO]".
- A28 (Presidência) é "Alto" ancorado no Decreto 13.135. A própria seção 4.1 conclui que o decreto **não** incide automaticamente sobre o 0800 726 0207.
- A15 (Serpro) é "Alto" por uma matéria de revista da empresa (ref. 35). O gov.br é o canal digital, não a URA.
- A20 (MPA) é "Alto" só para o Seguro-Defeso, que é outra modalidade.
- TCU e CGU foram rebaixados por falta de auditoria da URA, mas A45 tem o mesmo problema e ficou "Alto". O critério não é aplicado de forma uniforme.

**N3. O mapa continua com atores compostos, contra a alegação de F18 [T].**
- A59 junta Imprensa, DIEESE e OSCs.
- A13 junta 8 sistemas (Mainframe, Cadastro NIS, SSO, Portal Cidadão, Caixa Tem, Benefícios Sociais, Caixa Trabalhador, Novo App).
- A11 junta SRTE (federal) e SINE (estadual/municipal).
- A54 e A55 juntam 6 centrais sindicais e 6 confederações cada.
- A16 junta empregadores e contadores.
- A31 e A32 aparecem como "Cat. 5 / 8" na tabela, mas só na categoria 5 em 3.1. Um ator não pode ter duas categorias.
- A54 e A55 são membros de A29 (CODEFAT). No RACI da MP1 eles aparecem como "C" separados de A29, que é "A". Isso é dupla contagem.

**N4. Mapa inflado com atores sem papel comprovado na jornada [T].** A própria v2 declara:
- A35 (BNDES): "Não possui atuação operacional no Seguro-Desemprego ou na URA".
- A38 (Infobip): "vínculo [NÃO ENCONTRADO]".
- A57, A58, A52, A53 e A25: papéis "indiretos" ou "[INFERÊNCIA]".
- A seção 4.3 usa auditorias de 2005, 2013 e 2019 sobre "outro programa" como contexto, o que contradiz o recorte 2022–2026.

Para o exercício, isso é ruim. O `/grill-me` precisa de um mapa que se defenda, e 59 atores com 15 deles periféricos dilui o argumento. A v3 deveria separar um **núcleo** (cerca de 15–20 atores com papel evidenciado ou inferido de forma defensável) da **periferia declarada**.

**N5. RACI sem a completude que anuncia e sem o formato RACI [T].**
- O texto diz "Matriz RACI Atômica completa referenciando os códigos A01–A59". Os atores **A03, A04, A19, A30 e A58 não aparecem em nenhuma célula**.
- Há vários "A" por macroprocesso: MP1 tem 3, MP4 tem 3, MP5 tem 4 e MP6 tem 7. RACI exige um único Accountable.
- MP6 coloca TCU, CGU, ANPD, BCB e SENACON como "A (Decide/Aprova)" do tratamento de reclamações. Eles fiscalizam, não aprovam esse processo.
- A18 é A e R ao mesmo tempo em MP4 e MP5.
- A tabela inclui A09 e A50 em MP4, que não constam no texto de 5.4.
- Em 5.6, "R: A05/A06 (atendimento do SAC Caixa 0800 726 0101)" não tem tag. Nada no relatório liga a CEACR e o contact center ao SAC, só aos telesserviços em geral.

**N6. Fontes frágeis sustentando afirmações normativas [T].**
- Os parágrafos da Res. CMN 4.860 (art. 6º, §1º, I e II, sobre protocolo e gravação) citam as refs. 10 e 11. São um blog de escritório de advocacia e um blog de produto (Palmeira Advogados e Briggs).
- O prazo da ouvidoria cita a ref. 9. É uma apostila de concurso (escriturário BRB).
- Outras referências com o mesmo problema: item 6 (tabela de prazos de guarda de uma software house), item 7 (blog sobre reemissão) e itens 25, 67 e 69 (guias de portal).
- Isso contradiz F16 ("priorizadas fontes oficiais") e F5 ("Conferido o texto da Resolução").

**N7. Qualificação jurídica como fato sobre vínculo que a v2 diz não ter achado [T].** A seção 4.2 afirma, sem tag, que A06, A36, A37 e A38 "enquadram-se como Suboperadores" no tratamento de dados do Seguro-Desemprego. Mas a tabela 3.2 diz que o vínculo de A06 e A36 com a fila do SD é `[INFERÊNCIA]` ou `[NÃO ENCONTRADO]`, e o de A38 é "[NÃO ENCONTRADO]". A conclusão jurídica precisa herdar a incerteza.

### P2

**N8. Inconsistência numérica entre seções [T].** A seção 3.1 cita a Res. CODEFAT "1.032/**2025**", e a 5.1 cita "1.032–1.043/**2026**".

**N9. Resíduos de processo no relatório final [T].**
- Referências a "painel interativo abaixo" e "gráfico acima" que não existem na versão em texto.
- A nota editorial "consolida os 6 macroprocessos em 8 blocos" é incompreensível.
- Há "notas pós-auditoria F5 / F8 / F9" dentro do corpo. Esse material pertence à tabela de tratamento.
- A seção 4.3 cita VIGOV, que não está entre os 59 atores, enquanto A22 usa VIMAR.

### [E] Pontos para conferir antes de aceitar

**N10. Artigos e normas de 2025–2026.**
- **Lei 14.129/2021.** Confira em qual artigo está a ressalva sobre empresas públicas e sociedades de economia mista (a v2 cita o art. 1º, §1º). Confira também o art. 14 e o art. 18, e se a ressalva alcança a Caixa quando ela presta serviço público delegado.
- **Res. CMN 4.860/2020.** Confira se a numeração art. 6º §1º I/II e art. 18 corresponde ao texto oficial.
- **Decreto nº 13.135/2026.** Confira os arts. 8º, 12, 14–16, 19 e 21, e se a fiscalização do SAC cabe à SENACON e aos PROCONs. Na v2, o BCB "supervisiona instituições sujeitas ao Decreto" (A31). Isso pode estar errado.
- **Lei nº 15.265/2025.** Confira se a habilitação do Seguro-Defeso passou do INSS para o MTE (A21).
- **Res. CODEFAT 957/2022.** A v2 cita muitos artigos (5º, 6º, 20, 21, 22, 27, 28, 32, 34, 64–66) e nenhum com texto literal. Em 7.1 (item 8) ela mesma diz que o PDF oficial não foi extraído. Confira os números de artigo.
- **Res. CODEFAT 1.027, 1.032, 1.033, 1.043.** Confira os números e anos (N8).
- **Dados do FAT e do BNDES (A33, A35).** Confira "dotação inicial R$ 120.397.969.759" e "BNDES desembolsou R$ 93,3 bilhões do fundo em 2024". O segundo pode ser o total do BNDES, não só o FAT.

## (c) Pontos ainda abertos

1. **Falta evidência primária sobre a URA em si.** A12, o objeto central do estudo, ficou "Baixo–Médio". Árvore de menu, horário e fornecedor continuam `[NÃO ENCONTRADO]`. O relatório sozinho não resolve isso. Você pode ligar para o 0800 726 0207 em horários diferentes e anotar menu, tempo de espera e se há opção de atendente. Isso é um dado primário seu e fortalece a v3 e o `/grill-me`.
2. **O RACI não é utilizável como está.** Precisa de um "A" por linha, e todo ator do mapa deve aparecer em alguma célula ou ser declarado "fora do RACI".
3. **Falta separar núcleo e periferia (N4).**
4. **As lacunas de 7.1 estão bem declaradas, mas viraram "pedido LAI" sem priorização.** A v3 deveria apontar as 3 mais críticas.

## Ações para a v3 (gatilhos do audit_v2)

1. **N1:** limpar as colagens de nota de rodapé em todo o corpo e na 7.2, usando um separador visível como `[^22]`.
2. **N2:** reaplicar a rubrica a cada ator e justificar cada "Alto" com o dispositivo específico da jornada.
3. **N3 e N5:** reescrever o RACI com um único "A" por linha, incluir todos os atores ou declarar quais ficam de fora, e desmembrar ou renomear A13, A59, A54 e A55.
4. **N4:** separar núcleo e periferia, e remover as auditorias de 2005, 2013 e 2019.
5. **N6 e N7:** trocar as fontes de blog e apostila por texto oficial, e propagar a incerteza do vínculo para a qualificação de suboperador.
6. **F3 e F4:** corrigir "11124" e trazer o texto literal do art. 20.
