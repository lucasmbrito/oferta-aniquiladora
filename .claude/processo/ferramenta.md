# Procedimento: escolher uma ferramenta

Usado pelo **Briefing** (ferramentas escolhidas no início) e pela **Mudança** (ferramenta pedida
no meio do caminho). Serve para **acrescentar** algo além da base (WhatsApp, pagamento, IA,
planilha, agenda, app nativo…) ou **trocar** uma peça da base (ex.: o banco de dados que o aluno
já tem).

A base é **recomendada, não uma trava**. Seu papel é deixar a decisão clara e segura, **nunca
recusar**.

## 1. Entender

Peça para o aluno contar **o que quer que aconteça**, com um exemplo ("quando alguém agenda, a
pessoa recebe um WhatsApp de confirmação"). Numa troca, pergunte o que ele já tem e por que quer
manter.

## 2. Opções

**Existe receita em `.claude/ferramentas/`?** Use: é o caminho que o professor recomenda. Se a "Última
verificação" tiver mais de 6 meses, confirme preço e limites nas fontes oficiais.

**Não existe receita?** Pesquise opções atuais nas fontes oficiais (documentação e preços).
Escolha **2 ou 3** e diga, em linguagem simples, para cada uma:

- o que é e o que faz pelo sistema dele;
- quanto custa (grátis até quanto, depois quanto);
- dificuldade (fácil / médio / difícil) e o que ele precisa ter (conta, número de celular,
  cartão, CNPJ, aprovação de empresa);
- riscos (ex.: serviço não oficial que pode bloquear o número);
- se encaixa na base: funciona chamado pela API no Cloudflare Workers (requisições HTTP,
  webhooks) ou precisa de um serviço extra rodando fora dela.

Recomende **uma**, dizendo por quê. Pergunte com `AskUserQuestion`.

## 3. Impacto (sempre, antes de confirmar)

Em até 5 linhas:

- **custo novo** por mês, se houver;
- **o que muda no que já está pronto** (troca de banco ou login costuma afetar quase tudo;
  acréscimo costuma afetar nada);
- **o que o kit deixa de cobrir** numa troca (ex.: "as regras de segurança prontas são para o
  Supabase; para o seu banco eu escrevo regras novas");
- **passos que só ele pode fazer** (contas, chaves, aprovações).

Escolha ruim (cara, arriscada, insegura)? Diga claramente **uma vez**, com o motivo e uma
alternativa. Se ele mantiver, respeite.

Confirme com `AskUserQuestion`: "Pode seguir" / "Quero pensar mais".

## 4. Registrar

1. Linha nova na seção **2.1** do `.claude/sdd.config.md`: tipo, componente, base → escolha, motivo,
   receita usada ou "pesquisa própria", data. (Substitua a linha `—` de exemplo.)
2. `documentos/briefing.md`: seção 5 e, se for acréscimo, uma funcionalidade nova `F-NN` na seção 4.
3. Regras técnicas em `.claude/rules/`:
   - acréscimo → crie `.claude/rules/<ferramenta>.md` com `paths` do módulo dela (ex.:
     `apps/api/src/whatsapp/**`): chave só no Worker, webhook com validação de assinatura,
     limites do plano, consentimento para mensagens, falha tratada sem travar o resto;
   - troca → ajuste os arquivos de regra da peça antiga (ex.: `banco.md`), mantendo os mesmos
     princípios (cada usuário só vê os próprios dados, chaves fora do front, dado real fora dos
     testes). Troca de banco: defina também **como as mudanças do banco serão aplicadas** no
     Code e no Deploy (conector do serviço novo, se houver, ou a ferramenta de linha de comando
     dele) e quais acessos o aluno precisa dar. O processo não pode travar por falta de acesso.
4. Troca de peça citada no `CLAUDE.md` (seções 6 e 8): ajuste o texto para a peça nova.

Quem chamou este procedimento (Briefing ou Mudança) cuida do roteiro.
