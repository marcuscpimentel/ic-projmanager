# Buffer do ProjManager

Um buffer só para as cinco frentes, em árvore:
1. A frente, de 1 a 5, com os nomes novos de 29/12/2026: 1 Dev mHBOS; 2 Dev InovaClínicas; 3 Testes InovaClínicas; 4 Prod InovaClínicas; 5 ProjManager.
2. Os mesmos cinco grupos em todas as frentes: Regras · A fazer em fase específica · A fazer sem fase específica · Ligações com outras frentes · Informações, ideias e referências.
3. Subgrupos próprios de cada frente quando ajudam: nas Regras da frente 2, o assunto; em "A fazer em fase específica", no mHBOS, a fase do Git; nos processos, o processo e a etapa (entrevista, ajuste fino, testes); na produção, o replanejamento, o acervo (registro, fila, reprodução) e a execução.

Cada item a fazer diz com quem fica: Marcus, Claude ou os dois.

Um grupo sem item aparece vazio, para o padrão ficar igual. Não há ordem por prioridade. Os itens feitos saem do buffer e vão para o HISTORICO.md, com a data. Os itens das frentes 1 e 2 vieram do buffer do artefato "Processos da agência" em 27/12/2026. Atualizado em 30/12/2026 com a ata de 29/12 (`atas/2026-12-29_ata_marketing_e_blocos.md`, até o item 137, de 30/12), com as decisões da frente 2 de 29/12 (`planejamento/2026-12-29_frente2_artefato_grupos.md`) e com a esteira Dev → Teste → Prod decidida em 30/12. A antiga frente 3 (Acervo) e a antiga frente 4 (Produção) estão juntas na frente 4.

---

## Frente 1 — Dev mHBOS

### Regras

- **[Decisão] Contexts: dados que todo processo lê direto**  
  _Vindo da frente 2 · Registrar na ficha da marca, Avaliação do cliente · origem: Você, conversa de 23/12/2026_

  Context é um conjunto de informações que fica num lugar só e que todos os processos leem direto, sem cópia e sem passar de etapa em etapa, como o Context do React. Regras de todo context: só existe a versão atual; as mudanças vão para um registro de alterações único, que só cresce (estilo Delta); só um processo muda o context, sempre com um ponto seu antes de gravar. Os processos não leem o registro.

  [Informação] Está nas especificações desde a 2.2 (D-137, 29/12/2026), com uma diferença decidida em 29/12: o context tem partes, e cada parte tem o seu processo dono.

- **[Decisão] O mHBOS é independente da InovaClínicas**  
  _origem: Você, conversas de 23/12/2026 e de 29/12/2026 (20h14)_

  O mHBOS é totalmente independente da InovaClínicas; a agência aparece nele só como exemplo de teste. Os problemas dos processos são da frente 2. Os processos da agência entram no mHBOS só na fase 7, na instalação dela (D-133).

- **[Decisão] O plano de desenvolvimento não muda**  
  _origem: Você, conversa de 29/12/2026 (ata 119 e 120)_

  A próxima é a fase 3, que só começa quando você mandar. O que muda são as especificações (requisitos e desenho das fases 1 e 2).

- **[Decisão] A automação puxa de Prod**  
  _origem: Você, conversa de 30/12/2026 (ata 137)_

  O mHBOS anda separado da esteira manual da InovaClínicas. Quando o código estiver pronto, você junta aos poucos o que já roda em Prod e vai automatizando. A automação puxa de Prod, não de Dev.

### A fazer em fase específica

#### Antes da fase 3 (nas especificações)

Nenhum item. A 2.3 está na main desde 30/12 (pull request #12).

#### Fase 7 (instalação da agência)

- **[Informação] O brand-context é da agência**  
  _Vindo da frente 2 · origem: Você, conversa de 23/12/2026_

  O mecanismo do context entrou na 2.2. O conteúdo da agência (memória da marca e memória estratégica, com as suas partes) entra na fase 7, na instalação dela (D-133).

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] O que esta frente entrega para a frente 2:** o formato do mHBOS, hoje a 2.2 (bloco, regras, receita, context, "recomeça a partir de"). O artefato já exporta nesse formato desde 29/12.
- **[Informação] O que esta frente recebe da frente 2:** os processos da agência entram no mHBOS na fase 7, na instalação dela (D-133). As regras gerais que os processos pedem viram versões novas das especificações (exemplo: a 2.3).
- **[Decisão] O que esta frente recebe da frente 4:** o que já roda em Prod, que o Marcus junta aos poucos ao mHBOS para automatizar, quando o código estiver pronto (30/12, ata 137).

