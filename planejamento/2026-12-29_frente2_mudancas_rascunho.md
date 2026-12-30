# Frente 2 — rascunho das mudanças no artefato "Processos da agência" (30/12/2026)

**Situação:** [Proposta] do Claude, versão 2, sem decisão aberta, esperando a aprovação final do Marcus. Versão 2 (30/12, depois das respostas do Marcus de 22h00 a 22h08 do dia 29, registradas no fim do arquivo de grupos). Nada foi alterado no artefato nem no GitHub.

**Escopo (decisão do Marcus, 30/12 00h49):** só os processos trabalhados desde 28/12 e a estrutura nova do mHBOS (fluxo vira bloco com regras, receitas, as duas memórias). Os outros processos ficam como estão, só com a troca do nome "fluxo" por "bloco". Não entra completar as etapas sem entrega nem revisar os outros processos.

**Fontes conferidas:** ata de 29/12 (itens 1 a 136); "Decisões do Marcus (29/12 à noite)" no fim de 2026-12-29_frente2_artefato_grupos.md; conversa do canal de 29/12 21h40 a 30/12 00h50; arquitetura de context e centralizador; MOTOR.md §11, FORMATOS.md e CONTRATOS.md da 2.2; resultado das rodadas de teste; o artefato hoje (igual à cópia de 28/12).

**Tipos:** [Decisão] com a origem; [Pendência]; [Informação]; [Proposta] (minha, sem decisão). Em cada etapa: NOVO, ALTERAÇÃO, FICA COMO ESTÁ ou SAI.

---

## Parte A — Estrutura nova no artefato

### A1. Aba "Fluxos" vira "Blocos" — ALTERAÇÃO
- [Decisão] Ata 41 e 124: só o nome muda; por dentro a tela continua com os processos, as ligações e a informação compartilhada.
- NOVO: quadro "Regras" em cada bloco, com: precisa de; começa quando; recebe; ao terminar grava (fatos e itens novos); tempo estimado em dias úteis. Formato do bloco da 2.2.
- [Informação] "Fluxo" deixa de ter tela. Na 2.2 é só o nome do caminho de blocos de um contrato, que existe quando o trabalho roda (decisão de 29/12 18h35). A aba Blocos ganha uma frase dizendo isso.

### A2. Aba "Receitas" — NOVO
- Um cartão por receita: os blocos, cada um "uma vez" ou "por período", e o prazo do período quando tiver (decisão de 29/12 18h17 e 18h42).

### A3. As duas memórias — NOVO
[Decisão] 29/12 21h03–21h14, ideia do Marcus, coisa de processos e não do mHBOS: cada parte tem um processo dono e um ponto de aprovação.

| Memória | Parte | Processo dono (o único que grava) | Quem aprova | Quem manda mudança para o dono |
|---|---|---|---|---|
| Memória da marca (fixa) | nome, logo, cores, fontes, tom de voz, posicionamento e o resto do entendimento | Atualizar a memória da marca | Você, no ponto "Aprovar as mudanças na memória" | Entendimento da marca (pela Avaliação), Preparação do serviço, Identidade visual: desenvolvimento e manual, Sistema visual para o digital, Extrair o sistema visual do cliente, Avaliação do cliente (propostas) |
| Memória estratégica (flexível) | estratégia de conteúdo (do cliente) | Estratégia de conteúdo da marca, na última etapa, logo depois do ponto | Você, no ponto "Conferir a estratégia". [Decisão] 29/12 22h07: o cliente não aprova a estratégia | — |
| Memória estratégica | estratégia de marketing (da InovaClínicas) | Estratégia de marketing da agência, na última etapa, logo depois do ponto | Você, no ponto "Aprovar a estratégia" | — |
| Memória estratégica | aprendizados do mês | [Pendência] sem dono no MVP | — | O Resumo mensal de métricas, quando as métricas voltarem (decisão de 29/12 21h19) |

Quem lê: a Agenda mensal de conteúdos lê a memória da marca e a estratégia de conteúdo; o Calendário de marketing lê a memória da marca e a estratégia de marketing da InovaClínicas. O Post estático e o Escolher template leem a memória da marca e recebem a direção da estratégia pelo item da agenda ou do calendário ([Decisão] 29/12 22h46).

[Informação] São duas partes, porque no mHBOS cada parte tem um dono só, e as duas estratégias são processos diferentes (ata 23).

### A4. Cadastro do cliente — NOVO
- Campo "fictício ou real" (ata 51; decisão de 29/12 21h41).
- [Decisão] 29/12 21h16: o campo "quem publica" não entra no MVP.

### A5. Rotinas e gatilhos — ALTERAÇÃO de 5 dos 20
- au_15 (Posts da agência, toda semana): SAI, com o processo (ata 28).
- au_16 (Resumo mensal de métricas, todo mês): DESLIGADO, métricas fora do MVP (decisão de 29/12 21h19).
- au_17 (pagamento confirmado começava o fluxo de serviços): ALTERAÇÃO. Passa a aplicar a receita "Contrato" no cliente do pagamento (ver B1).
- au_19 (Conteúdo do mês, todo mês): SAI. A agenda de cada mês nasce pela receita de Social media, "por período" (teste 12).
- au_20 (Avaliação com mudanças propostas começa o Atualizar a memória): ALTERAÇÃO. Vale só para as avaliações de blocos que não terminam no Atualizar (ex.: Lego de post). Nos blocos de entrada, as propostas da Avaliação vão junto para o Atualizar do próprio bloco, para não rodar duas vezes.
- Os outros 15 ficam como estão.

