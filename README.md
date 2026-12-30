# ic-projmanager

Controle central das frentes de desenvolvimento do mHBOS e da InovaClínicas.

| Arquivo ou pasta | O que tem |
|---|---|
| `PLANO.md` | O plano central: as cinco frentes, o caminho, o estado e os marcos de cada uma |
| `BUFFER.md` | O buffer único, em árvore: por frente, com regras, o que fazer, ligações com outras frentes e informações |
| `SEMANA.md` | O controle da semana: o mínimo, a reserva e o fechamento |
| `HISTORICO.md` | Os itens feitos e as semanas fechadas, com a data |
| `atas/` | As atas aprovadas das conversas, com cada item marcado pelo tipo |
| `planejamento/` | Os planejamentos e as propostas, com as decisões do Marcus anotadas em cada um |
| `prompts/` | Prompts entregues ao Antigravity que não ficam no repositório da própria frente |

As frentes e os seus repositórios (nomes novos desde 29/12/2026):
1. Dev mHBOS — `m-hbos--Harness-Business-Operating-System`
2. Dev InovaClínicas — `dev-inovaclinicas` (era `ic-processos`; renomeado em 29/12/2026)
3. Testes InovaClínicas — `teste-inovaclinicas` (ainda não existe)
4. Prod InovaClínicas — `prod-inovaclinicas` (ainda não existe; vai juntar o `ic-acervo` e a produção)
5. ProjManager — `ic-projmanager`

As frentes 2, 3 e 4 são a esteira manual da InovaClínicas, decidida em 30/12/2026: o processo é definido em Dev, testado em Teste e roda de verdade em Prod, tudo à mão. O mHBOS anda separado e, quando o código estiver pronto, automatiza aos poucos o que já roda em Prod.
