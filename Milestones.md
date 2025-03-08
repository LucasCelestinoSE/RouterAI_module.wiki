### Feature/simple-fallback ✅

Permite enviar um texto para diferentes LLMs com fallback automático.

POST /v1/invoke

```json
{
  "input": "bom dia"
}
```

Saída, caminho feliz

```json
{
  "output": "bom dia Daniel",
  "model-used": "gemini"
}
```

Saída, (todos os fallbacks falharam)

```json
{
  "error": "Não foi possível concluir a chamada",
}
```

### Feature/nvidia-fallback ✅

Permite enviar um texto para nvidia classifier e enviar pro tier necessário.

POST /v1/invoke

```json
{
  "input": "bom dia"
}
```

Saída, caminho feliz

```json
{
  "output": "bom dia Daniel",
  "model-used": "gemini"
}
```

### Feature/tier-model ✅

Permite definir qual tipo de fallback, sendo eles:

1. Modelos rápidos e pequenos (fast)
1. Modelos medianos (mid)
1. Qualidade da resposta (reasoning)
1. Latência (latency)

POST /v1/invoke

```json
{
  "input": "bom dia",
  "tier-model": "fast | mid | reasoning | latency" 
}
```

Saída, caminho feliz

```json
{
  "output": "bom dia Daniel",
  "model-used": "gemini"
}
```

### Feature/fallback-ordening ✅

Permite definir a ordem de fallback das LLMs.

Atenção ao detalhe em que é possível escolher o fallback ou o seu tipo, **NUNCA** os dois

POST /v1/invoke

```json
{
  "input": "bom dia",
  "fallback": ["chatgpt", "deepseek"]
}
```

ou POST /v1/invoke

```json
{
  "input": "bom dia",
  "tier-model": "fast | mid | reasoning | latency" 
}
```

Saida, caminho feliz

```json
{
  "output": "bom dia Daniel",
  "model-used": "deepseek"
}
```

### Feature/send-image?

Permite enviar texto junto com arquivos (PDF ou imagem) para processamento.

POST /v1/invoke-image? (validar se é realmente um arquivo pdf ou imagem.)

```json
{
  "input": "Analise esta imagem para mim e gere uma imagem resultante",
  "file_path": ["file=@caminho/do/arquivo.pdf", "file=@caminho/do/arquivo2.png"]
}
```

Saida, caminho feliz

```json
{
  "output": "bom dia Daniel",
  "output-image": "image_path",
  "model-used": "mistral"
}
```

### Feature/send-image-fallback

Permite selecionar as LLMs por fallback ao processar texto + arquivos.

POST /v1/invoke-image?

```json
{
  "input": "Desenhe uma maça caindo do céu",
  "file_path": ["file=@caminho/do/arquivo.pdf", "file=@caminho/do/arquivo2.png"],
  "fallback": ["chatgpt", "deepseek"]
}
```

Saída, caminho feliz

```json
{
  "output": "",
  "output-image": "file=@caminho/do/arquivo.png",
  "model-used": "mistral"
}
```

### Feature/send-image-fallback-type

Além de enviar o arquivo, permite selecionar as LLM's por tipo de fallback. Atenção que ao usar `type-rollback`, não será possível usar `fallback`

POST /v1/invoke-image?

```json
{
  "input": "Desenhe uma maça caindo do céu",
  "file_path": ["file=@caminho/do/arquivo.pdf", "file=@caminho/do/arquivo2.png"],
  "tier-model": "fast | mid | reasoning | latency" 
}
```

Saída, caminho feliz

```json
{
  "output": "",
  "output-image": "file=@caminho/do/arquivo.png",
  "model-used": "mistral"
}
```

### Feature/nvidia-cpu-gpu

Make sure the API selects between gpu and cpu depending on the machine.

### Feature/nvidia-async ✅

Make sure the API handle async `classifier.py` requests.

### Feature/RAG-simple


|**Endpoint**|**Method**|**Description**|
|---|---|---|
|`/v1/rag/store`|`POST`|Store document embeddings (returns or requires a token)|
|`/v1/rag/query/{token}`|`GET`|Retrieve documents linked to the token|
|`/v1/rag/invoke/{token}`|`POST`|Query + LLM response generation using retrieved docs|
|`/v1/rag/delete/{token}`|`DELETE`|Delete a specific document linked to a token|


### Feature/monitoring-db

Create a database to store the monitoring data.

### Feature/history-by-cookies

Create persistency with history of conversation with the user

### Feature/monitoramento-de-custo

Permite monitorar o valor gasto por requisição ou por período, levando em consideração o modelo de cobrança de cada provedor. 

### Feature/memória-das-ias

### Feature/chat-token-usage-tracking

https://python.langchain.com/docs/how_to/chat_token_usage_tracking/

### Feature/chat-model-caching

https://python.langchain.com/docs/how_to/chat_model_caching/