# Class Activity 10.1 Tech Journal  
# Linux Permission Vulnerabilities

## Lab Goal

The goal of this class activity was to understand how Linux file permissions can create security issues. In this activity, I worked with:

- SUID programs
- effective user IDs
- octal and symbolic file permissions
- searching for SUID files
- creating and finding world-writable files
- hunting for hidden vulnerable files on a Rocky Linux target

This activity showed how permission issues can become security problems and how attackers or defenders can search for those weaknesses.

---

# Deliverable 1  
## Create `effective_user.c`, compile it, and run it as a normal user and with sudo

For this deliverable, I created a C program called `effective_user.c`. The purpose of the program was to print the **effective user name** of the running process. This is different from the user who launched the program because if the program is run with `sudo`, or if the SUID bit is set, the program may run as a different effective user.

## Step 1: Create a working folder
I first made a folder for the activity work and moved into it.

```bash
mkdir -p ~/sec335/week10
cd ~/sec335/week10
pwd
```

This placed me in my working directory for the activity.

**Screenshot**

<img width="299" height="100" alt="image" src="https://github.com/user-attachments/assets/76c850fd-284f-424e-be67-b84a4da76ecf" />

---

## Step 2: Create the source code file
I opened a new file in nano:

```bash
nano effective_user.c
```

Then I pasted in the provided code:

```c
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 Illustrate SUID Programs
* based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
* Make sure run the following
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram
*/

int main(int argc, char *argv[])
{
    struct passwd *pw;
    uid_t uid;

    uid = geteuid();
    pw = getpwuid(uid);

    if (pw)
    {
        puts(pw->pw_name);
        exit(EXIT_SUCCESS);
    }
    else
    {
        puts("Error");
        exit(EXIT_FAILURE);
    }
}
```

After pasting the code, I saved and exited nano.

- Press `Ctrl + O`
- Press `Enter`
- Press `Ctrl + X`

**Screenshot**

<img width="787" height="544" alt="image" src="https://github.com/user-attachments/assets/1a17b8ca-57f1-4ac6-afb6-1782aee01e80" />

---

## Step 3: Verify the file exists
I checked that the file was created correctly.

```bash
ls
```

I confirmed that `effective_user.c` existed in the directory.

**Screenshot**

<img width="286" height="122" alt="image" src="https://github.com/user-attachments/assets/1d984071-16e4-4901-9699-39fe62452fa4" />

---

## Step 4: Compile the program
I compiled the C file using `gcc`:

```bash
gcc effective_user.c -o effective_user
```

This created an executable named `effective_user`.

Then I verified it was there:

```bash
ls -l effective_user
```

**Screenshot**

<img width="490" height="131" alt="image" src="https://github.com/user-attachments/assets/3bd4637f-be6c-4366-9a10-7fbced48bdf5" />

---

## Step 5: Run the program as a normal user
Next, I ran the program without sudo:

```bash
./effective_user
```

The output showed my normal username. That made sense because the effective user was still my account.

**Screenshot**

<img width="189" height="42" alt="image" src="https://github.com/user-attachments/assets/fb0df341-e41e-4c16-a82d-05a8667b9176" />

---

## Step 6: Run the program using sudo
Then I ran the same program with sudo:

```bash
sudo ./effective_user
```

This time the output showed:

```bash
root
```

This showed that when the program was run with sudo, the effective user became root.

**Screenshot**

<img width="171" height="43" alt="image" src="https://github.com/user-attachments/assets/6834b4c7-0c12-4fd9-8365-6b4aee6565bf" />

---

# Deliverable 2  
## Determine the octal permissions of `effective_user` and compare them to `/usr/bin/passwd`

For this deliverable, I used both `ls -l` and `stat` to understand the permissions on my program and on the built-in `passwd` program.

## Step 1: View the permissions on `effective_user`
I used:

```bash
ls -l effective_user
```

The output showed the file permissions in symbolic form, such as:

```bash
-rwxr-xr-x
```

I then translated that into octal:

- owner `rwx` = 7
- group `r-x` = 5
- other `r-x` = 5

So the octal permission was:

```text
755
```

**Screenshot**

<img width="488" height="74" alt="image" src="https://github.com/user-attachments/assets/6f8261cb-3af3-4dac-b474-7d87c2f06b12" />

---

## Step 2: Confirm using `stat`
To make it easier, I also used:

```bash
stat effective_user
```

On the `Access:` line, I was able to see the octal value directly, such as:

```text
(0755/-rwxr-xr-x)
```

That confirmed the permission was `755`.

**Screenshot**

<img width="658" height="194" alt="image" src="https://github.com/user-attachments/assets/5e2079e8-ac53-48bf-bb1b-b0a86a5ab42a" />

---

## Step 3: Repeat the process on `/usr/bin/passwd`
I checked the permissions on the system `passwd` program:

```bash
ls -l /usr/bin/passwd
```

