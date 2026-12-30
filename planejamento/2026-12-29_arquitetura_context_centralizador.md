# Proposta de arquitetura — context, blocos e centralizador no mHBOS (29/12/2026)

Situação: [Proposta] do Claude, a pedido do Marcus ("te passo a missão de planejar essa arquitetura da melhor forma possível"). Nada foi alterado nas especificações. Base: pacote 2.1 lido inteiro (D-001 a D-136, MOTOR, MODELO_MOTOR, CONTRATOS, FORMATOS, BANCO, ESSENCIAIS, LIVRES, GLOSSARIO, PERGUNTAS_ABERTAS, METODO, CHANGELOG).

Limite: muda só as especificações (requisitos e desenho das fases 1 e 2). O plano de desenvolvimento não muda; a próxima fase continua sendo a 3.

## Princípio geral
Tudo genérico, como o resto do motor (D-059, CT-45): o motor não sabe o que é marca, post ou cliente. "Memória da marca" é conteúdo de uma empresa e fica na instalação dela (D-133). O motor só oferece o mecanismo.

## 1. Assunto (JÁ EXISTE, fica formalizado)
- Hoje: assunto_entidade e assunto_id em fluxo, processo, etapa, rotina e aprendizado; vazio = a própria empresa (MOTOR §1, D-102).
- Proposta: o assunto vira o dono do context e do centralizador. Nada muda no jeito de apontar.

## 2. Context do assunto (NOVO no motor)
- O que é: o que se sabe do assunto, em partes com nome (a empresa define as partes, ex.: "tom de voz", "identidade"). Só a versão atual.
- Registro de alterações: uma tabela que só cresce; cada entrada traz o texto novo completo da parte, o porquê, a origem e quem aprovou. A versão de uma data se reconstrói por esse registro.
- Quem escreve: cada parte tem um processo dono; só ele grava, e sempre passando por um ponto de ancoragem antes (aproveita sugestão e ponto, D-037, D-072).
- Quem lê: qualquer etapa, por uma referência nova, {{context.parte}}, resolvida para o assunto do processo, entregue pelo motor como consulta pronta com o assunto como parâmetro (respeita D-077, D-078, D-109).
- Também vale para a própria empresa (assunto vazio).
- Toca: D-122 (a informação compartilhada continua só dentro do fluxo; o context é o lugar permanente por assunto), D-094, CT-16 (referências), CT-01 (tabelas novas com prefixo mh_).

## 3. Bloco (o fluxo de hoje, renomeado e ampliado)
- Contribuição principal: o bloco reaproveita por dentro tudo o que o motor de fluxo já faz e já foi testado (ligações, para_cada, espera de todos os itens, congelar ao começar). Muda o nome e ganha um "lado de fora".
- O lado de fora do bloco são as regras: precisa de; começa quando; ao terminar grava (marcas e itens novos); tempo estimado inicial.
- Um bloco só termina quando a sua peça está aprovada (a avaliação e a alteração ficam dentro dele).
- Toca: D-067 e D-100 (ligações continuam fora do processo, agora dentro do bloco), formato Fluxo e FluxoCongelado (FORMATOS), M-06.

## 4. Centralizador do assunto (NOVO no motor)
- Tabela de itens: uma linha por item de trabalho do assunto: tipo de bloco, situação, o que recebeu, o que entregou, prazo final, prazo calculado, folga, item pai (se veio de outro item).
- Situação, lista fechada (D-027, D-048): aguardando condição, liberado, em andamento, concluído, dispensado (com motivo). "Atrasado" e "em risco" são calculados, não estados (como D-054).
- Marcas do assunto: fatos que os blocos gravam ao terminar (ex.: "identidade aprovada"). As regras "precisa de" e "começa quando" leem itens e marcas.
- Função que reage: depois de cada lote que muda itens ou marcas do assunto, e no relógio de 15 minutos (para regras de data), o motor lê regras e estado e começa os blocos liberados. Só código, repetível como o resto (M-04): o próximo passo sempre sai do que está gravado.
- Lista inicial: quem abre o trabalho grava os itens (ex.: Abrir o cliente e Onboarding; Ficha de cliente fictício a partir do Calendário).
- Itens novos no meio: um bloco pode gravar itens ao terminar; uma pessoa pode acrescentar itens a qualquer hora.
- Painel: uma consulta por assunto mostra tudo isso.
- Toca: D-049 (nova origem de início: "centralizador"), D-073 e D-059 (a função é genérica e movida por configuração), CT (operações e avisos novos).

