# Loyal 6GB Windows CUDA Build (`sm_89` / RTX 4060)

Pre-built Windows x64 CUDA binaries of `llama.cpp` patched with `llama-cpp-explicit-post.patch` to run **LoyalAI/loyal-6gb** (`Qwen3.8-27B` rotated ternary GGUF) locally without compiling from source.

## Download
- Go to **Releases** (or the latest **Actions** workflow artifact) and download `llama-server-loyal-win-cuda.zip`.
- Extract all files (including the bundled CUDA DLLs) into a single folder.

## Quick Start (8GB VRAM / RTX 4060)
The model file is ~6.16 GB. Keep `--ctx-size` at `8192` or `16384` to fit within 8GB VRAM:

```bat
llama-server.exe ^
  --model "loyal-6gb.gguf" ^
  --alias loyal ^
  --ctx-size 16384 ^
  --gpu-layers 99 ^
  --flash-attn on ^
  --jinja ^
  --reasoning-format deepseek ^
  --temp 1.0 ^
  --top-p 0.95 ^
  --top-k 20 ^
  --min-p 0 ^
  --presence-penalty 1.5 ^
  --host 127.0.0.1 ^
  --port 3001
```
