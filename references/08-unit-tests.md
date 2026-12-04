# Regras de testes unitários

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas do capítulo 9 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são definições próprias da Skill.

## Protocolo de aplicação

- Aplicar em todas as linguagens e paradigmas, respeitando frameworks existentes. Exemplos em pseudocódigo ilustrativo.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança; não duplicar achados dos catálogos de funções, comentários e fronteiras.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; mudanças de escopo exigem nova autorização, inclusive alterações de testes.
- Antes de editar, identificar comandos de teste existentes e registrar a linha de base. Não instalar dependências, executar contra produção, atualizar snapshots automaticamente ou alterar configurações sem autorização específica.
- Nunca remover, desativar ou enfraquecer asserções para obter sucesso. Preservar cenários, limites, efeitos e contratos; corrigir expectativas somente com autorização específica e evidência do contrato correto.
- Distinguir testes unitários, integração e ponta a ponta; não declarar cobertura ou equivalência sem evidência. Se houver falhas preexistentes, testes ausentes ou execução indisponível, registrar a limitação.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-TEST-001 | Ciclo de TDD em passos pequenos | Média |
| CC-TEST-002 | Manter testes legíveis e sustentáveis | Média |
| CC-TEST-003 | Expressar cenário e resultado esperado | Média |
| CC-TEST-004 | Vocabulário de domínio nos testes | Média |
| CC-TEST-005 | Simplicidade adequada ao ambiente de testes | Baixa |
| CC-TEST-006 | Asserções com finalidade coesa | Média |
| CC-TEST-007 | Um conceito por teste | Média |
| CC-TEST-008 | Testes rápidos | Média |
| CC-TEST-009 | Testes independentes | Alta |
| CC-TEST-010 | Testes reproduzíveis | Alta |
| CC-TEST-011 | Testes autovalidáveis | Média |
| CC-TEST-012 | Testes no momento apropriado | Média |

## Catálogo

### CC-TEST-001 — Ciclo de TDD em passos pequenos

- **Referência:** capítulo 9, três leis do TDD.
- **Gravidade padrão:** média.
- **Objetivo:** Orientar novas mudanças por testes que demonstrem a necessidade da implementação.
- **Justificativa:** Passos pequenos reduzem a distância entre intenção e feedback.
- **Detecção:** Implementação nova sem teste correspondente, ou lotes extensos de mudanças antes de verificar resultados.
- **Aplicabilidade:** Novas funcionalidades ou correções autorizadas; em refatoração de legado, usar testes de caracterização antes de editar.
- **Refatoração:** Propor um teste mínimo que falhe pelo motivo esperado, implementar somente o necessário e refatorar com testes verdes.
- **Exceções:** Não inventar histórico de TDD nem alterar produção para fabricar uma falha; limitações de infraestrutura devem ser registradas.
- **Validação:** Registrar falha esperada quando aplicável, sucesso posterior e execução da suíte relevante.

Exemplo próprio (antes → depois):

```text
Antes:
Implementar toda a regra de desconto; testar ao final.

Depois:
Teste: desconto de pedido elegível; confirmar falha; implementar o mínimo; confirmar sucesso; refatorar.
```

### CC-TEST-002 — Manter testes legíveis e sustentáveis

- **Referência:** capítulo 9, manutenção de testes limpos.
- **Gravidade padrão:** média.
- **Objetivo:** Tratar testes como código mantido ao longo da vida do projeto.
- **Justificativa:** Testes difíceis de compreender perdem valor como rede de segurança.
- **Detecção:** Duplicação incidental, fixtures opacas ou alterações repetidas causadas por detalhes irrelevantes.
- **Aplicabilidade:** Há testes mantidos pela equipe e uma melhoria concreta de clareza.
- **Refatoração:** Simplificar preparação e nomes, mantendo entradas, observações e abrangência.
- **Exceções:** Duplicação que deixa casos independentes explícitos pode ser preferível a abstrações obscuras.
- **Validação:** Comparar casos, asserções, dados e resultados antes e depois.

Exemplo próprio (antes → depois):

```text
Antes:
test: montar manualmente uma configuração extensa para verificar o total

Depois:
test: order = orderWithItems(2, 10); assert total(order) == 20
```

### CC-TEST-003 — Expressar cenário e resultado esperado

- **Referência:** capítulo 9, legibilidade.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar cada teste compreensível sem rastrear detalhes irrelevantes.
- **Justificativa:** A leitura deve revelar condição, ação e expectativa.
- **Detecção:** Nomes genéricos, valores mágicos ou preparação misturada com verificações.
- **Aplicabilidade:** A reorganização não altera sequência observável.
- **Refatoração:** Nomear cenário e organizar preparação, ação e verificação em blocos claros.
- **Exceções:** Testes simples podem dispensar blocos ou comentários formais.
- **Validação:** Confirmar mesma execução e expectativas, inclusive limites e efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
test1: a = make(3); assert f(a) == 6

