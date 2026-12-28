# Buffer do ProjManager

Um buffer só para as cinco frentes, em árvore:
1. A frente, de 1 a 5.
2. Os mesmos cinco grupos em todas as frentes: Regras · A fazer em fase específica · A fazer sem fase específica · Ligações com outras frentes · Informações, ideias e referências.
3. Subgrupos próprios de cada frente quando ajudam: nas Regras da frente 2, o setor; em "A fazer em fase específica", no mHBOS, a fase do Git; nos processos, o processo e a etapa (entrevista, ajuste fino, testes); no acervo, registro, fila ou reprodução; na produção, o degrau.

Cada item a fazer diz com quem fica: Marcus, Claude ou os dois.

Um grupo sem item aparece vazio, para o padrão ficar igual. Não há ordem por prioridade. Os itens feitos saem do buffer e vão para o HISTORICO.md, com a data. Os itens das frentes 1 e 2 vieram do buffer do artefato "Processos da agência" em 27/12/2026.

---

## Frente 1 — mHBOS

### Regras

- **[Decisão] Contexts: dados que todo processo lê direto**  
  _Vindo da frente 2 · Registrar na ficha da marca, Avaliação do cliente · origem: Você, conversa de 23/12/2026_

  Context é um conjunto de informações que fica num lugar só e que todos os processos leem direto, sem cópia e sem passar de etapa em etapa, como o Context do React. Regras de todo context: só existe a versão atual; as mudanças vão para um registro de alterações único, que só cresce (estilo Delta); só um processo muda o context, sempre com um ponto seu antes de gravar. Os processos não leem o registro.

- **[Decisão] m-hbos é outro projeto**  
  _Vindo da frente 2 · origem: Você, conversa de 23/12/2026_

  Aqui mexemos só no artefato dos processos da agência. Juntar com o m-hbos só quando o m-hbos estiver pronto.

### A fazer em fase específica

#### Antes da fase 3 (numa versão nova das especificações)

- **[Tarefa] Levar os contexts (brand-context) para o m-hbos**  
  _Vindo da frente 2 · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois  
  [Proposta] O conceito de context é do molde e entra aqui. O brand-context é da agência e entra na fase 7, na instalação dela (D-133).

  Prompt completo entregue no chat de 23/12/2026 (substitui o prompt da memória da marca). Cobre: o conceito de context, o brand-context (memória + design-system + registro de alterações), e os problemas do pacote atual sobre dados de cliente.

- **[Tarefa] Registrar “recomeça a partir de” no m-hbos**  
  _Vindo da frente 2 · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois  
  [Proposta] Entra aqui porque mexe no motor de processos.

  A ferramenta usa “recomeça a partir de”, mas o pacote 2.0 do m-hbos não tem. Registrar quando for mexer no m-hbos.

#### Fase 7 (instalação da agência)

- O brand-context, parte do item acima sobre os contexts.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] O que esta frente entrega para a frente 2:** o context. A troca da “ficha da marca” pela memória da marca, na frente 2, espera por ele.
- **[Informação] O que esta frente recebe da frente 2:** os processos da agência entram no mHBOS na fase 7, na instalação dela (D-133).
- **[Informação] O que esta frente entrega para a frente 4:** cada degrau da produção passa para o sistema quando a fase do mHBOS que ele usa estiver pronta.

### Informações, ideias e referências

Nenhum item.

---

## Frente 2 — Processos da agência

### Regras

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

- **[Decisão] Memória da marca: um lugar só, com controle de alterações à parte**  
  _Aprovação do cliente · Registrar na ficha da marca, Avaliação do cliente · origem: Você, conversa de 23/12/2026_

  Cada marca tem só dois arquivos: a memória, sempre na versão mais atual, que todo processo lê; e o registro de alterações, um arquivo único que só cresce. A primeira entrada do registro é a memória inicial inteira; cada entrada seguinte traz o texto novo completo das partes que mudaram, com o porquê, a origem e quem aprovou. Não se guarda o “antes” nem versões antigas: a memória de qualquer data se reconstrói pegando, em cada parte, o último texto registrado até ela. As tarefas não leem o registro. Só um processo muda a memória, sempre com um ponto seu antes de gravar.

#### Entrada do cliente

- **[Decisão] Como é a fase inicial do cliente**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_

  1. Abrir o cliente, terminando no seu ponto “Tem identidade visual?”
  2. Questionário: sem identidade (2a) ou com identidade (2b), separados
  3. Entendimento da marca, interno, feito com a IA
  4. Validação com o cliente, pela Avaliação do cliente
  5. Registrar na ficha da marca
  6. Depois, os serviços

#### Estratégia