### A6. Exportação para o formato do mHBOS — ALTERAÇÃO
- Corrigir o apelido em maiúscula ({{pA.x}}), que barra a Avaliação do cliente e o Atualizar a memória da marca (teste 2).
- Exportar blocos com regras, receitas, partes da memória, "recomeça a partir de" e "quem faz vem do cliente" no formato da 2.2.

### A7. Tags — NOVO
[Decisão] Pedido do Marcus, 30/12 00h58: sistema de tags no artefato; os blocos também recebem tags (00h58, "Os blocos"); outras coisas também poderão, no futuro.

**Como funciona**
- Lista de tags editável, num cartão "Tags" na aba Catálogos: criar, renomear e apagar. Renomear muda em todo lugar. Apagar pede confirmação e diz em quantos processos e blocos a tag está.
- Processos e blocos podem ter várias tags. Elas aparecem como pílulas pequenas no cartão de cada um e são escolhidas na página de cada um.
- As abas Processos e Blocos ganham filtro por tag, em pílulas, junto com os filtros que já existem. Dá para escolher mais de uma tag.
- Visual dos seus sistemas: fundo cinza-claro, cartões brancos arredondados, botões azuis em pílula, filtros em pílula; funciona no celular.
- [Informação] Tags são só da ferramenta da agência. Não vão para o formato do mHBOS na exportação, porque o mHBOS não tem tags.

**Tags iniciais**
- "Fase 1 concluída": passou pela entrevista e pelo levantamento de requisitos.
- "Produção janeiro": vai para a produção no próximo mês.

**Processos que recebem as duas tags (28)** (trabalhados desde 28/12, ou na entrevista de 23/12, e usados nos blocos de janeiro):
- Começo e entrada: Abrir o cliente, Onboarding de cliente, Questionário da marca (sem identidade visual), Questionário da marca (com identidade visual), Entendimento da marca, Ajuste do entendimento da marca, Avaliação do cliente, Atualizar a memória da marca.
- Caso fictício: Ficha de cliente fictício.
- Preparação e identidade: Preparação do serviço (comum a todos), Identidade visual: pesquisa e direções, Identidade visual: desenvolvimento e manual, Sistema visual para o digital, Extrair o sistema visual do cliente.
- Social media: Estratégia de conteúdo da marca, Agenda mensal de conteúdos, Escolher template no acervo, Post estático, Publicar e registrar.
- Marketing da InovaClínicas: Estratégia de marketing da agência, Calendário de marketing do mês seguinte.
- Acervo: Registrar o asset, Priorizar a fila, Reproduzir o asset, Teste de fidelidade, Entrar no Acervo de uso, Apontar as peças do caso, Revisão do acervo.

**Ficam sem tag por enquanto:**
- Criar a grade de social media, Criar o mockup de identidade e Gerar imagens da clínica: são só rascunho, sem a fase 1 (ata 55 e 18).
- Resumo mensal de métricas: fora do MVP.
[Decisão] 29/12 22h05: Alteração da identidade visual e Alteração de arte levam só "Produção janeiro" (a Alteração da estratégia saiu). No total: 28 processos com as duas tags e 2 só com "Produção janeiro".

**Blocos que recebem "Produção janeiro":** Abrir o cliente, Onboarding, Entrada sem identidade, Entrada com identidade, Ficha do caso, Preparação do serviço, Identidade visual, Estratégia de conteúdo, Agenda do mês, Lego de post, Publicação do mês, Estratégia da agência, Calendário do mês, Registro, Reprodução, Peças do caso, Revisão do acervo. Grade de social media e Mockup de identidade ficam sem tag até o miolo deles ser desenhado. [Proposta] "Fase 1 concluída" fica só nos processos, porque os blocos não passaram por entrevista.

**O campo "Revisão" de cada processo** — SAI. [Decisão] 29/12 22h05: a tag "Fase 1 concluída" fica no lugar dele. A data da entrevista vai para as anotações do processo (ex.: "Fase 1 concluída em 23/12/2026"), e o índice e a página do processo passam a mostrar a tag.

---

## Parte B — Processos e blocos, na ordem em que o trabalho acontece

### B1. Começo do contrato

**Abrir o cliente** — ALTERAÇÃO (decisão de 29/12 21h41)
- Descrição nova: Prepara a casa de um cliente novo, só no primeiro contrato: a pasta do cliente e a memória da marca em branco. Termina com você dizendo se ele já tem identidade visual, o que decide o bloco de entrada.
- Recebe: cliente (assunto). O contrato sai: a subpasta do contrato agora é do Onboarding.
- Etapas:
  1. Criar as pastas do cliente no Drive (automática) — FICA COMO ESTÁ.
  2. Abrir a memória da marca (automática) — ALTERAÇÃO, era "Criar a ficha da marca": cria a memória da marca em branco, ligada ao cliente, com o nome e o link da pasta. Quem preenche é o Atualizar a memória da marca, depois do Entendimento.
  3. Registrar os acessos do cliente — SAI.
  4. Cadastrar o cliente nas ferramentas internas — SAI.
  5. Ponto "Tem identidade visual?" — ALTERAÇÃO: a instrução continua (se já tem logo, cores e fontes, "com identidade", mesmo que vá contratar uma nova); acrescenta que a resposta decide o bloco de entrada e que no caso fictício é sempre "sem identidade". Não cita mais acessos.
