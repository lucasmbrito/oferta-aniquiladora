# Etapa: Deploy (Meio)

| | |
| --- | --- |
| **Pergunta** | Colocar no ar |
| **Lê** | `documentos/reports/<nome>.review.md`; `.claude/sdd.config.md` (seções 1, 1.1 e 3); seção "Passos que dependem do aluno" de `documentos/plans/<nome>.plan.md` (chaves e configurações de produção); `supabase/migrations/`; `.claude/rules/banco.md` |
| **Exige** | Review ✅ e veredito `aprovado` ou `aprovado com ressalvas` (aluno de acordo) |
| **Grava** | Migrações aplicadas no banco `-prod`; *commits* enviados ao GitHub; sistema no ar; endereço e publicação automática no `.claude/sdd.config.md` |
| **Portão** | Banco de produção com todas as migrações, sem alerta de segurança; endereço de produção responde; aluno conferiu |

O aluno não digita nenhum comando: você faz tudo. Ele só clica nos painéis quando for preciso.

**Deu errado em qualquer passo** (verificação, segredo que não sai, migração recusada, sistema
estranho no ar): crie uma **tarefa de correção** ("Origem: Correção: Deploy", com "Pronto quando"
verificável) no fim de `documentos/tasks/<nome>.tasks.md`, desmarque ✅ de **Code**, **Test** e **Review** no
`ROTEIRO.md`, explique ao aluno em 2 frases e encerre a sessão. A correção passa por Code, Test e
Review antes de um novo Deploy.

## Passo 1 — Verificação final

Rode os comandos da seção 3 do `.claude/sdd.config.md` (lint, typecheck, test, build). Falhou: correção.
Nada vai para o ar quebrado.

## Passo 2 — Nada de segredo indo para a internet

1. O `.gitignore` contém `.env`, `.env.*`, `.dev.vars`, `node_modules`, `.wrangler`, `dist` e
   `documentos/reports/seguranca/`.
2. `git add -A` e `git commit` do que ainda não tem *commit* (se houver).
3. Confira **tudo** o que vai subir, inclusive os *commits* locais do Code:
   `git diff origin/main --name-only` não pode ter `.env`, `.dev.vars` nem arquivo de chave; no
   conteúdo de `git diff origin/main`, procure `sb_secret_`, `service_role`, `AKIA`,
   `SECRET_ACCESS_KEY=` e `eyJ`. (`eyJ` só é aceito se for a chave publicável já registrada na
   seção 1.1 do `.claude/sdd.config.md`.)
4. Achou segredo: junte os *commits* sem perder trabalho com `git reset --soft origin/main`, tire
   o segredo do arquivo (ele vai para o `.dev.vars`), `git add -A` e faça um *commit* único. Avise
   o aluno. Se a chave já tinha ido para o GitHub antes, ela está exposta: guie o aluno a gerar
   uma chave nova no painel do serviço.

## Passo 3 — Banco de produção

Pelo conector do Supabase, no projeto `-prod` (ID na seção 1.1), seguindo `.claude/rules/banco.md`:

1. `list_migrations` e compare com os arquivos de `supabase/migrations/`.
2. Aplique **só os que faltam**, em ordem, com `apply_migration` (mesmo nome usado no `-dev`).
   Só arquivos que passaram pelo Review. Nada de `execute_sql` que altere dados em produção.
3. `get_advisors` (tipo `security`) no `-prod`: alerta de segurança é correção.
4. Diga ao aluno: "Atualizei o banco de dados de produção."

O banco vai antes do código: assim o sistema novo já encontra as tabelas de que precisa.

## Passo 4 — Guardar e enviar

1. Último *commit* em português, curto, dizendo o que a funcionalidade entrega (ex.: "Login:
   cadastro, entrada e saída com e-mail").
2. `git push origin main`.
3. Diga: "Salvei uma foto do projeto e enviei para o GitHub."

(Para uma versão de teste sem afetar os usuários, quando o aluno pedir: `git push origin
HEAD:teste --force-with-lease`, que gera um endereço de preview. Não marca ✅.)

## Passo 5 — Publicação automática (só na primeira vez)

Se **Publicação automática ligada** estiver `não` no `.claude/sdd.config.md`, guie o aluno, um passo por
vez, esperando "pronto":

1. https://dash.cloudflare.com → **Workers & Pages** → **Create** → aba **Workers** →
   **Import a repository**.
2. Conectar a conta do GitHub e escolher o repositório do projeto.
3. Conferir os campos que você indicar (nome do Worker, build `pnpm run build`, deploy
   `npx wrangler deploy`, pasta raiz) e clicar **Create and deploy**.
4. **Settings → Builds**: confirmar que branches que não são `main` geram preview.

A configuração pública (URL do Supabase e chave publicável) já está no código: **não** há
variável de build para cadastrar.

Depois: **Publicação automática ligada:** `sim` no `.claude/sdd.config.md`.

## Passo 6 — Chaves e configurações de produção (sempre que houver novas)

Leia "Passos que dependem do aluno" do Plan desta funcionalidade. Para cada item de produção
ainda não feito, guie o aluno, um por vez:

- **Chave secreta:** Cloudflare → o Worker → **Settings → Variables and Secrets** → **Add** →
  tipo **Secret**, nome exato que você indicar, valor de **produção** (nunca o do `-dev`).
  Nunca no chat.
- **Login** (primeira funcionalidade com login): Supabase, projeto `-prod` → **Authentication →
  URL Configuration** → *Site URL* com o endereço no ar e o mesmo endereço em *Redirect URLs*.
  Conforme **Envia e-mails** no `.claude/sdd.config.md`: SMTP do AWS SES (`.claude/ferramentas/aws-ses.md`) ou
  *Confirm email* desligado.

Marque no Plan o que foi feito, para o próximo Deploy não pedir de novo.

## Passo 7 — Conferir no ar

1. Espere a publicação (`npx wrangler deployments list`; leva de 1 a 3 minutos).
2. Endereço de produção (`https://<worker>.<conta>.workers.dev`); na primeira vez, preencha
   **Endereço no ar** no `.claude/sdd.config.md` (e volte ao Passo 6 se o login ainda não tinha o
   endereço).
3. Abra você mesmo (`curl`) e confira que responde.
4. Dê o endereço ao aluno e peça para ele abrir, de preferência também no celular, e fazer o
   caminho da funcionalidade. `AskUserQuestion`: "Está no ar e certo" / "Algo estranho".

## Ao terminar

- **"Está no ar e certo":** ✅ em **Deploy** no `ROTEIRO.md`. Comemore em uma frase: um ciclo
  completo. Diga qual é a próxima funcionalidade do roteiro (ou que chegou a hora da Entrega
  final).
- **"Algo estranho":** peça para ele descrever o que viu e o que esperava. É **correção** (veja
  o início desta etapa): tarefa nova com "Origem: Correção: Deploy", Code, Test e Review
  desmarcados. Diga que a versão no ar continua como está até a correção passar pelo processo.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: o endereço no ar.
