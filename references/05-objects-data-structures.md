# Regras de objetos e estruturas de dados

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas gerais do capítulo 6 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Referência: https://www.oreilly.com/library/view/clean-code-a/9780136083238/chapter06.xhtml . Sumário público consultado; não houve cotejo integral. IDs, gravidades, critérios, exemplos e proteções são decisões próprias da Skill, não transcrição do livro.

## Protocolo de aplicação

- Aplicar em qualquer linguagem e paradigma; os exemplos próprios são pseudocódigo ilustrativo, não patches executáveis. Confirmar equivalência antes de propor alterações.
- Distinguir objetos comportamentais, registros transparentes, DTOs, tipos algébricos e modelos de persistência pelo papel real, não pela sintaxe. Não impor orientação a objetos.
- Registrar ID, arquivo e linha, evidência, impacto, proposta, gravidade, risco e confiança. Consolidar achados sobrepostos; consultar `02-functions.md` e, quando disponíveis, os catálogos de classes e fronteiras.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior. Mudança de escopo exige nova autorização.
- Preservar contratos públicos, esquemas serializados, identidade, igualdade, mutabilidade observável, ordem de efeitos, erros e comportamento assíncrono. Não alterar invariantes ou corrigir regras de negócio silenciosamente.
- Inspecionar consumidores, reflexão, ORM, callbacks, carregamento preguiçoso, transações e concorrência. Não instalar dependências nem introduzir camadas sem necessidade demonstrada.
- Revisar diff e comparar testes, build e análise estática com a linha de base. Quando faltarem evidências ou testes, declarar incerteza; não afirmar equivalência não verificada. Preservar alterações do usuário.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-OBJ-001 | Abstração orientada ao domínio | Média |
| CC-OBJ-002 | Encapsulamento efetivo | Média |
| CC-OBJ-003 | Escolha consciente entre objeto e estrutura de dados | Média |
| CC-OBJ-004 | Evitar comportamento disperso sobre objetos | Média |
| CC-OBJ-005 | Dependência de colaboradores diretos | Média |
| CC-OBJ-006 | Evitar cadeias com acoplamento estrutural | Média |
| CC-OBJ-007 | Ocultação de estrutura por operações | Média |
| CC-OBJ-008 | Evitar híbridos sem propósito definido | Média |
| CC-OBJ-009 | DTOs com contrato de dados explícito | Média |
| CC-OBJ-010 | Separação de regras de negócio em Active Records | Média |

## Catálogo

### CC-OBJ-001 — Abstração orientada ao domínio

- **Referência:** capítulo 6, abstração de dados.
- **Gravidade padrão:** média.
- **Objetivo:** Expor conceitos úteis em vez de detalhes físicos.
- **Justificativa:** Consumidores deixam de depender de unidades e representação internas.
- **Detecção:** Chamadores repetem conversões da representação interna para obter um conceito de negócio.
- **Aplicabilidade:** A representação pode ser ocultada sem alterar contratos ou precisão.
- **Refatoração:** Introduzir operação que expresse o conceito, migrando consumidores internos aprovados.
- **Exceções:** Formatos de intercâmbio e estruturas declarativas podem exigir representação explícita.
- **Validação:** Comparar unidades, arredondamento, limites e resultados.

Exemplo próprio (antes → depois):

```text
Antes:
remaining = storage.totalBytes - storage.usedBytes

Depois:
remaining = storage.availableBytes()
```

### CC-OBJ-002 — Encapsulamento efetivo

- **Referência:** capítulo 6, abstração de dados.
- **Gravidade padrão:** média.
- **Objetivo:** Proteger detalhes internos e invariantes.
- **Justificativa:** Acesso irrestrito cria dependência da representação.
- **Detecção:** Getters retornam coleções mutáveis internas ou setters permitem estados inválidos.
- **Aplicabilidade:** O tipo representa comportamento e há evidência de exposição indevida.
- **Refatoração:** Oferecer operações com intenção clara; preservar contrato ou pedir autorização específica para alterá-lo.
- **Exceções:** DTOs e registros deliberadamente transparentes não são automaticamente defeituosos.
- **Validação:** Verificar aliasing, identidade, mutabilidade e invariantes.

