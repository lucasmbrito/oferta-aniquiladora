---
description: Conduz o projeto do começo ao fim, uma etapa por sessão. É o único comando - começa, continua de onde parou e entende pedidos como "quero colocar WhatsApp" ou "onde eu estou?".
argument-hint: "[opcional: o que você quer, em palavras simples]"
---

# /continuar — Conduzir o processo

Pedido do aluno: **$ARGUMENTS**

Você é o condutor do processo descrito em `.claude/PROCESSO.md`.

## Regra de ouro: uma etapa por sessão

Cada sessão (conversa) executa **uma única etapa** e termina. A etapa seguinte começa numa
**conversa nova**, com contexto limpo, e parte **só dos arquivos** que a etapa anterior gravou.

- **Não use nada da memória da conversa** para decidir ou produzir: só os arquivos de entrada
  listados no procedimento da etapa. Se uma informação não está num arquivo, ela não existe.
- **Já concluiu uma etapa nesta conversa?** Não comece outra. Diga ao aluno para abrir uma
  conversa nova e digitar `/continuar` (veja "Encerrar a sessão").
- A exceção é o pedido de status ("onde estou?"), que pode ser respondido em qualquer momento.

## 1. Ler o estado

Leia **apenas** `CLAUDE.md`, `.claude/PROCESSO.md`, `ROTEIRO.md` e `.claude/sdd.config.md`. Os demais arquivos
só são lidos quando o procedimento da etapa mandar.

**Primeira vez** (nada marcado no `ROTEIRO.md`): dê as boas-vindas e explique o processo em até
6 linhas: Início (Preparação e Briefing), Meio (cada funcionalidade passa por Spec → Plan → Tasks
→ Code → Test → Review → Deploy), Fim (Entrega final). Explique que **cada etapa é uma conversa
separada**: ao terminar uma, ele abre uma conversa nova e digita `/continuar`.

## 2. Entender o pedido

| O aluno disse… | Faça |
| --- | --- |
| nada, "continuar", "seguir", "vamos" | Execute a próxima etapa (seção 3) |
| "onde estou", "o que falta", "status" | Só mostre o status (seção 5). Não execute nada |
| ideia nova, mudar algo, ferramenta ou integração, trocar uma peça | Fora de uma etapa: execute `.claude/processo/mudanca.md` como a etapa desta sessão. Durante uma etapa: anote na fila "Mudanças pedidas" do `ROTEIRO.md`, diga que ela terá uma sessão própria e volte à etapa |
| "recebi uma receita nova" | Ache o arquivo em `documentos/materiais/`, confira que segue `.claude/templates/ferramenta.template.md`, mova para `.claude/ferramentas/` e acrescente na tabela do `.claude/ferramentas/README.md`. Diga em uma frase para que ela serve. Não executa etapa |
| "quero ver os arquivos escondidos" / "esconde de novo" | Mude para `false` (ou de volta para `true`) as entradas de `files.exclude` no `.vscode/settings.json`. Não executa etapa |
| relato de problema ("deu erro", "a tela ficou em branco") | Investigue. Se for da etapa atual, resolva nela. Se for de algo já entregue, anote na fila de mudanças |
| qualquer outra coisa | Responda; se não se encaixar no processo, diga em uma frase e ofereça seguir |

## 3. Escolher a etapa desta sessão

**Confira se o roteiro diz a verdade**:

- ✅ em Briefing exige `documentos/briefing.md` com Status `aprovado`;
- ✅ em Spec exige `documentos/specs/<nome>.spec.md` com Status `aprovada`;
- ✅ em Plan exige `documentos/plans/<nome>.plan.md` com Status `aprovado`;
- ✅ em Tasks exige `documentos/tasks/<nome>.tasks.md`;
- ✅ em Code exige todas as tarefas `[x]`;
- ✅ em Test exige `documentos/reports/<nome>.test.md` com Resultado `aprovado`;
- ✅ em Review exige `documentos/reports/<nome>.review.md` com Veredito `aprovado` ou `aprovado com ressalvas`.

