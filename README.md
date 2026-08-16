# Network Reconnaissance & Security Assessment with Nmap

## Overview

This project demonstrates network discovery, host enumeration, service fingerprinting, Active Directory reconnaissance, firewall-control validation, and SMB security assessment in an isolated VirtualBox lab.

I used Kali Linux and Nmap to identify live hosts, compare network exposure with Windows Firewall enabled versus temporarily disabled, enumerate Windows workstation services, identify a Domain Controller by its exposed Active Directory services, and validate SMB security controls. The Windows firewall was restored after testing.

---

## Lab Environment

| System | Address | Role |
|---|---:|---|
| **Kali Linux** | `10.10.10.10` | Analyst / scanner |
| **WS01** | `10.10.10.20` | Windows 11 workstation |
| **DC01** | `10.10.10.5` | Active Directory Domain Controller |
| **Domain** | — | `corp.cyberlab.test` |
| **Lab subnet** | `10.10.10.0/24` | Isolated VirtualBox network |

---

## Objectives

- Discover active systems on the lab subnet.
- Identify the effect of host firewall controls on remote enumeration.
- Enumerate exposed TCP services on a Windows endpoint.
- Fingerprint services on an Active Directory Domain Controller.
- Infer host role from exposed network services.
- Perform targeted NSE-based SMB analysis.
- Validate SMB signing and supported protocol dialects.
- Restore defensive controls after testing.

---

# Assessment Walkthrough

## 1. Network Discovery

Kali was configured with a dedicated interface on the `10.10.10.0/24` lab network. A ping-style host discovery scan identified three active systems:

```bash
sudo nmap -sn 10.10.10.0/24
```

The scan identified:

```text
10.10.10.5   DC01
10.10.10.10  Kali
10.10.10.20  WS01
```

![Network Discovery](screenshots/01-network-discovery.png)

This established the initial attack surface before performing targeted enumeration.

---

## 2. Firewall-Control Validation on WS01

Before deeper scanning, Windows Firewall status was checked on WS01.

![Windows Firewall Enabled](screenshots/02-windows-firewall-enabled.png)

All three profiles were enabled:

```text
Domain   True
Private  True
Public   True
```

With the firewall enabled, Nmap reported all 1,000 default TCP ports as filtered.

For a controlled comparison inside the isolated lab, the firewall was temporarily disabled. Repeating the SYN scan exposed three Windows services:

```text
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
```

![WS01 Firewall Comparison](screenshots/03-ws01-firewall-comparison.png)

This demonstrated the difference between **host discovery** and **service exposure**. The workstation remained reachable at the network layer while the host firewall prevented meaningful TCP enumeration.

---

## 3. WS01 Service Fingerprinting

A service/version scan was then performed against WS01:

```bash
sudo nmap -sV 10.10.10.20
```

![WS01 Service Detection](screenshots/04-ws01-service-detection.png)

Nmap identified:

| Port | Service | Interpretation |
|---:|---|---|
| 135/tcp | Microsoft Windows RPC | Remote procedure call infrastructure |
| 139/tcp | NetBIOS Session Service | Legacy Windows session/file-sharing service |
| 445/tcp | Microsoft-DS / SMB | Windows file sharing and remote administration |

Nmap also identified the target as a Windows system.

---

# Domain Controller Enumeration

## 4. DC01 Service Enumeration

Service/version detection against DC01 produced a much richer network profile:

```bash
sudo nmap -sV 10.10.10.5
```

![DC01 Service Enumeration](screenshots/05-dc01-service-enumeration.png)

Key findings included:

| Port | Service | Security / Infrastructure Context |
|---:|---|---|
| 53 | DNS | AD-integrated name resolution |
| 88 | Kerberos | Domain authentication |
| 135 | MSRPC | Windows RPC |
| 139 | NetBIOS | Windows session services |
| 389 | LDAP | Active Directory directory service |
| 445 | SMB | File sharing / remote administration |
| 464 | Kerberos password change | Credential management |
| 593 | RPC over HTTP | Windows RPC transport |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog LDAP | Forest-wide directory queries |
| 3269 | Global Catalog LDAPS | Encrypted Global Catalog access |
| 5985 | WinRM | Windows remote management |

Nmap also revealed:

```text
Host: DC01
Domain: corp.cyberlab.test
Site: Default-First-Site-Name
OS family: Windows
```

The combination of **DNS + Kerberos + LDAP + Global Catalog + SMB + WinRM** strongly indicated that the system was functioning as an Active Directory Domain Controller.

---

## 5. OS Fingerprinting

Nmap OS detection was performed against DC01:

```bash
sudo nmap -O 10.10.10.5
```

