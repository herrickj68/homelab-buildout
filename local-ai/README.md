# Local AI on the Pi 5

Small [Ollama](https://ollama.com/) models running on the same Raspberry Pi 5 8GB that hosts the offline library.

**Status (5 December 2026, America/New_York):** Ollama **0.40.19** is installed. A pull of `llama3.2:3b` was started. This write-up does not confirm that the pull finished, and no tokens-per-second numbers were measured. Open WebUI and LAN exposure are **planned**, not done.

This is not a substitute for a dedicated workstation. An 8GB Pi is a small-model box. A separate local-AI machine has been researched for heavier coding and research models; it is not part of this install. A separate build for larger local models paired with a computer-use agent is planned in [ai-agent-box/](../ai-agent-box/); no equipment has been chosen for it.

## Install (what actually happened)

A folder under `/usr/share/ollama` was visible in the file manager with a lock on it, but `ollama` was `command not found` in the terminal. That folder was left over from a partial or browser download. Downloading Ollama in a browser does not put the binary on your `PATH`.

The fix was the official installer:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

After it finished, a **new** terminal showed:

```text
ollama --version
# 0.40.19
```

Useful checks:

```bash
systemctl status ollama    # should be active
ollama list
```

### The lock on `/usr/share/ollama` is normal

That directory is owned by the `ollama` service user, so a regular desktop account cannot browse it. Ollama itself can. It is where model blobs are stored. You do not need to open it; use the `ollama` CLI.

## Models that fit 8GB

These are the models recommended for this Pi. Only `llama3.2:3b` was actually started. The others are **untested on this hardware**.

| Model | Approx. download | Notes |
| --- | --- | --- |
| `llama3.2:3b` | ~2 GB | Pull started. Sensible first model. |
| `gemma3:4b` | larger than 3B | Suggested as the smartest fit; expect it to be slower. Untested here. |
| `qwen2.5:3b` | ~2 GB class | Suggested for facts and coding. Untested here. |
| `gemma3:1b` | smallest | Suggested when you want speed over depth. Untested here. |

```bash
ollama run llama3.2:3b
# First run downloads the model, then drops you at a >>> prompt.
# Type /bye to exit.

ollama list
ollama rm MODEL_NAME
```

There is plenty of disk (the NVMe had on the order of 372 GB free when this was discussed). Memory is the real limit. Do not expect 8B-class or larger models to run well on this board. On battery-powered cyberdeck use, plan to leave Ollama off.

## Planned: chat from other devices on the LAN

Two pieces still to do. Neither has been installed or tested on this Pi.

### 1. Listen on the LAN

By default Ollama may only listen on localhost. A systemd drop-in can make it reachable on the private network. An example file is in [`ollama-systemd-override.conf.example`](ollama-systemd-override.conf.example).

```bash
sudo systemctl edit ollama
# add the Environment line from the example, save, then:
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

`OLLAMA_HOST=0.0.0.0:11434` listens on every interface. Keep this on a private LAN (planned VLAN 20 once the switch exists). **Do not port-forward 11434** to the internet.

### 2. Open WebUI

[Open WebUI](https://openwebui.com/) is the planned browser chat front end, so phones and laptops can use the local model the way they would use a hosted chat site. Follow the project's current Docker or install docs; this repo does not ship a compose file that has been tested on this Pi.

8GB is tight if a 3B/4B model and a containerized UI are running at once. Treat memory pressure as a real risk and verify it on the machine rather than assuming it will be fine.

## Saving RAM: KV cache settings

**Status (9 December 2026, America/New_York):** **planned**. These settings have not been applied or tested on this Pi or on the M75s.

While a model is loaded, Ollama also keeps a **K/V cache**: the model's working memory of the conversation so far. It grows with the context size (`num_ctx`), so a long context can use a lot of RAM on top of the model weights. Ollama can store that cache at lower precision to shrink it.

### The two settings

From the Ollama FAQ ([Enable Flash Attention](https://docs.ollama.com/faq#how-can-i-enable-flash-attention) and [K/V cache quantization](https://docs.ollama.com/faq#how-can-i-set-the-quantization-type-for-the-k/v-cache)), checked 9 December 2026:

| Variable | Value to use | What it does |
| --- | --- | --- |
| `OLLAMA_FLASH_ATTENTION` | `1` | Forces Flash Attention on. Ollama already turns it on automatically when the backend supports it (its CPU backend is supported). `0` disables it. |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | 8-bit K/V cache. Uses **about half** the memory of the default `f16`, with a very small loss in precision that usually isn't noticeable. |
| `OLLAMA_KV_CACHE_TYPE` | `q4_0` (optional) | 4-bit K/V cache. Uses **about a quarter** of the default memory, with a small-to-medium loss in precision that can be more noticeable at long context sizes. |

Caveats from the same docs and the underlying llama.cpp engine:

- **Quantized cache needs Flash Attention.** A quantized *V* (value) cache only works with Flash Attention. `OLLAMA_KV_CACHE_TYPE` sets both K and V to the same type. If Flash Attention is off or unsupported, the model can fail to load with an error like `quantized V cache requires flash_attn to be enabled`. Setting `OLLAMA_FLASH_ATTENTION=1` alongside the cache type avoids that for supported models.
- **Model support varies.** Most modern models support Flash Attention, but not every model does (some model families are known to force it off). If a model won't load after the change, remove the KV cache line, restart, and test again.
- **Global setting.** `OLLAMA_KV_CACHE_TYPE` applies to every model the server runs.
- **Quality.** Ollama notes that models with a high grouped-query attention (GQA) count, such as Qwen2, can lose more precision from cache quantization. Start with `q8_0`; only try `q4_0` if memory is still tight, and compare answers.

### How to set it (systemd)

Same drop-in used for the LAN listener above. An example that includes these lines is in [`ollama-systemd-override.conf.example`](ollama-systemd-override.conf.example).

```bash
sudo systemctl edit ollama
```

Add under `[Service]`:

```ini
[Service]
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
```

Then reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Check that it took effect and watch memory:

```bash
systemctl show ollama --property=Environment
journalctl -u ollama --since "5 minutes ago" | grep -i -E "flash|kv|cache"
ollama ps
free -h
```

### Keep the context modest too

The KV cache grows with context length, so the cache type is only half the story.

- Ollama's default context window is **4096 tokens**.
- Per request: `"options": { "num_ctx": 4096 }` in the API, or `/set parameter num_ctx 4096` in `ollama run`.
- Server-wide: `Environment="OLLAMA_CONTEXT_LENGTH=4096"` in the same drop-in.
- Parallel requests multiply the context: Ollama notes that a 2K context with 4 parallel requests becomes an 8K context with extra memory. Keep `OLLAMA_NUM_PARALLEL` at 1 on a small box.

**On the 8 GB Pi**, the RAM is shared with the OS, [Internet in a Box](../pi-offline-box/), and possibly the [planned Jellyfin/Immich stack](../self-hosted-media/). `q8_0` plus a 2K–4K context is the sensible starting point.

**On the [M75s (running Proxmox VE)](../home-server/)**, there is more headroom (four DIMM slots), but the same settings still leave more RAM for VMs, containers, and photo/media services if a model runs there.

## Considered, not applicable: MiniMax MFlashKV

[MiniMax MFlashKV](https://github.com/MiniMax-AI/MFlashKV) is a low-level library that lets accelerator kernels read and write 4 KiB blocks directly on an NVMe SSD, which can be used to offload KV cache to SSD. Its build requirements list a **Hopper-or-newer NVIDIA GPU** plus a RoCEv2 network card and NVIDIA's DOCA stack (CUDA path, Linux x86-64), or a **Huawei Ascend 950** accelerator (Ascend path). Its SSD-side kernel module also takes exclusive control of the NVMe controller it uses.

The Pi 5 (ARM, no discrete GPU) and the M75s (AMD Ryzen with integrated Radeon graphics) have neither. **Not applicable to this hardware.** The Ollama settings above are the practical way to save KV cache memory here.

## Commands cheat sheet

```bash
ollama --version
systemctl status ollama
ollama pull llama3.2:3b
ollama run llama3.2:3b
ollama list
ollama rm gemma3:1b
```