- Resultados: com_identidade, sem_identidade (FICA).
- Antes: pagamento do primeiro contrato. Depois: Onboarding de cliente.

**Onboarding de cliente** — ALTERAÇÃO (decisão de 29/12 21h01)
- Descrição nova: Roda a cada contrato, depois do pagamento. Cria a subpasta do contrato, confere o contrato e põe os serviços contratados na lista do cliente. Pastas gerais, briefing e ficha saíram: o Abrir o cliente e o bloco de entrada fazem isso.
- Recebe: cliente (assunto), contrato.
- Etapas:
  1. NOVO: Criar a subpasta do contrato (automática), dentro da pasta do cliente. Ex.: "Dra. Ana / Contrato 2 - Site".
  2. SAI: Conferir as pastas do cliente no Drive.
  3. SAI: Enviar o briefing geral e receber as respostas.
  4. SAI: Resumir o briefing na ficha do cliente.
  5. SAI: Ficha do cliente conferida.
  6. FICA, com instrução nova: Conferir os projetos do contrato. Confere que cada item do contrato corresponde a um serviço com receita.
  7. ALTERAÇÃO, vira o ponto do processo: Conferir os serviços do contrato. Você confirma a lista de serviços que vão entrar.
  8. NOVO: Pôr os serviços na lista (automática). Aplica a receita de cada serviço confirmado, com a Preparação do serviço refeita neste contrato. Com Social media, aplica também a receita "Publicação", porque é cliente real. No primeiro contrato, põe também na lista o bloco de entrada que a sua resposta no Abrir o cliente escolheu.
- Antes: Abrir o cliente (1º contrato) ou o pagamento (contratos seguintes). Depois: bloco de entrada (1º contrato) e Preparação do serviço.

**Preparar pastas e acessos internos** — SAI (decisão de 29/12 21h26).

**Bloco Abrir o cliente** — NOVO. Um processo. Precisa de: nada. Grava: "cliente aberto", com a resposta do ponto. [Proposta] 1 dia.

**Bloco Onboarding** — NOVO. Um processo. Precisa de: cliente aberto. Grava: "contrato conferido". [Proposta] 1 dia.

**Receita "Contrato"** — NOVO, aplicada pelo gatilho do pagamento (au_17): Abrir o cliente (uma vez; no segundo contrato já está atendido, porque o cliente já foi aberto) e Onboarding (a cada contrato).

### B2. Entrada do cliente (dois blocos)

[Decisão] 29/12 21h23–21h24, ideia do Marcus.

**Bloco Entrada sem identidade** — NOVO (o fluxo "Entrada do cliente" se divide em dois)
- Processos e ligações: Questionário da marca (sem identidade visual) → Entendimento da marca → Avaliação do cliente → se pedir alteração maior, Ajuste do entendimento da marca e volta para a Avaliação; se alteração pontual, Ajuste e segue → Atualizar a memória da marca.
- Precisa de: cliente aberto. Grava: "marca entendida". Caso fictício sempre aqui. [Proposta] 5 dias.

**Bloco Entrada com identidade** — NOVO
- Processos e ligações: Questionário da marca (com identidade visual) → Entendimento da marca → Avaliação do cliente → Ajuste do entendimento, se pedir → Extrair o sistema visual do cliente → Atualizar a memória da marca, com o entendimento aprovado e o sistema visual juntos (uma aprovação só). [Decisão] 29/12 22h00.
- Precisa de: cliente aberto. Grava: "marca entendida" e "sistema visual extraído". Roda também quando o cliente vai contratar identidade nova; nesse caso, os serviços do mesmo contrato esperam a identidade nova (decisão de 29/12 22h01, mHBOS 2.3). [Proposta] 6 dias.

**Questionário da marca (sem identidade visual)** — ALTERAÇÃO (decisão de 29/12 21h21)
- Etapa "Receber as respostas": quem responde vem do cliente. No real, o cliente, como hoje. No fictício, a IA responde como a dona da clínica, a partir da Ficha de cliente fictício, com respostas coerentes com a persona e com a mesma profundidade de um cliente real. Etapas "Separar o link" e "Enviar ao cliente" ficam só no real.
- Na InovaClínicas, quem responde é você.

**Questionário da marca (com identidade visual)** — FICA COMO ESTÁ. O fictício nunca passa aqui.

**Entendimento da marca** — FICA COMO ESTÁ (passou pela entrevista em 23/12). [Informação] Ele não grava a memória: o que ele escreve vai pela Avaliação para o Atualizar a memória da marca.

**Ajuste do entendimento da marca** — FICA COMO ESTÁ.

