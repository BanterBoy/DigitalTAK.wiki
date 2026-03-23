# TAKServerPS Module

`TAKServerPS` is the REST API administration module. It wraps the TAK Server 5.x REST API with 44 PowerShell cmdlets.

Connect once with `Connect-TAKServer`; all cmdlets share the session automatically.

---

## When to Use

Use TAKServerPS when you want to manage a running TAK Server through the API:

- User administration
- Mission creation and subscription management
- Data feed and input management
- Outgoing connection management
- Certificate inventory
- Security configuration
- Server inventory and metadata queries

---

## Requirements

- PowerShell 7+
- Network access to the TAK Server management port (default 8443)
- Valid authentication material (certificate, credential, or token)

```powershell
Import-Module .\TAKServerPS\TAKServer.psd1
```

---

## Session Model

Connect once at the start. The module stores the session in module state — subsequent cmdlets use it automatically.

### Certificate Authentication (Recommended)

```powershell
$pass = Read-Host -AsSecureString -Prompt 'PFX password'
Connect-TAKServer -Server 'takserver.example.com' -Port 8443 `
    -PfxPath '.\admin.p12' -PfxPassword $pass
```

### Username and Password

```powershell
Connect-TAKServer -Server 'takserver.example.com' -Port 8443 `
    -Credential (Get-Credential)
```

### Token Authentication

```powershell
$token = Read-Host -AsSecureString -Prompt 'API token'
Connect-TAKServer -Server 'takserver.example.com' -Port 8443 -Token $token
```

### Disconnect

```powershell
Disconnect-TAKServer
```

---

## Cmdlet Reference

### Session

| Cmdlet | Purpose |
|--------|---------|
| `Connect-TAKServer` | Establishes a session to a TAK Server instance. |
| `Disconnect-TAKServer` | Ends the current session. |

### Users and Groups

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKUser` | Gets users. |
| `New-TAKUser` | Creates a file-managed user. |
| `Remove-TAKUser` | Deletes a file-managed user. |
| `Set-TAKUserPassword` | Changes a user's password. |
| `Set-TAKUserGroup` | Updates group membership. |
| `Get-TAKGroup` | Gets groups. |
| `Get-TAKContact` | Gets contacts. |
| `Get-TAKSubscription` | Gets client subscriptions. |
| `Remove-TAKSubscription` | Removes a client subscription. |

### Missions

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKMission` | Gets missions. |
| `New-TAKMission` | Creates a mission. |
| `Remove-TAKMission` | Deletes a mission. |
| `Get-TAKMissionChange` | Gets mission change history. |
| `Get-TAKMissionContact` | Gets mission contacts. |
| `Get-TAKMissionSubscription` | Gets mission subscriptions. |
| `Register-TAKMissionSubscription` | Subscribes a client UID to a mission. |
| `Unregister-TAKMissionSubscription` | Removes a mission subscription. |

### Certificates and Security

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKCertificate` | Gets client certificates. |
| `Invoke-TAKCertificateSign` | Signs a CSR using the TAK Server CA. |
| `Remove-TAKCertificate` | Revokes a client certificate. |
| `Get-TAKSecurityConfig` | Gets security configuration. |
| `Set-TAKSecurityConfig` | Updates security configuration. |
| `Remove-TAKToken` | Revokes API tokens. |

### Data Exchange

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKDataFeed` | Gets data feeds. |
| `New-TAKDataFeed` | Creates a data feed. |
| `Remove-TAKDataFeed` | Removes a data feed. |
| `Get-TAKInput` | Gets network inputs. |
| `New-TAKInput` | Creates a network input. |
| `Remove-TAKInput` | Removes a network input. |
| `Get-TAKOutgoingConnection` | Gets outgoing connections. |
| `New-TAKOutgoingConnection` | Creates an outgoing connection. |
| `Remove-TAKOutgoingConnection` | Removes an outgoing connection. |

### Content and Media

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKMapLayer` | Gets map layers. |
| `Remove-TAKMapLayer` | Removes a map layer. |
| `Get-TAKVideo` | Gets video connections. |
| `New-TAKVideo` | Creates a video connection. |
| `Remove-TAKVideo` | Removes a video connection. |
| `Get-TAKPlugin` | Gets plugin information. |
| `Get-TAKDeviceProfile` | Gets device enrollment profile. |

### Server State and Federation

| Cmdlet | Purpose |
|--------|---------|
| `Get-TAKVersion` | Gets server version. |
| `Get-TAKCoT` | Gets Cursor-on-Target events. |
| `Get-TAKFederate` | Gets federate configurations. |

---

## Common Patterns

### Inspect Server State

```powershell
Connect-TAKServer -Server 'tak.example.com' -Port 8443 -Credential (Get-Credential)
Get-TAKVersion
Get-TAKSecurityConfig
Get-TAKFederate
```

### User Administration

```powershell
$password = Read-Host -AsSecureString -Prompt 'User password'
New-TAKUser -Username 'jsmith' -Password $password
Set-TAKUserGroup -Username 'jsmith' -GroupName 'Blue'
Get-TAKUser
```

### Mission Management

```powershell
$mission = New-TAKMission -Name 'Field-Exercise-01'
Get-TAKMission
Register-TAKMissionSubscription -MissionId $mission.id -Uid 'ANDROID-DEVICE-001'
```

### Certificate Review

```powershell
Get-TAKCertificate | Where-Object { $_.expiration -lt (Get-Date).AddDays(30) }
```

---

## When NOT to Use

Do not use TAKServerPS for host provisioning, certificate file generation, Openfire installation, or Let's Encrypt bootstrap. Those are SSH tasks — use [[TAKInstall Module]].

---

## Related Pages

- [[Home]]
- [[Deploy TAKServer]]
- [[TAKInstall Module]]
