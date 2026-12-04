# Fluxo de análise — Clean Code Refactor

Versão: 0.1.0. Recurso operacional complementar ao `SKILL.md`.

## Objetivo e limites

Produzir diagnóstico rastreável, baseado em evidências e nos catálogos da edição clássica de *Clean Code*. Aplicável a qualquer linguagem e aos modos `audit`, `plan` e `refactor`; em `validate`, utilizar as etapas pertinentes para reexaminar mudanças. O fluxo não autoriza edições, criação de relatórios no repositório, instalações ou operações externas. A aprovação para executar testes não equivale à aprovação para refatorar.

## 1. Delimitar a análise

- Interpretar modo e caminho conforme `SKILL.md`; confirmar existência do caminho e manter a inspeção dentro do escopo autorizado, sem seguir links simbólicos para fora dele.
- Identificar linguagens, paradigmas, frameworks, convenções, instruções do projeto, módulos, pontos de entrada e contratos públicos relevantes.
- Excluir artefatos gerados, dependências vendorizadas, binários, caches e segredos. Não reproduzir credenciais nem dados sensíveis nas evidências.
- Em projetos Git, inspecionar estado e diferenças existentes com comandos de leitura, sem atualizar o índice (por exemplo, `git --no-optional-locks status --short`, `git diff --no-ext-diff --no-textconv` e `git diff --cached --no-ext-diff --no-textconv`). Não descartar alterações existentes.
- Registrar escopo solicitado, escopo efetivo e exclusões. Se a aplicação for extensa, dividir em módulos e priorizar caminhos críticos; não apresentar amostragem como auditoria completa.

## 2. Estabelecer a linha de base

1. Localizar testes, configurações de lint, análise estática, verificação de tipos e build já presentes no projeto.
2. Examinar comandos e seus efeitos antes de executar. Se puderem gravar arquivos ou acessar serviços sem isolamento seguro, solicitar autorização prévia. Não instalar ferramentas, executar migrações nem acionar ambientes de produção.
3. Quando possível e permitido, executar verificações relevantes e registrar comando, escopo, resultado, falhas e limitações. Caso não sejam executadas, registrar o motivo; não inferir aprovação.
4. Distinguir falhas preexistentes de regressões futuras. Sem linha de base confiável, sinalizar a limitação e elevar o cuidado exigido pelo plano.

## 3. Selecionar referências sob demanda

Resolver caminhos relativamente ao diretório da Skill. Ler as regras pertinentes antes de atribuir seus identificadores aos achados. Usar o seguinte mapa de seleção:

| Sinal ou área analisada | Referência |
|---|---|
| Intenção dos identificadores | `01-naming.md` |
| Responsabilidades, argumentos e abstração | `02-functions.md` |
| Comentários e documentação | `03-comments.md` |
| Organização visual e convenções | `04-formatting.md` |
| Representação, encapsulamento e colaboração | `05-objects-data-structures.md` |
| Falhas, ausência de valores e propagação | `06-error-handling.md` |
| Integrações e dependências externas | `07-boundaries.md` |
| Clareza e confiabilidade dos testes | `08-unit-tests.md` |
| Coesão e responsabilidades de classes | `09-classes.md` |
| Composição e organização de sistemas | `10-systems.md` |
| Simplicidade, duplicação e evolução | `11-emergent-design.md` |
| Estado compartilhado e execução concorrente | `12-concurrency.md` |
| Heurísticas transversais | `13-code-smells.md` |

Em análise ampla, avaliar a aplicabilidade de todos os domínios, registrando os examinados, não aplicáveis e não examinados. Se uma referência faltar, registrar a lacuna e aplicar apenas as orientações gerais do `SKILL.md`, sem inventar regras. Não usar métricas isoladas como prova de violação nem impor padrões de outro paradigma.

## 4. Investigar e confirmar achados

- Ler o código e seu contexto: chamadas, consumidores, testes, contratos e dependências. Seguir referências dentro do escopo; indicar dependências externas não verificadas.
- Comparar o comportamento observado com os critérios de detecção, aplicabilidade e exceções das regras consultadas.
- Identificar impacto concreto de manutenção, compreensão ou confiabilidade. Distinguir fatos, hipóteses e preferências estéticas.
- Registrar evidência mínima suficiente (arquivo, linha ou intervalo, símbolo e descrição ou trecho curto não sensível).
- Avaliar se a melhoria preserva resultados, erros, efeitos colaterais, ordem relevante, persistência e concorrência. Não propor mudanças amplas sem necessidade demonstrável.
- Consolidar achados duplicados pela causa raiz, mantendo IDs de regras relacionadas. Separar defeitos funcionais de oportunidades de refatoração; não corrigi-los silenciosamente.
- Se a evidência for insuficiente, classificar como hipótese a investigar, sem afirmar violação confirmada.

