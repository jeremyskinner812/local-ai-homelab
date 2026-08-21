# 06 — Troubleshooting Journal

## 1. Open WebUI Could Not Reach Ollama
### Symptom
Open WebUI logs contained:
```text
Cannot connect to host host.docker.internal:11434
Connect call failed ('172.17.0.1', 11434)
```

### Investigation
```bash
sudo ss -lntp | grep 11434
```
Ollama was listening on:
```text
127.0.0.1:11434
```

### Root Cause
`127.0.0.1` is the host loopback interface. The Docker container reached the host through Docker's gateway, not the host loopback address.

### Fix
Added to the Ollama systemd override:
```ini
Environment="OLLAMA_HOST=0.0.0.0:11434"
```
Then:
```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```
Verification showed:
```text
*:11434
```

---

## 2. Docker Reached Ollama but No Models Appeared
### Symptom
```bash
docker exec open-webui curl http://host.docker.internal:11434/api/tags
```
returned:
```json
{"models":[]}
```

### Investigation
```bash
ollama list
sudo du -sh /usr/share/ollama/.ollama/models
sudo du -sh /mnt/storage/ollama/models
```
Results showed approximately 2.4 GB in the old default location and only 12 KB in the new location.

### Root Cause
Changing `OLLAMA_MODELS` changed where the service looked for models, but the already-downloaded model had not moved.

### Fix
```bash
sudo systemctl stop ollama
sudo cp -a /usr/share/ollama/.ollama/models/. /mnt/storage/ollama/models/
sudo chown -R ollama:ollama /mnt/storage/ollama
sudo systemctl start ollama
```

### Verification
```bash
ollama list
docker exec open-webui curl http://host.docker.internal:11434/api/tags
```
Both then returned Qwen3.

---

## 3. Tiny Prompt Exceeded 4096-Token Context
### Symptom
Open WebUI returned:
```text
request (5665 tokens) exceeds the available context size (4096 tokens)
```
although the visible prompt was only asking for a joke.

### Root Cause
Additional Open WebUI tool/SVG context was being injected into the request.

### Resolution
Started a clean chat and disabled unnecessary tools. The same small prompt then worked without increasing context length.

### Lesson
Do not assume a context-size error means the user's visible prompt is large. Inspect system prompts, chat history, tools, document context, and other middleware before increasing model memory requirements.
