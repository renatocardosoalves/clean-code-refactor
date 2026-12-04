# Relatório final — Clean Code Refactor

Versão: 0.1.0. Modelo de saída complementar ao `SKILL.md`, `references/workflow-refactor.md` e `references/workflow-validate.md`.

## Instruções de preenchimento

- Utilizar sob demanda, resolvendo os caminhos relativamente ao diretório da Skill. Apresentar na conversa, no idioma do usuário. Não criar arquivos no projeto sem autorização específica.
- Substituir os campos entre colchetes por dados verificados. Repetir linhas e blocos conforme necessário. Registrar `não disponível`, `não executado` ou `não aplicável`, com justificativa; não omitir limitações relevantes.
- Preservar os identificadores existentes de planos (`PLAN-001`), lotes (`LOT-001`), achados (`FIND-001`) e regras efetivamente consultadas. Não inventar identificadores de regras, evidências ou resultados.
- Fundamentar a avaliação de qualidade exclusivamente nas referências pertinentes da Skill, baseadas na primeira edição de *Clean Code*, de Robert C. Martin. Os estados e critérios operacionais deste modelo são convenções da Skill.
- No modo `validate`, não editar nem reverter arquivos. Quando não houver plano ou linha de base disponível, registrar a lacuna sem presumir aprovação ou equivalência.
- Não expor segredos, credenciais ou dados sensíveis. Usar caminhos relativos à raiz da aplicação e evidências mínimas necessárias.

---

## 1. Identificação e escopo

| Campo | Informação |
|---|---|
| Modo | [refactor / validate] |
| Projeto | [identificação] |
| Plano e revisão | [ID e revisão ou não disponível] |
| Escopo solicitado | [caminhos ou módulos] |
| Escopo efetivamente examinado | [caminhos ou módulos] |
| Linguagens e tecnologias | [identificadas] |
| Estado de referência | [revisão Git ou equivalente] |
| Estado final examinado | [revisão ou identificação do estado atual] |
| Alterações preexistentes | [resumo e limites de propriedade] |
| Estado de aprovação | [não solicitada / pendente / parcial / aprovada] |
| Lotes autorizados | [IDs e restrições ou não aplicável] |
| Exclusões | [itens e motivos] |

## 2. Resumo executivo

**Resultado global:** [validado / bloqueado / inconclusivo].

[Objetivo, resultado efetivamente obtido, benefício demonstrado, principais restrições e evidências que sustentam a conclusão. Distinguir execução parcial de conclusão integral.]

| Indicador | Quantidade |
|---|---:|
| Lotes autorizados | [quantidade] |
| Lotes validados | [quantidade] |
| Lotes bloqueados | [quantidade] |
| Lotes inconclusivos | [quantidade] |
| Lotes revertidos | [quantidade] |
| Lotes não iniciados | [quantidade] |
| Lotes em execução | [quantidade] |
| Lotes fora da autorização | [quantidade] |

Contar cada lote uma única vez pelo estado atual, distinguindo os lotes autorizados dos demais. Não preencher contagens desconhecidas com zero. Quando não houver plano, registrar os indicadores como não aplicáveis.

## 3. Execução e alterações

| Lote | Achados associados | Estado | Alterações efetivas / evidência | Desvios e impedimentos |
|---|---|---|---|---|
| [LOT-001] | [IDs] | [não iniciado / em execução / validado / bloqueado / inconclusivo / revertido] | [resumo] | [detalhes] |

| Arquivo / símbolo | Lote | Alteração efetiva | Propriedade / autorização | Situação final |
|---|---|---|---|---|
| [caminho:linha] | [ID ou não aplicável] | [descrição] | [própria / preexistente / indeterminada; autorização verificada] | [mantida / revertida / pendente de avaliação] |

**Reversões e interrupções:** [motivo, autorização, mudanças próprias efetivamente revertidas e verificações posteriores; ou nenhuma].

**Arquivos examinados sem alteração:** [caminhos relevantes]. No modo `validate`, distinguir as alterações observadas das ações realizadas pela Skill e declarar que nenhuma edição foi efetuada.

## 4. Rastreabilidade dos achados

| Achado | Regra verificada | Gravidade / risco / confiança | Lote | Resultado | Evidência ou pendência |
|---|---|---|---|---|---|
| [FIND-001] | [ID ou não disponível] | [classificações justificadas] | [ID ou não aplicável] | [resolvido / pendente / não avaliado] | [localização e evidência] |

Não declarar um achado resolvido somente porque houve alteração ou os testes passaram. Registrar benefício de manutenção e evidência pertinente ao problema original. Achados de lotes revertidos devem ser reavaliados no estado final.

## 5. Verificações antes e depois

| Verificação / escopo | Comando e resultado de referência | Comando e resultado atual | Classificação | Evidência / limitação |
|---|---|---|---|---|
| [teste, lint, tipos, build ou inspeção] | [comando real, resultado e código de saída, se disponível] | [comando real, resultado e código de saída, se disponível] | [aprovado / falha preexistente / regressão nova / falha ambiental / inconclusivo / não executado] | [detalhes e motivo de eventual não execução] |

