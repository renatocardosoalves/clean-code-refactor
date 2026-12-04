# Regras de concorrência

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado no capítulo 13 da primeira edição de *Clean Code*, Robert C. Martin, 2008, sobre concorrência. Não houve cotejo integral do capítulo ou do apêndice de concorrência. IDs, gravidades, critérios e exemplos são definições próprias da Skill, não citações do livro.

## Protocolo de aplicação

- Aplicar conforme o modelo de execução da linguagem: threads, processos, tarefas assíncronas, atores ou outros mecanismos. Não presumir que concorrência implica paralelismo.
- Mapear estado compartilhado, propriedade de dados, recursos, sincronização, ordem de aquisição, visibilidade, atomicidade e ciclo de vida antes de propor alterações.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança; distinguir suspeita de defeito confirmado.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano; ampliação de escopo exige nova autorização.
- Preservar contratos públicos, regras de negócio, efeitos, ordem observável, garantias de consistência, cancelamento, timeouts, justiça, capacidade e desempenho relevante. Correções funcionais de corridas, deadlocks e outros defeitos exigem autorização específica; não corrigir silenciosamente.
- Registrar linha de base e executar somente verificações seguras, limitadas e autorizadas quando necessário. Não realizar testes de carga em produção nem instalar ferramentas sem autorização.
- Não remover sincronização por preferência, introduzir paralelismo automaticamente ou afirmar ausência de corridas apenas porque testes passaram.
- Exemplos em pseudocódigo ilustrativo, não executável. Adaptar às garantias reais da linguagem e das bibliotecas.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-CONC-001 | Separar coordenação concorrente da lógica de negócio | Alta |
| CC-CONC-002 | Limitar acesso ao estado compartilhado | Alta |
| CC-CONC-003 | Preferir isolamento de dados quando viável | Média |
| CC-CONC-004 | Manter tarefas independentes quando possível | Média |
| CC-CONC-005 | Conhecer contratos das primitivas concorrentes | Alta |
| CC-CONC-006 | Reconhecer modelos de execução e riscos de vivacidade | Alta |
| CC-CONC-007 | Preservar atomicidade de operações compostas | Alta |
| CC-CONC-008 | Restringir regiões críticas ao necessário | Média |
| CC-CONC-009 | Definir encerramento coordenado | Alta |
| CC-CONC-010 | Validar lógica sequencial antes da concorrente | Média |
| CC-CONC-011 | Investigar falhas intermitentes | Alta |
| CC-CONC-012 | Variar condições de execução nos testes | Média |
| CC-CONC-013 | Controlar interleavings em testes diagnósticos | Média |

## Catálogo

### CC-CONC-001 — Separar coordenação concorrente da lógica de negócio

- **Referência:** capítulo 13, separação de responsabilidades.
- **Gravidade padrão:** alta.
- **Objetivo:** Concentrar decisões de sincronização e execução concorrente.
- **Justificativa:** Misturar coordenação e cálculos dificulta testar e raciocinar sobre ambos.
- **Detecção:** Métodos de negócio também criam workers, adquirem locks ou administram filas.
- **Aplicabilidade:** Quando a coordenação puder ser isolada sem alterar o contrato.
- **Refatoração:** Extrair a coordenação e manter a lógica de negócio independente, preservando contexto, ordem e propagação de falhas.
- **Exceções:** Operações atômicas podem exigir coordenação junto ao estado protegido.
- **Validação:** Comparar resultados, efeitos, atomicidade e políticas de execução.

Exemplo próprio (antes → depois):

```text
Antes:
processOrder(order) cria worker e calcula total

Depois:
executor.submit(() => calculateOrder(order)) com a mesma política de execução
```

### CC-CONC-002 — Limitar acesso ao estado compartilhado

- **Referência:** capítulo 13, restrição do escopo dos dados.
- **Gravidade padrão:** alta.
- **Objetivo:** Reduzir pontos de acesso concorrente a dados mutáveis.
- **Justificativa:** A dispersão de acessos dificulta garantir invariantes.
- **Detecção:** Múltiplos componentes leem e escrevem diretamente a mesma coleção ou variável.
- **Aplicabilidade:** Estado mutável efetivamente compartilhado entre tarefas.
- **Refatoração:** Encapsular acessos em operações que preservem a sincronização e a visibilidade de memória.
- **Exceções:** Dados imutáveis e estruturas concorrentes usadas conforme seu contrato podem dispensar proteção adicional.
- **Validação:** Mapear todos os leitores e escritores; verificar invariantes sob interleavings.

