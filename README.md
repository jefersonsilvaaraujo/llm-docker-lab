## LLM Docker Lab

Ambiente mínimo para subir o servidor do **Ollama** em container e testar modelos localmente.

### Pré-requisitos
- Docker ≥ 24 e Docker Compose plugin instalado (desde Docker Desktop já vem incluso).
- Porta `11434` livre na máquina host (é onde o Ollama expõe a API /chat).

### Estrutura
```
├─ docker-compose.yml   # Define o serviço ollama e o volume persistente
└─ client/              # Espaço para scripts ou apps que consumam a API
```

### Subindo os containers
1. Inicie os serviços em segundo plano:
   ```bash
   docker compose up -d
   ```
2. Aguarde o healthcheck mudar para `healthy`:
   ```bash
   docker compose ps
   ```
   ou acompanhe os logs do serviço:
   ```bash
   docker compose logs -f ollama
   ```

> O volume nomeado `ollama_models` garante que os modelos baixados não se percam entre recriações do container.

### Usando o Ollama dentro do container
- Listar modelos já disponíveis:
  ```bash
  docker exec -it ollama ollama ps
  ```
- Baixar um modelo (exemplo com `llama3`):
  ```bash
  docker exec -it ollama ollama pull llama3
  ```
- Abrir um shell interativo dentro do container:
  ```bash
  docker exec -it ollama bash
  ```

### Parar e limpar
- Parar os containers mantendo o volume:
  ```bash
  docker compose down
  ```
- Parar e remover o volume de modelos (atenção: perde downloads):
  ```bash
  docker compose down -v
  ```

### Próximos passos
Com o serviço ativo, qualquer aplicação no diretório `client/` (ou fora dele) pode consumir a API HTTP em `http://localhost:11434`. Ajuste ou estenda o `docker-compose.yml` conforme precisar de serviços adicionais (por exemplo, um frontend ou scripts de automação).
