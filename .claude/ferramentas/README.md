# `.claude/ferramentas/` — Receitas de ferramentas extras

Aqui ficam as **receitas** de ferramentas que vão além da base: WhatsApp, pagamentos, IA,
planilhas, agenda… Cada receita diz qual serviço usar, quanto custa, como criar a conta e como
encaixar no sistema.

## Para o aluno

Você não precisa abrir estes arquivos. No Briefing, ou a qualquer momento, é só contar ao Claude o
que você quer, do seu jeito:

> "quero mandar WhatsApp de confirmação quando alguém agendar"

Se existir uma receita aqui, o Claude segue ela. Se não existir, ele pesquisa as opções, mostra
custo e dificuldade e recomenda uma. Depois a ferramenta entra no roteiro e passa pelo processo
normal (Spec → Plan → Tasks → Code → Test → Review → Deploy).

Recebeu uma receita nova no curso? Arraste o arquivo para `documentos/materiais/` e diga ao
Claude "recebi uma receita nova". Ele confere o arquivo e guarda aqui. Esta pasta fica escondida
no VS Code de propósito.

## Para o professor

Para lançar uma ferramenta nova no meio do curso:

1. Copie [`.claude/templates/ferramenta.template.md`](../templates/ferramenta.template.md) para
   `.claude/ferramentas/<nome>.md` (ex.: `.claude/ferramentas/whatsapp.md`).
2. Preencha: serviço recomendado, custo, passo a passo da conta, chaves, regras técnicas e a
   funcionalidade sugerida para o roteiro.
3. Distribua o arquivo. O aluno coloca em `documentos/materiais/` e diz "recebi uma receita
   nova"; o Claude move para esta pasta e atualiza a tabela abaixo.

Dica: dá para pedir ao Claude "crie uma receita de ferramenta para <X>" e revisar o resultado.

## Receitas disponíveis

| Ferramenta | Arquivo | Para quê |
| --- | --- | --- |
| AWS SES | [aws-ses.md](aws-ses.md) | Enviar os e-mails do sistema (login e avisos), quando o aluno quer e-mail |
