# Regras de nomenclatura

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado no capítulo 2 (Meaningful Names) da primeira edição de *Clean Code*, Robert C. Martin, 2008. Referência bibliográfica: https://www.pearson.com/en-us/subject-catalog/p/martin-clean-code-ahandbook-ahendbook-agile-software-software-craftsmanship/P200000009044/9780136083252 . Os IDs, exemplos, gravidades e procedimentos são definidos pela Skill, não pelo autor. Não é uma reprodução do capítulo nem uma certificação de cobertura integral. Nenhum princípio de outra metodologia é exigido.

## Protocolo de aplicação

- Use em qualquer linguagem, respeitando convenções idiomáticas e instruções do projeto; os exemplos abaixo são pseudocódigo ilustrativo, não patches executáveis.
- Leia o contexto de declaração e uso, tipos, testes e contratos. Não deduza uma violação apenas pelo tamanho do nome ou por uma expressão regular.
- Registre achados com ID da regra, arquivo e linha, evidência, impacto, proposta, gravidade, risco e confiança. Se várias regras descreverem o mesmo problema, use a mais específica como principal e cite as demais como relacionadas, sem duplicar o achado.
- Gravidade padrão é ajustável conforme impacto demonstrado; risco da alteração e confiança são independentes. Sem evidência de semântica, registre dúvida, não uma correção presumida.
- Em audit, plan e validate não edite arquivos. Em refactor, apresente o plano e aguarde aprovação explícita posterior, conforme SKILL.md. Não amplie o escopo aprovado.
- Para renomeações, inspecione referências estáticas e dinâmicas, importações, exportações, reflexão, injeção de dependências, configuração, templates, persistência, serialização e consumidores externos, conforme aplicável. Prefira ferramentas de renomeação semântica já disponíveis; não faça substituição textual indiscriminada.
- Preserve contratos públicos, strings observáveis, chaves externas, nomes de campos persistidos e compatibilidade. Mudanças nesses contratos exigem autorização separada. Não altere lógica para adequar um nome.
- Valide o diff, referências, colisões, escopo, testes, lint, tipos e build pertinentes, se disponíveis e autorizados. Compare com a linha de base e registre verificações não realizadas. Pare diante de regressões ou mudanças fora do plano.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-NAME-001 | Nomes que expressem intenção | Média |
| CC-NAME-002 | Nomes compatíveis com a realidade | Média |
| CC-NAME-003 | Distinções úteis entre conceitos | Média |
| CC-NAME-004 | Nomes comunicáveis | Baixa |
| CC-NAME-005 | Nomes localizáveis | Baixa |
| CC-NAME-006 | Evitar códigos artificiais nos identificadores | Baixa |
| CC-NAME-007 | Evitar tradução mental desnecessária | Média |
| CC-NAME-008 | Nome de tipos coerente com seu papel | Baixa |
| CC-NAME-009 | Nome de operações coerente com seus efeitos | Média |
| CC-NAME-010 | Evitar humor e referências privadas | Baixa |
| CC-NAME-011 | Vocabulário consistente | Média |
| CC-NAME-012 | Evitar sobrecarga semântica do vocabulário | Média |
| CC-NAME-013 | Vocabulário técnico reconhecido | Baixa |
| CC-NAME-014 | Vocabulário do negócio | Média |
| CC-NAME-015 | Contexto suficiente | Média |
| CC-NAME-016 | Contexto sem repetição inútil | Baixa |

## Catálogo

### CC-NAME-001 — Nomes que expressem intenção

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar explícito o papel de um símbolo.
- **Justificativa:** Tornar explícito o papel de um símbolo reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Um leitor precisa rastrear atribuições ou chamadas para descobrir o significado de um nome genérico.
- **Aplicabilidade:** Quando o papel puder ser inferido com evidência do código e do domínio.
- **Refatoração:** Renomeie para descrever o conceito e, se relevante, sua unidade ou finalidade.
- **Exceções:** Índices locais, notação matemática convencional e lambdas pequenas podem ser claros.
- **Validação:** Confirme a unidade da diferença e todas as referências; não altere a expressão.

Exemplo próprio (antes → depois):

```text
Antes: d = invoice.dueDate - today
Depois: daysUntilDue = invoice.dueDate - today
```

