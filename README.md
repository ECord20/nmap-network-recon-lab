# 🔐 Network Reconnaissance Lab — Nmap

## Objective
Perform network reconnaissance on an isolated lab environment using Nmap to identify live hosts, open ports, running services, OS fingerprinting, and potential vulnerabilities.

## Environment
- **Attacker:** Kali Linux 2024 (VirtualBox)
- **Target:** Windows Host (192.168.56.1) via Host-Only network
- **Tool:** Nmap 7.99

## Methodology

### 1. Host Discovery (Ping Sweep)
```bash
nmap -sn 192.168.56.0/24
```
**Result:** 3 hosts discovered — Windows host, VirtualBox DHCP, Kali itself.

### 2. Service & OS Detection
```bash
nmap -sV -O 192.168.56.1
```
**Result:** Ports 902, 912 (VMware Auth), 5357 (Microsoft HTTPAPI). OS detected: Windows 10/11 (92% confidence).

### 3. Aggressive Scan
```bash
nmap -A -T4 192.168.56.1 -oN result-lab1.txt
```
**Result:** Confirmed services, traceroute (1 hop), 997 filtered ports.

### 4. Vulnerability Scan
```bash
nmap --script vuln 192.168.56.1 -oN vuln-lab1.txt
```
**Result:** No critical CVEs found. Firewall effectively filtering most attack surface.

## Key Findings
| Port | Service | Risk |
|------|---------|------|
| 902/tcp | VMware Auth Daemon 1.1 | Low |
| 912/tcp | VMware Auth Daemon 1.0 | Low |
| 5357/tcp | Microsoft HTTPAPI 2.0 | Low |

## Conclusions
- Windows Firewall is properly configured, blocking 997/1000 ports
- No critical vulnerabilities exposed on the Host-Only interface
- VMware/VirtualBox management ports are visible but low risk in isolated environments

## Skills Demonstrated
`Nmap` `Network Reconnaissance` `Port Scanning` `OS Fingerprinting` `Vulnerability Assessment` `Linux CLI`
