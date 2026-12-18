# LLAMA.CPP

llama.cpp.md : compilation et installation manuelle  
start-llama-server.sh : script pour lancer unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M


## Current Tests

```bash
llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
--host 127.0.0.1 --port 8080 \
--jinja \
-ngl 99 \
--n-cpu-moe 40 \
-fa on \
-ctk q8_0 -ctv q8_0 \
--ctx-size 16384 \
--cache-reuse 256 --defrag-thold 0.1 \
--no-context-shift \
-b 2048 -ub 512 \
--parallel 1 \
-t 6 --threads-batch 8 \
--temp 0.7 --top-p 0.8 --top-k 20 --min-p 0 \
--presence-penalty 0 \
--mlock

```