### Informações, ideias e referências

- **[Informação] Material de 29/12**  
  _origem: Claude, 30/12/2026_

  Proposta e decisões da arquitetura: `planejamento/2026-12-29_arquitetura_context_centralizador.md`.

---

## Frente 2 — Dev InovaClínicas

### Regras

#### Esteira

- **[Decisão] Dev é a primeira etapa da esteira manual**  
  _origem: Você, conversa de 30/12/2026 (ata 137)_

  O processo é definido aqui, testado em Teste (frente 3) e roda de verdade em Prod (frente 4), tudo à mão. Os testes, que eram a etapa (3) desta frente, passam para a frente 3. [Proposta] Um processo sai de Dev para Teste com a entrevista feita (tag "Fase 1 concluída") e o ajuste fino feito.

#### Blocos e receitas

- **[Decisão] O fluxo do artefato virou bloco**  
  _origem: Você, conversa de 29/12/2026 (ata 40, 41, 124)_

  Bloco é um lego de processos que faz sentido junto, com a avaliação e a alteração dentro dele. No artefato, "fluxo" mudou de nome para "bloco", alterando só o necessário. Cada serviço tem uma receita, com os blocos "uma vez" ou "por período". "Fluxo" ficou só como nome do caminho de blocos de um contrato.

- **[Decisão] Um bloco só para real e fictício**  
  _origem: Você, conversa de 29/12/2026 (22h02 a 22h04)_

  Os blocos de produção são iguais para cliente real e caso fictício. A diferença está só na combinação (receita), nunca em blocos duplicados. Exemplo: o bloco Social media termina na entrega do post aprovado; depois, no real, vem o bloco Publicação; no fictício, os blocos de marketing da InovaClínicas que usam esse conteúdo.

#### Aprovação do cliente

- **[Decisão] Toda aprovação do cliente é um processo próprio**  
  _Aprovação do cliente · Avaliação do cliente · origem: Você, conversa de 23/12/2026_

  O processo de trabalho termina na entrega (ex.: o post). O envio ao cliente é o processo “Avaliação do cliente”. Se houver alteração, é outro processo (ex.: “Alteração de arte”), e depois volta para a avaliação.

- **[Decisão] O conhecimento do cliente melhora a cada retorno**  
  _Aprovação do cliente · Avaliação do cliente, Entendimento da marca · origem: Você, conversa de 23/12/2026_

  A base de conhecimento do cliente nasce na fase inicial (questionário + Entendimento da marca). Em cada avaliação, o Claude propõe o que aprendemos com o retorno, e você aprova antes de gravar.

- **[Decisão] Dois tipos de alteração pedida pelo cliente**  
  _Aprovação do cliente · Avaliação do cliente, Alteração de arte, Ajuste pontual · origem: Você, conversa de 23/12/2026_

  Alteração pontual: faz e já finaliza, sem nova aprovação. Alteração maior: faz e volta para a Avaliação do cliente. Na Avaliação, a gente entende com o cliente qual é o tipo.

- **[Decisão] Ponto de ancoragem é seu; aprovação do cliente é processo**  
  _Aprovação do cliente · Avaliação do cliente · origem: Você, conversa de 23/12/2026_

  Quando é ponto de ancoragem dentro de um processo, quem decide é você. Quando é o cliente que aprova, é o processo “Avaliação do cliente”.

- **[Decisão] Toda avaliação melhora o conhecimento do cliente, sem desfazer o que está bom**  
  _Aprovação do cliente · Avaliação do cliente, Ajuste do entendimento da marca · origem: Você, conversa de 23/12/2026_

  Toda iteração contribui com o aprendizado: melhoria contínua. Não é para refazer o que já existe nem piorar o que já está bom.

