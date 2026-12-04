# Regras de funções

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado no capítulo 3 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Referência bibliográfica e sumário: https://www.oreilly.com/library/view/clean-code-a/9780136083238/chapter03.xhtml . Os identificadores, gravidades, exemplos e adaptações são decisões da Skill. O sumário público foi consultado; não houve cotejo integral do capítulo. Não se exige outra metodologia.

## Protocolo de aplicação

- Aplicar em qualquer linguagem, incluindo métodos, funções livres, closures e callbacks, respeitando as convenções idiomáticas e contratos locais. Exemplos são pseudocódigo próprio e não patches executáveis; pressupõem equivalência semântica a confirmar.
- Registrar ID da regra, arquivo e linha, evidência, impacto, proposta, gravidade, risco e confiança. Não duplicar achados: selecionar regra principal e relacionar outras, inclusive CC-NAME-009 quando pertinente.
- Não usar limites absolutos de linhas, argumentos, retornos ou complexidade. Métricas são indícios, não prova. Ajustar gravidade por impacto demonstrado; risco e confiança são independentes.
- Em audit, plan e validate não editar. Em refactor, parar após o plano e esperar aprovação explícita em mensagem posterior. Mudanças de escopo exigem nova autorização.
- Preservar assinaturas públicas, tipos, retornos, exceções, valores padrão, ordem e frequência de avaliação, mutação, identidade, efeitos externos, atomicidade, cancelamento, sincronização e liberação de recursos. Mudanças contratuais exigem autorização separada.
- Inspecionar consumidores, callbacks, sobrecargas, reflexão, dependências, recursão, closures, funções assíncronas e geradores conforme aplicável. Não introduzir dependências ou abstrações sem benefício concreto.
- Comparar com linha de base: testes de caminhos normais, limites e falhas; revisar diff, tipos, lint e build quando disponíveis e autorizados. Registrar lacunas; parar em regressões ou alterações inesperadas. Não corrigir defeitos funcionais silenciosamente.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-FUNC-001 | Funções com escopo reduzido | Média |
| CC-FUNC-002 | Blocos de controle legíveis | Média |
| CC-FUNC-003 | Responsabilidade coerente | Média |
| CC-FUNC-004 | Nível de detalhe consistente | Média |
| CC-FUNC-005 | Ordem de leitura das operações | Baixa |
| CC-FUNC-006 | Decisões por tipo centralizadas | Média |
| CC-FUNC-007 | Nomes de funções expressivos | Média |
| CC-FUNC-008 | Quantidade de argumentos justificada | Média |
| CC-FUNC-009 | Argumento único com intenção clara | Baixa |
| CC-FUNC-010 | Seletores booleanos de comportamento | Média |
| CC-FUNC-011 | Coerência de parâmetros posicionais | Média |
| CC-FUNC-012 | Agrupamento de dados relacionados | Média |
| CC-FUNC-013 | Argumentos variáveis com contrato claro | Baixa |
| CC-FUNC-014 | Resultados explícitos em vez de mutação obscura | Média |
| CC-FUNC-015 | Efeitos colaterais previsíveis | Alta |
| CC-FUNC-016 | Separação entre consulta e ação | Média |
| CC-FUNC-017 | Tratamento de falhas idiomático | Média |
| CC-FUNC-018 | Isolamento da recuperação de falhas | Média |
| CC-FUNC-019 | Duplicação de comportamento | Média |
| CC-FUNC-020 | Fluxo de controle compreensível | Média |
| CC-FUNC-021 | Evolução incremental orientada por evidência | Média |

## Catálogo

### CC-FUNC-001 — Funções com escopo reduzido

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir a carga de leitura de uma operação.
- **Justificativa:** Corpos extensos escondem decisões e dificultam testes isolados.
- **Detecção:** Há trechos coesos separáveis cuja extração melhora a compreensão.
- **Aplicabilidade:** Quando a extração representar um conceito real.
- **Refatoração:** Extraia operações nomeadas mantendo a ordem original.
- **Exceções:** Algoritmos coesos e código idiomático podem permanecer longos; não fixe limite de linhas.
- **Validação:** Compare retornos, efeitos e caminhos de execução.

