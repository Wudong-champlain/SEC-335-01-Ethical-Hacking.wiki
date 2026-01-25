# SEC-335 Lab 2.2 - Port Scanning 2
> **Author:** Wu  
> **Objective:** Understand how host discovery and port scanning behave when ICMP is blocked, how ARP can still reveal live hosts on the same subnet, and how enabling Windows services (Remote Desktop, Network Discovery, File and Printer Sharing) changes what ports are exposed and what Nmap can identify.

---

## 📋 Table of Contents

- [Network Info](#-network-info)
- [Deliverable 1 - ICMP, ARP, and Filtered Port](#-deliverable-1---icmp-arp-and-filtered-port)
- [Deliverable 2 - Enable RDP and Scan TCP/3389](#-deliverable-2---enable-rdp-and-scan-tcp3389)
- [Deliverable 3 - RDP from Kali to Windows (FreeRDP)](#-deliverable-3---rdp-from-kali-to-windows-freerdp)
- [Deliverable 4 - Version Detection on RDP Port (-sV)](#-deliverable-4---version-detection-on-rdp-port--sv)
- [Deliverable 5 - OS Detection, Script Scanning, Traceroute (-A)](#-deliverable-5---os-detection-script-scanning-traceroute--a)
- [Deliverable 6 - Scan TCP Ports 1-6000](#-deliverable-6---scan-tcp-ports-1-6000)
- [Deliverable 7 - Enable Network Discovery and File/Printer Sharing, Then Rescan](#-deliverable-7---enable-network-discovery-and-fileprinter-sharing-then-rescan)
- [Deliverable 8 - Version Scan Only Exposed Ports](#-deliverable-8---version-scan-only-exposed-ports)
- [Deliverable 9 - -A Scan Only Exposed Ports](#-deliverable-9----a-scan-only-exposed-ports)
- [Deliverable 10 - Nmap Wiki Entry (What I Added)](#-deliverable-10---nmap-wiki-entry-what-i-added)
- [Deliverable 11 - Reflection](#-deliverable-11---reflection)
- [Commands Used (Full List)](#-commands-used-full-list)

---

## 🌐 Network Info

### Windows 10 Host
- **IP Address:** `10.0.17.53`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `10.0.17.1`
- **Host/User Context:** Local machine account seen in whoami output: `eth-hack-win\wu`

### Kali Host
- **Interface:** `eth0`
- **IP Address:** `10.0.17.24/24`

---

## 🔍 Deliverable 1 - ICMP, ARP, and Filtered Port

### Step 1: Identify Windows IP

On Windows (Command Prompt):
```cmd
ipconfig
```

**Result:** Windows IPv4 was `10.0.17.53`.

### Step 2: Confirm Kali IP on eth0

On Kali:
```bash
ip a
```

**Result:** Kali eth0 was `10.0.17.24/24`.

### Step 3: Ping Windows from Kali (Expected: fail)

On Kali:
```bash
ping -c 4 10.0.17.53
```

**Result:** Ping failed with 100% packet loss.

### Step 4: Ping Kali from Windows (Expected: success)

On Windows:
```cmd
ping 10.0.17.24
```

**Result:** Ping succeeded (replies received).

### Step 5: Wireshark capture on Kali eth0

I ran Wireshark on eth0 and used a filter to focus on ARP/IP related to the Windows target.
I confirmed that the host was discovered by ARP traffic rather than ICMP.

### Step 6: Nmap scan of TCP/9999 (Expected: filtered)

On Kali:
```bash
sudo nmap -p 9999 10.0.17.53
```

**Result:**
```
9999/tcp filtered abyss
```

Host still showed "up" even though ICMP failed, because ARP traffic is allowed on the local network.

---

## 🖥️ Deliverable 2 - Enable RDP and Scan TCP/3389

### Step 1: Enable Remote Desktop on Windows

On Windows:

**Settings → System → Remote Desktop → Enable Remote Desktop = ON**

### Step 2: Scan RDP port from Kali

On Kali:
```bash
sudo nmap -p 3389 10.0.17.53
```

**Result:** RDP port `3389/tcp` showed `open (ms-wbt-server)`.

---

## 🔐 Deliverable 3 - RDP from Kali to Windows (FreeRDP)

### Step 1: Update Kali package lists

On Kali:
```bash
sudo apt update
```

### Step 2: Install FreeRDP client

On Kali:
```bash
sudo apt install -y freerdp3-x11
```

### Step 3: Attempted RDP (initial failure due to wrong user)

I initially tried connecting with the wrong user (champususer) and received a logon failure.

To confirm the correct user, I checked Windows:
```cmd
whoami
```

**Result:**
```
eth-hack-win\wu
```

### Step 4: Successful RDP connection using correct user format

On Kali:
```bash
xfreerdp3 /v:10.0.17.53 /u:eth-hack-win\\wu /p:'YOUR_WU_PASSWORD' /cert:ignore /dynamic-resolution +clipboard
```

**Result:** RDP session successfully connected to the Windows desktop.

---

## 🔬 Deliverable 4 - Version Detection on RDP Port (-sV)

On Kali:
```bash
sudo nmap -sV -p 3389 10.0.17.53
```

**Result:** Nmap returned version/service details for RDP (Microsoft Terminal Services style output).

---

## 🎯 Deliverable 5 - OS Detection, Script Scanning, Traceroute (-A)

On Kali:
```bash
sudo nmap -A -p 3389 10.0.17.53
```

**Result:** Nmap produced more verbose information including scripts, service details, and OS guesses. I noted that OS detection can be inaccurate if Nmap does not see enough open/closed ports.

---

## 📊 Deliverable 6 - Scan TCP Ports 1-6000

On Kali:
```bash
sudo nmap -p 1-6000 10.0.17.53
```

**Result:** Most ports were filtered/no-response, with RDP still open.

---

## 🔓 Deliverable 7 - Enable Network Discovery and File/Printer Sharing, Then Rescan

### Step 1: Enable Windows sharing features

On Windows:

**Control Panel → Network and Sharing Center → Change advanced sharing settings**

- **Turn on Network discovery**
- **Turn on File and printer sharing**

### Step 2: Rescan ports 1-6000

On Kali:
```bash
sudo nmap -p 1-6000 10.0.17.53
```

**Result:** New open ports appeared:
```
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
3389/tcp open  ms-wbt-server
```

---

## 🔍 Deliverable 8 - Version Scan Only Exposed Ports

On Kali:
```bash
sudo nmap -sV -p 135,139,445,3389 10.0.17.53
```

**Result:** Nmap returned version/service identification for the exposed ports.

---

## 🎯 Deliverable 9 - -A Scan Only Exposed Ports

On Kali:
```bash
sudo nmap -A -p 135,139,445,3389 10.0.17.53
```

**Result:** Nmap provided deeper detail (SMB/NetBIOS + RDP scripts, service info, etc.).

---

## 📝 Deliverable 10 - Nmap Wiki Entry (What I Added)

For the Nmap wiki entry, I documented the main commands and flags used in this lab and what they do:

- **`-p`** → scan specific port(s) or ranges (`-p 9999`, `-p 3389`, `-p 1-6000`, `-p 135,139,445,3389`)
- **`-sV`** → service/version detection
- **`-A`** → aggressive scan (OS detection, script scanning, traceroute)
- **Host discovery notes:** why a host can show "up" from ARP even if ICMP ping fails

(Then I linked my wiki page in the submission.)

---

## 💡 Deliverable 11 - Reflection

This lab made it really clear that ping is not the same thing as "host is up." When I pinged the Windows machine from Kali, it failed completely, but Nmap still detected the host. The reason was visible in Wireshark. Kali was able to send ARP requests like "Who has 10.0.17.53?" and the network responded at layer 2. So even with ICMP blocked, the system was still discoverable because both machines were on the same local subnet and ARP was allowed.

Another thing that stood out was the difference between **filtered** and **open**. When I scanned port 9999, it was reported as filtered. That did not mean the port was open or closed. It meant the scan could not confirm either way because traffic was being dropped or blocked. Once I enabled Remote Desktop, port 3389 became clearly open and Nmap could identify it as an RDP service.

The biggest change happened when I enabled Network Discovery and File and Printer Sharing on Windows. After turning those on, the rescan showed new ports opening up, especially SMB-related ports (135, 139, 445). That was a good example of how changing one setting on a host can suddenly increase the attack surface. It also helped show why defenders care about minimizing exposed services and why scans before and after configuration changes can look completely different.

---

## 🛠️ Commands Used (Full List)

### Kali Commands
```bash
ip a
ping -c 4 10.0.17.53
sudo nmap -p 9999 10.0.17.53
sudo nmap -p 3389 10.0.17.53
sudo apt update
sudo apt install -y freerdp3-x11
xfreerdp3 /v:10.0.17.53 /u:eth-hack-win\\wu /p:'YOUR_WU_PASSWORD' /cert:ignore /dynamic-resolution +clipboard
sudo nmap -sV -p 3389 10.0.17.53
sudo nmap -A -p 3389 10.0.17.53
sudo nmap -p 1-6000 10.0.17.53
sudo nmap -sV -p 135,139,445,3389 10.0.17.53
sudo nmap -A -p 135,139,445,3389 10.0.17.53
```

### Windows Commands
```cmd
ipconfig
ping 10.0.17.24
whoami
```