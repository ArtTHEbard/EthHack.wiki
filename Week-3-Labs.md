## NMAP Script Engine
* NMAP Script categories
  * https://nmap.org/book/nse-usage.html
* Targets:
  * 1 - 192.168.158.128
  * 2 - 192.168.158.129
* Syntax: nmap <options> --script <category> <target>
* Useful categories: default, auth, vuln
* Tips: USE THE -T5 FLAG IF POSSIBLE

## Nessus
* Creating a Scan Policy
  * Under the policies tab, create new policy
  * review and edit the various settings and plugins
  * Dont use Local security check unless you have access to server.
* New scan
  * Under My scans tab, click new scan.
  * Choose scan type or "User Defined" for custom scans.
  * Name the scan, add targets IP, hit Launch under "Save".
* Generating a Report
  * Click the Report Button, and select your format.
* Issues
  * If there is an API alert, clear the browser cache and log back into Nessus.