Exemplo próprio (antes → depois):

```text
Antes:
workers modificam diretamente inventory.items

Depois:
workers chamam inventory.reserveAtomic(item) com a mesma semântica de reserva
```

### CC-CONC-003 — Preferir isolamento de dados quando viável

- **Referência:** capítulo 13, uso de cópias de dados.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar compartilhamento mutável desnecessário.
- **Justificativa:** Dados independentes reduzem interferências entre tarefas.
- **Detecção:** Workers modificam campos temporários de um mesmo objeto sem necessidade de comunicação.
- **Aplicabilidade:** Quando identidade, atualizações compartilhadas e custo de cópia não forem requisitos.
- **Refatoração:** Usar snapshots consistentes, valores imutáveis ou cópias adequadas; preservar o instante de captura e a consolidação de resultados.
- **Exceções:** Cópias superficiais podem manter referências mutáveis; cópias grandes podem ser inviáveis.
- **Validação:** Verificar isolamento, consistência, consumo de memória e equivalência dos resultados.

Exemplo próprio (antes → depois):

```text
Antes:
workers alteram scratchBuffer global

Depois:
cada worker recebe seu próprio scratchBuffer
```

### CC-CONC-004 — Manter tarefas independentes quando possível

- **Referência:** capítulo 13, independência entre threads.
- **Gravidade padrão:** média.
- **Objetivo:** Diminuir dependências temporais desnecessárias.
- **Justificativa:** Tarefas que precisam observar detalhes de outras são difíceis de compor.
- **Detecção:** Worker consulta estado interno de outro worker para realizar cálculo independente.
- **Aplicabilidade:** Quando não existir dependência funcional real.
- **Refatoração:** Fornecer entradas próprias e combinar resultados pelo mecanismo de coordenação existente.
- **Exceções:** Pipelines e algoritmos cooperativos possuem dependências legítimas.
- **Validação:** Verificar resultados, ordem exigida, cancelamento e propagação de erros.

Exemplo próprio (antes → depois):

```text
Antes:
worker B lê buffer temporário de A sem necessidade

Depois:
A e B recebem entradas próprias e o coordenador reúne resultados
```

### CC-CONC-005 — Conhecer contratos das primitivas concorrentes

- **Referência:** capítulo 13, bibliotecas e mecanismos de concorrência.
- **Gravidade padrão:** alta.
- **Objetivo:** Evitar combinações incompatíveis de primitivas.
- **Justificativa:** Garantias de segurança, visibilidade e atomicidade variam entre APIs.
- **Detecção:** Coleção thread-safe usada em sequência check-then-act não atômica; bloqueio síncrono em loop assíncrono.
- **Aplicabilidade:** Quando o contrato da API e a condição de corrida forem verificáveis.
- **Refatoração:** Propor operação atômica suportada ou região protegida adequada; não introduzir biblioteca sem autorização.
- **Exceções:** Primitivas de baixo nível podem ser justificadas por requisitos medidos.
- **Validação:** Revisar documentação da versão usada e testar acessos simultâneos e falhas.

Exemplo próprio (antes → depois):

```text
Antes:
if not cache.contains(key): cache.put(key,value)

Depois:
cache.putIfAbsent(key,value) se preservar contrato e avaliação de efeitos
```

### CC-CONC-006 — Reconhecer modelos de execução e riscos de vivacidade

- **Referência:** capítulo 13, modelos produtor-consumidor, leitores-escritores e filósofos.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar bloqueios, inanição e coordenação inadequada.
- **Justificativa:** Dependências circulares ou políticas de fila podem impedir progresso.
- **Detecção:** Aquisição de locks em ordens conflitantes, fila sem política de capacidade ou espera indefinida de leitores.
- **Aplicabilidade:** Quando o grafo de dependências ou cenário de execução sustentar o diagnóstico.
- **Refatoração:** Mapear recursos, ordem e políticas; propor ajuste de coordenação sem mudar garantias observáveis não autorizadas.
- **Exceções:** Ordem, capacidade e justiça podem ser requisitos explícitos; correção de deadlock é mudança funcional e requer autorização específica.
- **Validação:** Executar cenários controlados de contenção, progresso, saturação e encerramento.

