# Catálogo de heurísticas e sinais de problemas

Versão do catálogo: 0.1.0. Complemento de `../SKILL.md`.

## Escopo e referência

Síntese operacional própria inspirada no capítulo 17 de *Clean Code* (Robert C. Martin, primeira edição, 2008). Não é reprodução nem correspondência exaustiva das heurísticas originais. As categorias, IDs, gravidades e exemplos são próprios da Skill. Recomendações específicas de Java devem ser avaliadas apenas quando aplicáveis; não impor convenções Java a outras linguagens.

## Protocolo de aplicação

- Usar os sinais como hipóteses, não como violações automáticas. Registrar arquivo, linha, evidência, impacto, gravidade, risco e confiança.
- Consultar o catálogo temático correspondente e consolidar achados duplicados; não contar o mesmo problema duas vezes.
- Nos modos audit, plan e validate não editar. Em refactor aguardar aprovação explícita do plano; mudanças de escopo exigem nova autorização.
- Preservar comportamento, contratos, efeitos, ordem, erros e regras de negócio. Defeitos funcionais requerem autorização específica. Não instalar ferramentas nem alterar configurações de execução sem autorização.
- Comparar linha de base, testes e diff; registrar limitações. Exemplos são pseudocódigo ilustrativo, não executável.

## Índice de regras

| ID | Categoria | Regra | Gravidade padrão |
|---|---|---|---|
| CC-SMELL-001 | Comentários | Comentários sem informação útil | Baixa |
| CC-SMELL-002 | Comentários | Comentários obsoletos ou enganosos | Alta |
| CC-SMELL-003 | Comentários | Código comentado sem finalidade | Baixa |
| CC-SMELL-004 | Ambiente | Build reproduzível e simples | Média |
| CC-SMELL-005 | Ambiente | Execução de testes acessível | Média |
| CC-SMELL-006 | Funções | Assinaturas difíceis de compreender | Média |
| CC-SMELL-007 | Funções | Código sem consumidores confirmados | Média |
| CC-SMELL-008 | Geral | Múltiplas linguagens misturadas | Média |
| CC-SMELL-009 | Geral | Comportamento esperado ausente | Alta |
| CC-SMELL-010 | Geral | Casos de fronteira não verificados | Alta |
| CC-SMELL-011 | Geral | Proteções contornadas | Alta |
| CC-SMELL-012 | Geral | Duplicação semântica | Média |
| CC-SMELL-013 | Geral | Abstrações em níveis inadequados | Média |
| CC-SMELL-014 | Geral | Dependência invertida entre níveis | Média |
| CC-SMELL-015 | Geral | Informação exposta sem necessidade | Média |
| CC-SMELL-016 | Geral | Código morto ou inalcançável | Média |
| CC-SMELL-017 | Geral | Separação vertical inadequada | Baixa |
| CC-SMELL-018 | Geral | Inconsistência local | Média |
| CC-SMELL-019 | Geral | Complexidade sem utilidade | Média |
| CC-SMELL-020 | Geral | Acoplamento artificial | Média |
| CC-SMELL-021 | Geral | Conhecimento indevido de outro componente | Média |
| CC-SMELL-022 | Geral | Seletor de comportamento obscuro | Média |
| CC-SMELL-023 | Geral | Intenção obscurecida | Média |
| CC-SMELL-024 | Geral | Responsabilidade mal localizada | Média |
| CC-SMELL-025 | Geral | Constantes com significado oculto | Média |
| CC-SMELL-026 | Geral | Dependências lógicas ocultas | Alta |
| CC-SMELL-027 | Geral | Decisões por tipo repetidas | Média |
| CC-SMELL-028 | Geral | Predicados difíceis de ler | Média |
| CC-SMELL-029 | Geral | Convenções de precisão implícitas | Alta |
| CC-SMELL-030 | Geral | Estrutura superior a convenção informal | Média |
| CC-SMELL-031 | Geral | Ordem temporal escondida | Alta |
| CC-SMELL-032 | Geral | Encadeamento com exposição estrutural | Média |
| CC-SMELL-033 | Nomes | Nomes incompatíveis com o nível de abstração | Média |
| CC-SMELL-034 | Nomes | Nomes vagos ou codificados | Média |
| CC-SMELL-035 | Nomes | Nomes que escondem efeitos | Alta |
| CC-SMELL-036 | Testes | Cobertura de comportamento insuficiente | Alta |
| CC-SMELL-037 | Testes | Casos triviais ou limites omitidos | Média |
| CC-SMELL-038 | Testes | Testes ignorados ou lentos sem justificativa | Média |
| CC-SMELL-039 | Testes | Padrões de falha não investigados | Média |