This showed a permission string like:

```bash
-rwsr-xr-x
```

The important difference was the `s` in the owner execute position. That meant the **SUID bit** was set.

Then I used:

```bash
stat /usr/bin/passwd
```

This showed something like:

```text
(4755/-rwsr-xr-x)
```

The leading `4` indicated the SUID bit.

So the octal permission for `/usr/bin/passwd` was:

```text
4755
```

This made sense because `passwd` needs to run with the file owner’s privileges, which is root, so it can update protected password files.

**Screenshot**

<img width="664" height="255" alt="image" src="https://github.com/user-attachments/assets/f67fe9e9-7c79-48d3-8fc1-dedf1f26f03e" />

---

# Deliverable 3  
## Change ownership of `effective_user` to root:root, add the SUID bit, and run it as a normal user

For this deliverable, I changed the ownership of my compiled program so that root owned it, then I enabled the SUID bit. This caused the program to run with root as the effective user even when launched by a normal user.

## Step 1: Change the file owner to root:root
I ran:

```bash
sudo chown root:root effective_user
```

Then I checked it:

```bash
ls -l effective_user
```

The owner and group now showed as `root root`.

**Screenshot**

<img width="515" height="121" alt="image" src="https://github.com/user-attachments/assets/b1260f9d-b3b5-4793-b421-4028f6b48ea0" />

---

## Step 2: Add the SUID bit
Next, I enabled the SUID bit:

```bash
sudo chmod u+s effective_user
```

Then I checked the file again:

```bash
ls -l effective_user
```

The permission string changed to something like:

```bash
-rwsr-xr-x
```

That `s` showed that SUID was set.

I also confirmed it with:

```bash
stat effective_user
```

The octal permission now showed as:

```text
4755
```

**Screenshot**

<img width="620" height="236" alt="image" src="https://github.com/user-attachments/assets/6baf29d1-d493-454a-819e-59646b8be0ba" />

---

## Step 3: Run the program again as a normal user
Finally, I ran the program without sudo:

```bash
./effective_user
```

This time it printed:

```bash
root
```

That proved the SUID bit worked. Even though I launched the program as a normal user, the program ran with the permissions of the file owner, which was root.

**Screenshot**

<img width="286" height="63" alt="image" src="https://github.com/user-attachments/assets/f5109b2b-28d8-4f1c-8752-df41321f0fa0" />

---

# Deliverable 4  
## Search Kali for SUID programs as a normal user

For this deliverable, I searched the Kali system for files that had the SUID bit set. This is useful during privilege escalation because SUID files can sometimes be abused to gain elevated access.

## Step 1: Search for SUID files
I ran this command as a normal user:

```bash
find / -perm -4000 -type f 2>/dev/null
```

### Why I used this command
- `find /` searches the entire filesystem
- `-perm -4000` finds files with the SUID bit set
- `-type f` limits the results to regular files
- `2>/dev/null` hides permission denied errors

This gave me a list of SUID programs across the system.

Since I had already set the SUID bit on my own `effective_user` file, my program also appeared in the results.

**Screenshot**

<img width="591" height="71" alt="image" src="https://github.com/user-attachments/assets/23f3c802-6944-4bde-9770-c8cfb8ae908a" />

---

# Deliverable 5  
## Hunt down the hidden SUID file on Rocky at `10.0.17.200`

For this deliverable, I logged into the Rocky target and searched for SUID files there. The instructions said the hidden file would be obvious and would start with the letter `b`.

## Important note before starting
For this step, I needed to use **my cyber.local username and password** to log into the Rocky system.

## Step 1: Log into Rocky
From Kali, I connected to the Rocky system with SSH:

```bash
ssh -l "wu.dong@cyber.local" 10.0.17.200
```

When prompted, I entered my **cyber.local password**.

After login, I was at the Rocky shell prompt.

---

## Step 2: Search Rocky for SUID files
Once logged in, I ran:

```bash
find / -perm -4000 -type f 2>/dev/null
```

This searched the Rocky system for regular files with the SUID bit set.

**Screenshot**

<img width="598" height="235" alt="image" src="https://github.com/user-attachments/assets/34cfadfd-c8f6-49f5-b4d3-067db96d6318" />

---

## Step 3: Narrow the results to files starting with `b`
Because the activity hint said the hidden file name started with `b`, I filtered the output with:

```bash
find / -perm -4000 -type f 2>/dev/null | grep '/b'
```

If needed, I could also use:

```bash
find / -perm -4000 -type f 2>/dev/null | grep '/b[^/]*$'
```

This helped narrow down the hidden file quickly.

**Screenshot**

<img width="598" height="235" alt="image" src="https://github.com/user-attachments/assets/2e9bc78c-2676-44c6-8e3f-4972a7e1eae4" />

---

# Deliverable 6  
## Create a world-writable file under `/etc` and find it

