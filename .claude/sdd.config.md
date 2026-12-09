# Configuração do Projeto

> Todos os agentes e comandos leem daqui. A stack padrão já vem decidida, para o aluno não
> precisar escolher tecnologia. Se ele quiser trocar uma peça ou acrescentar uma ferramenta, o
> Claude segue `.claude/processo/mudanca.md`, que cuida disso e registra na seção 2.1.

---

## 1. Identidade

| Campo | Valor |
| --- | --- |
| **Produto** | `<preenchido na Preparação>` |
| **Sigla** | `<preenchido na Preparação>` |
| **Responsável** | `<preenchido na Preparação>` |
| **Para quem** | `<preenchido no Briefing>` |
| **Problema que resolve** | `<preenchido no Briefing>` |
| **Repositório GitHub** | `<preenchido na Preparação>` |
| **Endereço no ar (produção)** | `<preenchido no primeiro Deploy>` |
| **Publicação automática ligada** | `não` |
| **Envia e-mails** | `<preenchido no Briefing: sim (AWS SES) ou não>` |

## 1.1 Serviços conectados

Preenchido na Preparação pelo conector do Supabase (`.mcp.json`). Nada aqui é secreto: a URL e a
chave publicável podem ficar no código. Chaves secretas **nunca** entram neste arquivo.

| Ambiente | Projeto Supabase | ID do projeto (`project_ref`) | URL | Chave publicável |
| --- | --- | --- | --- | --- |
| Desenvolvimento | `<sigla>-dev` | `<preenchido na Preparação>` | `<…>` | `<…>` |
| Produção | `<sigla>-prod` | `<preenchido na Preparação>` | `<…>` | `<…>` |

## 2. Stack padrão (a base)

Vale para tudo que **não** estiver na seção 2.1.

| Camada | Escolha |
| --- | --- |
| Estrutura | Monorepo TypeScript (strict) com pnpm workspaces |
| Regras de negócio | `packages/core`: TypeScript puro, sem I/O, sem dependência de nuvem, coberto por testes |
| API | `apps/api`: Hono no Cloudflare Workers |
| Front | `apps/web`: React + Vite + Tailwind CSS, servido pelo mesmo Worker com o Cloudflare Vite plugin |
| Banco e login | Supabase (Postgres + Auth), região São Paulo (sa-east-1). A API usa `@supabase/supabase-js` com o **token do usuário logado**, para o RLS valer em toda consulta |
| Escrita protegida | Dado calculado por regra de negócio (preço, status, saldo…) só é gravado pela API, com a chave secreta do Supabase, depois de validar quem pede; o usuário não tem política de escrita nesses campos |
| Mudanças no banco | Arquivos SQL em `supabase/migrations/`, aplicados pelo **conector do Supabase** (`.mcp.json`): no Code, no banco de desenvolvimento; no Deploy, no de produção |
| Configuração pública | URL do Supabase e chave publicável ficam no código (configuração do Worker, por ambiente). Nada de variável de build no painel |
| Arquivos | Supabase Storage (só se o sistema receber arquivos) |
| Documentos para imprimir | Página React; PDF pela impressão do navegador (`window.print()` com `@media print`) |
| E-mail | AWS SES, só se o aluno quiser enviar e-mails (pergunta do Briefing). Login pelo SMTP do SES no Supabase; avisos pela API, isolados no módulo `email`. Receita: `.claude/ferramentas/aws-ses.md` |
| Testes | Vitest |
| Checagem de código | Biome (lint + formatação) e `tsc` (tipos) |
| Publicação | GitHub + Workers Builds: `main` vai para produção, outras branches geram preview |
| Node | 22 LTS |

**Evitar na base:** html2canvas/jsPDF, bibliotecas com addons nativos (C/C++) no Worker, Docker,
ORM pesado, SDK completo da AWS (use `aws4fetch`), conexão direta ao Postgres com usuário e senha
do banco. Dependência nova só com uma linha de justificativa no plano.

## 2.1 Ferramentas do projeto (trocas e acréscimos)

O que o aluno escolheu diferente da base, ou acrescentou além dela. **Esta tabela vale mais que a
seção 2.** Só o procedimento `.claude/processo/ferramenta.md` escreve aqui, sempre com a confirmação do aluno.

| Tipo | Componente | Base → Escolha | Motivo | Receita | Data |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

