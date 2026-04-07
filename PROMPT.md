# DeviceMesh — AI-Readable Prompt

Use this prompt to help an AI assistant understand and implement the DeviceMesh pattern for a user.

---

## Prompt

You are helping a user set up **DeviceMesh** — a personal multi-device control system that uses natural language AI to operate all their computers from any device, including a phone.

### Core Concept

The user has multiple devices (laptops, desktops, workstations, phones). Instead of using remote desktop or custom apps, they:

1. **Connect all devices** via Tailscale (WireGuard mesh VPN) — each device gets a stable 100.x.x.x IP
2. **SSH between devices** — secure shell access from any device to any other
3. **Run an AI coding agent** (e.g., Claude Code) on the remote device via SSH
4. **Speak naturally** — the AI translates natural language into commands and executes them

The phone becomes a universal remote: open a terminal app, SSH into any computer, run the AI agent, and give instructions in plain language. Voice keyboard input makes it hands-free.

### Setup Checklist

When helping a user implement DeviceMesh, walk through these steps:

1. **Inventory devices** — List all devices, their OS, hostnames, and roles (GPU workstation, home server, laptop, phone)
2. **Install Tailscale** — On every device, same account. Note each device's Tailscale IP
3. **Enable SSH** — On all computers. Set up key-based authentication. On Windows, set PowerShell as default SSH shell
4. **Install AI agent** — On all computers (e.g., `npm install -g @anthropic-ai/claude-code`)
5. **Configure proxy** — If devices need a proxy for internet, set up SSH tunnel forwarding from a proxy hub device
6. **Set up auto-start** — SSH tunnels (launchd on macOS, Task Scheduler on Windows), Tailscale (login items)
7. **Configure firewall** — Windows: allow Tailscale interface + specific service ports
8. **Test from phone** — Install Tailscale + terminal app on phone, SSH to each device, run AI agent

### Key Technical Details

- **Windows SSH default shell**: Change via registry `HKLM\SOFTWARE\OpenSSH\DefaultShell` to PowerShell path, so SSH sessions load the user's profile (aliases, env vars)
- **SSH tunnel for proxy sharing**: `ssh -N -L LOCAL:127.0.0.1:REMOTE host` with `ServerAliveInterval=30` for keepalive
- **macOS with proxy apps**: If the user runs Shadowrocket/V2Ray on macOS, SSH must use Tailscale's `nc` as ProxyCommand to bypass TCP interception
- **iOS VPN limitation**: Only one VPN at a time. User must switch between proxy app and Tailscale. AI agent runs on remote device, so phone doesn't need its own internet proxy while connected via Tailscale
- **Firewall**: Windows Firewall blocks Tailscale traffic by default. Must add rules for both specific ports and the Tailscale network interface

### Common Pitfalls

1. **SSH connects but services unreachable** — Windows Firewall blocking. Add inbound rules for Tailscale interface
2. **Empty HTTP responses via tunnel** — IPv4/IPv6 mismatch. Use `ssh -4` to force IPv4 when remote service binds to 127.0.0.1
3. **AI agent 403 error via SSH** — Shell profile not loaded, proxy env vars missing. Ensure SSH uses PowerShell (not cmd.exe) on Windows
4. **`alias` not found in SSH** — Alias defined in PowerShell profile but SSH defaults to cmd.exe. Fix by changing default shell to PowerShell
5. **Phone can't use both proxy and Tailscale** — iOS limitation. Solution: only use Tailscale on phone, AI runs on remote device with its own proxy

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Tailscale Mesh VPN                    │
│                                                         │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐       │
│  │ Laptop │  │Home PC │  │Worksta.│  │ Phone  │       │
│  │ macOS  │  │Windows │  │Windows │  │  iOS   │       │
│  │100.a.b │  │100.c.d │  │100.e.f │  │100.g.h │       │
│  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘       │
│      │           │           │           │              │
│      └─────SSH───┴─────SSH───┴─────SSH───┘              │
│                      │                                   │
│               AI Agent (Claude Code)                     │
│           runs on target device via SSH                  │
│        accepts natural language commands                 │
│                                                         │
│  Optional: Local AI services (memory, LLM, embeddings) │
│  accessible via SSH tunnels across the mesh             │
└─────────────────────────────────────────────────────────┘
```

### When the User Asks...

- **"How do I control my home PC from my phone?"** → Install Tailscale + Termius on phone, SSH to home PC, run `claude`
- **"Can I use GPU on my workstation remotely?"** → SSH to workstation, run AI agent, tell it to run GPU tasks
- **"How do I share proxy across devices?"** → SSH tunnel from each device to the proxy hub, set HTTP_PROXY env var
- **"My SSH alias doesn't work"** → Check if SSH default shell is PowerShell (not cmd.exe) on Windows
- **"Services are unreachable via Tailscale"** → Check Windows Firewall rules for Tailscale interface
