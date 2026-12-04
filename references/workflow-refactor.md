# Fluxo de refatoração segura — Clean Code Refactor

Versão: 0.1.0. Recurso operacional complementar ao `SKILL.md`.

## Objetivo e limites

Executar exclusivamente os lotes de refatoração aprovados, em qualquer linguagem, preservando o comportamento observável, os contratos e o trabalho preexistente do usuário. Os princípios de qualidade provêm da edição clássica de *Clean Code*; o protocolo de autorização, execução e reversão é uma proteção operacional própria da Skill.

Este fluxo é exclusivo do modo `refactor`, após aprovação explícita do plano em mensagem posterior à sua apresentação. Em `audit`, `plan` e `validate`, não editar arquivos. A invocação da Skill, a permissão de uma ferramenta ou a autorização de um teste não substituem a aprovação do plano.

## 1. Verificar autorização e entradas

- Consultar `SKILL.md`, `references/workflow-analyze.md` e `references/workflow-plan.md`; resolver caminhos relativamente à Skill. Consultar apenas as regras pertinentes aos lotes autorizados.
- Recuperar ID e revisão do plano, escopo, estado de referência, IDs dos lotes e achados, arquivos previstos, critérios de aceitação e estratégia de reversão.
- Confirmar autorização inequívoca para a revisão atual e os lotes selecionados. Se parcial, executar apenas os lotes aprovados cujos pré-requisitos estejam satisfeitos.
- Se a aprovação estiver ausente, ambígua, revogada ou incompatível com o estado atual, parar sem editar e solicitar orientação. Não interpretar silêncio como consentimento.
- Exigir autorização específica para alterações de contratos públicos, dependências, migrações, operações externas ou outros efeitos não abrangidos pelo plano.
- Se faltar um recurso complementar, declarar a lacuna, aplicar as proteções do núcleo e não inventar regras ou evidências.

## 2. Revalidar o estado do projeto

- Confirmar raiz, escopo efetivo e arquivos autorizados. Identificar consumidores, configurações, referências dinâmicas e dependências relevantes.
- Em Git, consultar `git status --short`, `git diff` e `git diff --cached` ou equivalentes de leitura. Não alterar índice, branch ou histórico. Em outros ambientes, usar inspeção equivalente disponível.
- Distinguir alterações preexistentes do usuário das alterações produzidas pela Skill. Registrar o estado inicial dos trechos afetados sem criar arquivos auxiliares no projeto sem autorização.
- Comparar com o estado utilizado no planejamento. Mudança material nos arquivos, consumidores, contratos ou riscos exige nova aprovação do lote afetado.
- Não editar arquivos gerados, dependências vendorizadas, segredos ou recursos fora do escopo aprovado. Se houver dúvida sobre propriedade de alterações, interromper.

## 3. Estabelecer linha de base por lote

- Selecionar testes e verificações existentes previstos no plano: testes unitários, integração, tipos, lint, análise estática e build, conforme aplicável.
- Antes de executar comandos, avaliar efeitos de scripts, gravações, rede, credenciais e serviços. Não executar comandos desconhecidos ou com efeitos não autorizados; não instalar ferramentas automaticamente nem acessar produção.
- Registrar comandos efetivamente executados, resultados, falhas preexistentes e verificações indisponíveis. Não declarar sucesso para comandos não executados.
- Se necessário e previsto no lote aprovado, adicionar testes de caracterização que descrevam o comportamento atual, inclusive falhas esperadas. Executá-los antes de mudar a implementação.
- Se a linha de base não permitir distinguir regressões ou o risco for incompatível com a evidência disponível, interromper o lote e propor investigação ou validação adicional.

## 4. Executar a menor mudança aprovada

Para cada lote, respeitar a ordem de dependências do plano:

1. Confirmar novamente limites, achados associados e regras aplicáveis.
2. Examinar referências e contratos dos símbolos envolvidos; determinar o que deve permanecer invariável.
3. Aplicar uma transformação pequena e coesa, usando recursos idiomáticos da linguagem e ferramentas disponíveis. Preferir renomeação semântica a substituições textuais indiscriminadas.
4. Atualizar consumidores e testes somente quando previstos na autorização. Não alterar expectativas para ocultar regressões.
5. Evitar formatação incidental, mudanças oportunistas, abstrações especulativas e correções funcionais não autorizadas.
6. Revisar o diff antes de avançar; verificar que todas as alterações pertencem ao lote e que mudanças preexistentes foram preservadas.
7. Executar verificações pertinentes e comparar com a linha de base, conforme a seção seguinte.

Não impor orientação a objetos, exceções, limites numéricos ou padrões de outras linguagens. O catálogo orienta decisões contextualizadas, não transformações mecânicas.

## 5. Preservar comportamento e contratos

