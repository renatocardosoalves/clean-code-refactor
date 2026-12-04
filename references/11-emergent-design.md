# Regras de design emergente

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado no capítulo 12 da primeira edição de *Clean Code*, Robert C. Martin, 2008, sobre design emergente e as quatro regras de design simples atribuídas a Kent Beck. Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são definições próprias da Skill, não citações do livro.

## Protocolo de aplicação

- Aplicar independentemente de linguagem ou paradigma. Exemplos em pseudocódigo ilustrativo, não executável.
- Priorizar comportamento verificável, redução de duplicação, expressão de intenção e redução de elementos desnecessários, nessa ordem quando houver conflito. Não usar contagem de classes, funções ou linhas como objetivo isolado.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança. Consolidar sobreposições com funções, nomenclatura, classes e testes.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; expansão de escopo exige nova autorização.
- Preservar contratos públicos, regras de negócio, efeitos, ordem de execução, precisão numérica, identidade, tratamento de erros e características relevantes de desempenho e concorrência.
- Registrar a linha de base de testes e build; executar apenas verificações seguras. Se faltarem testes relevantes, propor sua criação no plano aprovado. Não tratar ausência de testes ou sucesso parcial como prova de equivalência.
- Não introduzir frameworks, dependências ou padrões arquiteturais por preferência. Não realizar correções funcionais silenciosas.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-DESIGN-001 | Preservar testes e comportamento verificável | Alta |
| CC-DESIGN-002 | Favorecer design testável | Média |
| CC-DESIGN-003 | Evoluir o design em passos verificáveis | Média |
| CC-DESIGN-004 | Eliminar duplicação semântica | Média |
| CC-DESIGN-005 | Extrair invariantes comuns com segurança | Média |
| CC-DESIGN-006 | Expressar a intenção do domínio | Média |
| CC-DESIGN-007 | Usar testes como documentação de comportamento | Média |
| CC-DESIGN-008 | Minimizar elementos sem responsabilidade útil | Média |

## Catálogo

### CC-DESIGN-001 — Preservar testes e comportamento verificável

- **Referência:** capítulo 12, execução dos testes.
- **Gravidade padrão:** alta.
- **Objetivo:** Garantir que a evolução do design não invalide comportamentos existentes.
- **Justificativa:** Uma estrutura aparentemente melhor não compensa regressões funcionais.
- **Detecção:** Refatorações propostas sem linha de base; testes ignorados, removidos ou enfraquecidos para aceitar mudanças.
- **Aplicabilidade:** Qualquer mudança de design que possa afetar comportamento observável.
- **Refatoração:** Registrar resultados iniciais, propor testes de caracterização para lacunas relevantes e executar verificações após cada alteração aprovada.
- **Exceções:** Projetos sem infraestrutura de testes exigem relato de limitação e validação alternativa autorizada; falhas preexistentes não devem ser corrigidas silenciosamente.
- **Validação:** Comparar resultados antes e depois, identificar novas falhas e verificar contratos; interromper diante de regressões não explicadas.

Exemplo próprio (antes → depois):

```text
Antes:
reestruturar calculateFee sem verificar os casos de arredondamento

Depois:
registrar resultados para valores limítrofes; executar os mesmos casos após cada alteração
```

### CC-DESIGN-002 — Favorecer design testável

- **Referência:** capítulo 12, relação entre testes e qualidade do design.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir verificação isolada de comportamentos relevantes.
- **Justificativa:** Dependências rígidas podem dificultar a observação e preparação dos cenários de teste.
- **Detecção:** Regra de negócio só pode ser exercitada com infraestrutura real ou estado global difícil de controlar.
- **Aplicabilidade:** Quando uma separação reduz acoplamento comprovado e preserva o comportamento.
- **Refatoração:** Tornar explícitas as dependências necessárias ou separar cálculo de efeitos externos; manter a composição de produção equivalente.
- **Exceções:** Testes de integração são necessários para certos contratos; não criar interfaces apenas para permitir mocks.
- **Validação:** Verificar cenários isolados e integrações, mantendo ciclo de vida e configuração originais.

