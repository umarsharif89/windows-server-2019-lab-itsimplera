# Windows Server 2019 Provisioning & Initial Administration

**Intern:** Umar Sharif | **Reg. No:** ITSSA-B02-1066
**Program:** IT Simplera Solutions, System Administration & IT Infrastructure Services
**Phase 02, Module 01** | December 2026

## Overview
Hands-on lab deploying and administering Windows Server 2019 (Desktop Experience) in a VMware virtual machine.

## What was done
- Installed Windows Server 2019 and renamed the server to SRV-01
- Configured Server Manager, Remote Desktop, Windows Update and checked activation status
- Customized the desktop and pinned admin tools to the Start menu
- Installed BitLocker Drive Encryption, Remote Assistance and Wireless LAN Service
- Troubleshot audio, RDP and network connectivity (ipconfig, ping, tracert, nslookup)
- Analyzed Application, System and Security logs in Event Viewer

## Lab environment
| Item | Details |
|---|---|
| Hypervisor | VMware |
| OS | Windows Server 2019 Standard Evaluation, Build 17763 |
| Server name | SRV-01 |
| Resources | 4 GB RAM, 60 GB disk |

## Useful commands
`hostname` `winver` `systeminfo` `slmgr /dli` `ipconfig /all` `ping` `tracert` `nslookup` `Get-WindowsFeature *BitLocker*`

## Screenshots
See the `screenshots/` folder, organised by lab part.

## Report
Full report: `Umar_Sharif_Phase02_Module01_Report.pdf`