- **[Decisão] Caso fictício: a IA responde como a clínica, e você aprova**  
  _origem: Você, conversa de 29/12/2026 (ata 50 e 59; decisão 4, 21h21)_

  No caso fictício, a IA responde como a clínica, a partir da Ficha de cliente fictício, no Questionário da marca (sem identidade visual), no "Questionário do serviço com o cliente" da Preparação do serviço e na "Conversa consultiva com o cliente" da Estratégia de conteúdo da marca. Toda Avaliação do cliente do fictício é sua.

#### Memória da marca

- **[Decisão] Duas memórias: a da marca (fixa) e a estratégica (flexível)**  
  _Atualizar a memória da marca, Avaliação do cliente · origem: Você, conversas de 23/12/2026 e de 29/12/2026 (decisão 2, 21h03 a 21h14) · alterada em 29/12_

  Regra de 23/12, que continua: cada memória fica num lugar só, sempre na versão mais atual, que todo processo lê; as mudanças vão para um registro de alterações único, que só cresce, com o texto novo completo das partes que mudaram, o porquê, a origem e quem aprovou. As tarefas não leem o registro.

  Alteração de 29/12: a memória se divide em duas. (a) Memória da marca (fixa: nome, logo, cores, fontes, tom de voz, posicionamento): só o "Atualizar a memória da marca" grava, com a sua aprovação no ponto "Aprovar as mudanças na memória"; os outros processos mandam a mudança para ele. (b) Memória estratégica (flexível): a "estratégia de conteúdo", gravada pela Estratégia de conteúdo da marca depois do seu ponto "Conferir a estratégia"; a "estratégia de marketing" da InovaClínicas; e os "aprendizados do mês", sem dono no MVP.

#### Entrada do cliente

- **[Decisão] Como é a fase inicial do cliente**  
  _Entrada do cliente · origem: Você, conversas de 23/12/2026 e de 29/12/2026 (decisões 1 e 5, 21h01 e 21h23; 22h00) · alterada em 29/12_

  1. Abrir o cliente, só no primeiro contrato: cria as pastas, abre a memória da marca e termina no seu ponto “Tem identidade visual?” (no fictício, sempre não).
  2. Onboarding, a cada contrato, depois do pagamento: cria a subpasta do contrato e confere o contrato e os serviços.
  3. Um dos dois blocos de entrada. Entrada com identidade: Questionário da marca (com identidade visual) → Entendimento da marca → Avaliação do cliente → Extrair o sistema visual do cliente → Atualizar a memória da marca. Entrada sem identidade: Questionário da marca (sem identidade visual) → Entendimento → Avaliação → Atualizar a memória.
  4. Depois, os serviços, que começam com a identidade aprovada ou com o sistema visual extraído.

  Antes de 29/12 a ordem era: Abrir o cliente; questionário 2a ou 2b; Entendimento da marca; validação pela Avaliação do cliente; Registrar na ficha da marca; serviços.

#### Estratégia

- **[Decisão] A estratégia de conteúdo é trabalho interno**  
  _Estratégia · Estratégia de conteúdo da marca · origem: Você, conversas de 23/12/2026 e de 29/12/2026 (22h07 a 22h08) · alterada em 29/12_

  Aprovar tipos e pilares com o cliente não faz sentido. A Estratégia de conteúdo da marca não passa pela aprovação do cliente: o cliente só dá informação na "Conversa consultiva com o cliente". O processo termina no seu ponto “Conferir a estratégia” e grava na memória estratégica no próprio processo. Saíram o “Registrar a estratégia na ficha da marca” e a “Alteração da estratégia”; reprovar no ponto usa o "recomeça a partir de".

#### MVP

- **[Decisão] Publicação manual e métricas fora**  
  _origem: Você, conversa de 29/12/2026 (21h16 a 21h19)_

  No MVP a postagem é sempre manual: o “Publicar e registrar” começa no dia do post, entrega o arquivo final e a legenda, e você posta ou manda ao cliente e marca entregue ou postado. As métricas ficam fora do MVP; o Resumo mensal de métricas fica para depois, junto com a ligação oficial da Meta como conector do mHBOS.

#### Ferramenta de processos

- **[Decisão] Tags nos processos e blocos**  
  _origem: Você, conversa de 29/12/2026 (21h58 e 22h05)_

  Lista de tags editável, várias tags por processo ou bloco, filtro em pílulas. "Fase 1 concluída" (entrevista e levantamento de requisitos) substitui o campo "Revisão". "Produção janeiro" marca o que vai para a produção no próximo mês.

