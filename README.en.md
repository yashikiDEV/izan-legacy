# Izan AI — `izan-legacy`

> **Historical archive:** This repository preserves an early version of Izan AI, recovered from Google Drive and predating Stage 4 of development. It does not represent the current version of Izan.

## About the Project

Izan AI is a Brazilian Portuguese assistant built by **yashiki** (`yashikiDEV`) using LoRA fine-tuning on Qwen2.5-0.5B. This archive preserves and documents early training and chat notebooks, with a record of how prompt formatting, tool calls, and inference worked before Stage 4.

## Technology

- **Language:** Python 3.
- **Base model:** Qwen2.5-0.5B. The chat notebook has configuration options for 0.5B, 1.5B, and 3B variants.
- **Fine-tuning and inference:** `transformers`, `peft` (LoRA), `trl` (`SFTTrainer`), `datasets`, `accelerate`, and `huggingface_hub`.
- **Original environment:** Google Colab on a T4 GPU, with storage on Google Drive.
- **Optional chat components:** Retrieval-augmented generation (RAG) with ChromaDB and `paraphrase-multilingual-MiniLM-L12-v2`, local tools, and weather lookup through the Open-Meteo API.

## Repository Structure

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

For more context, see [Architecture](docs/ARCHITECTURE.md), [Project History](docs/HISTORY.md), and [Security](docs/SECURITY.md).

## Features Identified Through Static Review

### Training: `treino_izan.ipynb`

- Checks for a GPU in Colab and mounts Google Drive. The historical path is `/content/drive/MyDrive/izan`.
- Automatically loads `.jsonl` datasets containing `messages` or `text`. Extra datasets can be mixed in, with an optional filter for arithmetic examples that do not use a tool.
- Searches for the base model locally or downloads Qwen2.5-0.5B with `huggingface_hub`.
- Applies ChatML formatting with `<|endoftext|>` as the stop token and checks that the padding token is distinct.
- Can continue training from the latest LoRA version saved in `versoes/`.
- Uses `SFTTrainer` for LoRA fine-tuning, saves the adapter and `info_treino.json`, and includes persona tests and interactive chat with tools.

### Chat and Inference: `Izan_chat.ipynb`

- Exposes settings through Colab form fields (`#@param`) and can find saved LoRA versions on Drive automatically or use a manually selected version.
- Loads a base model and LoRA adapter with precision options (`float16`, `bfloat16`, or `float32`), `4bit` or `8bit` quantization, and optional merging.
- Offers several prompt formats (`izan_chatml`, `izan`, `chatml`, `custom`), repetition detection, context budgeting, summarization of older turns, and optional persistent memory.
- Includes a deterministic response checker and a modular tool-calling system.
- Provides ChromaDB-backed RAG in local or server mode, a diagnostics and benchmarking panel, and 21 test methods designed to run without a GPU. The preserved configuration enables local RAG.

## Known Limitations and Validation Scope

- The notebooks were written for Colab and a specific Google Drive layout rooted at `/content/drive/MyDrive/izan`.
- Model weights, LoRA adapters, full training datasets, and other external files referenced by the settings are not included.
- A full comparison against the originals found that the executable sources were preserved, apart from replacing a private path in test 18 during sanitization.
- The revalidation was static. It did not run notebook cells, historical tests, training, or benchmarks. Compatibility with current Colab images and libraries, runtime stability, repetition prevention, and generation quality have not been verified by running these copies. Read performance statements in older project materials with that limitation in mind.

## Configuration Notes

1. [`.env.example`](.env.example) documents local environment variables. Creating a `.env` file does not load it into the Python process by itself. Export the variables before starting the kernel, or set them in the private session environment. See [Security](docs/SECURITY.md) for which variables the code reads and which options must be set manually.
2. In each notebook's configuration cells, set the Google Drive, base-model, adapter, and dataset paths to match your environment.
3. The chat notebook preserves `USAR_RAG = True` and `MODO_RAG = "local"`. To disable retrieval for chat, set `USAR_RAG = False` in Section 1 before starting the chat and leave the manual RAG setup and diagnostic cells unrun.
4. For test 18, set `IZAN_NOTEBOOK_PATH` in the kernel environment to the actual path of the chat notebook. From the repository root, the relative path is `notebooks/chat/Izan_chat.ipynb`. If the resolved file does not exist, the test skips counting the entry points and checks only that the function is callable.

