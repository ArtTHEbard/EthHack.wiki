## Code Injection with Shellshock
* Shellshock
  * 2014
  * example of an arbitrary code execution vulnerability
  * Typically, ACE vulnerability attacks are executed on programs that are running, require highly sophisticated understanding of the internals of code execution, memory layout, and assembly language
  * this type of attack usually requires expert skill. 
* Shellshock removes the need for specialized knowledge
* Provided a simple way of taking control of another computer and making it run code.
* Shellshock bug affects bash, which is often installed as the system default command line interface
* causes bash to unintentionally execute commands when the commands are concatenated to the end of function definitions stored in the values of environment variables.
* HOw shellshock works
* Bash Functions
  * two different formats
  * function_name () {
      < commands >
      }
  * function function_name { < commands > }
  * Functions can be exported to child process environments as shown below for function "x"
  * No space before () but space after () and {
* Variables as Functions
  * storing a Function as a variable
  * function definitions can also be kept as a string
  * $ var_function='(){echo 'shellshock-example':}
  * when called, we get the function as a string
* Variables and Sub-shell
  * however, passing that variable with the function string to a child process creates an issue 
  * the string gets interpreted as a function as it starts with ()!
  * $var_function='() {echo 'shellshock-example':)'
* $SHLVL
  * In linux, the $SHLVL variable will help you keep track of whether you are in a parent or child shell
  * echo $SHLVL will display an integer
    * 1 is parent
    * 2 is child
* The basic vulnerability
  * what if we terminate the function definition, and introduce some arbitrary commands
  * $ export var_function='() { echo 'shelchock-example';}; echo I am vulnerable'
  * Now when you enter the subshell - the new shell will execute the arbitrary code during bash startup
* Example
  * $env x= '() {:;}; echo shocked' bash -c "echo VULNERABLE"
* CGI-based web server are vulnerably to Shellshock