For this deliverable, I created a file under `/etc`, made it world-writable, and then searched for it.

## Step 1: Create the file
On Kali, I created a test file:

```bash
sudo touch /etc/test.txt
```

Then I checked it:

```bash
ls -l /etc/test.txt
```

**Screenshot**

<img width="434" height="169" alt="image" src="https://github.com/user-attachments/assets/37707745-b5f1-4e23-a80f-0466d5ae1ed9" />

---

## Step 2: Make the file world-writable
I ran:

```bash
sudo chmod o+w /etc/test.txt
```

This added write permissions for the “other” category, meaning any user on the system could write to the file.

Then I checked the permissions again:

```bash
ls -l /etc/test.txt
```

I also could confirm with:

```bash
stat /etc/test.txt
```

**Screenshot**

<img width="649" height="334" alt="image" src="https://github.com/user-attachments/assets/cd8dd417-cd67-4fc2-9d3c-e9f4d9c0c3f2" />

---

## Step 3: Search for world-writable files in `/etc`
To find the file, I used:

```bash
find /etc -type f -perm -0002 2>/dev/null
```

### Why I used this command
- `find /etc` searches inside `/etc`
- `-type f` limits results to regular files
- `-perm -0002` finds files writable by others
- `2>/dev/null` hides errors

The output included:

```bash
/etc/test.txt
```

That showed my test file was successfully world-writable and discoverable.

**Screenshot**

<img width="409" height="78" alt="image" src="https://github.com/user-attachments/assets/4a15f296-674b-4d90-94ab-d654577ce517" />

---

# Deliverable 7  
## Hunt down the hidden world-writable file on Rocky

For this deliverable, I searched the Rocky system for a hidden world-writable file. The instructions said the file would start with the letter `s`, and warned that `/sys` and `/proc` would create many false positives.

## Step 1: Log into Rocky
If I was not already connected, I logged in again:

```bash
ssh -l "wu.dong@cyber.local" 10.0.17.200
```

I used my **cyber.local username and password**.

**Screenshot**

---

## Step 2: Search for world-writable files while excluding noisy directories
I ran:

```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -0002 -print 2>/dev/null
```

### Why I used this command
- `-path /proc -prune` skips `/proc`
- `-path /sys -prune` skips `/sys`
- `-type f` searches only regular files
- `-perm -0002` finds world-writable files
- `-print` outputs matching files
- `2>/dev/null` hides permission errors

This gave me a cleaner list without a lot of false positives.

**Screenshot**

---

## Step 3: Narrow the search to files starting with `s`
Since the activity said the hidden file started with `s`, I filtered the results with:

```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -0002 -print 2>/dev/null | grep '/s'
```

If needed, I could also use:

```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -0002 -print 2>/dev/null | grep '/s[^/]*$'
```

This narrowed the list to likely matches.

**Screenshot**

<img width="685" height="34" alt="image" src="https://github.com/user-attachments/assets/b451db8e-578a-442f-b94f-ade0e9643ce9" />

---

# Commands Used

## Deliverable 1
```bash
mkdir -p ~/sec335/week10
cd ~/sec335/week10
pwd
nano effective_user.c
ls
gcc effective_user.c -o effective_user
ls -l effective_user
./effective_user
sudo ./effective_user
```

## Deliverable 2
```bash
ls -l effective_user
stat effective_user
ls -l /usr/bin/passwd
stat /usr/bin/passwd
```

## Deliverable 3
```bash
sudo chown root:root effective_user
ls -l effective_user
sudo chmod u+s effective_user
ls -l effective_user
stat effective_user
./effective_user
```

## Deliverable 4
```bash
find / -perm -4000 -type f 2>/dev/null
```

## Deliverable 5
```bash
ssh -l "wu.dong@cyber.local" 10.0.17.200
find / -perm -4000 -type f 2>/dev/null
find / -perm -4000 -type f 2>/dev/null | grep '/b'
ls -l /full/path/to/file
stat /full/path/to/file
```

## Deliverable 6
```bash
sudo touch /etc/test.txt
ls -l /etc/test.txt
sudo chmod o+w /etc/test.txt
ls -l /etc/test.txt
stat /etc/test.txt
find /etc -type f -perm -0002 2>/dev/null
```

## Deliverable 7
```bash
ssh -l "wu.dong@cyber.local" 10.0.17.200
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -0002 -print 2>/dev/null
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -0002 -print 2>/dev/null | grep '/s'
ls -l /full/path/to/file
stat /full/path/to/file
```

---

# What I Learned

In this class activity, I learned how Linux permissions can introduce security weaknesses. I practiced reading both symbolic and octal permissions and saw how the SUID bit changes the effective user of a process. I also learned how to search for SUID programs and world-writable files, both of which are important during security assessments and privilege escalation checks. Finally, I practiced using Linux search commands in a more targeted way by filtering output and excluding noisy directories like `/proc` and `/sys`.

---