# Regras de formatação

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Catálogo operacional próprio inspirado nos temas gerais do capítulo 5 da primeira edição de *Clean Code*, Robert C. Martin, 2008. Referência: https://www.oreilly.com/library/view/clean-code-a/9780136083238/chapter05.xhtml . Sumário público consultado; não houve cotejo integral. IDs, gravidades, critérios, exemplos e proteções são decisões próprias da Skill, não transcrição do livro.

## Protocolo de aplicação

- Aplicar em qualquer linguagem, respeitando gramática, formatter e convenções verificáveis. Exemplos próprios em pseudocódigo ou sintaxe ilustrativa; não são patches executáveis.
- Registrar ID, arquivo e linha, evidência, impacto, proposta, gravidade, risco e confiança. Não duplicar achados de nomes, funções ou comentários.
- Não impor limites universais de linhas, colunas, espaços ou tamanho de arquivos. Não relatar gosto pessoal como defeito.
- Em audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano em mensagem posterior, inclusive para mudanças exclusivamente visuais; mudança de escopo exige nova autorização.
- Verificar whitespace semântico, strings multilinha, templates, macros, diretivas, ordem de imports, inicialização, registro e arquivos gerados. Não reordenar código automaticamente.
- Usar ferramentas existentes em modo de verificação somente quando seguro ou autorizado; não instalar dependências nem alterar configuração. Não executar formatter de escrita fora do lote aprovado.
- Comparar com linha de base, revisar diff e executar testes pertinentes. Comparar tokens ou AST quando possível, sem tratar essa comparação como prova universal de equivalência. Preservar alterações do usuário; separar mudanças cosméticas de mudanças estruturais.

## Índice de regras

| ID | Regra | Gravidade padrão |
|---|---|---|
| CC-FMT-001 | Organização orientada à leitura | Média |
| CC-FMT-002 | Extensão vertical administrável | Média |
| CC-FMT-003 | Visão geral antes dos detalhes | Baixa |
| CC-FMT-004 | Separação visual entre conceitos | Baixa |
| CC-FMT-005 | Densidade de operações relacionadas | Baixa |
| CC-FMT-006 | Declarações próximas do uso | Média |
| CC-FMT-007 | Localização previsível de membros | Baixa |
| CC-FMT-008 | Proximidade de operações dependentes | Média |
| CC-FMT-009 | Agrupamento por afinidade conceitual | Baixa |
| CC-FMT-010 | Largura de linha confortável | Baixa |
| CC-FMT-011 | Espaçamento horizontal semântico | Baixa |
| CC-FMT-012 | Alinhamento sem preenchimento frágil | Baixa |
| CC-FMT-013 | Indentação coerente com a estrutura | Média |
| CC-FMT-014 | Blocos compactos sem ocultar estrutura | Baixa |
| CC-FMT-015 | Consistência com convenções da equipe | Média |

## Catálogo

### CC-FMT-001 — Organização orientada à leitura

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Tornar a estrutura visual útil para compreender o módulo.
- **Justificativa:** Uma apresentação previsível reduz o esforço de navegação.
- **Detecção:** Fluxos importantes ficam difíceis de localizar por causa da organização visual.
- **Aplicabilidade:** Quando a dificuldade é demonstrável e não apenas preferência estética.
- **Refatoração:** Reorganizar separadores e quebras de linha no trecho afetado.
- **Exceções:** Não misturar reorganização visual com mudanças arquiteturais.
- **Validação:** Revisar diff e executar verificações aplicáveis.

Exemplo próprio (antes → depois):

```text
Antes:
prepare(); validate(); persist();

Depois:
prepare();
validate();
persist();
```

### CC-FMT-002 — Extensão vertical administrável

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Facilitar a navegação em arquivos extensos.
- **Justificativa:** A extensão pode dificultar localizar responsabilidades.
- **Detecção:** Arquivo reúne blocos pouco relacionados e exige navegação excessiva.
- **Aplicabilidade:** Quando há evidência de baixa coesão ou dificuldade de leitura.
- **Refatoração:** Propor separação coesa em lote próprio, verificando dependências e contratos.
- **Exceções:** Arquivos gerados, tabelas declarativas ou módulos coesos podem ser extensos; não impor limite universal.
- **Validação:** Verificar imports, exports, inicialização e testes.

Exemplo próprio (antes → depois):

```text
Antes:
module billing: [invoice logic, unrelated export logic]

Depois:
module billing: [invoice logic]
module export: [export logic]
```

### CC-FMT-003 — Visão geral antes dos detalhes

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Permitir localizar a finalidade antes dos detalhes internos.
- **Justificativa:** Uma ordem previsível auxilia a leitura.
- **Detecção:** Ponto de entrada fica oculto entre auxiliares sem ordem justificável.
- **Aplicabilidade:** Quando a linguagem permite reorganização sem alterar resolução ou inicialização.
- **Refatoração:** Posicionar interface ou operação principal antes dos auxiliares pertinentes.
- **Exceções:** Preservar ordem exigida por linguagem, macros ou inicialização.
- **Validação:** Conferir resolução, inicialização e testes.