## 5. Classificar cada achado

As três dimensões são independentes; a gravidade padrão do catálogo é apenas ponto de partida.

| Dimensão | Nível | Critério |
|---|---|---|
| Gravidade | Crítica | Risco grave demonstrado |
| Gravidade | Alta | Impacto relevante na qualidade |
| Gravidade | Média | Dificuldade material de manutenção |
| Gravidade | Baixa | Melhoria localizada |
| Risco de mudança | Baixo | Alteração localizada, consumidores conhecidos |
| Risco de mudança | Médio | Envolve consumidores ou dependências relevantes |
| Risco de mudança | Alto | Contratos, estado, concorrência ou comportamento sensível; impacto incerto |
| Confiança | Alta | Evidência direta e contexto suficiente |
| Confiança | Média | Evidência parcial, com hipóteses delimitadas |
| Confiança | Baixa | Indício sem confirmação suficiente |

Justificar classificações com evidências; não elevar gravidade apenas por quantidade de ocorrências. Priorizar impacto e dependências, sem confundir baixo risco da correção com baixa gravidade do problema. Não transformar baixa confiança em autorização de mudança.

## 6. Padronizar o registro

Atribuir ID único por achado dentro da auditoria (ex.: `FIND-001`), preservando-o no plano e na validação posteriores. Para cada achado, registrar:

- ID e estado: confirmado ou hipótese.
- Regra principal e regras relacionadas, somente se verificadas.
- Localização: caminho relativo à raiz da aplicação, linhas e símbolo.
- Evidência, contexto, impacto e justificativa da aplicabilidade.
- Gravidade, risco de mudança e confiança, com justificativas.
- Proposta de menor alteração, contratos afetados, dependências e verificações necessárias.
- Restrições ou informações faltantes.

### Exemplo próprio (ilustrativo, não resultado de auditoria)

- ID: `FIND-001`; estado: confirmado.
- Regra: `CC-NAME-001`, após leitura de `01-naming.md`.
- Local: `src/invoice.ts:42`, variável local `d`.
- Evidência: o valor calculado e consumido representa dias até o vencimento; o identificador não comunica essa finalidade.
- Impacto: exige investigação adicional para interpretar a unidade e o propósito.
- Gravidade média; risco baixo se todas as referências forem locais e verificadas; confiança alta se a unidade estiver confirmada.
- Proposta: renomear para `daysUntilDue`, preservando expressão e consumidores.
- Validação: verificar referências, tipos e testes relevantes, sem alterar arquivos nesta etapa.

## 7. Consolidar a saída

Responder no idioma do usuário. Utilizar `assets/audit-report.md` se disponível; caso contrário, apresentar na conversa:

1. Modo, escopo, linguagens, cobertura, exclusões e limitações.
2. Linha de base e verificações realmente executadas, com resultados.
3. Resumo por gravidade, contando cada achado confirmado uma única vez.
4. Achados detalhados e propostas preliminares.
5. Hipóteses, defeitos funcionais separados e áreas não examinadas.
6. Próximos passos e estado de aprovação.

Se não houver achados, informar isso apenas para o escopo efetivamente examinado. Não declarar ausência total de defeitos nem equivalência de comportamento com base exclusivamente em análise estática.

## 8. Encerrar ou transferir ao planejamento

- `audit`: encerrar com diagnóstico na conversa, sem edição; aprovação não solicitada.
- `plan`: encaminhar achados ao `workflow-plan.md`, se disponível, ou ao fluxo de planejamento do `SKILL.md`; não editar.
- `refactor`: encaminhar ao planejamento e parar antes de qualquer edição até receber aprovação explícita do plano específico em mensagem posterior.
- `validate`: encaminhar verificações pertinentes ao `workflow-validate.md`, se disponível, sem correções automáticas.

A ausência de um recurso complementar não suspende as restrições do `SKILL.md`.

## Checklist de conclusão

- [ ] Escopo, exclusões e cobertura registrados.
- [ ] Linha de base registrada ou limitação declarada.
- [ ] Regras e exceções pertinentes consultadas.
- [ ] Achados rastreáveis, sem duplicação de causa raiz.
- [ ] Gravidade, risco e confiança classificados separadamente.
- [ ] Hipóteses e defeitos funcionais separados.
- [ ] Nenhuma alteração não autorizada realizada.
- [ ] Saída e transição coerentes com o modo solicitado.