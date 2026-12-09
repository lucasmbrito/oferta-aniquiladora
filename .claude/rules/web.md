---
paths:
  - "apps/web/**"
---

# Regras — Front (React + Vite + Tailwind)

- O front **coleta e mostra**. Nenhuma regra de negócio ou cálculo importante aqui: isso fica em
  `packages/core` e roda na API.
- Nunca usar a chave secreta do Supabase. O front usa só a chave publicável, e só para o login.
  Dados sempre pela nossa API, nunca direto nas tabelas.
- URL do Supabase e chave publicável vêm de `GET /api/config`, não de variável de build.
- Componentes funcionais, um por arquivo, props tipadas. Proibido `any`.
- Toda tela trata **carregando, erro e vazio**, com mensagens simples e amigáveis.
- Pensado primeiro para celular (a partir de 360 px), depois telas maiores.
- Visual com Tailwind, seguindo a seção "Aparência e tom" de `documentos/briefing.md`: cores como tokens
  no tema, espaçamento generoso, tipografia legível. Nada de CSS solto por componente.
- Acessibilidade: todo campo com rótulo, foco visível, navegável por teclado, contraste bom.
- Documento para imprimir: PDF só pela impressão do navegador (`window.print()` + `@media print`).
  Proibido html2canvas e jsPDF.
- Textos para o usuário seguem o tom do Briefing, sem jargão.
