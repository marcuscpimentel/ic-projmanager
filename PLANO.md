# Plano central das frentes

Aprovado por Marcus em 27/12/2026 (rascunho 1). Atualizações aprovadas em 28/12/2026. Atualizado em 30/12/2026 com o que foi decidido e feito em 29/12/2026 (ata `atas/2026-12-29_ata_marketing_e_blocos.md`, aprovada às 15h14) e com as decisões do Marcus de 30/12/2026 sobre a esteira da InovaClínicas. Quem cuida: o ProjManager (Claude).

## Regras gerais
- [Decisão] As quatro frentes andam em paralelo, com pelo menos um item por frente por semana. Se algo adiantar, o calendário adianta.
- [Decisão] A frente 5, o ProjManager, é do Claude. Marcus decide e executa o passo da vez.
- [Decisão] Um repositório por frente, todos públicos por enquanto. Da produção, só a parte dos processos, sem dados pessoais.
- [Decisão] (29/12, ata 117) As frentes têm nomes novos: 1 Dev mHBOS; 2 Dev InovaClínicas; 3 Testes InovaClínicas (nova); 4 Prod InovaClínicas (junta o antigo Acervo e a antiga Produção); 5 ProjManager (igual).
- [Decisão] (29/12, ata 118) Tudo o que foi decidido desde 28/12 é aplicado nas cinco frentes passo a passo, seguindo o planejamento `planejamento/2026-12-29_plano_reorganizacao.md`, etapa por etapa, com a aprovação do Marcus.
- [Decisão] (29/12, ata 126) Os próximos passos são ditados pelo Marcus.
- [Decisão] (29/12, 20h14) O mHBOS é totalmente independente da InovaClínicas. A agência aparece no mHBOS só como exemplo de teste.

## A esteira da InovaClínicas (decisão de 30/12/2026)
- [Decisão] (30/12, ata 137) As frentes 2, 3 e 4 são uma esteira feita à mão: o processo é definido em Dev (frente 2, `dev-inovaclinicas`), testado em Teste (frente 3, `teste-inovaclinicas`) e roda de verdade em Prod (frente 4, `prod-inovaclinicas`). Em janeiro ainda não existe mHBOS: a InovaClínicas roda quase à mão (o Marcus citou, como possibilidade, uma página HTML, Google Sheets com script e o ChatGPT usado à mão), para ir validando os processos.
- [Decisão] (30/12, ata 137) O mHBOS (frente 1) anda separado. Quando o código estiver pronto, o Marcus junta aos poucos o que já roda em Prod e vai automatizando. A automação puxa de Prod, não de Dev.
- O que um processo precisa para passar de uma etapa para a outra:
  - [Proposta] Sai de Dev para Teste: entrevista feita (tag "Fase 1 concluída") e ajuste fino do Marcus feito.
  - [Decisão] (30/12, ata 138) Sai de Teste para Prod: passou no teste unitário e no teste de integração sem correção grande.
- [Decisão] (30/12, ata 138) A etapa Teste tem duas partes:
  - Teste unitário: cada processo sozinho. Entra com as entradas esperadas e confere as saídas. Exemplo: o "Questionário da marca (com identidade visual)" recebe as respostas de um cliente fictício, e confere-se se o que sai está certo.
  - Teste de integração: os processos encadeados, do jeito que rodam de verdade. Exemplo: um cliente fictício passa pelos blocos Contrato, Entrada com identidade e Social media, e confere-se se cada processo recebe do anterior o que precisa e se nada trava no meio.
- [Decisão] (30/12, ata 138) Ferramentas: os testes podem ser feitos numa página HTML, que serve de ferramenta de acompanhamento dos processos (no unitário, entradas esperadas e saídas; no de integração, testa-se tudo). Prod também pode ser uma página HTML de acompanhamento das tarefas, mesmo manual.
- [Decisão] (30/12, ata 137) Tags da esteira: "Em teste", "Em produção" e, mais tarde, "Automatizado", quando o processo entrar no mHBOS.
- Onde está a esteira (30/12/2026), em número de processos (de 70 no artefato):

  | Ponto | Processos |
  |---|---|
  | Com a entrevista feita ("Fase 1 concluída") | 28 |
  | Marcados "Produção janeiro" | 30 |
  | Com ajuste fino | 0 |
  | Em teste | 0 |
  | Em produção | 0 |
  | Automatizado | 0 |

