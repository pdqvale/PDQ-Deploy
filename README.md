# PDQ Deploy 20.2.31.0 Download for Windows (x64)

![version](https://img.shields.io/badge/version-20.2.31.0-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-102.2_MB_107%2C191%2C880_bytes-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

PDQ Deploy is agentless software deployment for Windows: it pushes MSI, EXE and PowerShell packages to machines over SMB and WMI, with schedules, approvals and a package library that updates itself.

<p align="center">
  <a href="https://www.pdq.com/pdq-deploy/" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-PDQ_Deploy_20.2.31.0_%C2%B7_102.2_MB_107,191,880_bytes-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download PDQ Deploy">
  </a>
</p>

| | |
|---|---|
| **Version** | 20.2.31.0 (released 11 November 2026) |
| **OS** | Windows 11, Windows 10, Windows Server 2016–2025 (console and targets) |
| **License** | Commercial; Free mode available with limits |
| **Size** | 102.2 MB (107,191,880 bytes) |
| **SHA-256** | `a1203e39e1f79d68a1fa6533a1e476cedbae56296cf4f3e60500da35a7cac7d4` |

## Description

A package is a recipe: installer file or command, success codes, timeout and the conditions under which the step runs. Deploy copies the package to the target, executes it with the credentials you supply and records the exit code. No agent sits on the endpoint, which is why the product works on machines that cannot take another service.

Targets come from Active Directory, from PDQ Inventory or from a manual list. A schedule binds a package to a target group and a time window; approvals decide whether a package published by the library runs automatically or waits for a human. Retries handle machines that were offline at the scheduled moment.

The package library is the practical core. It carries ready recipes for common applications and updates them when a new version ships, so a browser or runtime patch does not require rebuilding the package by hand. Auto Download pulls new versions into the console, subject to the approval settings.

The Free mode covers manual deployments to a handful of machines. Schedules, multi-step packages and some reporting require a paid licence. Version 20.2.31.0, published on 11 November 2026, fixes Auto Download approvals and CLI flag handling and adds a deployment command for urgent runs.

## Works with

| | |
|---|---|
| Windows client | Windows 11 (23H2–25H2), Windows 10 22H2 |
| Windows Server | 2016, 2019, 2022, 2025 |
| Architecture | x64 console; x86 and x64 targets |
| Protocols | SMB 445, RPC 135, WMI; no agent installed |
| Database | Local database installed with the console |
| Memory | 4 GB for the console host |
| Disk | 2 GB plus space for packages |
| Rights | Domain account with local admin on targets |

## Install

1. Run `Deploy_20.2.31.0.exe` on the console machine.
2. Accept the licence and choose the install folder.
3. Let setup create the local database and the service.
4. Open the console and add credentials under **Options → Credentials**.
5. Add targets from Active Directory or by name, then run a test package.

The console machine needs a stable address and enough disk for packages. It does not have to be a server, but a workstation that sleeps will miss scheduled deployments.

## Silent install

```cmd
Deploy_20.2.31.0.exe /s
```

The `/s` switch runs the installer without a wizard. For a scripted rollout, pair it with a wait and a check for the service:

```powershell
Start-Process .\Deploy_20.2.31.0.exe -ArgumentList "/s" -Wait
Get-Service | Where-Object Name -like "*PDQ*"
```

The console starts on first launch and asks for a database location. In a lab, accept the defaults; in production, point it at a disk with room for package history and logs.

## Verify the download

```powershell
Get-FileHash .\Deploy_20.2.31.0.exe -Algorithm SHA256
Get-AuthenticodeSignature .\Deploy_20.2.31.0.exe
```

The hash must match the value above and the signature must resolve to PDQ.com. A mismatch means the file was altered; do not run it on a console that holds domain credentials.

## Troubleshooting

**Access denied on targets.** The credential used for deployment needs local administrator rights on the target. A domain account with a Group Policy restriction on local logon will fail even when it is in the Administrators group.

**Target shows as offline.** Deploy reaches machines over SMB and RPC. Check TCP 445 and 135, the Windows firewall profile and DNS resolution from the console.

**Package exits with 1603.** The installer itself failed, not the deployment. Run the same command locally on the target with logging enabled, fix the underlying MSI error, then republish the package.

**Scheduled deployment never runs.** Confirm the schedule is enabled, the target group is not empty and the service account can read the package share. Free mode does not run schedules at all.

**Auto Download does not refresh.** Approvals may be holding new versions, or the package was pruned from the library. Check the approvals pane and the package history.

## FAQ

**Is PDQ Deploy free?**
There is a Free mode for manual deployments. Schedules, approvals and larger environments need a paid licence.

**Does it install an agent on targets?**
No. Deployment runs over SMB and WMI with the credentials you provide, which keeps the endpoint clean but requires network access to admin shares.

**Can it deploy to workgroup machines?**
Yes, with a local administrator account on each target and matching credentials stored in the console.

**Does 20.2 support Windows Server 2025?**
Yes. The console and the deployment targets cover Windows Server 2016 through 2025 and current Windows 11 builds.

Install the console, add one test machine and push a small package to it; a green result in the deployment window proves the credentials, ports and package before the first schedule goes live.