- **[Decisão] Estratégia ajustada de forma geral**  
  _Estratégia · Estratégia de conteúdo da marca · origem: Você, conversa de 23/12/2026_

  Aprovar tipos e pilares com o cliente não faz sentido. O processo virou “Estratégia de conteúdo da marca”, com um ponto seu: “Conferir a estratégia”.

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

- **O que cada serviço precisa antes de começar**  
  _Só nos processos de serviço · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois

  Definir, para cada um dos serviços, o que precisa estar pronto da fase inicial (ficha, estratégia, arquivos…).

#### Fase inicial do cliente › ajuste fino

Abrir o cliente, os dois Questionários da marca, Entendimento da marca e Ajuste do entendimento da marca.

- **[Tarefa] Revisar e validar os processos da fase inicial**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Abrir o cliente, questionários 2a e 2b, Entendimento da marca, Ajuste do entendimento e Registrar na ficha. Você disse que vai mexer e validar.

#### Registrar na ficha da marca › entrevista

- Faz parte do item acima: este processo ainda não passou pela entrevista, então começa por ela.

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

#### Fluxo Entrada do cliente › revisão do fluxo

[Proposta] Depois do ajuste fino dos processos da fase inicial.

- **[Tarefa] Ligar a fase inicial ao pagamento e aos serviços**  
  _Entrada do cliente · fluxo Entrada do cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois

  O fluxo da entrada ainda não começa pelo gatilho do pagamento nem leva aos serviços.

#### Onboarding de cliente › entrevista

- **[Pendência] O que fazer com o Onboarding antigo**  
  _Entrada do cliente · Onboarding de cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Continua lá, sem mudança. Falta decidir: tirar ou dividir, agora que existe a fase inicial nova.

#### Publicar e registrar, Publicar site ou landing page › entrevista

O campo novo na ficha entra no ajuste fino de Registrar na ficha da marca.

- **[Pendência] Quem publica: a agência ou o cliente**  
  _Aprovação do cliente · origem: Você, conversa de 23/12/2026_  
  Com quem: os dois

  Depois da aprovação (ou da alteração pontual), uns clientes têm o trabalho publicado pela agência; outros só recebem o arquivo final. Falta: um campo na ficha da marca dizendo quem publica, e o passo de entregar o arquivo final quando é o cliente.

#### Estratégia de conteúdo da marca › entrevista

- **[Pendência] O ponto “Conferir a estratégia” não diz o que entrega**  
  _Estratégia · origem: Você, conversa de 23/12/2026_  
  Com quem: Marcus

  Falta dizer o que sai desse ponto (ex.: a estratégia aprovada).

#### Agenda mensal de conteúdos › entrevista

- **[Pendência] Confirmar a entrega “agenda do mês”**  
  _Serviços · origem: Claude, migração de 23/12/2026_  
  Com quem: Marcus

  Na primeira etapa da Agenda mensal de conteúdos, criei a entrega “agenda do mês” (uma lista), para o fluxo fazer cada post. Foi a única coisa que inventei na migração.

#### Depende da frente 1 (fase 7)

- **[Pendência] Outros processos ainda falam em “ficha da marca”**  
  _Ferramenta de processos · origem: Claude, conversa de 23/12/2026_  
  Com quem: Claude

  Vários processos leem a marca pela função “ficha_da_marca” e citam a ficha nas instruções. Quando o m-hbos tiver a memória da marca, trocar para ela. Reuniões e conversas também devem propor mudanças para a memória.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] O que esta frente espera da frente 1:** o context, para trocar a “ficha da marca” pela memória da marca.
- **[Informação] O que esta frente entrega para a frente 4:** os processos que a produção usa em cada degrau.
- **[Proposta] O que esta frente recebe da frente 4:** os processos que a produção usar sobem na fila de revisão.

### Informações, ideias e referências

- **[Ideia] Cliente escolher entre exemplos**  
  _Entrada do cliente · origem: Você, conversa de 23/12/2026_

  Fica fora por agora. Pode acabar entrando no questionário ou na validação com o cliente.

- **[Ideia] Formato de briefing para delegar trabalho à IA**  
  _Textos e instruções para a IA · Entendimento da marca, Reunião assistida · origem: Vídeo do curso (exemplo de análise com o ChatGPT), enviado em 23/12/2026_

  No exemplo do vídeo, o briefing tem partes separadas: limites de autonomia (o que a IA pode e não pode fazer), informações pendentes, próximos passos com responsável, e o que fica para decisão humana. Diferencia evidência, hipótese e limitação, e não atribui responsável por dedução.
  Pode servir: para as instruções das etapas do agente, para o Entendimento da marca e para as atas de reunião.