#### Textos e instruções para a IA

- **[Decisão] Marcar o tipo de cada informação**  
  _Textos e instruções para a IA · origem: Você, conversa de 23/12/2026_

  Nos textos de trabalho (entendimentos, atas, resumos, instruções para a IA), cada coisa vem marcada: decisão, tarefa, pendência, informação do cliente, informação, hipótese (dedução nossa). Muito importante e vale para tudo.

### A fazer em fase específica

#### Toda entrevista

[Proposta] Itens que tocam em muitos processos: conferir na entrevista de cada um.

- **Descrever as skills das etapas do Claude**  
  _origem: Você, conversa de 23/12/2026_  
  Com quem: Claude

  A fase inicial e a Avaliação do cliente já têm a descrição completa das skills nas etapas do Claude. Faltam as outras etapas do Claude (90 têm só uma linha curta). As 21 linhas curtas que estão em etapas suas saem.

- **Pôr a marcação do tipo de informação nas instruções**  
  _Só nos processos que geram texto de trabalho (atas, resumos, estratégia) · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Já está no “Entendimento da marca” e no “Ajuste do entendimento”. Falta nos outros processos que geram texto de trabalho (atas, resumos, estratégia).

- **Completar entregas e ações das conexões**  
  _origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  225 etapas ainda não dizem o que entregam, e 19 conexões não dizem que ação fazem. A caixa “Falta…” de cada processo mostra onde.

  [Informação] 29/12: as entregas foram completadas nos processos mexidos agora; nos outros, ficam para o ajuste fino de cada um. Os números acima são de 23/12.

- **O que cada serviço precisa antes de começar**  
  _Só nos processos de serviço · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois

  Definir, para cada um dos serviços, o que precisa estar pronto da fase inicial (ficha, estratégia, arquivos…).

  [Informação] 29/12: isso virou a regra "precisa de" de cada bloco. Os blocos dos serviços paralelos ganharam só as regras; o conteúdo deles fica para a entrevista de cada um.

#### Fase inicial do cliente › ajuste fino

Abrir o cliente, Onboarding de cliente, os dois Questionários da marca, Entendimento da marca, Ajuste do entendimento da marca e Atualizar a memória da marca (todos com a tag "Fase 1 concluída").

- **[Tarefa] Revisar e validar os processos da fase inicial**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Abrir o cliente, questionários 2a e 2b, Entendimento da marca, Ajuste do entendimento e Atualizar a memória da marca (era "Registrar na ficha da marca"). Você disse que vai mexer e validar.

#### Entendimento da marca › ajuste fino

- **[Pendência] A análise do mercado precisa de acesso à internet**  
  _Entrada do cliente · Entendimento da marca · origem: Claude, conversa de 23/12/2026_  
  Com quem: os dois

  A etapa “Analisar o mercado e os concorrentes”, no “Entendimento da marca”, olha perfis e sites públicos. Falta definir por qual conexão o Claude faz isso.

#### Questionários da marca › antes dos testes

O teste precisa do link.

- **[Tarefa] Criar os sites dos questionários da marca**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Dois sites, feitos por você: um para cliente com identidade visual, outro para cliente sem. Os processos 2a e 2b já só pedem o link.

#### Marketing da InovaClínicas › mais à frente

[Decisão] Você decidiu deixar estes três para mais à frente (ata, 29/12).

- **[Pendência] A primeira definição dos padrões de post** (ata 15)  
  Com quem: os dois
- **[Pendência] Detalhar o Calendário de marketing** (ata 30)  
  Com quem: os dois
- **[Pendência] Detalhar os blocos Grade de social media e Mockup de identidade** (ata 55), a partir das imagens de exemplo que você vai mandar  
  Com quem: os dois

#### Processos não mexidos em 29/12 › entrevista

- **[Pendência] Cinco processos ainda falam em “ficha da marca”**  
  _Ferramenta de processos · origem: Claude, conversa de 23/12/2026 · atualizada em 30/12_  
  Com quem: Claude

  A memória da marca já existe no artefato desde 29/12. Ainda leem a marca pela função “ficha_da_marca”: Post carrossel, Story, Peça gráfica avulsa, Papelaria e Proposta comercial. Trocar para a memória na entrevista de cada um. Reuniões e conversas também devem propor mudanças para a memória.

