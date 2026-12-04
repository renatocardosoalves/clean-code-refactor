# Regras de sistemas

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas do capítulo 11 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são definições próprias da Skill. Não constitui um catálogo independente de arquitetura, SOLID ou padrões de projeto.

## Protocolo de aplicação

- Aplicar a todas as linguagens e paradigmas, respeitando mecanismos idiomáticos de composição. Exemplos em pseudocódigo ilustrativo, não executável.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança; consolidar sobreposições com classes, fronteiras e tratamento de erros.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; mudanças de escopo exigem nova autorização.
- Não impor contêineres de DI, proxies, aspectos, DSLs, microserviços ou frameworks. Não instalar dependências nem alterar arquitetura, implantação ou configuração sem autorização específica.
- Preservar contratos, regras de negócio, escopos, identidade, inicialização, encerramento, transações, autorização, ordem de efeitos e comportamento concorrente.
- Registrar linha de base de testes e build, aplicar mudanças incrementais e repetir verificações relevantes. Não enfraquecer testes nem afirmar equivalência sem evidência. Registrar limitações.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-SYS-001 | Separar construção de utilização | Média |
| CC-SYS-002 | Centralizar a composição inicial | Média |
| CC-SYS-003 | Delegar criação dinâmica a fábricas | Média |
| CC-SYS-004 | Fornecer dependências explicitamente | Média |
| CC-SYS-005 | Evoluir a arquitetura conforme necessidades reais | Média |
| CC-SYS-006 | Isolar preocupações transversais | Média |
| CC-SYS-007 | Usar mecanismos de interposição com transparência | Média |
| CC-SYS-008 | Validar a arquitetura por meio de testes | Média |
| CC-SYS-009 | Adiar decisões irreversíveis até haver evidência | Média |
| CC-SYS-010 | Adotar padrões somente quando agregam valor | Baixa |
| CC-SYS-011 | Expressar a linguagem do domínio na composição | Baixa |

## Catálogo

### CC-SYS-001 — Separar construção de utilização

- **Referência:** capítulo 11, Separação entre construção e uso.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que operações de negócio decidam como construir seus colaboradores.
- **Justificativa:** A configuração misturada ao uso dificulta substituição e testes.
- **Detecção:** Criação repetida de dependências concretas dentro de operações de negócio.
- **Aplicabilidade:** Quando a construção depende de configuração ou infraestrutura e pode ser deslocada sem alterar seu ciclo de vida.
- **Refatoração:** Mover a composição para um ponto apropriado e fornecer as dependências aos consumidores.
- **Exceções:** Objetos de valor locais, criação intrínseca à operação e inicialização preguiçosa necessária.
- **Validação:** Verificar identidade, ciclo de vida, ordem de inicialização e resultados.

Exemplo próprio (antes → depois):

```text
Antes:
service = new Service(new Repository(config)); service.run() dentro de cada chamada

Depois:
service.run() com service composto no ponto de entrada, preservando o ciclo de vida
```

### CC-SYS-002 — Centralizar a composição inicial

- **Referência:** capítulo 11, Separação no ponto de entrada.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar explícita a montagem inicial do sistema.
- **Justificativa:** Um ponto de composição identificável reduz a dispersão de decisões de infraestrutura.
- **Detecção:** Módulos independentes repetem a configuração dos mesmos serviços.
- **Aplicabilidade:** Quando existe um ponto de entrada ou mecanismo de composição equivalente.
- **Refatoração:** Concentrar a montagem por contexto de execução e manter consumidores independentes da configuração.
- **Exceções:** Plugins, aplicações distribuídas e múltiplos pontos de entrada legítimos.
- **Validação:** Conferir configuração por ambiente, inicialização, encerramento e escopos.

Exemplo próprio (antes → depois):

```text
Antes:
orders cria client(config); billing cria client(config)

Depois:
bootstrap fornece clients configurados a orders e billing, mantendo os escopos originais
```

### CC-SYS-003 — Delegar criação dinâmica a fábricas

- **Referência:** capítulo 11, Fábricas.
- **Gravidade padrão:** média.
- **Objetivo:** Separar decisões de construção variável da lógica consumidora.
- **Justificativa:** A criação condicional dispersa acopla consumidores a detalhes de implementação.
- **Detecção:** Seleção repetida de implementações concretas conforme configuração ou contexto.
- **Aplicabilidade:** Quando a seleção é uma responsabilidade independente e repetida.
- **Refatoração:** Extrair uma fábrica com contrato explícito e preservar o momento e os parâmetros de criação.
- **Exceções:** Construções simples, locais ou idiomáticas sem complexidade relevante.
- **Validação:** Testar cada alternativa, entradas inválidas e frequência de criação.

