# Segurança e Política de Publicação — `izan-legacy`

## Escopo e Restrições

- Os arquivos originais (`Izan_chat.ipynb`, `treino_izan.ipynb` e `dataset_treino_0.jsonl`) foram mantidos intactos fora da pasta `izan-legacy/`.
- O dataset completo (`dataset_treino_0.jsonl`), pesos de modelos, adaptadores LoRA e checkpoints não são incluídos no repositório publicável.

## Higienização Aplicada às Cópias

1. **Saídas e contadores de execução:** Todas as saídas das células de código foram removidas e `execution_count` foi definido como `null`.
2. **Metadados de sessão e usuário:** Foram removidos `metadata.widgets` (estado persistido de widgets do Colab) e os campos de célula `executionInfo` (que continham `displayName` e `userId` da conta Google Colab), `outputId` e `colab`.
3. **Caminho local privado:** Na célula 32 (índice JSON 31) de `Izan_chat.ipynb` (`test_18_ponto_unico_inicio_chat_no_notebook`), o caminho local absoluto foi substituído por `os.environ.get("IZAN_NOTEBOOK_PATH", "Izan_chat.ipynb")`.
4. **Credenciais:** A inspeção estática das cópias e da amostra não identificou chaves de API, senhas ou tokens reais. A variável `CHAVE_API_RAG` em `Izan_chat.ipynb` já se encontrava vazia (`""`).

## Gerenciamento de Credenciais

Criar um arquivo `.env` local baseado em [`.env.example`](../.env.example) é opcional. Os notebooks históricos não usam `load_dotenv` nem outro carregador de `.env`. As variáveis precisam estar no ambiente do processo Python antes de sua leitura, por exportação no ambiente que inicia o kernel ou configuração da sessão privada.

| Configuração | Consumo histórico |
|---|---|
| `IZAN_NOTEBOOK_PATH` | Lida diretamente por `os.environ.get` no teste 18. Com o caminho ausente, a contagem de chamadas de início do chat é omitida. |
| `HF_TOKEN` | Referência de autenticação do cliente Hugging Face. O notebook usa `snapshot_download` sem passar um token explicitamente. O reconhecimento da variável e outras formas de autenticação dependem da versão/configuração do cliente. |
| `IZAN_RAG_API_KEY` | Referência opcional de ambiente. Nenhuma leitura automática dessa variável pelo código histórico. |
| `CHAVE_API_RAG` | Variável Python da Seção 1 do chat, originalmente vazia. Se necessária, defina-a manualmente no ambiente privado após executar a célula de configuração e antes de usar o servidor. O código usa esse valor no cabeçalho `x-api-key`. |

Para o teste 18, a partir da raiz do acervo, exporte `IZAN_NOTEBOOK_PATH=notebooks/chat/Izan_chat.ipynb` antes de iniciar o kernel. Se o kernel trabalhar em outro diretório, informe o caminho absoluto real da cópia no ambiente privado. No Colab, configure a variável no processo Python da sessão. Mantenha credenciais e caminhos pessoais fora das cópias destinadas ao Git. Configurações de Drive, modelo, datasets, modo/URL do RAG e caminho do banco local exigem ajuste manual quando usados em outro ambiente.

## Riscos operacionais históricos

- **Carregamento de modelos:** `trust_remote_code=True` permite executar código fornecido pelo modelo/tokenizador. Use fontes, revisões e dependências confiáveis, revisadas previamente, em ambiente isolado de arquivos e credenciais pessoais.
- **Consultas externas:** downloads de modelos/embeddings, instalação de bibliotecas e ferramentas meteorológicas (Open-Meteo) podem trafegar consultas, nomes de locais e metadados de conexão. Revise os destinos e os dados antes de usar essas funcionalidades.
- **RAG:** o padrão preservado é `USAR_RAG = True` e `MODO_RAG = "local"`. Para desativar consultas do chat, defina `USAR_RAG = False` na Seção 1. Os utilitários manuais de setup e diagnóstico têm acionamento próprio. No modo servidor, perguntas, parâmetros de busca e eventual chave de API são enviados ao endereço configurado, cujo padrão é HTTP local. Em uso externo, confira o destinatário, use transporte HTTPS protegido e controle de acesso. O código pode imprimir respostas de diagnóstico. Revise também a procedência e o conteúdo da base vetorial.
- **Memória:** quando ativada, a persistência grava dados conversacionais em JSON; o banco Chroma também pode persistir documentos e embeddings. Proteja os arquivos, seus backups e permissões de acesso.
- **Logs e saídas:** amostras de treino, prompts, respostas, caminhos, erros ou informações de ferramentas podem aparecer em saídas de células, logs e diagnósticos. Use cópias privadas para execução e higienize as saídas antes de qualquer novo commit.
- **Treinamento:** `info_treino.json` registra data/hora, versão anterior, caminho do modelo, nomes de datasets, totais e hiperparâmetros. Revise esse arquivo e metadados de adaptadores, tokenizadores e checkpoints, que podem conter referências privadas. Mantenha esses artefatos fora do acervo.

## Preparação para o primeiro commit

Conjunto candidato autorizado para inclusão, condicionado à conclusão da auditoria e à autorização futura de Git/publicação:

- `.env.example`
- `.gitignore`
- `CHANGELOG.md`
- `LICENSE`
- `README.md`
- `datasets/README.md`
- `datasets/examples/dataset_example.jsonl`
- `docs/ARCHITECTURE.md`
- `docs/HISTORY.md`
- `docs/SECURITY.md`
- `notebooks/chat/Izan_chat.ipynb`
- `notebooks/training/treino_izan.ipynb`

A política de exclusão limita `datasets/` aos dois arquivos listados. O .gitignore reduz inclusões acidentais. Revise a lista de arquivos a adicionar explicitamente e evite inclusão forçada. Após futura inicialização ou importação autorizada, confira regras com `git check-ignore --no-index`, índice e staged, arquivos rastreados, branches, tags, stashes, reflogs, objetos acessíveis, histórico e remotes. Repita a varredura de segredos com valores redigidos, inclusive no histórico, e confira os hashes do conjunto antes do primeiro push. A Apache 2.0 está definida para o código e a documentação de autoria própria. Os direitos de publicação da amostra foram confirmados pelo desenvolvedor, com direitos reservados conforme datasets/README.md. A auditoria complementar e a autorização de publicação continuam pendentes.
