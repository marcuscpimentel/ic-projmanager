# Histórico do ProjManager

Os itens que saem do buffer porque foram feitos e as semanas fechadas, com a data. O mais novo fica em cima.

## 30/12/2026

- **[Feito] mHBOS 2.3 na main**  
  _Frente 1 · origem: Marcus, conversa de 29/12/2026 (22h01) · D-149_

  Uma regra só: se o pedido tem identidade visual nova, os outros serviços do pedido esperam por ela; o sistema visual extraído só vale quando o pedido não tem identidade nova. O Antigravity subiu a branch `tarefa/specs-v2.3` e a tag `specs-v2.3`; o Marcus juntou o pull request #12. Saiu do buffer da frente 1 o item "Subir a versão 2.3".

- **[Feito] Esteira Dev → Teste → Prod registrada**  
  _Frentes 2, 3 e 4 · origem: Marcus, conversa de 30/12/2026 (00h26 a 00h31)_

  A decisão entrou na ata de 29/12 como item 137, que substitui o item 121 (frente 3 por último). Em seguida entrou o item 138: teste unitário e teste de integração, páginas HTML para acompanhar os testes e Prod, e o acervo todo em janeiro (substitui a previsão de março do item 36). O plano, o buffer, a semana e o plano de reorganização foram atualizados com ela.

## 29/12/2026 (passado para cá em 30/12/2026)

- **[Feito] Recomeço do marketing da InovaClínicas e ata aprovada**  
  _Todas as frentes · origem: conversa de 29/12/2026_

  Recomeço do zero às 00h08. A ata `atas/2026-12-29_ata_marketing_e_blocos.md` foi aprovada pelo Marcus às 15h14 e completada à tarde, com 136 itens em 12 seções: marketing, público e serviços, estratégia, calendário, acervo em uso, blocos e centralizador, real e fictício, quadro de blocos, gestão de prazo, acervo, decisões depois da aprovação e o que continua do dia 28. [Decisão] "isso aí está fechado, muito bem feito" (ata 116).

- **[Feito] Frentes com nomes novos**  
  _Frente 5 · origem: Marcus, conversa de 29/12/2026 (ata 117)_

  1 Dev mHBOS; 2 Dev InovaClínicas; 3 Testes InovaClínicas (nova); 4 Prod InovaClínicas (junta o antigo Acervo e a antiga Produção); 5 ProjManager. Repositórios: `dev-inovaclinicas` (o `ic-processos` renomeado em 29/12), `teste-inovaclinicas` e `prod-inovaclinicas` (ainda não existem). Planejamento da aplicação: `planejamento/2026-12-29_plano_reorganizacao.md`.

- **[Feito] Arquitetura de context, blocos, receitas e centralizador**  
  _Frente 1 · origem: proposta do Claude, decisões do Marcus de 18h02 a 19h25_

  `planejamento/2026-12-29_arquitetura_context_centralizador.md`. O bloco é o fluxo renomeado; context e centralizador por assunto, dentro do motor; receita por serviço, com blocos "uma vez" ou "por período"; chave do item = pedido + tipo de bloco + período; "fluxo" volta só como nome do caminho de blocos de um contrato; gestão de prazo; ligação entre assuntos; "recomeça a partir de"; quem faz a etapa pode depender do cliente.

- **[Feito] mHBOS 2.2 na main**  
  _Frente 1 · origem: conversa de 29/12/2026_

  A 2.2 levou a arquitetura acima para as especificações (D-137 a D-148), com duas rodadas de teste antes. O Antigravity subiu a branch `tarefa/specs-v2.2` e a tag `specs-v2.2`; o pull request #11 passou na conferência do GitHub e o Marcus juntou às 20h39. Com isso saíram do buffer da frente 1 os itens "Levar os contexts para o m-hbos" (o mecanismo do context; o brand-context continua na fase 7) e "Registrar recomeça a partir de no m-hbos".

- **[Feito] Frente 2 aplicada no artefato e copiada no repositório**  
  _Frente 2 · origem: decisões do Marcus de 29/12/2026, 21h01 a 22h46_

  Decisões em `planejamento/2026-12-29_frente2_artefato_grupos.md` (seção "Decisões do Marcus") e rascunho aplicado em `planejamento/2026-12-29_frente2_mudancas_rascunho.md`. O artefato ficou com 70 processos (33 mexidos, 4 saíram), 21 blocos com regras, 6 receitas, memória da marca (fixa) e memória estratégica, setor Acervo e tags. Cópia no `dev-inovaclinicas`: pull request #1, juntado às 23h42; tag `copia-2026-12-29`. Antes, o repositório `ic-processos` foi renomeado para `dev-inovaclinicas` (prompt em `prompts/PROMPT_ANTIGRAVITY_renomear_ic-processos.md`).

