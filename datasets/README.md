# Datasets — `izan-legacy`

## Finalidade

Esta pasta contém apenas uma amostra de exemplos extraídos do primeiro dataset histórico do projeto Izan AI (`dataset_treino_0.jsonl`), destinada a documentar o formato e o estilo de interação dessa fase do projeto.

O dataset completo (1.000 registros) **não** é incluído neste repositório público por política de preservação e segurança.

## Formato

Arquivo: [`examples/dataset_example.jsonl`](examples/dataset_example.jsonl)

- Formato: JSON Lines (`.jsonl`), 1 registro JSON por linha.
- Estrutura de cada registro: objeto com a chave `"messages"`, contendo uma lista de 3 mensagens com papéis (`role`):
  1. `"system"`: prompt de sistema definindo a persona da Izan (criada por `yashiki` / `yashikiDEV`, paciente, acolhedora, sincera, direta e em português do Brasil).
  2. `"user"`: entrada do usuário.
  3. `"assistant"`: resposta esperada da Izan.

## Amostra selecionada

- Quantidade: **30 exemplos** extraídos diretamente de `dataset_treino_0.jsonl`, sem geração artificial.
- Critérios de seleção: amostragem distribuída ao longo do arquivo original, cobrindo diferentes comportamentos (dúvidas de programação, identidade, limites de conhecimento, respostas a críticas, encerramento gentil, cálculos simples e tarefas cotidianas), sem informações pessoais identificáveis ou credenciais detectadas na inspeção estática.

A revalidação comparou os 30 registros com o arquivo original de 1.000 linhas, confirmando igualdade integral do conteúdo JSON e dos bytes das linhas (excluídos os terminadores de linha). A seleção distribuída é documental, sem avaliação de representatividade estatística.

## Limitações

- Representa apenas uma fração (3%) do arquivo original `dataset_treino_0.jsonl`.
- Não contém exemplos com tags de ferramentas (`<tool_call>` / `<|tool_response|>`), pois o `dataset_treino_0.jsonl` original não possui chamadas de ferramentas.
- Não deve ser usado isoladamente para reproduzir um treinamento completo.

## Licença e direitos de publicação

A Apache License 2.0 do acervo abrange o código e a documentação de autoria própria. A licença exclui o conteúdo de `examples/dataset_example.jsonl`. A origem dos exemplos no dataset histórico foi comprovada por igualdade de registros. O desenvolvedor confirmou em 20/12/2026 possuir autorização para disponibilizar publicamente os 30 registros. A amostra fica com direitos reservados, sem concessão de licença pública de reutilização. Qualquer publicação efetiva depende da autorização explícita do desenvolvedor.
