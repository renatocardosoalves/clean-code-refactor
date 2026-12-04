# Regras de fronteiras

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas do capítulo 8 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Referência temática: [sumário público da edição](https://www.oreilly.com/library/view/clean-code-a/9780136083238/chapter08.xhtml). Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são definições próprias da Skill.

## Protocolo de aplicação

- Aplicar em todas as linguagens e paradigmas; não impor classes, interfaces nominais ou adaptadores sem benefício. Exemplos em pseudocódigo ilustrativo.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança. Consolidar achados relacionados aos catálogos 05 e 06.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; mudanças de escopo exigem nova autorização.
- Preservar contratos públicos, serialização, identidade, mutabilidade, precisão, erros, ordem dos efeitos, autenticação, timeout, retry, cancelamento, transações e gerenciamento de recursos. Não alterar versões nem instalar dependências sem autorização específica.
- Não executar testes contra produção, enviar dados reais, realizar cobranças ou outras operações externas sem autorização. Usar ambientes isolados e dados sintéticos; distinguir mocks de testes reais da biblioteca.
- Comparar testes, build, análise estática e diff com a linha de base. Declarar limitações; não prometer equivalência sem validação.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-BOUND-001 | Restringir a superfície de APIs externas | Média |
| CC-BOUND-002 | Concentrar dependências de fornecedores | Média |
| CC-BOUND-003 | Traduzir contratos na fronteira | Média |
| CC-BOUND-004 | Explorar bibliotecas com experimentos isolados | Média |
| CC-BOUND-005 | Manter testes de aprendizado reproduzíveis | Média |
| CC-BOUND-006 | Usar testes de aprendizado na evolução de dependências | Média |
| CC-BOUND-007 | Definir interfaces para componentes ainda inexistentes | Média |
| CC-BOUND-008 | Adaptar implementações externas ao contrato do consumidor | Média |

## Catálogo

### CC-BOUND-001 — Restringir a superfície de APIs externas

- **Referência:** capítulo 8, uso de código de terceiros.
- **Gravidade padrão:** média.
- **Objetivo:** Expor somente operações necessárias ao consumidor.
- **Justificativa:** Interfaces genéricas permitem operações indevidas e espalham conhecimento do fornecedor.
- **Detecção:** Tipos externos com métodos irrelevantes atravessam módulos ou permitem mutações não previstas.
- **Aplicabilidade:** Há uma fronteira identificável e operações de domínio estáveis.
- **Refatoração:** Encapsular o recurso e delegar apenas as operações utilizadas, preservando resultados e efeitos.
- **Exceções:** Uso local simples, tipos padronizados ou contratos públicos que exigem o tipo externo.
- **Validação:** Comparar operações permitidas, identidade, mutabilidade e consumidores.

Exemplo próprio (antes → depois):

```text
Antes:
registry = vendorMap
registry.get(key)

Depois:
registry = ReadOnlyRegistry(vendorMap)
registry.find(key)
```

### CC-BOUND-002 — Concentrar dependências de fornecedores

- **Referência:** capítulo 8, fronteiras limpas.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir dispersão de detalhes externos.
- **Justificativa:** Uma mudança do fornecedor pode atingir muitos consumidores.
- **Detecção:** Chamadas específicas da mesma biblioteca aparecem em módulos de negócio independentes.
- **Aplicabilidade:** Existe comportamento comum e uma fronteira coesa.
- **Refatoração:** Mover chamadas para um adaptador pequeno, mantendo configurações e delegação.
- **Exceções:** Frameworks que exigem integração direta ou abstração sem benefício demonstrável.
- **Validação:** Comparar chamadas, argumentos, configuração, ordem e efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
billing: sdk.send(payload)
shipping: sdk.send(payload)

Depois:
billing: gateway.send(payload)
shipping: gateway.send(payload)
gateway.send(payload): return sdk.send(payload)
```

### CC-BOUND-003 — Traduzir contratos na fronteira

- **Referência:** capítulo 8, fronteiras limpas.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que representações externas contaminem conceitos internos.
- **Justificativa:** A representação do fornecedor pode mudar independentemente do domínio.
- **Detecção:** Campos, códigos ou tipos específicos do fornecedor são interpretados repetidamente no núcleo.
- **Aplicabilidade:** O mapeamento é conhecido e não altera o contrato público.
- **Refatoração:** Centralizar conversão no adaptador; preservar valores ausentes, precisão e erros.
- **Exceções:** DTOs de integração explícitos e tipos comuns sem acoplamento relevante.
- **Validação:** Testar mapeamento, campos opcionais, valores desconhecidos e round-trip quando aplicável.

Exemplo próprio (antes → depois):

```text
Antes:
total = response.amount_minor / 100

Depois:
total = paymentAdapter.totalInMajorUnits(response)
paymentAdapter.totalInMajorUnits(r): return r.amount_minor / 100
```

### CC-BOUND-004 — Explorar bibliotecas com experimentos isolados

- **Referência:** capítulo 8, exploração de fronteiras.
- **Gravidade padrão:** média.
- **Objetivo:** Confirmar o comportamento real da dependência antes de integrá-la.
- **Justificativa:** Suposições sobre APIs podem causar erros de integração.
- **Detecção:** Comportamento desconhecido é inferido apenas por nome de método ou exemplo genérico.
- **Aplicabilidade:** Há ambiente local seguro e versão identificável.
- **Refatoração:** Criar experimento mínimo aprovado com dados sintéticos e registrar o comportamento observado.
- **Exceções:** Não executar operações externas reais, nem instalar dependências sem autorização.
- **Validação:** Registrar versão, entradas, saídas e limites do experimento.

Exemplo próprio (antes → depois):

```text
Antes:
assume parser accepts empty input

Depois:
test: observe parser.parse("") on installed version
```

### CC-BOUND-005 — Manter testes de aprendizado reproduzíveis

- **Referência:** capítulo 8, testes de aprendizado.
- **Gravidade padrão:** média.
- **Objetivo:** Transformar descobertas relevantes em testes automatizados.
- **Justificativa:** Conhecimento verificável reduz dependência de memória e documentação incompleta.
- **Detecção:** Experimentos descartados ou contratos assumidos sem testes.
- **Aplicabilidade:** Comportamento relevante pode ser isolado de forma determinística.
- **Refatoração:** Adicionar teste focalizado após aprovação, usando a biblioteca real em ambiente seguro.
- **Exceções:** Serviços pagos ou externos sem sandbox; registrar limitação e usar alternativas claramente identificadas.
- **Validação:** Executar repetidamente e confirmar que o teste falha quando a expectativa é violada.

Exemplo próprio (antes → depois):

```text
Antes:
manual check: encoder preserves unicode

Depois:
test: assert decode(encode("ação")) == "ação"
```

### CC-BOUND-006 — Usar testes de aprendizado na evolução de dependências

- **Referência:** capítulo 8, benefício dos testes de aprendizado.
- **Gravidade padrão:** média.
- **Objetivo:** Detectar incompatibilidades quando versões mudam.
- **Justificativa:** Testes de contrato documentam expectativas reais do consumidor.
- **Detecção:** Atualizações são avaliadas apenas pelo build ou por mocks.
- **Aplicabilidade:** Existem versões instaladas e ambiente de comparação autorizado.
- **Refatoração:** Executar testes focados na versão atual e na candidata somente se a atualização for autorizada.
- **Exceções:** Não atualizar pacotes como parte de uma refatoração sem aprovação específica.
- **Validação:** Comparar resultados, falhas e versões; não declarar compatibilidade sem evidência.

Exemplo próprio (antes → depois):

```text
Antes:
upgrade checklist: build

Depois:
upgrade checklist: build; run boundary learning tests
```

### CC-BOUND-007 — Definir interfaces para componentes ainda inexistentes

- **Referência:** capítulo 8, uso de código ainda inexistente.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir desenvolvimento sem adivinhar detalhes de uma integração futura.
- **Justificativa:** Um contrato orientado ao consumidor evita dependência prematura de uma API desconhecida.
- **Detecção:** Código de negócio assume métodos ou formatos de um fornecedor ainda não definido.
- **Aplicabilidade:** Necessidade funcional já conhecida e contrato mínimo acordado.
- **Refatoração:** Definir interface mínima interna e implementação simulada explicitamente identificada para testes.
- **Exceções:** Não criar integração fictícia em produção nem definir requisitos de negócio sem autorização.
- **Validação:** Verificar contrato com testes de consumidor; declarar integração real pendente.

Exemplo próprio (antes → depois):

```text
Antes:
checkout: futureVendor.captureV3(order)

Depois:
checkout: paymentPort.capture(order)
test: paymentPort = FakePaymentPort()
```

### CC-BOUND-008 — Adaptar implementações externas ao contrato do consumidor

- **Referência:** capítulo 8, uso de código ainda inexistente e fronteiras limpas.
- **Gravidade padrão:** média.
- **Objetivo:** Conectar a implementação real sem espalhar mudanças pelo núcleo.
- **Justificativa:** Adaptadores permitem evolução independente das interfaces.
- **Detecção:** A integração exige alterações repetidas em consumidores para acomodar detalhes externos.
- **Aplicabilidade:** Contrato interno existente e implementação real conhecida.
- **Refatoração:** Implementar adaptador aprovado que converta parâmetros e resultados sem mudar semântica.
- **Exceções:** Não mascarar incompatibilidades; solicitar decisão quando o fornecedor não suporta o contrato.
- **Validação:** Executar testes do consumidor e integração real segura, verificando erros e efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
checkout: vendor.capture(order.id, order.total)

Depois:
checkout: paymentPort.capture(order)
adapter.capture(order): return vendor.capture(order.id, order.total)
```

## Critérios de encerramento

Confirmar que as fronteiras estão mais claras sem aumentar complexidade desnecessariamente. Relatar contratos preservados, testes executados, versões efetivamente verificadas e riscos residuais. Se o comportamento externo não puder ser verificado, registrar a limitação e não declarar a refatoração validada.