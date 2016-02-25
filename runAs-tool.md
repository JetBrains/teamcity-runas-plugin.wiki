# Command line arguments

* -u:user_name		- "user" or "domain\user" or "user@domain".
* -p:password		- user's password, it is optional and empty by default.
* -w:working_directory	- current directory, it is optional and empty by default.
* -b:exit_code_base	- base number for exit code, it is optional and -100000 by default.
* -l:log_level		- logging level (debug|normal|errors|off), it is optional and "normal" by default.
* -il:integrity_level	- [integrity level](https://msdn.microsoft.com/en-us/library/bb625963.aspx) (auto|untrusted|low|medium|medium_plus|high), it is optional and "auto" by default.
* -i:inheritance_mode   - it is optional and "auto" by default. 
** set "on" when the environment variables should be inherited from a parent process
** set "auto" when the some environment variables should be inherited from a parent process, the list of environment variables which are overridden in the "auto" mode: APPDATA, HOMEDRIVE, HOMEPATH, LOCALAPPDATA, USERDOMAIN, USERDOMAIN_ROAMINGPROFILE, USERNAME, USERPROFILE
** set to "off" when environment variables should not be inherited from a parent process
* -c:configuration_file	- text file, containing the any configuration arguments, it is optional.
* executable		- executable file.
* command_line_args	- command line arguments, it is optional and empty by default. The maximum total length of "executable" and "command_line_args" is 1024 characters.