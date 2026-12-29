# Remote coding-agent UI — T3 Code + Tailscale (planned)

[T3 Code](https://t3.codes) is an open-source app for running and controlling coding agents (Claude Code, Codex, and others) on one machine from a desktop app, a web app, or a phone. The plan is to run it headless on the [ThinkCentre M75s](../home-server/) (running Proxmox VE) and reach it over Tailscale, so coding-agent threads can be started, watched, and approved from a laptop or phone without exposing anything to the public internet.

**Status (12 December 2026, America/New_York):** **planned**. Nothing in this section has been installed or tested. This page is a plan, not a completed build.

## Credit

- Software: [pingdotgg/t3code](https://github.com/pingdotgg/t3code) (MIT license) and its site and docs at [t3.codes](https://t3.codes), including the [remote access docs](https://t3.codes/docs/remote-access).
- Related guide: Theo's [CLIProxyAPI hub guide](https://gist.github.com/t3dotgg/59a521d2ee8d70aaf90e280c175072af), which describes linking machines with Tailscale and using T3 Code against agents on a host machine.

Use the upstream docs for current commands and versions; they change often.

## What T3 Code does

- Runs the coding agents on the host machine and gives them one interface. A thread started at a desk can be checked or approved from a phone.
- Connects clients over the local network, Tailscale, or its own T3 Connect relay. Clients can pair directly over a LAN or private network with a one-time pairing link or QR code.
- Supports Tailscale HTTPS: with MagicDNS and HTTPS certificates enabled on the tailnet, the host can be served over Tailscale HTTPS (`t3 serve --tailscale-serve` or `t3 pair --tailscale`). The hosted web app needs an HTTPS endpoint.
- Has Linux x64 and ARM64 builds and a command-line install, so it can run headless on a server.

The agents themselves run on the host and use **that machine's own agent logins** (for example `claude auth login` or `codex login`). T3 Code does not resell model access.

## Where it would run

The **M75s** (running Proxmox VE 9.3-1, installed 28 December 2026; no VMs or containers yet) is the natural host: always on, wired, and more comfortable for several agent threads and project checkouts than the 8GB Pi 5. Its Proxmox networking is done: the earlier install had no Ethernet connected and the wrong IP address, so Proxmox was reinstalled with wired Ethernet connected, and the web UI is reachable on the LAN. The Pi 5 is possible (ARM64 builds exist) but shares 8GB with IIAB and Ollama. The [Galaxy S20](../android-server/) is not a host; a phone is only a client.

## Planned setup checklist

- [x] Finish Proxmox networking on the M75s.
- [ ] Decide whether T3 Code runs in a VM, an LXC container, or a dedicated user account.
- [ ] Install the coding-agent CLIs to be used and sign in to each on the host, using your own accounts.
- [ ] Install T3 Code on the host with the official installer from [t3.codes](https://t3.codes).
- [ ] Install Tailscale on the host and on the phone/laptop, enable MagicDNS and HTTPS certificates on the tailnet.
- [ ] Run the server headless, for example `t3 serve`, and keep it running in the background (a service) so it survives logout.
- [ ] Enable Tailscale HTTPS for the server and create a pairing link with `t3 pair --tailscale`.
- [ ] Pair the laptop or phone app, then test from off the home network with Wi-Fi off.
- [ ] Turn on **Require approval for new devices** in Settings → Sharing & access.

## Security caveats

- **Treat access as full shell control of the host.** Coding agents run commands and edit files as the host user. Anyone who can use T3 Code on that host can effectively do the same. Give it its own user or container, and keep sensitive files and credentials elsewhere.
- **Keep it off the public internet.** Do not port-forward T3 Code's port on the router. Reach it only over the LAN or Tailscale.
- **Require approval for new devices.** By default any device signed into the T3 Connect account can connect; requiring approval means a new device must present a short code that an existing device approves. Revoke devices you no longer use.
- **Pairing links are credentials.** Do not share or commit pairing URLs, tokens, or account details.
- **Keep it updated.** T3 Code is still in early versions (0.1.x at the time of writing) and changes quickly.

## Not planned / skipped: CLIProxyAPI

[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) appears in Theo's guide as a proxy that signs in to several AI subscription accounts (Claude Code, Codex, and others) on one home machine and serves them as one API endpoint to other machines over Tailscale. It is **not planned** for this lab:

- **Little benefit here.** It mainly pays off when pooling **multiple paid AI subscriptions across many machines**, which is not this build's situation. T3 Code works fine with the host's normal agent logins.
- **Terms-of-service and account-ban risk.** It stores and reuses subscription sign-in tokens through a third-party proxy. Anthropic's [Claude Code legal and compliance page](https://code.claude.com/docs/en/legal-and-compliance) says subscription (OAuth) sign-in is meant for ordinary use of Claude Code and native Anthropic apps, and that developers may not collect, store, or intermediate Claude.ai credentials or session tokens. OpenAI's [Sign in with ChatGPT terms](https://openai.com/policies/sign-in-with-chatgpt-terms/) prohibit pooling, transferring, or sharing ChatGPT plan usage or authentication tokens. Theo's own guide warns the setup "might get you banned" and "might be against the terms of service."

## Status checklist

| Item | Status |
| --- | --- |
| T3 Code and guide reviewed | Documented 12 December 2026 |
| M75s Proxmox networking sorted | Done (28 December 2026) |
| Coding-agent CLIs installed and signed in on host | Planned |
| T3 Code installed headless | Planned |
| Tailscale HTTPS and pairing | Planned |
| Require approval for new devices | Planned |
| CLIProxyAPI | Not planned / skipped |
