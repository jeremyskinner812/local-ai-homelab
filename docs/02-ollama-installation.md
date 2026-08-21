# 02 — Ollama Installation and Service Configuration

## Install Ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version
```

## Create Dedicated Model Storage
```bash
sudo mkdir -p /mnt/storage/ollama/models
sudo chown -R ollama:ollama /mnt/storage/ollama
```

## systemd Override
The final override is:
```ini
[Service]
Environment="OLLAMA_MODELS=/mnt/storage/ollama/models"
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

It was written to:
```text
/etc/systemd/system/ollama.service.d/override.conf
```

A reproducible way to create it:
```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/override.conf > /dev/null <<'EOF2'
[Service]
Environment="OLLAMA_MODELS=/mnt/storage/ollama/models"
Environment="OLLAMA_HOST=0.0.0.0:11434"
EOF2
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

## Verify Service/API
```bash
systemctl status ollama --no-pager
curl http://localhost:11434/api/tags
sudo ss -lntp | grep 11434
```

`OLLAMA_HOST=0.0.0.0:11434` was required so the Dockerized Open WebUI could reach the native Ollama service through the Docker host gateway. See the security note in the README before exposing the host to other networks.
