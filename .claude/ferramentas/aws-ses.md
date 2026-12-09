# Receita — `AWS SES (e-mails)`

| Campo | Valor |
| --- | --- |
| Para quê | Enviar os e-mails do sistema: confirmação de cadastro, recuperação de senha e avisos |
| Tipo | `parte da base` (só entra se o aluno quiser enviar e-mails) |
| Última verificação | `2026-12-09` |
| Autor | Professor do curso |

> Receita aprovada pelo professor. O passo a passo das contas é mostrado na aula: aqui fica o
> resumo que o Claude usa para guiar o aluno e para construir. Preços e limites mudam: confirme
> na página oficial de preços antes de passar valores ao aluno.

## 1. Serviço recomendado

- **Serviço:** Amazon SES (Simple Email Service) — https://aws.amazon.com/ses/
- **Por que este:** é barato, entrega bem e serve para as duas pontas: os e-mails do login (pelo
  Supabase) e os avisos que o próprio sistema manda (pela API).
- **Região:** South America (São Paulo), `sa-east-1`, a mesma região do banco.

## 2. Custo

| Item | Preço | Observação |
| --- | --- | --- |
| Envio | cerca de US$ 0,10 por mil e-mails | Contas novas da AWS costumam ter crédito ou cota grátis: confira a página de preços |
| Domínio próprio | cerca de R$ 40/ano (ex.: Registro.br) | **Obrigatório**: o SES envia em nome do domínio do aluno |

## 3. O que o aluno precisa ter

- Uma conta na AWS (pede cartão de crédito no cadastro).
- Um **domínio próprio** (ex.: `meunegocio.com.br`) e acesso ao painel onde ele foi comprado,
  para criar os registros DNS.
- Paciência com a liberação: conta nova começa no **modo de teste** (*sandbox*) e só envia para
  e-mails verificados. A liberação para enviar a qualquer pessoa é um pedido à AWS que pode
  levar até 1 dia.

## 4. Criar a conta e pegar as chaves (clique a clique)

O professor mostra na aula. Resumo, na ordem:

1. **Conta AWS:** criar em https://aws.amazon.com e entrar no console, região **São Paulo**.
2. **Verificar o domínio:** SES → *Identities* → *Create identity* → *Domain*. A AWS mostra
   registros DNS (DKIM); o aluno cria cada um no painel do domínio. Espera ficar *Verified*.
3. **Pedir a liberação:** SES → *Account dashboard* → *Request production access*. Enquanto não
   sai, só e-mails verificados recebem.
4. **Credenciais SMTP (para o login do Supabase):** SES → *SMTP settings* → *Create SMTP
   credentials*. Anote usuário e senha **num lugar seguro, fora do chat**.
5. **Ligar no Supabase** (projeto `-dev` e projeto `-prod`): *Authentication* → *Emails* →
   *SMTP Settings* → ativar *custom SMTP* e colar host `email-smtp.sa-east-1.amazonaws.com`,
   porta `587`, usuário e senha SMTP, e o remetente (ex.: `nao-responda@meunegocio.com.br`).
6. **Chave para a API** (só se o sistema mandar avisos além do login): IAM → *Users* → criar um
   usuário só para o sistema, com permissão **apenas** de `ses:SendEmail` e `ses:SendRawEmail` →
   *Security credentials* → *Create access key*.

**Chaves secretas** (vão para o `.dev.vars` e para o painel da Cloudflare, nunca para o chat):

| Nome da variável | Onde encontrar |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | IAM → usuário do sistema → *Security credentials* → *Access keys* |
| `AWS_SECRET_ACCESS_KEY` | Mostrada uma única vez, quando a chave é criada |

Valores que não são secretos (podem ficar na configuração do projeto): `AWS_REGION`
(`sa-east-1`) e `EMAIL_FROM` (o remetente).

## 5. Como encaixa no sistema

- **Login (cadastro, confirmação, recuperação de senha):** quem envia é o Supabase Auth, pelo
  SMTP do SES (passo 5). Não precisa de código.
- **Avisos do sistema:** a API chama a API HTTP do SES v2 (`SendEmail`), assinando o pedido com
  a biblioteca `aws4fetch`, que é leve e funciona no Worker.
- **Funciona no Cloudflare Workers?** Sim, com `aws4fetch`. **Não** usar o SDK completo da AWS.
- **Pasta do código:** `apps/api/src/email/` (único módulo que fala com o SES).

## 6. Regras técnicas

- Só o módulo `apps/api/src/email/` fala com o SES. Ninguém mais importa `aws4fetch`.
- A chave da AWS é do usuário IAM do sistema, com permissão só de envio. Nunca a chave da conta
  principal.
- O e-mail leva o link do sistema (com login), nunca anexo nem link direto para arquivo.
- Falha no envio não trava a ação principal: registra o erro (sem dado pessoal no log) e segue.
- Nos testes, o envio é sempre simulado. Nunca mandar e-mail de verdade em teste.

## 7. Cuidados

- Enquanto a conta estiver no modo de teste, só e-mails verificados recebem: o Test e o Deploy
  precisam saber disso para não parecer defeito.
- Taxa de reclamação e de e-mail devolvido alta pode bloquear a conta. Mande só o necessário.
- Sistema **sem** e-mail e **com** login: no Supabase, desligue *Confirm email*
  (*Authentication* → *Sign In / Providers* → *Email*). O cadastro entra direto, e "esqueci minha
  senha" não existe: quem perder a senha pede ao administrador.

## 8. Funcionalidade sugerida para o roteiro

### `emails`

Ligar o envio de e-mails: o login passa a confirmar o cadastro e a recuperar senha por e-mail, e
o sistema manda os avisos combinados no Briefing.
**Pronto quando:** o aluno cria uma conta nova com o próprio e-mail, recebe a confirmação, entra,
pede "esqueci minha senha" e recebe o e-mail de troca.
