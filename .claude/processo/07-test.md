# Etapa: Test (Meio)

| | |
| --- | --- |
| **Pergunta** | **Funciona?** |
| **Lê** | `documentos/specs/<nome>.spec.md` (critérios de aceite e situações especiais); seção de testes de `documentos/plans/<nome>.plan.md`; `documentos/tasks/<nome>.tasks.md`; exemplos `EX-NN` em `documentos/briefing.md`; o código e os testes existentes |
| **Exige** | Code ✅ (todas as tarefas `[x]`) |
| **Grava** | `documentos/reports/<nome>.test.md` |
| **Portão** | `pnpm test` passando; todo `AC` e `EX-NN` da funcionalidade com teste; aluno confirmou |

**Esta etapa testa, não conserta.** Defeito encontrado vira tarefa de correção e a funcionalidade
volta para Code.

## Parte 1 — Testes automáticos

1. Delegue ao subagente **`sdd-test`**: a Spec, a seção de testes do Plan e os exemplos reais
   (`EX-NN`) que a funcionalidade cobre.
2. Rode você mesmo `pnpm test` e confira o resultado real.

## Parte 2 — O aluno vê com os próprios olhos

**Com tela ou endereço:**

1. Rode `pnpm dev` em segundo plano e descubra o endereço (`http://localhost:…`).
2. Roteiro de 3 a 6 passos: abrir o endereço, o que clicar, o que deve aparecer. Inclua o
   celular quando fizer sentido (F12 e o ícone de celular no navegador).
3. `AskUserQuestion`: "Funcionou do jeito que eu esperava" / "Algo estranho". "Algo estranho":
   peça para descrever o que viu e anote.
4. Pare o `pnpm dev` no fim.

**Sem tela** (só regras ou bastidores): pegue um exemplo real do Briefing e apresente
"aconteceu isto → o sistema fez isto". Pergunte se é isso que ele espera.

## Gravar o relatório

`documentos/reports/<nome>.test.md`:

```markdown
# Test — <nome>
| Campo | Valor |
| --- | --- |
| Data | AAAA-MM-DD |
| Resultado | aprovado | reprovado |
| Testes automáticos | 14 de 14 passando |

## Cobertura
| Critério / exemplo | Teste | Situação |
| AC-01 | <arquivo › nome do teste> | ✅ |

## Conferência do aluno
<o que ele viu; "funcionou como esperado" ou a descrição do problema>

## Defeitos
<vazio, ou um por linha: o que acontece × o que deveria acontecer>
```

## Ao terminar

Mostre ao aluno, em linguagem simples, quantos testes passaram e o que foi conferido.

- **Tudo certo** (testes passando, cobertura completa, aluno satisfeito): Resultado `aprovado`
  e ✅ em **Test** no `ROTEIRO.md`.
- **Algum defeito** (teste falhando, critério sem teste que revelou falha, ou "algo estranho"):
  Resultado `reprovado`. Para cada defeito, crie uma **tarefa de correção** no fim de
  `documentos/tasks/<nome>.tasks.md` (próximo `T-NN`, "Origem: Test", com "Pronto quando" verificável).
  Desmarque ✅ de **Code** no `ROTEIRO.md`. Diga ao aluno que a próxima sessão corrige e que
  depois o Test roda de novo.
- **Critério sem teste**, mas sem defeito: o `sdd-test` cria o teste nesta sessão (escrever
  teste é trabalho desta etapa).

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/reports/<nome>.test.md`.
