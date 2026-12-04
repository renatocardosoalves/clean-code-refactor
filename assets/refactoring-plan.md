# Plano de refatoração — Clean Code Refactor

Versão: 0.1.0. Modelo de saída complementar ao `SKILL.md` e a `references/workflow-plan.md`.

## Instruções de preenchimento

- Utilizar sob demanda, resolvendo os caminhos relativamente ao diretório da Skill. Apresentar na conversa, no idioma do usuário; não criar arquivos no projeto sem autorização específica.
- Substituir campos entre colchetes por informações verificadas. Registrar lacunas como `não disponível`, `não executado` ou `não aplicável`, com justificativa. Remover exemplos e repetir blocos conforme necessário.
- Fundamentar propostas nas referências pertinentes da Skill, baseadas exclusivamente na primeira edição de *Clean Code*, de Robert C. Martin. Priorização, autorização e controle de mudanças são convenções operacionais da Skill.
- Preservar IDs de achados (`FIND-001`, por exemplo) e regras verificadas. Atribuir IDs estáveis ao plano (`PLAN-001`) e aos lotes (`LOT-001`). Não inventar evidências, comandos ou regras.
- Não expor segredos ou credenciais. Usar caminhos relativos à raiz da aplicação.
- Este modelo não constitui autorização de edição. A invocação da Skill ou a permissão para executar testes não equivale à aprovação do plano.

---

## 1. Identificação e escopo

| Campo | Informação |
|---|---|
| Plano | [PLAN-001] |
| Revisão | [número] |
| Modo | [plan / refactor] |
| Projeto | [identificação] |
| Escopo solicitado | [caminhos ou módulos] |
| Escopo efetivamente examinado | [caminhos ou módulos] |
| Linguagens e tecnologias | [identificadas] |
| Estado de referência | [revisão Git ou equivalente e estado dos arquivos] |
| Alterações preexistentes | [resumo e limites de propriedade] |
| Exclusões | [itens e motivos] |
| Estado de aprovação | [não solicitada / pendente / parcial / aprovada] |

**Objetivo:** [benefício concreto de manutenção, legibilidade ou simplicidade].

**Limites:** [mudanças permitidas em proposta, restrições e itens fora do escopo].

**Cobertura e limitações:** [domínios consultados, áreas não examinadas e informações faltantes].

## 2. Diagnóstico e linha de base

| Achado | Regra verificada | Localização e evidência | Gravidade | Risco de mudança | Confiança | Encaminhamento |
|---|---|---|---|---|---|---|
| [FIND-001] | [ID ou não disponível] | [arquivo:linha, símbolo e evidência] | [crítica / alta / média / baixa] | [baixo / médio / alto] | [alta / média / baixa] | [lote, investigação ou adiamento] |

Justificar as classificações e preservar a distinção entre gravidade, risco e confiança. Não utilizar pontuação arbitrária.

**Hipóteses a investigar:** [IDs, indícios, evidências faltantes e investigação proposta; não autorizar edição com base apenas em hipóteses].

**Defeitos funcionais:** [IDs, evidências e encaminhamento separado; não incluir correções funcionais implicitamente].

| Verificação de referência | Comando efetivamente executado | Escopo | Resultado / código de saída | Evidência ou motivo da não execução |
|---|---|---|---|---|
| [verificação] | [comando ou não executado] | [cobertura] | [resultado real] | [detalhes] |

**Condições de comparação:** [ambiente, versões, configurações, entradas e dependências relevantes].

**Falhas preexistentes e lacunas:** [evidências e impacto na capacidade de detectar regressões]. Não presumir que falhas sejam preexistentes sem evidência.

## 3. Comportamento a preservar

| Dimensão | Contrato ou comportamento atual | Consumidores / evidência | Risco ou lacuna |
|---|---|---|---|
| Interfaces públicas | [assinaturas, nomes, formatos] | [referências] | [detalhes] |
| Lógica de negócio | [entradas, saídas, condições e limites] | [referências] | [detalhes] |
| Erros | [tipos, códigos, propagação e recuperação] | [referências] | [detalhes] |
| Efeitos colaterais | [mutações, ordem, frequência e notificações] | [referências] | [detalhes] |
| Persistência | [dados, formatos, integridade e atomicidade] | [referências] | [detalhes] |
| Integrações | [contratos, chamadas e recursos] | [referências] | [detalhes] |
| Concorrência | [sincronização, visibilidade, ordem e cancelamento] | [referências] | [detalhes] |

Considerar consumidores indiretos, referências dinâmicas, reflexão e configurações quando pertinentes. Justificar dimensões não aplicáveis. Se os efeitos não puderem ser delimitados, propor caracterização adicional antes de editar.

## 4. Ordem de execução

| Ordem | Lote | Objetivo / achados | Dependências | Risco | Condição para iniciar |
|---|---|---|---|---|---|
| [ordem] | [LOT-001] | [objetivo e IDs] | [IDs ou nenhuma] | [baixo / médio / alto] | [pré-requisitos] |

**Justificativa da ordem:** [dependências, impacto, confiança e possibilidade de validação independente].

Preferir lotes pequenos e coerentes. Justificar agrupamentos inseparáveis. Não estimar esforço ou prazo sem base suficiente.

## 5. Detalhamento dos lotes

Repetir o bloco para cada lote, na ordem prevista.

### [LOT-001] — [Objetivo]

