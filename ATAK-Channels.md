# ATAK Channels

`channels.zip` in the repository root is an ATAK client data package that provides pre-configured channel definitions for CivTAK (ATAK) clients connecting to this TAK Server deployment.

---

## What is an ATAK Channel?

ATAK channels are named CoT (Cursor-on-Target) data groups that organise which clients send and receive data from each other. Each client is assigned to one or more channels. Traffic is routed through TAK Server based on group membership.

Channel membership is controlled server-side in **WebTAK > Administration > Groups** (port 8443), or via the TAKServerPS module using `Get-TAKGroup` and `Set-TAKUserGroup`.

---

## Contents of channels.zip

The ZIP is a standard ATAK Data Package:

```
channels.zip
├── MANIFEST/
│   └── manifest.xml          ← package metadata (UID, version, name)
└── atak/
    └── config/
        └── network.xml       ← channel/group definitions imported by ATAK client
```

Inspect without extracting:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::OpenRead('.\channels.zip').Entries |
    Select-Object FullName, Length
```

---

## Deploying to ATAK Clients

### Option 1 — Side-load via USB / File Transfer

1. Copy `channels.zip` to the Android device (e.g. `/sdcard/atak/`).
2. In ATAK: **Settings > Import Manager > Local SD**.
3. Select `channels.zip` and tap **Import**.

### Option 2 — Push via TAK Server Data Package

1. Upload `channels.zip` via WebTAK: **Tools > Data Package > Upload**.
2. Share with the relevant groups. ATAK clients download it automatically on next sync.

### Option 3 — Push via TAKServerPS

```powershell
Connect-TAKServer -HostName 'tak.example.com'
Send-TAKDataPackage -Path '.\channels.zip' -GroupList 'Operators'
```

---

## Updating for a New Unit

1. Extract the ZIP, edit `atak/config/network.xml` to add/rename channels.
2. Re-package:
   ```powershell
   Compress-Archive -Path .\atak, .\MANIFEST -DestinationPath .\channels.zip -Force
   ```
3. Update `<UID>` and `<version>` in `MANIFEST/manifest.xml` so clients recognise the new package.
4. Commit the updated `channels.zip`.

---

## Server-Side Group Creation

Channels deployed via data package must correspond to groups configured on the TAK Server:

```powershell
Connect-TAKServer -HostName 'tak.example.com'

New-TAKGroup -Name 'Alpha'   -Direction InOut
New-TAKGroup -Name 'Bravo'   -Direction InOut
New-TAKGroup -Name 'Intel'   -Direction In      # receive only
New-TAKGroup -Name 'Command' -Direction Out     # send only

Set-TAKUserGroup -UserName 'fielduser1' -GroupList 'Alpha', 'Bravo'
```

---

## Notes

- The `__ANON__` group is the default. All users are members unless explicitly removed.
- Group membership changes take effect immediately — no server restart required.
- Certificate-authenticated clients are placed into groups by TAK Server based on the cert Subject or explicit assignment.

---

## Related Pages

- [[Home]]
- [[TAKServerPS Module]]
