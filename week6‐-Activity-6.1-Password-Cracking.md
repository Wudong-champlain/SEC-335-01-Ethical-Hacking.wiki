# SEC-335 Lab 6.1 - Cracking Linux Passwords with John the Ripper and Hashcat

[![Lab](https://img.shields.io/badge/Lab-Password_Cracking-blue)](https://github.com)
[![Tool](https://img.shields.io/badge/Tool-John_%7C_Hashcat-red)](https://github.com)
[![OS](https://img.shields.io/badge/OS-Kali_Linux-green)](https://github.com)

> **Target:** `bios.shire.local` (`10.0.5.21`)  
> **Week 6 folder used:** `/home/wu/sec335/week6/`

---

## 📋 Table of Contents

- [Lab Goal](#-lab-goal)
- [Step 1 - Setup on Kali](#step-1--setup-on-kali)
- [Step 2 - Grab the last 3 entries from passwd and shadow on bios](#step-2--grab-the-last-3-entries-from-passwd-and-shadow-on-bios)
- [Step 3 - Save excerpts on Kali](#step-3--save-excerpts-on-kali)
- [Step 4 - Research the hashing algorithm and explain the format](#step-4--research-the-hashing-algorithm-and-explain-the-format)
- [Step 5 - Extract username, rounds, salt, and hash for Galadriel](#step-5--extract-username-rounds-salt-and-hash-for-galadriel)
- [Step 6 - Deliverable 5: Reverse engineer the shadow line using Python](#step-6--deliverable-5-reverse-engineer-the-shadow-line-using-python)
- [Step 7 - Create an unshadowed file usable by John and Hashcat](#step-7--create-an-unshadowed-file-usable-by-john-and-hashcat)
- [Step 8 - Crack with John the Ripper](#step-8--crack-with-john-the-ripper)
- [Step 9 - Crack with Hashcat](#step-9--crack-with-hashcat)
- [Step 10 - Deliverable 7: Loot list table](#step-10--deliverable-7-loot-list-table)
- [Reflection](#-reflection)

---

## 🎯 Lab Goal

This lab focused on extracting password hashes from a Linux target and attempting to crack them using:

- **John the Ripper (JtR)**
- **Hashcat**

The hashes came from `/etc/shadow`, and we combined them with `/etc/passwd` using `unshadow` to produce an input file usable by cracking tools.

---

## 🔧 Step 1 - Setup on Kali

Move into the correct Week 6 workspace:
```bash
cd /home/wu/sec335/week6
pwd
```

**(If you needed to create it originally)**
```bash
mkdir -p /home/wu/sec335/week6
cd /home/wu/sec335/week6
```

**Install tools and wordlists:**
```bash
sudo apt update
sudo apt install -y seclists john hashcat
```

**Explore seclists common credentials:**
```bash
ls -la /usr/share/seclists/Passwords/Common-Credentials | head
ls -la /usr/share/seclists/Passwords/Common-Credentials | grep -i "10k\|top\|common"
```

---

## 📁 Step 2 - Grab the last 3 entries from passwd and shadow on bios

**SSH to the target:**
```bash
ssh peregrin.took@10.0.5.21
```

**Dump the last 3 entries from /etc/passwd:**
```bash
tail -n 3 /etc/passwd
```

**Place for screenshot:**

<img width="435" height="81" alt="image" src="https://github.com/user-attachments/assets/b431569a-edc0-4bd0-a6bf-c8b487d13031" />

**Become root (method depends on your access), then verify:**
```bash
whoami
id
groups
```

**Dump the last 3 entries from /etc/shadow:**
```bash
tail -n 3 /etc/shadow
```

**screenshot:**

<img width="778" height="127" alt="image" src="https://github.com/user-attachments/assets/6c87f0f6-a949-437c-acde-532601b20f21" />

---

## 💾 Step 3 - Save excerpts on Kali

In `/home/wu/sec335/week6/`, create and save:

- `etc_passwd.txt`
- `etc_shadow.txt`

**Verify both files exist and contain 3 lines each:**
```bash
cd /home/wu/sec335/week6
wc -l etc_passwd.txt etc_shadow.txt
cat etc_passwd.txt
cat etc_shadow.txt
```

**screenshot:**

<img width="838" height="281" alt="image" src="https://github.com/user-attachments/assets/2fbc5cf4-796c-4f49-895d-ba8ae6025266" />

---

## 🔍 Step 4 - Research the hashing algorithm and explain the format

In `/etc/shadow`, the password hash field often follows this format:
```
$id$rounds=...$salt$hash
```

- **`$id$`** indicates the hashing algorithm
- **`rounds=`** (if present) is the iteration count
- **`salt`** randomizes the hash so two users with the same password do not get identical hashes
- **`hash`** is the stored password hash value

**Show just usernames + hash field:**
```bash
cd /home/wu/sec335/week6
cut -d: -f1-2 etc_shadow.txt
```

On this system, hashes begin with **`$6$`**, which indicates **SHA-512 crypt (sha512crypt)**.

**screenshot:**

<img width="843" height="137" alt="image" src="https://github.com/user-attachments/assets/3fddc411-e7a3-47e5-b5a9-959fd5150f8e" />

---

## 🔬 Step 5 - Extract username, rounds, salt, and hash for Galadriel

**Show Galadriel's hash field:**
```bash
cd /home/wu/sec335/week6
grep '^galadriel:' etc_shadow.txt | cut -d: -f2
```

**Label the components:**
```bash
cd /home/wu/sec335/week6
LINE=$(grep '^galadriel:' etc_shadow.txt | cut -d: -f2)
echo "full_hash_field: $LINE"
echo "$LINE" | awk -F'$' '
{
  print "algorithm_id: "$2
  if ($3 ~ /^rounds=/) { print "rounds: "$3; print "salt: "$4; print "hash: "$5 }
  else { print "rounds: not listed"; print "salt: "$3; print "hash: "$4 }
}'
```

**Place for screenshot:**

<img width="765" height="227" alt="image" src="https://github.com/user-attachments/assets/226d0520-d3df-476c-85af-51b778657be2" />

---

## 🐍 Step 6 - Deliverable 5: Reverse engineer the shadow line using Python

**Goal:** show rounds and salt clearly from Boromir or Galadriel.

**Move to the lab folder:**
```bash
cd /home/wu/sec335/week6
```

**Create the script:**
```bash
nano parse_shadow.py
```

**Paste this code:**
```python
#!/usr/bin/env python3

user = "galadriel"  # change to boromir if needed

with open("etc_shadow.txt", "r", encoding="utf-8") as f:
    for line in f:
        if line.startswith(user + ":"):
            hash_field = line.split(":", 2)[1].strip()

            print("user:", user)
            print("full_hash_field:", hash_field)

            parts = hash_field.split("$")
            # Example:
            # ["", "6", "rounds=1000", "salt", "hash"] OR ["", "6", "salt", "hash"]

            algo = parts[1] if len(parts) > 1 else ""
            print("algorithm_id:", algo)

            if len(parts) >= 5 and parts[2].startswith("rounds="):
                print("rounds:", parts[2])
                print("salt:", parts[3])
                print("hash:", parts[4])
            elif len(parts) >= 4:
                print("rounds: not listed")
                print("salt:", parts[2])
                print("hash:", parts[3])
            else:
                print("could not parse this format")
            break
```

**Run it:**
```bash
chmod +x parse_shadow.py
./parse_shadow.py
```

**Place for screenshot:**

📸 [Screenshot: parse_shadow.py output showing rounds + salt + hash]

---

## 🔓 Step 7 - Create an unshadowed file usable by John and Hashcat

Combine passwd and shadow into one cracking input file:
```bash
cd /home/wu/sec335/week6
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
wc -l unshadowed.txt
head -n 3 unshadowed.txt
```

**Place for screenshot:**

<img width="843" height="256" alt="image" src="https://github.com/user-attachments/assets/6e78ff03-9536-4894-99af-303fa0fc9bb0" />

---

## 🔨 Step 8 - Crack with John the Ripper

**Check current cracks:**
```bash
cd /home/wu/sec335/week6
john --show unshadowed.txt
```

**Run John with a smaller list first:**
```bash
john --wordlist=/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt unshadowed.txt
```

**Show results:**
```bash
john --show unshadowed.txt
```

**If using rockyou, ensure it exists:**
```bash
ls -la /usr/share/wordlists/rockyou*
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz 2>/dev/null
ls -la /usr/share/wordlists/rockyou.txt
```

**Then run:**
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
john --show unshadowed.txt
```

**Place for screenshot:**

<img width="814" height="225" alt="image" src="https://github.com/user-attachments/assets/3a4f6d55-540a-454c-9abd-9a2e1e880dff" />

---

## ⚡ Step 9 - Crack with Hashcat

SHA-512 crypt `$6$` uses hashcat mode **1800**.

**Verify mode:**
```bash
cd /home/wu/sec335/week6
hashcat -h | grep -i -E "1800|sha512crypt"
```

**Run hashcat with a smaller list first:**
```bash
cd /home/wu/sec335/week6
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt
```

**View output file:**
```bash
cd /home/wu/sec335/week6
cat cracked.txt
```

**Also show from hashcat's stored results:**
```bash
cd /home/wu/sec335/week6
hashcat --show -m 1800 unshadowed.txt
```

**screenshot:**

<img width="847" height="518" alt="image" src="https://github.com/user-attachments/assets/be65cdbf-361e-4a02-be47-fdb8160ba70c" />

---

## 📊 Step 10 - Deliverable 7: Loot list table

My Deliverable 7 loot list was saved as:
```
/home/wu/sec335/week6/deliverable7_loot.txt
```

This list stores working credentials from Week 5 (validated services) and Week 6 (shadow cracks) so they can be reused later.

### Accounts validated for SSH

| Username | Password | Service |
|----------|----------|---------|
| samwise.gamgee | Mallorn79 | ssh |
| bilbo.baggins | Frodo2013 | ssh |
| frodo.baggins | Strider2020 | ssh |
| peregrin.took | 28Peregrin | ssh |

### Accounts validated for HTTP

| Username | Password | Service |
|----------|----------|---------|
| samwise | RosieRosie | httpd |
| frodo | Brandywine | httpd |
| bilbo | Rivendell107 | httpd |
| pippin | adm1Pippin | httpd |

### Week 6 Shadow cracks (sha512crypt $6$)

| Username | Password | Service |
|----------|----------|---------|
| gandalf.grey | gandalfrockyou | ssh |
| boromir | BoRomir2000Z | ssh |
| galadriel | galadrielarwen111 | ssh |

**screenshot**

<img width="567" height="466" alt="image" src="https://github.com/user-attachments/assets/07742694-1152-485a-aeb6-f30a6f6bc4f5" />

---

## 💡 Reflection

This lab showed me the difference between guessing passwords over a service and cracking hashes offline. Once `/etc/shadow` is obtained, the challenge becomes choosing the right wordlists and tools, understanding the hash format, and managing runtime. Starting with smaller targeted lists is useful because they finish quickly and can still catch common passwords. Larger lists like rockyou can be more effective but take longer depending on the system's hash settings and the cracking machine's performance.

Password generators and password managers make cracking much less realistic. They encourage long, random, unique passwords, which removes password reuse and predictable patterns. Even if hashes are stolen, strong passwords plus modern hashing settings like higher rounds can slow cracking enough to make it impractical.

---