## Catálogo

### CC-SMELL-001 — Comentários sem informação útil

- **Referência:** capítulo 17, família de heurísticas: comentários.
- **Gravidade padrão:** baixa.
- **Objetivo:** Identificar e tratar comentários sem informação útil quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Comentários que repetem código ou registram metadados já disponíveis.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Remover redundância comprovada, preservando informações legais e diretivas.
- **Exceções:** Documentação pública ou contexto não dedutível.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
// incrementa contador; count++

Depois:
count++
```

### CC-SMELL-002 — Comentários obsoletos ou enganosos

- **Referência:** capítulo 17, família de heurísticas: comentários.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar comentários obsoletos ou enganosos quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Descrição contradiz comportamento ou contrato confirmado.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Atualizar a descrição após verificar a intenção; reportar defeitos separadamente.
- **Exceções:** Comentário que revela requisito ainda não implementado.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
// máximo 10; limit = 20

Depois:
// máximo 20; limit = 20 (se contrato confirmado)
```

### CC-SMELL-003 — Código comentado sem finalidade

- **Referência:** capítulo 17, família de heurísticas: comentários.
- **Gravidade padrão:** baixa.
- **Objetivo:** Identificar e tratar código comentado sem finalidade quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Trechos desativados sem justificativa ou consumidor.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Verificar histórico e dependências antes de remover.
- **Exceções:** Exemplo documental ou instrução interpretada por ferramenta.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
// oldCalculate(x)
calculate(x)

Depois:
calculate(x)
```

### CC-SMELL-004 — Build reproduzível e simples

- **Referência:** capítulo 17, família de heurísticas: ambiente.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar build reproduzível e simples quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Build exige sequência manual não documentada.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Consolidar comandos existentes em entrada documentada, sem mudar ferramentas.
- **Exceções:** Etapas externas obrigatórias ou credenciais protegidas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
build: executar cinco passos manuais

Depois:
build: comando existente documentado que encadeia os passos
```

### CC-SMELL-005 — Execução de testes acessível

- **Referência:** capítulo 17, família de heurísticas: ambiente.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar execução de testes acessível quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Testes exigem configuração manual repetitiva e não documentada.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Documentar ou unificar a execução existente.
- **Exceções:** Suítes de integração exigem ambiente separado.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
testes: passos dispersos

Depois:
testes: comando documentado com pré-requisitos
```

### CC-SMELL-006 — Assinaturas difíceis de compreender

- **Referência:** capítulo 17, família de heurísticas: funções.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar assinaturas difíceis de compreender quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Argumentos posicionais numerosos, flags seletoras ou saídas mutáveis obscuras.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Consultar CC-FUNC e propor alteração localizada com compatibilidade.
- **Exceções:** API pública, interoperabilidade ou dados naturalmente posicionais.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
render(page, true, false)

Depois:
renderPreview(page) se flags equivalentes
```

### CC-SMELL-007 — Código sem consumidores confirmados

- **Referência:** capítulo 17, família de heurísticas: funções.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar código sem consumidores confirmados quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Função sem referências estáticas nem consumidores dinâmicos identificados.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Verificar exportações, reflexão e configuração antes de propor remoção.
- **Exceções:** Plugins, callbacks, API pública ou uso externo não verificável.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
private unusedHelper()

Depois:
remover somente após confirmar ausência de uso
```

### CC-SMELL-008 — Múltiplas linguagens misturadas

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar múltiplas linguagens misturadas quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Arquivo mistura sintaxes de modo que obscurece responsabilidades.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Isolar fragmentos quando o projeto oferece mecanismo seguro.
- **Exceções:** Templates, SQL parametrizado e DSLs idiomáticas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
função contém template extenso repetido

Depois:
função usa template existente separado
```

### CC-SMELL-009 — Comportamento esperado ausente

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar comportamento esperado ausente quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Contrato documentado e comportamento observado divergem.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Registrar defeito e solicitar autorização específica; não alterar como refatoração.
- **Exceções:** Expectativa não comprovada.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
parse vazio retorna valor diferente do contrato

