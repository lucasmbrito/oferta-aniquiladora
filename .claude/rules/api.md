---
paths:
  - "apps/api/**"
---

# Regras — API (Hono no Cloudflare Workers)

> Regras da base. Peças trocadas ou ferramentas acrescentadas (seção 2.1 do `.claude/sdd.config.md`)
> têm regras próprias em `.claude/rules/`; os princípios de segurança daqui continuam valendo.

- Toda entrada (corpo, parâmetro, query) validada com `zod` antes de usar.
- Toda rota com dado de usuário exige usuário autenticado (token do Supabase Auth, conferido no
  servidor) e só acessa os dados que ele pode ver, conforme os perfis do Briefing.
- Banco via `@supabase/supabase-js`. **Padrão:** um cliente por requisição, com a chave
  publicável e o token do usuário no cabeçalho `Authorization`; assim o RLS decide o que ele vê.
- **Exceção:** gravar dado calculado por regra de negócio, ou ação de administrador, usa o cliente
  com a chave secreta do Supabase (ignora o RLS). Antes, a rota confere no código quem é o usuário
  e se ele pode fazer aquilo, e filtra sempre pelo dono do registro. Cada uso tem comentário
  dizendo por quê.
- A chave secreta só existe aqui, lida de `c.env`, nunca devolvida em resposta nem registrada em
  log.
- Regras de negócio vêm de `packages/core`. A rota valida, chama a regra, salva e responde.
- Filtros com os métodos do cliente (`.eq`, `.in`…), nunca montando SQL ou filtro com texto do
  usuário.
- O que precisa de histórico é salvo como registro novo, nunca por cima do anterior.
- E-mail só pelo módulo `src/email/` (AWS SES com `aws4fetch`, veja `.claude/ferramentas/aws-ses.md`). O
  e-mail leva o link do sistema, nunca anexo. Falha no envio não trava a ação principal.
- `GET /api/config` devolve a configuração pública do ambiente (URL do Supabase e chave
  publicável) para o front. Nada secreto nessa resposta.
- Uploads: tipos e tamanho limitados, bucket privado, signed URL de poucos minutos.
- Erros: resposta com mensagem simples para o usuário e código HTTP certo; detalhe técnico só no
  log, sem dado pessoal.
- Nada de biblioteca com addon nativo (C/C++): não roda no Worker.
