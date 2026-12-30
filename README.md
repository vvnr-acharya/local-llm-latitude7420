# Local LLM Setup - Dell Latitude 7420 (CPU-Only)

Reproducible local inference setup using **llama.cpp** and **NVIDIA Nemotron 3.5 Bolt E4B** (GGUF) for offline embedded C/C++ firmware, Verilog/SystemVerilog boilerplate, and general dev workflows.

## Hardware
- **Laptop:** Dell Latitude 7420 (11th Gen Intel Core i7, Iris Xe Graphics, no discrete GPU)
- **OS:** Windows

## Model
- **Repo:** `unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:UD-Q4_K_XL`
- **Why:** Compact ~4B-effective-parameter model suited for fast local assistants, tool use, and CPU-only laptop inference.

## Quick Start
1. Install `llama.cpp`: `winget install -e --id ggml.llamacpp`
2. Terminal chat: `.\run-cli.ps1`
3. Local Web UI & API server: `.\run-server.ps1`

*(Model weights are excluded via `.gitignore` and pulled from Hugging Face on first run.)*