**Comparabilidade:** [ambiente, versões, configurações, cobertura, dados de teste e diferenças relevantes entre os estados].

**Autorizações e segurança:** [limites de execução e verificações omitidas por risco ou ausência de autorização].

Não alegar execução inexistente. Não classificar falhas como preexistentes ou ambientais sem evidência. Registrar falhas intermitentes e tentativas posteriores sem apagar resultados anteriores. Uma verificação aprovada não comprova equivalência total.

## 6. Preservação do comportamento

| Dimensão | Evidência comparativa | Resultado | Risco residual / lacuna |
|---|---|---|---|
| Interfaces públicas e consumidores | [evidência] | [estado] | [detalhes] |
| Lógica de negócio e valores de limite | [evidência] | [estado] | [detalhes] |
| Erros e cancelamento | [evidência] | [estado] | [detalhes] |
| Efeitos colaterais e ordem relevante | [evidência] | [estado] | [detalhes] |
| Persistência e transações | [evidência] | [estado] | [detalhes] |
| Integrações e recursos | [evidência] | [estado] | [detalhes] |
| Concorrência e estado compartilhado | [evidência] | [estado] | [detalhes] |
| Integridade e expectativas dos testes | [evidência] | [estado] | [detalhes] |

Classificar cada dimensão como satisfeita, não satisfeita, inconclusiva ou não aplicável, conforme os contratos e critérios pertinentes. Justificar itens não aplicáveis. Conferir interações entre lotes e consumidores compartilhados; registrar referências dinâmicas e caminhos não verificados.

## 7. Critérios de aceitação

| Lote / escopo | Critério | Estado | Evidência / justificativa |
|---|---|---|---|
| [ID ou escopo] | [critério do plano ou explicitamente derivado dos contratos conhecidos] | [satisfeito / não satisfeito / inconclusivo / não aplicável] | [evidência] |

Sem plano disponível, não apresentar critérios derivados durante a validação como previamente aprovados. Conferir também aderência ao escopo autorizado, integridade do diff e preservação das expectativas dos testes.

## 8. Ocorrências e novos achados

| Ocorrência | Localização | Evidência e impacto | Classificação / confiança | Encaminhamento |
|---|---|---|---|---|
| [identificador] | [arquivo:linha] | [descrição] | [regressão confirmada ou suspeita / falha preexistente / falha ambiental / desvio de escopo / conflito / outra] | [ação proposta] |

Para novos achados de qualidade, reutilizar a estrutura de `assets/audit-report.md`, quando disponível, incluindo ID único, regra verificada, evidência, gravidade, risco e confiança. Separar hipóteses de achados confirmados.

### Defeitos funcionais

| ID distinto | Localização | Comportamento observado / esperado | Evidência e impacto | Encaminhamento separado |
|---|---|---|---|---|
| [ID] | [local] | [descrição] | [evidência] | [investigação ou autorização própria] |

Não corrigir automaticamente ocorrências no modo `validate`. No modo `refactor`, respeitar o protocolo de interrupção, reversão seletiva e nova aprovação quando necessário.

## 9. Cobertura e limitações

| Domínio / referência | Cobertura | Escopo e justificativa |
|---|---|---|
| [referência efetivamente identificada] | [examinado / parcialmente examinado / não examinado / não aplicável] | [detalhes] |

- Áreas, consumidores e contratos não verificados: [detalhes].
- Linha de base ausente ou incomparável: [detalhes].
- Verificações omitidas ou inconclusivas: [motivos e impacto].
- Referências ou ferramentas indisponíveis: [detalhes].
- Riscos residuais: [detalhes].

## 10. Conclusão e próximos passos

**Resultado global:** [validado / bloqueado / inconclusivo].

- `validado`: critérios aplicáveis satisfeitos por evidência suficiente, sem regressões conhecidas ou desvios não autorizados, exclusivamente no escopo verificado.
- `bloqueado`: critério não satisfeito, regressão confirmada ou suspeita relevante, conflito, mudança inesperada ou desvio que impeça continuidade segura.
- `inconclusivo`: evidência insuficiente para decidir sobre critérios ou preservação de comportamento.

Falhas preexistentes não impedem necessariamente a validação se não comprometerem os critérios nem a detecção de regressões relevantes. Não avançar sobre regressões conhecidas ou lotes dependentes de pré-requisitos não validados.

**Conclusão fundamentada:** [síntese vinculada às evidências, cobertura e critérios; indicar se a execução foi parcial].

| Prioridade | Item / ID | Próximo passo | Condição / autorização necessária |
|---|---|---|---|
| [ordem] | [ID ou escopo] | [investigação, nova validação, novo plano ou outra ação] | [condição] |

**Estado de aprovação:** [estado real e eventual necessidade de nova aprovação].

Não prometer ausência de defeitos, cobertura integral do livro ou equivalência total. Não executar correções, commits, push ou alterações de histórico como consequência automática deste relatório.