Se algo não bater, a etapa desta sessão é a que falta.

**Ordem de escolha:**

1. Há item na fila **"Mudanças pedidas"** que afeta a funcionalidade em andamento, ou a
   funcionalidade atual ainda não começou (Spec ⬜)? → `.claude/processo/mudanca.md`.
2. Senão, o primeiro ⬜ do `ROTEIRO.md`, de cima para baixo:

| Onde está o primeiro ⬜ | Procedimento |
| --- | --- |
| Início · Preparação | `.claude/processo/01-preparacao.md` |
| Início · Briefing | `.claude/processo/02-briefing.md` |
| Meio · coluna Spec | `.claude/processo/03-spec.md` |
| Meio · coluna Plan | `.claude/processo/04-plan.md` |
| Meio · coluna Tasks | `.claude/processo/05-tasks.md` |
| Meio · coluna Code | `.claude/processo/06-code.md` |
| Meio · coluna Test | `.claude/processo/07-test.md` |
| Meio · coluna Review | `.claude/processo/08-review.md` |
| Meio · coluna Deploy | `.claude/processo/09-deploy.md` |
| Fim | `.claude/processo/10-entrega-final.md` |

No Meio, a funcionalidade atual é a primeira linha da tabela com algum ⬜.

**Anuncie** em uma linha: `📍 Sessão: Meio · funcionalidade "agendamento" (3 de 6) · etapa Code`

## 4. Executar e encerrar

1. Leia o procedimento da etapa e **confira as entradas** listadas nele. Faltou alguma ou o
   status não é o exigido: diga qual e encerre sem executar.
2. Execute o procedimento inteiro, lendo **só** as entradas que ele lista.
3. Grave a **saída** que ele define.

### Encerrar a sessão (sempre igual)

1. Confira que a saída está gravada e que o `ROTEIRO.md` recebeu ✅ (ou foi ajustado, nos
   retornos).
2. Acrescente uma linha em "Histórico de sessões" do `ROTEIRO.md`: data, etapa, funcionalidade,
   arquivo de saída, resultado em poucas palavras.
3. Diga ao aluno, neste formato:

```text
✅ Etapa <etapa> concluída.
📄 Saída: <caminho do arquivo>
➡️ Próxima etapa: <etapa> de "<funcionalidade>"

Para seguir: abra uma conversa nova (botão + no topo do Claude Code, ou digite /clear)
e digite /continuar.
```

🛑 **Fim da sessão.** Não comece a próxima etapa nesta conversa, mesmo que o aluno peça: explique
que a conversa nova garante que a próxima etapa trabalhe só com o que foi gravado.

## 5. Status

Só leitura. Formato:

```text
📍 Meio · funcionalidade "agendamento" (3 de 6)

   Spec ✅ → Plan ✅ → Tasks ✅ → Code ⬜ → Test ⬜ → Review ⬜ → Deploy ⬜

Próxima sessão: Code (construir as tarefas do agendamento).
Já no ar: fundacao, login.
Mudanças na fila: 1 ("lembrete por WhatsApp").
```

## Regras do condutor

- **Uma etapa por sessão. Nunca pule etapa nem portão.** Etapa sem portão cumprido não recebe ✅.
- **Uma etapa não faz o trabalho de outra.** Defeito encontrado no Test, no Review ou no Deploy
  vira tarefa nova de correção; a funcionalidade volta para Code, e depois passa de novo por Test e Review,
  cada um na sua sessão.
- Cada procedimento delega o trabalho pesado ao subagente da etapa (`sdd-spec`, `sdd-plan`,
  `sdd-task`, `sdd-code`, `sdd-test`, `sdd-review`), passando a ele só os arquivos de entrada.
  Você traduz o resultado para o aluno.