- **Marco principal de janeiro de 2027** [Decisão, 30/12, ata 137]: os processos com a tag "Produção janeiro" rodando em Prod. Ele substitui os marcos de 28/12 das frentes 2 e 4 que conflitam com ele (marcados abaixo).
- [Decisão] (30/12, proposta aprovada) Risco: 30 processos num mês, à mão, é bastante. Por isso eles entram em Prod na ordem do trabalho: primeiro a entrada do cliente, depois a identidade, depois o social media.

## Frente 1 — Dev mHBOS (era "mHBOS")
- Repositório: `m-hbos--Harness-Business-Operating-System`.
- Caminho: o plano do próprio Git, com partes, subpartes e critério de conclusão.
- [Decisão] (29/12, ata 119 e 120) O plano de desenvolvimento não muda: a próxima é a fase 3. Mudam só as especificações (requisitos e desenho das fases 1 e 2).
- Onde está (30/12/2026): especificações 2.3 na main. A 2.2 (pull request #11, juntado em 29/12) trouxe o bloco (o fluxo renomeado), o context e o centralizador de cada assunto, a receita de cada serviço, a gestão de prazo, a ligação entre assuntos, a conferência e o "recomeça a partir de" (D-137 a D-148). A 2.3 (pull request #12, juntado em 30/12; tag `specs-v2.3`) trouxe uma regra só: se o pedido tem identidade visual nova, os outros serviços do pedido esperam por ela (D-149).
- [Decisão] A fase 3, o núcleo, só começa quando o Marcus mandar.
- [Decisão] (30/12) A automação da InovaClínicas no mHBOS puxa de Prod, aos poucos, depois que o código estiver pronto.

- Marcos [Proposta, mês-alvo]:
  - Versão nova das especificações, com o context e o "recomeça a partir de": janeiro de 2027. [Informação] Feito antes do prazo: a 2.2, em 29/12/2026.
  - Fase 3, o núcleo, aprovada: março de 2027.
  - Fase 4, as telas, aprovada: abril de 2027.
  - Fases 5 e 6, as fatias e o sistema no ar: junho de 2027.
  - Fase 7, a agência instalada no sistema: julho de 2027.

## Frente 2 — Dev InovaClínicas (era "Processos da agência")
- Casa: o artefato "Processos da agência". Repositório `dev-inovaclinicas` (era `ic-processos`, renomeado em 29/12): cópia de segurança.
- Caminho: (1) entrevista, com a IA ajustando o processo enquanto conversam; (2) ajuste fino do Marcus, etapa por etapa. [Decisão] (30/12) Os testes, que eram a etapa (3) desta frente, passam para Teste, a frente 3.
- Onde está (30/12/2026): o artefato foi atualizado em 29/12 com as decisões da ata e da frente 2 (`planejamento/2026-12-29_frente2_artefato_grupos.md` e `planejamento/2026-12-29_frente2_mudancas_rascunho.md`): 70 processos (33 mexidos, 4 saíram), 21 blocos com regras, 6 receitas, a memória da marca (fixa) e a memória estratégica, o setor Acervo e as tags. A cópia está no `dev-inovaclinicas` (pull request #1, juntado em 29/12; tag `copia-2026-12-29`).
- [Informação] A tag "Fase 1 concluída" (entrevista e levantamento de requisitos) está em 28 processos e substitui o campo "Revisão". A tag "Produção janeiro" (vão para a produção no próximo mês) está em 30 processos, 17 blocos e 6 receitas.
- [Informação] Nenhum processo passou pelo ajuste fino ainda.

- Marcos [Proposta, mês-alvo]:
  - [Substituída em 30/12 pelo marco principal de janeiro] Os 6 processos da fase inicial do cliente com ajuste fino e testes: janeiro de 2027.
  - [Substituída em 30/12 pelo marco principal de janeiro] Os processos de Aprovação do cliente com ajuste fino: fevereiro de 2027.
  - [Substituída em 30/12 pelo marco principal de janeiro] Os processos que a produção usa com ajuste fino: fevereiro de 2027.
  - Todos os processos com a entrevista feita: junho de 2027, antes da fase 7 do mHBOS.

## Frente 3 — Testes InovaClínicas (NOVA)
- Repositório: `teste-inovaclinicas` (ainda não existe).
- [Decisão] (30/12, ata 137 e 138) É o Teste da esteira: recebe de Dev os processos prontos e os testa à mão, com teste unitário e teste de integração, antes de irem para Prod. A ferramenta pode ser uma página HTML de acompanhamento dos processos.
- [Decisão] (30/12, ata 137, substitui a ata 121) A frente 3 entra agora, junto com o replanejamento da frente 4, para Teste existir em janeiro. A ata 121 (frente 3 por último) deixou de valer.
- [Decisão] (29/12, ata 121, continua valendo nesta parte) O escopo detalhado e o repositório saem de uma entrevista do Marcus com o Claude.
- Onde está (30/12/2026): não começou.
- Marcos: [Pendência] definidos na entrevista, a serviço do marco principal de janeiro.

## Frente 4 — Prod InovaClínicas (junta o antigo Acervo e a antiga Produção)
- Repositório: `prod-inovaclinicas` (ainda não existe). Nasce no replanejamento desta frente e junta o `ic-acervo` (existe desde 28/12, com a ficha modelo e a fila ainda vazia) e a produção (o `ic-producao` nunca foi montado).
- [Decisão] (29/12, ata 122 e 123; 30/12, ata 137 e 138) É o Prod da esteira: aqui os processos definidos em Dev e aprovados em Teste rodam de verdade, feitos à mão enquanto o mHBOS não existe. O acompanhamento das tarefas pode ser uma página HTML, mesmo manual. O repositório precisa de replanejamento para guardar essa produção.
- [Decisão] (30/12, ata 138) O acervo entra todo em janeiro.
- [Decisão] (28/12, ata 132) A produção começa por colocar em prática um ou mais processos; antes, decidir quais e fazer o trabalho completo deles.
- [Decisão] (28/12, ata 129) O acervo é só reprodução, exatamente como o asset é; a adaptação para clientes, inclusive fictícios, fica na produção.
- [Decisão] (29/12, ata 69 e 115) O acervo tem duas bases, a Fila do acervo e o Acervo de uso. Como e onde ficam guardadas até o mHBOS ter o acervo como tabela entra no replanejamento desta frente, com os mesmos campos para a passagem ao mHBOS.
- [Informação] (28/12, ata 133) O degrau 1 definido em 28/12 foi substituído pelo recomeço de 29/12.
- Onde está (30/12/2026): não começou. Nenhum asset registrado.
- [Pendência] Primeiro item: o replanejamento do repositório, junto com a entrevista da frente 3.

- Marcos [Proposta, mês-alvo]:
  - Ficha de registro definida e primeiro asset registrado: janeiro de 2027. [Informação] A ficha modelo está no `ic-acervo` desde 28/12; em 29/12 a ata separou duas fichas, a de registro (na Fila) e a de uso (no Acervo de uso) (ata 72).
  - [Substituída em 30/12 pelo marco principal de janeiro, ata 138] Fila organizável com os primeiros 10 assets: fevereiro de 2027.
  - [Substituída em 30/12 pelo marco principal de janeiro, ata 138] Primeiro asset reproduzido: março de 2027.

## Frente 5 — ProjManager
- Repositório: `ic-projmanager` (este).
- Toda semana: o painel com o item de cada frente, o que andou e o que travou, e a contagem da esteira (quantos processos em cada ponto).
- Ligações entre frentes:
  - [Decisão] (30/12) A esteira anda de Dev (frente 2) para Teste (frente 3) e de Teste para Prod (frente 4). A automação no mHBOS (frente 1) puxa de Prod.
  - [Informação] O que os processos pedem para o mHBOS vira pedido no repositório do mHBOS.
  - [Proposta] Os processos que a produção usar sobem na fila de revisão da frente 2.
  - [Decisão] (29/12, ata 80) O uso da produção não puxa a fila do acervo, para o acervo não ficar todo parecido. A priorização é pela variedade.
- Buffer único: `BUFFER.md`. Itens feitos: `HISTORICO.md`. Planejamento da semana: `SEMANA.md`. Atas: `atas/`. Planejamentos: `planejamento/`.
- Onde está (30/12/2026): o plano de reorganização está na etapa 2 (esta atualização do ProjManager). As etapas 3 (frente 1) e 4 (frente 2) foram feitas em 29/12 e 30/12. As próximas são a 5 (frente 4) e a 6 (frente 3), agora juntas.
- Marcos [Proposta, mês-alvo]:
  - Os cinco repositórios criados: janeiro de 2027. [Informação] Existem 3 dos 5 nomes novos (`m-hbos`, `dev-inovaclinicas`, `ic-projmanager`); faltam `prod-inovaclinicas` e `teste-inovaclinicas` (etapas 5 e 6).
  - Primeira semana fechada no controle semanal: 4 de janeiro de 2027.

## Como os marcos funcionam
- [Decisão] Não há cronograma detalhado. Cada frente tem marcos com mês-alvo, e o dia a dia é o controle semanal (`SEMANA.md`).
- [Decisão] Data firme só onde alguém de fora depende.
- [Proposta] Depois de algumas semanas, o ProjManager recalcula os meses-alvo pelo ritmo real de cada frente, e o Marcus aprova.