Depois:
diagnóstico separado; código permanece até aprovação
```

### CC-SMELL-010 — Casos de fronteira não verificados

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar casos de fronteira não verificados quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Limites, vazio ou extremos não têm evidência de comportamento.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Caracterizar comportamento atual com testes aprovados.
- **Exceções:** Entrada impossível por invariante demonstrada.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
process(items) testado só com 2 itens

Depois:
testar vazio, um item e limite aplicável
```

### CC-SMELL-011 — Proteções contornadas

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar proteções contornadas quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Testes, verificações ou políticas desativados sem justificativa.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Investigar motivo e propor restauração separadamente se mudar comportamento.
- **Exceções:** Supressão localizada documentada e necessária.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
skipValidation = true sem justificativa

Depois:
reportar; restaurar somente com autorização
```

### CC-SMELL-012 — Duplicação semântica

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar duplicação semântica quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Mesma regra mantida em locais independentes.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Extrair comportamento comum após provar equivalência.
- **Exceções:** Semelhança incidental ou evolução independente.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
fee = amount * rate em dois fluxos equivalentes

Depois:
fee = calculateFee(amount, rate)
```

### CC-SMELL-013 — Abstrações em níveis inadequados

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar abstrações em níveis inadequados quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Detalhes de implementação vazam para camada de intenção mais alta.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Mover detalhes para operação coerente sem alterar contratos.
- **Exceções:** Código de baixo nível deliberado.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
checkout manipula bytes do protocolo

Depois:
checkout chama operação de envio equivalente
```

### CC-SMELL-014 — Dependência invertida entre níveis

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar dependência invertida entre níveis quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Componente genérico depende de detalhe específico que deveria desconhecer.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Reorganizar dependências conforme contratos existentes.
- **Exceções:** Dependência exigida pelo framework.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
genericParser importa módulo de pedidos

Depois:
genericParser recebe configuração equivalente
```

### CC-SMELL-015 — Informação exposta sem necessidade

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar informação exposta sem necessidade quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Consumidores acessam membros internos não exigidos pelo contrato.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Restringir visibilidade após mapear consumidores.
- **Exceções:** DTOs, reflexão, serialização e contratos públicos.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
public internalCache

Depois:
private internalCache se não houver consumidores
```

### CC-SMELL-016 — Código morto ou inalcançável

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar código morto ou inalcançável quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Ramo comprovadamente inalcançável ou declaração sem uso.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Confirmar condições de execução e remover somente o trecho aprovado.
- **Exceções:** Configurações alternativas e plataformas distintas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
if false: legacy()

Depois:
remover ramo comprovadamente inacessível
```

### CC-SMELL-017 — Separação vertical inadequada

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** baixa.
- **Objetivo:** Identificar e tratar separação vertical inadequada quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Declaração e uso ou operações relacionadas estão distantes.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Aproximar elementos preservando ordem e escopo.
- **Exceções:** Convenção de organização ou inicialização obrigatória.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
declare x; muitas operações não relacionadas; use x

Depois:
declare x próximo ao uso, se equivalente
```

### CC-SMELL-018 — Inconsistência local

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar inconsistência local quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Conceitos equivalentes usam convenções diferentes sem justificativa.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Adotar padrão existente mais coerente.
- **Exceções:** Diferenças semânticas ou convenções externas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
fetchUser e getCustomer para mesma semântica

Depois:
fetchUser e fetchCustomer quando equivalentes
```

### CC-SMELL-019 — Complexidade sem utilidade

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar complexidade sem utilidade quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Camadas ou indireções não agregam comportamento, contrato ou isolamento.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Simplificar após identificar consumidores e requisitos.
- **Exceções:** Extensão real, ponto de integração ou contrato estável.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
wrapper interno apenas repassa chamada

Depois:
chamada direta equivalente
```

### CC-SMELL-020 — Acoplamento artificial

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar acoplamento artificial quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Conceitos independentes são agrupados sem razão de domínio.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Mover elemento ao escopo que representa sua responsabilidade.
- **Exceções:** Agrupamento exigido por protocolo ou coesão real.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
enum de cores dentro de Invoice

Depois:
enum de cores no módulo apropriado
```

