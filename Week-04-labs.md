Lab 4-1
* cewl
  * Syntax: cewl [options] url
  * Useful tags: --with-numbers: allow words with numbers in them, -a: include meta-data, -e include email addresses, -w: write to a file.
  * Verify worldlist with webpage, look for any missed words. 
* rsmangler
  * Syntax: rsmangler [options] --file [wordlist]
  * Useful tags: --max/--min: wordlength, --leet: l33t speak the word, --capital, --upper, --lower, --reverse, --years
  * all tags default on, use tag to turn them off
  * Command: rsmangler --file [worldlist] --output [output file] -m 9 -x 12 
* Medusa
  * Syntax: medusa [-h host file] [-u username file] [-p password file] [-C file] -M module [options]
  * Tags: -h (target), -H (read target from file), -u (username) -U (username from file), -p (target password) -P (password from file), -O output info.
  * 
* Ncrack
  * Syntax: ncrack [Options] [target]
  * Tags: Similar to Nmap (t1-5 for speed), -P password file, -U username file, --user (specify username), -oN (output to file)
  *  Have to specify service with port after target ip 

* Hydra
  * Syntax: hydra [[[-l LOGIN|-L FILE] [-p PASS|-P FILE]] | [-C FILE]] [-e nsr] [-o FILE] [-t TASKS] [-M FILE [-T TASKS]] [-w TIME] [-W TIME] [-f] [-s PORT] [-x MIN:MAX:CHARSET] [-SuvV46] [service://server[:PORT][/OPT]]
  * ex: hydra -l joe.eastman -P eastpass2.txt ssh://192.168.4.246 

Assignment 4-1
* Metasploit
  * Initializing MS
  * https://www.kali.org/docs/tools/starting-metasploit-framework-in-kali/
* 