Exemplo próprio (antes → depois):

```text
Antes:
task A adquire L1 depois L2; task B adquire L2 depois L1

Depois:
propor ordem comum L1→L2 após autorização específica para corrigir o deadlock
```

### CC-CONC-007 — Preservar atomicidade de operações compostas

- **Referência:** capítulo 13, dependências entre métodos sincronizados.
- **Gravidade padrão:** alta.
- **Objetivo:** Proteger invariantes que atravessam chamadas.
- **Justificativa:** Métodos individualmente seguros não garantem que uma sequência seja indivisível.
- **Detecção:** Leitura de saldo seguida de débito em chamadas separadas com possibilidade de interferência.
- **Aplicabilidade:** Quando a operação composta exigir atomicidade segundo o contrato.
- **Refatoração:** Expor operação composta com sincronização apropriada, preservando isolamento, resultados e falhas.
- **Exceções:** Sequências que toleram concorrência ou usam transação externa não precisam de lock adicional.
- **Validação:** Verificar interleavings, limites da transação e invariantes; autorização específica se corrigir comportamento existente.

Exemplo próprio (antes → depois):

```text
Antes:
if account.balance() >= amount: account.debit(amount)

Depois:
account.debitIfSufficient(amount) com contrato e atomicidade aprovados
```

### CC-CONC-008 — Restringir regiões críticas ao necessário

- **Referência:** capítulo 13, redução de seções sincronizadas.
- **Gravidade padrão:** média.
- **Objetivo:** Diminuir contenção sem enfraquecer proteção.
- **Justificativa:** Locks prolongados podem limitar progresso e throughput.
- **Detecção:** Trabalho comprovadamente independente ocorre dentro de lock; I/O lento mantém recurso protegido sem necessidade.
- **Aplicabilidade:** Quando análise de dependências comprovar que a operação deslocada não precisa do lock.
- **Refatoração:** Mover somente trabalho independente para fora da região; preservar visibilidade, ordem e invariantes.
- **Exceções:** Snapshots, callbacks e I/O podem precisar de proteção ou ordenação específica.
- **Validação:** Comparar invariantes, latência, contenção e resultados sob carga representativa.

Exemplo próprio (antes → depois):

```text
Antes:
lock: updateState(); formatImmutableConstant()

Depois:
lock: updateState(); unlock; formatImmutableConstant()
```

### CC-CONC-009 — Definir encerramento coordenado

- **Referência:** capítulo 13, encerramento de execução concorrente.
- **Gravidade padrão:** alta.
- **Objetivo:** Tornar término e liberação de recursos previsíveis.
- **Justificativa:** Tarefas bloqueadas ou recursos retidos podem impedir encerramento.
- **Detecção:** Workers aguardam indefinidamente sem sinal de término; caminhos de falha omitem liberação.
- **Aplicabilidade:** Quando ciclo de vida e política de término forem identificados.
- **Refatoração:** Organizar sinalização, espera e limpeza segundo o contrato existente; alterações de política exigem autorização específica.
- **Exceções:** Serviços permanentes e tarefas destacadas podem ter ciclo de vida externo.
- **Validação:** Testar encerramento normal, falha, cancelamento, fila vazia e fila ocupada.

Exemplo próprio (antes → depois):

```text
Antes:
shutdown espalha sinalização e join pelos chamadores

Depois:
coordinator.shutdown() centraliza a mesma sequência de sinalização e join
```

### CC-CONC-010 — Validar lógica sequencial antes da concorrente

