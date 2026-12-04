# Regras de tratamento de erros

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas gerais do capítulo 7 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são decisões próprias da Skill, não transcrição do livro.

## Protocolo de aplicação

- Aplicar em qualquer linguagem, respeitando exceções, Result, Option, códigos de retorno e outros mecanismos idiomáticos. Exemplos são pseudocódigo ilustrativo, não patches executáveis.
- Registrar ID, arquivo e linha, evidência, impacto, proposta, gravidade, risco e confiança. Consolidar sobreposições com `02-functions.md` e consultar o catálogo de fronteiras quando disponível.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; mudança de escopo exige nova autorização.
- Preservar tipos e códigos de erro, mensagens contratuais, causas, status HTTP, ordem de efeitos, cancelamento, deadlines, política de retry, transações, liberação de recursos e semântica assíncrona. Não engolir erros, ampliar capturas ou introduzir fallback silencioso. Não corrigir defeitos funcionais sem autorização específica.
- Não registrar segredos ou dados pessoais indevidos, nem alterar observabilidade contratual. Não instalar dependências sem autorização.
- Comparar testes de sucesso e falha, build, análise estática e diff com a linha de base. Simular falhas apenas em ambientes seguros. Preservar alterações do usuário; declarar limitações e não afirmar equivalência não verificada.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-ERR-001 | Tratamento explícito de falhas | Média |
| CC-ERR-002 | Definição antecipada dos caminhos de falha | Média |
| CC-ERR-003 | Isolamento do tratamento de falhas | Média |
| CC-ERR-004 | Propagação sem acoplamento desnecessário | Média |
| CC-ERR-005 | Contexto útil nas falhas | Média |
| CC-ERR-006 | Tipos de falha orientados ao consumidor | Média |
| CC-ERR-007 | Isolamento de falhas de dependências externas | Média |
| CC-ERR-008 | Fluxo normal sem falhas artificiais | Média |
| CC-ERR-009 | Retornos ausentes com contrato claro | Média |
| CC-ERR-010 | Argumentos ausentes tratados na fronteira | Média |

## Catálogo

### CC-ERR-001 — Tratamento explícito de falhas

- **Referência:** capítulo 7, mecanismos de erro.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que falhas sejam ignoradas ou confundidas com resultados válidos.
- **Justificativa:** A propagação explícita separa sucesso de falha.
- **Detecção:** Retornos de erro descartados ou códigos mágicos interpretados de forma inconsistente.
- **Aplicabilidade:** A linguagem oferece mecanismo apropriado e o contrato pode ser preservado.
- **Refatoração:** Usar exceção, Result ou retorno de erro idiomático; adaptar consumidores internos aprovados.
- **Exceções:** Códigos de erro exigidos por ABI, protocolos ou convenções idiomáticas.
- **Validação:** Comparar resultados, tipos de erro e propagação em todos os caminhos.

Exemplo próprio (antes → depois):

```text
Antes:
save(record) // erro retornado e ignorado

Depois:
result = save(record)
if result.failed: return result.error
```

### CC-ERR-002 — Definição antecipada dos caminhos de falha

- **Referência:** capítulo 7, estrutura de tratamento e testes.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar explícitos os caminhos excepcionais antes de reorganizar a operação.
- **Justificativa:** A caracterização de falhas reduz regressões durante a refatoração.
- **Detecção:** Fluxo de sucesso extenso sem testes para falhas previsíveis.
- **Aplicabilidade:** Há falhas observáveis que podem ser reproduzidas com segurança.
- **Refatoração:** Caracterizar o comportamento existente e organizar o tratamento em torno do limite de recuperação.
- **Exceções:** Não inventar recuperação nem alterar política de falhas sem autorização.
- **Validação:** Simular falhas de cada etapa e verificar efeitos já realizados.

Exemplo próprio (antes → depois):

```text
Antes:
test: successfulReadReturnsRecord()

Depois:
test: successfulReadReturnsRecord()
test: failedReadPropagatesExistingError()
```

