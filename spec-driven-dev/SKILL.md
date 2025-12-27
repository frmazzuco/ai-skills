---
name: spec-driven-dev
description: Fluxo de desenvolvimento orientado a especificacao para gerar e manter docs .agent (System/Tasks/SOP), levantar perguntas de esclarecimento e implementar somente apos aprovacao da spec. Use quando o usuario pedir para criar ou atualizar specs, PRDs, checklists de tasks, documentacao .agent ou implementar uma feature baseada em spec aprovada.
---

# Spec Driven Dev

## Visao geral
Conduzir um fluxo spec-first: esclarecer requisitos, escrever ou atualizar docs .agent, obter aprovacao explicita e so entao implementar e sincronizar docs.

## Fluxo
1. Localizar ou criar .agent
   - Se .agent nao existir, copiar o template de assets/agent-template para a raiz do repo como .agent.
   - Manter estrutura: README.md, System/, Tasks/, SOP/.
2. Esclarecer escopo e requisitos
   - Fazer o minimo de perguntas para remover ambiguidades.
   - Usar references/spec-questions.md como banco de perguntas; pular o que ja foi respondido.
   - Confirmar codigo da tarefa, natureza e link do Jira quando houver.
3. Escrever ou atualizar docs de spec
   - Usar assets/agent-template/Tasks/template_prd.md como base para um novo PRD: Tasks/<feature>_prd.md.
   - Criar pasta de task: Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/.
   - Usar assets/agent-template/Tasks/task_template.md como base para o arquivo: Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/task.md.
   - Incluir link da tarefa (Jira) no task.md quando informado.
   - Se houver sub-impls, criar Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/impls/ e usar assets/agent-template/Tasks/impl_template.md.
   - Atualizar System/*.md quando arquitetura, fronteiras de modulo ou schemas mudarem.
   - Atualizar .agent/README.md para linkar novos docs e ajustar a data de ultima atualizacao.
4. Gate de aprovacao
   - Pedir aprovacao explicita para seguir com a implementacao.
   - Nao modificar codigo antes da aprovacao.
5. Preparar branch e workflow de git
   - Seguir references/git-workflow.md.
6. Implementar
   - Planejar mudancas, implementar, adicionar ou atualizar testes e rodar checks quando possivel.
7. Sincronizar docs apos a implementacao
   - Atualizar Tasks/<feature>_tasks.md com status ou notas quando necessario.
   - Aplicar as regras de atualizacao em references/doc-update-rules.md.

## Adicionar novas tasks
- Criar uma nova pasta Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/ quando o trabalho for novo ou abranger um novo modulo.
- Usar <seq> com 3 digitos (ex: 001) para ordenar tasks no repositorio.
- Acrescentar sub-impls em impls/ quando a task precisar ser dividida em entregas menores.
- Manter listas de tasks acionaveis e focadas em testes.

## Templates
- assets/agent-template/README.md
- assets/agent-template/System/*
- assets/agent-template/Tasks/*
- assets/agent-template/SOP/sop_template.md

## Checklist de saida
- .agent/README.md atualizado
- Tasks/<feature>_prd.md criado ou atualizado
- Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/task.md criado ou atualizado
- Link da tarefa incluido no task.md quando fornecido
- System/*.md atualizado se arquitetura, modulos ou dados mudarem
- SOP/*.md atualizado se passos operacionais mudarem
- Branch criada conforme padrao quando houver implementacao
- Commits seguem Conventional Commits e incluem Refs :#<CODIGO_TAREFA>
