# SEC-335 - Assignment 3.2: DNS Uses both UDP and TCP

> **Name:** Wu  
> **System:** Kali Linux  
> **Week/Folder:** `SEC335/week3`  
> **Goal:** Prove DNS can use **UDP** and **TCP** by scanning and capturing traffic with Wireshark.

---

## 📋 Table of Contents

- [1) Identify my DNS server (needed because my lab network is 10.0.17.x)](#1-identify-my-dns-server-needed-because-my-lab-network-is-10017x)
- [2) Nmap scan to check BOTH tcp/53 and udp/53 (Deliverable: Screenshot)](#2-nmap-scan-to-check-both-tcp53-and-udp53-deliverable-screenshot)
- [3) Wireshark capture for DNS traffic (Deliverable 1 + 2)](#3-wireshark-capture-for-dns-traffic-deliverable-1--2)
- [4) Deliverable 1 — Show DNS over UDP using nslookup](#4-deliverable-1--show-dns-over-udp-using-nslookup)
- [5) Deliverable 2 — Force DNS over TCP and capture tcp/53 traffic](#5-deliverable-2--force-dns-over-tcp-and-capture-tcp53-traffic)
- [6) Deliverable 3 — Zone transfer uses TCP (Follow TCP Stream)](#6-deliverable-3--zone-transfer-uses-tcp-follow-tcp-stream)
- [Reflection (Short)](#-reflection-short)

---

## 1) Identify my DNS server (because my network is 10.0.17.x)

### Command used
```bash
cat /etc/resolv.conf
```

### Result

My system was using:
```
nameserver 10.0.17.2
```

So instead of using `10.0.5.22` from the teacher example, I used my DNS server: `10.0.17.2`.

---

## 2) Nmap scan to check BOTH tcp/53 and udp/53

### Command used
```bash
sudo nmap -sU -sT -p 53 -sV --reason -T4 10.0.17.2
```

### Result (what I looked for)
```
53/tcp open
53/udp open
```
<img width="624" height="182" alt="image" src="https://github.com/user-attachments/assets/f8d198ca-fb1e-4376-8aa9-c2af203fc8b6" />

This confirmed DNS was listening on both TCP and UDP.

---

## 3) Wireshark capture for DNS traffic

### Start Wireshark
```
Open Wireshark
```

### Capture settings

- **Interface:** `eth0`
- **Capture filter:**
```
port 53
```

---

## 4) Deliverable 1 — Show DNS over UDP using nslookup

### Command used (UDP is default)
```bash
nslookup google.com 10.0.17.2
```

### What I verified in Wireshark

- Packets were **UDP**
- Destination port was **53**
- Protocol showed **DNS query/response**

📸 **Screenshot:**
<img width="621" height="443" alt="image" src="https://github.com/user-attachments/assets/662bdf2c-44bb-488b-ac41-708b74837b33" />

---

## 5) Deliverable 2 — Force DNS over TCP and capture tcp/53 traffic

### Command used (force TCP)
```bash
nslookup -vc google.com 10.0.17.2
```

### What I verified in Wireshark

- Packets were **TCP**
- Destination port was **53**
- I could see the **TCP handshake** and the DNS exchange

**(Optional display filter I used to view only TCP/53 traffic)**
```
tcp.port == 53
```

📸 **Screenshot:**
<img width="629" height="266" alt="image" src="https://github.com/user-attachments/assets/7880c62a-38cc-4b2b-ad45-29a8ca29f3e2" />

---

## 6) Deliverable 3 — Zone transfer uses TCP (Follow TCP Stream)

### What I did

The lab wanted proof that zone transfers (AXFR) use TCP, and a screenshot of the TCP stream.

### Wireshark capture settings

I changed capture to monitor the correct interface:

- **Interface:** `eth0`
- **Capture filter:**
```
port 53
```

### Commands used (repeat Activity 3.1 zone transfer)

**Find nameservers:**
```bash
dig @8.8.8.8 +short NS zonetransfer.me
```

**Perform zone transfers (AXFR):**
```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt
```

**Confirm data was collected:**
```bash
wc -l zt.txt
```

### Wireshark action (to get the required screenshot)

1. Click a TCP/53 packet related to the AXFR transfer
2. Right click → **Follow** → **TCP Stream**
3. Set **"Show data as"** → **ASCII**

📸 **Screenshot:** 
<img width="749" height="205" alt="image" src="https://github.com/user-attachments/assets/6e81c816-693a-4c6d-bfe1-9d796784b333" />
<img width="990" height="350" alt="image" src="https://github.com/user-attachments/assets/aace3515-49cd-41d1-a855-9c4f8db37a69" />
---

## 💡 Reflection (Short)

This lab made it clear why DNS normally uses UDP for speed, but switches to TCP when needed. I verified both protocols by scanning port 53 on my real DNS server (`10.0.17.2`) and then capturing traffic in Wireshark. The `nslookup` test showed normal DNS queries over UDP, and `nslookup -vc` forced TCP so I could see the handshake and DNS response. The zone transfer piece also proved that AXFR data transfers use TCP, which makes sense because it is a larger and more reliable transfer.

---