| Campo | Informação |
|---|---|
| Achados associados | [IDs existentes] |
| Regras pertinentes | [IDs verificados ou não disponível] |
| Dependências | [lotes e pré-requisitos] |
| Gravidade dos achados | [classificações e justificativas] |
| Risco do lote | [baixo / médio / alto e justificativa] |
| Confiança | [alta / média / baixa e justificativa] |
| Autorização adicional | [necessária ou não, com motivo] |

**Alternativas consideradas:** [manter como está, intervenção localizada ou divisão em etapas; justificar a menor intervenção suficiente].

| Arquivo / símbolo | Operação proposta | Alteração e limite |
|---|---|---|
| [caminho e símbolo, incluindo testes] | [criar / editar / mover / excluir] | [mudança concreta] |

**Sequência proposta:** [passos incrementais, incluindo caracterização prévia quando necessária].

**Comportamento e contratos a preservar:** [invariantes e consumidores específicos do lote].

**Fora do lote:** [alterações explicitamente excluídas].

### Verificações do lote

| Momento | Verificação / comando previsto | Cobertura | Resultado esperado | Disponibilidade / efeitos / autorização |
|---|---|---|---|---|
| [antes / depois / ambos] | [comando confirmado ou pendente de identificação] | [cenários] | [expectativa comparável à linha de base] | [condições e riscos] |

**Critérios de aceitação:** [condições observáveis e verificáveis, incluindo diff restrito ao escopo e preservação dos contratos pertinentes].

**Condições de interrupção:** [regressão nova, alteração inesperada de comportamento, conflito, mudança material ou necessidade de ampliar escopo; acrescentar condições específicas].

**Reversão seletiva:** [como identificar e desfazer somente as mudanças próprias do lote, preservando trabalho preexistente; condições de segurança e autorização].

## 6. Validação integrada

| Verificação prevista | Escopo e consumidores | Critério de aceitação | Pré-requisitos / limitações |
|---|---|---|---|
| [diff, testes, lint, tipos, análise estática, build ou outra] | [cobertura] | [resultado observável] | [disponibilidade e autorização] |

- Utilizar ferramentas existentes e avaliar efeitos antes de executar. Gravações ou acessos externos que não sejam claramente isolados e seguros exigem autorização prévia.
- Prever testes de sucesso, falha e limites pertinentes, além de efeitos colaterais, persistência e concorrência quando aplicáveis. A criação ou alteração de testes deve constar do lote aprovado. Não enfraquecer expectativas para mascarar regressões.
- Comparar resultados reais com a linha de base; separar falhas preexistentes, novas falhas e verificações não executadas. Não tratar testes aprovados como prova de equivalência total.
- Registrar evidência insuficiente como inconclusiva. Se não for possível distinguir regressões com segurança, interromper o lote afetado.
- Encaminhar a execução das verificações a `references/workflow-validate.md`, conforme disponibilidade.

## 7. Itens adiados, excluídos e riscos residuais

| Item / ID | Motivo | Impacto ou risco residual | Condição para reconsideração |
|---|---|---|---|
| [item] | [motivo] | [impacto] | [evidência ou autorização necessária] |

Mudanças de contratos públicos, dependências, migrações, arquitetura ampla e correções funcionais exigem escopo e autorização separados. Não executar operações destrutivas, commits ou push implicitamente.

## 8. Aprovação e encaminhamento

| Campo | Informação |
|---|---|
| Plano e revisão submetidos | [ID e revisão] |
| Estado de aprovação | [não solicitada / pendente / parcial / aprovada] |
| Lotes submetidos | [IDs] |
| Lotes aprovados | [IDs ou nenhum] |
| Lotes não autorizados | [IDs ou nenhum] |
| Autorizações específicas | [limites e operações expressamente autorizadas ou pendentes] |
| Evidência da aprovação | [mensagem posterior inequívoca ou ainda não recebida] |
| Bloqueios | [dependências não aprovadas, lacunas ou restrições] |
| Próximo passo | [ação permitida no estado atual] |

No modo `plan`, encerrar sem edições e solicitar aprovação caso o usuário deseje execução. No modo `refactor`, apresentar o plano e parar, solicitando aprovação explícita em mensagem posterior. Exemplo de solicitação:

> Você aprova a execução dos lotes [IDs] do plano [PLAN-001], revisão [número], conforme os limites, verificações e condições apresentados?

Não interpretar silêncio, invocação da Skill ou autorização de ferramentas como aprovação. Se parcial, executar somente lotes autorizados com pré-requisitos satisfeitos. Se ambígua, negada ou revogada, não editar; registrar a ausência de autorização e o motivo. Mudanças materiais do plano, escopo ou estado do código exigem nova aprovação da parte afetada.

Após aprovação válida, encaminhar exclusivamente os lotes autorizados ao `references/workflow-refactor.md`. Revalidar o estado do projeto antes de editar. Preservar os IDs e critérios para a validação. Na ausência de recurso complementar, declarar a lacuna e aplicar as proteções do `SKILL.md`.

## Checklist de conclusão do planejamento

- [ ] Escopo, linha de base e limitações registrados.
- [ ] Achados, hipóteses e defeitos funcionais separados e rastreáveis.
- [ ] Contratos e consumidores pertinentes identificados.
- [ ] Lotes ordenados, delimitados e com dependências explícitas.
- [ ] Arquivos, operações, riscos, verificações e critérios de aceitação definidos.
- [ ] Condições de parada e reversão seletiva definidas.
- [ ] Itens excluídos e autorizações adicionais identificados.
- [ ] Estado real de aprovação registrado; nenhuma edição antes da autorização válida.