## Cracking Windows Passwords From SAM - basic method
* SAM Database in \Windows\System32\config stores local password hashes
* Database is encrypted using RC4 but the key – known as the bootkey, is also stored locally
* If an attacker can access the local file system, can extract the bootkey and database
* Then, offline crack the hashes using rainbow tables and other methods
## Acquiring Windows Password Hashes from Memory - basic method
* Hashes of active users (logged in) stored in memory
* Hashes of local accounts stored on system
* Hashes of all domain accounts stored on Domain Controllers
* LSASS process memory
  * The Local Security Authority Subsystem Service (LSASS) stores credentials in memory on behalf of users with active Windows sessions.
  * This allows users to seamlessly access network resources, such as file shares, Exchange Server mailboxes, and SharePoint sites, without re-entering 
their credentials for each remote service.
  * LSASS can store credentials in multiple forms, including:
    * Reversibly encrypted plaintext
    * Kerberos tickets (TGTs, service tickets)
    * NT hash
    * LM hash
### Acquiring Windows NT -AD
* Domain Controllers store AD data in a database file:
\windows\ntds\ntds.dit is that database file!
* Database is encrypted using RC4 but the key – known as the bootkey, is also stored locally in the SYSTEM registry hive.
* Again, if an attacker can access the AD file system, can extract the bootkey and database- and get hashes for all domain users!
* NTDS.dit cannot be directly copied while DC is running – so:
* Need to make copy from backup of filesystem or when server is down
* Or, use Volume Shadow Copy
  * Volume Snapshot Service (or VSS) is a default service in Windows 
  * Allows taking manual or automatic backup copies of computer files or volumes, even when they are in use. 
  * vssadmin command line tool can create a shadow volume to copy ntds.dit

## Windows Pass-the-Hash
* Pass the Hash (and Pass the Ticket for Kerberos) is a way for hackers to directly exploit user credentials that are kept in memory. 
* If you have the hash, it’s the same as having the password: you just pass or feed it into the NLTM protocol to gain entry. 
* Acquiring hash: Windows keeps hashes in LSASS memory, making it available for Single Sign On 
* When you need to access other services, Windows just dips into LSASS to pull out the credential — the hashed password — so you don’t have to re-enter
* Pen test tools like Mimikatz, for example, access LSASS memory and pull out credentials
