# Izan AI — `izan-legacy`

> **Aviso importante:** Este repositório contém uma **arquitetura histórica** do projeto Izan AI, anterior à etapa 4 de desenvolvimento, recuperada do Google Drive. Ele **não** representa a versão mais recente do Izan.

## Sobre o projeto

- **Nome do projeto:** Izan AI (`izan-legacy`)
- **Desenvolvedor:** yashiki (`yashikiDEV`)
- **Objetivo:** Preservar, organizar e documentar os primeiros artefatos funcionais do projeto Izan AI — uma assistente de inteligência artificial em português do Brasil baseada em fine-tuning com LoRA sobre o modelo Qwen2.5-0.5B.
- **Finalidade histórica:** Documentar a evolução inicial do treinamento, formatação de prompt, ferramentas e fluxo de inferência antes da etapa 4.

## Tecnologias utilizadas

- **Linguagem:** Python 3
- **Modelo base:** Qwen2.5-0.5B (com suporte configurável no chat para variantes 0.5B, 1.5B e 3B)
- **Fine-tuning e inferência:** `transformers`, `peft` (LoRA), `trl` (`SFTTrainer`), `datasets`, `accelerate`, `huggingface_hub`
- **Ambiente original:** Google Colab (GPU T4) + Google Drive
- **Recursos opcionais no notebook de chat:** RAG com ChromaDB e `paraphrase-multilingual-MiniLM-L12-v2`, ferramentas locais e consulta de clima via API Open-Meteo

## Estrutura dos arquivos

```text
izan-legacy/
├── notebooks/
│   ├── chat/
│   │   └── Izan_chat.ipynb
│   └── training/
│       └── treino_izan.ipynb
├── datasets/
│   ├── examples/
│   │   └── dataset_example.jsonl
│   └── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── HISTORY.md
│   └── SECURITY.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
└── .env.example
```

## Funcionalidades identificadas por inspeção estática

- **Treinamento (`treino_izan.ipynb`):**
  - Verificação de GPU no Colab e montagem do Google Drive (`/content/drive/MyDrive/izan`).
  - Carregamento automático de dataset `.jsonl` (formato `messages` ou `text`), com suporte a mistura de datasets extras e filtro opcional de contas sem ferramenta.
  - Detecção local ou download do modelo base (`Qwen2.5-0.5B`) via `huggingface_hub`.
  - Aplicação de template ChatML com `<|endoftext|>` como token de parada e validação de token de padding distinto.
  - Continuação opcional de treino a partir da versão LoRA mais recente salva em `versoes/`.
  - Ajuste fino com LoRA (`SFTTrainer`), salvamento do adaptador + `info_treino.json`, bateria de testes de personalidade e chat interativo com ferramentas.

- **Chat e Inferência (`Izan_chat.ipynb`):**
  - Painel de configurações via parâmetros do Google Colab (`#@param`).
  - Descoberta automática ou manual de versões LoRA no Google Drive.
  - Carregamento do modelo base + adaptador LoRA (com opções de precisão `float16`/`bfloat16`/`float32`, quantização `4bit`/`8bit` e mesclagem opcional).
  - Formatação de prompt (`izan_chatml`, `izan`, `chatml`, `custom`), sistema antiloop, gerenciamento de orçamento de contexto, resumo de histórico antigo e memória persistente opcional.
  - Verificador determinístico de respostas e sistema modular de ferramentas (`tool calling`).
  - Módulo RAG com ChromaDB (local ou servidor, ativo em modo local na configuração histórica), painel de diagnóstico/benchmark e suíte de 21 métodos de teste concebidos para uso sem GPU.

## Limitações conhecidas

- Os notebooks foram projetados para execução no Google Colab com estrutura de pastas específica no Google Drive (`/content/drive/MyDrive/izan`).
- Os arquivos de pesos, adaptadores LoRA, datasets completos e eventuais arquivos extras referenciados nas configurações não fazem parte deste repositório.
- A comparação integral com os originais confirmou a preservação das fontes executáveis, com a substituição de um caminho privado no teste 18 durante a higienização.
- As funcionalidades foram identificadas nas fontes. Nenhuma célula, teste histórico, treinamento ou benchmark foi executado na revalidação. Compatibilidade com versões atuais do Colab e bibliotecas, estabilidade, eficácia do antiloop e qualidade de geração permanecem sem verificação em execução. As alegações de desempenho dos textos históricos devem ser lidas nesse contexto.

## Orientações de configuração

1. O arquivo [`.env.example`](.env.example) documenta variáveis locais. Criar um `.env` não carrega suas variáveis no processo Python. Exporte-as antes de iniciar o kernel ou configure o ambiente da sessão privada. Consulte [Segurança](docs/SECURITY.md) para distinguir as variáveis consumidas pelo código e as configurações manuais.
2. Ajuste os caminhos de Drive, modelo base, adaptadores e datasets nas células de configuração de cada notebook, conforme o ambiente utilizado.
3. O chat preserva `USAR_RAG = True` e `MODO_RAG = "local"`. Para desativar as consultas RAG do chat, configure `USAR_RAG = False` na Seção 1 antes de iniciar o chat e mantenha os utilitários manuais de setup e diagnóstico sem execução.
4. Para validar o teste 18, defina `IZAN_NOTEBOOK_PATH` no ambiente do kernel com o caminho real da cópia do chat. A partir da raiz do acervo, o valor relativo é `notebooks/chat/Izan_chat.ipynb`. Se o arquivo não existir no caminho resolvido, o teste omite a contagem de pontos de início e apenas verifica se a função é chamável.

