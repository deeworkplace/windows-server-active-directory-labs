# Windows Server and Active Directory Labs

Hands-on home lab documenting Windows Server administration, Active Directory, DNS, DHCP, Group Policy, security auditing, Windows client administration, and Microsoft Entra hybrid identity.

## Active Directory Home Lab Curriculum

This repository documents practical exercises performed in a virtualized Windows environment. The labs cover foundational domain services, user and group administration, security configurations, troubleshooting, and hybrid identity.

The curriculum is organized into five phases, progressing from Windows Server fundamentals to Active Directory administration and Microsoft cloud integration.

## Lab Environment

| Component | Configuration |
|---|---|
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 |
| Domain | `corp.northstar.local` |
| Domain Controller | `WIN-SRV-DC01` |
| Client Computer | `WIN-CLIENT01` |
| Virtualization | Oracle VirtualBox |

## Learning Progress

| Phase | Focus Area | Status |
|---|---|---|
| Phase 1 | Windows Server and Active Directory Fundamentals | Completed |
| Phase 2 | Windows Server Security and Monitoring | Completed |
| Phase 3 | Active Directory Administration | In Progress |
| Phase 4 | Windows Server Administration | Planned |
| Phase 5 | Hybrid Identity and Microsoft Cloud | Planned |

---

## Phase 1: Windows Server and Active Directory Fundamentals

| Lab | Topic | Status | Documentation |
|---:|---|---|---|
| 01 | Windows Server VM Setup | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/01-windows-server-vm-setup.md) |
| 02 | Active Directory Domain Controller | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/02-active-directory-domain-controller-setup.md) |
| 03 | DNS Configuration | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/03-dns-configuration-and-verification.md) |
| 04 | Windows Client Setup and Domain Join | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/04-windows-client-setup-and-domain-join.md) |
| 05 | Active Directory User Management | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/05-active-directory-user-management.md) | 
| 06 | DHCP Server Configuration | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/06-dhcp-server-configuration.md) |
| 07 | Group Policy Basics | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/07-group-policy-basics.md) |

## Phase 2: Windows Server Security and Monitoring

| Lab | Topic | Status | Documentation |
|---:|---|---|---|
| 08 | PowerShell Script Block Logging | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/08-powershell-script-block-logging.md) |
| 09 | PowerShell Logging Investigation | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/09-powershell-logging-investigation.md) |
| 10 | Windows Security Auditing | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/10-windows-security-auditing.md) |
| 11 | Account Lockout and Password Policies | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/11-account-lockout-and-password-policies.md) |
| 11b| Account Lockout Support Scenario | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/16-active-directory-file-permissions-and-departmental-access.md) |
| 12 | Windows Account Management Auditing | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/12-windows-account-management-auditing.md) |
| 13 | Advanced Group Policy Security Settings | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/13-advanced-group-policy-security-settings.md) |

## Phase 3: Active Directory Administration

| Lab | Topic | Status | Documentation |
|---:|---|---|---|
| 14 | Organizational Units (OUs) | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/14-organizational-units-ou-management.md) |
| 15 | Active Directory Security Groups | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/15-active-directory-security-groups-and-access-management.md) |
| 16 | File Sharing and NTFS Permissions | Completed | [View](https://github.com/deeworkplace/windows-server-active-directory-labs/blob/main/labs/16-active-directory-file-permissions-and-departmental-access.md) |
| 17 | User and Group Access Management | Next | Not Yet Written
| 18 | Active Directory Troubleshooting | Planned | Not Yet Written
## Phase 4: Windows Server Administration

| Lab | Topic | Status | Documentation |
|---:|---|---|---|
| 19 | DNS Troubleshooting | Planned | Not Yet Written
| 20 | DHCP Troubleshooting | Planned | Not Yet Written
| 21 | Windows Server Backup and Recovery | Planned | Not Yet Written
| 22 | Windows Client Troubleshooting | Planned | Not Yet Written

## Phase 5: Hybrid Identity and Microsoft Cloud

| Lab | Topic | Status | Documentation |
|---:|---|---|---|
| 23 | Hybrid Identity Preparation | Planned | Not Yet Written
| 24 | Microsoft Entra Connect | Planned | Not Yet Written 
| 25 | Active Directory and Entra ID Synchronization | Planned | Not Yet Written
| 26 | Hybrid Identity Verification and Troubleshooting | Planned | Not Yet Written

---

## Documentation and Evidence

Each completed lab includes documentation covering:

- Lab objectives and environment.
- Configuration steps and commands.
- Testing and verification results.
- Findings and conclusions.

Screenshots are maintained separately in the repository's `screenshots` directory and referenced in the corresponding lab documentation.

## Project Goals

- Build practical Windows Server and Active Directory administration skills.
- Understand Group Policy configuration and management.
- Practice user account and security group administration
