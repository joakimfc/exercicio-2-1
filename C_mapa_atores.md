# C_mapa_atores

> Mapa final de atores produzido ao fim da sessao `/grill-me` (ver C_grill_transcript.md).
> Metodo: Passos 0 a 5 da Aula 3. Fonte dos fatos: B_relatorio_assistente_v3.md, sem nova
> verificacao das citacoes. `*` marca atribuicao inferida.
> Revisado apos uma segunda sessao (`/grilling`). As marcas "S2, Qn" apontam a pergunta n dessa
> segunda sessao, para nao confundir com a numeracao da primeira.

## 0. Proposito e fronteira

- **Propósito:** diagnosticar por que ocorre o "pingue-pongue" entre Caixa e MTE/SINE, antes de pensar a solução. O diagnóstico serve de base para avaliar um atendimento omnichannel e deixar mais clara a prestação de contas (S2, Q1).
- **Uso:** compreender os atores e sua participação; medir o recontato é uma possibilidade a adotar (S2, Q2).
- **Fronteira:** começa quando o trabalhador disca 0800 726 0207 por dúvida ou problema com a parcela. Termina com o crédito concedido ou com a negativa explicada e a informação de como recorrer. O julgamento do recurso fica fora neste momento (S2, Q3 e Q6).
- **Recorte:** trabalhador formal (S2, Q4), situação atual (S2, Q17). Não há observação direta do serviço (S2, Q5).
- **Hipótese central:** a principal causa é que ninguém responde pelo caso de ponta a ponta. Isso gera retrabalho, custos, insatisfação e perda de credibilidade do serviço. A divisão legal entre a Caixa, que atende, e o MTE, que decide o mérito, pode continuar existindo se alguém acompanhar o caso. É hipótese, sem dado que a comprove (S2, Q7).
- **Como testar:** primeiro, pedir contratos e indicadores pela Lei de Acesso à Informação. Abandonar a hipótese se o problema puder ser resolvido com FAQs ou chatbot, ou se for apenas atraso de dados e informações (S2, Q22).
- **Agravantes:** defasagem entre lotes e informação exibida*; crédito em conta inesperada; Central 158 cobrada no celular, empurrando para o 0800 da Caixa*; vários números e aplicativos.

## 1. Tabela RACI

A = responde (um por processo), R = executa, C = é consultado, I = é informado.

- **P1:** informar a situação da parcela
- **P2:** resolver pendência de mérito
- **P3:** resolver crédito em conta inesperada
- **P4:** medir o recontato e alinhar a informação entre Caixa e MTE

| # | Ator | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|
| 1 | Trabalhador formal beneficiário | I | I | I | – |
| 2 | Atendente humano da central telefônica | R | I* | R* | – |
| 3 | Empresas terceirizadas de contact center | R* | – | – | – |
| 4 | CEACR | A* | – | C* | – |
| 5 | Caixa/VIMAR | C* | – | A* | – |
| 6 | Caixa/VITEC | – | – | – | – |
| 7 | MTE | C* | A | I | – |
| 8 | CODEFAT | – | – | – | – |
| 9 | Dataprev | – | R | – | – |
| 10 | Empregadores | – | R | – | – |
| 11 | Central Alô Trabalho 158 | – | C | – | – |
| 12 | SRTEs | – | R | – | – |
| 13 | Postos do SINE | – | R | – | – |
| 14 | Agências da Caixa | – | – | R | – |
| 15 | Ouvidoria da Caixa | – | – | – | – |
| 16 | Ouvidoria do MTE (Fala.BR) | – | – | – | – |
| 17 | TCU | – | – | – | – |
| 18 | CGU | – | – | – | – |
| 19 | Conselho de Usuários de Serviços Públicos do MTE | – | – | – | – |
| 20 | Guias privados de orientação | – | – | – | – |
| | **Responsável pelo processo** | **CEACR\*** | **MTE** | **Caixa/VIMAR\*** | **Não identificado** |

- **MTE em P1:** é consultado (C) porque seus dados são fundamentais para formular a resposta ao trabalhador (S2, Q19 e Q23).
- **P4:** nenhum A, R, C ou I foi identificado. A lacuna é um resultado do mapa, e definir o responsável exige avaliação mais detalhada (S2, Q10).

Sistemas (aparecem só no mapa de influência, por não terem interesse próprio): URA do 0800 726 0207; Sistema de parcelas DSD/mainframe da Caixa; Caixa Tem; Carteira de Trabalho Digital; Portal Cidadão e aplicativos de consulta da Caixa.

## 2. Mapa de influência

