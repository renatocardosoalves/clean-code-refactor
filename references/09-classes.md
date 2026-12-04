# Regras de classes

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas do capítulo 10 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Não houve cotejo integral do capítulo. IDs, gravidades, critérios e exemplos são definições próprias da Skill. A responsabilidade única e o isolamento de mudanças são tratados apenas no contexto deste capítulo, sem expandir a base para um catálogo independente de SOLID.

## Protocolo de aplicação

- Aplicar a todas as linguagens, respeitando classes, módulos, tipos e paradigmas existentes; não impor orientação a objetos. Exemplos em pseudocódigo ilustrativo, não executável.
- Registrar ID, arquivo, linha, evidência, impacto, proposta, gravidade, risco e confiança; consolidar sobreposições com funções, objetos, fronteiras e sistemas.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior; mudanças de escopo exigem nova autorização.
- Não impor limites universais de linhas, métodos ou campos; usar evidências de responsabilidades, coesão e acoplamento.
- Preservar contratos públicos, identidade, estado, invariantes, visibilidade necessária, inicialização, serialização, reflexão, ORM, injeção de dependências e comportamento concorrente. Não alterar arquitetura ou dependências sem autorização específica.
- Registrar linha de base de testes e build, aplicar mudanças incrementais e repetir verificações relevantes. Não enfraquecer testes nem afirmar equivalência sem evidência. Registrar limitações.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-CLASS-001 | Organização previsível da classe | Baixa |
| CC-CLASS-002 | Encapsulamento de detalhes internos | Média |
| CC-CLASS-003 | Tamanho orientado por responsabilidades | Média |
| CC-CLASS-004 | Responsabilidade única | Média |
| CC-CLASS-005 | Coesão entre estado e operações | Média |
| CC-CLASS-006 | Extração de classes a partir da perda de coesão | Média |
| CC-CLASS-007 | Organização para mudanças localizadas | Média |
| CC-CLASS-008 | Isolamento de dependências voláteis | Média |

## Catálogo

### CC-CLASS-001 — Organização previsível da classe

- **Referência:** capítulo 10, organização de classes.
- **Gravidade padrão:** baixa.
- **Objetivo:** Facilitar a localização de membros e operações.
- **Justificativa:** Uma ordem reconhecível reduz o esforço de leitura.
- **Detecção:** Campos e métodos aparecem dispersos sem relação com seu papel.
- **Aplicabilidade:** Classes com convenções existentes ou organização que dificulta a leitura.
- **Refatoração:** Agrupar membros relacionados e seguir a ordem idiomática do projeto, preservando inicialização.
- **Exceções:** Ordem exigida por framework, compilador, serialização ou geração de código.
- **Validação:** Comparar ordem de inicialização, metadados, testes e build.

Exemplo próprio (antes → depois):

```text
Antes:
class Report { print(); field title; format(); }

Depois:
class Report { field title; print(); format(); }
```

### CC-CLASS-002 — Encapsulamento de detalhes internos

- **Referência:** capítulo 10, encapsulamento.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir exposição de detalhes que não pertencem ao contrato público.
- **Justificativa:** Consumidores de detalhes internos restringem a evolução da implementação.
- **Detecção:** Membros públicos sem necessidade demonstrada ou visibilidade ampliada apenas por conveniência.
- **Aplicabilidade:** Classes com comportamento e consumidores identificáveis.
- **Refatoração:** Mapear referências e restringir visibilidade quando seguro; testar pela interface comportamental.
- **Exceções:** DTOs, pontos de extensão, reflexão, frameworks e contratos públicos legítimos.
- **Validação:** Verificar consumidores, reflexão, injeção, compilação e testes.

Exemplo próprio (antes → depois):

```text
Antes:
public calculateInternalFee() // usado apenas internamente

Depois:
private calculateInternalFee() // após confirmar referências
```

### CC-CLASS-003 — Tamanho orientado por responsabilidades

- **Referência:** capítulo 10, classes pequenas.
- **Gravidade padrão:** média.
- **Objetivo:** Manter a classe compreensível por sua finalidade, não por contagem de linhas.
- **Justificativa:** Responsabilidades independentes ampliam o impacto de mudanças.
- **Detecção:** Descrição da classe exige enumerar tarefas independentes; grupos de métodos evoluem por motivos distintos.
- **Aplicabilidade:** Classes com responsabilidades separáveis e evidência de dificuldade de manutenção.
- **Refatoração:** Identificar grupos coesos, extrair um por vez e manter a interface original quando necessário.
- **Exceções:** Classes extensas mas coesas; código gerado; estruturas de dados legítimas.
- **Validação:** Comparar contratos, estado, efeitos, testes e dependências.

Exemplo próprio (antes → depois):

```text
Antes:
class OrderService { calculateTotal(); renderReceipt(); }

Depois:
class OrderService { calculateTotal(); }
class ReceiptRenderer { renderReceipt(); }
```

### CC-CLASS-004 — Responsabilidade única