Exemplo próprio (antes → depois):

```text
Antes: prepareReport(): load(); [montagem extensa]; save()
Depois: prepareReport(): load(); assembleReport(); save()
```

### CC-FUNC-002 — Blocos de controle legíveis

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Facilitar o entendimento de decisões e repetições.
- **Justificativa:** Aninhamento excessivo dificulta acompanhar condições.
- **Detecção:** Blocos misturam detalhes e decisões em vários níveis.
- **Aplicabilidade:** Quando houver operação interna com significado próprio.
- **Refatoração:** Extraia o bloco ou simplifique o fluxo sem mudar condições.
- **Exceções:** Não extraia blocos triviais nem altere escopo de recursos.
- **Validação:** Verifique curto-circuito, ordem e todos os ramos.

Exemplo próprio (antes → depois):

```text
Antes: if eligible: [vários passos para emitir recibo]
Depois: if eligible: issueReceipt()
```

### CC-FUNC-003 — Responsabilidade coerente

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Manter cada função voltada a um propósito identificável.
- **Justificativa:** Responsabilidades independentes mudam por razões distintas.
- **Detecção:** A função reúne tarefas sem relação direta com seu objetivo.
- **Aplicabilidade:** Quando for possível separar conceitos sem alterar a orquestração.
- **Refatoração:** Crie funções coesas e mantenha a sequência em um coordenador.
- **Exceções:** Uma operação de negócio pode coordenar várias etapas necessárias.
- **Validação:** Confirme a ordem, atomicidade e efeitos de cada etapa.

Exemplo próprio (antes → depois):

```text
Antes: register(): [validar]; [persistir]; [notificar]
Depois: register(): validate(); persist(); notify()
```

### CC-FUNC-004 — Nível de detalhe consistente

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar misturar decisões de alto nível com detalhes técnicos.
- **Justificativa:** A alternância de granularidade interrompe a leitura.
- **Detecção:** Uma rotina de negócio inclui manipulações técnicas extensas.
- **Aplicabilidade:** Quando houver fronteira conceitual clara.
- **Refatoração:** Encapsule detalhes em operações nomeadas.
- **Exceções:** Expressões simples e diretamente relevantes não precisam de extração.
- **Validação:** Compare dados intermediários, ordem e erros.

Exemplo próprio (antes → depois):

```text
Antes: publish(): approve(); [codificar bytes]; transmit()
Depois: publish(): approve(); encodePayload(); transmit()
```

### CC-FUNC-005 — Ordem de leitura das operações

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** baixa.
- **Objetivo:** Tornar a navegação entre operações mais natural.
- **Justificativa:** Definições relacionadas próximas reduzem buscas.
- **Detecção:** Rotinas auxiliares estão dispersas sem razão técnica.
- **Aplicabilidade:** Quando a linguagem e a organização do módulo permitirem.
- **Refatoração:** Organize operações principais antes dos detalhes relacionados.
- **Exceções:** Inicialização, macros e regras de declaração podem exigir outra ordem.
- **Validação:** Confirme resolução de símbolos e ordem de inicialização.

Exemplo próprio (antes → depois):

```text
Antes: helperB(); unrelated(); main(); helperA() [declarações]
Depois: main(); helperA(); helperB(); unrelated() [declarações]
```

### CC-FUNC-006 — Decisões por tipo centralizadas

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar espalhar a mesma seleção de comportamento.
- **Justificativa:** Seleções repetidas podem divergir quando surgem novos casos.
- **Detecção:** Vários pontos discriminam os mesmos tipos para operações relacionadas.
- **Aplicabilidade:** Quando a duplicação for real e houver abstração idiomática simples.
- **Refatoração:** Centralize a seleção ou use despacho apropriado à linguagem.
- **Exceções:** Um switch local, exaustivo e claro pode ser a melhor solução.
- **Validação:** Teste cada tipo, caso padrão e entradas inválidas.

Exemplo próprio (antes → depois):

```text
Antes: fee(kind): switch kind ...; label(kind): switch kind ...
Depois: policy = resolvePolicy(kind); policy.fee(); policy.label()
```

