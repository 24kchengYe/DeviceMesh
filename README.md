# DeviceMesh

**One voice, all devices.** Use natural language to control any computer from any device — phone, laptop, or workstation.

No remote desktop. No custom apps. No cloud dependency. Just AI + SSH + a virtual LAN.

## The Idea

You have multiple devices — a laptop, a home PC, a workstation, a phone. Each has its own capabilities: GPU, local AI models, development environments. But controlling them means context-switching between screens, remembering commands, and juggling connections.

**DeviceMesh unifies all your devices into one AI-controlled network.** You speak naturally to an AI agent on any device, and it executes across your entire fleet.

```
You (natural language)
  │
  └─→ Any Terminal (phone/laptop/tablet)
        │
        └─→ SSH into any device
              │
              └─→ AI Agent (e.g. Claude Code)
                    │
                    ├─→ Run GPU tasks on workstation
                    ├─→ Manage services on home server
                    ├─→ Push code from laptop
                    └─→ Query local AI / memory systems
```

## Architecture

### Layer 1: Virtual LAN (Tailscale)

[Tailscale](https://tailscale.com) creates a WireGuard-based mesh VPN across all devices. Each device gets a stable private IP (100.x.x.x), enabling direct peer-to-peer connections regardless of NAT or firewall.

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Laptop  │   │ Home PC  │   │Workstation│   │  Phone   │
│100.x.x.1 │◄─►│100.x.x.2 │◄─►│100.x.x.3 │◄─►│100.x.x.4 │
└──────────┘   └──────────┘   └──────────┘   └──────────┘
                    Tailscale Mesh Network
```

**Why Tailscale:**
- Zero-config networking: no port forwarding, no dynamic DNS
- Works across NAT, firewalls, cellular networks
- Encrypted WireGuard tunnels, peer-to-peer (no relay)
- Clients for macOS, Windows, Linux, iOS, Android

### Layer 2: SSH Access

SSH provides secure shell access between all devices. Combined with Tailscale, you get passwordless, encrypted connections from anywhere.

**Key configurations:**
- Use SSH key authentication (no passwords)
- Windows: set PowerShell as default SSH shell for consistent experience
- Proxy-aware SSH config for environments with network restrictions

#### Windows: Set PowerShell as Default SSH Shell

```powershell
# Run as Administrator
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell `
  -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
  -PropertyType String -Force
```

This ensures SSH sessions load your PowerShell profile (aliases, environment variables, etc.).

#### PowerShell Profile Setup

```powershell
# Edit profile: notepad $PROFILE
# Add AI agent alias (example with Claude Code):
function cc { claude --dangerously-skip-permissions @args }

# Add proxy if needed:
$env:HTTP_PROXY = "http://127.0.0.1:PORT"
$env:HTTPS_PROXY = "http://127.0.0.1:PORT"
```

### Layer 3: AI Agent

An AI coding agent (e.g., Claude Code) acts as the natural language interface. You describe what you want in plain language, and the agent translates it into commands, scripts, and operations.

**What this enables:**
- "Check if the GPU training job is done on the workstation"
- "Start the web server on the home PC"
- "Pull the latest code and run tests"
- "Search my notes for that paper about urban resilience"

The AI agent runs on the **remote device**, using that device's compute, network, and local resources. Your phone/laptop is just the input terminal.

### Layer 4: Local AI Services (Optional)

For advanced setups, run local AI services on your home PC or workstation:

- **Local memory system** (e.g., [MemoMind](https://github.com/24kchengYe/MemoMind)) for persistent AI memory
- **Local LLM inference** for private, offline AI
- **Local embedding models** for semantic search

These services are accessed via the same Tailscale network, either directly or through SSH tunnels.

## Setup Guide

### Prerequisites

- 2+ devices (any mix of macOS, Windows, Linux, iOS, Android)
- [Tailscale](https://tailscale.com) account (free for personal use)
- SSH server enabled on each computer
- An AI coding agent installed on each computer (e.g., Claude Code)

### Step 1: Install Tailscale on All Devices

| Platform | Install |
|----------|---------|
| macOS | `brew install tailscale` or App Store |
| Windows | [Download installer](https://tailscale.com/download/windows) |
| Linux | [Install guide](https://tailscale.com/download/linux) |
| iOS | App Store → "Tailscale" |
| Android | Play Store → "Tailscale" |

Log in with the same account on all devices. Each device gets a 100.x.x.x IP.

### Step 2: Enable & Configure SSH

**macOS:**
```bash
# System Preferences → Sharing → Remote Login → On
# Or:
sudo systemsetlaunchctl load -w /System/Library/LaunchDaemons/ssh.plist
```

**Windows:**
```powershell
# Install OpenSSH Server (Admin PowerShell)
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

**Set up SSH key authentication:**
```bash
# On your main device, generate a key (if you don't have one)
ssh-keygen -t ed25519

# Copy to each remote device
ssh-copy-id user@100.x.x.x
```

### Step 3: Install AI Agent

Install your preferred AI coding agent on each computer:

```bash
# Example: Claude Code
npm install -g @anthropic-ai/claude-code
```

### Step 4: Configure Proxy (If Needed)

If some devices need a proxy for internet access, you can share one device's proxy across the network via SSH tunnel:

```bash
# Forward local port to remote proxy
ssh -N -L LOCAL_PORT:127.0.0.1:REMOTE_PROXY_PORT user@100.x.x.x
```

Set environment variables in your shell profile:
```bash
export HTTP_PROXY=http://127.0.0.1:LOCAL_PORT
export HTTPS_PROXY=http://127.0.0.1:LOCAL_PORT
```

### Step 5: Auto-Start Services

**macOS (launchd):**
```xml
<!-- ~/Library/LaunchAgents/com.devicemesh.tunnel.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.devicemesh.tunnel</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/ssh</string>
        <string>-N</string>
        <string>-4</string>
        <string>-o</string>
        <string>ServerAliveInterval=30</string>
        <string>-o</string>
        <string>ServerAliveCountMax=3</string>
        <string>-o</string>
        <string>ExitOnForwardFailure=yes</string>
        <string>-L</string>
        <string>LOCAL_PORT:127.0.0.1:REMOTE_PORT</string>
        <string>HOSTNAME</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

**Windows (Task Scheduler or PowerShell profile):**
```powershell
# In $PROFILE, add SSH tunnel on shell start
if (-not (Get-NetTCPConnection -LocalPort LOCAL_PORT -ErrorAction SilentlyContinue)) {
    Start-Process ssh -ArgumentList "-N -L LOCAL_PORT:127.0.0.1:REMOTE_PORT HOSTNAME" -WindowStyle Hidden
}
```

### Step 6: Windows Firewall

Allow inbound connections for services you want to access remotely:

```powershell
# Admin PowerShell
New-NetFirewallRule -DisplayName "DeviceMesh Services" `
  -Direction Inbound -LocalPort 9999,19999 `
  -Protocol TCP -Action Allow

# Allow all Tailscale traffic
New-NetFirewallRule -DisplayName "Allow Tailscale" `
  -Direction Inbound -InterfaceAlias "Tailscale" -Action Allow
```

## Mobile Usage

### iPhone / Android

1. Install **Tailscale** + any SSH terminal app (e.g., Termius, Blink Shell)
2. Connect to Tailscale
3. SSH into any device
4. Run your AI agent
5. Use your phone's **voice keyboard** for natural language input

```
Phone (voice input)
  → "Deploy the latest version to production"
  → Termius (SSH) → Home PC
  → Claude Code executes: git pull, build, deploy
```

### iOS VPN Limitation

iOS only allows one VPN at a time. If you use a proxy app (e.g., Shadowrocket) for internet access, you'll need to switch between it and Tailscale. Workarounds:

- **Best option:** Use Tailscale when connecting to devices, switch back when done
- **Alternative:** Configure your proxy app to route Tailscale IPs (100.64.0.0/10) as DIRECT — but this only works if both can run simultaneously (requires specific iOS configurations)

## Sharing Proxy Across Devices

One device can serve as the proxy hub for all others:

```
                    ┌─────────────────┐
                    │   Proxy Hub     │
Device A ──SSH───►  │  (e.g. Home PC) │
Device B ──SSH───►  │  Running proxy  │  ──► Internet
Device C ──SSH───►  │  on port XXXX   │
                    └─────────────────┘
```

Each device creates an SSH tunnel to the proxy hub and sets environment variables to use the forwarded port. This is useful when:
- Some devices are behind restricted networks
- You want a single proxy configuration point
- The proxy hub has the best network connectivity

## Security Considerations

- **Tailscale**: End-to-end encrypted WireGuard tunnels. Zero-trust by default.
- **SSH keys**: Use ed25519 keys, disable password authentication in production.
- **AI agent permissions**: Be cautious with `--dangerously-skip-permissions` or equivalent flags. Consider per-project permission configs.
- **Firewall**: Only open ports you actually need. Prefer SSH tunnels over direct port exposure.
- **Proxy credentials**: Never hardcode proxy passwords. Use environment variables or credential managers.

## Compared to Alternatives

| Approach | Pros | Cons |
|----------|------|------|
| **DeviceMesh (this)** | Natural language, zero infra, works offline | Requires AI agent subscription |
| Remote Desktop (RDP/VNC) | See full GUI | High bandwidth, unusable on mobile |
| Custom web terminal | Browser-based, no app install | Needs server running, limited features |
| Cloud IDE | Always available | Data leaves your devices, costs money |
| Ansible/Terraform | Great for automation | Not interactive, steep learning curve |

## Philosophy

> Your devices are extensions of yourself — digital limbs. They shouldn't require different interfaces or mental models. One natural language, one mesh network, one AI that understands context across all of them.

DeviceMesh is not a product. It's a pattern — a way of thinking about personal computing infrastructure. The tools (Tailscale, SSH, Claude Code) are interchangeable. The idea is permanent:

**Unify your devices. Speak naturally. Let AI handle the translation.**

## License

MIT
