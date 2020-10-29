## Web Shells
* Malicious scripts used by an attacker to escalate and maintain access on an already compromised web app
* can be uploaded using common vulns (sql injection, remote file inclusion, ftp vulns, even XSS)
* C99 - metasploit for web shells
* What can we do
  * maintain access
  * Privilege escalation
  * pivot and launch
  * botnet "zombie"
* PHP shells
  * Web shells can exist for any web programming language, but php is popular
* Php http built in vars
  * $_GET['parameter'] equals the string sent in a GET Request parameter
  * GET http://example.com/test.php?name=name
    * $_GET['parameter'] = name
* <?php system($_GET['cmd']);?>
* Keeping shells hidden
  * Use filenames for scripts that are not easily detected
  * Use $_POST rather that GET so not in URL
* Web Shell obfuscation-encoding
  * Base64 Encoding is a popular technique
  * Base64 - binary encoding scheme using 64 characters 
  * Susannah -> "U3awelikjashd"
  * /etc/passwd -> "apsdpOIUHfh23" 
* Scrambling
  * strrev() - reverse
  * gzinflate() - compression
  * str_rot() string rotation
* put the encoding into the URL to pass IPS 
* Use simplified variable names to hid scripts
* Detection
  * Search for long strings which may indicate encoding