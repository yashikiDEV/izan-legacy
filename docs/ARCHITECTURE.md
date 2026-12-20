# Arquitetura Histórica — `izan-legacy`

Este documento descreve exclusivamente a arquitetura identificada por inspeção estática nos notebooks históricos `treino_izan.ipynb` e `Izan_chat.ipynb` (anteriores à etapa 4).

## 1. Fluxo de Treinamento (`notebooks/training/treino_izan.ipynb`)

1. **Ambiente e Dependências:**
   - Verifica GPU alocada (`!nvidia-smi`).
   - Contém comandos para instalar/atualizar `transformers`, `trl`, `peft`, `datasets`, `accelerate`, `huggingface_hub` e remover `torchao` com a intenção histórica de evitar conflitos no Colab. A compatibilidade não foi testada.
2. **Configuração e Armazenamento:**
   - Monta o Google Drive em `/content/drive` e utiliza `PASTA_PROJETO = '/content/drive/MyDrive/izan'` (`datasets/` e `versoes/`).
   - Define `NOME_DATASET_TREINO`, `DATASETS_EXTRAS`, `NOME_VERSAO`, `CONTINUAR_DA_ULTIMA_VERSAO` e hiperparâmetros.
3. **Preparação do Dataset:**
   - Carrega arquivos `.jsonl` em `izan/datasets/` ou `izan/`.
   - Suporta coluna `messages` (ChatML estruturado) ou `text`.
4. **Modelo Base e Tokenizador:**
   - Procura modelo base localmente no Drive ou baixa via `snapshot_download` (`huggingface_hub`).
   - Configura template ChatML com `<|endoftext|>` como `eos_token` (token de parada) e `<|fim_pad|>` (ou `<|vision_pad|>`) como `pad_token`.
5. **Treinamento LoRA + SFT:**
   - Parâmetros verificados na célula de configuração: `NUM_EPOCHS = 3`, `BATCH_SIZE = 2`, `GRADIENT_ACCUMULATION = 4`, `LEARNING_RATE = 2e-4`, `MAX_SEQ_LENGTH = 1024`, `LORA_R = 32`, `LORA_ALPHA = 64`, `LORA_DROPOUT = 0.05`.
   - `LoraConfig` com `target_modules='all-linear'`, `task_type='CAUSAL_LM'`, `bias='none'`.
   - `SFTTrainer` com `SFTConfig` (`fp16=True`, `lr_scheduler_type='cosine'`, `warmup_steps=10`, `seed=42`).
   - Suporta continuar treino a partir de um `PeftModel` existente em `versoes/`.
6. **Persistência e Validação:**
   - Salva adaptadores LoRA, tokenizador e `info_treino.json` em `PASTA_VERSOES / NOME_VERSAO`.
   - Executa bateria de testes de personalidade e disponibiliza chat interativo com ferramentas (calculadora, conversor de unidades, hora e clima via Open-Meteo).

## 2. Fluxo de Inferência e Chat (`notebooks/chat/Izan_chat.ipynb`)

1. **Ambiente e Configuração:**
   - Remove `torchao` e expõe painel de parâmetros do Colab (`#@param`) para escolha de versão, modelo base, precisão (`float16`/`bfloat16`/`float32`), quantização (`nenhuma`/`4bit`/`8bit`), geração, memória, antiloop, verificador, ferramentas e RAG.
2. **Descoberta e Carregamento:**
   - Monta o Google Drive e ordena numericamente as versões encontradas em `versoes/`.
   - Carrega modelo base + adaptador LoRA com `PeftModel` (com mesclagem opcional via `MESCLAR_LORA`).
3. **Formatação de Prompt:**
   - Suporta formatos `izan_chatml`, `izan`, `chatml` e `custom`, com detecção opcional a partir de `info_treino.json`.
4. **Gerenciamento de Contexto e Memória:**
   - Controla orçamento de tokens (`CONTEXTO_MAX_TOKENS = 2048`, `MARGEM_TOKENS_SEGURANCA = 64`).
   - Mantém histórico recente (`HISTORICO_MAX = 3`), resume histórico antigo (`RESUMO_MAX_CARACTERES = 480`) e oferece memória persistente opcional em arquivo JSON (`memoria_izan.json`).
5. **Controle de Qualidade da Geração:**
   - **Sistema Antiloop:** detecta frases repetidas consecutivas, parágrafos duplicados e repetição de n-gramas, com recuperação controlada.
   - **Verificador Determinístico:** valida objetivamente cálculos, JSON, retornos de ferramentas e formatação.
6. **Ferramentas e RAG (Configurável):**
   - **Tool Calling Modular:** registro centralizado de ferramentas com validação de argumentos, parser JSON e laço de execução (`MAX_RODADAS_FERRAMENTAS = 3`, `MAX_CHAMADAS_POR_RESPOSTA = 4`), incluindo consulta de clima via Open-Meteo.
   - **Módulo RAG / ChromaDB:** suporta modo `local` (persistido no Drive) ou `servidor` (`http://localhost:8000/buscar`) com embeddings `paraphrase-multilingual-MiniLM-L12-v2`. A configuração histórica tem `USAR_RAG = True` e `MODO_RAG = "local"`. Para desativar as consultas do chat, defina `USAR_RAG = False` na Seção 1 e não acione os utilitários manuais de setup/diagnóstico.
7. **Diagnóstico e Testes:**
   - Painel de métricas operacionais (tokens de entrada/saída, tokens/s, latência, RAM/VRAM) e suíte de 21 métodos de teste concebida para uso sem GPU. O teste 18 depende do caminho `IZAN_NOTEBOOK_PATH` (veja o README). Nenhuma execução em runtime foi feita nesta revalidação.

Os parâmetros e fluxos acima são evidências estáticas, confirmadas pela comparação das fontes históricas. A eficácia dos mecanismos, estabilidade, compatibilidade e resultados de testes, treinamento e benchmark requerem verificação em execução.
