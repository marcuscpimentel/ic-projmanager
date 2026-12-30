Tarefa: renomear o repositório "marcuscpimentel/ic-processos" para "marcuscpimentel/dev-inovaclinicas". Só o nome muda: não altere, não crie e não apague nenhum arquivo, branch ou tag.

Contexto: a frente 2 do projeto passou a se chamar "Dev InovaClínicas". O conteúdo do repositório será atualizado depois, em outra tarefa.

1. Confira o estado atual, sem mudar nada:
   git ls-remote https://github.com/marcuscpimentel/ic-processos
   O esperado é a branch main no commit f46ee66f6652165f4a582fc87c79ff57bcf45860 e a tag copia-2026-12-28. Se for diferente, pare e me mostre a saída.

2. Confira que o nome novo está livre:
   git ls-remote https://github.com/marcuscpimentel/dev-inovaclinicas
   O esperado é erro de repositório não encontrado. Se já existir um repositório com esse nome, pare e me avise.

3. Renomeie o repositório. Use a primeira forma que funcionar:
   a) gh repo rename dev-inovaclinicas -R marcuscpimentel/ic-processos --yes
   b) gh api -X PATCH repos/marcuscpimentel/ic-processos -f name=dev-inovaclinicas
   Se nenhuma funcionar por falta de permissão, pare e me diga exatamente a mensagem de erro, sem tentar outro caminho.

4. Se houver uma cópia local do repositório neste ambiente, atualize o endereço dela:
   git remote set-url origin https://github.com/marcuscpimentel/dev-inovaclinicas.git
   Se não houver cópia local, pule este passo.

5. Confira o resultado:
   git ls-remote https://github.com/marcuscpimentel/dev-inovaclinicas
   O esperado é a mesma branch main no commit f46ee66f6652165f4a582fc87c79ff57bcf45860 e a mesma tag copia-2026-12-28 do passo 1.

6. Não faça commit, push de arquivos, pull request nem merge. Não altere README nem nenhum outro arquivo.

7. Ao final, me mostre:
   - o endereço novo do repositório;
   - a saída do passo 5;
   - se o passo 4 foi feito ou pulado.