**Avaliação do cliente** — ALTERAÇÃO
- Recebe a peça como arquivo ou link (teste 3): posts e peças (arquivo), a apresentação do entendimento e as páginas (link). [Decisão] 29/12 22h07: a aprovação do cliente é para a peça visual; a estratégia não passa mais por aqui. O Entendimento da marca continua passando.
- Etapa "Enviar ao cliente": [Decisão] 29/12 23h14: uma avaliação por post; os posts do mês vão juntos ao cliente, e cada resposta é registrada na avaliação do seu post. Substitui "vão em lote, não post a post".
- Etapa "Registrar a resposta": quem aprova vem do cliente. No fictício e na InovaClínicas, é você (ata 50).
- Etapa "Propor mudanças na memória da marca": FICA COMO ESTÁ.

**Atualizar a memória da marca** — ALTERAÇÃO
- Descrição: dono da memória da marca (a fixa). Não grava a estratégia de conteúdo, que é da memória estratégica.
- Recebe mudanças de várias origens (lista em A3), com a origem dita em cada uma.
- Etapas: FICAM COMO ESTÃO.

### B3. Caso fictício

**Ficha de cliente fictício** — ALTERAÇÃO (ata 26, 51, 89, 101, 25; decisões de 29/12)
- Descrição nova: Cria a clínica inventada de um caso novo, a partir do perfil que o Calendário de marketing pediu, e abre o caso.
- Recebe: o perfil do caso (do Calendário): nicho, cidade, estilo e os serviços, em ordem.
- Etapas:
  1. Definir o tipo de clínica e o objetivo do teste — SAI. O perfil vem do Calendário.
  2. Criar a persona e a ficha (IA) — ALTERAÇÃO: instrução nova. A IA constrói a clínica como uma pessoa de verdade: quem é a dona, a história, o público, como fala, o que quer da marca, do que gosta e do que não gosta, concorrentes da cidade e um problema real de comunicação. Precisa ser rica e coerente, porque a IA vai responder como essa clínica no questionário da marca, no questionário do serviço e na conversa da estratégia. Varia de verdade em relação aos casos anteriores (ata 5). Não cria identidade visual: o caso começa sem identidade (ata 4).
  3. Aprovar a ficha (ponto seu) — FICA.
  4. Cadastrar como cliente fictício — ALTERAÇÃO, automática: abre o caso com o campo "fictício", põe na lista o Abrir o cliente, a Entrada sem identidade, a receita de cada serviço pedido (sem a receita "Publicação": os posts do caso não são publicados) e, no fim, as Peças do caso; liga o caso ao item do Calendário que o pediu.
- [Informação] A ficha da persona fica no caso e só a IA a usa para responder. O que a agência sabe da marca vem do Entendimento, como num cliente real.

**Bloco Ficha do caso** — NOVO, no assunto InovaClínicas. Um processo. Começa quando o Calendário põe o caso na lista. [Proposta] 1 dia.

### B4. Preparação e identidade visual

**Preparação do serviço (comum a todos)** — ALTERAÇÃO
- Etapa "Questionário do serviço com o cliente": quem responde vem do cliente (real: cliente; fictício: a IA, pela ficha; InovaClínicas: você). Entrega NOVA: o questionário do serviço respondido (teste 5). Lê a memória da marca, sem repetir o que o Questionário da marca já perguntou (a citação ao "briefing geral do Onboarding" sai).
- Etapas "Confirmar escopo, prazo e número de revisões" e "Briefing e escopo conferidos": FICAM.
- Etapa "Registrar na ficha o que o cliente já tem": ALTERAÇÃO, vira "Mandar para a memória o que o cliente já tem": manda a mudança para o Atualizar a memória da marca, sem gravar direto.

**Bloco Preparação do serviço** — NOVO: Preparação → Atualizar a memória da marca (só se houver mudança). Precisa de: marca entendida. Grava: "preparação feita". Refeito a cada contrato. [Proposta] 2 dias.

**Identidade visual: pesquisa e direções** — ALTERAÇÃO: recebe o questionário do serviço da Preparação (teste 5) e lê a memória da marca. Etapas ficam.

**Identidade visual: desenvolvimento e manual** — ALTERAÇÃO: entrega a identidade como arquivo (teste 4). Etapas ficam.

**Alteração da identidade visual** — FICA COMO ESTÁ.

**Sistema visual para o digital** — ALTERAÇÃO: a etapa "Registrar na ficha" vira "Mandar para a memória": manda o sistema digital para o Atualizar a memória da marca, sem gravar direto.

**Extrair o sistema visual do cliente** — ALTERAÇÃO
- Descrição: lê os arquivos da identidade que o cliente mandou no Questionário da marca (com identidade visual) e manda fonte, cores, logo, grid e efeitos para a memória da marca. Só lê, não cria.
- Etapa "Reunir as peças aprovadas do cliente": ALTERAÇÃO, parte dos arquivos que vieram no questionário; pede mais só se faltar (os Figmas são seus, não do cliente; decisão de 29/12 21h41).
- Etapa "Extrair o sistema visual": ALTERAÇÃO, não grava na ficha; entrega para o Atualizar a memória da marca.
- Ponto "Sistema visual conferido": FICA.

