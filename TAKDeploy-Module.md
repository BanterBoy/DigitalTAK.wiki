# TAKDeploy Module

`TAKDeploy` is the Hyper-V deployment module. It creates a virtual machine, waits for the Rocky Linux installation, and orchestrates the full TAK Server provisioning pipeline using the [[TAKInstall Module]].

---

## When to Use

Use TAKDeploy when you want to:

- Create a new Hyper-V Gen 2 VM for TAK Server
- Boot and install Rocky Linux 9 from a DVD ISO
- Run the complete deployment pipeline (VM + OS + TAK Server + certificates) in one interactive session
- Skip VM creation and connect to an existing Rocky Linux host for TAK provisioning

---

## Requirements

- PowerShell 7+
- Windows with Hyper-V enabled (Gen 2 VM support)
- Administrator elevation (right-click PowerShell -> Run as Administrator)
- [Posh-SSH](https://github.com/darkoperator/Posh-SSH) module
- [[TAKInstall Module]] (included in the repository)
- Rocky Linux 9 DVD ISO
- TAK Server RPM (`takserver-5.7-RELEASE8.noarch.rpm` from [tak.gov](https://tak.gov))

```powershell
Install-Module Posh-SSH -Scope CurrentUser
Import-Module .\TAKDeploy\TAKDeploy.psd1
```

---

## Typical Workflow

### Full End-to-End Deployment

```powershell
Import-Module .\TAKDeploy\TAKDeploy.psd1
Start-TAKDeployment
```

The interactive wizard collects all inputs (VM name, ISO path, RPM path, certificate metadata, optional add-ons) then runs through every phase automatically.

### Step-by-Step

```powershell
Import-Module .\TAKDeploy\TAKDeploy.psd1

# Phase 1: Create VM and boot Rocky Linux ISO
New-TAKVirtualMachine -VMName 'TAKServer'

# Phase 1b: Wait for OS install, establish SSH
$session = Wait-TAKLinuxInstall -VMName 'TAKServer'

# Phase 2: Use TAKInstall cmdlets with the SSH session
Install-TAKServer -SshSession $session -RpmPath 'C:\Hyper-V\AtakCiv\takserver-5.7-RELEASE8.noarch.rpm'
New-TAKServerCertificate -SshSession $session -State 'TX' -City 'AUSTIN' ...
Set-TAKAdminCertificate -SshSession $session
```

### Skip VM Creation (Existing Host)

```powershell
Start-TAKDeployment -SkipVMCreation
```

Prompts for IP address and SSH credentials, then runs Phases 2-3 (TAK provisioning) only.

---

## Exported Functions

| Cmdlet | Purpose | When to Use |
|--------|---------|-------------|
| `Start-TAKDeployment` | Interactive orchestrator — runs the complete deployment from VM creation to TAK Server summary. | Full end-to-end deployment. |
| `New-TAKVirtualMachine` | Creates a Hyper-V Gen 2 VM configured for Rocky Linux 9. | When you only need to create the VM. |
| `Wait-TAKLinuxInstall` | Waits for the Rocky install, detects the VM IP, and establishes an SSH session. | After the VM is created and Rocky is installed. |

---

## Deployment Phases

`Start-TAKDeployment` runs the following phases in order:

| Phase | What Happens |
|-------|-------------|
| **Phase 0** | Collects configuration interactively (VM settings, cert metadata, optional add-ons). Validates prerequisites (elevation, Hyper-V, Posh-SSH, TAKInstall, ISO, RPM). |
| **Phase 1** | Creates and boots a Hyper-V Gen 2 VM with the Rocky Linux ISO attached. |
| **Phase 1b** | Pauses for the operator to complete the Rocky Linux installation via the VM console, then establishes an SSH connection. |
| **Phase 2a** | Installs TAK Server via `Install-TAKServer`. |
| **Phase 2b** | Creates CA and certificates via `New-TAKServerCertificate`. |
| **Phase 2c** | Promotes the admin certificate via `Set-TAKAdminCertificate`. |
| **Phase 2d** | *(Optional)* Installs Openfire XMPP via `Install-TAKOpenfire`. |
| **Phase 2e** | *(Optional)* Configures Let's Encrypt TLS via `New-TAKLetsEncryptCertificate`. |
| **Phase 3** | Prints a deployment summary with access URLs and next steps. |

---

## VM Configuration Defaults

| Setting | Default | Notes |
|---------|---------|-------|
| Generation | 2 | UEFI required for Rocky Linux 9 |
| Secure Boot | On (`MicrosoftUEFICertificateAuthority`) | Linux-compatible Secure Boot template |
| Memory | 8 GB (fixed) | Dynamic memory disabled for Java heap sizing |
| Processors | 4 vCPUs | Configurable via parameter |
| VHD | 80 GB dynamic VHDX | Grows on demand |
| Checkpoints | Automatic checkpoints disabled | Manual checkpoints only |
| Network | First External vSwitch (auto-detected) | Creates one if none exist |
| Guest Services | Guest Service Interface enabled | Required for VM integration |

---

## Common Patterns

### Create a VM with Custom Hardware

```powershell
New-TAKVirtualMachine -VMName 'TAK-Lab' `
    -VHDSizeGB 120 `
    -ProcessorCount 8 `
    -MemoryStartupBytes 16GB `
    -SwitchName 'Lab Network'
```

### Wait for Rocky Install with Longer Timeout

```powershell
$session = Wait-TAKLinuxInstall -VMName 'TAK-Lab' -TimeoutSeconds 600
```

### Open the VM Console

After `New-TAKVirtualMachine`, connect to the console to perform the Rocky Linux installation:

```powershell
vmconnect.exe $env:COMPUTERNAME TAKServer
```

---

## Prerequisites Check

The private helper `Assert-HyperVPrerequisites` validates the following before deployment:

| Check | Requirement |
|-------|-------------|
| Administrator | Must run in an elevated PowerShell session |
| Hyper-V feature | `Microsoft-Hyper-V-All` must be enabled |
| Hyper-V module | PowerShell Hyper-V module must be installed |
| Posh-SSH | Posh-SSH module must be installed |
| TAKInstall | TAKInstall module must be found in the repository |
| ISO file | Rocky Linux DVD ISO must exist at the specified path |
| RPM file | TAK Server RPM must exist at the specified path |

---

## Interactive Configuration Wizard

When `Start-TAKDeployment` runs, it prompts for:

**VM Settings:**
- VM name, storage path, ISO path, RPM path
- VHD size, RAM, processor count

**Certificate Metadata:**
- State, City, Organization, Organizational Unit, CA name
- Keystore password (SecureString — at least 6 characters)

**Optional Components:**
- Install Openfire XMPP chat? (default: Yes)
- Configure Let's Encrypt TLS? (default: No)
- Domain name (if Let's Encrypt is selected)

Press ENTER on any prompt to accept the default value shown in brackets.

---

## TAKInstall Integration

TAKDeploy does not duplicate TAK installation logic. Phases 2a-2e call the [[TAKInstall Module]] cmdlets directly:

| Phase | TAKInstall Cmdlet Called |
|-------|------------------------|
| 2a | `Install-TAKServer` |
| 2b | `New-TAKServerCertificate` |
| 2c | `Set-TAKAdminCertificate` |
| 2d | `Install-TAKOpenfire` |
| 2e | `New-TAKLetsEncryptCertificate` |

---

## When NOT to Use

- If the Rocky Linux host already exists and you only need SSH provisioning, use [[TAKInstall Module]] directly.
- If TAK Server is already running and you need API-level management, use [[TAKServerPS Module]].
- If you are not running on a Windows host with Hyper-V.

---

## Related Pages

- [[Home]]
- [[Deploy TAKServer]]
- [[TAKInstall Module]]
- [[TAKServerPS Module]]
- [[Network Ports]]