Exemplo próprio (antes → depois):

```text
Antes:
calculateLateFee(invoice) consulta relógio global internamente

Depois:
calculateLateFee(invoice, currentDate) recebe a mesma data obtida pelo chamador
```

### CC-DESIGN-003 — Evoluir o design em passos verificáveis

- **Referência:** capítulo 12, refatoração incremental.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir o risco de mudanças estruturais acumuladas.
- **Justificativa:** Passos pequenos facilitam identificação de regressões e revisão das decisões.
- **Detecção:** Plano que mistura renomeações, mudanças de contratos e reorganizações independentes sem checkpoints.
- **Aplicabilidade:** Quando a mudança pode ser dividida em etapas coerentes e verificáveis.
- **Refatoração:** Ordenar etapas por dependência, definir verificações e executar somente o escopo aprovado.
- **Exceções:** Mudanças mecanicamente inseparáveis podem constituir uma etapa atômica; justificar no plano.
- **Validação:** Revisar diff e testes de cada etapa; manter alterações do usuário intactas e solicitar autorização para ações de recuperação fora do escopo.

Exemplo próprio (antes → depois):

```text
Antes:
renomear operações e extrair módulos simultaneamente

Depois:
renomear referências internas; validar; extrair módulo mantendo interface; validar novamente
```

### CC-DESIGN-004 — Eliminar duplicação semântica

- **Referência:** capítulo 12, ausência de duplicação.
- **Gravidade padrão:** média.
- **Objetivo:** Concentrar conhecimento repetido que deve evoluir conjuntamente.
- **Justificativa:** Repetição de uma mesma decisão de domínio favorece divergências e correções incompletas.
- **Detecção:** Expressões ou algoritmos equivalentes que implementam a mesma política em vários pontos.
- **Aplicabilidade:** Quando a equivalência de significado, entradas, resultados e efeitos é demonstrável.
- **Refatoração:** Extrair uma operação coesa com nome de domínio; substituir consumidores mantendo seus contratos.
- **Exceções:** Semelhança textual entre regras independentes, código gerado e duplicação deliberada entre fronteiras não justificam unificação automática.
- **Validação:** Comparar resultados, limites, exceções, arredondamento e efeitos de todos os consumidores.

Exemplo próprio (antes → depois):

```text
Antes:
checkout e preview calculam subtotal * approvedRate segundo a mesma política

Depois:
ambos chamam calculateApprovedFee(subtotal, approvedRate)
```

### CC-DESIGN-005 — Extrair invariantes comuns com segurança

- **Referência:** capítulo 12, redução de duplicação por extração de comportamento comum.
- **Gravidade padrão:** média.
- **Objetivo:** Isolar etapas compartilhadas sem esconder diferenças legítimas.
- **Justificativa:** Operações semelhantes podem compartilhar um procedimento estável sem compartilhar todas as decisões.
- **Detecção:** Sequências repetidas com etapas comuns e pequenas variações explícitas.
- **Aplicabilidade:** Quando a ordem e as condições das etapas comuns são equivalentes e a abstração reduz complexidade real.
- **Refatoração:** Extrair apenas a parte invariável; manter variações explícitas usando mecanismos idiomáticos da linguagem.
- **Exceções:** Não impor herança ou Template Method quando composição ou repetição localizada for mais clara; não unificar sequências com transações ou recuperação distintas.
- **Validação:** Verificar ordem dos efeitos, condições, caminhos de falha e comportamento de cada variante.

Exemplo próprio (antes → depois):

```text
Antes:
exportCsv: validate(report); encodeCsv(report)
exportJson: validate(report); encodeJson(report)

Depois:
exportReport(report, encoder): validate(report); encoder(report)
com operações públicas existentes delegando aos respectivos encoders
```

### CC-DESIGN-006 — Expressar a intenção do domínio

