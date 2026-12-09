# Do zero ao sistema no ar — passo a passo

Com este kit você transforma a **sua ideia** num **sistema web** de verdade: um site ou app que
funciona no navegador, no computador e no celular, com login, banco de dados e endereço próprio
na internet.

Serve para agendamentos, portais de clientes, painéis, ferramentas internas, áreas de membros,
calculadoras, cadastros, pequenos SaaS… E pode crescer com WhatsApp, pagamentos, IA e o que mais
o seu sistema precisar.

**Você não precisa saber programar e não precisa decorar comandos.** Existe um só:

```text
/continuar
```

O Claude conduz o processo inteiro, **uma etapa por conversa**:

1. Abra uma conversa nova no Claude Code (botão **+** no topo, ou digite `/clear`).
2. Digite `/continuar`.
3. O Claude faz a etapa com você, grava o resultado num arquivo e avisa quando terminar.
4. Para a próxima etapa, volte ao passo 1.

Por que uma conversa nova a cada etapa? Porque assim o Claude começa sempre "de cabeça limpa" e
trabalha só com o que está escrito nos arquivos do projeto, sem confusão nem invenção.

---

## Antes de começar (uma vez só)

1. Instale o **VS Code**: https://code.visualstudio.com
2. No VS Code, abra **Extensões** (ícone de quadradinhos na lateral), procure **Claude Code** e
   clique em **Instalar**.
3. Entre com a sua conta do Claude (plano Pro ou Max).
4. Baixe este kit e **descompacte** numa pasta fácil de achar, por exemplo
   `Documentos/meu-sistema`.
5. No VS Code: **Arquivo → Abrir Pasta…** e escolha essa pasta.
6. Abra o Claude Code (ícone do Claude no canto superior direito ou na lateral).
7. Digite **`/continuar`**.

### O que você vê na pasta

```text
📁 documentos      ← tudo sobre o SEU sistema (começa só com "materiais")
📄 GLOSSARIO.md    ← palavras difíceis explicadas
📄 README.md       ← este guia
📄 ROTEIRO.md      ← o seu progresso, etapa por etapa
```

Só isso. O resto (as regras do Claude e, mais tarde, o código do sistema) fica escondido para não
atrapalhar. O Claude enxerga tudo. As pastas dentro de `documentos` vão aparecendo conforme as
etapas acontecem.

---

## O processo: começo, meio e fim

```text
INÍCIO   Preparação → Briefing
MEIO     para cada funcionalidade: Spec → Plan → Tasks → Code → Test → Review → Deploy
FIM      Entrega final
```

### Início

- **Preparação** (30 a 60 min): o Claude instala o que falta no seu computador e te guia para
  criar três contas gratuitas: GitHub (onde o projeto fica guardado), Cloudflare (onde o sistema
  fica no ar) e Supabase (onde ficam os dados). Você liga o **conector do Supabase** com um
  clique de autorização, e daí em diante o Claude cria e atualiza o banco de dados sozinho.
- **Briefing** (1 a 2 h): uma entrevista sobre a sua ideia, uma pergunta por vez: para quem é,
  que problema resolve, quem usa, como o seu negócio funciona, **que ferramentas extras você quer**
  (WhatsApp, pagamento…) **ou já usa**, e como o sistema deve ficar. No fim, você aprova e o Claude
  monta o roteiro com as funcionalidades, na ordem certa de construir.

**Dica:** tem rascunho, desenho de tela, planilha, logo ou print de um site que você gosta?
Arraste para a pasta `documentos/materiais` antes do Briefing.

### Meio — uma funcionalidade por vez

Toda funcionalidade passa pelas mesmas 7 etapas, cada uma na sua conversa:

| Etapa | O que acontece | O que você faz | Arquivo que sai |
| --- | --- | --- | --- |
| **Spec** | O Claude escreve **o que** a funcionalidade faz | Lê o resumo e aprova | `documentos/specs/` |
| **Plan** | O Claude decide **como** construir | Quase nada | `documentos/plans/` |
| **Tasks** | O trabalho é quebrado em tarefas pequenas | Só acompanha | `documentos/tasks/` |
| **Code** | O Claude constrói, tarefa por tarefa | Ajuda quando ele pedir (ex.: colar uma chave) | o código |
| **Test** | Testes automáticos, e você vê funcionando | Abre, clica e diz se está certo | `documentos/reports/` |
| **Review** | Conferência final: completo e seguro? | Decide se corrige algo agora | `documentos/reports/` |
| **Deploy** | Vai para o ar | Abre o endereço e confere | o sistema no ar |

