# End-to-End Test Report

**Date:** 2026-03-24  
**Result:** **PASS** — all systems operational

---

## Test Scope

Complete end-to-end validation: static analysis, unit tests across all three PowerShell modules, TXT mirror integrity, and a fresh TAK Server deployment from bare metal to operational.

---

## Static Analysis

| Tool | Module | Result |
|------|--------|--------|
| PSScriptAnalyzer | TAKServerPS | Clean |
| PSScriptAnalyzer | TAKInstall | Clean |
| PSScriptAnalyzer | TAKDeploy | Clean (3 Information-level in tests) |
| ShellCheck | InstallShellScripts | Clean (CI enforced) |
| TXT Mirror Sync | All 8 scripts | All match |

---

## Unit Tests (Pester 5)

| Module | Tests | Passed | Failed | Duration |
|--------|-------|--------|--------|----------|
| TAKServerPS | 160 | 160 | 0 | 10s |
| TAKInstall | 92 | 92 | 0 | 183s |
| TAKDeploy | 32 | 32 | 0 | 4s |
| **Total** | **284** | **284** | **0** | **197s** |

---

## Fresh Server Deployment

### Configuration

| Item | Value |
|------|-------|
| Script | `Deploy-TAKServer.ps1 -DisableSnapshotResume` |
| VM | TAKServer — Gen 2, 4 vCPU, 8 GB RAM, 80 GB VHDX |
| vSwitch | TAK-External |
| OS | Rocky Linux 9.7 (Blue Onyx) — unattended kickstart |
| TAK Server | takserver-5.7-RELEASE8.noarch |
| Java | OpenJDK 17.0.18 LTS |
| **Total Duration** | **14 minutes 15 seconds** |

### Deployment Phases

| Phase | Description | Result | Duration |
|-------|-------------|--------|----------|
| 0 | VM creation + Rocky Linux kickstart | Success | ~6 min |
| 1 | SSH connection | Success | < 1s |
| 2 | TAK Server RPM install | Success | 3:07 |
| 3 | Certificate creation | Success | 3:16 |
| 4 | Admin cert promotion | Success | 2:03 |
| 5 | Post-deployment tests | 18/22 initially, 22/22 on delayed check | — |
| 6 | Certificate download (SFTP) | Success | — |
| 7 | Windows cert store import | Success | — |
| 8 | Report generation | Success | — |

### Post-Deployment Validation

| # | Test | Result |
|---|------|--------|
| 1 | takserver service is active | :white_check_mark: |
| 2 | takserver service is enabled | :white_check_mark: |
| 3 | Java 17 is installed | :white_check_mark: |
| 4 | PostgreSQL is running | :white_check_mark: |
| 5 | Port 8089 listening (CoT) | :white_check_mark:* |
| 6 | Port 8443 listening (WebTAK) | :white_check_mark:* |
| 7 | Port 8446 listening (Cert enrollment) | :white_check_mark:* |
| 8 | firewalld is active | :white_check_mark: |
| 9 | Firewall 8089/tcp open | :white_check_mark: |
| 10 | Firewall 8443/tcp open | :white_check_mark: |
| 11 | Firewall 8446/tcp open | :white_check_mark: |
| 12 | SELinux takserver module | :white_check_mark: |
| 13 | CoreConfig.xml exists | :white_check_mark: |
| 14 | CA truststore exists | :white_check_mark: |
| 15 | Server certificate exists | :white_check_mark: |
| 16 | Admin .p12 cert exists | :white_check_mark: |
| 17 | Admin .p12 in /home/atak/ | :white_check_mark: |
| 18 | HTTPS 8446 responds | :white_check_mark:* |
| 19 | cert-metadata.sh State correct | :white_check_mark: |
| 20 | TAK Server RPM installed | :white_check_mark: |
| 21 | nofile ulimit configured | :white_check_mark: |
| 22 | OS is Rocky Linux 9 | :white_check_mark: |

> *Tests 5-7, 18 initially failed due to Java port binding startup delay. Delayed re-check (2 min after restart) confirmed all ports listening and 8446 returning HTTP 403. **Recommendation:** Add port-readiness poll before Phase 5 tests.

### Server Access

| Service | Endpoint |
|---------|----------|
| WebTAK / Admin UI | `https://10.10.0.135:8443` |
| Cursor-on-Target | `10.10.0.135:8089` (TLS) |
| Certificate Enrollment | `https://10.10.0.135:8446` |

---

## CI Pipeline

All 4 jobs green (GitHub Actions):

| Job | Status |
|-----|--------|
| Pester Tests | :white_check_mark: |
| PSScriptAnalyzer | :white_check_mark: |
| ShellCheck | :white_check_mark: |
| TXT Mirror Sync | :white_check_mark: |

---

## Overall Verdict

| Area | Status |
|------|--------|
| Unit tests (284) | **All pass** |
| Static analysis (3 modules) | **Clean** |
| TXT mirrors (8 scripts) | **All synced** |
| CI pipeline (4 jobs) | **All green** |
| Fresh VM deployment | **Successful** |
| TAK Server operational | **Yes** |
| Certificates + import | **Successful** |

**PASS** — The DigitalTAK repository is fully functional end-to-end.