**Bloco Identidade visual** — NOVO (sai do fluxo "Onboarding e serviços"): pesquisa e direções → desenvolvimento e manual → Avaliação do cliente → Alteração da identidade visual, se pedir → Sistema visual para o digital → Atualizar a memória da marca, com a identidade aprovada e o sistema digital juntos (uma aprovação só). Precisa de: preparação feita. Grava: "identidade aprovada". [Proposta] 8 dias.

**Receita "Identidade visual"** — NOVO: Preparação do serviço e Identidade visual, uma vez.

### B5. Social media

**Estratégia de conteúdo da marca** — ALTERAÇÃO
- Etapa "Levantar a marca": lê a memória da marca no lugar da ficha.
- Etapa "Conversa consultiva com o cliente": quem responde vem do cliente; no fictício, a IA como a clínica, pela ficha (decisão de 29/12 21h21).
- Ponto "Conferir a estratégia": entrega a estratégia aprovada (fecha a pendência de 23/12). Se você reprovar, escolhe de onde recomeça ("recomeça a partir de").
- NOVO, última etapa: Gravar na memória estratégica (automática), logo depois do ponto: grava a estratégia aprovada na parte "estratégia de conteúdo". [Decisão] 29/12 22h07: o mHBOS 2.2 já aceita, porque o ponto está no mesmo processo.
- Descrição: acrescenta que é trabalho interno; o cliente só dá informação na conversa consultiva e não aprova a estratégia.

**Registrar a estratégia na ficha da marca** — SAI (decisão de 29/12 22h07): a gravação virou a última etapa da Estratégia.

**Alteração da estratégia** — SAI (decisão de 29/12 22h07): sem a avaliação do cliente, não há pedido de mudança; a reprovação no ponto usa "recomeça a partir de".

**Bloco Estratégia de conteúdo** — ALTERAÇÃO (era fluxo): só a Estratégia de conteúdo da marca. Precisa de: preparação feita. Grava: "estratégia aprovada". [Proposta] 3 dias.

**Agenda mensal de conteúdos** — ALTERAÇÃO
- Etapa "Planejar a agenda do mês": lê a memória da marca e a estratégia de conteúdo (sem métricas no MVP). A entrega "agenda do mês" diz, para cada item, a data, o assunto da estratégia e o formato. No MVP só post estático (ata 13; carrossel e story são paralelos).
- Ponto "Aprovar a agenda": FICA.

**Escolher template no acervo** — NOVO (ata 32, 34, 35, 36, 72, 81)
- Descrição: antes de criar uma peça, procura no Acervo de uso um template que sirva. Criar do zero é exceção, com motivo. Até o primeiro asset reproduzido (previsto para março), quase sempre termina em "criar do zero".
- Recebe: a peça a criar (o item da agenda ou do calendário, com formato e assunto) e o cliente.
- Etapas:
  1. Template enviado por você? (você, opcional): se você já tem um template em mente, manda e o processo pula para o registro.
  2. Pré-selecionar candidatos (IA): lê só o texto das fichas de uso do Acervo de uso e escolhe 3 ou 4 que servem para esta clínica e esta peça, pensando em estilo, cores, nicho e no que dá para adaptar. Evita o que foi usado em posts próximos e prefere o pouco usado (rodízio). Só então olha as prévias dos candidatos. Diz qual escolheria e por quê, e quando nenhum serve, diz por que vale criar do zero.
  3. Escolher (ponto seu): um dos candidatos ou criar do zero.
  4. Registrar o uso (automática): anota no asset escolhido que ele foi usado, quando e em qual peça. É o único lugar que registra uso.
- Entrega: o template escolhido, ou "criar do zero" com o motivo.
- [Pendência] Ata 115: onde fica o Acervo de uso é da frente 4.

**Post estático** — ALTERAÇÃO
- Recebe: o item da agenda (teste 6) e o template escolhido, além do cliente.
- Etapas "Briefing da peça" e "Direção de arte": leem a memória da marca no lugar da ficha e tiram a direção estratégica do item (assunto, pilar e objetivo que a agenda ou o calendário deram); a direção de arte parte do template, quando houver ([Decisão] 29/12 22h46).
- Etapa "Ajustes finais e exportação": entrega o arquivo do post e a legenda.
- As outras etapas ficam.

**Alteração de arte** — FICA COMO ESTÁ.

**Bloco Lego de post** — ALTERAÇÃO (sai do fluxo "Conteúdo do mês"): Escolher template → Post estático → Avaliação do cliente → Alteração de arte, se pedir. Termina no post aprovado (ata 94). Já preparado para trocar o miolo pelo formato do item, mas no MVP só Post estático (ata 96, 13). Precisa de: nada além do que a agenda passa. Ao terminar grava: "post aprovado". Não põe publicação na lista: o que vem depois do post depende da combinação (decisão de 29/12 22h02). É o mesmo bloco para cliente real, caso fictício e InovaClínicas. [Proposta] 2 dias.

**Bloco Agenda do mês** — ALTERAÇÃO (sai do fluxo "Conteúdo do mês"): Agenda mensal. Precisa de: estratégia aprovada e identidade (aprovada ou sistema visual extraído; se o contrato tem identidade nova, espera ela, pela regra do mHBOS 2.3). Ao terminar grava: um Lego de post para cada item da agenda, e "conteúdo do mês aprovado" quando todos terminarem. Prazo de cada post: antes do começo do mês, porque os posts do mês vão juntos para o cliente aprovar (decisão de 29/12 23h14). Começa 3 dias úteis antes do prazo. [Proposta] 3 dias.