Exemplo próprio (antes → depois):

```text
Antes:
function normalize(): ...
function importOrders(): normalize()

Depois:
function importOrders(): normalize()
function normalize(): ...
```

### CC-FMT-004 — Separação visual entre conceitos

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Distinguir grupos de operações relacionados.
- **Justificativa:** Espaço vertical evidencia transições de propósito.
- **Detecção:** Blocos independentes estão justapostos sem separação.
- **Aplicabilidade:** Quando a separação ajuda a identificar fases.
- **Refatoração:** Inserir linha em branco na transição sem alterar tokens semânticos.
- **Exceções:** Não inserir separadores onde a gramática ou convenção proíbe.
- **Validação:** Conferir parser e formatter.

Exemplo próprio (antes → depois):

```text
Antes:
order = load()
validate(order)
receipt = issue(order)
send(receipt)

Depois:
order = load()
validate(order)

receipt = issue(order)
send(receipt)
```

### CC-FMT-005 — Densidade de operações relacionadas

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Manter próximas as instruções que compõem uma unidade lógica.
- **Justificativa:** Lacunas excessivas escondem relações.
- **Detecção:** Linhas em branco separam operações inseparáveis sem motivo.
- **Aplicabilidade:** Quando a proximidade melhora leitura.
- **Refatoração:** Reduzir espaços verticais excessivos entre operações coesas.
- **Exceções:** Preservar separações exigidas pelo formatter ou documentação.
- **Validação:** Conferir tokens e layout.

Exemplo próprio (antes → depois):

```text
Antes:
subtotal = price * quantity


total = subtotal + tax

Depois:
subtotal = price * quantity
total = subtotal + tax
```

### CC-FMT-006 — Declarações próximas do uso

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Reduzir distância entre declaração local e contexto de utilização.
- **Justificativa:** Escopo visual curto facilita entender valores.
- **Detecção:** Variável local é declarada muito antes de uso sem necessidade.
- **Aplicabilidade:** Quando mover declaração não altera avaliação, escopo ou duração.
- **Refatoração:** Aproximar declaração do primeiro uso mantendo ordem de efeitos.
- **Exceções:** Preservar inicialização antecipada necessária, captura e regras de declaração.
- **Validação:** Conferir escopo, ordem de avaliação e testes.

Exemplo próprio (antes → depois):

```text
Antes:
let fee: Money
[unrelated operations]
fee = calculateFee(order)
return fee

Depois:
[unrelated operations]
let fee = calculateFee(order)
return fee
```

### CC-FMT-007 — Localização previsível de membros

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Facilitar localizar estado e membros de um tipo.
- **Justificativa:** Convenções previsíveis reduzem busca.
- **Detecção:** Declarações de estado aparecem dispersas sem padrão.
- **Aplicabilidade:** Quando membros podem ser reorganizados sem efeito semântico.
- **Refatoração:** Agrupar declarações conforme convenções do projeto.
- **Exceções:** Não alterar ordem de campos inicializados, layout binário ou serialização.
- **Validação:** Verificar inicialização, reflexão, layout e testes.

Exemplo próprio (antes → depois):

```text
Antes:
type Counter { increment(); count; reset(); }

Depois:
type Counter { count; increment(); reset(); }
```

### CC-FMT-008 — Proximidade de operações dependentes

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Facilitar seguir relações entre operações.
- **Justificativa:** Distância excessiva dificulta acompanhar chamadas.
- **Detecção:** Auxiliar privado usado por uma operação está separado por blocos não relacionados.
- **Aplicabilidade:** Quando mover declarações é seguro e melhora navegação.
- **Refatoração:** Aproximar operação e auxiliar, sem duplicar código.
- **Exceções:** Auxiliares compartilhados e ordem semântica podem justificar distância.
- **Validação:** Conferir resolução, referências e testes.

Exemplo próprio (antes → depois):

```text
Antes:
function charge(): calculateFee()
function unrelated(): ...
function calculateFee(): ...

Depois:
function charge(): calculateFee()
function calculateFee(): ...
function unrelated(): ...
```

### CC-FMT-009 — Agrupamento por afinidade conceitual

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Reunir operações que tratam do mesmo conceito.
- **Justificativa:** Agrupamento facilita comparar comportamentos relacionados.
- **Detecção:** Operações irmãs aparecem intercaladas com assuntos distintos.
- **Aplicabilidade:** Quando a relação é comprovada por finalidade ou uso.
- **Refatoração:** Agrupar declarações relacionadas preservando visibilidade e ordem necessária.
- **Exceções:** Não mover entre módulos sem plano próprio.
- **Validação:** Conferir ordem de registro, dependências e testes.

Exemplo próprio (antes → depois):

```text
Antes:
function readInvoice(): ...
function exportUsers(): ...
function writeInvoice(): ...

Depois:
function readInvoice(): ...
function writeInvoice(): ...
function exportUsers(): ...
```