## License

The original code and documentation authored by yashiki (`yashikiDEV`) are licensed under the **Apache License 2.0** (SPDX: `Apache-2.0`). See [LICENSE](LICENSE). Third-party materials remain subject to their own terms. The JSONL example file is **all rights reserved** and is excluded from this repository's Apache-2.0 grant; see the [dataset documentation](datasets/README.md).

### Base Model and Dependencies

The original archive recorded the following licenses from official sources on December 20, 2026. These references identify the projects found in the historical code. The exact dependency and model revisions used at the time are not pinned in this archive.

| Component | Declared License | Official Source |
|---|---|---|
| `Qwen/Qwen2.5-0.5B` | Apache-2.0 | [Model card](https://huggingface.co/Qwen/Qwen2.5-0.5B), [LICENSE](https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/LICENSE) |
| `paraphrase-multilingual-MiniLM-L12-v2` | Apache-2.0 | [Model card](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) |
| Python | PSF License Version 2, with component-specific terms | [History and license](https://docs.python.org/3/license.html) |
| PyTorch (`torch`) | BSD-3-Clause for the main project, with additional licenses for bundled components | [LICENSE](https://github.com/pytorch/pytorch/blob/main/LICENSE), [Project metadata](https://github.com/pytorch/pytorch/blob/main/pyproject.toml) |
| `transformers` | Apache-2.0 | [LICENSE](https://github.com/huggingface/transformers/blob/main/LICENSE) |
| `peft` | Apache-2.0 | [LICENSE](https://github.com/huggingface/peft/blob/main/LICENSE) |
| `trl` | Apache-2.0 | [LICENSE](https://github.com/huggingface/trl/blob/main/LICENSE) |
| `datasets` (library) | Apache-2.0 | [LICENSE](https://github.com/huggingface/datasets/blob/main/LICENSE) |
| `accelerate` | Apache-2.0 | [LICENSE](https://github.com/huggingface/accelerate/blob/main/LICENSE) |
| `huggingface_hub` | Apache-2.0 | [LICENSE](https://github.com/huggingface/huggingface_hub/blob/main/LICENSE) |
| `bitsandbytes` (optional quantization) | MIT, with some components under separate terms | [LICENSE](https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/LICENSE), [NOTICE](https://github.com/bitsandbytes-foundation/bitsandbytes/blob/main/NOTICE.md) |
| `ipywidgets` | BSD-3-Clause | [LICENSE](https://github.com/jupyter-widgets/ipywidgets/blob/main/LICENSE) |
| IPython | BSD-3-Clause | [LICENSE](https://github.com/ipython/ipython/blob/main/LICENSE) |
| `google.colab` (colabtools) | Apache-2.0 | [LICENSE](https://github.com/googlecolab/colabtools/blob/main/LICENSE) |
| `psutil` | BSD-3-Clause | [Official repository](https://github.com/giampaolo/psutil) |
| `requests` | Apache-2.0 | [LICENSE](https://github.com/psf/requests/blob/main/LICENSE) |
| ChromaDB | Apache-2.0 | [Project documentation](https://github.com/chroma-core/chroma/blob/main/docs/mintlify/docs/overview/oss.mdx) |
| Sentence Transformers | Apache-2.0 | [LICENSE](https://github.com/huggingface/sentence-transformers/blob/main/LICENSE) |

The published archive contains notebooks that reference these components, not the weights, adapters, packages, or external data used to run them. If any of those artifacts are published later, identify the exact revisions and retain the licenses and notices that apply to the distributed copies.

The [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0.html) permits use, modification, and redistribution under its terms, including its scoped contributor patent grant. Section 4 describes redistribution requirements such as providing the license, marking modifications, retaining relevant notices, and preserving applicable attributions from an original NOTICE. BSD and MIT components have their own notice requirements, and the PSF License has separate conditions. External models, data, and services remain subject to their applicable terms.

### Weather Service

The historical notebook queries Open-Meteo. Its API data is offered under CC BY 4.0, while the server code is licensed under AGPL-3.0 or later. The free hosted API is subject to non-commercial use terms and request limits. When displaying data from the API, provide visible attribution to Open-Meteo, link the license, and indicate any changes as required. See the [Open-Meteo license](https://open-meteo.com/en//license) and [terms of use](https://open-meteo.com/en/terms).
