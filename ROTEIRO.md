# Roteiro do seu sistema

> Você não precisa editar este arquivo: o Claude marca o progresso sozinho.
> **Cada etapa é uma conversa:** abra uma conversa nova e digite `/continuar`.
> Para entender o processo, veja o [mapa do processo](.claude/PROCESSO.md).

⬜ = falta fazer · ✅ = pronto

---

## Início

### Preparação

- ⬜ Programas instalados (Node, pnpm, Git, GitHub CLI)
- ⬜ Nome do sistema definido
- ⬜ Contas criadas (GitHub, Cloudflare, Supabase)
- ⬜ Conector do Supabase ligado e projetos criados
- ⬜ Projeto guardado no GitHub (repositório privado)

### Briefing

- ⬜ Briefing aprovado (`documentos/briefing.md`)
- ⬜ Roteiro de funcionalidades montado

## Meio

Uma funcionalidade por vez, de cima para baixo, sempre pelas mesmas etapas.

| Funcionalidade | Spec | Plan | Tasks | Code | Test | Review | Deploy |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `fundacao` | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| `(preenchido no Briefing)` | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Fim

### Entrega final

- ⬜ Auditoria de segurança completa, sem falha confirmada em aberto
- ⬜ Termos de uso e política de privacidade aprovados por um advogado (se o sistema guarda dados pessoais)
- ⬜ Banco de produção com backup automático
- ⬜ Teste completo com uma pessoa de confiança, do primeiro acesso ao resultado

---

## Mudanças pedidas

> Ideias, ferramentas, ajustes e problemas pedidos durante uma etapa. Cada um é tratado numa
> sessão própria.

| Data | Pedido | Situação |
| --- | --- | --- |
| — | — | — |

## Histórico de sessões

| Data | Etapa | Funcionalidade | Saída | Resultado |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

---

## O que é cada funcionalidade

> É a "encomenda" que a etapa Spec usa. Você não precisa explicar de novo.

### `fundacao`

Montar a estrutura do projeto e colocar no ar uma página inicial simples, já com as cores e o
estilo do Briefing, que conversa com a API e com o banco de dados. Serve para provar que todas as
peças funcionam juntas antes de construir qualquer coisa de verdade. Inclui: estrutura de pastas,
ferramentas de teste e de checagem do código, configuração pública de cada ambiente (endereço e
chave publicável dos bancos de desenvolvimento e de produção), a primeira migração do banco,
arquivo `.dev.vars` para as chaves secretas, e publicação automática a partir do GitHub.
**Pronto quando:** o endereço do sistema na internet abre a página inicial mostrando que a API e
o banco responderam.

<!-- O Briefing (e cada Mudança) acrescenta abaixo um bloco "### `<funcionalidade>`" por funcionalidade. -->
