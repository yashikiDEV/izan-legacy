# Histórico — `izan-legacy`

Este documento registra apenas os marcos históricos descritos pelos arquivos recuperados e pelo contexto fornecido para a Etapa 5.5.

## Marcos históricos e evidências

- **Criação do projeto:** O Izan AI foi desenvolvido de forma independente por `yashiki` (`yashikiDEV`), utilizando Python, o modelo base `Qwen2.5-0.5B` e fine-tuning com LoRA.
- **Primeiro dataset (`dataset_treino_0.jsonl`):** Conjunto inicial com 1.000 exemplos de conversas em português do Brasil no formato `messages` (`system`, `user`, `assistant`), focado na persona e comportamento conversacional da Izan.
- **Notebooks recuperados do Google Drive (anteriores à Etapa 4):**
  - `treino_izan.ipynb`: notebook modular de treinamento com LoRA (`SFTTrainer`), incluindo suporte a continuação de versões (`CONTINUAR_DA_ULTIMA_VERSAO`), registro de `info_treino.json` e testes iniciais de tool calling. O arquivo contém referências internas a configurações de evolução posterior do treino (como `NOME_VERSAO = 'izan-v3-lora'` e `DATASETS_EXTRAS` com `dataset_treino_4.jsonl`, `dataset_treino_5.jsonl` e `criatividade_1.jsonl`, que não constam neste acervo).
  - `Izan_chat.ipynb`: plataforma modular de chat e inferência para Google Colab, reunindo descoberta de versões, formatação `izan_chatml`, sistema antiloop, gerenciamento de contexto e memória, verificador determinístico, tool calling, módulo RAG configurável com ChromaDB (ativo em modo local na configuração preservada) e suíte de 21 métodos de teste concebidos para uso sem GPU.
- **Etapa 5.5 (Preservação histórica):** Organização dos artefatos recuperados na subpasta isolada `izan-legacy`, higienização das cópias dos notebooks, extração de amostra de 30 exemplos do dataset e criação da documentação técnica.

Os nomes de versões e opções documentados são referências presentes nas fontes. Não foram verificados datas de lançamento, resultados de treino, eficácia das funcionalidades ou compatibilidade em execução. A procedência dos 30 exemplos foi confirmada pela comparação direta com os registros originais.
