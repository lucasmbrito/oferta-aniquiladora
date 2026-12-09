# Etapa: Mudança (sessão própria)

| | |
| --- | --- |
| **Lê** | O pedido (do aluno nesta sessão ou da fila "Mudanças pedidas" do `ROTEIRO.md`); `documentos/briefing.md`; `ROTEIRO.md`; `.claude/sdd.config.md` (seções 2 e 2.1); `.claude/ferramentas/` |
| **Grava** | `documentos/briefing.md` com versão nova; `ROTEIRO.md` (funcionalidade nova ou ajustada, fila atualizada); seção 2.1 do `.claude/sdd.config.md` e `.claude/rules/` quando for ferramenta |
| **Portão** | A mudança está no Briefing e no roteiro, ou registrada como "depois" |

Usada quando o aluno traz algo novo: uma ideia, uma regra diferente, uma ferramenta ou
integração (WhatsApp, pagamento, IA…), a troca de uma peça da base, ou um problema em algo já
entregue.

Princípio: **toda mudança entra pelo Briefing e vira funcionalidade no roteiro.** Assim ela passa
pelo mesmo processo de todo o resto (Spec → Plan → Tasks → Code → Test → Review → Deploy), e nada
entra no sistema sem Spec, Test e Review.

**Esta sessão decide e registra, não constrói.**

## Fila

Pedido feito durante outra etapa vai para a fila "Mudanças pedidas" do `ROTEIRO.md` (data,
pedido nas palavras do aluno, situação `pendente`). Esta sessão trata **um item por vez**, na
ordem, e marca cada um como `tratado` ao final.

## 1. Classificar

| Tipo | Exemplo |
| --- | --- |
| **Ideia nova** | "quero que o cliente possa avaliar o atendimento" |
| **Ajuste** | "a regra de cancelamento mudou para 48 h" |
| **Ferramenta nova** | "quero mandar WhatsApp", "quero cobrar pelo sistema" |
| **Troca de peça** | "já tenho um banco MySQL e quero usar ele" |
| **Problema em produção** | "o botão de agendar não funciona no celular" |

Na dúvida, pergunte com `AskUserQuestion`.

## 2. Entender e decidir

- **Ideia nova / ajuste:** faça as perguntas do Briefing que se aplicam (para quem, o que
  acontece, regra, exemplo concreto). Uma pergunta por vez.
- **Ferramenta nova / troca de peça:** siga `.claude/processo/ferramenta.md`.
- **Problema em produção:** descubra o que acontece e o que deveria acontecer, com um exemplo.
  Vira funcionalidade de correção (ex.: `correcao-agendamento-celular`), na frente da fila.

Pergunte também com `AskUserQuestion`: **"Agora"** (entra no roteiro) / **"Depois"** (vai para
"Ideias para depois" no Briefing).

## 3. Atualizar o Briefing

Altere `documentos/briefing.md`, suba a versão (1.0 → 1.1) e registre no "Histórico de versões".
Escreva tudo que o aluno disse e importa: a próxima sessão só vai saber o que estiver escrito.

## 4. Atualizar o roteiro

- **Algo novo** (ideia, ferramenta, correção): linha nova na tabela do Meio do `ROTEIRO.md`,
  todas as colunas ⬜, **logo depois da funcionalidade em andamento** (correção de produção: antes
  dela, se ainda não começou), e o bloco em "O que é cada funcionalidade", com **Pronto quando:**.
- **Ajuste ou troca** que afeta funcionalidades existentes: atualize o bloco de cada uma. Nas que
  já tinham ✅, desmarque a partir de **Spec**, para passarem de novo pelo processo. Diga ao aluno
  quais foram e por quê.

## Ao terminar

Resuma em 2 linhas o que mudou e onde entrou no roteiro.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/briefing.md` (versão nova) e
`ROTEIRO.md`.