**Publicar e registrar** — ALTERAÇÃO (decisão de 29/12 21h16–21h19)
- Descrição nova: no dia do post, entrega o arquivo final e a legenda prontos; você posta à mão ou manda ao cliente, e marca o que aconteceu. A postagem é sempre manual no MVP. Só existe na combinação do cliente real e da InovaClínicas, nunca no caso fictício.
- Etapas:
  1. ALTERAÇÃO: Separar o arquivo final e a legenda (automática): junta a versão aprovada e a legenda.
  2. ALTERAÇÃO, era "Publicar no dia marcado": Postar ou mandar ao cliente (você), no dia do post. Se a aprovação estiver antiga, confirma antes.
  3. ALTERAÇÃO, era "Registrar o link": Marcar entregue, postado ou os dois (você). Quando postado, guarda o link e a descrição do visual para o histórico.
- Resultados: entregue, postado, entregue e postado.

**Bloco Publicação do mês** — NOVO, um por mês: um Publicar e registrar para cada post aprovado do mês, cada um com a data do seu post; você posta no dia. Precisa de: "conteúdo do mês aprovado". [Proposta] o mês inteiro, prazo no último post.

**Receita "Social media"** — NOVO, a produção, igual para real, fictício e InovaClínicas: Preparação do serviço e Estratégia de conteúdo (uma vez); Agenda do mês (por período, mensal, prazo 3 dias antes do mês). Sem métricas no MVP.

**Receita "Publicação"** — NOVO, só na combinação do cliente real (e da InovaClínicas): Publicação do mês (por período, mensal). O Onboarding aplica junto com a de Social media, no mesmo contrato. O caso fictício não recebe esta receita: depois da produção, os posts dele vão para os blocos de marketing da InovaClínicas (decisão de 29/12 22h02).

**Resumo mensal de métricas** — FICA COMO ESTÁ, fora do MVP (decisão de 29/12 21h19; substitui a ata 29).

### B6. Marketing da InovaClínicas

[Informação] A InovaClínicas é um assunto como um cliente: você aplica as receitas à mão, e quem responde e aprova é você (ata 49, 86). Ordem do começo (ata 24): Estratégia de marketing da agência → Entrada com identidade e Identidade visual refeita → Calendário do primeiro mês.

**Estratégia de marketing da agência** — NOVO (ata 20, 21, 23, 87, 9, 25)
- Descrição: o que a InovaClínicas vende, para quem, por quais canais, quais padrões de post e a mistura entre portfólio, dicas, bastidores e depoimentos. Revista a cada 3 meses no começo; o Calendário avisa quando precisa antes. Sem entrevista com cliente.
- Etapas:
  1. Levantar o negócio (IA): lê a memória da marca da InovaClínicas, a estratégia anterior, o histórico de posts e de casos e o que mudou nos serviços. Público de partida: donos de clínica e profissionais de saúde que atendem sozinhos, de todas as especialidades.
  2. Propor a estratégia (IA): uma estratégia de verdade, com decisões e o porquê de cada uma, não um formulário. Quando é revisão, diz o que muda e por quê. Marca cada informação como decisão, hipótese ou pendência.
  3. Conversar e decidir (você): só quando precisa, para fechar o que é seu.
  4. Aprovar a estratégia (ponto seu). Se reprovar, escolhe de onde recomeça.
  5. Gravar na memória estratégica (automática), parte "estratégia de marketing".
- Entrega: a estratégia aprovada.
- [Pendência] Ata 15: a primeira definição dos padrões é sua e fica para mais à frente.

**Bloco Estratégia da agência** — NOVO: só a Estratégia de marketing da agência, que grava a parte "estratégia de marketing" na última etapa, logo depois do ponto. Grava: "estratégia da agência". [Proposta] 3 dias.

**Calendário de marketing do mês seguinte** — NOVO (ata 26, 27, 31, 89, 90; decisão de 29/12 21h19)
- Descrição: roda no começo de cada mês, para o mês seguinte, para dar tempo de produzir os casos.
- Etapas:
  1. Analisar o mês que passou (IA): conclusões, não tabela: o que foi postado, de quais casos e nichos, o equilíbrio entre serviços e o que ficou repetido; propõe mudar padrões. Sem resultados de métricas no MVP; eles entram quando as métricas voltarem.
  2. Montar o calendário (IA): distribui os padrões pelas semanas, alternando serviços e nichos, encaixando as datas do mês (feriados e datas da saúde) e dizendo de onde vem cada post (caso que já existe ou caso novo). Puxa do acervo o pouco ou nunca usado.
  3. Definir os casos novos (IA): perfil de cada clínica fictícia, variado pelo histórico (nicho, cidade, estilo), e quais serviços, em que ordem, conferindo se dá tempo.
  4. Aprovar o calendário (ponto seu), junto com as mudanças de padrão (ata 14).
