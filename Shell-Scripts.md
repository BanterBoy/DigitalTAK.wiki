# Shell Scripts

Bash scripts in `InstallShellScripts/` perform the server-side installation and configuration. Each has a byte-identical `.txt` copy in `TXTScripts/` for environments that cannot execute `.sh` directly.

---

## Execution Order

```
1. RL9_tak5.7r8_install.sh           ← run as root — main TAK Server install
2. createTakCerts.sh                  ← interactive CA + server cert creation
       └── takUserCreateCerts_doNotRunAsRoot.sh   ← called automatically as the tak user
3. promoteAdmin.sh                    ← promote the admin cert to administrator role

[Optional]
   openfire_takChat_install.sh        ← Openfire XMPP / TAK Chat integration
   takserver_createLECerts.sh         ← one-time Let's Encrypt cert issuance
       └── takserver_renewLECerts.sh  ← renewal (schedule with cron)
```

---

## Script Reference

| Script | Purpose |
|--------|---------|
| `RL9_tak5.7r8_install.sh` | Installs PostgreSQL (pgdg), OpenJDK 17, TAK Server RPM + GPG key, configures SELinux policy and firewalld rules. |
| `createTakCerts.sh` | Prompts for STATE / CITY / ORG / OU and keystore password; creates Root CA, Intermediate CA, server cert, admin cert; patches `CoreConfig.xml` for x509 TLS + cert enrollment. |
| `takUserCreateCerts_doNotRunAsRoot.sh` | Called by `createTakCerts.sh` as the `tak` user; generates per-user client certificates. |
| `promoteAdmin.sh` | Promotes `admin.pem` to the TAK Server administrator role via the UserManager utility. |
| `openfire_takChat_install.sh` | Installs Openfire XMPP server, the TAK Server chat plugin, and configures firewalld for XMPP ports. |
| `takserver_createLECerts.sh` | Issues a Let's Encrypt certificate via Certbot and configures TAK Server to use it. |
| `takserver_renewLECerts.sh` | Renews the Let's Encrypt certificate and restarts TAK Server; designed to run from cron. |
| `utils.sh` | Shared helper functions sourced by all other scripts. |

---

## Prerequisites

- Rocky Linux 9 (fresh install recommended)
- `takserver-5.7-RELEASE8.noarch.rpm` from [tak.gov](https://tak.gov)
- `takserver-public-gpg.key` from tak.gov (optional — for GPG signature verification)

---

## TXT Mirror Rule

Every `.sh` file in `InstallShellScripts/` **must** have a byte-identical `.txt` copy in `TXTScripts/`. After editing any `.sh` file:

```powershell
./Sync-TXTMirrors.ps1
```

CI enforces this — a PR with a stale mirror will fail.

---

## PowerShell Equivalents

The [[TAKInstall Module]] wraps these scripts so you can run everything from a Windows PowerShell session over SSH:

| Shell Script | TAKInstall Cmdlet |
|-------------|-------------------|
| `RL9_tak5.7r8_install.sh` | `Install-TAKServer` |
| `createTakCerts.sh` | `New-TAKServerCertificate` |
| `promoteAdmin.sh` | `Set-TAKAdminCertificate` |
| `openfire_takChat_install.sh` | `Install-TAKOpenfire` |
| `takserver_createLECerts.sh` | `New-TAKLetsEncryptCertificate` |
| `takserver_renewLECerts.sh` | `Update-TAKLetsEncryptCertificate` |

---

## Related Pages

- [[Home]]
- [[TAKInstall Module]]
- [[Network Ports]]
