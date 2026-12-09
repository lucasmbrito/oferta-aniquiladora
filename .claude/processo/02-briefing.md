# Etapa: Briefing (Início)

| | |
| --- | --- |
| **Lê** | `.claude/templates/briefing.template.md`, `documentos/materiais/`, `.claude/ferramentas/` (receitas), `documentos/briefing.md` (se já existir um rascunho) |
| **Grava** | `documentos/briefing.md` aprovado; seção 2.1 e identidade do `.claude/sdd.config.md`; tabela do Meio e encomendas no `ROTEIRO.md` |
| **Portão** | Briefing com Status `aprovado` e tabela do Meio preenchida no `ROTEIRO.md` |

O Briefing é a fonte da verdade do sistema inteiro: capriche aqui. É também a **única ponte**
entre esta sessão e as próximas: tudo que o aluno disser e importar precisa estar escrito nele.

## Antes da entrevista

1. Leia `.claude/templates/briefing.template.md`.
2. Se `documentos/briefing.md` já existir (sessão interrompida), continue de onde parou: Status e
   seções vazias. Salvar o rascunho ao fim de cada parte é o que permite essa retomada.
3. Leia **tudo** em `documentos/materiais/` (rascunhos, prints, planilhas, PDFs, logo). Use para
   preencher o rascunho e **só pergunte o que faltar**. Pasta vazia: pergunte uma vez se ele tem
   algum material para colocar lá (arrastar o arquivo para `documentos/materiais` no VS Code).
4. Explique em 3 linhas: entrevista em 6 partes, uma pergunta por vez, responder como explicaria
   para um amigo, dá para parar a qualquer momento.

## A entrevista

**Uma pergunta por vez.** Peça exemplos concretos ("me conta como uma pessoa usaria isso numa
terça-feira…"). Resposta vaga: peça um número ou um exemplo. Salve o rascunho ao fim de cada
parte.

1. **A ideia** — para quem é, que problema resolve, como imagina que resolve, como vai saber que
   deu certo. → seção 1.
2. **Quem usa** — os tipos de pessoa e o que cada um faz. Quase sempre há um usuário principal e
   alguém que administra. → seção 2.
3. **O caminho principal** — passo a passo do usuário principal, do primeiro acesso ao resultado.
   Proponha a lista de funcionalidades e deixe ele marcar `agora` ou `depois`. Puxe para o menor
   sistema que já entrega valor. → seções 3 e 4.
4. **Ferramentas e o que você já usa** — com `AskUserQuestion` de seleção múltipla: login,
   receber arquivos, documento para imprimir, área de administração, **pagamento, WhatsApp, IA,
   planilhas, agenda, outra integração**. Depois, a pergunta do **e-mail** (abaixo). Pergunte
   também: **"Você já usa algum sistema, banco de dados ou serviço que quer manter?"** E que
   informações o sistema guarda, marcando o que é dado pessoal. → seções 5 e 6.

### A pergunta do e-mail

Explique em até 4 linhas, antes de perguntar:

- com e-mail, o sistema confirma o cadastro, recupera senha esquecida e manda avisos;
- o envio é pela Amazon (AWS SES): precisa de conta na AWS, de um **domínio próprio** (ex.:
  `meunegocio.com.br`, cerca de R$ 40/ano) e custa centavos por mil e-mails. O professor mostra
  como fazer;
- sem e-mail, o cadastro entra direto, sem confirmação, e quem esquecer a senha pede ao
  administrador.

`AskUserQuestion`: **"Sim, o sistema vai enviar e-mails"** / **"Não, sem e-mails por enquanto"**.
Anote a resposta e o motivo na seção 5 do Briefing e em **Envia e-mails** no `.claude/sdd.config.md`.
"Não" pode virar "sim" depois, pelo processo de mudança.
5. **Como o negócio funciona** — regras, cálculos, limites ("quando acontece X, o que o sistema
   faz?"), cada uma com exemplo concreto. Depois, **pelo menos 3 exemplos reais** de uso
   (fictícios ou sem dados pessoais) com o resultado esperado. Para cada exemplo, confira se as
   regras chegam ao resultado; se não chegam, falta uma regra: pergunte qual. → seções 7 e 8.
6. **A cara do sistema** — estilo, cores, logo, tom dos textos, sites que ele acha bonitos.
   Ofereça 3 estilos com `AskUserQuestion`. → seção 9.

**App nativo de loja (iOS/Android):** explique que a base faz sistemas web (funcionam no celular
pelo navegador e podem ser "instalados" na tela inicial) e sugira começar assim. Se ele quiser o
app nativo mesmo, trate como ferramenta (abaixo).

## Aprovar

1. Mostre um **resumo de uma tela**: para quem, o problema, a jornada em poucas linhas, as
   funcionalidades de `agora`, as ferramentas extras, o estilo.
2. `AskUserQuestion`: "Aprovar" / "Quero mudar algo".
3. Aprovado: Status `aprovado`, versão `1.0`, data de hoje. ✅ "Briefing aprovado".

## Ferramentas além da base

Para cada item da parte 4 que **não** está na base (seção 2 do `.claude/sdd.config.md`), como pagamento,
WhatsApp, IA ou um banco que ele já tem, siga `.claude/processo/ferramenta.md`, uma de cada vez.
O e-mail pelo AWS SES já é da base: não passa por esse procedimento.

## Montar o roteiro

1. Na tabela do Meio do `ROTEIRO.md`, troque a linha `(preenchido no Briefing)` pelas
   funcionalidades de `agora`, todas com ⬜, nesta ordem:
   - `fundacao` sempre primeiro;
   - `login`, se o sistema tiver login;
   - `emails`, logo depois do `login`, se a resposta do e-mail foi "sim" (use a funcionalidade
     sugerida em `.claude/ferramentas/aws-ses.md`);
   - as demais na ordem da jornada principal;
   - `admin`, `pagamentos` e integrações (ex.: `whatsapp`) perto do fim.
   Funcionalidade grande demais (mais de ~10 tarefas previstas) vira duas.
2. Em "O que é cada funcionalidade", acrescente um bloco para cada uma, no formato da
   `fundacao`: o que é, o que inclui, quais regras (`R-NN`) e exemplos (`EX-NN`) cobre, e uma
   linha **Pronto quando:** que o aluno consiga conferir sozinho. Ferramenta com receita em
   `.claude/ferramentas/`: use a "Funcionalidade sugerida" da receita.
3. Sistema **sem** dado pessoal: risque o item de termos de uso no Fim (`~~…~~ não se aplica`).
4. Preencha **Para quem** e **Problema que resolve** no `.claude/sdd.config.md`.
5. ✅ "Roteiro de funcionalidades montado".

## Ao terminar

Mostre a lista de funcionalidades na ordem, uma linha cada. Diga que agora começa o Meio:
cada funcionalidade passa por Spec, Plan, Tasks, Code, Test, Review e Deploy, uma sessão por
etapa, começando pela `fundacao`.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `documentos/briefing.md`.