### CC-NAME-002 — Nomes compatíveis com a realidade

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar expectativas falsas sobre tipo, conteúdo ou comportamento.
- **Justificativa:** Evitar expectativas falsas sobre tipo, conteúdo ou comportamento reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** O nome sugere coleção, estado, unidade ou efeito incompatível com o que o símbolo representa; ou dois nomes quase idênticos dificultam distinguir conceitos.
- **Aplicabilidade:** Quando a discrepância for demonstrada pela implementação ou pelo contrato.
- **Refatoração:** Escolha um nome coerente com a semântica real; não altere o tipo para justificar o nome.
- **Exceções:** Nomes externos ou históricos podem ser imutáveis; documente a restrição.
- **Validação:** Verifique que a consulta e seus consumidores continuam idênticos.

Exemplo próprio (antes → depois):

```text
Antes: activeUsers = queryAllUsers()
Depois: allUsers = queryAllUsers()
```

### CC-NAME-003 — Distinções úteis entre conceitos

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Diferenciar entidades pelo papel que desempenham.
- **Justificativa:** Diferenciar entidades pelo papel que desempenham reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Sufixos numéricos ou palavras genéricas distinguem símbolos que têm papéis diferentes sem explicá-los.
- **Aplicabilidade:** Quando os papéis forem identificáveis e relevantes ao leitor.
- **Refatoração:** Nomeie cada entidade por sua função no fluxo.
- **Exceções:** Versões de protocolo, coordenadas e índices reais podem exigir números.
- **Validação:** Confira o sentido de leitura e escrita; preserve ordem e assinatura externa.

Exemplo próprio (antes → depois):

```text
Antes: copy(source1, source2)
Depois: copy(sourceBuffer, destinationBuffer)
```

### CC-NAME-004 — Nomes comunicáveis

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Facilitar conversas e revisão de código.
- **Justificativa:** Facilitar conversas e revisão de código reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Abreviações locais ou sequências de caracteres exigem soletração ou decodificação sem benefício.
- **Aplicabilidade:** Quando um termo claro e conhecido pela equipe existir.
- **Refatoração:** Expanda abreviações obscuras de acordo com o vocabulário do projeto.
- **Exceções:** Siglas consolidadas como HTTP, URL e SQL não precisam ser expandidas.
- **Validação:** Confirme que o novo nome descreve o mesmo instante e não outra data.

Exemplo próprio (antes → depois):

```text
Antes: invCrtTs
Depois: invoiceCreatedAt
```

### CC-NAME-005 — Nomes localizáveis

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Facilitar a localização de conceitos e valores relevantes.
- **Justificativa:** Facilitar a localização de conceitos e valores relevantes reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Um literal de negócio repetido ou identificador genérico torna buscas imprecisas.
- **Aplicabilidade:** Quando o conceito tiver significado estável e a busca facilitar manutenção.
- **Refatoração:** Nomeie o valor no menor escopo adequado ou use identificador mais específico.
- **Exceções:** Literais evidentes e índices locais não exigem constantes; valores iguais podem ter significados distintos.
- **Validação:** Defina MAX_LOGIN_ATTEMPTS = 4 no escopo apropriado; preserve tipo, valor e política.

Exemplo próprio (antes → depois):

```text
Antes: if attempts >= 4: lockAccount()
Depois: if attempts >= MAX_LOGIN_ATTEMPTS: lockAccount()
```

### CC-NAME-006 — Evitar códigos artificiais nos identificadores

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Reduzir informação redundante ou acoplada à implementação.
- **Justificativa:** Reduzir informação redundante ou acoplada à implementação reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Prefixos de tipo, escopo ou implementação não acrescentam significado e podem ficar desatualizados.
- **Aplicabilidade:** Quando a linguagem e as ferramentas já comunicarem essa informação.
- **Refatoração:** Remova a codificação redundante de símbolos internos, respeitando convenções locais.
- **Exceções:** Convenções obrigatórias, interoperabilidade, nomes gerados e regras idiomáticas têm precedência.
- **Validação:** Verifique resolução de símbolos, convenções e ausência de colisões.

Exemplo próprio (antes → depois):

```text
Antes: strCustomerEmail
Depois: customerEmail
```

