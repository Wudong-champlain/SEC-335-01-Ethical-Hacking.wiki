# SEC-335 Week 3 - Class Activity 3.1: DNS Enumeration
> **Name:** Wu  
> **Platform:** Kali Linux  
> **Network:** `10.0.5.0/24`  
> **DNS Server Found:** `10.0.5.20`

---

## 📋 Table of Contents

- [1) GitHub setup from Kali (SSH access so I don't type a password every push)](#1-github-setup-from-kali-ssh-access-so-i-dont-type-a-password-every-push)
- [2) Deliverable 1 — DNS Enumeration Using Bash (TCP/53 scan)](#2-deliverable-1--dns-enumeration-using-bash-tcp53-scan)
- [3) DNS Reverse Lookup (single host test)](#3-dns-reverse-lookup-single-host-test)
- [4) Deliverable 3 — PTR sweep script (dns-resolver.sh)](#4-deliverable-3--ptr-sweep-script-dns-resolversh)
- [5) Deliverable 5 — Find DNS servers using Nmap (TCP/53)](#5-deliverable-5--find-dns-servers-using-nmap-tcp53)
- [6) Deliverable 6 — Reverse lookups with Nmap (-sL) using a specific DNS server](#6-deliverable-6--reverse-lookups-with-nmap--sl-using-a-specific-dns-server)
- [7) Zone Transfer demo (zonetransfer.me) + parsing zt.txt](#7-zone-transfer-demo-zonetransferme--parsing-zttxt)
- [Reflection (Deliverable 9)](#-reflection-deliverable-9)

---

## 1) GitHub setup from Kali (SSH access so I don't type a password every push)

### What I did

I pushed my Week 3 scripts to my GitHub repo. At first GitHub kept prompting for a password/token, so I switched my repo from HTTPS to SSH using an SSH key. This let me `git push` without entering credentials every time.

### Commands I used (full sequence)

**Start SSH agent**
```bash
eval "$(ssh-agent -s)"
```

**Generate an SSH key (ed25519)**
```bash
ssh-keygen -t ed25519 -C "wu.dong@mymail.champlain.edu"
```

**Show the public key so I could copy it into GitHub**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Add the private key to the ssh-agent**
```bash
ssh-add ~/.ssh/id_ed25519
```

**Test SSH authentication to GitHub**
```bash
ssh -T git@github.com
```

**Switch the repo remote from HTTPS to SSH**
```bash
cd ~/SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-
git remote -v
git remote set-url origin git@github.com:Wudong-champlain/SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-.git
git remote -v
```

**Push using SSH (no password prompt)**
```bash
git push
```

---

## 2) Deliverable 1 — DNS Enumeration Using Bash (TCP/53 scan)

### What I did

I used a bash script to scan the `10.0.5.0/24` network for hosts responding on TCP port 53 (DNS). This identified which system(s) were acting as DNS servers.

### Command used
```bash
./portscanner2.sh 10.0.5 53
```

### Result

The scan returned:
```
10.0.5.20,53
```

(meaning `10.0.5.20` responded on TCP port 53)

### Script used (portscanner2.sh)

Below is the script content I used:
```bash
#!/bin/bash
# Usage: ./portscanner2.sh 10.0.5 53

network_prefix="$1"
port="$2"

if [[ -z "$network_prefix" || -z "$port" ]]; then
  echo "Usage: $0 <network_prefix> <port>"
  echo "Example: $0 10.0.5 53"
  exit 1
fi

echo "ip,port"
for host in $(seq 1 254); do
  ip="${network_prefix}.${host}"
  timeout 0.4 bash -c "echo >/dev/tcp/$ip/$port" 2>/dev/null
  if [[ $? -eq 0 ]]; then
    echo "$ip,$port"
  fi
done
```

---

## 3) DNS Reverse Lookup (single host test)

### What I did

After finding the DNS server (`10.0.5.20`), I used `nslookup` and forced it to query that DNS server. This confirmed PTR records were available.

### Command used
```bash
nslookup 10.0.5.21 10.0.5.20
```

### Result

`10.0.5.21` resolved to `bios.shire.org`

---

## 4) Deliverable 3 — PTR sweep script (dns-resolver.sh)

### What I did

I ran a script that loops through every IP in the `10.0.5.0/24` range and uses `nslookup` against `10.0.5.20` to find reverse DNS (PTR) names. This produced a list of hostnames on the network.

### Command used
```bash
./dns-resolver.sh 10.0.5 10.0.5.20
```

### Script used (dns-resolver.sh)

Below is the script content I used:
```bash
#!/bin/bash
# Usage: ./dns-resolver.sh 10.0.5 10.0.5.20

network_prefix="$1"
dns_server="$2"

if [[ -z "$network_prefix" || -z "$dns_server" ]]; then
  echo "Usage: $0 <network_prefix> <dns_server>"
  echo "Example: $0 10.0.5 10.0.5.20"
  exit 1
fi

echo "dns resolution for $network_prefix"
for host in $(seq 1 254); do
  ip="${network_prefix}.${host}"
  out=$(nslookup "$ip" "$dns_server" 2>/dev/null | grep -E "name =" )
  if [[ -n "$out" ]]; then
    ptr=$(echo "$out" | awk -F'name = ' '{print $2}' | tr -d '\r')
    echo "${host}.${network_prefix}.in-addr.arpa  name = ${ptr}"
  fi
done
```

### Result (examples from output)

The PTR sweep returned multiple hosts such as:

- `mail.shire.org`
- `www.shire.org`
- `bios.shire.org`
- `ns.shire.org`
- `cupcake.shire.org`
- `fw-rivendell.shire.org`

---

## 5) Deliverable 5 — Find DNS servers using Nmap (TCP/53)

### What I did

I used Nmap to scan only TCP/53 across the `10.0.5.0/24` network and saved the output into a grepable file.

### Commands used
```bash
sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
cat dns-servers2.txt | awk '/53\/open/ {print $2}' | sort -u
```

### Result

This confirmed the DNS server:
```
10.0.5.20
```

---

## 6) Deliverable 6 — Reverse lookups with Nmap (-sL) using a specific DNS server

### What I did

I used an Nmap list scan (`-sL`) and specified the DNS server (`10.0.5.20`) so it would resolve hostnames while listing the targets.

### Commands used
```bash
sudo nmap -sL --dns-servers 10.0.5.20 10.0.5.0/24
```

**(Used this for a cleaner hostname/IP list when needed:)**
```bash
sudo nmap -sL --dns-servers 10.0.5.20 10.0.5.0/24 | \
awk '/Nmap scan report for/ && /\(/ {gsub(/[()]/,""); print $5" "$6}'
```

---

## 7) Zone Transfer demo (zonetransfer.me) + parsing zt.txt

### What I did

I demonstrated a successful zone transfer using `zonetransfer.me` (an intentionally vulnerable demo zone). I pulled the NS records, performed AXFR, saved the results to `zt.txt`, verified the file had content, and parsed it.

### Commands used (nameservers)
```bash
dig @8.8.8.8 +short NS zonetransfer.me
```

### Commands used (zone transfer)
```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt
dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt
```

### Verify the file had data
```bash
wc -l zt.txt
```

### Parse the zone transfer file (teacher's command)
```bash
cat zt.txt | awk '{print $1"\t\t"$5}' | grep -v ";"
```

---

## 💡 Reflection (Deliverable 9)

This lab showed me how DNS can leak a lot about a network without doing heavy port scans. After scanning TCP/53, I found the DNS server at `10.0.5.20` and used it for reverse lookups. The PTR records revealed hostnames like `mail`, `www`, and `bios`, which makes it easier to guess the role of each system. The zone transfer demo also made it clear why AXFR should normally be blocked because it can expose a lot of DNS information all at once.

---