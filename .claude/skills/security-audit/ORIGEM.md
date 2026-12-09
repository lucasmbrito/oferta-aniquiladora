# Origem desta skill

Cópia sem alterações da skill `security-audit` da Cloudflare.

| Campo | Valor |
| --- | --- |
| Repositório | https://github.com/cloudflare/security-audit-skill |
| Pasta copiada | `skills/security-audit/` |
| Commit | `c1c8a8c1471069fb0e188eeaff69b8e8db6564a8` |
| Copiada em | 2026-12-09 |
| Licença | MIT (arquivo `LICENSE` nesta pasta) |

## Como o kit usa

- **Review** (`.claude/processo/08-review.md`): o agente `sdd-review` usa os arquivos desta pasta
  como régua de segurança no **modo de orientação** (*guidance mode*). Ele só lê o código: não
  roda nada e não cria a pasta de auditoria.
- **Entrega final** (`.claude/processo/10-entrega-final.md`): uma **auditoria completa** (*full
  audit mode*, perfil `quick`) do sistema inteiro, com os arquivos em `reports/seguranca/`.

Para atualizar, copie de novo a pasta `skills/security-audit/` do repositório e troque o commit
e a data acima.