### CC-NAME-007 — Evitar tradução mental desnecessária

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir a necessidade de memorizar correspondências entre nomes e conceitos.
- **Justificativa:** Reduzir a necessidade de memorizar correspondências entre nomes e conceitos reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** O leitor precisa lembrar que uma letra ou código arbitrário representa uma entidade específica.
- **Aplicabilidade:** Quando o significado não for evidente no pequeno contexto de uso.
- **Refatoração:** Use o termo que identifica diretamente a entidade.
- **Exceções:** Notação de domínio reconhecida e variáveis locais triviais são aceitáveis.
- **Validação:** Confira que a coleção, iteração e chamadas são as mesmas.

Exemplo próprio (antes → depois):

```text
Antes: for r in reservations: sendReminder(r)
Depois: for reservation in reservations: sendReminder(reservation)
```

### CC-NAME-008 — Nome de tipos coerente com seu papel

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Comunicar o conceito representado por um tipo.
- **Justificativa:** Comunicar o conceito representado por um tipo reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Uma classe ou tipo tem nome vago ou que não corresponde à responsabilidade demonstrada.
- **Aplicabilidade:** Quando existir um conceito identificável mais específico.
- **Refatoração:** Prefira substantivos ou expressões nominais adequadas à linguagem e ao domínio.
- **Exceções:** Tipos de comportamento, funções como valores e convenções de frameworks podem seguir outras formas.
- **Validação:** Verifique construtores, importações, reflexão, registros de tipos e formatos persistidos.

Exemplo próprio (antes → depois):

```text
Antes: class Thing: ...  # representa uma reserva
Depois: class Reservation: ...
```

### CC-NAME-009 — Nome de operações coerente com seus efeitos

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Antecipar a ação, consulta ou resultado de uma operação.
- **Justificativa:** Antecipar a ação, consulta ou resultado de uma operação reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** O nome não permite distinguir leitura de alteração ou não representa o efeito real.
- **Aplicabilidade:** Quando a implementação e o contrato sustentarem um nome mais preciso.
- **Refatoração:** Use verbo ou expressão idiomática apropriada; preserve efeitos existentes.
- **Exceções:** Propriedades, operadores, callbacks e protocolos podem exigir nomes específicos.
- **Validação:** Confirme que a operação envia, e não apenas prepara, a fatura; preserve efeitos e retornos.

Exemplo próprio (antes → depois):

```text
Antes: process(invoice)  # envia a fatura
Depois: sendInvoice(invoice)
```

### CC-NAME-010 — Evitar humor e referências privadas

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Manter significado acessível a quem não conhece piadas ou referências internas.
- **Justificativa:** Manter significado acessível a quem não conhece piadas ou referências internas reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Apelidos e metáforas particulares não explicam a ação ou entidade.
- **Aplicabilidade:** Quando o nome depende de conhecimento social sem relevância técnica.
- **Refatoração:** Substitua por termo descritivo do comportamento.
- **Exceções:** Metáforas técnicas estabelecidas no domínio podem ser adequadas.
- **Validação:** Confirme que o nome corresponde ao efeito real, inclusive destino e condições.

Exemplo próprio (antes → depois):

```text
Antes: launchRocket()  # publica relatório
Depois: publishReport()
```

### CC-NAME-011 — Vocabulário consistente

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir a impressão de que operações equivalentes têm contratos distintos.
- **Justificativa:** Reduzir a impressão de que operações equivalentes têm contratos distintos reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Termos diferentes são usados para o mesmo conceito sem diferença demonstrável.
- **Aplicabilidade:** Quando contratos, efeitos e semântica forem efetivamente equivalentes.
- **Refatoração:** Adote o termo predominante no projeto para o conceito.
- **Exceções:** Não unifique nomes de operações que diferem em cache, rede, erros ou persistência.
- **Validação:** Compare contratos antes de padronizar; verifique consumidores e compatibilidade.

Exemplo próprio (antes → depois):

```text
Antes: orders.findById(id); invoices.lookupById(id)
Depois: orders.findById(id); invoices.findById(id)
```

### CC-NAME-012 — Evitar sobrecarga semântica do vocabulário

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Distinguir operações com significados diferentes.
- **Justificativa:** Distinguir operações com significados diferentes reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** O mesmo verbo nomeia ações substancialmente diferentes e induz suposições incorretas.
- **Aplicabilidade:** Quando a diferença de contrato puder ser explicitada.
- **Refatoração:** Escolha termos específicos para cada ação.
- **Exceções:** Polimorfismo legítimo e operadores idiomáticos podem compartilhar nomes.
- **Validação:** Confirme que credit é semanticamente correto; não altere a aritmética ou a mutação.

