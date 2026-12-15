<div align="center">

# KALI LINUX | NETWORK RECONNAISSANCE

### DNS Enumeration • Host Discovery • Nmap Scanning

A practical command-line reconnaissance lab using **Kali Linux** and **Nmap 7.99**.

<br>

![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Tool-Nmap%207.99-2D6A4F?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-198754?style=for-the-badge)

</div>

---

## About This Project

This repository documents a basic network reconnaissance exercise performed in the Kali Linux terminal. The workflow moves from DNS resolution to host discovery, followed by TCP-oriented service/OS detection and a UDP top-ports scan.

The screenshots are included as evidence of the commands and terminal output. The results below describe only what is visible in those screenshots.

## Objectives

- Resolve a domain name and review the returned IP addresses.
- Verify the installed Nmap version and build information.
- Check whether a target host responds to Nmap host discovery.
- Run an aggressive Nmap scan and review the reported port and OS-detection results.
- Scan the top 20 UDP ports and interpret their reported states.

## Tools & Environment

| Item | Details |
|---|---|
| Operating system | Kali Linux |
| Network utility | `nslookup` |
| Scanner | Nmap 7.99 |
| Nmap platform | `x86_64-pc-linux-gnu` |
| Target used in screenshots | `192.179.20.100` |
| Domain queried | `google.com` |

---

## Workflow & Commands

### 1. DNS Lookup — `nslookup`

**Command**

```bash
nslookup google.com
```

**Purpose:** Queries the configured DNS resolver to obtain IP address records for a domain.

**Observed output:**
- DNS server: `10.4.10.40`
- DNS server port: `53`
- The response lists multiple IPv4 addresses, including `192.179.20.100`, `192.179.20.102`, `192.179.20.101`, `192.179.20.139`, `192.179.20.138`, and `192.179.20.113`.
- The response also includes IPv6 addresses under `2404:6800:4000:1027::/64`.

**Screenshot**

![DNS lookup using nslookup](assets/01-dns-lookup-nslookup.webp)

> DNS answers can vary by resolver, location, and time. The addresses shown here are the output captured in this lab, not a permanent list of Google IP addresses.

### 2. Verify Nmap Installation

**Command**

```bash
nmap --version
```

**Purpose:** Confirms that Nmap is installed and displays its version and compilation details.

**Observed output:**
- Nmap version: `7.99`
- Platform: `x86_64-pc-linux-gnu`
- The output also lists the compiled libraries and available Nsock engines.

**Screenshot**

![Nmap version output](assets/02-nmap-version.webp)

### 3. Host Discovery

**Command**

```bash
nmap -sn 192.179.20.100
```

**Purpose:** Performs host discovery without carrying out a normal port scan.

**Observed output:**
- Target: `192.179.20.100`
- Reverse-DNS name shown: `ncboms-in-f100.1e100.net`
- Host status: **up**
- Reported latency: approximately `0.00021s`
- One IP address was scanned and reported up.

**Screenshot**

![Nmap host discovery result](assets/03-host-discovery.webp)

### 4. Aggressive Scan

**Command**

```bash
nmap -A 192.179.20.100
```

**Purpose:** Enables Nmap's aggressive detection features, which can include service/version detection, OS detection, default scripts, and traceroute.

**Observed output:**
- The host responded and was reported as up.
- All 1,000 scanned TCP ports were in ignored states.
- Nmap reported: `1000 filtered tcp ports (no-response)`.
- Several possible OS/device matches were displayed, but Nmap did **not** identify an exact operating-system match.
- The traceroute output showed one hop to `192.179.20.100`.

**Interpretation:** The scan did not confirm an open TCP port in the displayed results. A `filtered` state means Nmap could not determine whether the port was open or closed because responses were blocked or unavailable. The OS guesses are not confirmed identifications.

**Screenshot**

![Nmap aggressive scan result](assets/04-aggressive-scan.webp)

### 5. UDP Scan — Top 20 Ports

**Command**

```bash
sudo nmap -sU --top-ports 20 192.179.20.100
```

**Purpose:** Scans the 20 UDP ports Nmap considers most common. `sudo` is used because raw-packet operations commonly require elevated privileges on Linux.

**Observed output:**

The screenshot reports these UDP ports as `open|filtered`:

| UDP port | Service label shown by Nmap |
|---:|---|
| 53 | domain |
| 67 | dhcps |
| 68 | dhcpc |
| 69 | tftp |
| 123 | ntp |
| 135 | msrpc |
| 137 | netbios-ns |
| 138 | netbios-dgm |
| 139 | netbios-ssn |
| 161 | snmp |
| 162 | snmptrap |
| 445 | microsoft-ds |
| 500 | isakmp |
| 514 | syslog |
| 520 | route |
| 631 | ipp |
| 1434 | ms-sql-m |
| 1900 | upnp |
| 4500 | nat-t-ike |
| 49152 | unknown |

**Important interpretation:** `open|filtered` is an **ambiguous** UDP result. It does not prove that a service is open. Nmap uses this state when it cannot distinguish an open UDP port from one whose traffic is being filtered. Further authorized testing would be needed to confirm service availability.

**Screenshot**

![Nmap UDP top ports scan](assets/05-udp-top-ports-scan.webp)

---

## Key Findings

1. The configured DNS resolver returned multiple IPv4 and IPv6 records for `google.com`.
2. Nmap 7.99 was installed and available on the Kali Linux system.
3. Host discovery reported `192.179.20.100` as reachable at the time of the test.
4. The aggressive scan found no confirmed open TCP ports among the 1,000 ports shown; all were reported as filtered.
5. The UDP scan returned `open|filtered` for the listed top 20 ports. These results are inconclusive and should not be described as confirmed open services.
6. Nmap did not produce an exact OS match in the aggressive scan.

## Conclusion

This exercise demonstrates a basic reconnaissance workflow with common Kali Linux networking tools. It covers DNS lookup, tool verification, host discovery, TCP scan interpretation, and UDP scan interpretation.

The main lesson is to read scan states carefully. **`filtered`** and **`open|filtered`** are not the same as confirmed open services, and OS guesses should not be treated as verified device identification.

## Responsible Use

Only scan systems and networks that you own or have explicit permission to assess. The target address in the screenshots is reproduced for documentation; this README does not claim ownership of the target or authorization to scan it. Follow applicable laws, organizational policies, and testing scope.

---

<div align="center">

### Project Documentation

**Created by Mujahid**

*Kali Linux • Nmap • Network Reconnaissance*

</div>