- Lê: a memória da marca e a estratégia de marketing da InovaClínicas, os padrões, o histórico de posts, os casos, as clínicas fictícias, as datas do mês e o acervo.
- Entrega: o calendário, com os posts e os casos novos.
- [Pendência] Ata 30 (detalhar) e ata 15 (padrões), para mais à frente.

**Bloco Calendário do mês** — NOVO. Precisa de: estratégia da agência e a identidade da InovaClínicas (aprovada ou extraída; com a identidade refeita no mesmo pedido, espera ela, pela regra do mHBOS 2.3), porque a ata 24 põe a identidade refeita antes do primeiro Calendário. Ao terminar grava: um item Ficha do caso para cada caso novo; um Lego de post para cada post de dica, bastidor ou depoimento (com a InovaClínicas como dona, ata 12); os itens de Grade de social media e Mockup de identidade, cada um pedindo ao seu caso as peças aprovadas; e "conteúdo do mês aprovado" quando todos terminarem, que libera a Publicação do mês da InovaClínicas. Começa 3 dias úteis antes do prazo. [Proposta] 3 dias.

**Criar a grade de social media** — NOVO, só rascunho: recebe os posts aprovados de um caso; entrega a peça da grade. Miolo depois das suas imagens (ata 55).

**Criar o mockup de identidade** — NOVO, só rascunho: recebe a identidade aprovada de um caso; entrega a peça do mockup. Miolo depois (ata 55).

**Blocos Grade de social media e Mockup de identidade** — NOVOS: Escolher template → criar a peça → Avaliação (você) → Alteração de arte, se pedir. A grade espera todos os posts aprovados do caso; o mockup espera a identidade aprovada do caso. A publicação deles vem pela Publicação do mês da InovaClínicas. [Proposta] 1 dia cada.

**Gerar imagens da clínica** — NOVO, só rascunho (ata 18): imagens de uma clínica sem pessoas reais, com a sua skill, para o vídeo B de casos fictícios. Paralelo, para depois.

**Posts da agência em formatos fixos** — SAI, com a rotina au_15 (ata 28).

**Receita "Marketing da InovaClínicas"** — NOVO: Estratégia da agência (por período, a cada 3 meses) e Calendário do mês (por período, mensal, prazo no começo do mês). Você aplica junto com a receita "Publicação" e, no começo, com a "Identidade visual", no mesmo pedido, para o Calendário esperar a identidade refeita.

[Pendência] Ata 136: autorização do cliente real para o marketing, para quando você mandar usar trabalho de cliente real.

### B7. Acervo (setor novo "Acervo")

**Registrar o asset** — NOVO (ata 34, 72, 79, 127, 128)
- Etapas:
  1. Receber o asset (você): o arquivo ou link, no formato em que chegou (Figma, Canva, HTML, imagem, PDF, vídeo, link de site).
  2. Analisar e escrever a ficha de registro (IA): olha o asset com cuidado e diz categoria, papel na empresa, como reproduzir e o esforço. Avalia se casa com o estilo e o público da InovaClínicas; o que não casa fica fora, com o motivo.
  3. Aprovar o registro (ponto seu).
- Entrega: a ficha de registro.

**Priorizar a fila** — NOVO (ata 74, 78, 80)
- Etapa única (IA): põe o asset na fila da sua categoria, pela variedade: sobe o que traz algo que o Acervo de uso ainda não tem. O uso da produção não puxa a fila.
- [Informação] A ata põe a sua aprovação no Registro, antes da priorização (item 74), então a priorização não tem ponto.

**Reproduzir o asset** — NOVO (ata 75, 127, 129): refaz igual ao original, sem adaptar, no Figma; sites e landing pages também em HTML.

**Teste de fidelidade** — NOVO (ata 75, 131): compara original e reprodução nas mesmas medidas (sites no celular e no computador), com a comparação automática e a leitura da IA; corrige e testa de novo; depois de três voltas sem chegar lá, vai para você (ponto). Resultado no campo "Fidelidade ao original".

**Entrar no Acervo de uso** — NOVO (ata 72, 77): a IA olha a peça pronta uma vez e escreve a ficha de uso: estilo e clima, cores e tipos, para que clínicas e situações serve, o que dá para adaptar, a prévia e o uso começando em zero. O mesmo processo na Reprodução e nas Peças do caso.

**Apontar as peças do caso** — NOVO (ata 76): a IA aponta as peças do caso fictício que valem virar asset e por quê; você aprova (ponto).

**Revisão do acervo** — NOVO (ata 82): a cada 3 meses, junto com a estratégia da agência, a IA propõe aposentar o que nunca é escolhido, sempre fica de fora ou não casa mais com a estratégia ou a identidade; você aprova (ponto). Aposentado não é apagado e pode voltar.

**Blocos:**
- Registro — NOVO: Registrar o asset → Priorizar a fila. Você começa quando chegam assets. Ao terminar grava o item de Reprodução, com a prioridade e a categoria. [Proposta] 1 dia.
- Reprodução — NOVO: Reproduzir → Teste de fidelidade → Entrar no Acervo de uso. Uma reprodução por categoria de cada vez, na ordem da prioridade. [Proposta] 3 dias.
- Peças do caso — NOVO, no caso fictício: Apontar as peças → Entrar no Acervo de uso. Começa depois de todos os outros itens do caso. [Proposta] 1 dia.
- Revisão do acervo — NOVO: um processo, a cada 3 meses. [Proposta] 2 dias.

