# Local AI Homelab

Self-hosted local LLM environment built on repurposed laptop hardware using Ubuntu, Ollama, Qwen3, Docker, and Open WebUI.

![Local AI Homelab](diagrams/local-ai-architecture.png)

## Project Goal
Build and optimize a private local AI server while gaining hands-on experience with Linux administration, GPU inference, model quantization, Docker, container networking, REST APIs, storage management, benchmarking, and troubleshooting.

## Hardware & Model
| Component | Configuration |
|---|---|
| Laptop | Dell G3 3579 |
| CPU | 8th Gen Intel Core i7 |
| GPU | NVIDIA GeForce GTX 1050 Ti, 4 GB VRAM |
| RAM | 32 GB DDR4 |
| OS | Ubuntu Linux |
| Model storage | `/mnt/storage/ollama/models` |
| Model | `qwen3:4b-instruct-2507-q4_K_M` |
| Quantization | Q4_K_M |
| Configured context | 4096 tokens |

## Architecture
Browser → Open WebUI (Docker, port 3000) → `host.docker.internal:11434` → Ollama system service → Qwen3 → NVIDIA GPU.

Ollama runs natively on Ubuntu while Open WebUI is containerized. Model files are stored on the secondary drive rather than the OS SSD.

## Performance Baseline
- Model allocation: **92% GPU / 8% CPU** during initial test
- VRAM use: approximately **2.9 GB / 4 GB**
- Generation benchmark: **~17.8 tokens/second**
- 345 generated tokens in approximately **19.39 seconds**
- GPU temperature observed around **60°C** during testing

## Key Troubleshooting Wins
- Resolved Docker-to-host connectivity when Ollama was bound only to `127.0.0.1`.
- Migrated existing model files after changing `OLLAMA_MODELS` to the secondary drive.
- Diagnosed an Open WebUI context-size error caused by unnecessary tool/context injection rather than the user's small prompt.

## Documentation
- [Hardware and design](docs/01-hardware.md)
- [Ollama installation](docs/02-ollama-installation.md)
- [Model configuration](docs/03-model-configuration.md)
- [Docker and Open WebUI](docs/04-docker-open-webui.md)
- [Benchmarking](docs/05-benchmarking.md)
- [Troubleshooting](docs/06-troubleshooting.md)


## Screenshots

### Open WebUI

Qwen3 4B Instruct running through the browser-based Open WebUI interface.

![Open WebUI running Qwen3](screenshots/open-webui.png)

### GPU Offload

`ollama ps` confirms **92% GPU / 8% CPU** processing with a 4096-token context.

![Ollama GPU offload](screenshots/ollama-ps.png)

### GPU Usage During Inference

During active generation, the GTX 1050 Ti used approximately **2.99 GB of 4 GB VRAM** and reached **85% GPU utilization**.

![NVIDIA GPU during inference](screenshots/nvidia-smi-generation.png)

After the model unloaded, VRAM usage returned to approximately **101 MiB**.

![NVIDIA GPU idle](screenshots/nvidia-smi-idle.png)

### Docker Health

Open WebUI runs as a Docker container and reports a **healthy** status, with host port `3000` mapped to container port `8080`.

![Open WebUI Docker container](screenshots/docker-ps.png)


## Skills Demonstrated
Linux administration, systemd, Docker Engine, container networking, persistent volumes, Ollama, local LLM deployment, Q4 quantization, CUDA/NVIDIA monitoring, REST API testing, Linux storage and permissions, performance benchmarking, and technical troubleshooting.

## Future Enhancements
- Docker Compose deployment
- RAG/local document search
- Additional model and quantization benchmarks
- Python client using the Ollama API
- Resource monitoring and health checks
- Automated deployment scripts

## Security Note
This project is currently intended for local use. Ollama was rebound from loopback so the Docker container could reach it; network/firewall exposure should be reviewed before using the host on untrusted networks or enabling LAN access.
