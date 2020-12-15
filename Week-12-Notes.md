## Transitive Trust
* Transitive trust is also the foundation for network security in Windows client/server architecture
* A trust relationship flows throughout a set of domains, such as a domain tree, and forms a relationship between a domain and all domains that trust that domain
* For example: if domain A has a transitive trust with domain B, and if domain B trusts domain C, then domain A trusts domain C
* Transitive trust between security authorities is the foundation of authentication: 
## Windows LSA and SAM overview
* SSO allows users to authenticate once with the system in order to access all applications and data sources that they are authorized to use without entering another account ID or password 
* The Microsoft Windows platform capitalizes on the ability to use a single user identity (maintained by Active Directory) 
* Across the network by locally caching user credentials in the operating system’s Local Security Authority (LSA) 
## Windows NT Hash
* NT hash
  * The NT hash of the password is calculated by using an unsalted MD4 hash algorithm 
  * This hash is always the same length and cannot be directly decrypted to reveal the plaintext password 
  * Because the NT hash only changes when the password changes, an NT hash is valid for authentication until a user’s password is changed
## Windows LM Hash
* LM hash
  * LAN Manager (LM) hashes are derived from the user password. 
  * Legacy support for LM hashes and the LAN Manager authentication protocol remains in the NTLM protocol suite 
  * Default configurations in Windows and Microsoft security guidance have discouraged its use
  * LM hashes inherently are more vulnerable to attacks because:
    * LM hashes require a password to be less than 15 characters long and they contain only ASCII characters 
    * LM hashes do not differentiate between uppercase and lowercase letters