### A fazer sem fase específica

- **[Pendência] Um centralizador dentro do artefato**  
  _origem: Você, conversa de 29/12/2026 (ata 125)_  
  Com quem: os dois

  Pensar num centralizador dentro do artefato, já que ele é programação e não IA. Ficou fora da atualização de 29/12.

- **[Pendência] Autorização do cliente real para aparecer no marketing**  
  _origem: Você, conversa de 29/12/2026 (ata 135 e 136)_  
  Com quem: os dois

  As peças de marketing da InovaClínicas podem vir de trabalhos de clientes reais, só quando você mandar. Isso precisa da autorização do cliente: definir em qual processo ela é pedida e registrada.

- **[Pendência] As tags da esteira ainda não existem no artefato**  
  _origem: Você, conversa de 30/12/2026 (ata 137)_  
  Com quem: Claude, com a sua aprovação

  "Em teste", "Em produção" e, mais tarde, "Automatizado". Hoje o artefato tem só "Fase 1 concluída" e "Produção janeiro".

- **[Pendência] Os "aprendizados do mês" sem dono**  
  _origem: Você, conversa de 29/12/2026 (21h19)_  
  Com quem: os dois

  Com as métricas fora do MVP, essa parte da memória estratégica fica sem dono. Volta quando o Resumo mensal de métricas voltar.

### Ligações com outras frentes

- **[Informação] O que esta frente recebe da frente 1:** o formato do mHBOS (hoje a 2.2), em que o artefato exporta os processos, os blocos e as receitas.
- **[Decisão] O que esta frente entrega para a frente 3:** os processos prontos em Dev, para Teste (30/12, ata 137).
- **[Informação] O que chega à frente 4:** os processos e os blocos, depois de Teste, para rodar de verdade (ata 123 e 137). A tag "Produção janeiro" marca os que vão para Prod em janeiro.
- **[Proposta] O que esta frente recebe da frente 4:** os processos que a produção usar sobem na fila de revisão.

### Informações, ideias e referências

- **[Informação] Decisões de marketing, acervo e prazo**  
  _origem: Claude, 30/12/2026_

  Estão na ata de 29/12. As que viraram processos, blocos e receitas já estão no artefato e na cópia do `dev-inovaclinicas`.

- **[Proposta] Ficha de uso com a origem do asset** (ata 113)  
  _origem: Claude, conversa de 29/12/2026_

  A ficha de uso também registra a origem: comprado, gratuito, feito pelo Marcus ou feito pela InovaClínicas, com o caso de onde veio.

- **[Proposta] O resultado dos posts ajuda a escolher o template** (ata 114)  
  _origem: Claude, conversa de 29/12/2026_

  Um asset cujos posts deram bons resultados ganha preferência na pré-seleção, sempre com o rodízio e sem prejudicar a variedade.

- **[Ideia] Cliente escolher entre exemplos**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_

  Fica fora por agora. Pode acabar entrando no questionário ou na validação com o cliente.

- **[Ideia] Formato de briefing para delegar trabalho à IA**  
  _Textos e instruções para a IA · Entendimento da marca, Reunião assistida · origem: Vídeo do curso (exemplo de análise com o ChatGPT), enviado em 23/12/2026_

  No exemplo do vídeo, o briefing tem partes separadas: limites de autonomia (o que a IA pode e não pode fazer), informações pendentes, próximos passos com responsável, e o que fica para decisão humana. Diferencia evidência, hipótese e limitação, e não atribui responsável por dedução.
  Pode servir: para as instruções das etapas do agente, para o Entendimento da marca e para as atas de reunião.

- **[Referência] Cinco tipos de informação para orientar a IA**  
  _Textos e instruções para a IA · Entendimento da marca, Atualizar a memória da marca · origem: Material “ChatGPT no seu trabalho” (OpenAI e Human), enviado em 23/12/2026_

  1) Contexto da empresa ou do projeto: o que faz, para quem, posicionamento, tom de voz, objetivos.
  2) Arquivos e fontes: documentos, apresentações, planilhas, referências e exemplos aprovados.
  3) Instruções de trabalho: como analisar, escrever, organizar e apresentar.
  4) Preferências: idioma, nível de detalhe, formato das respostas, como sinalizar dúvidas.
  5) Limites e cuidados: o que pode ser usado, o que precisa de confirmação, que dados não compartilhar.
  Pode servir: para organizar a memória da marca e o Entendimento da marca, e as instruções das etapas feitas pelo agente.

