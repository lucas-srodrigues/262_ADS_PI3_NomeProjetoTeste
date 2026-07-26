# Guia dos professores

## Objetivo

Este guia orienta os professores a usar o template institucional em disciplinas de Projeto Integrador na organização do GitHub Enterprise `Campus-CEUB`.

## Criação do repositório

1. Crie um repositório a partir do template institucional.
2. Use um nome padronizado contendo o ano, o semestre de criação e o nome do projeto aprovado no subsistema de portfólio de TI. (ex. 261-nome do repo)
3. Defina a visibilidade conforme a política institucional da Cátedra de Projetos de TI.
4. Convide os alunos com a permissão adequada.
5. Configure as `milestones`, as labels, o GitHub `Project` e a proteção da `main`.
6. Antes de publicar ou reutilizar o repositório fora da turma, revise o arquivo `LICENSE` e substitua o placeholder por uma licença efetiva.

## Configuração da turma

Ao iniciar a turma, configure o repositório como espaço oficial da disciplina, revise o material base do template e alinhe com os estudantes como `issues`, `branches`, `pull requests` e relatórios de sprint serão usados ao longo do semestre.

## Equipes

Organize os alunos em times conforme a estratégia da disciplina. Os times podem representar grupos fixos de projeto ou apenas facilitar a administração de acesso, o acompanhamento e a distribuição de responsabilidade dentro do GitHub Enterprise.

## Permissões

Conceda aos alunos apenas as permissões necessárias para colaborar no repositório, mantendo a governança institucional sobre a `main`, os artefatos avaliativos e as configurações principais do projeto.

## Configuração do Project
1. Crie um Project partir do template institucional.
2. Use um nome padronizado contendo o ano, o semestre de criação, a sigla do curso, a sigla de PI ou PF e o nome do Project (ex. 261-CC-PI-II-nome do project)
3. Vincule o Project ao repositório correspondente 

## Cadência de sprint

- 1 semana: acompanhamento intenso e entregas pequenas.
- 2 semanas: recomendação equilibrada para a maioria das turmas.
- 4 semanas: adequada para projetos com maior carga de pesquisa ou menor frequência de encontros.

## Marcos

Crie `milestones` por sprint ou marco avaliativo para organizar o backlog, tornar os prazos visíveis e consolidar o acompanhamento das entregas previstas em cada etapa da disciplina.

## Quadro do projeto

Mantenha um GitHub `Project` para acompanhar o fluxo das `issues` da turma. O quadro deve permitir visualizar o backlog, os itens em andamento, as pendências de revisão e as entregas concluídas.

## Acompanhamento

Use `issues`, `pull requests`, commits, `reviews`, `milestones`, relatórios de sprint e entregas como evidências de evolução e participação.

## Avaliação

A rubrica sugerida está em [rubrica-avaliacao.md](rubrica-avaliacao.md). O professor pode adaptar os pesos e os critérios conforme o plano de ensino.

## Integração contínua (opcional)

Se a disciplina quiser aproximar os alunos de práticas de mercado, é possível adicionar um fluxo leve de integração contínua independente de stack, como verificação de Markdown ou de links. Trate esse recurso como opcional, para não tornar o processo pesado em disciplinas iniciais.

## Operação da turma

Durante a operação da disciplina, acompanhe a abertura e o fechamento de `issues`, solicite a atualização do quadro e das `milestones`, estimule as revisões entre pares quando fizer sentido pedagógico e use os registros do repositório como base para feedback e avaliação contínua.