![DC01 OS Detection](screenshots/06-dc01-os-detection.png)

Nmap identified a Microsoft Windows server-class system, but also warned that the result was unreliable because the scan did not have the ideal combination of open and closed ports.

The OS result was therefore treated as a **heuristic fingerprint**, not a confirmed operating-system version.

This distinction is important during network assessment: scanner output should be interpreted according to its confidence and test conditions rather than treated as fact automatically.

---

## 6. NSE Enumeration and SMB Security

A targeted default-script scan was run against the major Active Directory services:

```bash
sudo nmap -sC -p 53,88,135,139,389,445,464,593,636,3268,3269,5985 10.10.10.5
```

![DC01 NSE Enumeration](screenshots/07-dc01-nse-enumeration.png)

The scan confirmed the NetBIOS hostname `DC01` and produced an important defensive finding:

```text
SMB 3.1.1
Message signing enabled and required
```

Requiring SMB signing helps protect SMB communications from tampering and reduces exposure to certain man-in-the-middle and relay scenarios.

A focused SMB scan was then performed:

```bash
sudo nmap -p 445 --script smb-protocols,smb2-security-mode,smb2-time 10.10.10.5
```

![DC01 SMB Security](screenshots/08-dc01-smb-security.png)

Supported dialects included:

```text
2.0.2
2.1
3.0
3.0.2
3.1.1
```

SMBv1 was **not advertised** by the protocol enumeration, which is a positive hardening observation. SMB signing remained enabled and required.

---

## 7. Control Restoration

The WS01 firewall was re-enabled after the controlled enumeration test.

![Firewall Restored](screenshots/09-firewall-restored.png)

This returned all Domain, Private, and Public firewall profiles to their original enabled state.

---

# Findings Summary

| Finding | Assessment |
|---|---|
| Three active hosts identified | Established the lab attack surface |
| WS01 showed 1,000 filtered TCP ports with firewall enabled | Host firewall significantly restricted remote enumeration |
| WS01 exposed 135/139/445 when firewall was disabled | Demonstrated the services protected by host firewall controls |
| DC01 exposed DNS, Kerberos, LDAP, SMB, Global Catalog, and WinRM | Network enumeration clearly revealed Domain Controller functionality |
| LDAP disclosed `corp.cyberlab.test` | Directory services exposed useful infrastructure metadata |
| SMB signing enabled and required | Positive defensive control |
| SMBv1 not advertised | Positive protocol-hardening observation |
| OS fingerprint was non-exact | Scanner confidence was interpreted correctly instead of overstated |

---

# Defensive Recommendations

- Keep host-based firewalls enabled and restrict inbound access to required services only.
- Limit SMB, RPC, LDAP, and WinRM exposure to trusted administrative and internal network segments.
- Continue requiring SMB signing where operationally appropriate.
- Keep SMBv1 disabled and use supported modern SMB dialects.
- Segment Domain Controllers from unnecessary workstation and user network access.
- Monitor authentication and directory-service traffic for anomalous access patterns.
- Treat scanner fingerprinting as evidence to validate, not as definitive proof by itself.

---

# Tools & Technologies

- Kali Linux
- Nmap 7.99
- Nmap Scripting Engine (NSE)
- Windows 11
- Windows Server / Active Directory
- Windows Defender Firewall
- SMB
- Kerberos
- LDAP / LDAPS
- DNS
- WinRM
- TCP/IP
- VirtualBox

---

# Skills Demonstrated

- Network reconnaissance
- Host discovery
- TCP SYN scanning
- Service and version detection
- Windows service enumeration
- Active Directory reconnaissance
- Firewall-control testing
- OS fingerprint interpretation
- Nmap NSE usage
- SMB protocol assessment
- Security-control validation
- Attack-surface analysis
- Defensive remediation and cleanup
- Technical documentation

---

# Key Takeaways

The main lesson from this project was that enumeration quality depends heavily on defensive controls and context.

A host can be **reachable but not meaningfully enumerable** when a firewall silently filters probes. Once the control was temporarily removed in the isolated lab, Windows RPC, NetBIOS, and SMB became visible immediately.

The Domain Controller demonstrated the opposite side of the assessment: its required infrastructure services exposed enough information to identify its role, domain, and administrative surface. The goal was therefore not simply to find open ports, but to interpret what those ports reveal about the system and which controls reduce unnecessary exposure.

This project demonstrates a complete assessment flow:

```text
Host Discovery
      ↓
Firewall Validation
      ↓
Service Enumeration
      ↓
Host-Role Identification
      ↓
OS / Protocol Fingerprinting
      ↓
Security-Control Assessment
      ↓
Control Restoration
```