| Área | Verificação obrigatória quando pertinente |
|---|---|
| Interfaces públicas | Assinaturas, nomes exportados, formatos e consumidores externos |
| Lógica de negócio | Mesmas entradas, saídas, condições e resultados observáveis |
| Falhas | Tipos, códigos, propagação, recuperação e cancelamento |
| Efeitos colaterais | Ordem, frequência, mutações, notificações e logs contratuais |
| Persistência | Mapeamentos, serialização, atomicidade e limites transacionais |
| Concorrência | Sincronização, visibilidade, ordem e segurança de estado compartilhado |
| Integrações | Contratos, chamadas, retries, timeouts e liberação de recursos |
| Testes | Expectativas preservadas, cobertura relevante e ausência de supressões indevidas |

Se a equivalência depender de hipóteses não verificadas, registrar a limitação. Não modificar deliberadamente o comportamento para satisfazer uma regra de Clean Code. Reportar defeitos funcionais separadamente.

## 6. Validar cada lote

- Consultar `references/workflow-validate.md`, se disponível; caso contrário, usar as instruções de validação do `SKILL.md`.
- Executar as verificações previstas e autorizadas, incluindo caminhos normais e de falha relevantes. Revisar o diff e confrontar critérios de aceitação do plano.
- Distinguir falha preexistente, regressão nova, falha ambiental e resultado inconclusivo; não atribuir causas sem evidências.
- Registrar estado do lote: `não iniciado`, `em execução`, `validado`, `bloqueado`, `inconclusivo` ou `revertido`. Marcar como validado apenas quando os critérios aplicáveis forem satisfeitos por evidências reais.
- Não prosseguir para um lote dependente se seu pré-requisito não estiver validado. Diante de regressão, conflito, alteração inesperada ou validação insuficiente que impeça avanço seguro, interromper a execução.
- Testes aprovados não constituem prova de equivalência total; declarar lacunas de cobertura.

## 7. Interromper e tratar desvios

Parar imediatamente diante de alteração fora do escopo, conflito com trabalho preexistente, nova regressão, mudança de contrato, efeito externo inesperado ou necessidade de revisar materialmente o plano.

- Informar lote, arquivos, evidências, verificações e impacto conhecido; distinguir fatos de hipóteses.
- Corrigir dentro do lote somente se a intervenção permanecer inequivocamente autorizada e não houver risco de sobrescrever trabalho alheio. Caso contrário, solicitar nova aprovação antes de editar.
- Quando necessária, realizar reversão seletiva exclusivamente das mudanças próprias do lote, se segura e autorizada pela estratégia aprovada. Conferir o diff antes e depois e reexecutar verificações pertinentes quando possível.
- Não usar `git reset --hard`, `git clean`, checkout/restore indiscriminado, stash ou operações destrutivas para descartar alterações. Não reverter arquivos inteiros quando contiverem mudanças do usuário.
- Se não puder distinguir alterações próprias e alheias, não tentar reversão automática. Registrar estado e solicitar orientação.
- Não executar commits, push ou alterações de histórico sem autorização específica.

## 8. Encerrar e transferir para validação final

Depois dos lotes autorizados, revisar o diff acumulado e confirmar que não houve ampliação de escopo. Encaminhar a `references/workflow-validate.md` os IDs, critérios, linha de base, arquivos afetados, resultados e limitações. Não executar lotes pendentes sem nova autorização.

Utilizar `assets/final-report.md`, se disponível, apenas como modelo de saída; não gravar relatório no repositório sem autorização. Responder no idioma do usuário, registrando:

- Plano e revisão, escopo efetivo e autorização recebida.
- Lotes executados, adiados, bloqueados, inconclusivos ou revertidos; achados associados.
- Arquivos alterados e resumo das transformações, sem expor segredos.
- Comandos e resultados antes/depois, critérios satisfeitos e verificações não executadas.
- Regressões, falhas preexistentes, limitações, riscos residuais e próximos passos.

Não declarar conclusão integral quando apenas parte do plano tiver sido executada, nem afirmar segurança sem evidência suficiente.

## Exemplo próprio (ilustrativo)

Plano `PLAN-001`, revisão 1, lote `LOT-001`: renomear uma variável local `d` para `daysUntilDue`, após confirmar a unidade e todas as referências. A aprovação abrange apenas esse lote.

Antes (pseudocódigo):

```text
d = daysBetween(today, invoice.dueDate)
return d <= reminderLimit
```

Depois:

```text
daysUntilDue = daysBetween(today, invoice.dueDate)
return daysUntilDue <= reminderLimit
```

Executar somente após autorização; conferir referências, diff e testes existentes, incluindo datas no limite e fora dele. Se um teste revelar erro preexistente no cálculo de datas, registrar separadamente, sem corrigir a lógica neste lote. Se houver alteração concorrente do usuário no mesmo trecho, interromper e solicitar orientação.

O exemplo é ilustrativo; não representa testes efetivamente executados.