- **[Informação] Cópia dos processos antigos**  
  _Ferramenta de processos · origem: Claude, migração de 23/12/2026_

  Os 47 processos da versão 1 estão guardados intactos (cópia de 22/12/2026). Nada se perdeu na troca para o formato novo.

- **[Informação] Gatilho “Publicar” está desligado**  
  _Ferramenta de processos · origem: Claude, migração de 23/12/2026_

  O gatilho que publicava quando um entregável ganhava data ficou desligado, porque agora a publicação vem depois da aprovação do cliente.

---

## Frente 3 — Testes InovaClínicas

### Regras

- **[Decisão] Teste é a segunda etapa da esteira manual**  
  _origem: Você, conversa de 30/12/2026 (ata 137)_

  Recebe de Dev os processos prontos e testa à mão antes de irem para Prod.

- **[Decisão] Teste unitário e teste de integração**  
  _origem: Você, conversa de 30/12/2026 (ata 138)_

  Teste unitário: cada processo sozinho; entra com as entradas esperadas e confere as saídas (ex.: o "Questionário da marca (com identidade visual)" com as respostas de um cliente fictício). Teste de integração: os processos encadeados como rodam de verdade (ex.: um cliente fictício passando pelos blocos Contrato, Entrada com identidade e Social media), conferindo que cada processo recebe do anterior o que precisa e que nada trava. Um processo sai de Teste para Prod quando passa nos dois sem correção grande. Os testes podem ser feitos numa página HTML, que serve de ferramenta de acompanhamento dos processos.

- **[Decisão] A frente 3 entra agora**  
  _origem: Você, conversas de 29/12/2026 (ata 121) e de 30/12/2026 (ata 137)_

  O escopo e o repositório (`teste-inovaclinicas`) saem de uma entrevista nossa. Em 29/12 ela tinha ficado por último; em 30/12 isso deixou de valer, e a entrevista acontece agora, junto com o replanejamento da frente 4, para Teste existir em janeiro.

### A fazer em fase específica

#### Etapa 6 do plano de reorganização (junto com a etapa 5)

- **[Tarefa] Entrevista do escopo da frente 3**  
  _origem: Você, conversas de 29/12/2026 e de 30/12/2026_  
  Com quem: os dois

  Definir como a frente testa, como e onde guarda, e o repositório, a tempo de os processos de janeiro passarem por Teste. Já decidido em 30/12 (ata 138): teste unitário e teste de integração, e a ferramenta pode ser uma página HTML de acompanhamento dos processos.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Decisão] O que esta frente recebe da frente 2:** os processos prontos em Dev (30/12, ata 137).
- **[Decisão] O que esta frente entrega para a frente 4:** os processos que passaram no teste, para Prod (30/12, ata 137).

### Informações, ideias e referências

Nenhum item.

---

## Frente 4 — Prod InovaClínicas

### Regras

- **[Decisão] Produção de verdade, à mão, executando os processos**  
  _origem: Você, conversas de 29/12/2026 (ata 122 e 123) e de 30/12/2026 (ata 137)_

  Prod é a terceira etapa da esteira manual: aqui rodam de verdade os processos definidos na frente 2 e testados na frente 3, feitos à mão enquanto o mHBOS não existe (você citou, como possibilidade, uma página HTML, Google Sheets com script e o ChatGPT usado à mão). [Decisão] (30/12, ata 138) O acompanhamento das tarefas de Prod pode ser uma página HTML, mesmo manual.

- **[Decisão] Marco de janeiro e ordem de entrada**  
  _origem: Você, conversa de 30/12/2026 (ata 137)_

  Marco principal de janeiro de 2027: os processos com a tag "Produção janeiro" rodando em Prod. Como 30 processos num mês à mão é bastante, eles entram na ordem do trabalho: primeiro a entrada do cliente, depois a identidade, depois o social media.