Linha cheia: relação apoiada no v3. Linha tracejada: inferida. Linha vermelha: o retorno que falta, segundo a nossa hipótese.

```mermaid
flowchart LR
    TRAB["Trabalhador formal beneficiário"]

    subgraph CAIXA["Caixa e contratadas"]
        AT["Atendente humano da central telefônica"]
        CC["Empresas terceirizadas de contact center"]
        CEACR["CEACR"]
        VIMAR["Caixa/VIMAR"]
        VITEC["Caixa/VITEC"]
        AG["Agências da Caixa"]
        OUVC["Ouvidoria da Caixa"]
        URA[["URA do 0800 726 0207"]]
        DSD[["Sistema de parcelas DSD/mainframe"]]
        TEM[["Caixa Tem"]]
        PORTAL[["Portal Cidadão e aplicativos de consulta"]]
    end

    subgraph TRABALHO["Política do trabalho e dados"]
        MTE["MTE"]
        CODEFAT["CODEFAT"]
        DTP["Dataprev"]
        EMP["Empregadores"]
        C158["Central Alô Trabalho 158"]
        SRTE["SRTEs"]
        SINE["Postos do SINE"]
        OUVM["Ouvidoria do MTE - Fala.BR"]
        CTPS[["Carteira de Trabalho Digital"]]
    end

    subgraph EXTERNOS["Controle, vozes críticas e intermediários"]
        TCU["TCU"]
        CGU["CGU"]
        CONS["Conselho de Usuários do MTE"]
        GUIAS["Guias privados de orientação"]
    end

    MTE x--x|"RETORNO QUE FALTA: situação do mérito"| AT

    CODEFAT -->|"norma"| MTE
    CODEFAT -->|"norma: agente pagador"| VIMAR
    TCU -->|"controle do FAT"| MTE
    CGU -->|"controle do FAT"| MTE
    CONS -.->|"consulta"| MTE

    MTE -.->|"dinheiro: contrato por parcela paga"| VIMAR
    CEACR -->|"dinheiro: contratos de telesserviços"| CC
    CC -.->|"opera"| AT
    CEACR -.->|"gere a fila"| AT
    VITEC -.->|"desenha"| URA

    EMP -->|"dados: vínculo e requerimento"| DTP
    DTP -->|"dados: validação"| MTE
    DTP -->|"dados"| CTPS
    MTE -->|"dados: lotes semanais"| DSD
    DSD -->|"dados: retorno do pagamento"| MTE
    DSD -.->|"dados: status"| URA
    DSD -.->|"dados: status"| PORTAL
    DSD -->|"crédito"| TEM

    GUIAS -.->|"informa telefones"| TRAB
    TRAB -->|"liga"| URA
    URA -.->|"transfere"| AT
    TRAB -->|"consulta"| PORTAL
    TRAB -->|"consulta"| CTPS
    TRAB -->|"movimenta"| TEM
    AT -.->|"encaminha"| C158
    AT -.->|"encaminha"| SRTE
    AT -.->|"encaminha"| SINE
    AT -.->|"encaminha"| AG
    AT -.->|"escalona via SAC"| OUVC
    TRAB -->|"reclama"| OUVM
    C158 -->|"orienta e agenda"| SRTE
    SRTE -->|"protocola"| MTE
    SINE -->|"protocola"| MTE

    linkStyle 0 stroke:#d00,stroke-width:4px
```

Além dos quatro fluxos combinados (norma, dinheiro, dados e encaminhamento), há o de controle, para situar TCU, CGU e o Conselho de Usuários.

## 3. Matriz de Mendelow (juízo analítico)

| Quadrante | Atores |
|---|---|
| Gerenciar de perto (alto poder, alto interesse) | Caixa/VIMAR; CEACR |
| Manter satisfeito (alto poder, baixo interesse) | MTE; CODEFAT; Caixa/VITEC; Dataprev; TCU; CGU; Empregadores |
| Manter informado (baixo poder, alto interesse) | Trabalhador formal beneficiário; Atendente humano; Empresas de contact center; Central Alô Trabalho 158; SRTEs; Postos do SINE; Agências da Caixa; Ouvidoria da Caixa; Ouvidoria do MTE |
| Monitorar (baixo poder, baixo interesse) | Conselho de Usuários; Guias privados |

- **MTE:** alto poder e baixo interesse **no cenário atual**. Ele arca com o custo do contrato, mas o atendimento, a operação e o primeiro contato com o trabalhador ficam com a Caixa (S2, Q18 e Q24). Num cenário projetado, com omnichannel, sua posição mudaria na matriz (S2, Q13 e Q18).
- **Demais atores:** posições mantidas no cenário atual; a hipótese de futuro exigiria rever os papéis (S2, Q25).
- **Contact center:** o interesse alto só vale se a remuneração crescer com o volume, o que o v3 não informa.
- **Empregadores:** o poder é coletivo e vem do controle dos dados de origem.

