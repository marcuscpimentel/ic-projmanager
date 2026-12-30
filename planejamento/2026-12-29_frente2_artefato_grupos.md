# Frente 2 (Dev InovaClínicas) — atualização do artefato "Processos da agência": proposta de grupos (29/12/2026)

**Situação:** [Proposta] do Claude, esperando o Marcus. Nada foi alterado no artefato nem no GitHub.

**Base lida inteira:** o artefato hoje (página e dados: 61 processos 2.0, 5 fluxos, 20 rotinas e gatilhos; está igual à cópia de 28/12, a última mudança nos processos é de 23/12); a ata de 29/12 (itens 1 a 136); o planejamento da reorganização (esta é a etapa 4); a arquitetura de context e centralizador; o resultado das rodadas de teste da 2.2 (13 pontos); o MOTOR.md (§11) e o FORMATOS.md da 2.2; o buffer da frente 2 (pendências de 23/12).

**Tipos de informação:** [Decisão] (já decidido por você, com o item), [Pendência], [Informação], [Proposta] (sugestão minha, sem decisão).

**Legenda de cada processo:** NOVO, ALTERAÇÃO, FICA COMO ESTÁ ou SAI. "Ata 26" = item 26 da ata de 29/12. "Teste 6" = ponto 6 do resultado das rodadas de teste.

---

## Como o trabalho anda

[Proposta] Um grupo por vez, nesta ordem. Em cada grupo: eu transcrevo no chat o que muda em cada processo e em cada bloco, você decide, e só então eu altero o artefato. No fim de todos os grupos, a cópia do ic-processos e o prompt do Antigravity (com o nome novo do repositório).

[Proposta] Ordem: primeiro a ferramenta (grupo 0), porque sem ela não há onde guardar as regras dos blocos e as receitas. Depois os grupos na ordem em que o trabalho acontece (entrada, identidade, social media), porque cada um usa o que o anterior grava. Por último, o que não entra agora (paralelos e administrativo).

---

## Grupo 0 — A ferramenta: como o artefato mostra blocos, receitas e fluxos (só o necessário)

- **Aba "Fluxos" passa a se chamar "Blocos"** — ALTERAÇÃO. A tela por dentro fica igual (processos, ligações, informação compartilhada). Motivo: ata 41 e 124 ("alterando só o necessário").
- **Cada bloco ganha um quadro "Regras"** — NOVO. Mostra: precisa de; começa quando; recebe; ao terminar grava (fatos e itens novos); tempo estimado em dias úteis. Motivo: ata 95, 44, 62; formato do bloco da 2.2.
- **Aba nova "Receitas"** — NOVO. Um cartão por serviço, com a lista dos blocos, cada um marcado "uma vez" ou "por período", e o prazo do período quando tiver. Motivo: decisão de 29/12 18h17 e 18h42 (arquitetura).
- **Partes da memória da marca (context)** — NOVO, um cartão pequeno na aba Receitas: cada parte, o processo dono e o ponto que aprova. Motivo: ata 107; context da 2.2 (cada parte tem processo dono e ponto antes de gravar).
- **Fluxo** — sem tela. [Informação] Na 2.2, "fluxo" é só o nome do caminho de blocos de um contrato, que existe quando o trabalho roda. No artefato aparece só uma frase de explicação na aba Blocos. Motivo: decisão de 29/12 18h35.
- **Rotinas e gatilhos** — ALTERAÇÃO de 4 itens, feita nos grupos em que cada um aparece: au_15 (Posts da agência) SAI; au_19 (Conteúdo do mês, todo mês) e au_16 (métricas, todo mês) passam para a receita de Social media, "por período"; au_17 (pagamento confirmado começava o fluxo de serviços) passa a começar o Onboarding (ver decisão 1). Os outros 16 ficam como estão. Motivo: teste 12.
- **Exportação para o formato do mHBOS** — ALTERAÇÃO. Corrigir o apelido em maiúscula ({{pA.x}}), que hoje barra a Avaliação do cliente e o Atualizar a memória da marca; exportar bloco, regras, receitas, "recomeça a partir de", "quem faz vem do assunto" e a leitura da memória da marca no formato da 2.2. Motivo: teste 2; FORMATOS 2.2.
- **Campo "fictício ou real" e campo "quem publica" no cadastro do cliente** — NOVO (são do cadastro, não da memória). Motivo: ata 51; pendência de 23/12 "quem publica".
- [Pendência] Ata 125 (um centralizador dentro do artefato) continua aberta. Não entra nesta etapa.

