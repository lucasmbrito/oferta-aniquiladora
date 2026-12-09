# Etapa: Code (Meio)

| | |
| --- | --- |
| **Pergunta** | Construir |
| **Lê** | `documentos/tasks/<nome>.tasks.md`; `documentos/plans/<nome>.plan.md`; `documentos/specs/<nome>.spec.md`; o código existente |
| **Exige** | Arquivo de Tasks existente (Tasks ✅) |
| **Grava** | Código e testes; migrações aplicadas no banco `-dev`; um *commit* local por tarefa; tarefas marcadas `[x]` no arquivo de Tasks |
| **Portão** | Todas as tarefas `[x]`; comandos de verificação passando; banco `-dev` com todas as migrações |

**Uma sessão para todas as tarefas.** Construa todas as tarefas pendentes, em ordem, nesta
sessão. Cada tarefa vai para um subagente `sdd-code` com contexto próprio: na conversa principal
fica só o resumo de cada uma, por isso a sessão aguenta muitas tarefas.

Se a sessão for interrompida (o aluno fechou, caiu a conexão), a próxima sessão de Code continua
da primeira tarefa pendente, porque cada tarefa concluída já está marcada `[x]` no arquivo.

As **tarefas de correção** (criadas pelo Test ou pelo Review) entram aqui como qualquer outra.

Diga ao aluno, em uma linha, quantas tarefas vai construir e em quais vai precisar dele.

## Para cada tarefa pendente, na ordem

1. Dependências ("Depende de") precisam estar `[x]`. Se não, pare e diga qual falta.
2. Marque `[~] em andamento`.
3. **Tarefa que precisa do aluno:** faça essa parte com ele antes de delegar:
   - chave secreta: crie/abra o `.dev.vars` com o nome da variável e o valor vazio; diga onde
     copiar o valor (caminho clique a clique) e peça para ele colar depois do `=` e salvar
     (Ctrl+S / Cmd+S). **Nunca peça a chave no chat.** Confira só que o valor não está vazio,
     sem mostrá-lo;
   - painel ou conta: passos numerados, um por vez, esperando "pronto".
4. Delegue ao subagente **`sdd-code`**: o texto completo da tarefa, os caminhos da Spec e do
   Plan, e a instrução de rodar os comandos de verificação do `.claude/sdd.config.md`.
5. **Migração nova** em `supabase/migrations/`? Aplique você mesmo no projeto `-dev` (ID na
   seção 1.1 do `.claude/sdd.config.md`) com `apply_migration` do conector do Supabase, seguindo
   `.claude/rules/banco.md`. Depois `get_advisors` (tipo `security`): alerta é falha da tarefa.
6. Rode você mesmo os comandos de verificação (seção 3 do `.claude/sdd.config.md`; antes da `fundacao`
   existir, pule) e confira cada item de "Pronto quando".
7. Deu certo: `[x]`, atualize o "Progresso" do arquivo e faça o **ponto de restauração**:
   - `git add -A` e `git diff --cached --name-only`: nenhum `.env`, `.dev.vars` ou arquivo com
     chave (se aparecer, tire do *commit* e confira o `.gitignore`);
   - `git commit -m "T-03: <frase simples>"`. **Sem enviar ao GitHub**: o envio é do Deploy.

   Avise em uma linha: `✅ T-03 — <frase simples> (3 de 8)`.
8. Falhou: até 2 novas tentativas com o `sdd-code`. Continuou falhando: `[!] bloqueada: <motivo
   simples>`, explique em 2 frases e encerre a sessão. Nunca construa em cima de base quebrada.
   Se a tentativa estragou algo que funcionava, conte ao aluno e volte ao último ponto de
   restauração (o *commit* da tarefa anterior) com `git restore .` e `git clean -fd`. Os dois só
   desfazem o que mudou depois desse *commit* e não tocam no `.dev.vars` (ignorado pelo Git).

## Trabalho extra descoberto

Vira tarefa nova no fim do arquivo, com o próximo número livre. Avise o aluno.

## Ao terminar

- Todas as tarefas `[x]`: ✅ em **Code** no `ROTEIRO.md`.
- Alguma tarefa `[!] bloqueada`: não marque ✅; diga qual e por quê.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: o código e `documentos/tasks/<nome>.tasks.md`
atualizado.
