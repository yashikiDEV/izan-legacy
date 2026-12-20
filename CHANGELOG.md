# Changelog — `izan-legacy`

Todas as entradas abaixo referem-se exclusivamente à preparação do acervo histórico na Etapa 5.5. Nenhuma versão histórica do modelo foi atribuída sem evidência direta nos arquivos.

## Preparação do acervo histórico (Etapa 5.5)

### Adicionado
- Estrutura isolada `izan-legacy/` para preservação publicável dos arquivos históricos.
- Documentação em português do Brasil: `README.md`, `CHANGELOG.md`, `datasets/README.md`, `docs/ARCHITECTURE.md`, `docs/HISTORY.md` e `docs/SECURITY.md`.
- Arquivos de proteção contra publicação acidental: `.gitignore` e `.env.example`.
- Amostra documental `datasets/examples/dataset_example.jsonl` com 30 exemplos reais extraídos de `dataset_treino_0.jsonl`.

### Alterado (exclusivamente nas cópias em `izan-legacy/`)
- Remoção de todas as saídas de execução (`outputs`) e redefinição de `execution_count` para `null` em `Izan_chat.ipynb` e `treino_izan.ipynb`.
- Remoção de metadados de execução do Google Colab (`executionInfo` com identificador/nome de usuário, `outputId`, `colab` e `metadata.widgets`).
- Substituição de caminho local absoluto em `Izan_chat.ipynb` (índice JSON 31, célula 32, `test_18_ponto_unico_inicio_chat_no_notebook`) por leitura da variável de ambiente `IZAN_NOTEBOOK_PATH` com fallback relativo `"Izan_chat.ipynb"`.

## Revalidação pré-publicação (Etapa 5.5, Fase 2.1)

- Conferência dos hashes dos três originais, comparação integral das cópias e comprovação de 30 registros da amostra.
- Reforço das exclusões preventivas e da lista de inclusão em `datasets/`.
- Correções e notas documentais sobre RAG, credenciais, teste 18, limites das evidências, licenciamento e segurança operacional. Fontes de código das cópias preservadas integralmente nesta fase.
- Registro dos arquivos candidatos ao primeiro commit e das verificações de Git ainda necessárias.

### Continuação autorizada da revalidação

- Adição do texto integral da Apache License 2.0 para código e documentação de autoria própria, com fontes oficiais das licenças de modelo e dependências, condições de atribuição e escopo próprio da amostra com direitos de publicação confirmados pelo desenvolvedor e direitos reservados.
- Atualização da lista de candidatos ao primeiro commit para incluir LICENSE. A publicação e as verificações complementares permanecem pendentes.