---

## Grupo 1 — Entrada do cliente (real e fictício)

| Processo | O quê | Motivo |
|---|---|---|
| Onboarding de cliente | ALTERAÇÃO: fica só com o contrato (conferir os projetos do contrato e pôr os serviços contratados na lista); pastas e briefing saem, porque o Abrir o cliente e o Questionário já fazem | Ata 101; pendência de 23/12 "o que fazer com o Onboarding antigo"; ver decisão 1 |
| Abrir o cliente | ALTERAÇÃO: preenche o campo fictício ou real; "criar a ficha da marca" vira "abrir a memória da marca"; no fictício a resposta "tem identidade?" é sempre não | Ata 51, 52, 4; teste 6 (passar a marca aos questionários) |
| Questionário da marca (sem identidade visual) | ALTERAÇÃO: no fictício, a IA responde como a clínica, a partir da ficha | Ata 59, por extensão; ver decisão 4 |
| Questionário da marca (com identidade visual) | FICA COMO ESTÁ (fictício nunca tem identidade) | Ata 4 |
| Entendimento da marca | FICA COMO ESTÁ | Já passou pela entrevista em 23/12 |
| Ajuste do entendimento da marca | FICA COMO ESTÁ | Já passou pela entrevista em 23/12 |
| Avaliação do cliente | ALTERAÇÃO: recebe a peça como arquivo, texto ou link; no fictício quem aprova é você; uma avaliação por post, os posts enviados juntos, cada resposta registrada separada (etapa "Enviar ao cliente") | Teste 3, teste 13, ata 50 |
| Atualizar a memória da marca | ALTERAÇÃO: vira o dono das partes da memória (context), recebe mudanças de várias origens | Ata 107; teste 7; ver decisão 2 |
| Ficha de cliente fictício | ALTERAÇÃO: o perfil vem do Calendário (não é mais você que define o tipo de clínica); conversa com você só quando preciso; no fim abre o caso (Abrir o cliente) e põe na lista os serviços que o Calendário escolheu | Ata 26, 51, 89, 101, 25 |

**Bloco Entrada do cliente** (hoje fluxo "Entrada do cliente") — ALTERAÇÃO: nome e regras. Precisa de: nada. Ao terminar grava: marca entendida (e, se o cliente já tem identidade, o item Extrair o sistema visual; ver decisão 5). Feito uma vez por cliente: no segundo contrato não se refaz. Motivo: ata 41, 101; arquitetura 18h39.

---

## Grupo 2 — Preparação do serviço e Identidade visual

| Processo | O quê | Motivo |
|---|---|---|
| Preparação do serviço (comum a todos) | ALTERAÇÃO: recebe quem responde (pessoa no real, IA no fictício); entrega o questionário do serviço; "registrar na ficha" passa a mandar a mudança para a memória da marca | Ata 59; teste 9, teste 5, teste 7 |
| Identidade visual: pesquisa e direções | ALTERAÇÃO: passa a receber o questionário do serviço da Preparação | Teste 5 |
| Identidade visual: desenvolvimento e manual | ALTERAÇÃO: entrega a identidade como arquivo, não como texto | Teste 4 |
| Alteração da identidade visual | FICA COMO ESTÁ | — |
| Sistema visual para o digital | ALTERAÇÃO: "registrar na ficha" passa a mandar a mudança para a memória da marca | Teste 7 |

**Bloco Preparação do serviço** — NOVO (sai de dentro do fluxo "Onboarding e serviços"). Precisa de: marca entendida. Grava: preparação feita. Motivo: ata 40; quadro da ata seção 8.

**Bloco Identidade visual** — NOVO (sai de dentro do fluxo "Onboarding e serviços"): pesquisa → desenvolvimento → avaliação → alteração, se pedir → sistema visual para o digital. Precisa de: preparação feita. Grava: identidade aprovada. Motivo: quadro da ata seção 8.

**Receita Identidade visual** — NOVO: Entrada do cliente, Preparação do serviço, Identidade visual (todos "uma vez").

---

## Grupo 3 — Social media (cliente real, caso fictício e a própria InovaClínicas)