### CC-FUNC-007 — Nomes de funções expressivos

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Comunicar a operação e seus efeitos.
- **Justificativa:** Chamadores dependem de nomes precisos para usar a função corretamente.
- **Detecção:** Nome genérico esconde o resultado ou ação.
- **Aplicabilidade:** Quando a intenção puder ser confirmada.
- **Refatoração:** Renomeie semanticamente conforme CC-NAME-009.
- **Exceções:** Preserve APIs e convenções de callbacks.
- **Validação:** Verifique consumidores e contratos dinâmicos.

Exemplo próprio (antes → depois):

```text
Antes: processInvoice(invoice) [apenas calcula imposto]
Depois: calculateInvoiceTax(invoice)
```

### CC-FUNC-008 — Quantidade de argumentos justificada

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir esforço para compreender chamadas.
- **Justificativa:** Parâmetros excessivos ou pouco relacionados facilitam trocas indevidas.
- **Detecção:** Chamadas exigem muitos valores cuja relação não é evidente.
- **Aplicabilidade:** Quando existirem parâmetros redundantes ou agrupamentos reais.
- **Refatoração:** Elimine redundância comprovada ou agrupe conceitos coesos.
- **Exceções:** Não use número máximo rígido; APIs matemáticas e externas podem justificar vários parâmetros.
- **Validação:** Compare valores padrão, ordem, sobrecargas e consumidores.

Exemplo próprio (antes → depois):

```text
Antes: draw(x, y, width, height, color)
Depois: draw(Rectangle(x, y, width, height), color)
```

### CC-FUNC-009 — Argumento único com intenção clara

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** baixa.
- **Objetivo:** Explicitar se uma entrada será consultada ou transformada.
- **Justificativa:** Uma chamada ambígua esconde o contrato.
- **Detecção:** O significado do argumento ou resultado exige leitura da implementação.
- **Aplicabilidade:** Quando nome ou assinatura puder comunicar melhor a intenção.
- **Refatoração:** Prefira uma operação cujo nome indique consulta, transformação ou evento.
- **Exceções:** Callbacks e convenções idiomáticas podem já fornecer contexto suficiente.
- **Validação:** Verifique retorno, mutação e tratamento de valores inválidos.

Exemplo próprio (antes → depois):

```text
Antes: handle(path) [retorna existência]
Depois: fileExists(path)
```

### CC-FUNC-010 — Seletores booleanos de comportamento

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que um parâmetro esconda operações distintas.
- **Justificativa:** Chamadas com booleanos posicionais podem ocultar o fluxo escolhido.
- **Detecção:** Um booleano seleciona responsabilidades diferentes.
- **Aplicabilidade:** Quando os caminhos representarem ações independentes.
- **Refatoração:** Crie operações explícitas; preserve adaptador público quando necessário.
- **Exceções:** Booleanos de domínio e opções idiomáticas claras são legítimos.
- **Validação:** Teste ambos os valores, avaliação dos argumentos e efeitos.

Exemplo próprio (antes → depois):

```text
Antes: exportReport(report, true) [true significa PDF]
Depois: exportPdf(report)
```

### CC-FUNC-011 — Coerência de parâmetros posicionais

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir ambiguidades em chamadas com múltiplos valores.
- **Justificativa:** Argumentos do mesmo tipo podem ser invertidos.
- **Detecção:** A ordem de parâmetros não é evidente nas chamadas.
- **Aplicabilidade:** Quando houver ambiguidade demonstrável.
- **Refatoração:** Use argumentos nomeados, tipos semânticos ou nomes de operação mais claros.
- **Exceções:** Operações com ordem convencional podem dispensar mudança.
- **Validação:** Teste permutações relevantes e compatibilidade da assinatura.

Exemplo próprio (antes → depois):

```text
Antes: transfer(a, b, amount)
Depois: transfer(from: a, to: b, amount: amount)
```

