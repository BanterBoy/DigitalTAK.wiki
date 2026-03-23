# Deploy-TAKServer.ps1

`Deploy-TAKServer.ps1` is the end-to-end deployment entry point. It builds a Rocky Linux 9 TAK Server VM on Hyper-V from your configuration values.

---

## What It Orchestrates

1. Creates or resumes a Hyper-V Gen 2 VM.
2. Builds unattended Rocky Linux installation media artifacts.
3. Waits for SSH access after install or snapshot restore.
4. Uses TAKInstall to install TAK Server 5.7.
5. Creates certificates and promotes the admin certificate.
6. Runs post-install validation.
7. Downloads certificate artifacts to the Windows host.
8. Imports admin and trust certificates into the current Windows user store.
9. Writes `reports/DEPLOYMENT-REPORT.md`.

---

## When to Use It

Use `Deploy-TAKServer.ps1` when:

- You are operating from a Windows host with Hyper-V.
- You want a reproducible VM build instead of a manual server-side install.
- You want the repository to handle both infrastructure creation and TAK provisioning.

Use [[TAKInstall Module]] directly when the Rocky host already exists and only SSH-based provisioning is needed.

---

## Inputs

### VM and Platform Settings

- VM name, Hyper-V switch, Rocky Linux ISO path
- VHDX path and size, memory, processor count
- Guest hostname and timezone

### Credentials

- Linux admin credential (created by kickstart)
- Root password
- TAK keystore password

### Certificate Metadata

- State, City, Organization, Organizational Unit, CA name

If certificate metadata is omitted, the script prompts for it interactively.

---

## Execution Patterns

### Guided Deployment

The script prompts for certificate metadata at launch:

```powershell
Set-Location 'C:\GitRepos\DigitalTAK'

$cred   = Get-Credential -UserName 'atak'
$rootPw = Read-Host -AsSecureString -Prompt 'Root password'
$ksPw   = Read-Host -AsSecureString -Prompt 'TAK keystore password'

.\Deploy-TAKServer.ps1 `
    -Credential $cred `
    -RootPassword $rootPw `
    -KeystorePassword $ksPw `
    -Confirm:$false
```

### Fully Parameterized Deployment

No interactive prompts — stable, rerunnable:

```powershell
.\Deploy-TAKServer.ps1 `
    -VMName 'TAK-Prod-01' `
    -SwitchName 'External LAN' `
    -RockyIsoPath 'D:\ISO\Rocky-9.7-x86_64-dvd.iso' `
    -VHDPath 'D:\VMs\TAK-Prod-01\TAK-Prod-01.vhdx' `
    -VHDSizeBytes 120GB `
    -MemoryBytes 16GB `
    -ProcessorCount 8 `
    -Timezone 'UTC' `
    -Hostname 'tak-prod-01' `
    -RpmPath 'D:\TAK\takserver-5.7-RELEASE8.noarch.rpm' `
    -Credential $cred `
    -RootPassword $rootPw `
    -KeystorePassword $ksPw `
    -State 'TX' `
    -City 'AUSTIN' `
    -Organization 'ACME-OPS' `
    -OrganizationalUnit 'TAK' `
    -CAName 'ACME-TAK-CA' `
    -Confirm:$false
```

---

## Checkpoints and Resume

The deployment flow uses Hyper-V snapshots for resume. Re-run the same command to continue from the latest checkpoint.

| Checkpoint | When Created |
|------------|-------------|
| `Phase0-RockyInstalled` | After Rocky Linux OS installation completes |
| `Phase2-TAKInstalled` | After TAK Server RPM is installed and running |
| `Phase4-CertsAndAdmin` | After certificates are created and admin is promoted |

Use `-DisableSnapshotResume` to force a clean rebuild from scratch.

---

## Outputs

On success:

- A deployed TAK Server VM accessible on your Hyper-V network.
- Certificate artifacts downloaded under `certs/`.
- Admin and trust certificates imported into the Windows user certificate store.
- A deployment report at `reports/DEPLOYMENT-REPORT.md`.

---

## Related Pages

- [[Home]]
- [[TAKInstall Module]]
- [[TAKServerPS Module]]