- **[Referência] Cinco tipos de informação para orientar a IA**  
  _Textos e instruções para a IA · Entendimento da marca, Registrar na ficha da marca · origem: Material “ChatGPT no seu trabalho” (OpenAI e Human), enviado em 23/12/2026_

  1) Contexto da empresa ou do projeto: o que faz, para quem, posicionamento, tom de voz, objetivos.
  2) Arquivos e fontes: documentos, apresentações, planilhas, referências e exemplos aprovados.
  3) Instruções de trabalho: como analisar, escrever, organizar e apresentar.
  4) Preferências: idioma, nível de detalhe, formato das respostas, como sinalizar dúvidas.
  5) Limites e cuidados: o que pode ser usado, o que precisa de confirmação, que dados não compartilhar.
  Pode servir: para organizar a ficha da marca e o Entendimento da marca, e as instruções das etapas feitas pelo agente.

- **[Informação] Cópia dos processos antigos**  
  _Ferramenta de processos · origem: Claude, migração de 23/12/2026_

  Os 47 processos da versão 1 estão guardados intactos (cópia de 22/12/2026). Nada se perdeu na troca para o formato novo.

- **[Informação] Gatilho “Publicar” está desligado**  
  _Ferramenta de processos · origem: Claude, migração de 23/12/2026_

  O gatilho que publicava quando um entregável ganhava data ficou desligado, porque agora a publicação vem depois da aprovação do cliente.

---

## Frente 3 — Acervo

### Regras

Nenhum item.

### A fazer em fase específica

Subgrupos: registro, fila ou reprodução.

#### Reprodução

- **[Tarefa] Teste de fidelidade da reprodução**  
  _Origem: Marcus, conversa de 28/12/2026 (pediu formas mais inteligentes de testar, com nova volta quando o teste der diferente)_  
  Com quem: Claude  
  **Momento:** detalhar quando for reproduzir o primeiro asset, para ver na prática.

  [Proposta] Como o teste funcionaria: (1) imagem do original e da reprodução, do mesmo tamanho; nos sites, a página em celular e em computador; (2) comparação automática, que mostra onde os pixels mudaram, e uma leitura do Claude, que aponta o que mudou de verdade (fonte, espaçamento, cor, alinhamento); (3) se a diferença passar do limite, o Claude corrige e testa de novo; depois de três voltas sem chegar lá, vai para o Marcus com o que ficou diferente. O resultado entra no campo "Fidelidade ao original" da ficha.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Proposta] O que esta frente recebe da frente 4:** os assets que a produção usar sobem na fila.
- **[Decisão] O que esta frente entrega para a frente 4:** os assets reproduzidos, exatamente como são. A adaptação para clínicas fictícias é feita na produção (decidido em 28/12/2026).

### Informações, ideias e referências

Nenhum item.

---

## Frente 4 — Produção

### Regras

Nenhum item.

### A fazer em fase específica

Subgrupos: o degrau. Nenhum item.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] O que esta frente espera da frente 2:** os processos de cada degrau.
- **[Informação] O que esta frente espera da frente 1:** a fase do mHBOS que assume cada degrau.
- **[Decisão] O que esta frente recebe da frente 3:** os assets reproduzidos pelo acervo. A produção adapta esses assets para clínicas fictícias, como peças de portfólio (decidido em 28/12/2026).

### Informações, ideias e referências

Nenhum item.

---

## Frente 5 — ProjManager

### Regras

Valem para todas as frentes.

- **[Decisão] O nome da agência é InovaClínicas.** Nunca "Nova Clínicas".
- **[Decisão] Só o Antigravity mexe no GitHub.** O Claude lê o que é público e entrega, a cada mudança importante, um prompt completo e os arquivos, depois que o Marcus aprova o conteúdo.
- **[Decisão] Um repositório por frente,** todos públicos por enquanto: m-hbos, ic-processos, ic-acervo, ic-producao e ic-projmanager.
- **[Decisão] Nada de dados pessoais de clientes** nos repositórios. Da produção, só a parte dos processos.
- **[Decisão] Ritmo:** as quatro frentes andam em paralelo, com pelo menos um item por frente por semana. Se algo adiantar, o calendário adianta.
- **[Decisão] O ProjManager não automatiza nem cria tarefas** sem o Marcus pedir, e não muda nada antes de ele decidir.
- **[Decisão] O buffer é uma árvore:** frente; os cinco grupos iguais em todas; e, em "A fazer em fase específica", subgrupos próprios de cada frente. Sem ordem por prioridade. Os itens feitos vão para o HISTORICO.md. Cada item a fazer diz com quem fica.

### A fazer em fase específica

Nenhum item.

### A fazer sem fase específica

Nenhum item.

### Ligações com outras frentes

- **[Informação] Esta frente acompanha as ligações de todas as outras** e mostra no controle da semana o que está esperando outra frente.

### Informações, ideias e referências

Nenhum item.