## 5. Conferência e fechamento (NOVO)
- Ao publicar um bloco ou uma regra: toda necessidade tem um bloco que a grava; nenhuma espera circular; simulação de combinações de itens até o fim. Estende conferir_fluxo e M-06.
- Durante a execução, a cada mudança e uma vez por dia: item parado, esperando o que não vem, prazo em risco, entrega incompleta. Só avisa. Estende o aviso de fluxo parado.
- Fechamento do assunto: cada item pronto ou dispensado com motivo, e as entregas prometidas existem.

## 6. Gestão de prazo (estende D-033, D-015, D-025, D-050)
- Prazo final no item; prazos calculados de trás para frente pela corrente de dependências.
- Tempo estimado por tipo de bloco: começa com o valor do desenho e passa a usar o histórico real (ex.: a mediana das últimas execuções).
- Só dias úteis na conta, pelo calendário da empresa (D-025).
- Fila: item de cliente antes de item interno, depois folga, depois prioridade (estende D-050).
- Datas que se repetem (fim do mês, a cada 3 meses) são regras de "começa quando" com data, que o relógio confere.

## 7. Ligação entre assuntos (NOVO)
- Um item pode pedir um item em outro assunto (ex.: o Calendário da InovaClínicas pede "posts aprovados" do caso fictício). O item filho herda o prazo calculado; quando termina, o motor grava a marca no item pai.
- Um assunto nunca lê a tabela do outro: a ligação é o pedido e a resposta.

## 8. Outros que entram juntos
- "Recomeça a partir de" (pendente desde 23/12).
- Ficha única com o campo fictício ou real: é campo do esquema da empresa, não do motor; o motor só precisa que "quem responde/aprova" possa variar por um valor do assunto.

## 9. O que muda nos documentos
- DECISOES: decisões novas a partir da D-137; notas em D-122, D-067, D-049, D-033, D-050, D-090 e D-128 (escopo da primeira entrega), D-027.
- MOTOR, MODELO_MOTOR, modelo_motor.py e geração: tabelas novas (context, registro do context, itens, marcas, regras de bloco, estatística de tempo).
- FORMATOS: peça "bloco" no lugar de "fluxo"; referência {{context.parte}}.
- CONTRATOS: operações (ler context, propor mudança no context, ler o centralizador do assunto, acrescentar ou dispensar item, publicar bloco), avisos novos (item liberado, prazo em risco, item parado, context alterado), rotina do relógio chamando a função que reage.
- GLOSSARIO, ESPECIFICACAO_TECNICA, METODO (fase 3 passa a construir também isso), TESTES_CONFORMIDADE, provas (prova_motor, validar.ts), CHANGELOG, versão 2.2 do pacote.

## 10. Decisões que são do Marcus
1. Bloco reaproveita o motor de fluxo por dentro (recomendado) ou é construído do zero.
2. Context fica no motor, como mecanismo genérico (recomendado), ou vira um esquema livre.