### CC-SMELL-021 — Conhecimento indevido de outro componente

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar conhecimento indevido de outro componente quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Operação manipula mais detalhes de outro objeto do que de seu próprio contexto.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Avaliar mover comportamento ao proprietário dos dados.
- **Exceções:** Operações funcionais sobre estruturas de dados.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
service lê detalhes internos de account para calcular saldo

Depois:
account.calculateBalance() se contrato equivalente
```

### CC-SMELL-022 — Seletor de comportamento obscuro

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar seletor de comportamento obscuro quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Argumento determina operações conceitualmente distintas.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Separar operações ou explicitar seleção, preservando assinatura pública.
- **Exceções:** Flag representa dado legítimo do domínio.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
save(item, true)

Depois:
saveDraft(item) quando intenção confirmada
```

### CC-SMELL-023 — Intenção obscurecida

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar intenção obscurecida quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Expressão ou algoritmo exige reconstrução mental desproporcional.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Extrair nomes explicativos e simplificar sem mudar avaliação.
- **Exceções:** Algoritmo otimizado com restrições verificadas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
if a && !b && c

Depois:
if isEligible(a,b,c) com mesma avaliação
```

### CC-SMELL-024 — Responsabilidade mal localizada

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar responsabilidade mal localizada quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Operação está em componente sem afinidade com seu papel.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Mover para proprietário conceitual após mapear dependências.
- **Exceções:** Arquitetura funcional ou convenção explícita.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
formatter calcula imposto de pedido

Depois:
orderTax calcula imposto; formatter formata
```

### CC-SMELL-025 — Constantes com significado oculto

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar constantes com significado oculto quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Literal de domínio sem unidade ou finalidade clara.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Nomear valor quando significado comprovado.
- **Exceções:** Literais óbvios, índices e identidades matemáticas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
delay(86400)

Depois:
delay(SECONDS_PER_DAY) se unidade confirmada
```

### CC-SMELL-026 — Dependências lógicas ocultas

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar dependências lógicas ocultas quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Operação depende de estado ou chamada anterior não expressa.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Tornar dependência explícita preservando ordem e ciclo de vida.
- **Exceções:** Framework gerencia ciclo de vida documentado.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
load(); process() depende de global

Depois:
process(load()) se ordem e efeitos equivalentes
```

### CC-SMELL-027 — Decisões por tipo repetidas

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar decisões por tipo repetidas quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Mesma seleção por tipo distribuída por várias operações.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Centralizar seleção ou aplicar mecanismo idiomático quando vantajoso.
- **Exceções:** Tipos algébricos fechados e pattern matching claro.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
switch tipo repetido em vários módulos

Depois:
seleção centralizada com mesmas alternativas
```

### CC-SMELL-028 — Predicados difíceis de ler

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar predicados difíceis de ler quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Condição longa ou negação composta obscurece intenção.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Extrair predicado ou expressão positiva preservando curto-circuito.
- **Exceções:** Expressão simples e reconhecível.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
if !(a || b)

Depois:
if !hasRestriction() com avaliação equivalente
```

### CC-SMELL-029 — Convenções de precisão implícitas

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar convenções de precisão implícitas quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Arredondamento, unidade, limites ou conversão dependem de suposição.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Explicitar política existente; não alterar resultado numérico.
- **Exceções:** Operação definida pelo tipo e documentada.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
round(total)

Depois:
roundUsingExistingPolicy(total)
```

### CC-SMELL-030 — Estrutura superior a convenção informal

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar estrutura superior a convenção informal quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Invariante depende apenas de disciplina do consumidor.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Avaliar mecanismo de tipo ou encapsulamento compatível.
- **Exceções:** Validação externa obrigatória ou estrutura de dados simples.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
comentário: não modificar lista

Depois:
expor visão somente leitura se contrato permitir
```

### CC-SMELL-031 — Ordem temporal escondida

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar ordem temporal escondida quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Sequência obrigatória de operações não aparece na interface.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Expressar dependência sem alterar efeitos ou concorrência.
- **Exceções:** Protocolo externo com ordem documentada.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
open(); write(); close() dispersos

Depois:
operação coordenada com mesma política de fechamento
```

### CC-SMELL-032 — Encadeamento com exposição estrutural

- **Referência:** capítulo 17, família de heurísticas: geral.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar encadeamento com exposição estrutural quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Consumidor navega detalhes internos de colaboradores.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Consultar CC-OBJ e encapsular operação quando apropriado.
- **Exceções:** API fluente ou estrutura de dados explícita.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
a.getB().getC().run()

Depois:
a.runC() se mesma semântica
```

