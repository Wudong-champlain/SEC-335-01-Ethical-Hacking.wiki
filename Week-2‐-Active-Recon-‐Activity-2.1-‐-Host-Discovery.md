Activity 2.1 - Host Discovery: Goal- truing to enumerate the hosts in our target network 10.0.5.0/24 using various techniques
- Ping:
 -First thing that i did was just use kail command prompt and ping 10.0.5.0 and use Wireshark to filter "icmp" to see the active
<img width="1226" height="285" alt="{F0A725CA-DC5C-45E4-AD41-7469D69CBBAF}" src="https://github.com/user-attachments/assets/213081e7-8116-4de4-b36f-c32b83ca5b17" />
 - Then lastly for the ping section i wrote a bash script that ping the ip's range of 10.0.5.2 - 10.0.5.50, and down below is a copy of the script
"#!/bin/bash

> sweep.txt

for ip in $(seq 2 50); do
  ping -c 1 -W 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" >> sweep.txt
done"

<img width="284" height="231" alt="{A695AC60-1AD6-4B4C-B71A-A70E50609DDC}" src="https://github.com/user-attachments/assets/991e779a-7b55-4315-8364-fad3eedf735b" />

- Fping:
 -For the Fping the command i use to "sudo fping -a -q -g 10.0.5.2 10.0.5.50 > sweep2.txt" This will ping everything form 5.2 to 5.50 nad send the result to "sweep2.txt" and teh result is
<img width="476" height="279" alt="{A6C5B28F-6BB8-434B-A2A5-D9CA5D34F3A7}" src="https://github.com/user-attachments/assets/21986e61-6fe0-48e9-bfc8-5f744f777a31" />

-Nmap:
 -For the namp i did namp -sn (ip) to scan if that host is up, and used Wireshark top 
<img width="1233" height="417" alt="{C215ACC3-0D42-4650-A2C8-7CEC4D6C1F1D}" src="https://github.com/user-attachments/assets/895a07c9-a722-44e7-86a7-f3113c166d83" />

 - Next i examine the result form wrieshark and found out that the nmap -sn scan used the ICMP protocol only. The traffic included ICMP echo (ping) requests and replies along with ICMP timestamp requests and replies. No TCP or UDP ports were involved since ICMP does not use port numbers. Compared to the earlier tests, regular ping only sends basic ICMP echo requests, and fping does the same but faster and across multiple hosts. Nmap, however, uses additional ICMP message types to confirm whether a host is up. This makes Nmap more reliable for host discovery, especially on networks where simple ping requests might be blocked.

 - Lastly i use a one liner to conduct a namp scan of 10.0.5.2-50 b ad outpid the ip address intp a .txt file similar to what i did for pinf nad fping
"sudo nmap -sn 10.0.5.2-50 | grep "Nmap scan report for" | awk '{print $5}' > sweep3.txt"
The "grep "Nmap scan report for" " will only show up when the ip host is up since if the host is down it will not response with this. 
<img width="809" height="304" alt="{9C5B8F77-A7E0-4C95-906E-05C74AC6D422}" src="https://github.com/user-attachments/assets/04e45d1c-55c0-4b6e-815c-502ce65e9bed" />

- Reflections
 - never did fping before so i didn't know what each of the flag does so i had to do a bit of a research on each of the function of the flag so there was some trail and error

