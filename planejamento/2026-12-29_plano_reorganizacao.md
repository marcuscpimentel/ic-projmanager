# Planejamento — reorganização das frentes e aplicação das decisões (29/12/2026)

Situação: proposta do ProjManager, esperando a aprovação do Marcus. Nada foi alterado ainda.

Atualização de 30/12/2026: a ordem das etapas 5 e 6 mudou (ata 137). As etapas 3 e 4 foram feitas em 29/12 e 30/12.

## Entrega final
Todas as frentes refletindo o que foi decidido de 28/12 para cá:
- As cinco frentes com os nomes e o escopo novos.
- A ata aprovada de 29/12 (82 itens) aplicada em cada frente, sem nenhum item perdido.
- Cada repositório atualizado no GitHub pelo Antigravity, com prompt inteiro e arquivos prontos; o artefato "Processos da agência" atualizado.

## As frentes novas
1. Dev mHBOS (era "mHBOS"): só muda o nome.
2. Dev InovaClínicas (era "Processos da agência"): só muda o nome.
3. Testes InovaClínicas: frente NOVA.
4. Prod InovaClínicas: junta a antiga frente 3 (Acervo) e a antiga frente 4 (Produção).
5. ProjManager: continua igual.

## Como o trabalho anda
- Uma etapa de cada vez. Em cada uma: eu preparo, transcrevo aqui o que muda (NOVO, ALTERAÇÃO, FICA COMO ESTÁ), você decide, e só então eu fecho os arquivos e o prompt do Antigravity daquela frente.
- Status no chat a cada etapa que começa e termina.
- Nada vai para o GitHub nem para o artefato antes da sua aprovação.

## Etapa 0 — Decisões do Marcus (29/12, 15h40)
- [Substituída em 30/12, ata 137] Escopo e repositório da frente 3 dependem de uma entrevista; a frente 3 fica por último, depois de todas as outras.
- [Decisão] (30/12, ata 137) A frente 3 entra agora, junto com a etapa 5, para Teste existir em janeiro. A entrevista do escopo e do repositório continua.
- [Decisão] O repositório da frente 4 precisa de replanejamento: ele passa a ser a produção de verdade, feita à mão enquanto o mHBOS não existe, executando os processos. Planejar como guardar isso.
- [Decisão] No artefato, "fluxo" muda de nome para "bloco", alterando só o necessário. Bloco é parecido com fluxo, mas é um lego que o centralizador encaixa de forma inteligente.
- [Pendência] Pensar num centralizador dentro do artefato, já que ele é programação e não IA.
- [Decisão] O plano de desenvolvimento do mHBOS não muda (próxima é a fase 3); mudam só as especificações (requisitos e desenho das fases 1 e 2).

## Etapa 1 — Mapa de rastreio (garante que nada se perde)
- O que é: uma tabela com cada decisão desde 28/12 (os 82 itens da ata e o que ficou pendente do dia 28) e, para cada uma, a frente e o arquivo que vão recebê-la.
- Exemplos: "Gestão de prazo" → Dev mHBOS (motor); "Escolher template no acervo" → Dev InovaClínicas (processo NOVO) e Prod InovaClínicas (uso); "mkt_posts_agencia sai" → Dev InovaClínicas.
- Entrega: o mapa, transcrito aqui. Ele vira a lista de conferência das etapas seguintes.

## Etapa 2 — Frente 5, ProjManager (primeiro, porque organiza todas as outras)
- README e PLANO: nomes e escopo novos das cinco frentes, marcos revistos.
- BUFFER: árvore refeita com as frentes novas; itens do antigo Acervo e da antiga Produção juntos na frente 4; frente 3 criada; itens da ata distribuídos pelo mapa; itens superados saem (ex.: degrau 1 de 28/12, "Posts da agência em formatos fixos").
- SEMANA: refeita para as frentes novas (o mínimo de 28/12 ficou superado pelo recomeço).
- HISTORICO: registro da fase fechada em 29/12 e da ata aprovada.
- Pasta atas/ (ata de 29/12) e pasta planejamento/ (este plano).
- Entrega: zip do ic-projmanager + prompt do Antigravity.

## Etapa 3 — Frente 1, Dev mHBOS (ALTERADA em 29/12, 17h26)
O plano de desenvolvimento não muda (próxima é a fase 3). Mudam as especificações: requisitos (fase 1) e desenho (fase 2).