## Licença

O código e a documentação de autoria própria do Izan Legacy (yashiki / yashikiDEV) são disponibilizados sob a licença **Apache License 2.0** (SPDX: `Apache-2.0`), conforme o texto integral em [LICENSE](LICENSE). Materiais de terceiros conservam seus próprios termos. O arquivo de exemplos JSONL tem direitos reservados, conforme confirmação do desenvolvedor registrada em [Datasets](datasets/README.md), e está excluído da concessão Apache-2.0 do acervo.

### Modelo-base e dependências

Licenças declaradas nas fontes oficiais, consultadas em 20/12/2026. As referências descrevem os projetos e modelos identificados no código histórico. As revisões exatas das dependências e dos pesos usados na época não estão fixadas no acervo.

| Componente | Licença declarada | Fonte oficial |
|---|---|---|
| `Qwen/Qwen2.5-0.5B` | Apache-2.0 | [Model card](https://huggingface.co/Qwen/Qwen2.5-0.5B), [LICENSE](https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/LICENSE) |
| `paraphrase-multilingual-MiniLM-L12-v2` | Apache-2.0 | [Model card](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) |
| Python | PSF License Version 2, com condições específicas de componentes | [Histórico e licença](https://docs.python.org/3/license.html) |
| PyTorch (`torch`) | BSD-3-Clause para o projeto principal, com licenças adicionais de componentes distribuídos | [LICENSE](https://github.com/pytorch/pytorch/blob/main/LICENSE), [metadados do projeto](https://github.com/pytorch/pytorch/blob/main/pyproject.toml) |
| `transformers` | Apache-2.0 | [LICENSE](https://github.com/huggingface/transformers/blob/main/LICENSE) |
| `peft` | Apache-2.0 | [LICENSE](https://github.com/huggingface/peft/blob/main/LICENSE) |
| `trl` | Apache-2.0 | [LICENSE](https://github.com/huggingface/trl/blob/main/LICENSE) |
| `datasets` (biblioteca) | Apache-2.0 | [LICENSE](https://github.com/huggingface/datasets/blob/main/LICENSE) |
| `accelerate` | Apache-2.0 | [LICENSE](https://github.com/huggingface/accelerate/blob/main/LICENSE) |
| `huggingface_hub` | Apache-2.0 | [LICENSE](https://github.com/huggingface/huggingface_hub/blob/main/LICENSE) |
| `bitsandbytes` (quantização opcional) | MIT, com componentes sob termos próprios | [LICENSE](https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/LICENSE), [NOTICE](https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/NOTICE.md) |
| `ipywidgets` | BSD-3-Clause | [LICENSE](https://github.com/jupyter-widgets/ipywidgets/blob/main/LICENSE) |
| IPython | BSD-3-Clause | [LICENSE](https://github.com/ipython/ipython/blob/main/LICENSE) |
| `google.colab` (colabtools) | Apache-2.0 | [LICENSE](https://github.com/googlecolab/colabtools/blob/main/LICENSE) |
| `psutil` | BSD-3-Clause | [Repositório oficial](https://github.com/giampaolo/psutil) |
| `requests` | Apache-2.0 | [LICENSE](https://github.com/psf/requests/blob/main/LICENSE) |
| ChromaDB | Apache-2.0 | [Documentação do projeto](https://github.com/chroma-core/chroma/blob/main/docs/mintlify/docs/overview/oss.mdx) |
| Sentence Transformers | Apache-2.0 | [LICENSE](https://github.com/huggingface/sentence-transformers/blob/main/LICENSE) |

O acervo inclui notebooks e referências a esses componentes. Os pesos, adaptadores, pacotes e dados externos necessários à execução ficam fora do conjunto preservado para publicação. Se forem redistribuídos futuramente, identifique as versões/revisões e preserve as licenças e avisos aplicáveis aos artefatos efetivamente distribuídos.

A Apache 2.0 permite uso, alteração e redistribuição nos termos da licença, incluindo concessão de patentes dos contribuidores conforme seu escopo. A seção 4 exige, na redistribuição de material Apache coberto, entregar a licença, identificar alterações, preservar avisos relevantes e incluir as atribuições pertinentes de eventual NOTICE original. As licenças BSD e MIT também exigem preservação dos avisos e condições pertinentes quando o respectivo código é distribuído. A PSF License tem condições próprias. Fontes e modelos continuam sujeitos às suas licenças, e os termos de uso de serviços externos devem ser observados. [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0.html).

### Serviço meteorológico

Open-Meteo declara os dados da API sob CC BY 4.0, com atribuição à fonte, indicação de alterações e ligação à licença, e seu código de servidor sob AGPL-3.0 ou posterior. A API gratuita hospedada tem termos de uso não comercial e limites de requisições. O notebook histórico consulta a API, de modo que esses termos são relevantes para execuções futuras. Para exibir dados obtidos da API, inclua crédito visível a Open-Meteo conforme suas condições. [Licença do Open-Meteo](https://open-meteo.com/en//license), [termos de uso](https://open-meteo.com/en/terms).
