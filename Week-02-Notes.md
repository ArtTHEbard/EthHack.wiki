## **Active Recon / Scanning**
### Scanning Goals
* Looking for specific systems to target for your attack
  * Finding live hosts on network
  * Finding open ports
  * Gathering additional information on IPS/IDS and Firewall
* IMCP and Ping
  * next step is enumerating live hosts
  * ICMP - Internet Control Messaging Protocol
    * Layer 4
    * Health and maintenance protocol
    * Type 8, Code 0: Echo request
    * Type 0 Code 0: Echo Reply Host Reachable
    * Type 3: Failure
* Ping Sweeps
  * Scanning method using ICMP to look for live hosts 
  * Pros: simple and can be effective first pass to find live hosts
  * Cons: Noisy and obvious, Many IPS and Firewalls block ICMP
  * Popular tool is FPing
* TCP/UDP scanning
## Nmap
  * King of Scanners
  * can determine active computers, port status , and loads of other info
  * Command Structure: nmap -(Scanning Options) -(Timing Options) Target -(Output options)
    * Scanning Options: Scan type (TCP, ICMP, UDP)
    * How agressive should scan be
    * Target
    * Output results
  * NMAP does discovery with ICMP echo, TCP SYN packet over 443, TCP SYN packet over 80, ICMP timestamp request.
  * Follows discovery with 1000 port scan
* ARP Ping Discovery
  * on local subnet nmap will do arp pings
* Nmap can identidy what services are running on the scanned ports
* Can do Remote OS Fingerprinting
  * Performs a series of tests to determine present OS.
