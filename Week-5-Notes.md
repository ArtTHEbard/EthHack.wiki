## Metasploit
* Tool for developing and executing exploit code against a remote target
* Used to demo exploits, audit systems, develop/test intrusion detection signatures
* used by malicious users, includes anti-detection/anti forensics
* Origins
  * released in 2003
  * Lets users assemble and deliver an attack from parts
    * identify target, pick exploit, add payload, launch
* Highly modular
* Basic steps:
  * Choosing/configuring exploit
  * optionally checking whether the intended target system is susceptible to the chosen exploit
  * Choosing an configuring payload
  * Choosing the encoding technique so that intrusion prevention system ignores the encoded packet. 
### Modules
  * auxiliary (fill in)
  * exploits
  * payload
  * post
  * encoder
* using the search function is key
* BIND - attacker binds a listening port on the target and connect ot it
* REVERSE - the attacker open/binds a port on their server and the target connects back to the attacker. 
* Firewalls and IDS can influence which payloads are effective. 