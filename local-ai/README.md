# Local AI on the Pi 5

Small [Ollama](https://ollama.com/) models running on the same Raspberry Pi 5 8GB that hosts the offline library.

**Status (5 December 2026, America/New_York):** Ollama **0.40.19** is installed. A pull of `llama3.2:3b` was started. This write-up does not confirm that the pull finished, and no tokens-per-second numbers were measured. Open WebUI and LAN exposure are **planned**, not done.

This is not a substitute for a dedicated workstation. An 8GB Pi is a small-model box. A separate local-AI machine has been researched for heavier coding and research models; it is not part of this install.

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

## Commands cheat sheet

```bash
ollama --version
systemctl status ollama
ollama pull llama3.2:3b
ollama run llama3.2:3b
ollama list
ollama rm gemma3:1b
```
