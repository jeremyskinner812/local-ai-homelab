# 03 — Qwen3 Model Configuration

## Selected Model
```text
qwen3:4b-instruct-2507-q4_K_M
```

## Pull Model
```bash
ollama pull qwen3:4b-instruct-2507-q4_K_M
```

## Verify
```bash
ollama list
du -sh /mnt/storage/ollama/models
```
Observed model size in Ollama: approximately 2.5 GB; storage directory used approximately 2.4 GB.

## Run
```bash
ollama run qwen3:4b-instruct-2507-q4_K_M
```

## GPU Offload Check
With the model loaded:
```bash
ollama ps
nvidia-smi
```
Initial observation:
```text
PROCESSOR: 8%/92% CPU/GPU
CONTEXT:   4096
VRAM:      ~2975 MiB / 4096 MiB
```

## Why Q4_K_M?
The goal was not to run the largest possible model. The goal was to find a practical model for 4 GB VRAM that remained responsive while Ubuntu and a browser were also usable. Q4_K_M provided a useful compromise between memory requirements and model quality.

## Context Length
The deployment began at 4096 tokens to reduce memory pressure. A later Open WebUI error showed a 5665-token request exceeding this setting, but the visible user prompt was tiny. The root cause was extra tool/context injection, so the tool was disabled instead of immediately increasing context and consuming more memory.