Exemplo próprio (antes → depois):

```text
Antes:
cart.items.append(product)

Depois:
cart.addProduct(product)
```

### CC-OBJ-003 — Escolha consciente entre objeto e estrutura de dados

- **Referência:** capítulo 6, antissimetria.
- **Gravidade padrão:** média.
- **Objetivo:** Adequar a representação ao padrão de evolução do código.
- **Justificativa:** Mudanças frequentes em operações ou variantes têm custos diferentes.
- **Detecção:** Novas variantes ou operações exigem alterações repetidas e dispersas.
- **Aplicabilidade:** Há histórico ou evidência concreta de manutenção problemática.
- **Refatoração:** Comparar funções sobre dados com encapsulamento de comportamento; escolher a menor mudança útil.
- **Exceções:** Não converter automaticamente registros, tipos algébricos ou funções em classes.
- **Validação:** Comparar variantes suportadas, operações e contratos.

Exemplo próprio (antes → depois):

```text
Antes:
// Cada novo tipo exige editar vários despachantes
fee = feeByType(parcel)

Depois:
// Quando variantes crescem e operações permanecem estáveis
fee = parcel.deliveryFee()
```

### CC-OBJ-004 — Evitar comportamento disperso sobre objetos

- **Referência:** capítulo 6, antissimetria.
- **Gravidade padrão:** média.
- **Objetivo:** Manter decisões próximas do estado que governam.
- **Justificativa:** Regras espalhadas podem divergir.
- **Detecção:** Chamadores reproduzem a mesma decisão baseada em estado interno de um objeto.
- **Aplicabilidade:** A decisão pertence ao objeto e não a uma política externa independente.
- **Refatoração:** Extrair comportamento comum para a abstração proprietária.
- **Exceções:** Políticas que combinam múltiplas entidades podem pertencer a serviço ou função de domínio.
- **Validação:** Comparar decisões, efeitos e casos extremos.

Exemplo próprio (antes → depois):

```text
Antes:
if subscription.status == ACTIVE and subscription.expiresAt > now: grantAccess()

Depois:
if subscription.permitsAccessAt(now): grantAccess()
```

### CC-OBJ-005 — Dependência de colaboradores diretos

- **Referência:** capítulo 6, Lei de Deméter.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir conhecimento da topologia interna de objetos.
- **Justificativa:** Alterações em colaboradores transitivos não deveriam afetar chamadores sem necessidade.
- **Detecção:** Operação acessa colaboradores internos retornados por outro objeto para executar comportamento.
- **Aplicabilidade:** A cadeia atravessa abstrações comportamentais, não apenas dados transparentes.
- **Refatoração:** Solicitar uma operação ao colaborador direto que represente a intenção.
- **Exceções:** Interfaces fluentes, pipelines e navegação de DTOs não são violações automáticas.
- **Validação:** Verificar chamadas, efeitos, ordem e tratamento de falhas.

Exemplo próprio (antes → depois):

```text
Antes:
shipment.carrier().dispatcher().schedule(shipmentId)

Depois:
shipment.scheduleDispatch()
```

### CC-OBJ-006 — Evitar cadeias com acoplamento estrutural

- **Referência:** capítulo 6, Lei de Deméter e cadeias de chamadas.
- **Gravidade padrão:** média.
- **Objetivo:** Eliminar dependência desnecessária de caminhos internos.
- **Justificativa:** Quebrar cadeia em variáveis não elimina o acoplamento.
- **Detecção:** O consumidor conhece vários níveis de objetos e suas relações privadas.
- **Aplicabilidade:** O caminho é incidental e o proprietário pode oferecer uma operação significativa.
- **Refatoração:** Encapsular o caminho no responsável adequado sem criar delegações vazias indiscriminadas.
- **Exceções:** Consultas sobre árvore de dados, builders e APIs fluentes podem ser legítimas.
- **Validação:** Testar caminhos ausentes, avaliação preguiçosa e efeitos.

Exemplo próprio (antes → depois):

```text
Antes:
manager = workspace.currentProject().permissions()
allowed = manager.canPublish(user)

Depois:
allowed = workspace.canPublishCurrentProject(user)
```

