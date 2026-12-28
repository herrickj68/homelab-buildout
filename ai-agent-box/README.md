# Local AI agent box — Qwen + NVIDIA NOCA (planned, separate build)

A dedicated local machine for running larger open-source models (such as Qwen 4 35B through [`llama.cpp`](https://github.com/ggml-org/llama.cpp)) together with **NVIDIA NOCA**, an open-source computer-use agent, inside an isolated VM. The agent would handle short, repetitive browser and desktop tasks. This is a **separate future build**, not part of the [Raspberry Pi 5](../pi-offline-box/) or the planned [ThinkCentre M75s Proxmox server](../home-server/).

**Status (28 December 2026, America/New_York):** **planned (separate future build — no specific equipment selected or purchased yet).** Nothing in this section has been bought, installed, or tested. This page is a plan, not a completed build.

## Goal

- Run open-source models locally, such as Qwen 4 35B served by `llama.cpp`, without sending prompts to a hosted service.
- Pair that local model with NVIDIA NOCA, a computer-use agent that looks at the screen and operates a browser or desktop, running inside its own isolated VM.
- Use it for short, repetitive, low-stakes tasks such as form filling, folder sorting, and collecting prices.
- Keep this workload on its own machine, separate from the Pi 5 (offline library and small-model AI) and the M75s (media, photos, and network services).

## Credit / reference

- Idea: the Instagram reel by [@aiforsavages](https://www.instagram.com/reel/DhZdxeQChoZ/), 25 December 2026, which pairs a discrete GPU and 32GB of RAM to run Qwen 4 35B through `llama.cpp` and then runs NVIDIA NOCA against that local model.
- Model server: [`llama.cpp`](https://github.com/ggml-org/llama.cpp).
- Model: Qwen 4 35B, described in the reel as 35B total / 3B active parameters, with a model file of about 35GB.
- Agent: NVIDIA NOCA, NVIDIA's open-source computer-use agent.

Use the upstream projects for current commands, model files, and requirements; they change often. This page adapts the idea to this lab and does not copy the reel's commands.

## Why it is a separate build

- **The M75s cannot fit the GPU.** The planned ThinkCentre M75s Gen 2 is a small-form-factor (SFF) case. Its low-profile PCIe x16 slot (under 155mm long and under 68mm tall) cannot fit a standard full-height GPU with 12GB or more of VRAM. Even a low-profile RTX 3060 12GB is about 174mm long, so it is too long for that slot. See the [M75s hardware limits](../home-server/).
- **Keep heavy workloads off the main server.** Large local models and computer-use VMs use a lot of RAM, disk, and CPU/GPU time. Keeping them on a separate machine avoids crowding the media, photo, and network services planned for the M75s.
- **The Pi 5 is too small.** The [Pi 5](../local-ai/) is an 8GB small-model box and is not a candidate for this.

A slower, CPU-only experiment on the M75s was discussed as a possibility, but it is not the plan recorded here. This page covers only the separate machine.

## Target hardware profile (TBD — no specific parts chosen)

No chassis, GPU, memory, or storage has been selected or purchased. The profile below describes what the build would need, not a shopping list.

| Part | Target | Notes |
| --- | --- | --- |
| Chassis and power | Standard full-height tower with a full-height PCIe x16 slot and a power supply sized for a discrete GPU | TBD |
| GPU | Discrete GPU with 12GB+ VRAM | The reference reel uses an RTX 3060 12GB (about $500) as a baseline example, not a locked-in pick. TBD |
| System RAM | 32GB+ | Lets a large model be split across GPU, RAM, and SSD, with room left for the VM. TBD |
| Storage | Dedicated SSD space for model weights (about 35GB+ per model) and NOCA VM images | TBD |

## Planned software stack and workflow

1. **Model server.** `llama.cpp` serves the local model on a LAN/local endpoint (for example port `8082`, as in the reel).
2. **Agent VM.** NVIDIA NOCA is pointed at that local endpoint and runs inside an isolated VM. In the reference setup, `noca vm create` uses Multipass and Docker to build that VM.
3. **First tasks.** Start with short, low-stakes tasks (form filling, folder sorting, price collection), with approval prompts enabled, and review what the agent did before trusting it with longer jobs.

None of this has been installed or tested.

## Security and practical caveats

- **Keep it off the public internet.** Reach the model server and the agent only over the LAN or Tailscale. Never port-forward `llama.cpp` or any agent port on the router.
- **A VM is not a privacy boundary for what the agent sees.** Even inside its own VM, a computer-use agent sees everything on its VM screen, including untrusted web pages. Keep sensitive credentials, personal accounts, and main-machine files out of that VM.
- **Approval prompts.** Leave approval prompts on, especially while the setup is new.
- **Untrusted pages.** A web page can contain instructions aimed at the agent. Treat anything the agent reads online as untrusted input.
- **Placeholders only.** If endpoints or credentials are ever written down, use `CHANGE_ME`; do not commit real values.

## Status checklist

| Item | Status |
| --- | --- |
| Reference reel reviewed | Documented 28 December 2026 |
| Chassis / tower | TBD; not selected or purchased |
| Discrete GPU (12GB+ VRAM) | TBD; not selected or purchased |
| System RAM (32GB+) | TBD; not selected or purchased |
| SSD storage for models and VM images | TBD; not selected or purchased |
| `llama.cpp` model server | Planned |
| Qwen 4 35B (or similar) model | Planned; not downloaded |
| NVIDIA NOCA in an isolated VM | Planned |
| Approval prompts and first low-stakes tasks | Planned |
| LAN or Tailscale only (no port forwarding) | Planned |
