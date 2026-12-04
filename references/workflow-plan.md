# Fluxo de planejamento — Clean Code Refactor

Versão: 0.1.0. Recurso operacional complementar ao `SKILL.md`.

## Objetivo e limites

Transformar achados de análise em um plano incremental, rastreável e verificável de refatoração, aplicável a qualquer linguagem. A base conceitual permanece a edição clássica de *Clean Code*. As etapas de priorização, autorização e controle de mudanças são proteções operacionais próprias da Skill, não regras atribuídas ao livro.

Este fluxo não autoriza editar arquivos, criar relatórios no repositório, instalar ferramentas, alterar configurações, executar migrações, fazer commits ou push. Nos modos `plan` e `refactor`, a execução de alterações depende de aprovação explícita posterior do plano específico. A aprovação de um comando de diagnóstico ou teste não equivale à aprovação de refatoração.

## 1. Consolidar entradas

- Consultar `SKILL.md` e `references/workflow-analyze.md`, se disponível, resolvendo caminhos a partir do diretório da Skill.
- Recuperar escopo efetivo, linguagens, convenções, exclusões, linha de base, achados confirmados, hipóteses e defeitos funcionais separados.
- Preservar IDs dos achados (`FIND-001`, por exemplo) e referências de regras já verificadas. Não inventar regras ou evidências quando algum recurso estiver ausente.
- Verificar se o diagnóstico ainda corresponde ao estado atual do código. Em Git, examinar status e diffs com comandos de leitura, sem modificar índice ou descartar trabalho existente.
- Se faltarem evidências para uma mudança, limitar o plano à investigação ou caracterização necessária; registrar a incerteza.

## 2. Delimitar comportamento a preservar

Para cada proposta, identificar consumidores diretos e indiretos, contratos públicos, entradas e saídas, erros, efeitos colaterais, dados persistidos, ordem relevante, atomicidade e propriedades de concorrência quando aplicáveis. Examinar também referências dinâmicas, reflexão, configurações e integrações relevantes.

- Não converter uma oportunidade de melhoria em correção funcional implícita.
- Não ampliar o escopo para novas arquiteturas, dependências, migrações ou mudanças de contratos públicos. Se necessárias, apresentar separadamente para autorização específica.
- Respeitar paradigmas, ferramentas e convenções existentes; justificar qualquer alteração com benefício concreto.
- Se não for possível delimitar os efeitos, registrar o risco e adiar a edição até obter evidência suficiente.

## 3. Selecionar a menor intervenção

Para cada achado confirmado, comparar alternativas proporcionais: manter como está, realizar alteração localizada ou dividir a mudança em etapas. Escolher a menor intervenção que resolva o problema demonstrado, justificando quando não vale a pena refatorar.

Consolidar propostas que resolvam a mesma causa raiz, preservando os IDs relacionados. Não aplicar um catálogo inteiro mecanicamente; não impor limites universais de tamanho, métricas ou estruturas de outro paradigma.

Hipóteses de baixa confiança devem gerar investigação, não edição automática. Defeitos funcionais devem permanecer em seção separada, com indicação de que sua correção não faz parte do plano de refatoração.

## 4. Priorizar e ordenar

Gravidade, risco da mudança e confiança são dimensões independentes, conforme `workflow-analyze.md`. Não calcular uma pontuação arbitrária nem assumir que um achado crítico tenha correção simples.

| Fator | Decisão de planejamento |
|---|---|
| Dependência entre mudanças | Executar pré-requisitos antes dos consumidores; agrupar mudanças que não podem ser validadas isoladamente |
| Impacto demonstrado | Priorizar problemas relevantes em áreas efetivamente afetadas |
| Confiança insuficiente | Investigar e caracterizar antes de propor edição |
| Risco alto | Dividir em etapas menores, ampliar evidências ou adiar; nunca reduzir risco apenas por conveniência |
| Linha de base ausente ou falha | Registrar limitação e propor verificações seguras e autorizadas antes de mudanças sensíveis |
| Benefício baixo ou incerto | Adiar ou não recomendar, explicando a razão |

Ordenar os lotes respeitando dependências e capacidade de validação. Preferir mudanças localizadas e bem compreendidas quando puderem estabelecer uma base segura, sem esconder achados graves que precisem de atenção imediata.

## 5. Construir lotes verificáveis

Atribuir identificadores estáveis, como `LOT-001`. Cada lote deve ter um objetivo coerente e um ponto de verificação. Registrar:

- ID, objetivo e achados associados; regras pertinentes já consultadas.
- Arquivos e símbolos previstos, incluindo testes; indicar explicitamente criação, edição, movimentação ou exclusão proposta.
- Alterações concretas e limites do lote: o que será preservado e o que não será modificado.
- Dependências e pré-requisitos, inclusive evidências ou autorizações adicionais.
- Gravidade dos achados, risco do lote e confiança, com justificativas.
- Verificações antes e depois, comandos disponíveis no projeto e efeitos esperados; marcar comandos não confirmados como pendentes.
- Critérios observáveis de aceitação, condições de interrupção e estratégia de reversão seletiva.

Evitar misturar reorganização ampla, formatação incidental e mudanças de comportamento. Se um lote não puder ser validado de forma independente, explicar o motivo e propor um conjunto mínimo coerente. Não estimar prazos ou esforço sem base suficiente.

## 6. Planejar a validação