### CC-FUNC-012 — Agrupamento de dados relacionados

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Representar conceitos que possuem coesão própria.
- **Justificativa:** Parâmetros que sempre viajam juntos podem revelar um conceito ausente.
- **Detecção:** Conjuntos de valores aparecem repetidamente em assinaturas e chamadas.
- **Aplicabilidade:** Quando o agrupamento expressar uma unidade de domínio.
- **Refatoração:** Introduza tipo ou registro coeso sem esconder dependências.
- **Exceções:** Não crie sacolas genéricas de argumentos nem agrupe dados por conveniência.
- **Validação:** Verifique identidade, unidades, igualdade, cópias e serialização.

Exemplo próprio (antes → depois):

```text
Antes: schedule(start, end)
Depois: schedule(DateRange(start, end))
```

### CC-FUNC-013 — Argumentos variáveis com contrato claro

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** baixa.
- **Objetivo:** Manter previsível o significado de coleções de argumentos.
- **Justificativa:** Variádicos heterogêneos podem dificultar leitura e validação.
- **Detecção:** Posições ou tipos têm significados implícitos e pouco claros.
- **Aplicabilidade:** Quando o contrato estiver obscuro e houver alternativa idiomática.
- **Refatoração:** Explicite parâmetros fixos e use coleção tipada para valores homogêneos.
- **Exceções:** Formatação e APIs variádicas convencionais são legítimas.
- **Validação:** Teste zero, um e vários argumentos, ordem e expansão.

Exemplo próprio (antes → depois):

```text
Antes: combine(separator, ...parts) [contrato implícito]
Depois: joinParts(separator, parts) [coleção explícita]
```

### CC-FUNC-014 — Resultados explícitos em vez de mutação obscura

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar visível como a função produz resultados.
- **Justificativa:** Parâmetros de saída inesperados tornam efeitos difíceis de rastrear.
- **Detecção:** A função modifica argumento para devolver um valor não evidente.
- **Aplicabilidade:** Quando devolver resultado for equivalente e idiomático.
- **Refatoração:** Retorne o resultado ou torne a mutação explícita no nome e contrato.
- **Exceções:** Buffers, APIs nativas e mutação por referência podem ser necessários.
- **Validação:** Verifique aliasing, identidade, alocação, desempenho e consumidores.

Exemplo próprio (antes → depois):

```text
Antes: computeTotal(order, outTotal)
Depois: total = computeTotal(order)
```

### CC-FUNC-015 — Efeitos colaterais previsíveis

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** alta.
- **Objetivo:** Evitar alterações de estado não comunicadas.
- **Justificativa:** Efeitos ocultos podem criar dependência de ordem e falhas difíceis de rastrear.
- **Detecção:** Uma consulta altera cache observável, sessão, arquivo ou estado sem contrato claro.
- **Aplicabilidade:** Quando o efeito não for inerente à operação esperada.
- **Refatoração:** Separe ou explicite o efeito preservando a sequência existente.
- **Exceções:** Memoização transparente e efeitos previstos pelo contrato podem ser aceitáveis.
- **Validação:** Teste estado antes/depois, número de chamadas, concorrência e falhas.

Exemplo próprio (antes → depois):

```text
Antes: readProfile() [também registra acesso]
Depois: readProfileAndRecordAccess()
```

### CC-FUNC-016 — Separação entre consulta e ação

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Distinguir obtenção de informação de alteração de estado.
- **Justificativa:** Misturar ambas pode surpreender consumidores.
- **Detecção:** Uma operação retorna informação e altera estado de forma não evidente.
- **Aplicabilidade:** Quando a separação não comprometer atomicidade ou contrato.
- **Refatoração:** Separe consulta e comando ou explicite a operação combinada.
- **Exceções:** Pop de fila, compare-and-swap e transações atômicas justificam combinação.
- **Validação:** Confirme atomicidade, corrida, retorno e ordem de efeitos.

Exemplo próprio (antes → depois):

```text
Antes: isReady() [também muda status]
Depois: checkReadyAndUpdateStatus() [preserva ação combinada]
```

### CC-FUNC-017 — Tratamento de falhas idiomático

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que a gestão de falhas obscureça o caminho principal.
- **Justificativa:** Códigos de erro ignorados ou ramificações repetidas dificultam manutenção.
- **Detecção:** Chamadores repetem verificações de falha sem política clara.
- **Aplicabilidade:** Quando a linguagem e os contratos permitirem uma representação mais clara.
- **Refatoração:** Centralize interpretação de falhas; avalie exceções ou resultados tipados conforme linguagem.
- **Exceções:** Não substitua Result, códigos de protocolo ou APIs públicas por exceções automaticamente.
- **Validação:** Compare tipos de falha, propagação, mensagens e recuperação.