Exemplo próprio (antes → depois):

```text
Antes:
if format == PDF: new PdfWriter(); else: new CsvWriter() repetido em consumidores

Depois:
writer = writerFactory.create(format)
```

### CC-SYS-004 — Fornecer dependências explicitamente

- **Referência:** capítulo 11, Injeção de dependência.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar dependências ocultas e decisões de configuração nos consumidores.
- **Justificativa:** Dependências explícitas facilitam compreensão e substituição controlada.
- **Detecção:** Serviços consultam registradores globais ou instanciam colaboradores configuráveis internamente.
- **Aplicabilidade:** Quando o colaborador pode ser fornecido por parâmetro, construtor ou mecanismo idiomático.
- **Refatoração:** Expor a dependência necessária e compor externamente sem introduzir contêiner obrigatório.
- **Exceções:** Serviços de plataforma inevitáveis e dependências locais estáveis.
- **Validação:** Verificar escopos, identidade, configuração e testes de integração.

Exemplo próprio (antes → depois):

```text
Antes:
class Report { run() { globalRegistry.get("store").load(); } }

Depois:
class Report { constructor(store); run() { store.load(); } }
```

### CC-SYS-005 — Evoluir a arquitetura conforme necessidades reais

- **Referência:** capítulo 11, Escalabilidade e crescimento.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir evolução incremental sem antecipar complexidade não demonstrada.
- **Justificativa:** Decisões especulativas tornam mudanças presentes mais caras.
- **Detecção:** Camadas ou mecanismos de distribuição sem consumidor, requisito ou benefício verificável.
- **Aplicabilidade:** Quando existe evidência de complexidade dispensável ou uma necessidade concreta de evolução.
- **Refatoração:** Simplificar ou criar pontos de extensão mínimos, em etapas reversíveis e aprovadas.
- **Exceções:** Requisitos comprovados de capacidade, segurança, conformidade ou disponibilidade.
- **Validação:** Comparar contratos, capacidade relevante, configuração e implantação.

Exemplo próprio (antes → depois):

```text
Antes:
pipeline local com três camadas de roteamento sem alternativas

Depois:
pipeline local direto, mantendo o contrato de entrada e saída
```

### CC-SYS-006 — Isolar preocupações transversais

- **Referência:** capítulo 11, Preocupações transversais.
- **Gravidade padrão:** média.
- **Objetivo:** Separar políticas repetidas de infraestrutura da operação principal quando isso melhora clareza.
- **Justificativa:** Mistura de transações, autorização ou instrumentação pode obscurecer a intenção.
- **Detecção:** Mesma política técnica aparece em várias operações com semântica equivalente.
- **Aplicabilidade:** Quando a política possui contrato estável e pode ser aplicada de modo explícito.
- **Refatoração:** Extrair mecanismo compartilhado ou usar recurso existente do framework, preservando a ordem.
- **Exceções:** Políticas distintas, requisitos de auditoria específicos ou abstração que oculte efeitos críticos.
- **Validação:** Testar autorização, falhas, ordem, transações e observabilidade.

Exemplo próprio (antes → depois):

```text
Antes:
begin(); execute(); commit(); catch: rollback() repetido

Depois:
transaction.run(execute), com política equivalente
```

### CC-SYS-007 — Usar mecanismos de interposição com transparência

- **Referência:** capítulo 11, Proxies e mecanismos de aspectos.
- **Gravidade padrão:** média.
- **Objetivo:** Manter previsível a aplicação de comportamento transversal.
- **Justificativa:** Interposição opaca pode esconder efeitos, falhas e dependências.
- **Detecção:** Proxies, interceptadores ou aspectos cuja ordem ou alcance não é identificável.
- **Aplicabilidade:** Quando mecanismos de interposição já existem ou há necessidade demonstrada de consolidar políticas.
- **Refatoração:** Explicitar configuração, limites e ordem; escolher o recurso menos complexo adequado ao projeto.
- **Exceções:** Instrumentação gerenciada e mecanismos obrigatórios do framework.
- **Validação:** Testar chamadas diretas e interceptadas, exceções, identidade e ordem de políticas.

