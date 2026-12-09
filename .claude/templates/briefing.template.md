# Briefing — `<nome do sistema>`

| Campo | Valor |
| --- | --- |
| Versão | `1.0` |
| Status | `rascunho` \| `aprovado` |
| Responsável | `<nome>` |
| Data | `<AAAA-MM-DD>` |

> Fonte da verdade sobre **o que o sistema é e o que ele faz**. Tudo que for construído sai
> daqui. Mudou a ideia? Muda aqui primeiro, com versão nova.

## 1. O sistema em uma página

- **Nome:** `<nome>`
- **Para quem:** `<quem usa, em que situação>`
- **Problema:** `<a dor que essa pessoa tem hoje>`
- **Como resolve:** `<o que o sistema faz, em 2 ou 3 frases>`
- **Sinal de sucesso:** `<como saber que funcionou: ex.: o cliente faz o pedido em menos de 2 min>`

## 2. Perfis de usuário

| ID | Perfil | Quem é | O que faz no sistema |
| --- | --- | --- | --- |
| `P-01` | `<ex.: Cliente>` | `<…>` | `<…>` |
| `P-02` | `<ex.: Administrador>` | `<o próprio aluno, a equipe…>` | `<…>` |

## 3. Jornada principal

<!-- O caminho do usuário mais importante, do primeiro acesso até o resultado. Um passo por linha. -->

1. `<ex.: Entra no site e vê…>`
2. `<…>`

## 4. Funcionalidades

| ID | Funcionalidade (nome curto) | O que faz | Perfis | Quando |
| --- | --- | --- | --- | --- |
| `F-01` | `<slug, ex.: agendamento>` | `<uma frase>` | `P-01` | `agora` \| `depois` |

> `agora` entra no `ROTEIRO.md`. `depois` fica na seção 10.

## 5. Ferramentas e recursos

| Recurso | Precisa? | Para quê |
| --- | --- | --- |
| Login (conta com e-mail) | `sim` \| `não` | `<…>` |
| Receber arquivos (fotos, PDFs) | `sim` \| `não` | `<…>` |
| Enviar e-mails (AWS SES: precisa de domínio próprio) | `sim` \| `não` | `<confirmação de cadastro, senha, avisos… ou o motivo do não>` |
| Gerar documento para imprimir/PDF | `sim` \| `não` | `<…>` |
| Área de administração | `sim` \| `não` | `<…>` |
| Receber pagamentos | `sim` \| `não` | `<…>` |
| Integrações (WhatsApp, IA, planilhas, agenda…) | `sim` \| `não` | `<quais e para quê>` |
| Algo que você já usa e quer manter (banco, sistema, planilha) | `sim` \| `não` | `<o quê>` |

> Pagamentos, integrações e peças que o aluno já tem passam pelo procedimento de ferramenta e
> ficam registrados na seção 2.1 do `.claude/sdd.config.md`.

## 6. Informações que o sistema guarda

| ID | Informação | Exemplo | Quem vê | Dado pessoal? |
| --- | --- | --- | --- | --- |
| `D-01` | `<ex.: telefone do cliente>` | `<fictício>` | `<P-NN>` | `sim` \| `não` |

## 7. Regras de negócio

<!-- Como o negócio funciona: cálculos, limites, decisões. Sempre com exemplo concreto. -->

| ID | Quando… | Então… | Por quê | Exemplo |
| --- | --- | --- | --- | --- |
| `R-01` | `<condição>` | `<o que o sistema faz>` | `<motivo>` | `<valores → resultado>` |

## 8. Exemplos reais

> No mínimo 3, fictícios ou sem dados pessoais. Cada exemplo vira um teste: o sistema precisa
> chegar ao mesmo resultado que o aluno espera.

### `EX-01` — `<apelido, ex.: "cliente que remarca no mesmo dia">`

- **Situação:** `<…>`
- **O que a pessoa faz:** `<…>`
- **O que o sistema deve fazer:** `<…>`
- **Regras envolvidas:** `R-NN`

## 9. Aparência e tom

- **Estilo:** `<ex.: limpo e profissional | colorido e alegre | escuro e moderno>`
- **Cores:** `<cores da marca, se houver; senão "a definir pelo Claude">`
- **Logo:** `<arquivo em documentos/materiais/ ou "sem logo">`
- **Tom dos textos:** `<ex.: próximo e acolhedor, você, sem gírias>`
- **Referências:** `<sites ou apps que o aluno acha bonitos>`

## 10. Fora do escopo e ideias para depois

- `<o que NÃO será feito agora>`

## 11. Perguntas em aberto

| ID | Pergunta | Status |
| --- | --- | --- |
| `OQ-01` | `<…>` | `aberta` \| `respondida: <resposta>` |

## 12. Histórico de versões

| Versão | Data | O que mudou |
| --- | --- | --- |
| `1.0` | `<AAAA-MM-DD>` | Versão inicial |
