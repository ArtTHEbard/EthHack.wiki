### Definition of a penetration test
Authorized attempt to locate and exploit computer systems for the purpose of increasing security.
### Pros/cons - White Box/Black Box
 
**White Box-inside knowledge**

**Pros**
* More thorough

**Cons**
* All bases desired are covered
* More effective use of resources
* Not realistic

**Black Box - going blind**

Pros
Cons
Realistic
Lengthy
Not as in depth


 
### Vulnerability Assessment vs. Pen Test
* Identifies potential vulns
* Includes first two steps
* Pen test
* Includes exploitation
* ID proven vulnerabilities
### Differences between Pen Testing and Attacks
* Pen Test is to find vulnerabilities in order to benefit the client, Attacks look to harm the client
* Pen testing rarely exploits findings, attacks aim to exploit their found vulns.
### Rules of Engagement
* Provides protection for the tester
* Provides a scope for the organization of where the tester can go
* Any and all question in regards to scope
### Goals of Recon
* Find the targets
* Gather info on potential attack vectors
* Figure out what might work
* Find more points of weakness 
### Active vs. Passive Recon (Step 2) 
* Active recon is direct interaction with the target to gather info (ip scans, port checking, pings, etc)
* Passive is not interaction with target (google hacking, social engineering, walk bys, outside research.
### Recon tools
* Internet Corporation for Assigned Names and Numbers (ICANN)
* Holds Domain Whois
* Contact names, addresses, nameserver
* IANA: Internet Assigned Numbers Authority is responsible for global coordination of IP addresses (5 regions- Africa Region, Asia/Pacific, NA, Latin America, Europe/Middle East/Central Asia)
* Google Hacking (Advanced search, operators)
* theHarvester
* Netcraft
* Metagoofil
### Scanning Goals
* Looking for specific systems and applications to target during Step 2 (Vulnerability Scanning) of the Pen-Test Method
* Finding live hosts on the network
* ICMP (ping) and/or TCP/UDP network scans
* Finding open ports on those live hosts
* TCP/UDP host port scans
* Gathering additional information on IPS/IDS and Firewalls
* Examining results and output from the scan tools
### ICMP for discovery
* Ping sweeps 
* Seeing what hosts respond
* ICMP can be blocked by Firewall
* Noisy, but fast
* Fping
### TCP/UDP for discovery
* If ICMP is blocked, TCP/UDP scanning might work
* Nmap is mostly used for this 
* Less noisy, but slower
### NMAP Scan Type
* Full (TCP Connect) - -sT Noisy but reliable
* Stealth/ SYN scan - -sS Quiet , does not complete handshake
* XMAS scan - -sX Doesn't work with Windows 
* FIN scan - -sF Doesn't work with Windows 
* Null scan --sN Doesn't work with Windows 
* ACK scan - -sA Used for firewall tests
### NMAP Host Discover
* Find live posts
* By default, Nmap does discovery with
  * an ICMP echo request 
  * a TCP SYN packet to port 443 
  * a TCP ACK packet to port 80 
  * ICMP timestamp request 
* Then performs a 1,000 port scan, can do without. 
* Arp Ping Host
  * Uses ARP pings to see if system is online
  * Only works on same subnet
 
### NMAP Port Discovery
Find open ports/services running
* -p set port range
* When scanning a combination of protocols, T: for TCP, U: for UDP, S: for SCTP, or P: for IP Protocol
### NMAP Version Detection
* -sV
* NMAP service version sends “version specific probes” to open ports
* Do host discovery and port scanning first
* Then perform –sV against specific ports (using –p port_list)
### NMAP OS Fingerprinting
* -o
* --osscan-limit (Limit OS detection to promising targets: at least one open/closed port)
* --max-os-tries (Set the maximum number of OS detection tries against a target)
  * If cannot fingerprint on first try nmap will try 4 more times by default
  * This can be slow, so may want to set to lower value
* TCP/IP stack fingerprinting
* Performs tests such as 
  * TCP initial sequences sampling
  * TCP options support and ordering
  * Initial window size check
### NMAP Scripts
* Vulnerability Assessment
  * Identify vulnerabilities that can be exploited
  * Traditional Vuln scan - tools that scan systems looking for OS, network, service vulnerabilities.
  * Web App Vulnerability scan – due to the customization and complexity of many web apps, different testing tools and methods are used
  * Physical Security assessment: walk-throughs and other methods
  * Social Engineering assessment: Methods to test policies, procedures, and awareness related to user action vulnerabilities
* .nse files
  * Kali has <500 scripts
  * Used for recon and vulnerability discovery
* Uses libraries
  * Default
  *  auth, (These scripts deal with authentication credentials (or bypassing them) on the target system. Examples include x11-access, ftp-anon, and oracle-enum-users. Scripts which use brute force attacks to determine credentials are placed in the brute category instead.)
  * vuln,  (These scripts check for specific known vulnerabilities and generally only report results if they are found. Examples include realvnc-auth-bypass and afp-path-vuln.)
  * brute,  (These scripts use brute force attacks to guess authentication credentials of a remote server. Nmap contains scripts for brute forcing dozens of protocols, including http-brute, oracle-brute, snmp-brute, etc.)
  * discovery,  (These scripts try to actively discover more about the network by querying public registries, SNMP-enabled devices, directory services, and the like. Examples include html-title (obtains the title of the root path of web sites), smb-enum-shares (enumerates Windows shares), and snmp-sysdescr (extracts system details via SNMP).)
  * exploit,  (These scripts aim to actively exploit some vulnerability. Examples include jdwp-exec and http-shellshock.)
  * malware,  (These scripts test whether the target platform is infected by malware or backdoors. Examples include smtp-strangeport, which watches for SMTP servers running on unusual port numbers, and auth-spoof, which detects identd spoofing daemons which provide a fake answer before even receiving a query. Both of these behaviors are commonly associated with malware infections.)
  * version  (The scripts in this special category are an extension to the version detection feature and cannot be selected explicitly. They are selected to run only if version detection (-sV) was requested. Their output cannot be distinguished from version detection output and they do not produce service or host script results. Examples are skypev2-version, pptp-version, and iax2-version.)
  * -sC : use scripts in Nmap
  * --script (filename) or (category)
  * Either run full library or specific file
 

