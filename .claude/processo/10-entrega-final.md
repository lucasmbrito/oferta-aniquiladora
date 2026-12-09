# Etapa: Entrega final (Fim)

| | |
| --- | --- |
| **Lê** | `ROTEIRO.md`; `documentos/briefing.md` (seção 6: há dado pessoal?); `.claude/sdd.config.md`; `.claude/skills/security-audit/`; `documentos/reports/seguranca.md` (se já existir) |
| **Exige** | Todas as funcionalidades do roteiro com ✅ em Deploy e fila de mudanças vazia (ou só com itens "depois") |
| **Grava** | Itens do Fim marcados no `ROTEIRO.md`; `documentos/reports/seguranca.md`; o que for preciso construir vai para a fila de mudanças |
| **Portão** | Todos os itens do Fim no `ROTEIRO.md` com ✅ (ou riscados como "não se aplica") |

**Esta etapa confere, não constrói.** O que precisar de código (texto de termos, ajuste pedido
pela pessoa de teste) vai para a fila "Mudanças pedidas" e passa pelo processo normal. Pode levar
mais de uma sessão: itens que dependem de terceiros (advogado, pessoa de teste) ficam ⬜ até o
retorno.

Um item por vez. Para cada um, explique em linguagem simples por que importa e o que o aluno faz.

**A auditoria de segurança ocupa uma sessão inteira**: se ela ainda não foi feita, faça só ela
nesta sessão e deixe os outros itens para a próxima.

1. **Auditoria de segurança completa** — explique: "um especialista em segurança vai ler o
   sistema inteiro procurando brechas, como alguém vendo dados de outra pessoa". Leva um tempo e
   usa bastante do plano do Claude.
   - Use a skill `security-audit` no **modo de auditoria completa** (*full audit mode*), perfil
     `quick`, sobre o repositório inteiro. Pasta de saída: `documentos/reports/seguranca/run-<N>` (o
     `.gitignore` já ignora `documentos/reports/seguranca/`; confira antes). Só leitura do código: nada de
     testar o sistema no ar nem os bancos.
   - Grave `documentos/reports/seguranca.md`: data, perfil, quantas falhas confirmadas (com gravidade) e
     quantas precisam de validação, e uma linha simples por achado.
   - Cada falha **confirmada** vira um item na fila "Mudanças pedidas" ("correção de segurança:
     <frase simples>"), que entra como funcionalidade de correção pelo processo normal. Item
     "precisa de validação" que depende de painel ou configuração: confira com o aluno, clique a
     clique, e anote o resultado.
   - Nenhuma falha confirmada: ✅. Com falhas: deixe ⬜. Depois das correções no ar, a próxima
     Entrega final roda a auditoria de novo (a skill aproveita a rodada anterior).

2. **Termos de uso e política de privacidade** (só se o sistema guarda dados pessoais):
   - os textos existem no sistema e aparecem antes do primeiro uso? Se não, anote na fila
     ("criar termos de uso e privacidade");
   - explique que precisam ser revisados por um advogado e que só o aluno pode confirmar isso.
     `AskUserQuestion`: "Já foi aprovado" / "Ainda não". Com "Já foi aprovado": ✅ e anote na
     fila "remover aviso de pendente de validação jurídica dos textos".
3. **Banco de produção com backup:** explique a diferença do plano grátis (pausa sem uso, sem
   backup) e guie a mudança para o plano pago no painel, clique a clique. Se ele quiser adiar,
   deixe ⬜ e avise do risco.
4. **Teste com uma pessoa de confiança:** monte um roteiro simples (o que a pessoa deve fazer,
   do primeiro acesso ao resultado) e grave em `documentos/reports/entrega-final.md`. Na sessão seguinte,
   pergunte o retorno: o que ela estranhou vai para a fila. Sem nada a ajustar: ✅.

## Ao terminar

- Todos os itens ✅: parabenize de verdade. O sistema está no ar e pronto para usuários reais.
  Lembre que ele pode continuar evoluindo: é só contar uma ideia nova, que ela entra pelo mesmo
  processo.
- Itens pendentes: diga quais e do que dependem.

**Encerre a sessão** (seção 4 do `/continuar`). Saída: `ROTEIRO.md` atualizado.
