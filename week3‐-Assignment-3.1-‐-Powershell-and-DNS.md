# SEC-335 - Assignment 3.1: PowerShell and DNS

[![Lab](https://img.shields.io/badge/Lab-PowerShell_DNS-blue)](https://github.com)
[![Tool](https://img.shields.io/badge/Tool-PowerShell_%7C_Git-red)](https://github.com)
[![OS](https://img.shields.io/badge/OS-Windows-green)](https://github.com)

> **Name:** Wu  
> **System:** Windows (PowerShell)  
> **Repo:** `SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-`  
> **Folder:** `SEC335/week3/`

---

## 📋 Table of Contents

- [Pre-Lab: Install Git on Windows + Setup GitHub SSH Access (No Password Prompts)](#pre-lab-install-git-on-windows--setup-github-ssh-access-no-password-prompts)
- [Deliverable 1: Create and Run PowerShell DNS Resolver Script](#deliverable-1-create-and-run-powershell-dns-resolver-script)
- [Deliverable 2: Commit and Push the Script to GitHub](#deliverable-2-commit-and-push-the-script-to-github)
- [Reflection (Short)](#-reflection-short)

---

## Pre-Lab: Install Git on Windows + Setup GitHub SSH Access (No Password Prompts)

### What I did

I installed Git for Windows, verified it worked in PowerShell, then set up SSH authentication to GitHub so I can `git push` without entering my password every time.

### Commands used (verify Git)
```powershell
git --version
```

### Commands used (generate SSH key)
```powershell
ssh-keygen -t ed25519 -C "wu.dong@mymail.champlain.edu"
```

### Commands used (enable + start ssh-agent)
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

### Commands used (add key to ssh-agent)
```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

### Commands used (copy public key to paste into GitHub)
```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

### GitHub action:

Pasted the public key into: **GitHub → Settings → SSH and GPG keys → New SSH key**

### Commands used (test GitHub SSH authentication)
```powershell
ssh -T git@github.com
```

**Result:** Authentication succeeded (GitHub message confirming login).

---

## Deliverable 1: Create and Run PowerShell DNS Resolver Script

### What I did

The lab required creating a PowerShell script that takes:
- a network prefix (example: `192.168.3`)
- a DNS server IP (example: `192.168.4.5`)

Then it loops through hosts 1–254 in the subnet and performs reverse lookups using `Resolve-DnsName` to find PTR records.

### Step 1 — Navigate to my Week 3 folder
```powershell
cd C:\Users\wu\SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-\SEC335\week3
```

### Step 2 — Create the script (dns-resolver.ps1)

I created a script that checks PTR records and prints results like:
```
192.168.3.100 FOSTER202-00.cyber.local
```

### Step 3 — Execution Policy issue (fixed)

At first, PowerShell blocked the script because scripts were disabled. I fixed this by allowing local scripts for my user account.
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### Step 4 — Run the script
```powershell
.\dns-resolver.ps1 192.168.3 192.168.4.5
```

**Result:**

<img width="622" height="327" alt="image" src="https://github.com/user-attachments/assets/110b86bf-7067-47e7-91fa-78bcb533505a" />


---

## Script: `dns-resolver.ps1` (Full Source)
```powershell
param(
  [Parameter(Mandatory=$true)]
  [string]$Network,

  [Parameter(Mandatory=$true)]
  [string]$Server
)

# Usage:
# .\dns-resolver.ps1 192.168.3 192.168.4.5

for ($i = 1; $i -le 254; $i++) {
  $ip = "$Network.$i"

  $result = Resolve-DnsName -DnsOnly $ip -Server $Server -ErrorAction Ignore |
            Where-Object { $_.Type -eq "PTR" } |
            Select-Object -First 1

  if ($null -ne $result) {
    # NameHost usually ends with a dot, remove it
    $name = $result.NameHost.TrimEnd(".")
    Write-Output "$ip $name"
  }
}
```

## Deliverable 2: Commit and Push the Script to GitHub

### What I did

I staged the script, then tried committing, but Git required my author identity to be set on Windows. After configuring `user.name` and `user.email`, the commit worked and I pushed successfully.

### Step 1 — Add file to git

From the repo root:
```powershell
cd C:\Users\wu\SEC-335-01-Ethical-Hacking-Penetration-Testing---Spring-2026-\
git add SEC335/week3/dns-resolver.ps1
```

### Step 2 — Git identity error (fixed)

Git stopped the commit with "Author identity unknown", so I configured my global identity:
```powershell
git config --global user.name "Wu Dong"
git config --global user.email "wu.dong@mymail.champlain.edu"
```

### Step 3 — Commit
```powershell
git commit -m "Add week3 dns-resolver.ps1 for PowerShell DNS enumeration"
```

### Step 4 — Push to GitHub
```powershell
git push
```

---

## 💡 Reflection (Short)

This assignment showed me how DNS information can be collected from a Windows machine using PowerShell instead of Kali. The script made it easy to sweep a whole subnet and identify hostnames through PTR records. I also learned how Windows execution policy can block scripts by default, and how to safely change it for my user account. Finally, setting up Git SSH on Windows made it much easier to push lab files to GitHub without repeatedly entering credentials.

---