### CC-SMELL-033 — Nomes incompatíveis com o nível de abstração

- **Referência:** capítulo 17, família de heurísticas: nomes.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar nomes incompatíveis com o nível de abstração quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Identificador revela detalhe irrelevante ou omite conceito de domínio.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Consultar CC-NAME e escolher vocabulário coerente.
- **Exceções:** Termos técnicos necessários à implementação.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
arrayManager para serviço de estoque

Depois:
inventoryService se papel confirmado
```

### CC-SMELL-034 — Nomes vagos ou codificados

- **Referência:** capítulo 17, família de heurísticas: nomes.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar nomes vagos ou codificados quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Siglas privadas, termos genéricos ou codificação redundante.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Renomear com ferramentas semânticas e verificar consumidores.
- **Exceções:** Abreviação convencional ou escopo matemático curto.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
doStuff(x)

Depois:
calculateSubtotal(items) se intenção confirmada
```

### CC-SMELL-035 — Nomes que escondem efeitos

- **Referência:** capítulo 17, família de heurísticas: nomes.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar nomes que escondem efeitos quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Operação chamada como consulta altera estado observável.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Explicitar efeito no nome ou separar operações com aprovação.
- **Exceções:** Convenção documentada do framework.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
getToken() também revoga token

Depois:
renewToken() se efeito e contrato confirmados
```

### CC-SMELL-036 — Cobertura de comportamento insuficiente

- **Referência:** capítulo 17, família de heurísticas: testes.
- **Gravidade padrão:** alta.
- **Objetivo:** Identificar e tratar cobertura de comportamento insuficiente quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Caminhos relevantes não têm testes e não há evidência alternativa.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Propor testes de caracterização antes da refatoração.
- **Exceções:** Código impossível de executar no ambiente atual; registrar limitação.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
testa apenas sucesso

Depois:
testa sucesso e falhas relevantes
```

### CC-SMELL-037 — Casos triviais ou limites omitidos

- **Referência:** capítulo 17, família de heurísticas: testes.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar casos triviais ou limites omitidos quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Cenários simples, extremos ou adjacentes a defeitos não são testados.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Adicionar casos representativos aprovados, sem perseguir percentual arbitrário.
- **Exceções:** Casos redundantes comprovados.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
testa quantidade 5

Depois:
testa 0, 1 e limite relevante
```

### CC-SMELL-038 — Testes ignorados ou lentos sem justificativa

- **Referência:** capítulo 17, família de heurísticas: testes.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar testes ignorados ou lentos sem justificativa quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Testes desativados ou tão lentos que deixam de ser executados.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Investigar motivo e isolar dependências quando seguro.
- **Exceções:** Suíte de integração deliberadamente separada.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
skip(test) sem motivo

Depois:
registrar motivo e plano de recuperação aprovado
```

### CC-SMELL-039 — Padrões de falha não investigados

- **Referência:** capítulo 17, família de heurísticas: testes.
- **Gravidade padrão:** média.
- **Objetivo:** Identificar e tratar padrões de falha não investigados quando houver impacto demonstrável.
- **Justificativa:** O sinal pode comprometer a compreensão, manutenção ou confiabilidade; o impacto deve ser demonstrado no contexto específico.
- **Detecção:** Falhas relacionadas são corrigidas isoladamente sem examinar causas comuns.
- **Aplicabilidade:** Quando a evidência confirmar o problema e a intervenção for compatível com a linguagem, contratos e escopo autorizado.
- **Refatoração:** Analisar agrupamentos e cobertura, reportando defeitos separados.
- **Exceções:** Falhas independentes confirmadas.
- **Validação:** Verificar a evidência original, consumidores, contratos e comportamento antes e depois; executar testes relevantes disponíveis e revisar o diff. Se houver apenas diagnóstico, registrar a pendência sem editar.

Exemplo próprio (antes → depois):

```text
Antes:
três testes falham após mesma mudança

Depois:
investigar causa comum e registrar evidência
```

## Encerramento

Consultar os catálogos 01 a 12 conforme o domínio. Para construções específicas de Java (por exemplo, importações, constantes e enums), avaliar as convenções e a semântica reais, sem converter preferências de estilo em defeitos. Registrar heurísticas não aplicáveis e verificações indisponíveis.