Depois:
test: doublesQuantity; quantity = 3; result = double(quantity); assert result == 6
```

### CC-TEST-004 — Vocabulário de domínio nos testes

- **Referência:** capítulo 9, linguagem específica de domínio.
- **Gravidade padrão:** média.
- **Objetivo:** Expressar operações de teste em termos próximos do comportamento verificado.
- **Justificativa:** Auxiliares pequenos ocultam detalhes mecânicos sem esconder intenção.
- **Detecção:** Cenários repetem configuração técnica extensa ou protocolos sem relação com o objetivo.
- **Aplicabilidade:** Há um padrão recorrente e semântica estável.
- **Refatoração:** Extrair auxiliares ou builders locais com nomes de domínio e parâmetros explícitos.
- **Exceções:** Evitar DSL complexa, dependências novas e valores padrão que ocultem condições relevantes.
- **Validação:** Verificar que os auxiliares produzem os mesmos dados e efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
test: request = buildRawRequest(...); response = invoke(request); assert response.status == 401

Depois:
test: response = requestWithoutCredentials(); assert response.status == 401
```

### CC-TEST-005 — Simplicidade adequada ao ambiente de testes

- **Referência:** capítulo 9, padrão duplo.
- **Gravidade padrão:** baixa.
- **Objetivo:** Priorizar clareza do teste sem exigir otimizações próprias da produção.
- **Justificativa:** Código de teste possui restrições diferentes, mas continua sujeito à correção e segurança.
- **Detecção:** Otimizações prematuras ou estruturas complexas dificultam a leitura de cenários pequenos.
- **Aplicabilidade:** O custo de execução e memória permanece aceitável.
- **Refatoração:** Preferir construções simples e explícitas, medir impacto quando relevante.
- **Exceções:** Testes de desempenho, grandes volumes ou recursos limitados exigem eficiência.
- **Validação:** Confirmar resultados, consumo aceitável e ausência de novos efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
Construir uma estrutura compactada complexa para três entradas fixas.

Depois:
Usar uma coleção literal com as mesmas três entradas.
```

### CC-TEST-006 — Asserções com finalidade coesa

- **Referência:** capítulo 9, uma asserção por teste.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar verificações independentes que dificultem localizar uma falha.
- **Justificativa:** Expectativas coesas tornam o diagnóstico mais direto.
- **Detecção:** Um teste reúne asserções sobre resultados sem relação ou com preparações diferentes.
- **Aplicabilidade:** As verificações podem ser separadas sem perder uma invariante conjunta.
- **Refatoração:** Separar casos independentes ou usar comparação composta legível quando as propriedades formam um contrato único.
- **Exceções:** Múltiplas asserções são legítimas para um único resultado ou invariante.
- **Validação:** Conferir que nenhuma expectativa foi eliminada ou enfraquecida.

Exemplo próprio (antes → depois):

```text
Antes:
test: assert invoice.total == 20; assert user.canLogin == true

Depois:
test invoiceTotal: assert invoice.total == 20
test loginPermission: assert user.canLogin == true
```

### CC-TEST-007 — Um conceito por teste

- **Referência:** capítulo 9, um conceito por teste.
- **Gravidade padrão:** média.
- **Objetivo:** Isolar um comportamento ou cenário por caso.
- **Justificativa:** Falhas devem apontar para uma responsabilidade identificável.
- **Detecção:** Um teste percorre vários cenários independentes com mudanças de estado entre eles.
- **Aplicabilidade:** Cenários podem ser reproduzidos isoladamente.
- **Refatoração:** Separar casos ou parametrizar entradas equivalentes mantendo nomes diagnósticos.
- **Exceções:** Um fluxo integrado ou uma transição composta pode constituir um único conceito.
- **Validação:** Verificar cobertura de todos os cenários e independência das preparações.

Exemplo próprio (antes → depois):

```text
Antes:
test: verificar desconto elegível, cancelamento e exportação no mesmo caso

Depois:
test descontoElegivel; test cancelamento; test exportacao
```

### CC-TEST-008 — Testes rápidos

- **Referência:** capítulo 9, F.I.R.S.T. — Fast.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir feedback frequente para testes unitários.
- **Justificativa:** Execuções lentas desencorajam a verificação contínua.
- **Detecção:** Espera artificial, rede real ou inicialização pesada em testes de lógica isolada.
- **Aplicabilidade:** O recurso externo não é o objeto do teste.
- **Refatoração:** Isolar a dependência com mecanismos já disponíveis e remover esperas desnecessárias.
- **Exceções:** Testes de integração e desempenho podem exigir recursos reais; não substituir sua finalidade por mocks.
- **Validação:** Medir tempo comparável e preservar as verificações; manter cobertura de integração relevante.

Exemplo próprio (antes → depois):

```text
Antes:
test cálculo: iniciar servidor remoto e consultar taxa fixa

