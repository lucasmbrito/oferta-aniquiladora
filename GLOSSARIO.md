# Glossário

Palavras que podem aparecer durante o projeto, explicadas sem complicação.

## A sua ideia

| Palavra | O que significa |
| --- | --- |
| **Sistema web** | Um site ou app que funciona no navegador, no computador e no celular. |
| **Briefing** | O documento que diz o que o seu sistema é, para quem, o que faz, que ferramentas usa e como fica. Tudo sai dele. |
| **Perfil de usuário** | Um tipo de pessoa que usa o sistema: cliente, administrador, professor, aluno… |
| **Jornada** | O caminho que a pessoa faz no sistema, do primeiro acesso até conseguir o que queria. |
| **Regra de negócio** | Como o seu negócio funciona: "quando acontece X, o sistema faz Y". Ex.: "só pode cancelar até 24 h antes". |
| **Exemplo real** | Uma situação concreta de uso com o resultado esperado. Serve para testar se o sistema faz o que você espera. |
| **Versão** | Uma "fotografia" de um documento ou dado num momento. Versões antigas não são apagadas. |

## As etapas do processo

| Etapa | O que significa |
| --- | --- |
| **Preparação** | Deixar o computador e as contas prontos. Acontece uma vez, no início. |
| **Briefing** | A entrevista que transforma a sua ideia no documento Briefing e no roteiro de funcionalidades. |
| **Spec** | O documento que diz **o que** uma funcionalidade faz, em linguagem de gente. Você aprova. |
| **Plan** | O plano técnico: **como** vamos construir. Você não precisa ler. |
| **Tasks** | A lista de tarefas pequenas, em ordem. Cada uma tem um código, como `T-03`. |
| **Code** | A construção: o Claude escreve o código de cada tarefa. |
| **Test** | Conferir se **funciona**: testes automáticos e você vendo na tela. |
| **Review** | A conferência final antes de ir para o ar: está **completo e seguro**? |
| **Deploy** | Colocar no ar, para as pessoas usarem. |
| **Entrega final** | A última checagem antes dos primeiros usuários reais. |
| **Portão** | A condição para passar de uma etapa para a próxima (ex.: "Spec aprovada"). |
| **Sessão** | Uma conversa com o Claude. Cada etapa acontece numa sessão nova, que começa "de cabeça limpa" e parte só dos arquivos do projeto. |
| **Saída** | O arquivo que uma etapa grava e que a próxima lê. É assim que as etapas passam o resultado adiante. |
| **Relatório** | A saída do Test e do Review, na pasta `documentos/reports/`. |

## O trabalho de construção

| Palavra | O que significa |
| --- | --- |
| **Funcionalidade** | Um pedaço do sistema que faz algo útil sozinho: login, agendamento, painel… |
| **Roteiro** | O mapa do projeto, com cada etapa de cada funcionalidade marcada como ⬜ ou ✅. |
| **Requisito** (`RF`) | Uma coisa que o sistema **precisa** fazer. |
| **Critério de aceite** (`AC`) | Um teste de "está pronto?" que dá para conferir: "quando eu faço X, acontece Y". |
| **Teste** | Um pequeno programa que confere sozinho se o sistema faz o que deveria. |
| **Mudança** | Qualquer coisa nova no meio do caminho (ideia, ferramenta, troca). Entra pelo Briefing e passa pelo processo inteiro. |
| **Agente** | Um "assistente especialista" que o Claude chama para uma etapa (Spec, Plan, Code…). |
| **Base** (stack padrão) | O conjunto de ferramentas que o kit já traz escolhido. Você pode acrescentar ou trocar peças: é só pedir. |
| **Integração** | Ligar o seu sistema a outro serviço: WhatsApp, pagamento, IA, planilha… |
| **Receita** | Um guia pronto, feito pelo professor, de como acrescentar uma ferramenta. Recebeu uma? Coloque em `documentos/materiais/` e diga ao Claude "recebi uma receita nova". |
| **API** | A "porta" pela qual um sistema conversa com outro. |
| **Webhook** | Um aviso automático que outro serviço manda para o seu sistema quando algo acontece (ex.: "pagamento aprovado"). |

## Ferramentas e serviços

| Palavra | O que significa |
| --- | --- |
| **Claude Code** | O assistente que constrói o sistema com você, dentro do VS Code. |
| **VS Code** | O programa onde você abre a pasta do projeto e conversa com o Claude. |
| **Terminal** | Uma janela onde se digitam comandos de texto. No VS Code: menu *Terminal → Novo Terminal*. |
| **Node** e **pnpm** | Programas que fazem o código do sistema funcionar no seu computador. |
| **Git** | Guarda o histórico do projeto, como fotos de cada momento. |
| **Commit** | Uma dessas fotos: o projeto salvo naquele momento, com uma frase dizendo o que mudou. |
| **GitHub** | O site onde o projeto fica guardado na internet, em modo **privado**. |
| **Repositório** | A pasta do projeto guardada no GitHub. |
| **Cloudflare** | O serviço que coloca o seu sistema no ar, num endereço da internet. |
| **Worker** | O "computador" da Cloudflare onde o seu sistema roda. |
| **Supabase** | O serviço que guarda os dados (banco de dados), cuida do login e guarda arquivos. |
| **Banco de dados** | Onde ficam salvas as informações do sistema: usuários, pedidos, cadastros… |
| **RLS** | Uma trava do banco que garante que cada usuário só vê os próprios dados. |
| **Migração** | Um arquivo com uma mudança no banco de dados (ex.: "criar a tabela de pedidos"). O Claude aplica primeiro no banco de testes e, no Deploy, no de produção. |
| **Conector** | Uma ligação autorizada por você entre o Claude e um serviço, como o Supabase. Com ela, o Claude faz sozinho o que antes exigiria cliques no painel. |
| **AWS SES** | O serviço da Amazon que envia os e-mails do sistema (só se você quiser e-mails). |
| **Domínio** | O nome do seu endereço na internet, como `meunegocio.com.br`. É comprado por ano. |
| **Auditoria de segurança** | Uma leitura completa do sistema procurando brechas, feita na Entrega final. |
| **Chave secreta** (secret) | Uma senha que o sistema usa para falar com outro serviço. Nunca é mostrada nem colada no chat. |
| **`.dev.vars`** | Arquivo no seu computador onde ficam as chaves secretas. Nunca vai para o GitHub. |
| **Publicar** (deploy) | Colocar a versão nova no ar, para as pessoas usarem. |
| **Produção** | A versão "valendo", que os usuários usam. |
| **Preview** | Uma versão de teste no ar, com endereço próprio, que não afeta os usuários. |
| **localhost** | Endereço que só funciona no seu computador, para você ver o sistema antes de publicar. |
| **LGPD** | A lei brasileira de proteção de dados pessoais. |
