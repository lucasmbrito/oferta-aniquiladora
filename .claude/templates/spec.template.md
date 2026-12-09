# Spec — `<nome da funcionalidade>`

| Campo | Valor |
| --- | --- |
| Funcionalidade | `<slug>` |
| Status | `rascunho` \| `aprovada` |
| Briefing | versão `<x.y>` |
| Data | `<AAAA-MM-DD>` |

## 1. Em palavras simples

<!-- Para o aluno ler e aprovar. 3 a 5 frases, sem nenhum termo técnico. O que muda para o
     usuário (ou para o aluno) quando isto estiver pronto. -->

## 2. O que o sistema precisa fazer

| ID | Requisito | Importância | Vem de |
| --- | --- | --- | --- |
| `RF-01` | `<o que o sistema faz, em uma frase>` | `essencial` \| `importante` \| `desejável` | `<F-NN, R-NN, D-NN ou ROTEIRO>` |

## 3. Histórias de uso

### `US-01` — `<título>`

> Como **`<perfil P-NN do Briefing>`**, quero **`<ação>`** para **`<benefício>`**.

Atende: `RF-01`

## 4. Como saber que está pronto (critérios de aceite)

| ID | História | Critério |
| --- | --- | --- |
| `AC-01` | `US-01` | `Dado <situação>, quando <ação>, então <resultado que dá para ver>` |

> Todo critério precisa virar teste sem reinterpretação. Os exemplos reais (`EX-NN`) do Briefing
> que esta funcionalidade cobre também viram critérios.

## 5. Qualidade

- **Velocidade:** `<ex.: página abre em < 2 s no 4G; cálculo < 10 ms de CPU>`
- **Celular:** `<ex.: funciona a partir de 360 px de largura>`
- **Acessibilidade:** `<ex.: contraste, navegação por teclado, rótulos nos campos>`
- **Segurança e privacidade:** `<RLS, o que é dado pessoal, quem vê o quê>`

## 6. Situações especiais

| ID | Situação | O que acontece |
| --- | --- | --- |
| `EC-01` | `<dado preenchido errado ou incompleto>` | `<…>` |
| `EC-02` | `<usuário tentando ver o que não pode>` | `<…>` |
| `EC-03` | `<internet cai no meio>` | `<…>` |
| `EC-04` | `<nada para mostrar ainda>` | `<…>` |

## 7. Premissas

- `<o que assumimos como verdade, e por quê>`

## 8. Riscos

| Risco | Impacto | Como reduzir |
| --- | --- | --- |
| `<qual>` | `alto` \| `médio` \| `baixo` | `<como>` |

## 9. Fora desta funcionalidade

- `<o que NÃO será feito agora, e em qual funcionalidade do ROTEIRO entra>`

## 10. Perguntas em aberto

| ID | Pergunta | Para quem | Status |
| --- | --- | --- | --- |
| `OQ-01` | `<qual>` | `aluno` \| `técnica` | `aberta` \| `respondida: <resposta>` |
