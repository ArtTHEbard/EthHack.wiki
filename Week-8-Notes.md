## Password Cracking - Linux
* Password and Linux
  * Hashes passwords, uses a mathematical method to produce a fixes length on encoded string
  * Benefit of hashing algorithms is that the original string cannot be detected from the encoded string. 
  * can identify hashing by character length
* Linux
  * In unix, encoded passwords were in /etc/passwd
  * major security concern
  * /etc/passwd contains usernames and permissions, which are important data for system tools.
  * Password now stored in encrypted form in /etc/shadow
* Shadowing
  * shadow utils is a package for spereating passwords from passwd, stored in /etc/shadow, only accessible by root. 
* Password file syntax
  * Each field in a passwd entry is separated with ":" colon characters, 
    * Username
    * password - x means its shadowed
    * Numeric user id
    * numerif group id
    * Full name of user
    * user home dir
    * user shell account
* /Etc/shadow fields
  * Username
  * encoded password
    * blank "::" means no password
    * ":*:" means account disabled
  * days before password may be changed
  * number of days after which password must be changed (99999 means never change)
  * number of days to warn user of an expiring password
  * number of days after password expired that account is disabled
  * number of days since Jan 1, 1970 that an account has been disabled
  * reserved field
* Reading Hash algorithm
  * The hash value can be broken down separated by $
  * first field is numerical number that tells you the hashing algorithm ($1 = md5, 2 blowfish, 2a eksblowfish, 5 sha256, 6 sha512)
  * second value is the salt value: Sets a random data that's generated to combine with the original password in order to increase hash strength. 
  * Last field is the hash value of salt+userpass
* Hash pass
  * openssl passwd -1 -salt Etg3ExUZ redhat
* User perl crypt funtion
  * perl -s "print crypt("password","\$6\$salt_value\$". "\n"
### John the Ripper
* must combine the /etc/passwd and /etc/shadow first with unshadow command
  * unshadow /etc/passwd /etc/shadow > hash_list_to _crack.txt
* Run John agasint the new file
  * john hash_list_to_crack.txt
* by default, goes through 3 modes in order
  * Single crack: fast variations of user and other strings from file
  * Wordlist-Crack: Uses default john password fictionary
  * Incremental: brute Force -will typically run until stopped by user