- **[Feito] Pendências de 23/12 da frente 2 fechadas pelas decisões de 29/12**  
  _Frente 2 · origem: decisões do Marcus de 29/12/2026_

  - "O que fazer com o Onboarding antigo": o Onboarding roda a cada contrato, depois do pagamento, cria a subpasta do contrato e confere o contrato e os serviços; pastas gerais, briefing e ficha saem dele (decisão 1, 21h01).
  - "Quem publica: a agência ou o cliente": no MVP a postagem é sempre manual, pelo "Publicar e registrar"; o campo "quem publica" não é necessário agora (decisão 3, 21h16 a 21h19).
  - "Ligar a fase inicial ao pagamento e aos serviços": o gatilho do pagamento confirmado aplica a receita "Contrato" (Abrir o cliente no primeiro contrato e Onboarding a cada contrato), e os serviços começam pelas regras dos blocos.
  - "O ponto Conferir a estratégia não diz o que entrega": o ponto entrega "estratégia aprovada", e a estratégia grava na memória estratégica no próprio processo (22h07).
  - "Confirmar a entrega agenda do mês": fechada na alteração do processo de Social media.

## 28/12/2026 (passado para cá em 30/12/2026)

- **[Feito] Repositórios no GitHub**  
  _Frente 5 · origem: conversa de 28/12/2026_

  O Antigravity subiu o `ic-projmanager` (tags `v2026-12-28` e `v2026-12-28b`), o `ic-processos` (cópia do artefato, tag `copia-2026-12-28`) e o `ic-acervo` (ficha modelo e fila vazia, tag `v2026-12-28`). O `ic-producao` não foi montado.

## 23/12/2026 (vieram do buffer do artefato "Processos da agência", passados para cá em 28/12/2026)

- **[Feito] Entendimento da marca virou análise de verdade**  
  _Frente 2 · Entrada do cliente · Entendimento da marca_  
  _origem: Você, conversa de 23/12/2026_

  As etapas do “Entendimento da marca” foram reescritas para uma análise profunda, não um formulário: mapa do material com tensões e vazios, análise do mercado, e um documento com diagnóstico, posicionamento, voz com frases reais, direção visual e o que muda em cada serviço. Tudo marcado: informação do cliente, informação, hipótese, pendência.

- **[Feito] Entendimento: pontos no fim; ficha separa o que o cliente disse do que foi inferido**  
  _Frente 2 · Entrada do cliente · Entendimento da marca, Registrar na ficha da marca_  
  _origem: Você, conversa de 23/12/2026_

  No “Entendimento da marca”, os pontos “Conferir se entendemos a marca” e “Conferir a apresentação” vêm juntos no fim, ainda separados. Em “Registrar o entendimento na ficha da marca”, cada campo separa [Informação do cliente] (dito explicitamente, com a origem) de [Hipótese] (inferido por nós ou pela IA).

- **[Feito] Questionários 2a e 2b só pedem o link**  
  _Frente 2 · Entrada do cliente · Questionário da marca (sem identidade visual), Questionário da marca (com identidade visual)_  
  _origem: Claude, conversa de 23/12/2026_

  A primeira etapa virou “Separar o link do questionário”, e saiu o ponto “Conferir o questionário antes de enviar”, porque o questionário vai ser o seu site.

- **[Feito] Skills descritas na fase inicial**  
  _Frente 2 · Entrada do cliente_  
  _origem: Claude, conversa de 23/12/2026_

  Cada etapa feita pelo Claude na fase inicial, no Ajuste, no Registrar na ficha e na Avaliação do cliente tem a descrição completa da skill a criar. As suas etapas e os pontos não têm skill: skill é para a IA.

- **[Feito] Criados o Buffer e o Histórico**  
  _Frente 2 · Ferramenta de processos_  
  _origem: Claude, conversa de 23/12/2026_

  Buffer: só o que ainda vai ser usado, por assunto e com a lista do que falta fazer. Histórico: o que já foi feito, por data.

- **[Feito] Processos passados para o formato do m-hbos 2.0**  
  _Frente 2 · Ferramenta de processos_  
  _origem: Claude, conversa de 23/12/2026_

  47 processos, 2 fluxos e 19 rotinas e gatilhos convertidos. Nenhum texto de etapa se perdeu. A ferramenta foi refeita no formato novo.
