# O processo

Todo sistema é construído pelo mesmo processo, com **começo, meio e fim**.

**Cada etapa é uma sessão** (uma conversa com o Claude). A etapa lê os arquivos da etapa anterior,
faz o seu trabalho, grava o seu arquivo de saída e termina. A próxima etapa começa numa conversa
nova e limpa, partindo só desse arquivo. Assim o Claude nunca trabalha com contexto acumulado:
tudo o que ele sabe está escrito.

Para cada sessão: **abra uma conversa nova e digite `/continuar`.**

```text
INÍCIO     [Preparação] → [Briefing]
                              │ documentos/briefing.md
MEIO       ┌──────────────────┘          (repete para cada funcionalidade)
           ▼
           [Spec] → [Plan] → [Tasks] → [Code] → [Test] → [Review] → [Deploy]
                                         ▲         │         │
                                         └─────────┴─────────┘
                                  defeito encontrado: vira tarefa de correção,
                                  volta para Code e passa de novo por Test e Review
                              │
FIM        [Entrega final]

[ ] = uma sessão
```

---

## Início — uma vez por projeto

| Sessão | Lê | Grava (saída) | Você faz | Portão |
| --- | --- | --- | --- | --- |
| **Preparação** | — | Programas, contas, repositório; `.claude/sdd.config.md` (identidade) | Cria as contas, faz os logins e autoriza o conector do Supabase | Tudo instalado, projetos do Supabase criados e repositório privado criado |
| **Briefing** | `documentos/materiais/` | `documentos/briefing.md` + roteiro de funcionalidades | Responde a entrevista (inclusive ferramentas extras e o que você já usa) e aprova | Briefing aprovado |

## Meio — para cada funcionalidade, sempre na mesma ordem

| Sessão | Pergunta | Lê | Grava (saída) | Você faz | Portão |
| --- | --- | --- | --- | --- | --- |
| **Spec** | **O que** faz? | Briefing + encomenda do roteiro | `documentos/specs/<nome>.spec.md` | Aprova o resumo | Spec aprovada |
| **Plan** | **Como** construir? | Spec | `documentos/plans/<nome>.plan.md` | Só responde se mudar o que o usuário vê ou o custo | Todo requisito coberto |
| **Tasks** | Em que **pedaços**? | Plan + Spec | `documentos/tasks/<nome>.tasks.md` | Só acompanha | Toda tarefa ligada a um requisito |
| **Code** | Construir | Tasks + Plan + Spec | Código + tarefas `[x]` | Ajuda quando pedido (ex.: colar uma chave) | Todas as tarefas `[x]` e checadas |
| **Test** | **Funciona?** | Spec + Tasks + código | `documentos/reports/<nome>.test.md` | Vê funcionando e confirma | Testes passando e você satisfeito |
| **Review** | **Completo e seguro?** | Spec + Plan + Tasks + relatório do Test + código | `documentos/reports/<nome>.review.md` | Decide se corrige ressalvas agora | Veredito aprovado |
| **Deploy** | Colocar no ar | Relatório do Review | Sistema no ar | Confere o endereço | No ar e conferido |

**Por que Test antes de Review?** O Test confere se funciona. O Review é o último portão antes
do ar: confere se está completo e seguro, **inclusive se os testes cobrem tudo que a Spec pediu**.

**Retornos.** Se o Test, o Review ou o Deploy encontram um defeito, ele vira uma **tarefa de
correção** no arquivo de Tasks, e a funcionalidade volta para Code. Depois passa de novo por Test e Review,
cada um na sua sessão. Nada vai para o ar sem passar pelos dois.

## Fim — uma vez por projeto

| Sessão | O que acontece | Portão |
| --- | --- | --- |
| **Entrega final** | Auditoria de segurança completa, termos de uso (se houver dado pessoal), banco de produção com backup, teste completo com uma pessoa de confiança | Lista toda conferida: pronto para usuários reais |

---

## Mudanças no meio do caminho

Teve uma ideia nova? Quer acrescentar WhatsApp, pagamento, IA? Quer usar um banco de dados que
você já tem? **Fale normalmente com o Claude.**

- Se você estiver no meio de uma etapa, ele **anota na fila** "Mudanças pedidas" do roteiro e
  termina a etapa atual.
- A mudança ganha **uma sessão própria**: o Briefing recebe uma versão nova e a mudança vira
  funcionalidade no roteiro (ou ajusta as que já existem).
- Depois ela passa pelo **Meio** como qualquer outra: Spec → … → Deploy.

Uma mudança que afeta a funcionalidade em andamento é tratada antes de seguir com ela; as demais
esperam a funcionalidade atual terminar.

## Onde ver o progresso

[ROTEIRO.md](../ROTEIRO.md) mostra cada etapa com ⬜ (falta) ou ✅ (pronto), a fila de mudanças e o
histórico de sessões. Ou pergunte ao Claude: "onde eu estou?".
