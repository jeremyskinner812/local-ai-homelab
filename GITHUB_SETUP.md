# GitHub Repository Setup

## Suggested Repository Name
`local-ai-homelab`

## Suggested Description
Self-hosted local AI homelab using Ubuntu, Ollama, Qwen3, Docker, Open WebUI, and NVIDIA GPU acceleration on repurposed hardware.

## Suggested Topics
`local-ai` `ollama` `qwen` `docker` `open-webui` `ubuntu` `nvidia` `llm` `homelab` `linux` `gpu` `ai`

## Suggested Screenshots to Add
Place sanitized screenshots in `screenshots/`:
- `open-webui.png` — successful Qwen response in browser
- `ollama-ps.png` — CPU/GPU split while loaded
- `nvidia-smi.png` — VRAM/GPU usage during inference
- `docker-ps.png` — Open WebUI showing healthy
- `lsblk.png` — storage layout

Do not include passwords, email addresses, tokens, API keys, private IP information you do not want public, browser bookmarks, or unrelated personal information.

## Initial Git Commands
```bash
cd local-ai-homelab
git init
git add .
git commit -m "Document local AI homelab deployment"
git branch -M main
```

After creating the empty GitHub repository, add the remote URL shown by GitHub and push:
```bash
git remote add origin <YOUR-GITHUB-REPOSITORY-URL>
git push -u origin main
```
