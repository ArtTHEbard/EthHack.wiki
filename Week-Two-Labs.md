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