- **Referência:** capítulo 12, expressividade.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar o propósito das decisões compreensível para quem mantém o sistema.
- **Justificativa:** Código que exige reconstrução mental da regra aumenta custo e risco de manutenção.
- **Detecção:** Condições opacas, nomes genéricos, níveis de detalhe misturados ou abstrações que ocultam o conceito representado.
- **Aplicabilidade:** Quando a intenção pode ser inferida de evidências como testes, documentação ou contratos.
- **Refatoração:** Renomear identificadores internos ou extrair operações expressivas; respeitar o vocabulário e estilo do projeto.
- **Exceções:** Não inventar conceitos de negócio sem confirmação; abreviações idiomáticas e expressões matemáticas reconhecidas podem ser mais claras.
- **Validação:** Confirmar que nomes e operações descrevem o comportamento real e que as referências e testes continuam válidos.

Exemplo próprio (antes → depois):

```text
Antes:
if account.active and account.balance >= amount: authorize()

Depois:
canAuthorize = account.active and account.balance >= amount
if canAuthorize: authorize()
```

### CC-DESIGN-007 — Usar testes como documentação de comportamento

- **Referência:** capítulo 12, expressividade por meio de testes bem escritos.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar exemplos verificáveis do comportamento fáceis de compreender.
- **Justificativa:** Testes expressivos ajudam a esclarecer decisões de design e limites do domínio.
- **Detecção:** Testes com nomes genéricos, preparação excessiva ou asserções que não deixam claro o resultado esperado.
- **Aplicabilidade:** Quando melhorar a expressão do teste não altera sua cobertura ou finalidade.
- **Refatoração:** Dar nomes descritivos, separar preparação relevante e manter asserções equivalentes; consultar `08-unit-tests.md`.
- **Exceções:** Testes parametrizados podem representar múltiplos casos de um mesmo conceito; não fragmentá-los mecanicamente.
- **Validação:** Verificar os mesmos cenários, oráculos e falhas esperadas; não remover asserções para simplificar.

Exemplo próprio (antes → depois):

```text
Antes:
test('case 3', assert feeFor(0) == 0)

Depois:
test('pedido de valor zero não gera tarifa', assert feeFor(0) == 0)
```

### CC-DESIGN-008 — Minimizar elementos sem responsabilidade útil

- **Referência:** capítulo 12, quantidade mínima de classes e métodos.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir estruturas que acrescentam indireção sem benefício demonstrável.
- **Justificativa:** Abstrações redundantes aumentam a carga de compreensão e manutenção.
- **Detecção:** Camadas delegadoras sem responsabilidade própria, interfaces sem necessidade comprovada ou operações privadas triviais que obscurecem o fluxo.
- **Aplicabilidade:** Quando a remoção preserva contratos, pontos de extensão necessários e clareza, sem reintroduzir duplicação.
- **Refatoração:** Incorporar ou remover elementos redundantes após mapear consumidores e responsabilidades; preservar interfaces públicas quando necessário.
- **Exceções:** Adaptadores, fronteiras de segurança, pontos de extensão, instrumentação e requisitos de frameworks podem justificar indireção. Não reduzir contagem de elementos à custa de coesão, expressividade ou testes.
- **Validação:** Verificar referências estáticas e dinâmicas, injeção de dependências, instrumentação, compatibilidade e testes.

Exemplo próprio (antes → depois):

```text
Antes:
private readOrderId(order): return order.id
id = readOrderId(order)

Depois:
id = order.id
quando o auxiliar não representa um conceito adicional nem protege um contrato
```

## Critérios de encerramento

Considerar a refatoração validada apenas na extensão das evidências disponíveis: comportamento preservado nos cenários verificados, redução de duplicação demonstrável, intenção mais clara e ausência de complexidade introduzida sem justificativa. Registrar verificações não executadas, falhas preexistentes e riscos residuais. Em caso de conflito, preservar comportamento e contratos antes de perseguir simplicidade estrutural.