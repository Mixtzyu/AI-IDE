# Local AI Pipeline

A complete offline AI pipeline for running LLMs like Qwen 7B and DeepSeek R1 locally with a REST API.

## Features

- **Offline Models**: Download and run GGUF models locally (no internet required after download)
- **Multiple Models**: Support for Qwen 7B, DeepSeek R1 Distill (Qwen 7B/14B, Llama 8B)
- **REST API**: OpenAI-compatible API endpoints
- **Streaming**: Real-time token streaming
- **GPU Acceleration**: CUDA support via llama.cpp
- **Docker**: Containerized deployment with GPU support
- **Model Management**: Easy download, load, unload, and delete models

## Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

For GPU support (NVIDIA):
```bash
pip install llama-cpp-python --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cu124
```

### 2. List Available Models

```bash
python scripts/start.py list
```

### 3. Download a Model

```bash
# Download Qwen 7B Chat
python scripts/start.py download qwen-7b

# Download DeepSeek R1 Distill Qwen 7B
python scripts/start.py download deepseek-r1-distill-qwen-7b
```

### 4. Chat in Terminal

```bash
python scripts/start.py chat qwen-7b
```

### 5. Start API Server

```bash
python scripts/start.py server --host 0.0.0.0 --port 8000
```

## API Usage

### Chat Completions (OpenAI Compatible)

```bash
curl -X POST http://localhost:8000/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-7b",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello, how are you?"}
    ],
    "temperature": 0.7,
    "stream": false
  }'
```

### Streaming Response

```bash
curl -X POST http://localhost:8000/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-r1-distill-qwen-7b",
    "messages": [{"role": "user", "content": "Explain quantum computing"}],
    "stream": true
  }'
```

### Model Management

```bash
# List models
curl http://localhost:8000/models

# Get model info
curl http://localhost:8000/models/qwen-7b

# Download model
curl -X POST http://localhost:8000/models/download \
  -H "Content-Type: application/json" \
  -d '{"model_id": "qwen-7b"}'

# Load model
curl -X POST http://localhost:8000/models/load \
  -H "Content-Type: application/json" \
  -d '{"model_id": "qwen-7b"}'

# Unload model
curl -X POST http://localhost:8000/models/unload

# Get current model
curl http://localhost:8000/models/current
```

## Docker Deployment

### CPU Only

```bash
cd docker
docker-compose up ai-pipeline-cpu
```

### GPU (NVIDIA)

```bash
cd docker
docker-compose up ai-pipeline
```

Or build and run manually:

```bash
# Build GPU image
docker build -f docker/Dockerfile.gpu -t ai-pipeline:gpu ..

# Run with GPU
docker run --gpus all -p 8000:8000 -v $(pwd)/../models:/app/models ai-pipeline:gpu
```

## Model Configuration

Models are configured in `config/models.yaml`. Each model has:

- `repo_id`: HuggingFace repository
- `filename`: GGUF filename
- `url`: Direct download URL
- `size_gb`: Model size
- `context_length`: Max context window
- `template`: Chat template (chatml, deepseek, llama3)
- `parameters`: Default generation parameters

### Adding Custom Models

Add to `config/models.yaml`:

```yaml
models:
  my-model:
    name: "My Model"
    repo_id: "user/model-gguf"
    filename: "model-q4_k_m.gguf"
    url: "https://huggingface.co/user/model-gguf/resolve/main/model-q4_k_m.gguf"
    size_gb: 4.5
    context_length: 32768
    template: "chatml"
    parameters:
      temperature: 0.7
      top_p: 0.9
```

## Project Structure

```
├── config/
│   └── models.yaml          # Model configurations
├── docker/
│   ├── Dockerfile           # CPU Dockerfile
│   ├── Dockerfile.gpu       # GPU Dockerfile
│   └── docker-compose.yml   # Docker Compose
├── models/                  # Downloaded models (gitignored)
├── scripts/
│   └── start.py             # CLI entry point
├── src/
│   ├── model_manager.py     # Model download/management
│   ├── inference_engine.py  # llama.cpp inference
│   └── api_server.py        # FastAPI server
├── requirements.txt
└── README.md
```

## Supported Models

| Model | Size | Description |
|-------|------|-------------|
| Qwen-7B-Chat | 4.5 GB | Alibaba's 7B chat model |
| Qwen-7B-Instruct | 4.5 GB | Instruction-tuned Qwen |
| DeepSeek-R1-Distill-Qwen-7B | 4.7 GB | Reasoning model distilled from R1 |
| DeepSeek-R1-Distill-Qwen-14B | 9.0 GB | Larger reasoning model |
| DeepSeek-R1-Distill-Llama-8B | 4.9 GB | Llama-based reasoning model |

## Requirements

- Python 3.10+
- 8GB+ RAM (16GB+ recommended)
- NVIDIA GPU with 8GB+ VRAM (for GPU acceleration)
- ~10GB disk space per model

## License

MIT License# AI-IDE