- **[Decisão] A produção começa colocando processos em prática**  
  _origem: Você, conversa de 28/12/2026 (ata 132)_

  Antes, decidir quais processos e fazer o trabalho completo deles. O degrau 1 definido em 28/12 foi substituído pelo recomeço de 29/12 (ata 133).

- **[Decisão] O acervo é só reprodução**  
  _origem: Você, conversa de 28/12/2026 (ata 127 a 130)_

  O asset é refeito exatamente como é. Formato de entrada: Figma, Canva, HTML, imagem, PDF, vídeo, link de site. Saída sempre em Figma; sites e landing pages também em HTML. Cada asset tem categoria (site, landing page, post, carrossel, story, papelaria, identidade visual, elementos, vídeo) e papel na empresa (base de serviço, marketing próprio, biblioteca interna, referência de padrão). A adaptação para clientes, inclusive fictícios, fica na produção. O acervo é iterativo: o registro acontece sempre que chegam assets novos; a reprodução segue o planejamento.

- **[Decisão] Duas bases e duas fichas**  
  _origem: Você, conversa de 29/12/2026 (ata 69 a 72, 82)_

  A Fila do acervo (assets que chegam e estão sendo trabalhados, com a ficha de registro) e o Acervo de uso (assets prontos, com a ficha de uso). O asset aprovado no Teste de fidelidade sai da Fila e entra no Acervo de uso; os trabalhos prontos dos casos entram direto no Acervo de uso. Cada asset do Acervo de uso fica ativo, em observação ou aposentado; aposentado não é apagado.

- **[Decisão] Só casos fictícios viram peças do acervo**  
  _origem: Você, conversa de 29/12/2026 (ata 76)_

  Os trabalhos de clientes reais têm dados das clínicas e o repositório é público.

### A fazer em fase específica

#### Replanejamento (etapa 5 do plano de reorganização, junto com a etapa 6)

- **[Tarefa] Replanejar o repositório da produção**  
  _origem: Você, conversa de 29/12/2026 (ata 122)_  
  Com quem: os dois

  Planejar como o `prod-inovaclinicas` guarda a produção (o que foi feito, para qual caso, com qual processo e bloco, em que situação e com qual prazo), sem dados pessoais. Substitui o `ic-producao`, que nunca foi montado, e absorve o `ic-acervo`.

- **[Pendência] Onde as duas bases do acervo ficam guardadas**  
  _origem: Você, conversa de 29/12/2026 (ata 115)_  
  Com quem: os dois

  Como e onde a Fila do acervo e o Acervo de uso ficam guardados até o mHBOS ter o acervo como tabela, com os mesmos campos para a passagem ao mHBOS. Junto: as duas fichas e o ciclo de vida.

- **[Decisão] O acervo entra todo em janeiro**  
  _origem: Você, conversa de 30/12/2026 (ata 138)_

  "Esquece isso de março, estamos trabalhando com Janeiro". Saem os marcos de fevereiro (fila com 10 assets) e de março (primeiro asset reproduzido).

#### Acervo › reprodução

- **[Tarefa] Teste de fidelidade da reprodução**  
  _Origem: Marcus, conversa de 28/12/2026 (pediu formas mais inteligentes de testar, com nova volta quando o teste der diferente)_  
  Com quem: Claude  
  **Momento:** detalhar quando for reproduzir o primeiro asset, para ver na prática.

  [Proposta] Como o teste funcionaria: (1) imagem do original e da reprodução, do mesmo tamanho; nos sites, a página em celular e em computador; (2) comparação automática, que mostra onde os pixels mudaram, e uma leitura do Claude, que aponta o que mudou de verdade (fonte, espaçamento, cor, alinhamento); (3) se a diferença passar do limite, o Claude corrige e testa de novo; depois de três voltas sem chegar lá, vai para o Marcus com o que ficou diferente. O resultado entra no campo "Fidelidade ao original" da ficha.

  [Informação] 29/12: virou o processo "Teste de fidelidade", no setor Acervo do artefato (frente 2). Fica aqui o uso na primeira reprodução.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Decisão] O que esta frente recebe da frente 3:** os processos que passaram no teste (30/12, ata 137).
