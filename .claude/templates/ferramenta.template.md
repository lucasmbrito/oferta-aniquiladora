# Receita — `<nome da ferramenta>`

| Campo | Valor |
| --- | --- |
| Para quê | `<ex.: enviar mensagens de WhatsApp a partir do sistema>` |
| Tipo | `acréscimo` \| `troca de <componente da base>` |
| Última verificação | `<AAAA-MM-DD>` |
| Autor | `<professor do curso>` |

> Receita aprovada pelo professor. O procedimento de ferramenta (`.claude/processo/ferramenta.md`) usa este arquivo antes de pesquisar por
> conta própria, para todos os alunos seguirem o mesmo caminho.

## 1. Serviço recomendado

- **Serviço:** `<nome>` — `<site oficial>`
- **Por que este:** `<motivo em 1 ou 2 frases>`
- **Alternativas aceitas:** `<nome — quando usar>`
- **Evitar:** `<nome — por quê>`

## 2. Custo

| Plano | Preço | Limite |
| --- | --- | --- |
| `<grátis / teste>` | `<R$ / US$>` | `<…>` |
| `<pago>` | `<…>` | `<…>` |

## 3. O que o aluno precisa ter

- `<conta, número de celular dedicado, cartão, CNPJ, aprovação…>`

## 4. Criar a conta e pegar as chaves (clique a clique)

1. `<…>`
2. `<…>`

**Chaves secretas** (vão para o `.dev.vars` e para o painel da Cloudflare, nunca para o chat):

| Nome da variável | Onde encontrar |
| --- | --- |
| `<EXAMPLE_API_KEY>` | `<caminho no painel>` |

## 5. Como encaixa no sistema

- **Comunicação:** `<API HTTP chamada pelo Worker | webhook recebido pelo Worker | serviço externo>`
- **Funciona no Cloudflare Workers?** `<sim | sim, com ressalva… | não: precisa de …>`
- **Pasta do código:** `<ex.: apps/api/src/whatsapp/>`

## 6. Regras técnicas

<!-- Viram o arquivo .claude/rules/<ferramenta>.md do aluno. -->

- `<ex.: validar a assinatura de todo webhook recebido>`
- `<ex.: só enviar mensagem para quem deu consentimento>`
- `<ex.: falha no envio não trava o agendamento; registra e tenta de novo>`

## 7. Cuidados

- `<riscos, limites, políticas do serviço, LGPD>`

## 8. Funcionalidade sugerida para o roteiro

### `<slug>`

`<o que é e o que inclui, em linguagem simples>`
**Pronto quando:** `<algo que o aluno consegue conferir sozinho>`
