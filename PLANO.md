# Plano central das frentes

Aprovado por Marcus em 27/12/2026 (rascunho 1). Atualizações aprovadas em 28/12/2026. Quem cuida: o ProjManager (Claude).

## Regras gerais
- [Decisão] As quatro frentes andam em paralelo, com pelo menos um item por frente por semana. Se algo adiantar, o calendário adianta.
- [Decisão] A frente 5, o ProjManager, é do Claude. Marcus decide e executa o passo da vez.
- [Decisão] Um repositório por frente, todos públicos por enquanto. Da produção, só a parte dos processos, sem dados pessoais.

## Frente 1 — mHBOS
- Repositório: `m-hbos--Harness-Business-Operating-System` (já existe).
- Caminho: o plano do próprio Git, com partes, subpartes e critério de conclusão.
- Onde está (28/12/2026): especificações 2.1. Fases 1 e 2 aprovadas em 22/12; fase 0 (fundação) feita em 27/12 (D-135). A próxima é a fase 3, o núcleo, que só começa quando o Marcus mandar.
- [Proposta] Primeiro item: antes de mandar começar a fase 3, levar para uma versão nova das especificações o conceito de context e o "recomeça a partir de" (estão no buffer, frente 1), porque os dois mexem no motor que a fase 3 constrói.

- Marcos [Proposta, mês-alvo]:
  - Versão nova das especificações, com o context e o "recomeça a partir de": janeiro de 2027.
  - Fase 3, o núcleo, aprovada: março de 2027.
  - Fase 4, as telas, aprovada: abril de 2027.
  - Fases 5 e 6, as fatias e o sistema no ar: junho de 2027.
  - Fase 7, a agência instalada no sistema: julho de 2027.

## Frente 2 — Processos da agência
- Casa: o artefato "Processos da agência". Repositório `ic-processos`: cópia de segurança.
- Caminho: (1) entrevista, com a IA ajustando o processo enquanto conversam; (2) ajuste fino do Marcus, etapa por etapa; (3) testes.
- Onde está (27/12/2026): 61 processos. 5 já passaram pela etapa 1, em 23/12: Abrir o cliente, Questionário da marca (com identidade visual), Questionário da marca (sem identidade visual), Entendimento da marca e Ajuste do entendimento da marca. Nenhum passou pelo ajuste fino.
- [Pendência] Primeiro item: o ajuste fino de um desses cinco, ou a etapa 1 de outro processo.

- Marcos [Proposta, mês-alvo]:
  - Os 6 processos da fase inicial do cliente com ajuste fino e testes: janeiro de 2027.
  - Os processos de Aprovação do cliente com ajuste fino: fevereiro de 2027.
  - Os processos que a produção usa no degrau 1 com ajuste fino: fevereiro de 2027.
  - Os 61 processos com a entrevista feita: junho de 2027, antes da fase 7 do mHBOS.

## Frente 3 — Acervo
- Repositório: `ic-acervo`, com as fichas e os arquivos dos assets.
- Caminho: (1) registro: Marcus apresenta o asset à IA, com o que ele é, o formato e como pode ser trabalhado; (2) o asset entra numa fila organizável; (3) reprodução: o asset é refeito exatamente como é, no formato de saída (sempre Figma; sites e landing pages também em HTML). O acervo é iterativo: o registro acontece sempre que chegam assets novos, e a reprodução segue o planejamento da semana. A adaptação para clientes fictícios é da frente 4.
- Onde está (27/12/2026): não começou. Os assets estão em abas.
- [Pendência] Primeiro item: registrar o primeiro asset.

- Marcos [Proposta, mês-alvo]:
  - Ficha de registro definida e primeiro asset registrado: janeiro de 2027.
  - Fila organizável com os primeiros 10 assets: fevereiro de 2027.
  - Primeiro asset reproduzido: março de 2027.

## Frente 4 — Produção
- Repositório: `ic-producao`, com o que foi feito e postado, sem dados pessoais.
- Caminho: degraus. Começa com o mínimo de processos e metas, sobe quando roda sem correção grande, e passa para o sistema quando o mHBOS estiver pronto para aquilo.
- Onde está (27/12/2026): não começou.
- [Pendência] Primeiro item: definir o degrau 1, quais processos e qual meta.
- [Decisão] A adaptação dos assets reproduzidos pelo acervo para clínicas fictícias é feita aqui, como peças de portfólio (marketing da própria InovaClínicas), usando o processo "Ficha de cliente fictício" (decidido em 28/12/2026).

- Marcos [Proposta, mês-alvo]:
  - Degrau 1 definido e rodando: janeiro de 2027.
  - Degrau 2: março de 2027, se o degrau 1 rodar sem correção grande.

## Frente 5 — ProjManager
- Repositório: `ic-projmanager` (este).
- Toda semana: o painel com o item de cada frente, o que andou e o que travou.
- Ligações entre frentes:
  - [Informação] O que os processos pedem para o mHBOS vira pedido no repositório do mHBOS.
  - [Proposta] Os itens das filas dos processos e do acervo que a produção usar sobem na fila.
- Buffer único: `BUFFER.md`. Itens feitos: `HISTORICO.md`. Planejamento da semana: `SEMANA.md`.
- Marcos [Proposta, mês-alvo]:
  - Os cinco repositórios criados: janeiro de 2027.
  - Primeira semana fechada no controle semanal: 4 de janeiro de 2027.

## Como os marcos funcionam
- [Decisão] Não há cronograma detalhado. Cada frente tem marcos com mês-alvo, e o dia a dia é o controle semanal (`SEMANA.md`).
- [Decisão] Data firme só onde alguém de fora depende.
- [Proposta] Depois de algumas semanas, o ProjManager recalcula os meses-alvo pelo ritmo real de cada frente, e o Marcus aprova.