**Receita "Acervo"** — NOVO: Revisão do acervo, por período, a cada 3 meses.

[Pendência] Ata 115: onde a Fila e o Acervo de uso ficam guardados é da frente 4.

### B8. Fluxos que só trocam o nome
- "Peça gráfica avulsa": vira bloco, sem regras por enquanto (paralelo).
- "Onboarding e serviços do cliente": só troca o nome, para "Serviços do cliente (antigo)", e fica sem regras, como referência de papelaria, site, landing page e vídeo até cada um ser trabalhado. A entrada e a identidade dele são substituídas pelos blocos novos acima, e o centralizador não usa o antigo.

---

## Parte C — Conferência de coerência (refeita em 30/12, versão 2)

**O que mudou desde a versão 1, pelas respostas do Marcus (29/12, 22h00–22h08):**
1. Entrada com identidade: o Extrair o sistema visual vem antes do Atualizar a memória da marca, com uma aprovação só (22h00).
2. Identidade nova no mesmo contrato: os outros serviços esperam por ela; é a única regra que vai para o mHBOS 2.3 (22h01 e 22h08).
3. Publicação: o Lego de post é o mesmo para todos e termina no post aprovado; a publicação entra só na combinação do cliente real e da InovaClínicas, pela receita "Publicação"; o caso fictício segue para os blocos de marketing (22h02–22h04). Sem regra nova no mHBOS.
4. Estratégia de conteúdo sem aprovação do cliente: termina no ponto "Conferir a estratégia" e grava no próprio processo. Saem "Registrar a estratégia na ficha da marca" e "Alteração da estratégia" (22h07–22h08).
5. Tags: "Fase 1 concluída" substitui o campo "Revisão"; Alteração da identidade visual e Alteração de arte levam só "Produção janeiro" (22h05).

**Consequências que conferi e ajustei:**
1. Avaliação do cliente: sem a estratégia, ela recebe arquivo ou link (posts, peças, a apresentação do entendimento, páginas). O tipo "texto" saiu.
2. Blocos com avaliação depois disso: Entrada sem identidade, Entrada com identidade, Identidade visual, Lego de post, Grade e Mockup. O bloco Estratégia de conteúdo ficou com um processo só.
3. A estratégia da InovaClínicas não podia mais ir para a parte "estratégia de conteúdo", porque o Registrar saiu e cada parte tem um dono só. Ela virou uma parte própria, "estratégia de marketing", gravada pela Estratégia de marketing da agência depois do ponto dela. O Calendário lê essa parte.
4. Como a publicação não nasce mais do post, criei a "Publicação do mês": quando todos os posts do mês estão aprovados, nasce um Publicar e registrar para cada post, com a data dele. Combina com a sua decisão de mandar os posts do mês juntos para o cliente: eles ficam aprovados juntos. [Informação] O Publicar e registrar aparece quando o mês é aprovado, e a etapa de postar é no dia do post.
5. A grade da InovaClínicas espera só os posts do caso, porque o caso fictício não tem publicação. O problema da versão 1 (a grade esperando publicações que nunca acontecem) sumiu sem mudar o mHBOS.
6. A identidade refeita da InovaClínicas e o Calendário vão no mesmo pedido, para a regra do mHBOS 2.3 fazer o Calendário esperar a identidade nova (ata 24).
7. Tags: 28 processos com as duas tags e 2 só com "Produção janeiro"; 17 blocos com "Produção janeiro" (o bloco Publicação virou Publicação do mês).

**Conferido de novo, sem mudança:** todo "precisa de" tem um bloco que grava aquilo (cliente aberto, marca entendida, preparação feita, identidade aprovada, sistema visual extraído, estratégia aprovada, estratégia da agência, conteúdo do mês aprovado, peças do caso pela ligação entre os assuntos); ninguém espera por si mesmo nem em círculo; cada parte da memória tem um dono só, que grava logo depois de um ponto no próprio processo, como o mHBOS 2.2 pede; nada depende de métricas nem de acessos de cliente; caso fictício sempre sem identidade e com a IA respondendo nos três lugares; você aprova no fictício; uma avaliação por post, posts do mês enviados juntos; Preparação refeita a cada contrato; Onboarding a cada contrato, Abrir o cliente só no primeiro; as 11 correções da versão 1 continuam valendo, menos a 2, que mudou pela decisão da estratégia.

---

## Parte D — Decisões fechadas na conferência

1. [Decisão] 29/12 22h46 (resposta do Marcus, repassada pelo canal): o Post estático lê a memória da marca e tira a direção estratégica do item que recebe: do item da Agenda mensal de conteúdos (no cliente) ou do Calendário de marketing (na InovaClínicas). A Agenda lê a estratégia de conteúdo; o Calendário lê a estratégia de marketing. Motivo: cada parte da memória tem um dono só, e o mesmo Post estático serve aos clientes e à InovaClínicas.

Não sobrou decisão aberta neste rascunho.

[Informação] O mHBOS 2.3 fica com uma regra só: se o contrato tem Identidade visual, os outros serviços esperam por ela.
