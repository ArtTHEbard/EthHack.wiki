## ShellShock Lab
* I had an issue where the .cgi script was not accessible, and the server kept throwing a 500 error, this was due to a spacing error in the sec335.cgi file. 
* Creating a ScriptAlias for apache: add to apache2.conf
  * ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
  * <Directory "/usr/lib/cgi-bin">
  * Options +ExecCGI
  * AddHandler cgi-script .cgi
  * Options FollowSymLinks
  * </Directory>
* Creating the sec335.cgi script
  * #! /bin/bash
  * echo "Content-type: text/plain"
  * echo
  * echo "The Time is:"
  * date
* Using curl -A
  * Use the syntax: curl -v -A "() { test;}; some command"
  * If using a exec, state the full path.
  * It may send back a 500 error, that doesnt mean that the injection isnt working. 
