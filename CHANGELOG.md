# Changelog

Todas as alterações relevantes da Skill `clean-code-refactor` serão registradas neste arquivo, em ordem cronológica inversa.

O projeto utiliza versionamento semântico e Conventional Commits com mensagens em português.

## [0.1.0] — lançamento inicial em preparação

### Adicionado

- Núcleo operacional em `SKILL.md`, com invocação manual e suporte conceitual a diferentes linguagens de programação.
- Quatro modos de operação: `audit`, `plan`, `refactor` e `validate`.
- Treze referências conceituais baseadas na primeira edição de *Clean Code*, de Robert C. Martin, organizadas para carregamento progressivo.
- Quatro fluxos operacionais e exemplos de utilização.
- Três modelos em `assets/`: relatório de auditoria, plano de refatoração e relatório final.
- Regras operacionais de aprovação explícita, delimitação de escopo, preservação de comportamento e proteção de alterações preexistentes.
- Documentação de instalação, utilização, segurança e validação no `README.md`.

### Validação

- Revisão estrutural do projeto concluída.
- Instalação e execução manual no Claude Code realizadas pelo desenvolvedor.
- Aprovação dos 18 cenários de teste manual, conforme relato do desenvolvedor, abrangendo os quatro modos, aprovação parcial, detecção de regressões e segurança operacional.
- Correspondência temática das 13 referências com os capítulos 2 a 13 e 17 da primeira edição registrada na revisão do projeto.

### Limitações conhecidas

- A validação prática foi realizada em Python e JavaScript; não comprova compatibilidade com todas as linguagens.
- Os resultados dos testes não foram verificados independentemente por meio de logs.
- O cotejo conceitual integral das regras e exemplos com o texto completo da primeira edição permanece pendente.
- O catálogo de heurísticas do capítulo 17 não é exaustivo.
- As regras operacionais da Skill não substituem as permissões e os controles de segurança do Claude Code nem garantem ausência de regressões.

O diretório opcional `scripts/` foi dispensado nesta versão, por não haver necessidade identificada de utilitários executáveis.