- **Referência:** capítulo 10, princípio da responsabilidade única.
- **Gravidade padrão:** média.
- **Objetivo:** Concentrar motivos relacionados de mudança em uma unidade.
- **Justificativa:** Mudanças de interesses independentes não devem afetar desnecessariamente a mesma classe.
- **Detecção:** Regras de cálculo e detalhes de apresentação, por exemplo, mudam independentemente na mesma classe.
- **Aplicabilidade:** Existem motivos distintos de mudança sustentados pelo código ou histórico disponível.
- **Refatoração:** Separar responsabilidades por contratos coesos, sem alterar o comportamento ou introduzir camadas sem necessidade.
- **Exceções:** Coordenação de operações relacionadas é responsabilidade legítima; não dividir mecanicamente por método.
- **Validação:** Executar testes de cada responsabilidade e dos fluxos que as coordenam.

Exemplo próprio (antes → depois):

```text
Antes:
class Invoice { total(); exportPdf(); }

Depois:
class Invoice { total(); }
class InvoicePdfExporter { export(invoice); }
```

### CC-CLASS-005 — Coesão entre estado e operações

- **Referência:** capítulo 10, coesão.
- **Gravidade padrão:** média.
- **Objetivo:** Manter juntos os dados e operações que colaboram para a mesma finalidade.
- **Justificativa:** Grupos independentes de estado indicam possíveis fronteiras naturais.
- **Detecção:** Subconjuntos de métodos usam campos completamente distintos e possuem objetivos independentes.
- **Aplicabilidade:** Classes com estado e grupos de comportamento identificáveis.
- **Refatoração:** Mapear uso dos campos, extrair grupos independentes quando vantajoso e preservar invariantes.
- **Exceções:** Métodos auxiliares, operações sem estado e campos opcionais podem ser legítimos.
- **Validação:** Verificar invariantes, identidade, mutabilidade, ciclo de vida e testes.

Exemplo próprio (antes → depois):

```text
Antes:
class Dashboard { theme; balance; changeTheme(); debit(); }

Depois:
class Appearance { theme; changeTheme(); }
class Account { balance; debit(); }
```

### CC-CLASS-006 — Extração de classes a partir da perda de coesão

- **Referência:** capítulo 10, manutenção da coesão e classes menores.
- **Gravidade padrão:** média.
- **Objetivo:** Evitar que extrações de métodos criem estado compartilhado artificial.
- **Justificativa:** Uma extração bem delimitada pode eliminar dependências implícitas entre métodos.
- **Detecção:** Campos temporários de instância usados apenas para transmitir dados entre etapas de uma operação.
- **Aplicabilidade:** Estado temporário ou grupo de operações com ciclo de vida próprio.
- **Refatoração:** Preferir parâmetros ou dados locais; extrair colaborador coeso quando a complexidade justificar.
- **Exceções:** Estado compartilhado intencional, caches e protocolos de execução com ciclo de vida definido.
- **Validação:** Verificar concorrência, reentrância, ordem, identidade e resultados.

Exemplo próprio (antes → depois):

```text
Antes:
class Parser { temporaryTokens; parse(); consumeTokens(); }

Depois:
class Parser { parse(input) { tokens = tokenize(input); return consume(tokens); } }
```

### CC-CLASS-007 — Organização para mudanças localizadas

- **Referência:** capítulo 10, organização para mudanças.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir alterações em código estável quando novos comportamentos são adicionados.
- **Justificativa:** Fronteiras adequadas limitam a propagação de mudanças.
- **Detecção:** Cada nova variante exige editar várias partes não relacionadas de uma classe.
- **Aplicabilidade:** Variações recorrentes e comprovadas, com comportamento que pode ser separado.
- **Refatoração:** Extrair operações ou variantes coesas, mantendo contratos e evitando abstração especulativa.
- **Exceções:** Conjunto fechado de variantes com dispatch simples e idiomático; ausência de benefício concreto.
- **Validação:** Testar todas as variantes existentes e comparar pontos de alteração e dependências.

Exemplo próprio (antes → depois):

```text
Antes:
class Formatter { format(data, kind) { dispatch(kind, data); } }

Depois:
class CsvFormatter { format(data); }
class JsonFormatter { format(data); }
// manter fachada existente se necessária
```

### CC-CLASS-008 — Isolamento de dependências voláteis

- **Referência:** capítulo 10, isolamento de mudanças.
- **Gravidade padrão:** média.
- **Objetivo:** Proteger regras estáveis de detalhes externos sujeitos a mudança.
- **Justificativa:** Contratos definidos pelas necessidades do consumidor reduzem dependência de implementações.
- **Detecção:** Classe de domínio depende diretamente de detalhes instáveis de fornecedor ou infraestrutura.
- **Aplicabilidade:** Dependência volátil com custo de mudança ou dificuldade de teste demonstrável.
- **Refatoração:** Introduzir fronteira mínima ou usar mecanismo idiomático existente; preservar comportamento da implementação real.
- **Exceções:** Dependência estável, abstração sem benefício ou contrato já isolado; não criar interface para cada classe.
- **Validação:** Testar contrato, integração real, erros e configuração de composição.

Exemplo próprio (antes → depois):

```text
Antes:
class Billing { total() { return vendorSdk.fetchRate() * amount; } }

Depois:
class Billing { rateSource; total() { return rateSource.rate() * amount; } }
// adaptador mantém a chamada original
```