| Processo | O quê | Motivo |
|---|---|---|
| Estratégia de conteúdo da marca | ALTERAÇÃO: no fictício, a IA responde a conversa consultiva como a clínica; o ponto "Conferir a estratégia" diz o que entrega (a estratégia aprovada) | Ata 22, 88, 59; pendência de 23/12; ver decisão 4 |
| Registrar a estratégia na ficha da marca | SAI: a estratégia aprovada vai para o Atualizar a memória da marca | Teste 8; ver decisão 2 |
| Alteração da estratégia | FICA COMO ESTÁ | — |
| Agenda mensal de conteúdos | ALTERAÇÃO: a entrega "agenda do mês" passa a dizer, para cada item, a data e o formato, para virar um post cada | Pendência de 23/12 ("agenda do mês"); ata 102 |
| Escolher template no acervo | NOVO: ou você manda o template, ou a IA pré-seleciona 3 ou 4 lendo as fichas de uso e olhando só as prévias, diz qual escolheria e por quê, e você escolhe; registra o uso no fim; rodízio | Ata 32, 34, 35, 72, 81 |
| Post estático | ALTERAÇÃO: recebe o item da agenda e o template escolhido | Teste 6; ata 32 |
| Alteração de arte | FICA COMO ESTÁ | — |
| Publicar e registrar | ALTERAÇÃO: sai do fim do post e vira bloco próprio, no dia do post | Teste 10; ver decisão 3 |
| Entregar o arquivo final | NOVO, só se a decisão 3 for sim: quando quem publica é o cliente | Pendência de 23/12 "quem publica" |
| Resumo mensal de métricas | ALTERAÇÃO: roda também para a InovaClínicas e alimenta o Calendário | Ata 29, 27 |

**Bloco Estratégia de conteúdo** (hoje fluxo "Estratégia de conteúdo") — ALTERAÇÃO: o registro final passa a ser o Atualizar a memória da marca. Precisa de: preparação feita. Grava: estratégia aprovada.

**Bloco Agenda do mês** (sai do fluxo "Conteúdo do mês") — ALTERAÇÃO. Precisa de: estratégia aprovada e identidade (aprovada ou extraída). Ao terminar grava: um item de Lego de post para cada item da agenda, com o prazo na data do item, e "posts do mês prontos" quando todos terminarem. Motivo: ata 102; teste 12.

**Bloco Lego de post** (sai do fluxo "Conteúdo do mês") — ALTERAÇÃO: escolher template → post → avaliação → alteração de arte, se pedir. Termina no post aprovado. [Proposta] Já nasce preparado para trocar o miolo pelo formato do item (estático, carrossel, story), mas agora só com Post estático. Motivo: ata 13, 40, 94, 96.

**Bloco Publicação** — NOVO, se a decisão 3 for sim. Precisa de: o post aprovado. Começa no dia do post.

**Bloco Métricas do mês** — NOVO, um processo. Começa no último dia útil do mês. Grava: métricas do mês.

**Receita Social media** — NOVO: Entrada, Preparação, Estratégia ("uma vez"); Agenda do mês e Métricas do mês ("por período", mensal). Motivo: arquitetura 18h42; teste 12.

---

## Grupo 4 — Marketing da InovaClínicas

| Processo | O quê | Motivo |
|---|---|---|
| Estratégia de marketing da agência | NOVO: o que a agência vende, para quem, por quais canais, quais padrões de post e a mistura entre portfólio, dicas e bastidores; a cada 3 meses no começo; sem entrevista com cliente | Ata 21, 23, 87, 9, 25 |
| Calendário de marketing do mês seguinte | NOVO, com as 4 etapas da ata (analisar o mês, montar o calendário, definir os casos novos, sua aprovação) e o que ele lê; o detalhe fica para depois | Ata 26, 27, 31, 89; pendência 30 |
| Posts da agência em formatos fixos | SAI (e a rotina semanal dele, au_15) | Ata 28 |
| Criar a grade de social media | NOVO, só o nome, o que recebe e o que entrega; o miolo depois das suas imagens | Ata 54; pendência 55 |
| Criar o mockup de identidade | NOVO, igual à grade | Ata 54; pendência 55 |
| Gerar imagens da clínica | NOVO, só rascunho com o que a ata diz; usado no vídeo B, que é paralelo | Ata 18 |
| Responder mensagens do Instagram | FICA COMO ESTÁ | — |
| Anúncio pago | FICA COMO ESTÁ | — |
| Materiais para o comercial | FICA COMO ESTÁ | — |