Se o Test, o Review ou o Deploy encontram um problema, ele vira uma tarefa de correção: a
funcionalidade volta para Code e passa de novo por Test e Review.

### Fim

**Entrega final:** uma auditoria de segurança do sistema inteiro, termos de uso revisados por um
advogado (se o sistema guarda dados pessoais), banco de dados com backup e um teste completo com
uma pessoa de confiança. Depois disso, o sistema está pronto para usuários reais.

O seu progresso fica em [ROTEIRO.md](ROTEIRO.md), e o mapa detalhado no
[mapa do processo](.claude/PROCESSO.md).

---

## Fale normalmente

A qualquer momento, escreva para o Claude do seu jeito:

| Você escreve… | O que acontece |
| --- | --- |
| "onde eu estou?" | Ele mostra em que etapa você está e o que falta |
| "tive uma ideia: …" | A ideia vai para a fila de mudanças |
| "quero mandar WhatsApp quando…" | Vai para a fila; na sessão dela, ele mostra opções, custo e dificuldade |
| "já tenho um banco de dados e quero usar ele" | Vai para a fila; na sessão dela, ele explica o que muda e faz a troca |
| "deu erro / ficou estranho" | Ele investiga; se for de algo já entregue, vai para a fila |
| "recebi uma receita nova" | Coloque o arquivo em `documentos/materiais` antes; ele guarda a receita no lugar certo |
| "quero ver os arquivos escondidos" | Ele mostra tudo no VS Code (e esconde de novo quando você pedir) |

Cada mudança ganha **uma conversa própria**: entra no Briefing, vira funcionalidade no roteiro e
passa por Spec, Plan, Tasks, Code, Test, Review e Deploy. Nada entra no sistema fora do processo.

## Regras de ouro

1. Uma etapa por conversa: abra uma conversa nova e digite `/continuar`.
2. **Nunca cole senha ou chave secreta no chat.** O Claude sempre vai te dizer onde colocar.
3. Pode parar a qualquer momento: o `/continuar` retoma de onde parou.
4. **Quando o Claude pedir permissão para rodar algo, pode aceitar.** Ele sempre explica antes o
   que vai fazer. As permissões que ele usa toda hora já vêm liberadas no kit; as outras aparecem
   como uma pergunta na tela.

## Quanto custa

Para construir e testar: **R$ 0**, além da sua assinatura do Claude. Todos os serviços da base
têm plano gratuito.

Custos que podem aparecer, sempre com a sua decisão antes:

- **E-mails** (se você quiser que o sistema envie): um domínio próprio, cerca de R$ 40/ano, e o
  AWS SES, centavos por mil e-mails;
- **Supabase Pro** (US$ 25/mês) quando entrar o primeiro usuário real, para ter backup;
- qualquer serviço extra que você escolher (ex.: pagamentos, WhatsApp).

---

## Para quem quer entender por dentro

Estes arquivos ficam escondidos no VS Code. Para vê-los, peça ao Claude "quero ver os arquivos
escondidos".

| O quê | Onde |
| --- | --- |
| O processo, com os portões de cada etapa | [.claude/PROCESSO.md](.claude/PROCESSO.md) |
| Regras que o Claude segue | [CLAUDE.md](CLAUDE.md) |
| Tecnologia e convenções | [.claude/sdd.config.md](.claude/sdd.config.md) |
| O único comando | `.claude/commands/continuar.md` |
| Procedimento de cada etapa | `.claude/processo/` |
| Agentes especialistas (um por etapa) | `.claude/agents/` |
| Regras técnicas por pasta | `.claude/rules/` |
| Modelos de cada documento | `.claude/templates/` |
| Receitas de ferramentas extras | [.claude/ferramentas/](.claude/ferramentas/README.md) |
| Skill de segurança da Cloudflare | `.claude/skills/security-audit/` |
| Conector do Supabase | `.mcp.json` |
| O que fica escondido no VS Code | `.vscode/settings.json` |