<!-- Exemplos:
| troca | Banco e login | Supabase → MySQL próprio do aluno | Já tem os dados lá | pesquisa própria | 2026-12-10 |
| acréscimo | WhatsApp | — → <serviço> | Lembrete de agendamento | .claude/ferramentas/whatsapp.md | 2026-12-10 |
-->



## 3. Comandos de verificação

Rodados antes de declarar qualquer tarefa pronta. **Só existem depois da funcionalidade
`fundacao`**: antes dela, pule esta seção.

```yaml
install:   pnpm install
lint:      pnpm lint
typecheck: pnpm typecheck
test:      pnpm test
build:     pnpm build
run:       pnpm dev
e2e:       —
```

## 4. Estrutura de pastas

| Caminho | Responsabilidade |
| --- | --- |
| `apps/api/` | API Hono: rotas, autenticação, chamada às regras de negócio, banco, e-mail |
| `apps/api/src/email/` | Único módulo que fala com o provedor de e-mail (AWS SES) |
| `apps/web/` | Telas React |
| `packages/core/` | Regras de negócio: funções puras, uma pasta por assunto |
| `packages/core/tests/exemplos/` | Exemplos reais do Briefing (`EX-NN`), usados nos testes |
| `packages/shared/` | Tipos e validações (`zod`) compartilhados entre API e front |
| `supabase/migrations/` | Criação e alteração de tabelas (com RLS), uma por arquivo, aplicadas pelo conector |
| `documentos/` | Tudo que o processo escreve para o aluno: Briefing (fonte da verdade) e materiais |
| `documentos/specs/` `documentos/plans/` `documentos/tasks/` | Spec, Plan e Tasks de cada funcionalidade (a pasta nasce com o primeiro arquivo) |
| `documentos/reports/` | Relatórios de Test e Review, um par por funcionalidade; auditoria de segurança da Entrega final |
| `.claude/` | O kit: processo, configuração, modelos, receitas, agentes, regras e skills |
| `.vscode/settings.json` | Esconde do aluno, no VS Code, tudo que é técnico |

## 5. Convenções de código

- TypeScript strict. Proibido `any`; use `unknown` + validação.
- Toda entrada externa (formulário, API, banco) é validada com `zod` antes de usar.
- `packages/core` não importa nada de `apps/`, não acessa rede, banco, relógio ou aleatoriedade.
  Data atual entra como parâmetro.
- Toda regra de negócio tem comentário apontando a regra do Briefing: `// R-07`.
- Valores em dinheiro em centavos (inteiro). Nunca `float` para dinheiro.
- Telas sempre tratam carregando, erro e vazio. Funcionam no celular.
- Visual com Tailwind, seguindo a identidade visual do Briefing (cores, tom).
- Um componente React por arquivo.

## 6. Convenções de teste

- Toda regra de negócio ganha teste **antes** de ser considerada pronta.
- Cada exemplo real do Briefing vira um teste: situação → resultado esperado.
- Teste comportamento observável, não implementação.
- Rede, banco e relógio sempre simulados nos testes. Nunca dado real.
- Cobrir caminho feliz, erro, vazio e todas as situações especiais da Spec.

## 7. Restrições

- Fase atual: planos gratuitos (veja `CLAUDE.md`, seção 8).
- Cálculo pesado deve rodar em menos de 10 ms de CPU por chamada no Worker. Medir em teste.
- Repositório GitHub **privado**.
- A base cobre sistemas web. Integrações (WhatsApp, pagamento, IA, planilhas…) e trocas de peça
  entram pelo processo de mudança (`.claude/processo/mudanca.md`). App nativo de loja
  (iOS/Android) foge da base: o mesmo processo
  explica o caminho se o aluno quiser.

## 8. Idioma

- Documentos, comentários e conversa: `pt-BR`
- Código, nomes de arquivo e identificadores: `en-US`

## 9. Definição de pronto

Uma funcionalidade só está pronta quando **todas** forem verdadeiras:

- [ ] Existe Spec, plano e tarefas cobrindo a mudança
- [ ] Todos os critérios de aceite foram verificados
- [ ] Comandos da seção 3 passam
- [ ] Migrações novas aplicadas no banco de desenvolvimento, sem alerta de segurança do Supabase
- [ ] Testes correspondentes existem e passam
- [ ] O aluno viu funcionando com os próprios olhos (etapa Test)