### Como o motor passa a funcionar
1. **Assunto:** de quem é o trabalho. Um cliente, um caso fictício, a própria InovaClínicas ou o Acervo.
2. **Context (decidido em 23/12, ainda fora do Git):** o que se sabe do assunto, num lugar só, que todo processo lê direto. Só existe a versão atual; as mudanças vão para um registro de alterações que só cresce; só um processo muda o context, com um ponto seu antes de gravar. Ex.: a memória da marca (brand-context) da Dra. Ana, com tom, logo e estratégia.
3. **Centralizador (NOVO):** em que pé está o trabalho do assunto. Uma tabela com uma linha por item (o que foi pedido, qual bloco, situação, prazo). Ex.: "identidade aprovada; 6 posts em produção; grade até dia 11".
4. **Como os dois se ligam:** o context guarda o conhecimento, o centralizador guarda o andamento. Cada bloco lê o context, faz o trabalho, grava o resultado no context (pelo processo único, com o seu ponto) e avisa o centralizador que terminou.
5. **Blocos com regras (NOVO):** cada bloco declara do que precisa, quando começa e o que grava ao terminar. Os blocos não se chamam.
6. **A função que reage (NOVO):** a cada mudança no centralizador, o motor lê as regras e começa o que ficou liberado. Não é IA.
7. **Conferência (NOVO):** ao configurar (dependência impossível, espera circular, simulação de combinações) e durante (parado, esperando o que não vem, prazo em risco, entrega incompleta). Só avisa. Mais a checagem de fechamento do assunto.
8. **Gestão de prazo (NOVO):** prazo final por item, prazos intermediários de trás para frente, tempo estimado que aprende com o histórico, cliente antes do interno, só dias úteis na conta.
9. **Ligação entre assuntos (NOVO):** o prazo desce de um assunto para outro (ex.: do Calendário da InovaClínicas para o caso fictício); um assunto não lê a tabela do outro.
10. **Outros:** ficha única com o campo fictício ou real; "fluxo" sai do vocabulário e vira "bloco"; "recomeça a partir de" (pendente desde 23/12).

### O que muda nas especificações
- Requisitos: os conceitos acima.
- Desenho: o motor (hoje com para_cada, espera de todos os itens, estados gravados, trabalho ligado a assunto e aviso de fluxo parado), as tabelas novas (estado do assunto, regras dos blocos, prazos, contexts), o painel por assunto e o que a API e o MCP precisam expor.
- Antes de te mostrar, eu leio o pacote inteiro e confiro cada ponto.

### Entrega
Conversa assunto por assunto; com a versão pronta, o pacote e o prompt do Antigravity.

## Etapa 4 — Frente 2, Dev InovaClínicas (ALTERADA em 29/12, 17h26)
Tudo o que definimos para cada processo entra no artefato, não só os nomes. "Fluxo" muda de nome para "bloco", alterando só o necessário.

### Processos NOVOS, com o que foi definido
- **Calendário de marketing do mês seguinte:** etapas: (1) a IA analisa o mês que passou, com conclusões, e propõe mudar padrões; (2) monta o calendário, alternando serviços e nichos, encaixando datas do mês e dizendo de onde vem cada post; (3) define os casos novos, com o perfil do fictício variado pelo histórico e os serviços na ordem, conferindo o tempo; (4) sua aprovação. Lê padrões, histórico com resultados, casos, fictícios, datas e o acervo (pouco usado primeiro). Ideal: um mês pronto com antecedência.
- **Estratégia de marketing da agência:** o que a agência vende, para quem, por quais canais, quais padrões e qual mistura entre portfólio, dicas e bastidores. Revista a cada 3 meses. O Calendário segue ela. Público: donos de clínica e profissionais de saúde que atendem sozinhos.
- **Escolher template no acervo:** ou você envia o template, ou a IA pré-seleciona 3 ou 4 lendo as fichas de uso e olhando só as prévias, e você escolhe. Registra o uso sempre. Rodízio: evita repetir o mesmo asset em posts próximos.
- **Registrar o asset:** você traz o asset, a IA analisa, avalia se casa com o estilo e o público (o que não casa fica fora, com motivo) e escreve a ficha de registro. Sua aprovação.
- **Priorizar a fila:** dentro de cada categoria, pela variedade: sobe o que traz algo que o Acervo de uso ainda não tem. Sua aprovação.
- **Reproduzir o asset:** refaz igual, no Figma (e HTML nos sites).
- **Teste de fidelidade:** compara original e reprodução, corrige e testa de novo; depois de três voltas, vai para você.
- **Entrar no Acervo de uso:** a IA olha a peça pronta uma vez e escreve a ficha de uso. Usado na Reprodução e nas Peças do caso.
- **Peças do caso:** a IA aponta as peças do caso fictício que valem virar asset; sua aprovação; Entrar no Acervo de uso.
- **Revisão do acervo:** a cada 3 meses: a IA propõe aposentar o que nunca é escolhido, sempre fica de fora ou não casa mais; sua aprovação. Aposentado não é apagado.
- **Blocos de marketing por padrão:** Grade de social media e Mockup de identidade (detalhes ficam para depois, item 55).

