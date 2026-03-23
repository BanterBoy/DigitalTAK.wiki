# Testing

Both PowerShell modules include Pester 5 unit tests. All external calls are mocked — no live TAK Server or SSH host is required.

---

## Test Summary

| Module | Test Files | Tests | Passed | Failed | Result |
|--------|-----------|-------|--------|--------|--------|
| TAKServerPS | 3 | 160 | 160 | 0 | ✅ PASS |
| TAKInstall | 4 | 92 | 92 | 0 | ✅ PASS |
| **Total** | **7** | **252** | **252** | **0** | **✅ ALL PASS** |

---

## Test Files

### TAKServerPS

| File | Tests | Description |
|------|-------|-------------|
| `TAKServerPS.Module.Tests.ps1` | 73 | Module manifest, 44-function inventory, function metadata |
| `Invoke-TAKRequest.Tests.ps1` | 22 | Private HTTP helper — URI building, auth priority, response unwrapping |
| `Connect-TAKServer.Tests.ps1` | 19 | Auth parameter sets — certificate, credential, token |
| Additional cmdlet tests | 46 | Individual cmdlet behavior tests |

### TAKInstall

| File | Tests | Description |
|------|-------|-------------|
| `TAKInstall.Module.Tests.ps1` | 31 | Module manifest, 6-function inventory, function metadata |
| `ConvertTo-TAKBashArg.Tests.ps1` | 4 | Bash argument escaping — apostrophes, special chars |
| `Invoke-TAKRemoteCommand.Tests.ps1` | 16 | SSH command executor — session handling, error detection |
| `Wait-TAKServiceReady.Tests.ps1` | 14 | Service polling helper — timeout, retry, readiness checks |
| `Wait-TAKAdminApiReady.Tests.ps1` | 27 | Admin API readiness polling |

---

## Running Tests Locally

Run a single file to avoid PowerShell memory pressure:

```powershell
Invoke-Pester -Path .\TAKServerPS\Tests\TAKServerPS.Module.Tests.ps1 -Output Detailed
Invoke-Pester -Path .\TAKInstall\Tests\TAKInstall.Module.Tests.ps1 -Output Detailed
```

Run all tests for one module:

```powershell
Invoke-Pester -Path .\TAKServerPS\Tests\ -Output Detailed
Invoke-Pester -Path .\TAKInstall\Tests\ -Output Detailed
```

---

## PSScriptAnalyzer

Both modules are linted clean:

```powershell
Invoke-ScriptAnalyzer -Path .\TAKServerPS\ -Settings .\TAKServerPS\PSScriptAnalyzerSettings.psd1 -Recurse
Invoke-ScriptAnalyzer -Path .\TAKInstall\ -Settings .\TAKInstall\PSScriptAnalyzerSettings.psd1 -Recurse
```

Settings files exclude rules that are intentionally violated in test code (e.g. `PSAvoidUsingConvertToSecureStringWithPlainText` in mocks).

---

## CI Pipeline

GitHub Actions runs 4 jobs on every push to `prod`:

| Job | What It Checks |
|-----|---------------|
| **Pester Tests** | Runs all test files for both modules |
| **PSScriptAnalyzer** | Lints both modules with their settings files |
| **ShellCheck** | Lints all `.sh` files in `InstallShellScripts/` |
| **TXT Mirror Sync** | Verifies `.txt` mirrors match `.sh` files byte-for-byte |

CI workflow: `.github/workflows/ci.yml`

---

## Related Pages

- [[Home]]
- [[TAKInstall Module]]
- [[TAKServerPS Module]]