### CC-ERR-003 — Isolamento do tratamento de falhas

- **Referência:** capítulo 7, estrutura de tratamento.
- **Gravidade padrão:** média.
- **Objetivo:** Manter o fluxo principal legível sem esconder a recuperação.
- **Justificativa:** Separar a operação da política de recuperação facilita compreender ambas.
- **Detecção:** Blocos de tratamento extensos misturam recuperação, diagnóstico e trabalho normal.
- **Aplicabilidade:** A extração preserva escopo, recursos e limites de captura.
- **Refatoração:** Extrair recuperação coesa mantendo ordem e tipo de erro.
- **Exceções:** Blocos pequenos e claros não precisam ser extraídos.
- **Validação:** Verificar quais falhas são capturadas, limpeza e ordem dos efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
try: load()
catch ReadError e: log(e); notify(e); return fallback()

Depois:
try: load()
catch ReadError e: return recoverRead(e)
// recoverRead mantém log, notify e fallback na mesma ordem
```

### CC-ERR-004 — Propagação sem acoplamento desnecessário

- **Referência:** capítulo 7, exceções verificadas.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar espalhar detalhes de falhas internas por camadas não responsáveis.
- **Justificativa:** Detalhes de implementação não devem criar dependências evitáveis.
- **Detecção:** Camadas intermediárias conhecem erros de infraestrutura sem tratá-los.
- **Aplicabilidade:** Existe fronteira interna adequada e a compatibilidade pode ser mantida.
- **Refatoração:** Traduzir falhas na fronteira apropriada e preservar causa; adaptar apenas consumidores autorizados.
- **Exceções:** Exceções verificadas e tipos explícitos podem ser contratos úteis; não os remover mecanicamente.
- **Validação:** Verificar hierarquia, causa, assinaturas e comportamento dos consumidores.

Exemplo próprio (antes → depois):

```text
Antes:
service -> repository -> driver-specific failure exposed everywhere

Depois:
service -> repository boundary -> existing domain-facing failure with cause
```

### CC-ERR-005 — Contexto útil nas falhas

- **Referência:** capítulo 7, contexto das exceções.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir diagnóstico sem expor informações indevidas.
- **Justificativa:** A operação e a causa tornam a falha investigável.
- **Detecção:** Mensagens genéricas em diagnóstico interno sem operação ou causa identificável.
- **Aplicabilidade:** O contexto é conhecido e permitido pela política de dados.
- **Refatoração:** Acrescentar contexto seguro no diagnóstico interno, mantendo causa e contrato público.
- **Exceções:** Mensagens públicas estáveis, privacidade e restrições de segurança.
- **Validação:** Verificar causa, mensagens contratuais e ausência de segredos.

Exemplo próprio (antes → depois):

```text
Antes:
internalLog("failed")

Depois:
internalLog("invoice read failed", safeCorrelationId, cause)
```

### CC-ERR-006 — Tipos de falha orientados ao consumidor

- **Referência:** capítulo 7, classificação pelo tratamento.
- **Gravidade padrão:** média.
- **Objetivo:** Representar falhas segundo as ações possíveis do consumidor.
- **Justificativa:** Taxonomias excessivas obrigam chamadores a duplicar recuperação.
- **Detecção:** Vários tipos internos recebem exatamente a mesma recuperação em consumidores internos.
- **Aplicabilidade:** A equivalência das políticas está comprovada e não há distinção contratual necessária.
- **Refatoração:** Consolidar a recuperação ou mapear tipos na fronteira sem perder a causa.
- **Exceções:** Tipos distintos necessários para retry, autorização, status ou diagnóstico.
- **Validação:** Comparar respostas, recuperação e causas para cada tipo original.

Exemplo próprio (antes → depois):

```text
Antes:
catch DiskReadError e: recover(e)
catch RemoteReadError e: recover(e)