- **Referência:** capítulo 13, testes de código concorrente.
- **Gravidade padrão:** média.
- **Objetivo:** Distinguir defeitos de negócio de defeitos de coordenação.
- **Justificativa:** Resultados sequenciais verificáveis facilitam isolar falhas concorrentes.
- **Detecção:** Testes exercitam apenas o executor completo sem verificar cálculos independentes.
- **Aplicabilidade:** Quando lógica de negócio possa ser executada isoladamente.
- **Refatoração:** Propor testes unitários de caracterização e testes específicos da coordenação.
- **Exceções:** Comportamentos intrinsicamente concorrentes exigem cenários concorrentes.
- **Validação:** Executar testes sequenciais e concorrentes, sem substituir uns pelos outros.

Exemplo próprio (antes → depois):

```text
Antes:
test apenas processBatchInParallel(inputs)

Depois:
test calculateItem(input); test processBatchInParallel(inputs)
```

### CC-CONC-011 — Investigar falhas intermitentes

- **Referência:** capítulo 13, tratamento de falhas esporádicas.
- **Gravidade padrão:** alta.
- **Objetivo:** Não ocultar sintomas de problemas concorrentes.
- **Justificativa:** Falhas raras podem revelar interleavings inválidos.
- **Detecção:** Teste flaky ignorado, repetido até passar ou marcado como sucesso sem investigação.
- **Aplicabilidade:** Quando houver evidência de falha intermitente relevante.
- **Refatoração:** Preservar evidências, registrar sementes e condições; propor reprodução controlada e correção separadamente autorizada.
- **Exceções:** Instabilidade de infraestrutura também deve ser investigada; não presumir corrida.
- **Validação:** Reproduzir quando possível e relatar incerteza; não considerar repetição bem-sucedida prova de ausência de corrida.

Exemplo próprio (antes → depois):

```text
Antes:
retry test até passar e descartar falhas

Depois:
registrar cada falha e executar cenário controlado com diagnóstico
```

### CC-CONC-012 — Variar condições de execução nos testes

- **Referência:** capítulo 13, testes com diferentes configurações e cargas.
- **Gravidade padrão:** média.
- **Objetivo:** Ampliar cobertura de interleavings e condições de contenção.
- **Justificativa:** Uma configuração única pode ocultar problemas de coordenação.
- **Detecção:** Testes usam sempre um worker e uma única carga.
- **Aplicabilidade:** Quando houver ambiente de teste seguro e configurável.
- **Refatoração:** Propor cenários com diferentes quantidades de workers, contenção e ambientes suportados, respeitando limites de recursos.
- **Exceções:** Ambientes embarcados ou restritos podem limitar a matriz; documentar lacunas.
- **Validação:** Registrar configuração, sementes, resultados e limites; executar testes de forma limitada.

Exemplo próprio (antes → depois):

```text
Antes:
test batch(workers=1)

Depois:
test batch(workers=1,2,4) em casos separados e limitados
```

### CC-CONC-013 — Controlar interleavings em testes diagnósticos

- **Referência:** capítulo 13, instrumentação de código concorrente.
- **Gravidade padrão:** média.
- **Objetivo:** Exercitar ordens de execução difíceis de observar.
- **Justificativa:** Perturbações controladas podem expor pressupostos de ordenação.
- **Detecção:** Testes dependem exclusivamente de sleeps arbitrários ou da sorte do escalonador.
- **Aplicabilidade:** Quando hooks, barreiras ou escalonador de teste forem disponíveis e seguros.
- **Refatoração:** Propor barreiras, pontos de sincronização ou instrumentação restrita ao ambiente de teste; não alterar produção sem aprovação.
- **Exceções:** Instrumentação pode alterar timing; testes determinísticos não cobrem todos os interleavings.
- **Validação:** Confirmar que hooks não afetam produção e registrar cenários reproduzíveis.

Exemplo próprio (antes → depois):

```text
Antes:
sleep(100); assert workerFinished

Depois:
await testBarrier.completed(timeout); assert workerFinished
```

## Critérios de conclusão

- Comparar linha de base e resultados posteriores, incluindo cenários sequenciais e concorrentes pertinentes.
- Revisar invariantes, acessos compartilhados, caminhos de erro e liberação de recursos.
- Consolidar achados sobre funções, tratamento de erros, testes, classes e sistemas sem duplicar diagnósticos.
- Informar regressões, testes não executados, limites de cobertura e riscos residuais; interromper diante de regressões não explicadas.