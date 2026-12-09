---
paths:
  - "supabase/**"
---

# Regras — Banco (Supabase)

> Regras da base. Se o banco foi trocado (seção 2.1 do `.claude/sdd.config.md`), o procedimento
> `.claude/processo/ferramenta.md` ajusta este arquivo para o banco novo, mantendo os mesmos
> princípios.

## Migrações

- Toda mudança de banco é um arquivo novo em `supabase/migrations/`, com nome
  `<AAAAMMDDHHMMSS>_<descricao_em_ingles>.sql`. Nunca editar migração já aplicada: corrija com
  outra migração.
- Quem aplica é o **conector do Supabase** (`.mcp.json`), com `apply_migration`, usando como nome
  a parte `<descricao_em_ingles>` do arquivo:
  - **Code:** no projeto `-dev`, logo depois da tarefa que criou o arquivo;
  - **Deploy:** no projeto `-prod`, só os arquivos que ainda não estão em `list_migrations`, na
    ordem, **antes** do envio ao GitHub.
- Depois de aplicar, rode `get_advisors` (tipo `security`) no mesmo projeto. Alerta de RLS ou de
  segurança é defeito: corrija com uma migração nova.
- Migração de produção só **acrescenta** (tabela, coluna, política). Apagar coluna ou tabela com
  dado exige confirmação do aluno e cópia antes.
- `-dev` e `-prod` sempre com as mesmas migrações. Dado de teste só no `-dev`.

## RLS e políticas

- **RLS ligado em toda tabela**, com política explícita na mesma migração. Sem exceção.
- Leitura: cada usuário só lê as próprias linhas (`auth.uid()`). Administrador tem política
  separada e explícita, por perfil.
- Escrita livre do usuário (ex.: o próprio perfil): política com `with check (auth.uid() = …)`.
- Dado calculado por regra de negócio (preço, status, saldo, resultado): **nenhuma** política de
  escrita para o usuário. Só a API grava, com a chave secreta, depois de validar.
- O que precisa de histórico recebe só `insert`; o "atual" é o registro mais recente.
- Valores em dinheiro como `bigint` em centavos.
- Bucket de arquivos privado, com política por usuário.

## Login (Supabase Auth)

- *Authentication → URL Configuration*: no `-dev`, *Site URL* com o endereço local (`pnpm dev`);
  no `-prod`, com o endereço no ar. Configurado pelo aluno (o conector não alcança essa tela).
- Sistema **com** e-mail: SMTP do AWS SES nos dois projetos (`.claude/ferramentas/aws-ses.md`).
- Sistema **sem** e-mail: *Confirm email* desligado nos dois projetos; sem "esqueci minha senha".
