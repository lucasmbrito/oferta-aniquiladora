# Etapa: Spec (Meio)

| | |
| --- | --- |
| **Pergunta** | **O que** esta funcionalidade faz? |
| **Lê** | `documentos/briefing.md`; o bloco da funcionalidade em "O que é cada funcionalidade" do `ROTEIRO.md`; Specs já aprovadas em `documentos/specs/` (para não contradizer); `.claude/templates/spec.template.md` |
| **Exige** | Briefing `aprovado`; funcionalidades anteriores com ✅ em Deploy |
| **Grava** | `documentos/specs/<nome>.spec.md` com Status `aprovada` |
| **Portão** | Todo `RF` tem `AC`; nenhuma pergunta em aberto para o aluno; aluno aprovou |

## Passos

1. O bloco da funcionalidade no `ROTEIRO.md` é a encomenda.
2. Dúvida **sobre o produto** (o que o usuário vê, o que o sistema faz, regra do negócio)?
   Pergunte ao aluno, no máximo 3 perguntas, com `AskUserQuestion`. Dúvida técnica não se
   pergunta.
3. Delegue ao subagente **`sdd-spec`**: o nome da funcionalidade, a encomenda, as respostas do
   aluno e o caminho `documentos/specs/<nome>.spec.md`.
4. Confira: todas as seções do template existem, todo `RF` tem `AC`, "Em palavras simples" sem
   jargão.

## Perguntas em aberto

- Marcada `técnica`: decida você, pela opção mais simples, e registre em "Premissas".
- Marcada `aluno`: pergunte com `AskUserQuestion`, com opções concretas e uma recomendação.
  Registre a resposta **na Spec**: a próxima sessão só vai saber o que estiver escrito.

## Aprovação

1. Mostre: "Em palavras simples"; o que vai funcionar (uma linha por `RF`, sem o código); o que
   fica de fora e para qual funcionalidade vai.
2. `AskUserQuestion`: "Aprovar" / "Quero mudar algo".
3. Aprovada: Status `aprovada` e ✅ em **Spec** no `ROTEIRO.md`.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/specs/<nome>.spec.md`.
