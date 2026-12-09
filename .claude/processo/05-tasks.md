# Etapa: Tasks (Meio)

| | |
| --- | --- |
| **Pergunta** | Em que **pedaços** e em que **ordem**? |
| **Lê** | `documentos/plans/<nome>.plan.md`; `documentos/specs/<nome>.spec.md`; `.claude/templates/tasks.template.md` |
| **Exige** | Plan com Status `aprovado` |
| **Grava** | `documentos/tasks/<nome>.tasks.md` |
| **Portão** | Toda tarefa ligada a um `RF`; nenhuma depende de outra que vem depois; todo `RF` com tarefa |

## Passos

1. Delegue ao subagente **`sdd-task`**: o Plan como entrada, a Spec como referência e o caminho
   `documentos/tasks/<nome>.tasks.md`.
2. Confira:
   - toda tarefa tem "Em palavras simples", "Depende de", "Atende" e "Pronto quando";
   - nenhuma tarefa depende de outra que vem depois;
   - todo `RF` tem tarefa (tabela "Cobertura dos requisitos");
   - passos do aluno marcados em "Precisa do aluno".

## Com o aluno

Sem aprovação: só informe.

```text
<N> tarefas, em <M> entregas.
1. <frase simples da T-01>
2. <frase simples da T-02>
…
Vou precisar de você em: T-04 (colar a chave do banco).
```

✅ em **Tasks** no `ROTEIRO.md`.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/tasks/<nome>.tasks.md`.