Exemplo próprio (antes → depois):

```text
Antes: status = internalCall(); [interpretar status repetidamente]
Depois: result = callWithStatusHandling() [adaptador preserva contrato externo]
```

### CC-FUNC-018 — Isolamento da recuperação de falhas

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Separar a operação principal dos detalhes de recuperação.
- **Justificativa:** Blocos extensos de recuperação dificultam identificar a intenção.
- **Detecção:** Tratamento de erro contém várias operações independentes ou detalhes técnicos.
- **Aplicabilidade:** Quando a extração preservar escopo de captura e liberação.
- **Refatoração:** Extraia recuperação coesa ou encapsule a operação protegida.
- **Exceções:** Blocos pequenos de tratamento podem ser mais claros no local.
- **Validação:** Teste exceções, finally/defer, rollback e erros durante recuperação.

Exemplo próprio (antes → depois):

```text
Antes: try: execute(); catch e: [recuperação extensa]
Depois: try: execute(); catch e: recover(e)
```

### CC-FUNC-019 — Duplicação de comportamento

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Manter uma regra compartilhada em um lugar apropriado.
- **Justificativa:** Cópias da mesma política podem divergir involuntariamente.
- **Detecção:** Trechos implementam o mesmo conceito e precisam evoluir juntos.
- **Aplicabilidade:** Quando equivalência semântica estiver demonstrada.
- **Refatoração:** Extraia operação comum com entradas e resultados claros.
- **Exceções:** Semelhança textual não implica mesma regra de negócio.
- **Validação:** Compare casos de borda e testes de cada consumidor.

Exemplo próprio (antes → depois):

```text
Antes: invoiceTax(x): x * rate; quoteTax(x): x * rate
Depois: tax(x): x * rate [somente se mesma política]
```

### CC-FUNC-020 — Fluxo de controle compreensível

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Facilitar o rastreamento das saídas e da liberação de recursos.
- **Justificativa:** Saltos e ramificações confusos dificultam verificar invariantes.
- **Detecção:** Saídas ou mudanças de fluxo tornam caminhos difíceis de seguir.
- **Aplicabilidade:** Quando simplificação reduzir complexidade sem alterar efeitos.
- **Refatoração:** Use estruturas idiomáticas, guardas e gerenciamento seguro de recursos.
- **Exceções:** Retornos antecipados claros são aceitáveis; não imponha saída única.
- **Validação:** Teste todas as saídas, limpeza, exceções e ordem.

Exemplo próprio (antes → depois):

```text
Antes: if valid: [corpo extenso]; else: return invalid
Depois: if not valid: return invalid; [corpo extenso]
```

### CC-FUNC-021 — Evolução incremental orientada por evidência

- **Referência:** capítulo 3, funções.
- **Gravidade padrão:** média.
- **Objetivo:** Melhorar funções sem perder comportamento.
- **Justificativa:** Mudanças amplas simultâneas dificultam localizar regressões.
- **Detecção:** Uma função requer diversas melhorias interdependentes e carece de validação.
- **Aplicabilidade:** Quando houver plano aprovado e linha de base suficiente.
- **Refatoração:** Divida em lotes, caracterize comportamento e valide após cada mudança.
- **Exceções:** Não crie testes ou edite código sem autorização; ausência de testes exige explicitar risco.
- **Validação:** Compare cada lote à linha de base e interrompa em regressões.

Exemplo próprio (antes → depois):

```text
Antes: [renomear, extrair e mudar assinatura simultaneamente]
Depois: [renomear]; validar; [extrair]; validar; [avaliar assinatura separadamente]
```

## Encerramento da análise

Agrupe achados relacionados em lotes pequenos. Não transforme recomendações contextuais em regras absolutas. Indique cobertura, verificações pendentes e riscos residuais. Siga o fluxo de aprovação e validação do SKILL.md.