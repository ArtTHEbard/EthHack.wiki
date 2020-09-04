## Tools Used
### theHarvester
* Syntax
  * theHarvester -d dutchbros.com -g -b all -n
  * -d = domain name, -g = use google-dorks, -b = source, -n = enable dns server lookup
* Issues
  *Sometimes, the google search function does not return any results. Unable to find the reason for this problem.
  *Using another search engine appeared to garner results.
### dnsrecon
* Syntax
  * dnsrecon -d dutchbros.com -a
  * -d = domain, -a = perform AXFR with standard enumeration
### Netcraft
* Netcraft.com
* What's that site running
* Enter domain, glean knowledge.
### metagoofil
* Install
  * $ sudo apt-get install metagoofil
* Syntax
  * -h = help
  * ~$ sudo metagoofil -d champlain.edu -t pdf -n 10 -o metagoo_out/
  * -d = domain, -t file type, -l amount of docs, -o output
* Issues
  * HTTP error 429: Too many requests
  * Solution: Google API needs time to reset. Due to the use of multiple tools from the same IP, my IP was timed out. 