Subgrupos do trabalhador: parcela retida por pendência no MTE; parcela em conta inesperada; quem depende só do telefone, por baixo acesso digital ou deficiência auditiva (S2, Q11).

## 4. Incentivos e resistências (hipóteses)

| Ator | Ganha hoje | Perderia com a mudança | Alavanca |
|---|---|---|---|
| MTE | Paga o contrato, mas não faz o atendimento | Ônus de definir requisitos; dividir dados | Menos demanda no 158, SINE e ouvidoria (ganho indireto, não medido no v3) |
| Caixa/VIMAR | Responde só pelo pagamento | Obrigações não remuneradas | Menos custo e queixas |
| CEACR | Cobrada pelo contrato, não pela solução | Metas de resolução mais difíceis | Menos volume e reclamação |
| CODEFAT | Não é cobrado pelo atendimento | Arbitrar metas e custo | Uso mais eficiente do FAT |
| Caixa/VITEC | URA comum a vários produtos | Customização para um benefício | Solução reaproveitável |
| Dataprev | Mantém o processamento em lotes | Novas integrações | Centralidade como provedora de dados |
| TCU e CGU | Sem ganho identificado | Sem perda identificada | Eficiência no gasto do FAT |
| Empregadores | Erram sem custo claro pelo atraso | Mais exigência nos dados | Menos retrabalho e conflito |

## 5. Atores-chave

**Ator decisivo:** o MTE, porque decide o mérito, contrata a Caixa e é a origem dos dados informados ao trabalhador (S2, Q19 e Q20). Também poderia ser o mais resistente à mudança, pelo ônus de pensar e estruturar os requisitos (S2, Q16). A redução de demanda nos canais é um argumento a favor, mas falta medir impactos e custo-benefício (S2, Q20).

| Ator-chave | Hipótese de como mantém o recontato |
|---|---|
| MTE | Não está na ligação e, hoje, tem baixo interesse em acompanhar o caso |
| Caixa/VIMAR* | Limita-se ao pagamento |
| CEACR* | Não há meta documentada de resolução do caso |
| Caixa/VITEC* | Não há fluxo próprio documentado para o benefício na URA |
| Dataprev | Os lotes deixam a informação defasada* |
| CODEFAT | Não encontramos no v3 norma dele sobre qualidade telefônica |
| Trabalhador (exceção ao critério de poder) | Sem saber quem resolve, religa ou muda de canal |

## 6. Fora do mapa

FAT, casas lotéricas, outros bancos, operadoras de telecom, Serpro e SGD/MGI não mostram, no v3, efeito sobre o recontato. Imprensa, OSCs e sindicatos não têm atuação documentada nesse atendimento. Advogados ficam fora porque a judicialização não é o foco. Os demais atores do v3 também não foram incluídos.

## Recomendação a avaliar (cenário projetado)

Não faz parte do retrato atual: é uma hipótese que ainda não reflete a realidade (S2, Q17).

- **O quê:** histórico único do caso, visível em todos os canais, como uma linha do tempo de quem atendeu, quando e onde, para o trabalhador não precisar contar tudo de novo. Não significa canal ou número único (S2, Q8).
- **Como:** interoperabilidade sistêmica articulada pelo MTE, em vez de exigir registro em cada canal (S2, Q14).
- **Papéis:** o MTE define os requisitos e a Caixa operacionaliza; a Dataprev responde pela integração (S2, Q9 e Q15).
- **Dados pessoais:** o trabalhador vê apenas o que lhe interessa, conforme a LGPD, como canal, data e protocolo. O nome do atendente é de uso interno e de auditoria (S2, Q15).
- **SINE:** entra na última etapa, por exigir mais articulação, enviando informações a um endpoint com padronização mínima (S2, Q21).
- **A rever:** posição do MTE e papéis dos demais atores (S2, Q18 e Q25); impactos e custo-benefício (S2, Q20).

## 7. Limites

- Não há, no v3, dado público de volume de recontato, filas ou abandono nessa URA.
- Incentivos, posições na matriz e hipóteses são análise nossa e precisam de teste (ligações controladas, entrevistas, pedidos pela Lei de Acesso à Informação).
- A viabilidade técnica da integração não está demonstrada no v3.
- A CEACR como responsável por P1 é inferência do relatório.
- O v3 diverge entre 40 e 45 atores periféricos.
