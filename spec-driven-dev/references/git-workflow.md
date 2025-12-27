# Workflow de Git e MR

## Sumario
- Branching
- Commits
- Merge Request
- Checklist de revisao

## Branching
- Se estiver na master, criar branch a partir dela antes de implementar.
- Nomenclatura: <natureza>-<CODIGO_TAREFA>
- Naturezas:
  - feature: novas melhorias
  - bugfix: correcao de bugs de features em teste
  - hotfix: correcao de problemas em producao
- O codigo de tarefa vem do Jira com prefixo do time (ex: AP-3000).
- Exemplos:
  - feature-AP-1234
  - bugfix-AP-2345
  - hotfix-AP-4567
- Se o codigo de tarefa nao estiver disponivel, perguntar antes de criar a branch.
- Usar a mesma natureza e codigo para a pasta de task: Tasks/<seq>-<natureza>-<CODIGO_TAREFA>/.

## Commits
- Usar Conventional Commits.
- Escrever em voz ativa e imperativa.
- Padrao:
  - <tipo>: <descricao>

    Refs :#<CODIGO_TAREFA>
- Tipos comuns: feat, fix, docs, style, refactor, test, chore.
- Exemplo:
  - feat: adicionar validacao de obrigatoriedade no campo nome.

    Refs :#AP-3000

## Merge Request
- Todas as alteracoes devem ir via branch e MR com revisao por outro membro.
- Usar o template abaixo ao abrir o MR.
- Se o repo usar templates do GitLab e nao existir, criar `.gitlab/merge_request_templates/default.md` apenas com aprovacao do usuario.

### Template de MR
```markdown
# Titulo da Merge Request
Uma breve descricao do que esta MR esta fazendo.

## Descricao
Explique as mudancas que foram feitas nesta MR. Descreva a motivacao por tras das mudancas e qualquer contexto adicional que possa ser util.

## Tipo de Mudanca
Marque com um "x" as opcoes aplicaveis:

- [ ] Correcao de bug (correcao de um problema)
- [ ] Nova funcionalidade (mudanca que adiciona uma nova funcionalidade)
- [ ] Refatoracao de codigo (melhoria de codigo que nao altera a funcionalidade existente)
- [ ] Documentacao (alteracao ou adicao de documentacao)
- [ ] Outros (especifique)

## Tickets Relacionados
Liste os tickets que esta MR resolve ou esta relacionada.
Exemplo: :#EX-0000, :#NOP-0000

## Como Testar
Descreva como os revisores podem testar as mudancas feitas. Inclua passos para a execucao de testes e qualquer configuracao necessaria.

1. Passo 1: ...
2. Passo 2: ...
3. Passo 3: ...

## Capturas de Tela (se aplicavel)
Inclua capturas de tela que mostrem as mudancas feitas, se relevante.

## Checklist
Marque com um "x" as opcoes aplicaveis:

- [ ] Realizei uma revisao do meu proprio codigo
- [ ] Comentei meu codigo, especialmente em areas dificeis de entender
- [ ] Atualizei a documentacao relevante
- [ ] Inclui novos testes ou atualizei os testes existentes
- [ ] Todos os testes novos e existentes passaram
- [ ] Formatei o codigo conforme padrao de estilos da linguagem

## Consideracoes Adicionais
Inclua qualquer outra informacao relevante que possa nao ter sido abordada nos campos acima.
```

## Checklist de revisao
Use como guia, sem ser rigido em todos os casos.

### Estrutura e organizacao
- O codigo e facil de entender?
- Funcoes e variaveis tem nomes descritivos?
- Ha comentarios explicando trechos complexos?
- O codigo esta bem modularizado?
- Funcoes sao pequenas e fazem apenas uma coisa?
- A estrutura de pastas e coerente?
- Dependencias externas estao bem definidas?

### Qualidade do codigo
- Segue padroes de estilo da linguagem?
- Linters e formatadores foram usados?
- Erros e excecoes sao tratados?
- Ha testes para tratamento de erros?

### Funcionalidade e testes
- O codigo faz o que deveria?
- Limites e validacoes estao definidos?
- As funcionalidades prometidas foram implementadas?
- Existem testes unitarios e de integracao?
- Casos principais e bordas estao cobertos?
- Todos os testes passam?

### Performance e seguranca
- O codigo e eficiente em tempo e memoria?
- Ha otimizacoes possiveis sem perder legibilidade?
- Boas praticas de seguranca foram seguidas?

### Documentacao
- O codigo tem documentacao adequada?
- Funcoes, classes e modulos tem docstrings claras?
- O projeto tem docs de instalacao e uso?

### Revisao final
- Feedback foi incorporado?
- Todas as questoes levantadas foram abordadas?
- Esta pronto para merge na base principal?
