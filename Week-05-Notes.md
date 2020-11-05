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
* auxiliary - Modules for helping the attacker in various tasks, like port scanning, version detection or network traffic analysis
* exploit - The code that takes advantage of a vulnerability and allows the execution of the payload, like triggering buffer overflow or bypassing authentication
* payload - The thing that has to be done right after a successful exploit, like establishing a remote connection, starting a meterpreter session or executing some shell commands
* post - Various programs that can be run after successful exploitation and remote connection, like collecting passwords, setting up keyloggers or downloading files
* encoder - Programs for performing encryption

* using the search function is key
* BIND - attacker binds a listening port on the target and connect ot it
* REVERSE - the attacker open/binds a port on their server and the target connects back to the attacker. 
* Firewalls and IDS can influence which payloads are effective. 