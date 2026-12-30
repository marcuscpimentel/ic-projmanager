# Semana de 28/12/2026 a 03/01/2027

Controle semanal único das cinco frentes. Cada semana tem um mínimo e uma reserva. Se o mínimo acabar antes, puxa-se o próximo item da reserva da frente. No fim da semana, o fechamento vai para o `HISTORICO.md` e a semana nova começa aqui.

Estado: montada pelo ProjManager e aprovada pelo Marcus em 28/12/2026. Atualizada em 30/12/2026 com o andamento de 29/12 e 30/12, com os nomes novos das frentes e com a esteira Dev → Teste → Prod decidida em 30/12 (ata 137). O recomeço de 29/12 deixou superados alguns itens do mínimo; eles ficam aqui, marcados, até o fechamento.

## Mínimo da semana (um item por frente)

1. **Frente 1, Dev mHBOS:** decidir com o Marcus o conteúdo da versão nova das especificações, com o context e o "recomeça a partir de". Com quem: os dois.
   - [Informação] Feito em 29/12: virou a versão 2.2, aprovada e juntada na main (pull request #11).
2. **Frente 2, Dev InovaClínicas:** ajuste fino de Abrir o cliente, o primeiro processo da fase inicial. Com quem: Marcus.
   - [Informação] O ajuste fino não foi feito. Em 29/12, o Abrir o cliente foi alterado na atualização do artefato (saíram as etapas de acessos e de ferramentas internas; roda só no primeiro contrato, antes do Onboarding).
3. **Frente 4, Prod InovaClínicas (antigo Acervo):** definir a ficha de registro e registrar o primeiro asset. Com quem: os dois.
   - [Informação] A ficha modelo está no `ic-acervo` desde 28/12, e a ata de 29/12 separou a ficha de registro e a ficha de uso (ata 72). Nenhum asset registrado.
4. **Frente 4, Prod InovaClínicas (antiga Produção):** definir o degrau 1, quais processos e qual meta. Com quem: os dois.
   - [Informação] Superado: o degrau 1 de 28/12 foi substituído pelo recomeço de 29/12 (ata 133). A tag "Produção janeiro" marca os processos que vão para a produção no próximo mês. O próximo passo é o replanejamento da frente 4.
5. **Frente 5, ProjManager:** subir o ic-projmanager pelo Antigravity e preparar os outros três repositórios. Com quem: os dois.
   - [Informação] Feito em 28/12: `ic-projmanager`, `ic-processos` (hoje `dev-inovaclinicas`) e `ic-acervo` no GitHub. O `ic-producao` não foi montado; no lugar dele vai nascer o `prod-inovaclinicas`.
6. **Frente 3, Testes InovaClínicas (nova em 29/12):** sem item no mínimo montado em 28/12. [Decisão] (30/12, ata 137) Entra agora, junto com o replanejamento da frente 4; a ata 121 (por último) deixou de valer.

## Reserva (puxar na ordem, se o mínimo acabar)

- **Frente 1:** prompt do Antigravity para subir a versão nova das especificações. [Informação] Feito: a 2.2 em 29/12 (pull request #11) e a 2.3 em 30/12 (pull request #12, tag `specs-v2.3`), as duas na main.
- **Frente 2:** (1) ajuste fino do Questionário da marca sem identidade visual; (2) ajuste fino do Questionário da marca com identidade visual; (3) entrevista de Registrar na ficha da marca. [Informação] Item (3): o "Registrar na ficha da marca" passou a se chamar "Atualizar a memória da marca" e já tem a tag "Fase 1 concluída", ou seja, a entrevista está feita.
- **Frente 4 (antigo Acervo):** (1) registrar mais dois assets; (2) montar a fila organizável.
- **Frente 4 (antiga Produção):** fazer a primeira entrega do degrau 1, à mão com o Claude. [Informação] Superado com o degrau 1 (ata 133).
- **Frente 5:** criar os repositórios ic-processos, ic-acervo e ic-producao, um de cada vez. [Informação] Feito para os dois primeiros em 28/12; o terceiro foi substituído pelo `prod-inovaclinicas`.

## Fora do plano da semana, feito em 29/12

- [Informação] Recomeço do marketing da InovaClínicas e ata de 29/12 (136 itens), aprovada pelo Marcus.
- [Informação] Arquitetura de context, blocos, receitas e centralizador decidida (`planejamento/2026-12-29_arquitetura_context_centralizador.md`) e levada para a 2.2.
- [Informação] Frente 2 aplicada no artefato e copiada no `dev-inovaclinicas` (pull request #1, juntado).
- [Informação] 30/12: mHBOS 2.3 na main (pull request #12).
- [Informação] 30/12: decidida a esteira manual Dev → Teste → Prod, com o marco principal de janeiro: os processos com a tag "Produção janeiro" rodando em Prod (ata 137).
- [Informação] 30/12: decidido que Teste tem teste unitário e teste de integração, que testes e Prod podem ser acompanhados em páginas HTML e que o acervo entra todo em janeiro (ata 138).

## Próximos passos pelo plano de reorganização

[Proposta] Na ordem do `planejamento/2026-12-29_plano_reorganizacao.md`, com as etapas 5 e 6 juntas desde 30/12 (ata 137). O Marcus decide quando cada um anda (ata 126).
1. Frente 5: etapa 2, esta atualização do ProjManager no GitHub.
2. Frentes 4 e 3, juntas: etapa 5, o replanejamento do repositório `prod-inovaclinicas`, e etapa 6, a entrevista do escopo e do repositório `teste-inovaclinicas`, para Teste e Prod existirem em janeiro.
3. Etapa 7, a conferência final. [Pendência] A conferência depende do mapa de rastreio da etapa 1, que ainda não tem arquivo.

## Fechamento

O que andou, o que travou e o que sobrou. Preenchido no fim da semana.

- Andou:
- Travou:
- Sobrou para a próxima semana:
