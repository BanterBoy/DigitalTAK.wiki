# TAKInstall Module

`TAKInstall` is the SSH-driven provisioning module. It automates the full TAK Server deployment sequence over an SSH session using [Posh-SSH](https://github.com/darkoperator/Posh-SSH).

---

## When to Use

Use TAKInstall when you have network access to a Rocky Linux 9 server and want to:

- Install TAK Server
- Create or update certificates
- Promote the admin certificate
- Add Openfire chat integration
- Issue or renew Let's Encrypt certificates

---

## Requirements

- PowerShell 7+
- [Posh-SSH](https://github.com/darkoperator/Posh-SSH) module
- SSH access to the Rocky Linux 9 host
- TAK Server RPM on the target host

```powershell
Install-Module Posh-SSH -Scope CurrentUser
Import-Module .\TAKInstall\TAKInstall.psd1
```

---

## Typical Workflow

```powershell
$ssh  = New-SSHSession -ComputerName '192.168.1.50' -Credential (Get-Credential)
$pass = Read-Host -AsSecureString -Prompt 'Keystore password'

Install-TAKServer -SshSession $ssh -RpmPath '/tmp/takserver-5.7-RELEASE8.noarch.rpm'

New-TAKServerCertificate -SshSession $ssh `
    -State 'TX' -City 'AUSTIN' -Organization 'ACME-OPS' `
    -OrganizationalUnit 'TAK' -KeystorePassword $pass

Set-TAKAdminCertificate -SshSession $ssh
```

---

## Exported Functions

| Cmdlet | Purpose | When to Use |
|--------|---------|-------------|
| `Install-TAKServer` | Installs TAK Server 5.7-RELEASE8 on Rocky Linux 9 via SSH. | Initial server provisioning. |
| `New-TAKServerCertificate` | Creates CA, server cert, and client cert set over SSH. | After RPM install, to enable x509 auth. |
| `Set-TAKAdminCertificate` | Promotes the admin certificate to administrator role via SSH. | After certificate creation. |
| `Install-TAKOpenfire` | Installs Openfire XMPP Server on the TAK host via SSH. | Optional — when TAK Chat is required. |
| `New-TAKLetsEncryptCertificate` | Issues a Let's Encrypt TLS certificate via SSH. | When replacing self-signed HTTPS. |
| `Update-TAKLetsEncryptCertificate` | Renews the Let's Encrypt certificate via SSH. | Ongoing certificate maintenance. |

---

## Common Patterns

### Install TAK Server Only

```powershell
$ssh = New-SSHSession -ComputerName '192.168.1.50' -Credential (Get-Credential)
Install-TAKServer -SshSession $ssh -RpmPath '/tmp/takserver-5.7-RELEASE8.noarch.rpm'
```

### Create Certificates and Enable x509

```powershell
$pass = Read-Host -AsSecureString -Prompt 'Keystore password'
New-TAKServerCertificate -SshSession $ssh `
    -State 'TX' -City 'AUSTIN' -Organization 'ACME-OPS' `
    -OrganizationalUnit 'TAK' -CAName 'ACME-TAK-CA' `
    -KeystorePassword $pass
```

### Promote Admin Certificate

```powershell
Set-TAKAdminCertificate -SshSession $ssh
```

### Install Openfire

```powershell
Install-TAKOpenfire -SshSession $ssh
```

### Issue Let's Encrypt Certificate

```powershell
New-TAKLetsEncryptCertificate -SshSession $ssh `
    -Domain 'tak.example.com' -Email 'admin@example.com'
```

### Renew Let's Encrypt Certificate

```powershell
Update-TAKLetsEncryptCertificate -SshSession $ssh
```

---

## Shell Script Mapping

Each cmdlet wraps one or more Bash scripts from `InstallShellScripts/`:

| Cmdlet | Shell Script |
|--------|-------------|
| `Install-TAKServer` | `RL9_tak5.7r8_install.sh` |
| `New-TAKServerCertificate` | `createTakCerts.sh` + `takUserCreateCerts_doNotRunAsRoot.sh` |
| `Set-TAKAdminCertificate` | `promoteAdmin.sh` |
| `Install-TAKOpenfire` | `openfire_takChat_install.sh` |
| `New-TAKLetsEncryptCertificate` | `takserver_createLECerts.sh` |
| `Update-TAKLetsEncryptCertificate` | `takserver_renewLECerts.sh` |

---

## When NOT to Use

Do not use TAKInstall for day-2 API administration (users, missions, feeds, subscriptions). Use [[TAKServerPS Module]] for those tasks.

---

## Related Pages

- [[Home]]
- [[Deploy TAKServer]]
- [[TAKServerPS Module]]
- [[Shell Scripts]]
