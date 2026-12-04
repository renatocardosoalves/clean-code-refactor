# Clean Code Refactor

Skill para o Claude Code destinada à análise, ao planejamento, à refatoração e à validação de código em qualquer linguagem de programação, com foco em legibilidade, simplicidade e manutenção.

**Versão:** `0.1.0` — em desenvolvimento, com validação prática pendente.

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
- [ ] Instalação e verificação de carregamento no Claude Code.
- [ ] Testes práticos dos quatro modos, incluindo aprovação e preservação de comportamento.
- [ ] Conferência conceitual direta com a primeira edição do livro.
- [ ] Correção das inconsistências identificadas.
- [ ] Finalização da versão 0.1.0.

A compatibilidade com todas as linguagens é um objetivo de projeto, não uma cobertura comprovada por testes. A versão não deve ser considerada validada enquanto as verificações pendentes não forem concluídas.

## Referência conceitual

MARTIN, Robert C. *Clean Code: A Handbook of Agile Software Craftsmanship*. Primeira edição.