Exemplo próprio (antes → depois):

```text
Antes:
handlers com interceptadores implícitos e ordem indefinida

Depois:
handlers com cadeia de interceptadores configurada e ordem documentada
```

### CC-SYS-008 — Validar a arquitetura por meio de testes

- **Referência:** capítulo 11, Arquitetura orientada por testes.
- **Gravidade padrão:** média.
- **Objetivo:** Permitir verificar decisões de composição e evolução do sistema.
- **Justificativa:** Dependências inseparáveis dificultam testes e tornam mudanças arriscadas.
- **Detecção:** Não é possível exercitar uma operação sem iniciar infraestrutura não relacionada.
- **Aplicabilidade:** Quando o isolamento pode ser introduzido sem modificar contratos.
- **Refatoração:** Criar pontos de composição testáveis e propor testes de integração para as fronteiras reais.
- **Exceções:** Testes de ponta a ponta necessários e dependências intrínsecas à operação.
- **Validação:** Executar testes isolados e de integração; não substituir evidência real por mocks.

Exemplo próprio (antes → depois):

```text
Antes:
runReport() exige iniciar servidor e banco mesmo para testar cálculo

Depois:
calculateReport(data) testável isoladamente; integração verifica runReport()
```

### CC-SYS-009 — Adiar decisões irreversíveis até haver evidência

- **Referência:** capítulo 11, Otimização das decisões.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar comprometer o sistema prematuramente com escolhas difíceis de reverter.
- **Justificativa:** Decisões com evidência insuficiente podem aumentar retrabalho.
- **Detecção:** Dependência ou arquitetura escolhida antes de requisitos relevantes serem conhecidos, com custo observável.
- **Aplicabilidade:** Quando adiar a decisão não compromete entrega, segurança ou contratos.
- **Refatoração:** Preservar alternativas por meio de limites simples e registrar a decisão pendente.
- **Exceções:** Decisões necessárias para conformidade, operação ou entrega atual.
- **Validação:** Verificar se a solução atual satisfaz os requisitos e se a mudança é reversível.

Exemplo próprio (antes → depois):

```text
Antes:
módulos importam diretamente fornecedor ainda não selecionado

Depois:
módulos usam contrato existente; seleção do fornecedor fica na composição
```

### CC-SYS-010 — Adotar padrões somente quando agregam valor

- **Referência:** capítulo 11, Uso criterioso de padrões e padrões de mercado.
- **Gravidade padrão:** baixa.
- **Objetivo:** Evitar complexidade introduzida apenas por adesão a uma tecnologia ou padrão.
- **Justificativa:** A adequação ao problema importa mais que a popularidade da solução.
- **Detecção:** Camadas ou frameworks obrigatórios sem justificativa vinculada ao projeto.
- **Aplicabilidade:** Quando a simplificação tem benefício concreto e preserva requisitos.
- **Refatoração:** Avaliar alternativas e propor a menor mudança que resolva o problema.
- **Exceções:** Padrões exigidos por interoperabilidade, equipe ou regulação.
- **Validação:** Conferir compatibilidade, requisitos operacionais e custo de manutenção.

Exemplo próprio (antes → depois):

```text
Antes:
adaptador repassa chamadas sem transformação nem necessidade de isolamento

Depois:
consumidor usa contrato estável diretamente, se não houver benefício do adaptador
```

### CC-SYS-011 — Expressar a linguagem do domínio na composição

- **Referência:** capítulo 11, Linguagens específicas de domínio.
- **Gravidade padrão:** baixa.
- **Objetivo:** Tornar políticas e montagem compreensíveis para quem mantém o sistema.
- **Justificativa:** Vocabulário adequado reduz tradução mental entre intenção e implementação.
- **Detecção:** Configuração ou composição usa códigos técnicos opacos para conceitos conhecidos.
- **Aplicabilidade:** Quando nomes ou abstrações simples podem comunicar a política sem nova tecnologia.
- **Refatoração:** Usar vocabulário consistente e abstrações pequenas; não criar DSL sem benefício demonstrado.
- **Exceções:** Formatos padronizados, protocolos externos e configurações geradas.
- **Validação:** Comparar interpretação, valores padrão, mensagens de erro e contratos de configuração.

Exemplo próprio (antes → depois):

```text
Antes:
policy(mode=2, limit=3)

Depois:
policy(retryMode=TRANSIENT_ONLY, maxAttempts=3), se os valores forem equivalentes
```