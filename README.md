# Network Reconnaissance & Security Assessment with Nmap

## Overview

This project demonstrates network discovery, host enumeration, service fingerprinting, Active Directory reconnaissance, firewall-control validation, and SMB security assessment in an isolated VirtualBox lab.

I used Kali Linux and Nmap to identify live hosts, compare network exposure with Windows Firewall enabled versus temporarily disabled, enumerate Windows workstation services, identify a Domain Controller by its exposed Active Directory services, and validate SMB security controls. The Windows firewall was restored after testing.

## Lab Environment

| System | Address | Role |
|---|---:|---|
| **Kali Linux** | `10.10.10.10` | Analyst / scanner |
| **WS01** | `10.10.10.20` | Windows 11 workstation |
| **DC01** | `10.10.10.5` | Active Directory Domain Controller |
| **Domain** | — | `corp.cyberlab.test` |
| **Lab subnet** | `10.10.10.0/24` | Isolated VirtualBox network |

## Objectives

- Discover active systems on the lab subnet.
- Identify the effect of host firewall controls on remote enumeration.
- Enumerate exposed TCP services on a Windows endpoint.
- Fingerprint services on an Active Directory Domain Controller.
- Infer host role from exposed network services.
- Perform targeted NSE-based SMB analysis.
- Validate SMB signing and supported protocol dialects.
- Restore defensive controls after testing.

# Assessment Walkthrough

## 1. Network Discovery

```bash
sudo nmap -sn 10.10.10.0/24
```

The scan identified DC01, Kali, and WS01.

![Network Discovery](screenshots/01-network-discovery.png)

## 2. Firewall-Control Validation on WS01

![Windows Firewall Enabled](screenshots/02-windows-firewall-enabled.png)

With Windows Firewall enabled, Nmap reported the default TCP ports as filtered. In the isolated lab, the firewall was temporarily disabled and the scan exposed Windows RPC, NetBIOS, and SMB on ports 135, 139, and 445.

![WS01 Firewall Comparison](screenshots/03-ws01-firewall-comparison.png)

This demonstrated the difference between **host reachability** and **service exposure**.

## 3. WS01 Service Fingerprinting

```bash
sudo nmap -sV 10.10.10.20
```

![WS01 Service Detection](screenshots/04-ws01-service-detection.png)

Nmap identified Microsoft RPC, NetBIOS Session Service, and Microsoft-DS/SMB.

# Domain Controller Enumeration

## 4. DC01 Service Enumeration

```bash
sudo nmap -sV 10.10.10.5
```

![DC01 Service Enumeration](screenshots/05-dc01-service-enumeration.png)

Key services included DNS (53), Kerberos (88), RPC (135), NetBIOS (139), LDAP (389), SMB (445), Kerberos password change (464), LDAPS (636), Global Catalog LDAP/LDAPS (3268/3269), and WinRM (5985).

The combination of **DNS + Kerberos + LDAP + Global Catalog + SMB + WinRM** strongly indicated Active Directory Domain Controller functionality.

## 5. OS Fingerprinting

```bash
sudo nmap -O 10.10.10.5
```

![DC01 OS Detection](screenshots/06-dc01-os-detection.png)

Nmap indicated a Windows server-class system but warned that the result was unreliable because the scan lacked the ideal open/closed-port conditions. The result was therefore treated as a heuristic rather than a confirmed OS version.

## 6. NSE Enumeration and SMB Security

```bash
sudo nmap -sC -p 53,88,135,139,389,445,464,593,636,3268,3269,5985 10.10.10.5
```

![DC01 NSE Enumeration](screenshots/07-dc01-nse-enumeration.png)

The scan confirmed the hostname and showed **SMB 3.1.1 with message signing enabled and required**.

```bash
sudo nmap -p 445 --script smb-protocols,smb2-security-mode,smb2-time 10.10.10.5
```

![DC01 SMB Security](screenshots/08-dc01-smb-security.png)

SMBv1 was not advertised, while modern SMB dialects were supported and signing remained required.

## 7. Control Restoration

![Firewall Restored](screenshots/09-firewall-restored.png)

The WS01 firewall was re-enabled after testing.

# Findings Summary

| Finding | Assessment |
|---|---|
| Three active hosts identified | Established the lab attack surface |
| WS01 ports filtered with firewall enabled | Host firewall restricted remote enumeration |
| WS01 exposed 135/139/445 with firewall disabled | Demonstrated services protected by host firewall |
| DC01 exposed AD infrastructure services | Revealed Domain Controller functionality |
| LDAP disclosed domain metadata | Useful infrastructure information exposed |
| SMB signing enabled and required | Positive defensive control |
| SMBv1 not advertised | Positive protocol-hardening observation |
| OS fingerprint was non-exact | Scanner confidence interpreted correctly |

# Defensive Recommendations

- Keep host-based firewalls enabled and restrict inbound access to required services.
- Limit SMB, RPC, LDAP, and WinRM exposure to trusted segments.
- Continue requiring SMB signing where appropriate.
- Keep SMBv1 disabled.
- Segment Domain Controllers from unnecessary user-network access.
- Monitor authentication and directory-service traffic.
- Treat scanner fingerprinting as evidence to validate, not definitive proof.

# Skills Demonstrated

- Network reconnaissance and host discovery
- TCP SYN scanning
- Service/version detection
- Windows and Active Directory enumeration
- Firewall-control testing
- OS fingerprint interpretation
- Nmap NSE usage
- SMB protocol assessment
- Attack-surface analysis
- Security-control validation and restoration

# What I Learned

- **Reachability and exposure are different.** A host can respond on the network while a host firewall prevents meaningful service enumeration.
- **Service combinations reveal system roles.** DNS, Kerberos, LDAP, SMB, Global Catalog, and WinRM provided enough context to identify DC01 as an Active Directory Domain Controller.
- **Scanner output requires interpretation.** Nmap's OS fingerprint warning demonstrated why confidence and test conditions matter before treating automated output as fact.
- **Open ports are not automatically vulnerabilities.** Required infrastructure services must be evaluated according to business function, network placement, access restrictions, and hardening controls.
- **Defensive controls should be restored after controlled testing.** Temporarily disabling the firewall made its protective effect measurable, but returning the environment to its secure state was part of the assessment workflow.
