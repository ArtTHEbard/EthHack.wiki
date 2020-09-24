## Lab 2-1 NMAP Capture
* Using NMAP
  * fping -g (Target)
  * -g generate list of targets
* Nmap
  * Command used for default scan "nmap 192.168.4.243"
  * TCP Connect Scan type: -sT
  * -sF FIN scan
    * FIN scan info : https://subscription.packtpub.com/book/networking_and_servers/9781788995177/4/ch04lvl1sec40/fin-scans
  * Input targets from a file: -iL
  * Probe Open ports for version info: -sV
  * Define port ranges: -p
  * Enable OS detection: -O
  * Skip the Ping test: -PN
https://www.commandlinefu.com/commands/view/8880/nmap-find-open-tcpip-ports-for-a-target-that-is-blocking-ping#:~:text=Change%20the%20IP%20address%20from,are%20open%20on%20the%20target.

## Lab 2-2
* In order to find the live hosts on the network, used the commands:
  * sudo nmap -sT -T5 -P0 -F 192.168.4.240/28
  * sudo nmap -sS -T5 -P0 -F 192.168.4.240/28
  * I tried every single scan option, and Stealth and Connect yielded the most results. 
  * -F: Fast port scan mode
* Using the -iL tag
  * Using a .txt file, IP addresses can be listed into Nmap without the nees for mass use of the command line.
  * Syntax: sudo nmap -iL target.txt -sS -T5 -Pn
* Using nmap to scan for specific ports:
  * Syntax: sudo nmap -iL target.txt -sS -T5 -Pn -p <target port>
* OS Detection
  * using the -O tag
  * --osscan-limit: limits the scan to only eligible targets
  * --max-os-tries: sets the amount of times the tool tries to identify the os (default 4)
* Comprehensive Port Scans
  * Used the command sudo nmap -sS -T5 -Pn -iL targets.txt -p 1-10000 to run a comprehensive port scan against my list of targets across a wide port range.
  * Used the -sV flag in combination with the -p flag to scan for services running on a certain port.
