# Etapa: Plan (Meio)

| | |
| --- | --- |
| **Pergunta** | **Como** vamos construir? |
| **Lê** | `documentos/specs/<nome>.spec.md`; `documentos/briefing.md`; `.claude/sdd.config.md` (seções 2 e 2.1); receitas em `.claude/ferramentas/` das ferramentas usadas; Plans anteriores em `documentos/plans/`; o código existente; `.claude/templates/plan.template.md` |
| **Exige** | Spec com Status `aprovada` |
| **Grava** | `documentos/plans/<nome>.plan.md` com Status `aprovado` |
| **Portão** | Todo `RF` coberto na Rastreabilidade; stack do projeto respeitada; passos do aluno listados |

## Passos

1. Delegue ao subagente **`sdd-plan`**: a Spec como fonte da verdade e o caminho
   `documentos/plans/<nome>.plan.md`.
2. Confira:
   - a Rastreabilidade cobre todos os `RF` da Spec;
   - nenhuma tecnologia fora da stack do projeto (seções 2 e 2.1 do `.claude/sdd.config.md`) sem
     justificativa;
   - "Passos que dependem do aluno" preenchida (ou explicitamente vazia).
3. Faltou algo: peça ao agente para corrigir.
4. Agente devolveu "precisa de ferramenta para <X>": explique ao aluno em uma frase e
   **anote na fila "Mudanças pedidas"** do `ROTEIRO.md` ("ferramenta para <X>, necessária para
   <funcionalidade>"). Não grave o Plan como aprovado: encerre a sessão. A próxima sessão trata a
   mudança e, depois, o Plan é refeito.

## Com o aluno

O Plan é técnico: **não peça para ele ler**. Mostre só:

- "Em palavras simples" do Plan;
- os passos que vão depender dele, para ele já saber o que vem;
- decisões que mudem **o que o usuário vê** ou **quanto o aluno paga**: só essas viram pergunta.
  A resposta é registrada **no Plan**.

Sem pergunta pendente: Status `aprovado` e ✅ em **Plan** no `ROTEIRO.md`.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/plans/<nome>.plan.md`.
