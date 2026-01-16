Date: January 13, 2026

What we covered
* Reviewed the ethical hacking process, rules of engagement, and the importance of written authorization before running any tests.

* Introduced passive reconnaissance as the first phase of the penetration‑testing lifecycle, focusing on gathering information without directly touching the target’s systems.

* Discussed how tools like theHarvester, Metagoofil, Exiftool, and Google dorking fit into OSINT and passive recon workflows.
​

What I did this week
* Set up a Kali Linux VM and ensured it was updated, then configured Google Remote Desktop so the VM can be accessed remotely for later labs.

* Created a shared Google Doc with my group, selected an appropriate medium‑sized organization (not a non‑profit and not Champlain.edu), and wrote down the domains we would investigate.

* Ran theHarvester against the chosen organization using a command like theHarvester -d <organization-domain> -b all (without DNS options) to collect emails, subdomains, and hostnames from multiple public sources.

* Collected and organized a list of all domains and websites reported by theHarvester, then used Netcraft’s Site Report feature to identify technologies and hosting details for those sites.

* Learned about Metagoofil as a tool to locate public documents (PDF, DOC, PPT, etc.) for a given domain and about using Exiftool to extract metadata such as authors, emails, software versions, and timestamps from downloaded files.

* Explored the Google Hacking Database (GHDB) on Exploit‑DB and the “Power Searching with Google” material to see how advanced search operators can reveal exposed directories, login pages, and sensitive files related to our organization.

* Started compiling notes on networks, systems, applications, and security systems that might be worth targeting in future (active) reconnaissance based on all of the passive data gathered.


Reflections / takeaways
* theHarvester made it clear how many emails, subdomains, and hosts can be found just by querying public services; attackers can build a big picture of an organization without sending a single probe to its servers.

* Metadata analysis with tools like Metagoofil and Exiftool can leak usernames, internal server names, and software versions, which can later be used to craft spear‑phishing or version‑specific exploits.

* Google dorking and GHDB searches showed that simple misconfigurations—like leaving directory listings or backups exposed—can reveal sensitive information, so organizations need to think about what the open internet already says about them.
​
