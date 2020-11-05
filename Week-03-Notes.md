## Vulnerability Assessment
* Step 2 of both Pen Test and Attack Method
* Goals
  * Identify vulnerabilities that can be exploited
  * Os missing patches, Service patches, improper configuration, poor authentication, poor endpoint protection, poor network security, poor physical security, poor user awareness. 
  * Web and other applications 
* Broken down to tests
  * Traditional scan- tools that scan systems looking for OS, network and service vulns
  * Web App Vulrn scan
  * Physical Security Assessment - walk through
  * Social engineering Assessment - test policies, procedures, and awareness related user vulnerabilities. 
* Line between recon and detection, NMAP scripts
  * active vs passive
  * can automate scanning tasks
  * uses libraries to help create simple scripts
  * Review existing scripts to see how they work
* Using scripts
  * -sC: perform script function
  * --script <filename> 
  * .nse script files
### Nessus
* made in 1998
* Two components
  * nessusd - Nessus Damemon, does scanning
  * nessus, the client, controls scans and presents the vulnerability results to user
  * begins with a port scan, then tries to exploit ports
* Nessus Feeds
  * Plugins are new vulnerability checks. 
  * Produces new vulnerability checks daily
  * Nessus scans begins by doing a port scan with one of its four internal port scanners (or it can optionally use Nmap) Then tries various exploits on the open ports
  * Remote scans - like a black box test, no creds to access servers, see if exploitable remotely
  * Cred scan - provide scanner with creds for admin, logs into system, performs local security checks, useful for compliance and other internal security tests.
* Scan scripts written in NASL (Nessus Attack Scripting Language. 
* Large scale problems
  * Very large reports
  * Filtering findings that matter hard to find
  * Filtering hosts you care about
  * Knowing who is responsible fo the hosts with vulnerabilities.
