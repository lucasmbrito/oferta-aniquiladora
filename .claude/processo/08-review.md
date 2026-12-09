# Etapa: Review (Meio)

| | |
| --- | --- |
| **Pergunta** | Está **completo e seguro**? É o último portão antes do Deploy |
| **Lê** | `documentos/specs/<nome>.spec.md`; `documentos/plans/<nome>.plan.md`; `documentos/tasks/<nome>.tasks.md`; `documentos/reports/<nome>.test.md`; `documentos/briefing.md`; `CLAUDE.md` (seções 5, 6 e 7); a skill `.claude/skills/security-audit/`; o que mudou desde o último Deploy (`git diff origin/main` e arquivos novos) |
| **Exige** | Test ✅ e `documentos/reports/<nome>.test.md` com Resultado `aprovado` |
| **Grava** | `documentos/reports/<nome>.review.md` |
| **Portão** | Veredito `aprovado`, ou `aprovado com ressalvas` com o aluno de acordo |

**Esta etapa revisa, não conserta.** Correção vira tarefa e a funcionalidade volta para Code.

## Passos

1. Delegue ao subagente **`sdd-review`** os arquivos de entrada e o que mudou desde o último
   Deploy (`origin/main` é a última versão enviada; os *commits* locais do Code e o que não tem
   *commit* entram na comparação). Ele confere também se os testes cobrem todos os critérios de
   aceite, e faz a **revisão de segurança** com a skill `security-audit` no modo de orientação
   (só lê o código, não roda nada e não cria a pasta de auditoria).
2. Rode você mesmo `get_advisors` (tipo `security`) do conector do Supabase no projeto `-dev`.
   Alerta de segurança entra nos achados como `[bloqueante]`.
3. Receba os achados `[bloqueante]`, `[recomendado]` e `[nit]` e o veredito.

## Com o aluno

Traduza o veredito numa frase e numa lista curta:

- **Aprovado** → "Está tudo certo: completo, testado e seguro."
- **Aprovado com ressalvas** → "Pode ir para o ar. Encontrei <N> melhorias pequenas." Uma linha
  simples cada. `AskUserQuestion`: "Corrigir antes de ir para o ar (recomendado)" / "Ir para o ar
  assim e corrigir depois".
- **Bloqueado** → "Antes de ir para o ar, preciso corrigir <N> coisas." Uma linha cada, com o
  risco ("um usuário poderia ver dados de outro").

## Gravar o relatório

`documentos/reports/<nome>.review.md`:

```markdown
# Review — <nome>
| Campo | Valor |
| --- | --- |
| Data | AAAA-MM-DD |
| Veredito | aprovado | aprovado com ressalvas | bloqueado |
| Decisão do aluno | — | corrigir antes | seguir e corrigir depois |

## Achados
| Nível | Arquivo:linha | Problema | Consequência | Correção sugerida |

## Resumo para o aluno
<as frases simples mostradas a ele>
```

## Ao terminar

- **Aprovado**, ou **com ressalvas** e o aluno escolheu seguir: ✅ em **Review** no `ROTEIRO.md`.
  Ressalvas adiadas viram uma linha na fila "Mudanças pedidas" do `ROTEIRO.md`.
- **Bloqueado**, ou **com ressalvas** e o aluno escolheu corrigir: para cada achado a corrigir,
  crie uma **tarefa de correção** no fim de `documentos/tasks/<nome>.tasks.md` ("Origem: Review"). Os
  `[nit]` entram numa única tarefa "pequenos ajustes". Desmarque ✅ de **Code** e de **Test** no
  `ROTEIRO.md`. Diga ao aluno que vêm três sessões: Code corrige, Test confere e Review revisa de
  novo.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/reports/<nome>.review.md`.
