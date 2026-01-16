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


Passive Reconnaissance
Techniques used in this course
1. theHarvester
theHarvester is an OSINT tool that collects emails, subdomains, IPs, and hostnames associated with a domain using public sources like search engines and other data providers.
In lab, the tool is run from Kali with a command such as:
theHarvester-d <hubspot> -b all

-d specifies the target domain.

-b all tells the tool to query all supported search back‑ends.
​
This information helps build a list of possible login names, email addresses for phishing, and subdomains that may later be scanned during active recon.
​
​

2. Metagoofil
Metagoofil is a tool that finds and downloads public documents belonging to a target domain, then extracts metadata from those files.

The metadata often includes:
Usernames and real names of employees.
Software names and versions used to create the documents.
Internal paths, server names, and sometimes MAC addresses.
​
This can reveal naming conventions, internal hostnames, and outdated software that might be vulnerable in later stages of an assessment.
​

3. Exiftool
Exiftool is a general‑purpose metadata extraction utility that works on many file types, including images and documents.
​
It can print fields like author, creation time, camera or software used, and embedded URLs.

When run against documents collected with Metagoofil or through Google dorking, it helps security testers quickly review metadata and identify sensitive details that should not be public.

Because metadata can expose internal information, organizations should review and strip unnecessary metadata before publishing documents.
​

4. Google Hacking / Google Dorks
Google hacking uses advanced search operators (often from the Google Hacking Database, GHDB) to locate sensitive information exposed on public websites.
Examples of operators:
site:example.com – search only within a domain.
filetype:pdf – find specific document types.
intitle:index of – locate directory listings that may expose files.


https://docs.google.com/document/d/1PAxQzWbPKTCwdwYv3TD3cqaXObpAngls2FJx0hwTf08/edit?usp=sharing



