# Deploy-TAKServer.ps1

`Deploy-TAKServer.ps1` is the end-to-end deployment entry point. It builds a Rocky Linux 9 TAK Server VM on Hyper-V from your configuration values.

---

## What It Orchestrates

1. Creates or resumes a Hyper-V Gen 2 VM.
2. Builds unattended Rocky Linux installation media.
3. Waits for SSH access after install or snapshot restore.
4. Uses TAKInstall to install TAK Server 5.7.
5. Creates certificates and promotes the admin certificate.
6. Runs 22 post-install validation tests.
7. Downloads certificate artifacts (`admin.p12`, `user.p12`, `truststore-intermediate-ca.p12`) to `certs/` on the Windows host.
8. Writes a timestamped report to `reports/DEPLOYMENT-REPORT-<timestamp>.md`.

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
- `VMBasePath` — base directory for VM storage. The script creates `<VMBasePath>\<VMName>\` automatically and stores both the VHDX and the OEMDRV staging disk there. Default: `C:\Hyper-V\VMs`
- `VHDPath` — optional explicit VHDX path; if omitted, derived as `<VMBasePath>\<VMName>\<VMName>.vhdx`
- VHDX size, memory, processor count, guest hostname, and timezone

### Credentials

- Linux admin credential (created by kickstart)
- Root password
- `KeystorePassword` — single mandatory password applied to all certificate material: Java keystores, `CAPASS` in `cert-metadata.sh`, every `.p12` export, and `CoreConfig.xml`. There is no default.

> The `.p12` files downloaded to `certs/` are protected with `KeystorePassword`. Import them manually into your browser or ATAK client using this password when prompted.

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
$ksPw   = Read-Host -AsSecureString -Prompt 'TAK keystore / certificate password'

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
    -VMBasePath 'D:\Hyper-V\VMs' `
    -SwitchName 'External LAN' `
    -RockyIsoPath 'D:\ISO\Rocky-9.7-x86_64-dvd.iso' `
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
- Certificate artifacts downloaded to `certs/` on the Windows host, protected with `KeystorePassword`.
- A timestamped deployment report at `reports/DEPLOYMENT-REPORT-<yyyyMMddHHmmss>.md`.

> The `.p12` files are **not** automatically imported into the Windows certificate store. Import them manually using `KeystorePassword` when your browser or tool prompts for the import passphrase.

---

## Related Pages

- [[Home]]
- [[TAKInstall Module]]
- [[TAKServerPS Module]]
