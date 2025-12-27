# {{NOME_DO_PROJETO}} - Diretorio de Contexto para IA

Este diretorio reune a documentacao essencial do projeto para ajudar IA e pessoas a entender rapidamente:
- arquitetura e fluxos de dados
- contratos e payloads
- modulos/servicos e responsabilidades
- SOPs e templates de tarefas

Estrutura da documentacao

.agent/
├── README.md
├── System/
│   ├── project_architecture.md
│   ├── module_details.md
│   └── database_schema.md
├── Tasks/
│   ├── template_prd.md
│   └── <seq>-<natureza>-<CODIGO_TAREFA>/
│       └── task.md
└── SOP/
    └── sop_template.md

## System
- [Project Architecture](System/project_architecture.md)
- [Module Details](System/module_details.md)
- [Database Schema](System/database_schema.md)

## Tasks
- [Template PRD](Tasks/template_prd.md)
- Adicione pastas no formato `001-feature-AP-3000` e linke aqui.

## SOP
- Adicione SOPs por operacao e linke aqui.

## Padroes de manutencao
- Atualize a documentacao quando houver mudanca de comportamento, arquitetura ou schema.
- Mantenha os links desta README em dia.

## Ultima atualizacao
- {{ULTIMA_ATUALIZACAO}}
