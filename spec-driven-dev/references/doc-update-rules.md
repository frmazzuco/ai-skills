# Regras de atualizacao de docs

Manter .agent sincronizado com mudancas de implementacao.

## Sempre atualizar
- .agent/README.md quando adicionar ou remover docs ou modulos.

## Atualizar System quando
- Arquitetura ou fluxo de dados mudar (System/project_architecture.md).
- Responsabilidades de modulo, entradas ou saidas, ou configuracao mudar (System/module_details.md).
- Storage, schema ou indexacao mudar (System/database_schema.md).

## Atualizar Tasks quando
- Novo trabalho aparecer ou o escopo mudar (Tasks/<feature>_tasks.md).
- Requisitos ou criterios de pronto mudar (Tasks/<feature>_prd.md).

## Atualizar SOP quando
- Passos operacionais, runbooks de deploy ou troubleshooting mudar (SOP/*.md).

## Apos a implementacao
- Revisar docs, ajustar datas de ultima atualizacao onde existir.
