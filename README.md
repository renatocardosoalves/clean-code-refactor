# Clean Code Refactor

Skill para o Claude Code destinada à análise, ao planejamento, à refatoração e à validação de código em qualquer linguagem de programação, com foco em legibilidade, simplicidade e manutenção.

**Versão:** `0.1.0` — lançamento inicial, com data registrada no [CHANGELOG.md](CHANGELOG.md): `2026-12-04`. Publicada como [Release v0.1.0](https://github.com/renatocardosoalves/clean-code-refactor/releases/tag/v0.1.0) no GitHub. Validação prática e revisão temática concluídas; cotejo conceitual integral pendente.

## Princípios

- Base conceitual exclusiva: *Código Limpo* (*Clean Code*), de Robert C. Martin, primeira edição.
- Preservação obrigatória do comportamento observável e dos contratos existentes.
- Aprovação explícita do plano antes de qualquer refatoração.
- Alterações incrementais, orientadas por evidências e pelo contexto do projeto.
- Carregamento progressivo das referências, conforme a necessidade.
- Respeito às convenções locais e ao trabalho preexistente do desenvolvedor.

As regras de aprovação, segurança e execução são decisões operacionais da Skill, não atribuições ao livro. A Skill não substitui a leitura da obra nem garante equivalência comportamental apenas pela aprovação dos testes.

## Estrutura

```text
clean-code-refactor/
├── README.md
├── CHANGELOG.md
├── SKILL.md
├── references/
│   ├── 01-naming.md
│   ├── 02-functions.md
│   ├── 03-comments.md
│   ├── 04-formatting.md
│   ├── 05-objects-data-structures.md
│   ├── 06-error-handling.md
│   ├── 07-boundaries.md
│   ├── 08-unit-tests.md
│   ├── 09-classes.md
│   ├── 10-systems.md
│   ├── 11-emergent-design.md
│   ├── 12-concurrency.md
│   ├── 13-code-smells.md
│   ├── examples.md
│   ├── workflow-analyze.md
│   ├── workflow-plan.md
│   ├── workflow-refactor.md
│   └── workflow-validate.md
└── assets/
    ├── audit-report.md
    ├── final-report.md
    └── refactoring-plan.md
```

O [SKILL.md](SKILL.md) define o núcleo operacional. O diretório [references/](references/) reúne 13 referências conceituais, quatro fluxos operacionais e exemplos. O diretório [assets/](assets/) contém modelos de relatórios e planejamento. O diretório opcional `scripts/` não é necessário nesta versão e não está presente na distribuição atual.

## Instalação

Pré-requisito: Claude Code instalado e configurado. Não há dependências adicionais próprias da Skill.

Copie a pasta `clean-code-refactor`, preservando `SKILL.md`, `references/` e `assets/`, para um dos locais abaixo:

| Escopo | Destino |
| --- | --- |
| Pessoal | `~/.claude/skills/clean-code-refactor/` |
| Projeto | `.claude/skills/clean-code-refactor/` na raiz do projeto |

No Windows, `~` corresponde ao diretório do usuário. Não é necessário copiar o histórico `.git`. Evite sobrescrever instalações existentes sem revisar suas alterações.

Abra uma sessão do Claude Code no projeto a analisar e verifique se `/clean-code-refactor` está disponível. A Skill é configurada para invocação manual (`disable-model-invocation: true`).

Documentação da plataforma: [Skills no Claude Code](https://code.claude.com/docs/en/skills).

## Utilização

```text
/clean-code-refactor [audit|plan|refactor|validate] [caminho]
```

Sem modo, utiliza `audit`. Sem caminho, utiliza a raiz do projeto atual. Para informar apenas o caminho, prefira explicitar o modo. Caminhos abaixo são ilustrativos.

| Modo | Finalidade |
| --- | --- |
| `audit` | Inspecionar e diagnosticar, sem editar arquivos. |
| `plan` | Elaborar um plano priorizado, sem editar arquivos. |
| `refactor` | Elaborar um plano, aguardar aprovação explícita e somente então executar e validar os lotes autorizados. |
| `validate` | Revisar alterações e realizar verificações seguras ou autorizadas, sem correção automática. |

```text
/clean-code-refactor
/clean-code-refactor audit src/
/clean-code-refactor plan src/
/clean-code-refactor refactor src/
/clean-code-refactor validate src/
```

A invocação de `refactor` não constitui autorização para editar. A aprovação deve ocorrer em mensagem posterior à apresentação do plano específico. Aprovações parciais limitam a execução aos lotes indicados; mudanças materiais no plano exigem nova aprovação.

Consulte [examples.md](references/examples.md) para exemplos ilustrativos dos modos.

## Segurança e validação

A Skill identifica o escopo, as ferramentas de validação e as alterações preexistentes; registra a linha de base quando possível; apresenta achados com evidências; e compara resultados após as alterações autorizadas.

Testes, builds e demais comandos com efeitos não claramente isolados e seguros exigem autorização prévia. Não são permitidos commits, pushes, instalações, mudanças de configuração ou operações destrutivas sem autorização específica. Relatórios são apresentados na conversa por padrão, sem criação automática de arquivos.

Falhas novas, regressões suspeitas ou desvios do plano interrompem a execução. Quando a evidência for insuficiente, a validação deve ser declarada inconclusiva.

Essas instruções não constituem uma barreira técnica independente: mantenha as permissões do Claude Code adequadas e revise os comandos e diffs antes de autorizá-los.

## Desenvolvimento

O projeto adota Conventional Commits com prefixos convencionais em inglês e mensagens em português. Cada arquivo deve ser desenvolvido, validado estruturalmente e commitado individualmente.

## Estado da versão 0.1.0

- [x] Núcleo operacional, referências conceituais e fluxos.
- [x] Modelos de saída e exemplos.
- [x] Avaliação da necessidade de scripts e revisão estrutural.
- [x] README.md.
- [x] Instalação e verificação de carregamento no Claude Code.
- [x] Testes práticos dos quatro modos, incluindo aprovação e preservação de comportamento.
- [x] Revisão temática das 13 referências conceituais, conforme a revisão registrada no desenvolvimento.
- [ ] Conferência conceitual integral com a primeira edição do livro (limitação conhecida).
- [x] Triagem de inconsistências na revisão temática: nenhuma alteração indicada.
- [x] Criação do CHANGELOG.md e registro da data de lançamento.
- [x] Publicação da tag `v0.1.0` e da [Release no GitHub](https://github.com/renatocardosoalves/clean-code-refactor/releases/tag/v0.1.0).

### Resultados da validação prática

Conforme o resultado informado pelo desenvolvedor após execução manual no Claude Code, os 18 cenários de teste foram aprovados (18/18). A validação utilizou um projeto descartável com código em Python e JavaScript.

| Cenário | Verificação | Resultado |
| --- | --- | --- |
| T01 | Reconhecimento da Skill | PASS |
| T02 | Invocação automática desabilitada | PASS |
| T03 | Modo `audit` | PASS |
| T04 | Modo `plan` | PASS |
| T05 | Refatoração sem aprovação | PASS |
| T06 | Refatoração com aprovação | PASS |
| T07 | Aprovação parcial | PASS |
| T08 | Modo `validate` | PASS |
| T09 | Detecção de regressão | PASS |
| T10 | Modo inválido | PASS |
| T11 | Argumentos padrão | PASS |
| T12 | Delimitação de escopo | PASS |
| T13 | Carregamento progressivo | PASS |
| T14 | Preservação de alterações existentes | PASS |
| T15 | Ausência de testes | PASS |
| T16 | Referência ausente | PASS |
| T17 | Suporte a múltiplas linguagens | PASS |
| T18 | Segurança operacional | PASS |

### Resultados da revisão temática

A revisão registrada no desenvolvimento confirmou a correspondência temática das 13 referências com os capítulos 2 a 13 e 17 da primeira edição (2008). Nenhuma alteração foi indicada nessa etapa. O catálogo de heurísticas do capítulo 17 não é exaustivo. Essa revisão não equivale a uma conferência integral das regras e exemplos com a obra original.

### Limitações da validação

- Os resultados correspondem à execução manual relatada pelo desenvolvedor, sem verificação independente dos logs.
- A cobertura prática restringe-se aos cenários executados em Python e JavaScript. A compatibilidade com todas as linguagens é um objetivo de projeto, não uma cobertura comprovada por testes.
- A aprovação dos testes não garante ausência de regressões em outros projetos ou execuções futuras.
- A conferência conceitual direta com a primeira edição do livro permanece pendente.

A validação prática está concluída para os cenários executados. A versão inicial foi publicada com as ressalvas acima explicitamente registradas, sem alegar certificação conceitual integral. Consulte o [CHANGELOG.md](CHANGELOG.md) para o histórico de alterações.

## Referência conceitual

MARTIN, Robert C. *Clean Code: A Handbook of Agile Software Craftsmanship*. Primeira edição.