**Blocos:** Estratégia da agência (a cada 3 meses, grava estratégia da agência); Calendário do mês (grava os itens dos casos novos para a Ficha de cliente fictício e os itens de post); Ficha do caso; Grade de social media e Mockup de identidade (escolher template → criar a peça → avaliação → alteração; esperam a peça aprovada do caso, pela ligação entre assuntos). Todos NOVOS. Motivo: ata 21, 26, 54, 67, 101.

**Receitas:** "Marketing da InovaClínicas" — NOVO: Estratégia da agência (por período, trimestral), Calendário e Métricas (por período, mensal). O caso fictício usa as mesmas receitas dos serviços (Identidade visual, Social media), com a IA respondendo, mais as Peças do caso no fim. A primeira vez da InovaClínicas passa pela receita Identidade visual (identidade da agência refeita). Motivo: ata 49, 24, 86, 76.

[Pendência] Ata 136: autorização do cliente real para aparecer no marketing; fica para quando você mandar usar trabalho de cliente real (ata 135).

---

## Grupo 5 — Acervo

[Proposta] Setor novo "Acervo" na ferramenta, ao lado de Clientes, Marketing, Comercial e Administrativo.

| Processo | O quê | Motivo |
|---|---|---|
| Registrar o asset | NOVO: a IA analisa, avalia se casa com o estilo e o público (o que não casa fica fora, com motivo) e escreve a ficha de registro; sua aprovação | Ata 34, 72, 79 |
| Priorizar a fila | NOVO: dentro de cada categoria, pela variedade; o uso não puxa a fila; sua aprovação | Ata 78, 80 |
| Reproduzir o asset | NOVO: refaz igual, no Figma (e HTML nos sites e landing pages) | Ata 129, 127 |
| Teste de fidelidade | NOVO: compara, corrige e testa de novo; depois de três voltas vai para você | Ata 75, 131 |
| Entrar no Acervo de uso | NOVO: a IA olha a peça uma vez e escreve a ficha de uso; o mesmo na Reprodução e nas Peças do caso | Ata 72, 77 |
| Apontar as peças do caso | NOVO: a IA aponta as peças do caso fictício que valem virar asset; sua aprovação | Ata 76 |
| Revisão do acervo | NOVO: a cada 3 meses, a IA propõe aposentar o que nunca é escolhido; sua aprovação; aposentado não é apagado | Ata 82 |

**Blocos** — NOVOS: Registro (registrar → priorizar; termina com o asset na fila); Reprodução (reproduzir → teste de fidelidade → entrar no Acervo de uso; uma reprodução por categoria de cada vez); Peças do caso (começa quando todos os serviços do caso terminam); Revisão do acervo. Motivo: ata 74, 75, 76, 82.

[Pendência] Ata 115: onde as duas bases (Fila e Acervo de uso) ficam guardadas é da frente 4. Aqui entram só os processos e os blocos.

---

## Grupo 6 — Paralelos (não entram agora, só viram blocos)

[Proposta] O fluxo grande "Onboarding e serviços do cliente" se divide em blocos, porque bloco é um serviço. Os processos de dentro FICAM COMO ESTÃO; cada bloco ganha só as regras (precisa de identidade aprovada ou sistema extraído, o que grava, o tempo). Motivo: ata 41, 104; quadro da ata ("paralelos que não entram agora").

- Blocos: Papelaria; Site institucional (com Publicar site ou landing page); Landing page (com Publicar); Vídeo (Preparação para vídeo; A: Captação + Edição A; B: Gerar imagens da clínica + Edição B); Extrair o sistema visual (só clientes reais); Peça gráfica avulsa (hoje fluxo, só muda o nome).
- Processos que FICAM COMO ESTÃO: Papelaria, Site institucional, Landing page, Publicar site ou landing page, Alteração de página, Preparação para vídeo, Captação do vídeo, Edição de vídeo A, Edição de vídeo B, Alteração do roteiro, Peça gráfica avulsa, Post carrossel, Story, Ajuste pontual.
- Extrair o sistema visual do cliente: ALTERAÇÃO pequena: "registra na ficha" passa a mandar a mudança para a memória da marca (teste 7).
- Receitas de Papelaria, Site, Landing page e Vídeo: NOVAS, iguais à de Identidade, trocando o último bloco.