- Selecionar verificações relevantes já existentes: testes unitários, integração, lint, análise estática, tipos e build, conforme a linguagem e o escopo.
- Comparar resultados com a linha de base; distinguir falhas anteriores, regressões, verificações omitidas e resultados inconclusivos.
- Quando faltarem testes, propor testes de caracterização dos comportamentos atuais. Sua criação ou alteração deve constar do lote aprovado. Não alterar expectativas para mascarar regressões.
- Cobrir caminhos de sucesso e falha e, quando pertinentes, efeitos colaterais, contratos externos e concorrência.
- Inspecionar efeitos dos comandos. Não instalar dependências, executar código desconhecido, acessar produção ou realizar ações externas sem autorização apropriada. Se gravações não forem claramente isoladas e seguras, solicitar autorização prévia.
- Não afirmar equivalência total apenas porque testes passaram. Se a validação for insuficiente, declarar o limite e não apresentar a mudança como segura.

## 7. Planejar interrupção e reversão

Definir condições objetivas de parada: regressão nova, alteração inesperada de contrato, conflito com trabalho preexistente, mudança material do código ou necessidade de ampliar escopo. Nessas situações, interromper antes de prosseguir e reportar evidências.

A estratégia de reversão deve distinguir alterações próprias das preexistentes, preservar trabalho do usuário e limitar-se ao lote afetado. Não usar reset, checkout, stash ou operações destrutivas para descartar trabalho alheio. Reverter somente alterações próprias quando seguro e autorizado; caso contrário, solicitar orientação. Não executar rollback durante o planejamento.

## 8. Apresentar plano e obter aprovação

Responder no idioma do usuário. Utilizar `assets/refactoring-plan.md`, se disponível, sem criar arquivo de relatório no projeto automaticamente. Na ausência do modelo, apresentar na conversa:

1. Identificador e revisão do plano (ex.: `PLAN-001`, revisão 1), escopo, cobertura, estado de referência e limitações.
2. Resumo de achados confirmados, hipóteses e defeitos funcionais separados.
3. Lotes em ordem de execução, com dependências, arquivos previstos, riscos, verificações, aceitação e reversão.
4. Itens adiados, excluídos ou dependentes de autorização específica.
5. Estado de aprovação e próximo passo.

No modo `refactor`, parar após apresentar o plano e solicitar aprovação explícita em mensagem posterior. A invocação da Skill não é autorização. No modo `plan`, encerrar sem edições, solicitando aprovação se o usuário desejar execução. Em `audit` e `validate`, não transferir automaticamente para edição.

Uma aprovação deve referir-se inequivocamente ao plano e revisão apresentados e aos lotes selecionados. Se parcial, não executar lotes não autorizados; se houver dependência de lote não aprovado, informar o bloqueio. Se ambígua, solicitar esclarecimento. Se negada ou pendente, não editar. Mudanças materiais de escopo, estado do código ou plano invalidam a autorização afetada e exigem nova aprovação. Autorizações específicas para contratos, operações externas ou outros efeitos sensíveis não são presumidas.

Estados: `não solicitada`, `pendente`, `parcial` ou `aprovada`; registrar recusa ou revogação como ausência de autorização, explicitando o motivo. A aprovação não substitui permissões do ambiente nem garante que a alteração seja segura.

## 9. Transferir para execução

Após aprovação válida, encaminhar somente os lotes autorizados a `references/workflow-refactor.md`, se disponível, ou ao fluxo incremental do `SKILL.md`. Reexaminar o estado do projeto e as dependências antes de editar. Manter IDs e critérios do plano para a validação em `references/workflow-validate.md`. Se algum recurso faltar, registrar a lacuna e manter todas as proteções do núcleo.

## Exemplo próprio (ilustrativo)

**PLAN-001 — revisão 1**

- Escopo: `src/invoice.ts`; testes associados em `tests/invoice.test.ts`.
- Achado: `FIND-001`, regra `CC-NAME-001` após consulta ao catálogo; variável local `d` representa dias até o vencimento.
- `LOT-001`: renomear `d` para `daysUntilDue` somente após confirmar a unidade e todas as referências locais. Preservar expressão, tipos e consumidores; não modificar assinatura pública.
- Risco baixo se referências forem locais e verificadas; confiança alta se significado confirmado. Sem pré-requisito de outro lote.
- Verificação: executar teste existente de vencimento e verificação de tipos quando disponíveis e seguros; comparar com a linha de base registrada. Se comandos não forem conhecidos, localizar configurações antes de executar.
- Aceitação: referências atualizadas, expressão inalterada, nenhum novo erro nas verificações executadas, diff restrito ao lote.
- Parada: referência dinâmica não prevista, falha nova ou alteração concorrente. Reversão: somente a renomeação própria, se segura e autorizada.
- Aprovação: pendente. Solicitação: “Você aprova o LOT-001 do PLAN-001, revisão 1, conforme os limites apresentados?”

## Checklist de conclusão

- [ ] Escopo, estado atual, linha de base e limitações registrados.
- [ ] Achados rastreáveis e hipóteses separadas de mudanças confirmadas.
- [ ] Contratos, consumidores e comportamento a preservar identificados.
- [ ] Lotes pequenos, ordenados e com dependências explícitas.
- [ ] Arquivos previstos, riscos, verificações e critérios de aceitação definidos.
- [ ] Condições de interrupção e reversão seletiva registradas.
- [ ] Mudanças fora do escopo e autorizações específicas separadas.
- [ ] Aprovação registrada; nenhuma edição antes da autorização válida.