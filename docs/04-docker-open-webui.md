# 04 — Docker and Open WebUI

## Docker Installation
Docker Engine was installed from Docker's official Ubuntu APT repository. Core packages included:
```text
docker-ce
docker-ce-cli
containerd.io
docker-buildx-plugin
docker-compose-plugin
```

After installation:
```bash
sudo systemctl status docker --no-pager
sudo docker run hello-world
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```

## Open WebUI Container
```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

## What the Options Do
- `-p 3000:8080`: maps host port 3000 to the WebUI container.
- `--add-host=...`: maps `host.docker.internal` to Docker's host gateway on Linux.
- `OLLAMA_BASE_URL`: tells Open WebUI where the Ollama API is located.
- `-v open-webui:/app/backend/data`: persistent WebUI data.
- `--restart always`: restarts the container automatically.

## Verification
```bash
docker ps
docker logs --tail 20 open-webui
docker exec open-webui curl http://host.docker.internal:11434/api/tags
```
Final container state reported `healthy`, and the API test returned the installed Qwen model.

Open locally in a browser:
```text
http://localhost:3000
```