---

## Grupo 7 — Administrativo, comercial e gestão

- Preparar pastas e acessos internos: SAI ou FICA (ver decisão 6).
- FICAM COMO ESTÃO: Medição de entrega, Fechamento da medição do pacote, Conferência mensal das parcelas, Renovação ou saída do contrato, Oportunidades, Planejamento e capacidade da agência, Fechamento do dia, Reunião assistida, Scrum diário, Correção de tarefa que falhou, Estruturar processo novo, Passar tarefa do manual para a IA, Retrospectiva, Incorporar uma skill nova; e os 5 do comercial.
- [Informação] O Planejamento e capacidade da agência vai poder ler os prazos do painel quando o mHBOS tiver o centralizador. Não muda agora.

---

## Resumo dos números

- NOVOS: 14 processos (13 certos e o "Entregar o arquivo final", que depende da decisão 3): Escolher template no acervo; Estratégia de marketing da agência; Calendário de marketing; Criar a grade; Criar o mockup; Gerar imagens da clínica; os 7 do acervo.
- ALTERAÇÃO: 16 processos (6 da entrada, 4 da identidade, 5 do social media, Extrair o sistema visual).
- SAEM: 3 (Posts da agência em formatos fixos, já decidido; Registrar a estratégia na ficha da marca, decisão 2; Preparar pastas e acessos internos, decisão 6).
- FICAM COMO ESTÃO: os outros 42.
- Blocos: 23 (8 dos clientes, 5 do marketing, 4 do acervo, 6 paralelos). Os 5 fluxos de hoje viram blocos; o "Onboarding e serviços" se divide.
- [Informação] As etapas que ainda não dizem o que entregam (teste 1) são completadas só nos processos que mexermos agora; nos outros, no ajuste fino de cada um.

---

## Decisões que são do Marcus

1. **Onboarding de cliente.** Hoje ele cria pastas, manda o briefing e resume na ficha, e isso repete o Abrir o cliente e o Questionário da marca. Proposta: o Onboarding fica só com o contrato (conferir os projetos do contrato e pôr os serviços contratados na lista), começa pelo pagamento confirmado e roda a cada contrato; o Abrir o cliente vem depois, dentro da Entrada do cliente, e só no primeiro contrato. Isso inverte a ordem escrita no quadro da ata (que punha o Abrir o cliente antes do Onboarding), e o motivo é o segundo contrato: o cliente que volta não precisa abrir de novo, mas o contrato novo precisa ser conferido. Sim ou não?

2. **Quem grava a memória da marca.** Sua regra de 23/12: só o processo "Atualizar a memória da marca" muda a memória, com um ponto seu antes. Seguindo ela, o "Registrar a estratégia na ficha da marca" sai, e as etapas "Registrar na ficha" da Preparação do serviço, do Sistema visual para o digital e do Extrair o sistema visual passam a mandar a mudança para o Atualizar a memória da marca. O custo é um ponto a mais seu a cada gravação, mesmo quando a peça já foi aprovada. A outra opção (o mHBOS 2.2 permite): cada parte da memória com o seu processo dono, e o ponto da própria peça vale para gravar. Recomendo manter sua regra: um processo só escreve tudo do mesmo jeito, e o registro de alterações fica uniforme. Mantém?

3. **Publicação dos posts de clientes.** Hoje o "Publicar e registrar" vem logo depois do post aprovado, e o quadro da ata não diz quando o post de cliente é publicado. Proposta: o post aprovado termina o Lego de post, e a publicação vira um bloco próprio que começa no dia do post; quando quem publica é a agência, roda o "Publicar e registrar"; quando é o cliente, roda um processo NOVO, "Entregar o arquivo final" (separado, por ser parecido mas diferente). Quem publica fica num campo do cadastro do cliente. Sim ou não?

4. **Caso fictício: quem responde no lugar da clínica.** A ata (item 59) diz que a IA responde a Preparação do serviço como a clínica. Proposta: a mesma regra vale para todas as etapas em que o cliente responde: o Questionário da marca (sem identidade visual), a "Conversa consultiva com o cliente" da Estratégia de conteúdo da marca e o "Questionário do serviço com o cliente" da Preparação. Quem aprova na Avaliação do cliente continua sendo você (item 50). Sim ou não?

