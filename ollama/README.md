# Ollama with Open WebUI

![Ollama](https://i.4lt.ca/git/ollama.png)

## Overview

Run large language models locally, with Open WebUI as the chat front end. One compose file covers three backends. Each has a `*_REPLICAS` env var: set the one you want to `1` and the others to `0`.

| Env var               | Service      | Backend                        | Needs NVIDIA GPU |
|-----------------------|--------------|--------------------------------|------------------|
| `OLLAMA_CPU_REPLICAS` | `ollama-cpu` | Ollama on CPU                  | No               |
| `OLLAMA_GPU_REPLICAS` | `ollama-gpu` | Ollama on GPU                  | Yes              |
| `LLAMACPP_REPLICAS`   | `llamacpp`   | llama.cpp `llama-server` (GPU) | Yes              |

Pick **one** (default: CPU). A service at `0` creates no container, so CPU-only hosts never touch the NVIDIA runtime. Open WebUI (`webui`) always starts.

## Project Details

-   **Ollama:** [ollama/ollama](https://hub.docker.com/r/ollama/ollama) · [Models](https://ollama.com/search)
-   **llama.cpp:** [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) · image `ghcr.io/ggml-org/llama.cpp:server-cuda`
-   **Open WebUI:** [open-webui/open-webui](https://github.com/open-webui/open-webui)
-   **Reverse Proxy Port:** `8080` (webui) · `11434` (Ollama API) · `8080` in-container / `8081` host (llama.cpp API)

## Getting Started

1. GPU backends only: install the NVIDIA driver, CUDA and `nvidia-container-toolkit` on the host.
2. Set one `*_REPLICAS` var to `1` (the others `0`), and set `WEBUI_SECRET_KEY` (`openssl rand -hex 32`) in your env.
3. Start: `docker compose up -d`
4. Open http://localhost:8080 and create the admin account. The first user to sign up becomes admin.
5. Ollama: pull a model (`docker compose exec ollama-cpu ollama pull llama3.1:8b`, or `ollama-gpu`), or pull one from the WebUI model picker.
   llama.cpp: the model in `LLAMACPP_MODEL` downloads on first start. Watch progress with `docker compose logs -f llamacpp`.

To switch backends, flip the `*_REPLICAS` values and redeploy. Compose scales the old backend down to zero and starts the new one.

## Environment Variable Notes

    OLLAMA_CPU_REPLICAS / OLLAMA_GPU_REPLICAS / LLAMACPP_REPLICAS – 1 = run, 0 = off. Exactly one should be 1. Never above 1 (fixed host ports would clash)
    WEBUI_SECRET_KEY – required; secures sessions/cookies. openssl rand -hex 32
    WEBUI_URL – public URL of the WebUI, including scheme, e.g. https://ollama.example.com
    WEBUI_PORT – default 8080
    OLLAMA_KEEP_ALIVE – default 5m; how long a model stays loaded after use. 0 = unload immediately (slow next request), -1 = forever
    OLLAMA_PORT – default 11434
    LLAMACPP_MODEL – Hugging Face GGUF repo[:quant], default bartowski/Meta-Llama-3.1-8B-Instruct-GGUF:Q4_K_M
    LLAMACPP_CTX_SIZE – context length, default 8192. Higher uses more VRAM
    LLAMACPP_PORT – host port for the llama.cpp API, default 8081
    *_IMAGE / *_RESTART – image tag and restart policy per service

## Volume Notes

    /data/ollama        → /root/.ollama            Ollama models (shared by ollama-cpu and ollama-gpu)
    /data/llamacpp      → /models                  llama.cpp download cache (LLAMA_CACHE + HF_HUB_CACHE)
    /data/webui/cache   → /root/.cache             Open WebUI cache (embedding models etc.)
    /data/webui/data    → /app/backend/data        Open WebUI database: users, chats, settings. Back this up

## Network Notes

Requires proxy network. Services also share a bridge network called `internal`. Both Ollama services carry the network alias `ollama`, so WebUI always reaches `http://ollama:11434` no matter which backend is running.

## Docker Run

```bash
# Ollama (add --gpus=all for GPU)
docker run -d --name ollama -p 11434:11434 \
  -v /data/ollama:/root/.ollama \
  ollama/ollama:latest

# Open WebUI
docker run -d --name open-webui -p 8080:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e WEBUI_SECRET_KEY=ChangeThisPassword \
  -v /data/webui/cache:/root/.cache \
  -v /data/webui/data:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

## Additional Notes / Gotchas

- **WebUI connections:** WebUI is wired to both Ollama (`http://ollama:11434`) and llama.cpp (an OpenAI-compatible connection at `http://llamacpp:8080/v1`). Whichever backend isn't running shows as an unreachable connection. That's expected and harmless.
- **Settings stick after first start:** Open WebUI saves connection URLs in its database on first start and ignores env changes after that. Change them under Admin Settings → Connections.
- **llama.cpp serves one model at a time:** it loads only the model in `LLAMACPP_MODEL`. To change it, edit the variable and redeploy. Old downloads stay in `/data/llamacpp` until you delete them.
- **llama.cpp cache layout:** current llama.cpp builds store `-hf` downloads in the Hugging Face hub layout (`models--org--repo/blobs`, `snapshots`) rather than loose `.gguf` files. Delete a model's `models--…` folder to reclaim space.
- **llama.cpp and Ollama use different model formats:** llama.cpp uses plain GGUF files, while Ollama keeps its own blob store, so they don't share downloaded models.
- **Unpinned images:** `latest`/`main` tags drift. Pin them in `*_IMAGE` if an update breaks something.

### Ollama cheatsheet

```bash
alias ollamac="docker compose exec ollama-gpu ollama"   # or ollama-cpu

ollamac pull llama3.1:8b       # add a model
ollamac list                   # list models
ollamac rm <model>             # remove
ollamac run <model> "What is Star Trek?"
ollamac ps                     # what's loaded
ollamac stop <model>           # unload from memory

curl http://ollama.lan:11434/api/tags          # Ollama API
curl http://ollama.lan:8081/v1/models          # llama.cpp API
```

### Recommended pulls

Chosen for an NVIDIA GeForce RTX 5060 Ti (16 GB). Your GPU may vary. On CPU, stick to models of 8B or smaller.

```
Prompts for InvokeAI:    llama3.1:8b, mistral:7b-instruct
Code:                    qwen2.5-coder:7b-instruct, deepseek-coder:6.7b-instruct, codellama:13b-code
Writing:                 llama3.1:8b, openhermes:7b
n8n agents (tool use):   qwen2.5-coder:7b-instruct, llama3.1:8b-instruct
Summarizing / RAG:       granite3.2:8b-instruct, bge-m3 (embeddings)
```

## Dockhand Stack, Deploy from Git

Cookbooks Repository
stackname: ollama
Compose file path: ollama/compose.yaml
Additional env file (optional): ollama/sample.env

Then "Load" ollama/sample.env into the Environmental variables in dockhand and set the `*_REPLICAS` vars for this host.

Dockhand doesn't support Compose profiles ([issue #1030](https://github.com/Finsys/dockhand/issues/1030)), which is why this stack uses replica counts instead.

Create the Stack
