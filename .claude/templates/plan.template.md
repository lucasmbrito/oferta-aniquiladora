# Plan — `<nome da funcionalidade>`

| Campo | Valor |
| --- | --- |
| Funcionalidade | `<slug>` |
| Spec | [`documentos/specs/<slug>.spec.md`](../specs/) |
| Status | `rascunho` \| `aprovado` |

## 0. Em palavras simples

<!-- Para o aluno: 2 ou 3 frases dizendo como vai ser construído, sem jargão. -->

## 1. Arquitetura

```text
<entrada> → <camada> → <camada> → <saída>
```

## 2. Tecnologias usadas

| Escolha | Para quê | Por quê (ligado a `RF-NN`) |
| --- | --- | --- |
| `<tec>` | `<uso>` | `<motivo; alternativa descartada>` |

> Sempre dentro da stack do projeto: base (seção 2) + ferramentas do projeto (seção 2.1) do
> `.claude/sdd.config.md`. Dependência nova precisa de justificativa. Ferramenta nova passa pelo processo de mudança.

## 3. Arquivos e pastas

| Caminho | Responsabilidade | Novo? |
| --- | --- | --- |
| `<path>` | `<o que vive aqui>` | `sim` \| `não` |

## 4. Modelo de dados

```ts
// Tipos e contratos principais: assinaturas, não implementação.
```

```sql
-- Tabelas novas ou alteradas, com as políticas de RLS.
```

## 5. Caminho do dado

<!-- Entrada → validação → processamento → salvar → mostrar. O que acontece quando cada etapa falha. -->

## 6. Serviços externos

| Serviço | Uso | Chave secreta | Limite do plano grátis | Se falhar… |
| --- | --- | --- | --- | --- |
| `<qual>` | `<para quê>` | `<nome da variável>` | `<limite>` | `<comportamento>` |

## 7. Passos que dependem do aluno

<!-- Tudo que só o aluno pode fazer: criar conta, colar chave no .dev.vars, clicar no painel.
     Para cada um: em qual tarefa acontece e o caminho clique a clique. Vazio se não houver. -->

| Passo | Em qual tarefa | Onde |
| --- | --- | --- |
| `<ex.: colar a chave do Supabase>` | `T-NN` | `<.dev.vars | painel Cloudflare → …>` |

## 8. Estado

<!-- Onde cada informação vive (banco, tela, regras de negócio) e quem pode mudá-la. -->

## 9. Erros, carregando e vazio

| Situação | Como detecta | O que o usuário vê | Como recupera |
| --- | --- | --- | --- |
| carregando | — | `<indicador>` | — |
| erro | `<como>` | `<mensagem simples>` | `<tentar de novo?>` |
| vazio | `<como>` | `<estado vazio>` | — |

## 10. Testes

- **Unitários:** `<o que, com Vitest>`
- **Exemplos reais do Briefing:** `<quais EX-NN viram teste>`
- **Integração:** `<quais encaixes>`
- **Conferência manual do aluno (etapa Test):** `<o que ele vai abrir e clicar>`

## 11. Decisões e alternativas

| Decisão | Alternativa descartada | Por quê | Risco assumido |
| --- | --- | --- | --- |
| `<qual>` | `<qual>` | `<razão>` | `<qual>` |

## 12. Rastreabilidade

| Requisito | Coberto por (seção deste plano) |
| --- | --- |
| `RF-01` | `<seção>` |

> Requisito sem cobertura é buraco no plano. Item do plano sem requisito é excesso: corte.
