# 05 — Benchmarking and Resource Usage

## API Benchmark
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen3:4b-instruct-2507-q4_K_M",
  "prompt": "Explain the difference between TCP and UDP in about 300 words.",
  "stream": false
}'
```

Important returned metrics:
```text
total_duration:       19669576114 ns
eval_count:           345
eval_duration:        19390134000 ns
prompt_eval_count:    24
prompt_eval_duration: 166188000 ns
```

## Tokens per Second
Generation time:
```text
19.390134 seconds
```
Calculation:
```text
345 / 19.390134 ≈ 17.8 tokens/second
```

## GPU Observation
During inference:
```bash
ollama ps
nvidia-smi
```
Observed approximately:
- 92% GPU / 8% CPU model allocation
- 2975 MiB total VRAM usage
- ~2872 MiB attributed to `llama-server`
- GPU temperature around 60°C

## Quality Observation
The 4B model produced useful networking explanations but also demonstrated why LLM output requires validation. In one VLAN design test it generated the Accounting gateway as `192.160.20.1` instead of `192.168.20.1`. This was treated as a useful example of hallucination/generation error rather than blindly trusting model output.

## Conclusion
~17.8 tokens/second provided a comfortable interactive experience on older 4 GB hardware. The result supports the decision to prioritize an efficient 4B Q4 model instead of a larger model that would require substantially more CPU/RAM offload.