### CC-FMT-010 — Largura de linha confortável

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Evitar rolagem horizontal desnecessária.
- **Justificativa:** Linhas muito longas prejudicam inspeção e revisão.
- **Detecção:** Expressões ou chamadas excedem o padrão local e dificultam leitura.
- **Aplicabilidade:** Quando quebra é permitida pela gramática e formatter.
- **Refatoração:** Quebrar nos limites sintáticos naturais usando padrão local.
- **Exceções:** URLs, literais, código gerado e tabelas podem exigir exceções; não impor número universal.
- **Validação:** Verificar AST quando disponível e igualdade dos literais.

Exemplo próprio (antes → depois):

```text
Antes:
send(destination, payload, retryPolicy, timeout, auditContext)

Depois:
send(
    destination, payload, retryPolicy,
    timeout, auditContext
)
```

### CC-FMT-011 — Espaçamento horizontal semântico

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Evidenciar relações entre elementos de expressões.
- **Justificativa:** Espaços consistentes facilitam reconhecer operadores e argumentos.
- **Detecção:** Expressões apresentam espaçamento irregular que dificulta leitura.
- **Aplicabilidade:** Quando espaços são não semânticos no contexto.
- **Refatoração:** Aplicar espaçamento previsto pelo formatter local.
- **Exceções:** Preservar strings, regex, macros e linguagens sensíveis a espaços.
- **Validação:** Conferir tokens, parser e formatter.

Exemplo próprio (antes → depois):

```text
Antes:
total=price*quantity+tax

Depois:
total = price * quantity + tax
```

### CC-FMT-012 — Alinhamento sem preenchimento frágil

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Evitar colunas artificiais que geram manutenção desnecessária.
- **Justificativa:** Alinhamento manual pode ampliar diffs sem benefício.
- **Detecção:** Espaços usados para alinhar nomes ou atribuições exigem ajustes em linhas não relacionadas.
- **Aplicabilidade:** Quando o padrão local não exige alinhamento tabular.
- **Refatoração:** Usar espaçamento regular sem preenchimento manual.
- **Exceções:** Tabelas, dados colunares e convenções explícitas podem justificar alinhamento.
- **Validação:** Conferir formatter e ausência de alterações semânticas.

Exemplo próprio (antes → depois):

```text
Antes:
name       = readName()
postalCode = readCode()

Depois:
name = readName()
postalCode = readCode()
```

### CC-FMT-013 — Indentação coerente com a estrutura

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Evidenciar níveis reais de controle e aninhamento.
- **Justificativa:** Indentação errada pode induzir interpretações equivocadas.
- **Detecção:** Corpo de bloco parece pertencer a nível diferente do efetivo.
- **Aplicabilidade:** Quando a estrutura real foi confirmada por parser ou análise.
- **Refatoração:** Ajustar recuo conforme estrutura e estilo sem alterar pertencimento.
- **Exceções:** Em Python, YAML e outros formatos sensíveis, não inferir intenção; mudança semântica exige plano separado.
- **Validação:** Comparar árvore sintática ou estrutura interpretada e executar testes.

Exemplo próprio (antes → depois):

```text
Antes:
if (ready) {
run();
}

Depois:
if (ready) {
    run();
}
```

### CC-FMT-014 — Blocos compactos sem ocultar estrutura

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** baixa.
- **Objetivo:** Tornar corpos de controle e operações vazias reconhecíveis.
- **Justificativa:** Compactação pode ocultar escopo ou intenção.
- **Detecção:** Blocos comprimidos ou vazios são difíceis de distinguir de erros acidentais.
- **Aplicabilidade:** Quando expansão visual preserva estrutura e convenções.
- **Refatoração:** Expandir blocos quando útil; tornar corpo vazio visível sem adicionar comportamento.
- **Exceções:** Idiomas concisos, expressões simples e sintaxe obrigatória podem ser adequados.
- **Validação:** Conferir estrutura, ausência de novos efeitos e formatter.

Exemplo próprio (antes → depois):

```text
Antes:
while (busy()) {}

Depois:
while (busy()) {
}
```

### CC-FMT-015 — Consistência com convenções da equipe

- **Referência:** capítulo 5, formatação.
- **Gravidade padrão:** média.
- **Objetivo:** Manter estilo uniforme no projeto.
- **Justificativa:** Regras compartilhadas evitam diferenças cosméticas recorrentes.
- **Detecção:** Trechos divergem de configuração ou convenção demonstrável.
- **Aplicabilidade:** Quando existe padrão documentado ou predominante verificável.
- **Refatoração:** Usar formatter já disponível em modo de verificação; planejar alterações restritas.
- **Exceções:** Não impor estilo pessoal, instalar ferramentas ou alterar configuração sem autorização.
- **Validação:** Verificar configuração, escopo do diff e testes.

Exemplo próprio (antes → depois):

```text
Antes:
call( a,b );  // estilo divergente

Depois:
call(a, b);  // estilo local confirmado
```

## Encerramento da análise

Informe quais arquivos foram examinados, regras aplicadas, convenções verificadas, exceções e limitações. Diferencie propostas puramente visuais de movimentação estrutural. Não declare equivalência comportamental quando a validação for inconclusiva.