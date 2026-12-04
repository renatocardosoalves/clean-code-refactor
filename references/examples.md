# Exemplos de aplicação

Versão: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e uso

Exemplos próprios e fictícios, fundamentados nos catálogos da Skill inspirados na primeira edição de *Clean Code*, de Robert C. Martin (2008). Não são transcrições do livro nem regras adicionais. Os resultados, caminhos, aprovações e identificadores de achados abaixo são ilustrativos, não evidências de execução real.

Consultar somente o exemplo pertinente, sob demanda. Adaptar à linguagem, às convenções e aos contratos do projeto. Não copiar alterações mecanicamente. As instruções de autorização do `../SKILL.md` prevalecem.

## 1. Audit — nomenclatura sem edição

Entrada ilustrativa: `/clean-code-refactor audit src/billing.py`.

```python
def subtotal(items):
    x = sum(item.price for item in items)
    return x
```

- Achado `FIND-001`; regra `CC-NAME-001` (`01-naming.md`).
- Evidência: `src/billing.py:2`, nome local `x` não expressa o papel do valor.
- Impacto: exige interpretação da expressão para compreender o retorno.
- Gravidade: baixa; risco: baixo; confiança: alta, considerando o contexto apresentado.
- Proposta: renomear `x` para `subtotal_amount`, verificando referências e convenções locais.
- Cobertura: apenas o trecho ilustrado; consumidores e testes não examinados.
- Aprovação: não solicitada. Nenhum arquivo alterado.

Consultar `workflow-analyze.md` e, se necessário, `../assets/audit-report.md` para estruturar a resposta.

## 2. Plan — extração de função

Entrada ilustrativa: `/clean-code-refactor plan src/orders.js`.

```javascript
function total(order) {
  const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
  return subtotal + order.shipping;
}
```

Supondo que a mesma expressão de subtotal esteja duplicada em outro consumidor do módulo, registrar `FIND-001`, regra `CC-FUNC-019` (`02-functions.md`), com localização e evidência de ambas as ocorrências na auditoria real. Sem essa evidência, não afirmar duplicação.

Plano `PLAN-001`, revisão 1:

| Lote | Achado | Escopo | Proposta | Risco |
|---|---|---|---|---|
| LOT-001 | FIND-001 | src/orders.js | Extrair cálculo interno de subtotal e substituir somente ocorrências equivalentes | Médio |

- Pré-condição: verificar consumidores, tipos, ordem de avaliação e linha de base.
- Aceitação: preservar assinatura, valor inicial da redução, ordem das operações, acesso às propriedades e comportamento diante de falhas; comparar casos normais, vazios e relevantes ao contrato.
- Reversão: desfazer exclusivamente as mudanças próprias do lote, se seguro e autorizado.
- Aprovação: pendente se o usuário desejar executar. Nenhuma edição.

Consultar `workflow-plan.md` e `../assets/refactoring-plan.md`.

## 3. Refactor — aprovação e execução incremental

Entrada ilustrativa: `/clean-code-refactor refactor src/orders.js`.

Primeira resposta: apresentar diagnóstico e plano específico, com escopo, riscos e verificações, e solicitar aprovação. A invocação do modo não autoriza edição.

Mensagem posterior fictícia do usuário: "Aprovo o LOT-001 do PLAN-001, revisão 1, somente em src/orders.js."

Após verificar que o estado do projeto e o plano permanecem compatíveis, a alteração candidata do exemplo anterior seria:

```javascript
function calculateSubtotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function total(order) {
  const subtotal = calculateSubtotal(order.items);
  return subtotal + order.shipping;
}
```

Aplicar somente se a extração não introduzir colisões, mudanças de exportação, efeitos observáveis relevantes ou diferenças nos consumidores. A segunda ocorrência, não exibida, exige inspeção própria antes de ser alterada. Não alterar testes sem escopo autorizado. Revisar o diff e comparar verificações seguras/autorizadas com a linha de base. Se houver regressão suspeita ou necessidade de editar outro arquivo, interromper e solicitar orientação ou nova aprovação, conforme o caso.

Consultar `workflow-refactor.md`, `workflow-validate.md` e `../assets/final-report.md`.

## 4. Validate — resultados comparativos

Entrada ilustrativa: `/clean-code-refactor validate src/orders.js`.

Cenário fictício: alteração existente, com linha de base e plano disponível. Nenhuma edição ou reversão é permitida neste modo.

| Verificação | Antes | Depois | Classificação |
|---|---|---|---|
| Testes direcionados | 8 passaram | 8 passaram | Aprovado |
| Testes de integração pertinentes | 3 passaram | 1 falhou, 2 passaram | Regressão nova, se demonstrada por evidência comparável |
| Build | Não executado | Não executado | Não executado |

Resultado global: bloqueado diante da falha nova relevante; investigar sem corrigir automaticamente. Em um relatório real, registrar comandos efetivamente executados, códigos de saída disponíveis, ambiente, evidências e motivo da omissão do build. Se a causa não estiver determinada, registrar suspeita de regressão, sem atribuir causalidade indevida.

Cenário alternativo: todos os testes atuais passam, mas não existe linha de base nem evidência equivalente suficiente. Resultado global inconclusivo quanto à preservação do comportamento. Não afirmar equivalência total.

Consultar `workflow-validate.md` e `../assets/final-report.md`.

## 5. Quando não aplicar uma melhoria

```text
Antes: for i in range(len(values)): process(values[i])
```

O nome `i` pode ser adequado em um índice local convencional. Não registrar defeito apenas por ser curto (`01-naming.md`). Tampouco trocar a iteração sem examinar mutações, avaliação e contrato.

Outro cenário: um campo público possui nome pouco expressivo, mas é consumido por serialização e clientes externos. Registrar o achado, se sustentado por evidência, e preservar o contrato; eventual alteração pública requer autorização separada.

## 6. Testes e concorrência — limites

- Se um teste apresenta preparação repetitiva, consultar `08-unit-tests.md`; propor simplificação apenas quando preservar cenários, asserções e isolamento. Nunca remover uma expectativa para fazer a suíte passar.
- Se uma operação protegida por bloqueio contém lógica extensa, consultar `12-concurrency.md`; não mover operações para fora da seção crítica apenas para reduzir tamanho. Examinar atomicidade, visibilidade, ordem e estado compartilhado.
- Se um comando de teste acessa banco externo ou produz efeitos não claramente isolados, não executá-lo sem autorização prévia. Registrar a verificação não executada e o impacto na confiança.

## 7. Critério de interpretação

Os exemplos ilustram decisões condicionadas por evidência. Não estabelecem quantidades máximas de linhas, argumentos ou classes, nem exigem ferramentas ou dependências específicas. Em qualquer modo, distinguir observações reais, hipóteses e resultados não executados. Relatórios são apresentados na conversa; a criação de arquivos no projeto exige autorização específica.