Depois:
catch DiskReadError or RemoteReadError e: recover(e)
```

### CC-ERR-007 — Isolamento de falhas de dependências externas

- **Referência:** capítulo 7, classificação de exceções externas.
- **Gravidade padrão:** média.
- **Objetivo:** Conter conhecimento de erros de bibliotecas em fronteiras coesas.
- **Justificativa:** Consumidores ficam menos dependentes da implementação externa.
- **Detecção:** Múltiplos consumidores repetem tradução de erros da mesma biblioteca.
- **Aplicabilidade:** Existe política de tradução equivalente e estável.
- **Refatoração:** Centralizar a tradução em adaptador existente ou mínimo, mantendo metadados relevantes.
- **Exceções:** Integrações diretas simples ou contratos que exigem tipos externos.
- **Validação:** Testar mapeamentos, causa, códigos, cancelamento e falhas desconhecidas.

Exemplo próprio (antes → depois):

```text
Antes:
each caller: catch VendorTimeout -> existing TimeoutFailure

Depois:
adapter: catch VendorTimeout -> existing TimeoutFailure
callers use adapter
```

### CC-ERR-008 — Fluxo normal sem falhas artificiais

- **Referência:** capítulo 7, fluxo normal e caso especial.
- **Gravidade padrão:** média.
- **Objetivo:** Distinguir ausência esperada de falha real.
- **Justificativa:** Casos válidos do domínio não devem tornar o caminho normal obscuro.
- **Detecção:** Consumidores internos usam exceções para representar ausência prevista e repetem a mesma decisão.
- **Aplicabilidade:** O caso é comprovadamente normal e a mudança preserva todos os resultados observáveis.
- **Refatoração:** Representar ausência com valor opcional ou caso especial, mantendo adaptadores contratuais necessários.
- **Exceções:** Ausência que representa corrupção, falha de autorização ou indisponibilidade.
- **Validação:** Testar presença, ausência e falhas reais separadamente.

Exemplo próprio (antes → depois):

```text
Antes:
try: fee = optionalFee()
catch NoFeeConfigured: fee = 0

Depois:
fee = optionalFeeOrZero() // apenas ausência configurada; outras falhas propagam
```

### CC-ERR-009 — Retornos ausentes com contrato claro

- **Referência:** capítulo 7, retorno de null.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar ausência ambígua que exige verificações dispersas.
- **Justificativa:** Um contrato explícito distingue vazio, inexistente e erro.
- **Detecção:** Retorno nulo sem significado documentado ou consumidores repetem verificações inconsistentes.
- **Aplicabilidade:** Semântica da ausência conhecida e consumidores identificados.
- **Refatoração:** Usar opção, coleção vazia ou caso especial somente quando semanticamente equivalente; preservar APIs públicas.
- **Exceções:** Null contratual, interoperabilidade ou distinção necessária entre vazio e ausente.
- **Validação:** Testar ausência, vazio, valores válidos, serialização e falhas.

Exemplo próprio (antes → depois):

```text
Antes:
internalFindTags() // null significa comprovadamente nenhuma tag
for tag in (internalFindTags() or []): visit(tag)

Depois:
for tag in internalFindTagsOrEmpty(): visit(tag) // uma chamada; retorna vazio apenas para ausência equivalente
```

### CC-ERR-010 — Argumentos ausentes tratados na fronteira

- **Referência:** capítulo 7, passagem de null.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que ausência inválida percorra operações sem contrato definido.
- **Justificativa:** Precondições claras reduzem verificações repetidas e falhas indiretas.
- **Detecção:** Funções internas recebem null indevido e repetem a mesma validação.
- **Aplicabilidade:** A política atual de rejeição é conhecida e pode ser preservada.
- **Refatoração:** Concentrar validação equivalente no limite apropriado; usar tipos não anuláveis quando compatíveis.
- **Exceções:** Parâmetros opcionais, interoperabilidade e protocolos que aceitam null.
- **Validação:** Verificar tipo, mensagem e momento observável da falha, além dos casos válidos.

Exemplo próprio (antes → depois):

```text
Antes:
if value is null: raise ExistingError
process(value)

Depois:
requireExistingValue(value) // mesma verificação e erro
process(value)
```