- **[Decisão] O que esta frente entrega para a frente 1:** o que já roda em Prod, que o Marcus junta aos poucos ao mHBOS quando o código estiver pronto (30/12, ata 137).
- **[Decisão] O uso não puxa a fila do acervo** (ata 80): dentro de cada categoria, sobe o que traz algo que o Acervo de uso ainda não tem, para o acervo não ficar todo parecido. [Substituída] A proposta de 28/12 "os assets que a produção usar sobem na fila".

### Informações, ideias e referências

- **[Informação] O que já existe no `ic-acervo`** (desde 28/12): o README, a ficha modelo, a fila vazia e a pasta de assets. Nenhum asset registrado.

---

## Frente 5 — ProjManager

### Regras

Valem para todas as frentes.

- **[Decisão] O nome da agência é InovaClínicas.** Nunca "Nova Clínicas".
- **[Decisão] Só o Antigravity mexe no GitHub.** O Claude lê o que é público e entrega, a cada mudança importante, um prompt completo e os arquivos, depois que o Marcus aprova o conteúdo. O prompt vai sempre inteiro e pronto para colar, e os arquivos prontos, como um zip que não precisa ser descompactado à mão.
- **[Informação] O Antigravity não envia direto na main.** Todo envio vai por branch e pull request, e o Marcus faz o merge.
- **[Decisão] Um repositório por frente,** todos públicos por enquanto: `m-hbos--Harness-Business-Operating-System`, `dev-inovaclinicas`, `teste-inovaclinicas` (ainda não existe), `prod-inovaclinicas` (ainda não existe) e `ic-projmanager`.
- **[Decisão] Nada de dados pessoais de clientes** nos repositórios. Da produção, só a parte dos processos.
- **[Decisão] Ritmo:** as quatro frentes andam em paralelo, com pelo menos um item por frente por semana. Se algo adiantar, o calendário adianta.
- **[Decisão] O ProjManager não automatiza nem cria tarefas** sem o Marcus pedir, e não muda nada antes de ele decidir. Os próximos passos são ditados pelo Marcus (ata 126).
- **[Decisão] As decisões desde 28/12 são aplicadas etapa por etapa,** seguindo o `planejamento/2026-12-29_plano_reorganizacao.md`, com a aprovação do Marcus (ata 118). Desde 30/12, as etapas 5 e 6 andam juntas (ata 137).
- **[Decisão] Contagem da esteira:** o plano mostra quantos processos estão em cada ponto: entrevista feita, ajuste fino, em teste, em produção e automatizado (30/12, ata 137).
- **[Decisão] Sem cópias de segurança à parte:** a versão anterior já está no Git. Antes de excluir arquivos, dizer exatamente o que são.
- **[Decisão] O buffer é uma árvore:** frente; os cinco grupos iguais em todas; e, em "A fazer em fase específica", subgrupos próprios de cada frente. Sem ordem por prioridade. Os itens feitos vão para o HISTORICO.md. Cada item a fazer diz com quem fica.

### A fazer em fase específica

#### Plano de reorganização

- **[Tarefa] Etapa 2: o ProjManager no GitHub**  
  _origem: Você, conversa de 30/12/2026 ("Vamos fazer tudo, item a item")_  
  Com quem: os dois

  Esta atualização: frentes com nomes novos, o que foi feito em 29/12, a ata, a arquitetura e os planejamentos.

- **[Pendência] Etapa 1: mapa de rastreio**  
  _origem: plano de reorganização, 29/12/2026_  
  Com quem: Claude

  A tabela com cada decisão desde 28/12 e o arquivo que a recebe ainda não tem arquivo. A conferência final (etapa 7) depende dela.

- **[Tarefa] Etapa 7: conferência final**  
  _origem: plano de reorganização, 29/12/2026_  
  Com quem: Claude

  Passar o mapa item por item, conferir os repositórios e listar o que ficou para depois (itens 15, 30 e 55 da ata).

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] Esta frente acompanha as ligações de todas as outras** e mostra no controle da semana o que está esperando outra frente.
- **[Decisão] A esteira:** Dev (frente 2) → Teste (frente 3) → Prod (frente 4), à mão; a automação no mHBOS (frente 1) puxa de Prod (30/12, ata 137).

### Informações, ideias e referências

Nenhum item.