Exemplo próprio (antes → depois):

```text
Antes: cart.add(item); ledger.add(amount)
Depois: cart.addItem(item); ledger.credit(amount)
```

### CC-NAME-013 — Vocabulário técnico reconhecido

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Aproveitar termos técnicos precisos quando a implementação representa o conceito.
- **Justificativa:** Aproveitar termos técnicos precisos quando a implementação representa o conceito reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Nome inventado substitui termo técnico consolidado ou usa termo técnico incorretamente.
- **Aplicabilidade:** Quando o conceito técnico realmente estiver implementado.
- **Refatoração:** Use o termo conhecido sem introduzir novos padrões ou abstrações.
- **Exceções:** Não imponha jargão quando ele for menos claro para o público do módulo.
- **Validação:** Confirme que o componente é de fato um cache e preserve sua política existente.

Exemplo próprio (antes → depois):

```text
Antes: recentResultsStorage  # cache de resultados
Depois: resultCache
```

### CC-NAME-014 — Vocabulário do negócio

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Alinhar nomes à linguagem do problema resolvido.
- **Justificativa:** Alinhar nomes à linguagem do problema resolvido reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Termos genéricos ou técnicos ocultam conceitos de negócio conhecidos.
- **Aplicabilidade:** Quando houver evidência em requisitos, testes ou código do termo correto.
- **Refatoração:** Adote o vocabulário do domínio, sem alterar regras de negócio.
- **Exceções:** Não invente terminologia; registre dúvida se o significado não estiver claro.
- **Validação:** Confira que o prazo é realmente de pagamento e que a semântica temporal permanece.

Exemplo próprio (antes → depois):

```text
Antes: recordDeadline  # último dia de pagamento
Depois: paymentDueDate
```

### CC-NAME-015 — Contexto suficiente

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir interpretar nomes no contexto em que são lidos.
- **Justificativa:** Permitir interpretar nomes no contexto em que são lidos reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Um nome como status ou date é ambíguo em um escopo com múltiplas entidades.
- **Aplicabilidade:** Quando o contexto lexical ou o tipo não eliminar a ambiguidade.
- **Refatoração:** Qualifique o nome localmente; avalie agrupamento apenas se houver benefício e autorização.
- **Exceções:** Em escopo inequívoco, nomes curtos podem ser melhores.
- **Validação:** Verifique referências e preserve representação; não reorganize estruturas sem aprovação.

Exemplo próprio (antes → depois):

```text
Antes: status = shipment.status
Depois: shipmentStatus = shipment.status
```

### CC-NAME-016 — Contexto sem repetição inútil

- **Referência:** capítulo 2, nomenclatura.
- **Gravidade padrão:** baixa.
- **Objetivo:** Evitar nomes longos que repetem informação já evidente.
- **Justificativa:** Evitar nomes longos que repetem informação já evidente reduz esforço de interpretação e risco de manutenção, quando sustentado pelo contexto.
- **Detecção:** Prefixos ou qualificadores duplicam o contexto do módulo ou tipo sem desambiguar.
- **Aplicabilidade:** Quando a remoção preservar clareza nos pontos de uso.
- **Refatoração:** Simplifique o identificador no escopo em que a informação é redundante.
- **Exceções:** Namespaces, exportações e integração podem exigir qualificadores.
- **Validação:** Verifique acessos, serialização e contratos; se a propriedade for pública, não renomeie sem autorização separada.

Exemplo próprio (antes → depois):

```text
Antes: invoice.invoicePaymentDueDate
Depois: invoice.paymentDueDate
```

## Critérios de encerramento

- Cada alteração aprovada tem um achado rastreável e evidência de melhoria sem mudança intencional de comportamento.
- Não restam referências quebradas detectadas, colisões ou alterações de contratos não autorizadas.
- Achados adiados e riscos residuais são informados; testes ausentes ou não executados tornam a validação inconclusiva quando necessários.
- Não declare que todo o projeto atende a Clean Code com base apenas neste catálogo.