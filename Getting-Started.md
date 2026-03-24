# Getting Started

This guide walks you through cloning the DigitalTAK repository, preparing your Windows 11 workstation, and using the VS Code agent orchestration to deploy a TAK Server automatically.

---

## Prerequisites

### Hardware

- **Windows 11 Pro or Enterprise** (Home edition does not support Hyper-V)
- 64-bit processor with SLAT (Second Level Address Translation)
- Minimum 16 GB RAM (8 GB allocated to the TAK VM, remainder for the host)
- At least 100 GB free disk space (80 GB VHDX + ISO + RPM + working space)
- Wired Ethernet recommended (the VM uses an External vSwitch that bridges to a physical NIC)

### Software

| Component | Minimum Version | Install Command / Notes |
|-----------|-----------------|------------------------|
| **Windows 11** | 23H2+ | Pro or Enterprise required for Hyper-V |
| **PowerShell 7** | 7.0+ | `winget install Microsoft.PowerShell` |
| **Git** | 2.40+ | `winget install Git.Git` |
| **GitHub CLI** | 2.40+ | `winget install GitHub.cli` then `gh auth login` |
| **VS Code** | Latest stable | `winget install Microsoft.VisualStudioCode` |

### Files You Need to Download

| File | Source | Default Location |
|------|--------|-----------------|
| **Rocky Linux 9.7 DVD ISO** | [rockylinux.org](https://rockylinux.org/download) | `C:\Hyper-V\ISO\Rocky-9.7-x86_64-dvd.iso` |
| **TAK Server RPM** | [tak.gov](https://tak.gov) (requires account) | `C:\Hyper-V\AtakCiv\takserver-5.7-RELEASE8.noarch.rpm` |
| **TAK GPG key** (optional) | [tak.gov](https://tak.gov) | Place alongside the RPM file |

---

## Step 1 — Enable Hyper-V

Open an **elevated PowerShell** terminal and run:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All -Restart
```

After the restart, verify Hyper-V is available:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V | Select-Object State
# Expected: Enabled
```

### Create the External Virtual Switch

The deployment script expects a Hyper-V External vSwitch. Create one that bridges to your physical network adapter:

1. Open **Hyper-V Manager** → **Virtual Switch Manager** → **New virtual network switch**.
2. Select **External**, click **Create Virtual Switch**.
3. Name it `TAK-External` (this is the default expected by the deployment script).
4. Under **External network**, select your physical Ethernet adapter.
5. Check **Allow management operating system to share this network adapter**.
6. Click **OK**.

Or via PowerShell:

```powershell
# List physical adapters to find the correct one
Get-NetAdapter | Where-Object Status -eq 'Up' | Format-Table Name, InterfaceDescription

# Create the switch (replace 'Ethernet' with your adapter name)
New-VMSwitch -Name 'TAK-External' -NetAdapterName 'Ethernet' -AllowManagementOS $true
```

### Create Default VM Storage Directories

```powershell
New-Item -ItemType Directory -Path 'C:\Hyper-V\ISO' -Force
New-Item -ItemType Directory -Path 'C:\Hyper-V\VMs\TAKServer' -Force
New-Item -ItemType Directory -Path 'C:\Hyper-V\AtakCiv' -Force
```

Place the Rocky Linux ISO in `C:\Hyper-V\ISO\` and the TAK Server RPM in `C:\Hyper-V\AtakCiv\`.

---

## Step 2 — Install PowerShell Modules

The deployment uses three PowerShell modules from the repository plus two external dependencies:

```powershell
# Install external dependencies (elevated prompt)
Install-Module -Name Posh-SSH -Scope CurrentUser -Force
Install-Module -Name Pester -Scope CurrentUser -Force -MinimumVersion 5.0
Install-Module -Name PSScriptAnalyzer -Scope CurrentUser -Force
```

The **Hyper-V** module ships with Windows when the Hyper-V feature is enabled — no separate install is needed.

| Module | Source | Purpose |
|--------|--------|---------|
| **Posh-SSH** | PSGallery | SSH sessions and SCP transfers to the Linux VM |
| **Pester** | PSGallery | Unit test framework (for running repo tests) |
| **PSScriptAnalyzer** | PSGallery | Linting (for validating scripts) |
| **Hyper-V** | Windows feature | VM creation and management |

---

## Step 3 — Install VS Code Extensions

The following extensions are required or strongly recommended for working with the DigitalTAK repo and its agent orchestration:

### Required

| Extension | ID | Purpose |
|-----------|----|---------|
| **GitHub Copilot** | `GitHub.copilot` | AI coding assistant — powers the agent system |
| **GitHub Copilot Chat** | `GitHub.copilot-chat` | Chat interface for agents and orchestration |
| **PowerShell** | `ms-vscode.PowerShell` | IntelliSense, debugging, and terminal for .ps1 files |

### Recommended

| Extension | ID | Purpose |
|-----------|----|---------|
| **GitHub Pull Requests** | `GitHub.vscode-pull-request-github` | PR and issue integration from VS Code |
| **ShellCheck** | `timonwong.shellcheck` | Bash script linting (matches CI pipeline) |
| **Markdown All in One** | `yzhang.markdown-all-in-one` | Markdown preview and TOC generation |
| **GitLens** | `eamodio.gitlens` | Git blame, history, and branch visualization |

Install from the terminal:

```powershell
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat
code --install-extension ms-vscode.PowerShell
code --install-extension GitHub.vscode-pull-request-github
code --install-extension timonwong.shellcheck
code --install-extension yzhang.markdown-all-in-one
code --install-extension eamodio.gitlens
```

> **Note:** GitHub Copilot requires a paid subscription or qualifying free tier.

---

## Step 4 — Clone the Repository

```powershell
# Clone the main repo
cd C:\GitRepos
git clone https://github.com/BanterBoy/DigitalTAK.git
cd DigitalTAK

# Verify the branch
git branch
# Expected: * prod
```

---

## Step 5 — Open VS Code as Administrator

The deployment script creates Hyper-V virtual machines, mounts ISOs, and configures virtual switches. These operations require **elevated privileges**.

**You must run VS Code as Administrator** for the deployment to work:

1. Right-click the **Visual Studio Code** shortcut.
2. Select **Run as administrator**.
3. Open the `C:\GitRepos\DigitalTAK` folder as a workspace (**File → Open Folder**).

Alternatively, from an elevated PowerShell:

```powershell
code C:\GitRepos\DigitalTAK
```

> **Important:** If VS Code is not elevated, the deployment will fail when it attempts to create or modify Hyper-V resources. The `Deploy-TAKServer.ps1` script enforces this with `#Requires -RunAsAdministrator`.

---

## Step 6 — Verify Your Environment

Open the integrated terminal in VS Code (`` Ctrl+` ``) and run these checks:

```powershell
# PowerShell version (must be 7+)
$PSVersionTable.PSVersion

# Hyper-V module available
Get-Module -ListAvailable -Name Hyper-V | Select-Object Name, Version

# External vSwitch exists
Get-VMSwitch -Name 'TAK-External'

# Posh-SSH installed
Get-Module -ListAvailable -Name Posh-SSH | Select-Object Name, Version

# Rocky ISO present
Test-Path 'C:\Hyper-V\ISO\Rocky-9.7-x86_64-dvd.iso'

# TAK RPM present
Test-Path 'C:\Hyper-V\AtakCiv\takserver-5.7-RELEASE8.noarch.rpm'
```

All checks should return valid results. If any fail, revisit the corresponding step above.

---

## Agent Orchestration

### How It Works

The DigitalTAK repository includes a multi-agent AI system built on VS Code's Copilot Chat agent architecture. The agents are defined in `.github/agents/` and are automatically available when you open the workspace with GitHub Copilot Chat enabled.

The system follows a hierarchical model:

```
┌──────────────────────────────────┐
│     DigitalTAK Orchestrator      │  ← top-level agent, full repo knowledge
│  (.github/agents/ORCHESTRATOR)   │
├──────────┬───────────┬───────────┤
│          │           │           │
▼          ▼           ▼           ▼
TAK        TAK         TAK         TAK
Install    Certs       Openfire    LetsEncrypt
Agent      Agent       Agent       Agent
```

**Orchestrator** — The primary agent. It understands the entire repository, all three PowerShell modules, the CI pipeline, and the deployment workflow. It delegates domain-specific work to specialist sub-agents but retains ownership of cross-cutting concerns and decision-making.

**Sub-Agents** — Each specialist owns a specific set of files and will not modify files outside its scope:

| Agent | Scope | Files Owned |
|-------|-------|-------------|
| **TAK Install Agent** | Main install script | `RL9_tak5.7r8_install.sh` |
| **TAK Certs Agent** | Certificate management | `createTakCerts.sh`, `takUserCreateCerts_doNotRunAsRoot.sh`, `promoteAdmin.sh` |
| **TAK Openfire Agent** | XMPP chat integration | `openfire_takChat_install.sh` |
| **TAK LetsEncrypt Agent** | TLS certificates | `takserver_createLECerts.sh`, `takserver_renewLECerts.sh` |

### Orchestrator Memory

The orchestrator maintains a living memory file at `.github/agents/ORCHESTRATOR-MEMORY.md`. This file contains:

- Repository structure and conventions
- Target platform details (Rocky Linux 9, Hyper-V specs)
- Script execution chain and dependencies
- Known issues and fragile areas
- Decision log with rationale
- Network port reference

The memory file persists across conversations and is automatically consulted by the orchestrator agent when it needs context about the repo.

---

## Using the Agents to Deploy TAK Server

### Option A — Agent-Guided Deployment

Open the Copilot Chat panel in VS Code and invoke the orchestrator:

```
@DigitalTAK Orchestrator deploy a new TAK Server
```

The orchestrator will:
1. Verify your prerequisites (Hyper-V, vSwitch, ISO, RPM, modules).
2. Guide you through credential creation (SSH user, root password, keystore password).
3. Run `Deploy-TAKServer.ps1` in the integrated terminal.
4. Monitor the deployment phases and report progress.
5. Validate the deployment and generate a report.

> **Tip:** The agent will prompt you to enter passwords in the terminal when the deployment script reaches interactive credential prompts. Watch for these and enter them when asked.

### Option B — Manual Deployment

Run the deployment directly from the VS Code integrated terminal:

```powershell
Set-Location 'C:\GitRepos\DigitalTAK'

# Create credentials
$cred   = Get-Credential -UserName 'atak'
$rootPw = Read-Host -AsSecureString -Prompt 'Root password'
$ksPw   = Read-Host -AsSecureString -Prompt 'TAK keystore password'

# Run the deployment (interactive — prompts for cert metadata)
.\Deploy-TAKServer.ps1 -Credential $cred -RootPassword $rootPw -KeystorePassword $ksPw -Confirm:$false
```

Or fully parameterized (no prompts):

```powershell
.\Deploy-TAKServer.ps1 `
    -Credential $cred `
    -RootPassword $rootPw `
    -KeystorePassword $ksPw `
    -State 'ESSEX' `
    -City 'SOUTHEND-ON-SEA' `
    -Organization 'LEIGH-SERVICES' `
    -OrganizationalUnit 'IT-DEPARTMENT' `
    -CAName 'TAK-CA' `
    -Confirm:$false
```

### Option C — Ask the Agent for Help with Specific Tasks

You do not need to run a full deployment to use the agents. Examples:

```
@TAK Certs Agent explain how createTakCerts.sh patches cert-metadata.sh

@TAK Install Agent what does the main install script do after installing the RPM?

@DigitalTAK Orchestrator run the Pester tests for all three modules

@TAK LetsEncrypt Agent how does the renewal script read credentials?
```

---

## Deployment Phases

The deployment proceeds through 9 phases (Phase 0–8). The orchestrator agent monitors each one:

| Phase | Description | Duration |
|-------|-------------|----------|
| 0 | Create Hyper-V VM, install Rocky Linux via kickstart, wait for SSH | ~3–5 min |
| 1 | Establish SSH session | seconds |
| 2 | Install TAK Server RPM | ~3 min |
| 3 | Create CA and server certificates | ~3 min |
| 4 | Promote admin certificate | ~2 min |
| 5 | Post-deployment validation tests | ~1 min |
| 6 | Download .p12 cert files to local `certs/` directory | seconds |
| 7 | Import certificates into Windows cert store | seconds |
| 8 | Generate `reports/DEPLOYMENT-REPORT.md` | seconds |

Total typical deployment time: **12–18 minutes**.

Snapshots are taken at Phase 0, 2, and 4 so the deployment can be resumed if interrupted. Use `-DisableSnapshotResume` to force a clean rebuild.

---

## Three PowerShell Modules

The repository contains three modules. They are loaded automatically from the repo directory — no `Install-Module` is needed for them:

| Module | Purpose | Required Dependencies |
|--------|---------|-----------------------|
| **TAKDeploy** | Hyper-V VM creation and deployment orchestration | Posh-SSH, Hyper-V |
| **TAKInstall** | Remote SSH provisioning (install, certs, Openfire, LE) | Posh-SSH |
| **TAKServerPS** | REST API wrapper for a running TAK Server (44 cmdlets) | None |

`Deploy-TAKServer.ps1` uses TAKDeploy and TAKInstall together to go from bare metal to a running TAK Server.

---

## Running Tests

After cloning, you can validate the codebase:

```powershell
# All three modules
Invoke-Pester -Path .\TAKServerPS\Tests\ -Output Detailed
Invoke-Pester -Path .\TAKInstall\Tests\  -Output Detailed
Invoke-Pester -Path .\TAKDeploy\Tests\   -Output Detailed

# Lint
Invoke-ScriptAnalyzer -Path .\TAKServerPS\ -Settings .\TAKServerPS\PSScriptAnalyzerSettings.psd1 -Recurse
Invoke-ScriptAnalyzer -Path .\TAKInstall\ -Settings .\TAKInstall\PSScriptAnalyzerSettings.psd1 -Recurse
Invoke-ScriptAnalyzer -Path .\TAKDeploy\ -Settings .\TAKDeploy\PSScriptAnalyzerSettings.psd1 -Recurse

# TXT mirror sync check
.\Sync-TXTMirrors.ps1
```

All tests run locally with mocks — no live TAK Server or VM is required.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `#Requires -RunAsAdministrator` error | Right-click VS Code → **Run as administrator** |
| `Get-VMSwitch: No switch found` | Create the TAK-External switch (see Step 1) |
| `Posh-SSH module not found` | `Install-Module -Name Posh-SSH -Scope CurrentUser -Force` |
| Deployment hangs at password prompt | Enter the password in the VS Code integrated terminal |
| SSH timeout after Rocky install | Increase `-SSHTimeoutSeconds` or check your network/vSwitch config |
| Port tests fail during Phase 5 | TAK services may need more startup time — re-check ports after 60 seconds |
| Copilot agents not appearing | Ensure GitHub Copilot and Copilot Chat extensions are installed and active |
| Agent does not know about repo | Open the `C:\GitRepos\DigitalTAK` folder as the workspace root |

---

## Related Pages

- [[Home]]
- [[Deploy TAKServer]]
- [[TAKInstall Module]]
- [[TAKServerPS Module]]
- [[Testing]]
- [[E2E Test Report]]