Depois:
test cálculo: fornecer taxa fixa por colaborador controlado
```

### CC-TEST-009 — Testes independentes

- **Referência:** capítulo 9, F.I.R.S.T. — Independent.
- **Gravidade padrão:** alta.
- **Objetivo:** Eliminar dependência da ordem e do estado produzido por outros testes.
- **Justificativa:** Casos dependentes provocam falhas em cascata e dificultam execução isolada.
- **Detecção:** Um teste só passa depois de outro ou modifica estado compartilhado sem restauração.
- **Aplicabilidade:** O cenário admite preparação e limpeza próprias.
- **Refatoração:** Criar estado por teste e restaurar recursos; evitar ordenar a suíte como correção.
- **Exceções:** Etapas de um cenário integrado podem permanecer juntas em um único caso.
- **Validação:** Executar individualmente e em ordens variadas quando suportado.

Exemplo próprio (antes → depois):

```text
Antes:
test A cria cliente global; test B usa o cliente criado

Depois:
test A cria seu cliente; test B cria seu próprio cliente
```

### CC-TEST-010 — Testes reproduzíveis

- **Referência:** capítulo 9, F.I.R.S.T. — Repeatable.
- **Gravidade padrão:** alta.
- **Objetivo:** Obter resultados consistentes sob condições equivalentes.
- **Justificativa:** Dependências ambientais não controladas produzem falhas intermitentes.
- **Detecção:** Uso de relógio real, aleatoriedade sem controle, locale implícito ou rede instável.
- **Aplicabilidade:** A variabilidade não é o comportamento que se pretende verificar.
- **Refatoração:** Controlar relógio, sementes, ambiente e dados sem mascarar condições relevantes.
- **Exceções:** Testes probabilísticos ou de concorrência podem requerer variação registrada e repetição.
- **Validação:** Repetir em condições isoladas; registrar sementes e ambientes quando relevantes.

Exemplo próprio (antes → depois):

```text
Antes:
test: assert expiresTomorrow(currentTime())

Depois:
test: clock = fixedClock(date); assert expiresTomorrow(clock.now())
```

### CC-TEST-011 — Testes autovalidáveis

- **Referência:** capítulo 9, F.I.R.S.T. — Self-Validating.
- **Gravidade padrão:** média.
- **Objetivo:** Produzir sucesso ou falha automaticamente.
- **Justificativa:** Inspeção humana de logs não oferece feedback confiável e repetível.
- **Detecção:** Teste imprime valores ou gera arquivos sem comparar resultados esperados.
- **Aplicabilidade:** Existe expectativa objetiva verificável.
- **Refatoração:** Adicionar asserções autorizadas baseadas em contrato conhecido, não no resultado observado arbitrariamente.
- **Exceções:** Avaliações exploratórias manuais não devem ser classificadas como testes unitários automatizados.
- **Validação:** Confirmar que resultado incorreto causa falha e resultado correto passa.

Exemplo próprio (antes → depois):

```text
Antes:
test: print(calculateTotal(order))

Depois:
test: assert calculateTotal(order) == expectedTotal
```

### CC-TEST-012 — Testes no momento apropriado

- **Referência:** capítulo 9, F.I.R.S.T. — Timely.
- **Gravidade padrão:** média.
- **Objetivo:** Criar testes antes ou junto da mudança que necessita proteção.
- **Justificativa:** Testes tardios podem perpetuar implementações difíceis de verificar.
- **Detecção:** Mudanças sem proteção relevante ou testes adicionados apenas depois de regressões.
- **Aplicabilidade:** Há mudança autorizada ou risco demonstrável no legado.
- **Refatoração:** Propor testes de caracterização antes da refatoração; para nova funcionalidade autorizada, definir expectativa antes da implementação.
- **Exceções:** Não inferir cronologia a partir do código isolado; registrar evidência insuficiente.
- **Validação:** Registrar sequência de verificações e resultados de referência e posteriores.

Exemplo próprio (antes → depois):

```text
Antes:
Refatorar cálculo legado sem verificar o resultado existente.

Depois:
Caracterizar entradas representativas e limites; executar; refatorar após aprovação; executar novamente.
```

## Critérios de encerramento

Comparar resultados antes e depois, incluindo falhas preexistentes, quantidade de casos executados, asserções e cenários relevantes. Revisar o diff para detectar exclusões, skips, alterações de expectativas e mudanças fora do plano. Reportar comandos, resultados e limitações; não afirmar que a refatoração foi validada quando os testes necessários não puderam ser executados.