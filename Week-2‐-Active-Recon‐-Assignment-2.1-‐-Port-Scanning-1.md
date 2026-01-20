<img width="1255" height="565" alt="{2DE2C594-A1CF-493C-81A8-6055FD6E607F}" src="https://github.com/user-attachments/assets/343c17fd-bc40-46a2-a26d-27bd0ac38dde" />
 
-This command uses bash’s built-in /dev/tcp feature to open a TCP connection to port 80 on the target host. This action triggers a full TCP handshake, allowing the SYN, SYN/ACK, ACK, and connection teardown packets to be observed in Wireshark. The Wireshark capture shows the TCP connection setup and teardown process. The connection begins with a SYN packet, followed by a SYN/ACK and ACK, confirming the three-way handshake. The connection is then closed using FIN or RST flags, demonstrating how TCP sessions are established and terminated.



<img width="456" height="480" alt="{EA85B3F1-4D6E-4A66-8E4F-EBCB74D2863D}" src="https://github.com/user-attachments/assets/1a1a394d-2442-4b67-ac8b-03967f0bde42" />
<img width="764" height="233" alt="{E72781C0-F4F0-4A73-9F9D-20F317757F3A}" src="https://github.com/user-attachments/assets/533fd85e-3a8b-49f4-9468-30e32f9e3ac0" />

- A list of commonly used TCP ports was created to define which services the scanner should test. Using a port list makes the scan customizable and easier to expand. Also made a script that uses bash’s /dev/tcp feature to test TCP connectivity. It loops through a list of hosts and ports, attempting a short TCP connection to each combination. If the connection succeeds, the host and port are printed in CSV format.

<img width="1162" height="383" alt="{EBE206E2-34B1-44D8-A4D1-DE16BD743F46}" src="https://github.com/user-attachments/assets/18744f89-508c-459e-b5e5-a36d682fd4a5" />

<img width="1203" height="375" alt="{703506F7-E573-4B95-9872-F43CF24EE695}" src="https://github.com/user-attachments/assets/753d020d-5c23-4827-a575-fe9cf2b4cbc3" />

<img width="1095" height="393" alt="{D2FD0B0C-C060-4676-A282-A32E16473DB2}" src="https://github.com/user-attachments/assets/5d7b72e0-185f-4850-b438-79adf1caabd7" />


