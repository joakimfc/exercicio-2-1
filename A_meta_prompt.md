# A_meta_prompt

> Meta-prompt enviado ao assistente 1 (com Deep Research ativado). O objetivo
> deste texto nao e obter a pesquisa diretamente, e sim pedir ao assistente
> que elabore o prompt de pesquisa.

---

Sou aluno de pós-graduação na disciplina de Governo Digital e Transformação de Serviços Públicos (IDP). Preciso da sua ajuda para **elaborar um prompt** que será usado por um assistente de *deep research*. Não quero que você faça a pesquisa agora; quero que você escreva o melhor prompt possível para que outro assistente a faça.

**O problema.** Vou construir um mapa de atores da jornada do **Atendimento ao Seguro-Desemprego pela URA (Unidade de Resposta Audível) da Caixa Econômica Federal**: o cidadão liga, navega por menus de voz, é roteado entre canais automatizados e atendentes humanos e, eventualmente, obtém uma resposta (status do benefício, parcelas, agendamento, encaminhamento a um posto físico). Quero entender **quem participa dessa jornada e qual o papel de cada um**, incluindo os atores que o cidadão não vê.

**Para que serve a pesquisa.** O resultado não é o produto final. Ele será auditado por um segundo assistente de IA, de outro modelo, e depois usado como contexto em uma entrevista estruturada (a skill `/grill-me` do Claude Code) na qual vou decidir o mapa final de atores (tabela RACI ou diagrama). Por isso preciso de material **amplo, verificável e bem fundamentado**, não de um resumo curto.

**O que já sei (a confirmar pela pesquisa, não tome como verdade):**
- O Seguro-Desemprego é política do Ministério do Trabalho e Emprego, custeada pelo Fundo de Amparo ao Trabalhador (FAT), com o CODEFAT como conselho deliberativo.
- A Caixa opera o pagamento e parte do atendimento ao cidadão, incluindo a central telefônica.
- O pedido também passa por canais como gov.br, Carteira de Trabalho Digital e unidades do SINE.
- A URA envolve tecnologia de terceiros (telefonia, reconhecimento de voz, possivelmente chatbots) e equipes terceirizadas de teleatendimento.

**O que o prompt que você vai elaborar deve pedir ao pesquisador:**
1. A jornada do cidadão na URA, etapa por etapa, do início da ligação até a resolução ou desistência.
2. Todos os atores envolvidos, classificados em categorias (demandantes, operadores de atendimento, sistemas automatizados, gestores, normatizadores, financiadores, fornecedores de tecnologia, órgãos de controle e auditoria, representação dos usuários), com o papel de cada um e o momento em que entra e sai da jornada.
3. Atores "invisíveis": quem normatiza, quem aprova o processo, quem audita (por exemplo, CGU, TCU, ouvidorias), quem fornece e mantém os sistemas, quem processa os dados (incluindo implicações da LGPD).
4. As relações entre os atores: quem decide, quem executa, quem é consultado e quem é informado.
5. Pontos de falha e atrito conhecidos (filas, transbordo para atendimento humano, encaminhamento ao presencial, reclamações registradas).
6. **Fontes para cada afirmação relevante**, priorizando legislação, normativos, sites oficiais, relatórios de auditoria, editais e contratos públicos; e a indicação explícita do que é inferência ou do que não foi encontrado.

**Critério de sucesso.** Um bom prompt fará o pesquisador entregar um relatório em português, organizado em seções, com pelo menos sete atores distintos bem caracterizados, fontes citadas e lacunas declaradas, que resista a uma auditoria rigorosa por outro modelo.

Elabore agora esse prompt para um assistente de deep research realizar a pesquisa. Defina também a persona do pesquisador, o formato de saída e as restrições que ele deve seguir.
