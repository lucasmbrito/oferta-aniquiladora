---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/tests/**"
---

# Regras — Testes (Vitest)

- Arquivos `*.test.ts(x)`. Nome do teste em pt-BR, descrevendo o comportamento:
  `"cliente não consegue agendar horário já ocupado (R-03)"`.
- Cite o ID que o teste cobre: `AC-NN`, `R-NN` ou `EX-NN`.
- Teste comportamento observável, nunca detalhe de implementação.
- Rede, banco, relógio e aleatoriedade sempre simulados. Nunca dado real ou API real.
- Exemplos reais do Briefing ficam em `packages/core/tests/exemplos/`, fictícios ou
  anonimizados.
- Telas: buscar elementos pelo papel e rótulo (`getByRole`, `getByLabelText`), não por classe.
- Cobrir caminho feliz, erro, vazio e as situações especiais da Spec.
