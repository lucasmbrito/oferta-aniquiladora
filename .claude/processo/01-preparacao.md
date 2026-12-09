# Etapa: Preparação (Início)

| | |
| --- | --- |
| **Lê** | `.claude/sdd.config.md`, `ROTEIRO.md` |
| **Grava** | Seções 1 e 1.1 do `.claude/sdd.config.md` (identidade, repositório, projetos do Supabase); itens da Preparação no `ROTEIRO.md` |
| **Portão** | Os 5 itens de "Preparação" do `ROTEIRO.md` com ✅ |

**Nada pode ficar faltando para as próximas etapas.** Se uma informação ou um acesso não estiver
pronto (conta, login, conector), peça ao aluno nesta sessão, com passos clique a clique, e só
marque ✅ depois de conferir você mesmo.

O aluno não é técnico: siga a seção 2 do `CLAUDE.md` à risca. Itens já com ✅: pule e diga que
já estão prontos. Explique na primeira vez: leva de 30 a 60 minutos e pode ser interrompido;
o `/continuar` retoma de onde parou, porque cada item concluído fica marcado no roteiro.

## Passo 1 — Programas

1. Descubra o sistema operacional (Windows ou Mac).
2. Confira cada programa rodando você mesmo: `node --version` (22 ou mais), `pnpm --version`,
   `git --version`, `gh --version`.
3. Mostre ao aluno uma lista simples: ✅ instalado / ⬜ falta.
4. Para o que faltar, **peça autorização uma vez** e instale você mesmo:
   - **Windows:** `winget install OpenJS.NodeJS.LTS`, `winget install Git.Git`,
     `winget install GitHub.cli`. Depois `corepack enable pnpm` (se falhar: `npm install -g pnpm`).
   - **Mac:** se não houver Homebrew, guie o aluno para colar no **Terminal do Mac** o comando
     de instalação de https://brew.sh (é o único passo que ele digita). Depois rode
     `brew install node git gh` e `corepack enable pnpm`.
5. No Windows, programas recém-instalados só aparecem depois de reiniciar o VS Code. Se a
   conferência falhar logo após instalar: marque no `ROTEIRO.md` o que já deu certo e peça para
   o aluno **fechar o VS Code inteiro, abrir de novo e digitar `/continuar`**.
6. Configure o Git com o nome e e-mail do aluno (pergunte), se `git config --global user.name`
   estiver vazio.
7. ✅ "Programas instalados".

## Passo 2 — Nome do sistema

Pergunte, uma coisa de cada vez:

1. Nome do responsável (o próprio aluno, a empresa dele ou o cliente dele).
2. Nome do sistema. Se ele ainda não tiver, pergunte em uma frase o que o sistema faz e sugira
   2 ou 3 nomes curtos. Pode ser provisório.
3. Sigla curta, minúscula, sem espaço nem acento (ex.: `agendafacil`). Vira o nome do
   repositório.

Preencha **Produto**, **Sigla** e **Responsável** na seção 1 do `.claude/sdd.config.md`.
✅ "Nome do sistema definido".

## Passo 3 — Contas

Uma conta por vez: endereço, o que clicar, o que ele vai ver. Espere confirmar com
`AskUserQuestion` ("Pronto" / "Travei") antes da próxima.

1. **GitHub** — https://github.com/signup. Plano gratuito.
2. **Cloudflare** — https://dash.cloudflare.com/sign-up. Plano gratuito.
3. **Supabase** — https://supabase.com, "Start your project", entrar **com a conta do GitHub**.
   Se pedir para criar uma organização, nome livre e plano **Free**. **Não precisa criar
   projeto**: o Claude cria no passo seguinte.

Se o aluno já disse que vai usar outro banco de dados, pergunte se quer criar o Supabase mesmo
assim (ele também cuida do login); a decisão final sai no Briefing.

✅ "Contas criadas".

## Passo 4 — Conector do Supabase e projetos

O conector (`.mcp.json`) deixa você criar os projetos, pegar as informações públicas e aplicar as
mudanças do banco sem pedir nada ao aluno nas próximas etapas.

1. **Ligar o conector.** Peça para o aluno digitar `/mcp` aqui no chat, escolher **supabase** →
   **Authenticate**, entrar no navegador e clicar **Authorize**. Se o `/mcp` não abrir o
   navegador: no terminal do VS Code, rodar `npx @anthropic-ai/claude-code`, digitar `/mcp`,
   fazer o mesmo, e depois fechar esse terminal.
2. Confira chamando `list_organizations`. Se as ferramentas do conector ainda não aparecerem
   nesta conversa: marque no `ROTEIRO.md` o que já está pronto e peça para abrir uma conversa
   nova e digitar `/continuar` (esta etapa retoma daqui).
3. **Criar os projetos** `<sigla>-dev` e `<sigla>-prod`, região `sa-east-1` (São Paulo), na
   organização dele: `get_cost` → `confirm_cost` → `create_project`. Explique que o plano grátis
   permite 2 projetos ativos, um para testes e outro para os usuários de verdade, e que ele
   "dorme" depois de uma semana sem uso.
   - Não deu (limite de projetos grátis, outro projeto já ativo, região recusada): diga o motivo
     numa frase e guie a criação no painel (https://supabase.com/dashboard → **New project**,
     região **South America (São Paulo)**, senha em **Generate a password**; a senha não é usada
     pelo kit e **não deve ser colada no chat**).
4. Para cada projeto: `get_project_url` e `get_publishable_keys`. Preencha a seção **1.1** do
   `.claude/sdd.config.md` (ID, URL e chave publicável). São informações públicas.
5. ✅ "Conector do Supabase ligado e projetos criados".

## Passo 5 — Logins e GitHub

Peça para ele abrir o terminal do VS Code (**Terminal → Novo Terminal**), colar **um de cada
vez** e seguir o que aparecer:

```text
gh auth login --web --git-protocol https
npx wrangler login
```

Explique o que ele vai ver (um código de 8 letras para o GitHub; uma página "Allow" na
Cloudflare). Depois confira você mesmo com `gh auth status` e `npx wrangler whoami`.

Em seguida, você mesmo:

1. Confirme que o `.gitignore` contém `.env`, `.dev.vars` e `node_modules`.
2. `git init -b main` (se ainda não for repositório), `git add -A`, commit "Início do projeto".
3. `gh repo create <sigla> --private --source . --push`.
4. Confira com `gh repo view --json visibility` que está **PRIVATE**. Se não estiver, pare e
   corrija.
5. Preencha **Repositório GitHub** no `.claude/sdd.config.md`.

✅ "Projeto guardado no GitHub".

## Ao terminar

Diga que a próxima etapa é o Briefing: desenhar o sistema juntos, a parte mais importante do
projeto. Sugira separar 1 a 2 horas para ela.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `.claude/sdd.config.md`, os projetos do Supabase e
o repositório no GitHub.
