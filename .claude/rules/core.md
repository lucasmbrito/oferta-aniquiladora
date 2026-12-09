---
paths:
  - "packages/core/**"
---

# Regras — Regras de negócio (`packages/core`)

- TypeScript puro. Proibido importar de `apps/`, acessar rede, banco, arquivo, `Date.now()`,
  `Math.random()` ou variável de ambiente. Data atual entra como parâmetro.
- Uma pasta por assunto do negócio (`src/scheduling/`, `src/pricing/`…), com funções pequenas.
- Funções recebem dados e devolvem um objeto novo. Sem mutação.
- Toda regra tem comentário com o ID do Briefing: `// R-07: quando…`.
- Dinheiro em centavos (inteiro). Arredondamento explícito e testado.
- Teste da regra antes da regra. Exemplos reais em `tests/exemplos/`, um arquivo por `EX-NN`.
- Sem dependências externas, salvo justificativa no plano.
- Cálculo pesado: menos de 10 ms de CPU por chamada. Medir em teste.