### ALTERAÇÕES
- **Resumo mensal de métricas:** roda também para a InovaClínicas e alimenta o Calendário.
- **Ficha de cliente fictício:** perfil vindo do Calendário; conversa com você só quando preciso.
- **Abrir o cliente e Registrar na ficha:** ficha única, com o campo fictício ou real; o fictício usa o mesmo Abrir o cliente.
- **Onboarding:** no cliente real, gera a ficha.
- **Preparação do serviço:** no fictício, a IA responde como a clínica, a partir da ficha.
- **Social media:** começa pela estratégia de conteúdo do cliente (Estratégia de conteúdo da marca) e depois a agenda; a entrevista com o cliente existe só nos serviços para clientes.
- **Avaliação do cliente:** no fictício, quem aprova é você.

### SAI
- Posts da agência em formatos fixos.

### Blocos (os 5 fluxos atuais e os novos)
- Identidade visual: pesquisa e direções → desenvolvimento e manual → avaliação → alteração, se pedir → sistema visual para o digital.
- Social media: estratégia de conteúdo → agenda (na agência, o Calendário) → lego de post para cada post.
- Lego de post: escolher template → post estático → avaliação → alteração de arte, se pedir.
- Entrada: Abrir o cliente (no real, com onboarding) → ficha única → preparação do serviço.
- Só da InovaClínicas: Estratégia de marketing da agência; Fechamento do mês; blocos de marketing por padrão; Publicação.
- Acervo: Registro e Reprodução; na produção, Peças do caso; e a Revisão do acervo.
- Paralelos para depois: carrossel, story, peça avulsa, papelaria, site, landing page, vídeo, sistema visual existente.

### Entrega
Um grupo de processos por vez para sua aprovação; depois, o artefato atualizado e a cópia do ic-processos com o prompt.

## Etapa 5 — Frente 4, Prod InovaClínicas (ALTERADA em 29/12, 17h26; em 30/12 passa a andar junto com a etapa 6)
- Aqui ficam os processos definidos na etapa 4, agora em execução de verdade, feita à mão enquanto o mHBOS não existe.
- Primeiro passo: replanejar como o repositório guarda essa produção (o que foi feito, para qual caso, com qual processo e bloco, em que situação e com qual prazo), sem dados pessoais. Isso substitui o ic-producao que nunca foi montado e absorve o ic-acervo.
- Junto: as duas bases do acervo (Fila do acervo e Acervo de uso), as duas fichas e o ciclo de vida.
- Entrega: a estrutura para sua aprovação; depois, arquivos e prompt.

## Etapa 6 — Frente 3, Testes InovaClínicas (ALTERADA em 29/12, 17h26; ALTERADA em 30/12)
- Ainda precisa ser desenvolvida, numa entrevista nossa.
- [Decisão] (30/12, ata 137) Anda junto com a etapa 5, e não mais por último: as frentes 2, 3 e 4 são a esteira manual Dev → Teste → Prod, e os processos de janeiro passam por Teste antes de Prod.

## Etapa 7 — Conferência final
- Passo o mapa da etapa 1 item por item e confiro que cada decisão está no lugar certo.
- Confiro os repositórios no GitHub depois de cada prompt.
- Entrega: o mapa com tudo marcado e o resumo do que ficou para depois (itens 15, 30 e 55 da ata).