## Decisões do Marcus (29/12)
- [Decisão] 18h02: a visão geral (context, bloco, centralizador) e o bloco como o fluxo renomeado, reaproveitando o motor de fluxo por dentro, fazem sentido ("Sim").
- [Decisão] 18h04: context dentro do motor.
- [Decisão] 18h05: o registro de alterações cresce sempre; anotada para o futuro a saída de mover o que tiver alguns anos para um arquivo fora do banco, mantendo a reconstrução.
- [Decisão] 18h05: leitura do context por consulta simples no banco (tabela da versão atual, uma linha por parte, com índice), sem cache; cache só se a medição da fase 3 pedir.
- [Decisão] 18h17–18h19: o centralizador coordena os blocos. Cada serviço tem uma "receita" (NOVO): tabela configurável com uma linha por par serviço→bloco. Ao contratar um serviço, o motor lê a receita e grava os itens que faltam como "aguardando"; chave única (assunto + tipo de bloco) evita duplicar blocos de preparação compartilhados (ex.: Identidade serve Social media e Site). Regras do bloco (marcas de que precisa) ficam como dado. A função (reducer + listener) roda após cada gravação do assunto, libera o que tem as marcas e começa o bloco pelo motor de fluxo existente; o bloco ao terminar grava a marca e a função roda de novo. Serviço novo = receita nova.
- [Decisão] 18h22: o relógio do motor (MOTOR.md, 15 min, Cron Triggers) continua em 15 min (valor escolhido, casado com a reserva de 15 min do agente; sem custo relevante). As regras de data do centralizador são conferidas dentro dele uma vez por hora. Mudanças por gravação começam na hora.
- [Decisão] 18h24: gestão de prazo como na seção 6 (prazo final no item, cálculo de trás para frente, tempo estimado do desenho depois pelo histórico real, dias úteis, fila cliente > interno > folga > prioridade).
- [Decisão] 18h25: ligação entre assuntos como na seção 7. Marcus: as peças de marketing da InovaClínicas podem vir também de clientes reais, não só de casos fictícios; na arquitetura é a mesma ligação (o Calendário pede ao assunto do cliente real).
- [Decisão] 18h26: peças de cliente real no marketing só quando o Marcus mandar. Ele aprovou começar a versão 2.2 das specs.
- [Decisão] 18h35–18h39: "fluxo" volta como nome (só nome, sem tabela nem configuração própria) do caminho inteiro de blocos de um contrato de um cliente, do primeiro ao último bloco. Cada contrato tem o seu fluxo. Glossário avisa que o nome mudou de sentido (nas versões antigas, fluxo = o que hoje é bloco).
- [Decisão] 18h39 (ALTERAÇÃO da receita): a chave única dos itens passa a ser contrato + tipo de bloco (não mais assunto + tipo de bloco). Context e marcas continuam no cliente e valem entre contratos: no contrato novo, item da receita cuja marca já existe no cliente (ex.: "identidade aprovada") é dado como já atendido e não é refeito; só é refeito se o contrato novo pedir explicitamente aquele bloco (ex.: identidade nova numa mudança de marca).
- [Decisão] 18h42 (ALTERAÇÃO da chave): serviço recorrente (ex.: social media) = um contrato e um fluxo, que se repete por dentro por período. A receita marca cada bloco como "uma vez" (ex.: estratégia de conteúdo, no começo) ou "por período" (ex.: agenda do mês, posts, resumo de métricas). Uma regra de data (ex.: dia 20 de cada mês, enquanto o contrato estiver ativo) cria os itens do período seguinte. Chave única dos itens = contrato + tipo de bloco + período (vazio para "uma vez"). Aproveitar a ideia de período que o pacote já tem (periodicidade/por_periodo em LIVRES). O dia exato de criação é configuração, não regra fixa.
- [Decisão] 19h25: Marcus aprovou a 2.2 com as duas propostas: (1) reprovar um ponto = "recomeça a partir de" (substitui "refazer só as etapas escolhidas" de 07/12); (2) quem faz a etapa pode depender do cliente (pessoa no real, IA no fictício), mesmo bloco. Pediu 2 iterações de testes percorrendo todos os processos definidos + decisões da conversa contra o mHBOS 2.2, antes do prompt do Antigravity.
