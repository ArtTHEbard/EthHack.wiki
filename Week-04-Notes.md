## Stage 3: Exploitation
* Looking for footholds
  * Usernames, emails, server ips and open ports, physical access, endpoint malware
* Creds
  * Passwords, usernames
  * How? Phish, Brute force, malware ,guess
* Password cracking
  * See if a few passwords can be gotten with minimal effort
  * Look for default and common passwords
  * Testing normally takes hours/days
* Guessing Techniques
  * list possible usernames
  * list possible password
  * list of authentication services to test against
* Guessing Tools
  * Username lists: info from recon/scanning (ldap, website info, email)
  * Wordlists
  * Password lists: dictionary files available to download, Crawling websites to gather words/usernames associated with organizations
* Mangling
  * Takes wordlists and mangles then to create passwords variations (leet speak, add numbers, append/prepend years, mix case, special chars, combine words)
* RSMangler for kali
* Services
  * Rdp and ssh are great to access, but heavily monitored, disconnects and timeouts, auto locking
  * Easier services: FTP, smtp, web auth, smb, ldap
* Kali Tools
  * Ncrack
  * Hydra 
  * Medusa