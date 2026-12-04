# Relatório de auditoria — Clean Code Refactor

Versão: 0.1.0. Modelo de saída complementar ao `SKILL.md` e a `references/workflow-analyze.md`.

## Instruções de preenchimento

- Utilizar este modelo sob demanda, resolvendo os caminhos relativamente ao diretório da Skill. Apresentar o relatório na conversa, no idioma do usuário. Não criar arquivos no projeto sem autorização específica.
- Substituir os campos entre colchetes por informações verificadas. Quando faltar informação, registrar `não disponível`, `não executado` ou `não aplicável`, com justificativa. Remover linhas de exemplo e seções opcionais vazias, sem omitir limitações relevantes.
- Fundamentar os achados exclusivamente nas referências pertinentes da Skill, baseadas na primeira edição de *Clean Code*, de Robert C. Martin. Não inventar IDs de regras, citações, evidências ou resultados. As classificações e o formato deste relatório são convenções operacionais da Skill.
- Não expor segredos, dados sensíveis ou credenciais. Usar caminhos relativos à raiz da aplicação e trechos mínimos de código quando necessários.
- Manter IDs únicos de achados (por exemplo, `FIND-001`) para rastreabilidade no planejamento, na refatoração e na validação. Consolidar ocorrências com a mesma causa raiz.
- Não editar código, corrigir defeitos ou executar operações não autorizadas ao preencher o relatório.

---

## 1. Identificação e escopo

| Campo | Informação |
|---|---|
| Modo | [audit, plan, refactor ou validate, quando aplicável] |
| Projeto | [identificação] |
| Escopo solicitado | [caminhos ou módulos] |
| Escopo efetivamente examinado | [caminhos ou módulos] |
| Linguagens e tecnologias | [identificadas] |
| Estado de referência | [revisão Git ou outra referência disponível] |
| Alterações preexistentes | [resumo ou indisponibilidade] |
| Exclusões | [itens e motivos] |
| Estado de aprovação | [não solicitada, pendente, parcial ou aprovada] |

### Cobertura por domínio

Registrar os domínios aplicáveis, inclusive os não examinados. A ausência de achados não implica cobertura integral.

| Domínio / referência | Cobertura | Escopo e justificativa |
|---|---|---|
| [referência efetivamente identificada] | [examinado / parcialmente examinado / não examinado / não aplicável] | [detalhes] |

## 2. Linha de base

| Verificação | Comando efetivamente executado | Escopo | Resultado / código de saída | Evidência ou motivo da não execução |
|---|---|---|---|---|
| [teste, lint, tipos, build ou outra] | [comando ou não executado] | [cobertura] | [resultado real] | [resumo] |

**Condições da linha de base:** [ambiente, configurações relevantes, falhas preexistentes, ausência de testes e limitações de comparabilidade].

Não confundir ausência de execução com sucesso. Não classificar uma falha como preexistente sem evidência suficiente.

## 3. Resumo executivo

[Principais problemas confirmados, impacto na manutenção, áreas prioritárias e limites da análise. Distinguir fatos de hipóteses.]

| Gravidade | Achados confirmados |
|---|---:|
| Crítica | [quantidade] |
| Alta | [quantidade] |
| Média | [quantidade] |
| Baixa | [quantidade] |
| **Total** | **[quantidade]** |

Hipóteses a investigar: [quantidade]. Defeitos funcionais registrados separadamente: [quantidade].

Contar cada achado confirmado uma única vez, pela gravidade atribuída. Não incluir hipóteses nem defeitos funcionais separados no total.

## 4. Achados confirmados

Repetir o bloco abaixo para cada achado. Ordenar por impacto e dependências, sem confundir gravidade, risco de mudança e confiança.

### [FIND-001] — [Título objetivo]

| Campo | Informação |
|---|---|
| Estado | Confirmado |
| Regra principal | [ID verificado ou não disponível] |
| Regras relacionadas | [IDs verificados, se pertinentes] |
| Localização | `[arquivo:linha ou intervalo]` — [símbolo] |
| Gravidade | [crítica / alta / média / baixa] — [justificativa] |
| Risco de mudança | [baixo / médio / alto] — [justificativa] |
| Confiança | [alta / média / baixa] — [justificativa] |

**Evidência e contexto:** [observação concreta, consumidores, contratos e ocorrências relacionadas].

**Aplicabilidade:** [princípio consultado e razões pelas quais se aplica; exceções consideradas].

**Impacto:** [consequência demonstrada para compreensão, manutenção ou confiabilidade].

**Proposta preliminar:** [menor alteração capaz de resolver o problema, sem execução].

**Preservação de comportamento:** [contratos, resultados, erros, efeitos colaterais, persistência, ordem e concorrência pertinentes; dependências e riscos].

**Verificações necessárias:** [testes, caracterização e inspeções relevantes].

**Restrições e informações faltantes:** [lacunas ou nenhuma identificada no escopo].

## 5. Hipóteses a investigar

Usar IDs únicos da mesma sequência dos achados. Reutilizar o bloco detalhado da seção anterior quando necessário, com estado `hipótese`. Não apresentar indícios como violações confirmadas.

| ID | Localização / regra verificada | Indício e impacto potencial | Gravidade, risco e confiança provisórios | Evidência faltante / investigação proposta |
|---|---|---|---|---|
| [ID] | [local e regra, se disponível] | [indício] | [classificações justificadas ou indeterminadas] | [próxima verificação] |

## 6. Defeitos funcionais observados

Separar dos achados de refatoração. Registrar sintomas, evidências e impacto, sem corrigir silenciosamente nem incluir correções funcionais no escopo autorizado de refatoração.

| Identificador | Localização | Comportamento observado / esperado | Evidência e impacto | Encaminhamento |
|---|---|---|---|---|
| [ID distinto] | [local] | [descrição] | [evidência] | [investigação ou autorização separada] |

## 7. Próximos passos

| Prioridade | IDs relacionados | Proposta preliminar | Dependências / condições | Verificações necessárias |
|---|---|---|---|---|
| [ordem] | [IDs] | [ação] | [restrições] | [verificações] |

As propostas não constituem plano aprovado. No modo `audit`, encerrar com diagnóstico e aprovação não solicitada. Nos modos `plan` e `refactor`, encaminhar ao fluxo de planejamento; no modo `refactor`, parar antes de qualquer edição até aprovação explícita do plano específico em mensagem posterior. No modo `validate`, encaminhar as verificações pertinentes ao fluxo de validação, sem correções automáticas.

## 8. Limitações e conclusão

- Áreas e referências não examinadas: [detalhes e motivos].
- Verificações não executadas ou inconclusivas: [detalhes e motivos].
- Dependências, contratos ou consumidores não verificados: [detalhes].
- Riscos residuais e informações necessárias: [detalhes].
- Conclusão: [síntese restrita ao escopo efetivamente examinado].
- Estado de aprovação: [estado real, sem presumir autorização].

Quando não houver achados confirmados, declarar explicitamente que nenhum foi identificado no escopo efetivamente examinado, sem garantir ausência de defeitos ou equivalência de comportamento.