5. **Cliente que já tem identidade e não contrata identidade.** Papelaria, Site, Social media e os outros serviços precisam de uma identidade. Proposta: quando o Abrir o cliente termina em "tem identidade visual", entra sozinho na lista o "Extrair o sistema visual do cliente", e os serviços começam com a identidade aprovada ou com o sistema visual extraído. Se o cliente não tem identidade e não contratou uma, nada começa e a conferência avisa. Sim ou não?

6. **Preparar pastas e acessos internos.** As etapas "Registrar quais acessos existem" e "Cadastrar o cliente nas ferramentas internas" já estão no Abrir o cliente ("Registrar os acessos do cliente" e "Cadastrar o cliente nas ferramentas internas"). Proposta: o processo sai. Sim ou não?

7. **A ordem dos grupos** (0 a 7, como acima). Sim, ou outra ordem?

## Decisões do Marcus (29/12 à noite)
- [Decisão] 21h01, decisão 1 (Onboarding): concordou com ajuste dele. Onboarding roda a cada contrato, depois do pagamento: etapa NOVA no começo cria (função automática) a subpasta do contrato dentro da pasta do cliente; depois confere o contrato e os serviços. Pastas gerais, briefing e ficha saem do Onboarding. Ordem no 1º contrato: Abrir o cliente (cria a pasta do cliente) → Onboarding → resto da Entrada (questionário, entendimento...). Contratos seguintes: só o Onboarding. Ex.: "Dra. Ana / Contrato 1 - Identidade"; em junho "Dra. Ana / Contrato 2 - Site".
- [Decisão] 21h03–21h14, decisão 2 (memória), ideia do Marcus, coisa de processos e não do core: a memória se divide em duas. (a) Memória da marca (fixa: nome, logo, cores, fontes, tom de voz, posicionamento): só o "Atualizar a memória da marca" grava, aprovação dele no ponto "Aprovar as mudanças na memória"; Entendimento da marca, Preparação do serviço ("o que o cliente já tem"), Sistema visual para o digital e Extrair o sistema visual mandam mudança para ele, sem gravar direto. (b) Memória estratégica (flexível), duas partes: "estratégia de conteúdo" — aprovada por ele no ponto "Conferir a estratégia" e pelo cliente na Avaliação do cliente (no fictício, ele); Alteração da estratégia volta para a Avaliação; aprovada, uma etapa automática grava (o "Registrar a estratégia na ficha da marca" fica só com essa gravação, sem ponto). "Aprendizados do mês" — dono Resumo mensal de métricas, grava depois do ponto "Aprovar os próximos passos". Agenda do mês e posts leem as duas memórias.
- [Decisão] 21h16–21h19, decisão 3 (publicação), ajustada pelo Marcus: no MVP a postagem é sempre manual. Um processo só, "Publicar e registrar" (ALTERAÇÃO), começa no dia do post, entrega o arquivo final e a legenda; ele posta ou manda ao cliente e marca entregue e/ou postado (quando postado, guarda o link). "Entregar o arquivo final" NÃO é criado; campo "quem publica" não é necessário agora (fecha a pendência de 23/12 para o MVP).
- [Decisão] 21h19: métricas fora do MVP ("manual não dá"; página pública do Instagram não serve). O Resumo mensal de métricas fica para depois (paralelos), junto com a ligação oficial da Meta como conector do mHBOS. Consequência: a parte "aprendizados do mês" da memória estratégica fica sem dono por enquanto; Agenda do mês e Calendário de marketing leem só a memória fixa e a estratégia; a rotina mensal de métricas (au_16) sai da receita de Social media no MVP.
- [Decisão] 21h21, decisão 4: no caso fictício a IA responde como a clínica, a partir da Ficha de cliente fictício, em: Questionário da marca (sem identidade visual), 'Questionário do serviço com o cliente' da Preparação do serviço e 'Conversa consultiva com o cliente' da Estratégia de conteúdo da marca. Quem aprova as peças continua sendo o Marcus.
- [Decisão] 21h23–21h24, decisão 5, ideia do Marcus: dois blocos de entrada. Abrir o cliente vem antes e a resposta "tem identidade visual?" decide qual começa. Bloco "Entrada com identidade" (NOVO): Questionário da marca (com identidade visual) → Entendimento da marca → Avaliação do cliente → Atualizar a memória da marca → Extrair o sistema visual do cliente; grava "marca entendida" e "sistema visual extraído". Bloco "Entrada sem identidade" (NOVO): Questionário da marca (sem identidade visual) → Entendimento → Avaliação → Atualizar a memória; grava "marca entendida"; caso fictício sempre aqui. Serviços começam com identidade aprovada OU sistema visual extraído. O Extrair roda também quando o cliente com identidade contrata identidade nova (o questionário com identidade levanta o que ele gosta e não gosta, e isso direciona a nova).
- [Decisão] 21h26, decisão 6: "Preparar pastas e acessos internos" SAI.
- [Decisão] 21h41, Abrir o cliente (ALTERAÇÃO): saem as etapas "Registrar os acessos do cliente" e "Cadastrar o cliente nas ferramentas internas" (Marcus usa as próprias contas de Figma e Drive, não as do cliente; não há ferramentas internas definidas; ele só envia posts e legendas ao cliente, e se postar é manual e registra). Fica: criar as pastas do cliente no Drive (automática) → abrir a memória da marca (automática, ex-"criar a ficha da marca") → ponto "Tem identidade visual?" (decide o bloco de entrada; no fictício é sempre não). Roda só no 1º contrato, antes do Onboarding. Campo NOVO "fictício ou real" no cadastro. Itens do ponto deixam de citar acessos.
- [Decisão] 21:58, NOVO no artefato, pedido do Marcus: sistema de tags. Lista de tags editável (criar, renomear, apagar); processos e blocos podem receber várias tags (outras coisas também podem, no futuro); filtro por tag em pílulas. Tags iniciais nos processos trabalhados desde 28/12: "Fase 1 concluída" (entrevista e levantamento de requisitos) e "Produção janeiro" (vão para a produção no próximo mês).
- [Pendência] Proposta: a tag "Fase 1 concluída" substitui o campo "Revisão" de cada processo, para não duplicar. Ainda sem resposta do Marcus.
- [Decisão] 22h00: na Entrada com identidade, o Extrair o sistema visual vem ANTES do Atualizar a memória da marca (entendimento e sistema visual entram juntos; uma aprovação só).
- [Decisão] 22h01 (mHBOS 2.3): se o mesmo contrato (pedido) tem Identidade visual, os outros serviços do contrato esperam a identidade nova aprovada; o sistema visual extraído só vale quando o contrato não tem identidade nova. Regra geral do mHBOS: 'se o pedido tem tal trabalho, espera por ele'.
- [Decisão] 22h02–22h04, ideia do Marcus (substitui a proposta de regra no mHBOS para "só cliente real"; NÃO entra na 2.3): um bloco de produção só, igual para real e fictício. Ex.: bloco Social media = estratégia, agenda do mês, post; termina na entrega do post aprovado. Depois dele entra outro bloco, conforme o caso: cliente real → bloco Publicação; caso fictício → blocos de marketing da InovaClínicas que usam esse conteúdo (ex.: grade, posts da agência). A diferença está só na combinação (receita), nunca em blocos duplicados por real/fictício. É esse o sentido dos blocos: reaproveitar e combinar, de forma inteligente e escalável.
- [Decisão] 22h05: a tag "Fase 1 concluída" substitui o campo "Revisão" de cada processo. Alteração da identidade visual, Alteração de arte e Alteração da estratégia levam só "Produção janeiro". Tags em 30 processos; 17 blocos com "Produção janeiro"; Grade, Mockup, Gerar imagens da clínica e Resumo mensal de métricas sem tag por enquanto.
- [Decisão] 22h07–22h08: a estratégia de conteúdo é trabalho interno e NÃO passa pela aprovação do cliente (aprovação do cliente é para a peça visual; o cliente só dá informação na "Conversa consultiva com o cliente"). A Estratégia de conteúdo termina no ponto "Conferir a estratégia" e grava na memória estratégica logo em seguida, no próprio processo (o mHBOS 2.2 já aceita; essa regra sai da 2.3). SAEM: "Registrar a estratégia na ficha da marca" e "Alteração da estratégia" (reprovação no ponto usa "recomeça a partir de"). O Entendimento da marca CONTINUA com a Avaliação do cliente. Versão 2.3 do mHBOS fica só com a regra "se o pedido tem Identidade visual, os outros serviços esperam por ela".