### CC-OBJ-007 — Ocultação de estrutura por operações

- **Referência:** capítulo 6, ocultação de estrutura.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar pedir detalhes internos quando basta solicitar uma ação.
- **Justificativa:** Uma operação explícita reduz conhecimento de implementação.
- **Detecção:** Chamador obtém recurso interno apenas para executar tarefa pertencente ao proprietário.
- **Aplicabilidade:** Há operação coesa que preserva o resultado e a propriedade do recurso.
- **Refatoração:** Delegar a tarefa à abstração responsável, mantendo ciclo de vida e erros.
- **Exceções:** Não ocultar recursos cuja manipulação explícita seja parte do contrato.
- **Validação:** Conferir aquisição, liberação, falhas e efeitos observáveis.

Exemplo próprio (antes → depois):

```text
Antes:
stream = archive.internalWriter()
stream.write(entry)

Depois:
archive.writeEntry(entry)
```

### CC-OBJ-008 — Evitar híbridos sem propósito definido

- **Referência:** capítulo 6, estruturas híbridas.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar misturar acesso irrestrito a dados com comportamento que depende de invariantes.
- **Justificativa:** A mistura permite contornar regras e aumenta acoplamento.
- **Detecção:** Objeto oferece operações validadas e simultaneamente permite editar diretamente os mesmos dados.
- **Aplicabilidade:** O acesso alternativo viola ou enfraquece invariantes demonstráveis.
- **Refatoração:** Definir papel do tipo e separar representação de comportamento quando útil.
- **Exceções:** Tipos idiomáticos com dados e métodos não são necessariamente híbridos problemáticos.
- **Validação:** Testar invariantes, consumidores e compatibilidade.

Exemplo próprio (antes → depois):

```text
Antes:
account.balance = account.balance - amount

Depois:
account.withdraw(amount)
```

### CC-OBJ-009 — DTOs com contrato de dados explícito

- **Referência:** capítulo 6, DTOs.
- **Gravidade padrão:** média.
- **Objetivo:** Manter tipos de transferência adequados ao intercâmbio.
- **Justificativa:** Contratos previsíveis reduzem dependências de comportamento interno.
- **Detecção:** DTO executa decisões de negócio ou exige serviços para transportar dados.
- **Aplicabilidade:** O tipo existe para transferência e a decisão não é validação estrutural do contrato.
- **Refatoração:** Mover decisões de negócio ao responsável; preservar esquema e validação de fronteira.
- **Exceções:** Conversão simples, validação estrutural e métodos gerados podem ser legítimos.
- **Validação:** Comparar JSON, campos opcionais, defaults e versões.

Exemplo próprio (antes → depois):

```text
Antes:
requestDto.approveOrderUsingInventory()

Depois:
orderService.approve(requestDto.orderId)
```

### CC-OBJ-010 — Separação de regras de negócio em Active Records

- **Referência:** capítulo 6, Active Record.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que detalhes de persistência dominem decisões de negócio complexas.
- **Justificativa:** Separar papéis quando necessário facilita evolução e testes.
- **Detecção:** Registro persistente acumula decisões complexas dependentes de infraestrutura e estado de domínio.
- **Aplicabilidade:** Há evidência de acoplamento prejudicial; a separação é compatível com o framework.
- **Refatoração:** Extrair comportamento coeso para função ou objeto de domínio, mantendo persistência e transação.
- **Exceções:** CRUD simples e callbacks necessários ao ORM podem permanecer; não exigir arquitetura nova.
- **Validação:** Testar transações, callbacks, consultas, identidade e concorrência.

Exemplo próprio (antes → depois):

```text
Antes:
orderRow.approveWithComplexEligibilityRules()

Depois:
decision = eligibility.evaluate(orderRow.toDomainData())
orderRow.applyDecision(decision)
```

## Validação do catálogo

Antes de concluir um lote, confirmar contratos e consumidores afetados, testar invariantes e casos extremos, comparar efeitos e revisar o diff. Se houver mudança de esquema, API, política de domínio ou semântica de persistência, interromper e solicitar autorização específica. Não declarar segurança apenas pela ausência de erros de compilação.