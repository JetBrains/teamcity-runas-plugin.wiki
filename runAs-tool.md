# The list of command line arguments

| Argument | Description | Optional | Default value|
| ------------- |:-------------:|:-------------:|:-------------:|
| -u:user_name  | *"user"* or *"domain\user"* or *"user@domain"* |||
| -p:password   | user's password | X | empty |
| -w:working_directory | current directory | X | empty |
| -b:exit_code_base | base number for exit code | X | -100000 |
| -e:environment_var | set an environment variable in the format "name=value" | X | |
| -l:log_level | logging level (*debug*\|*normal*\|*errors*\|*off*) | X | *normal* |
| -il:integrity_level | [integrity level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)(*auto*\|*untrusted*\|*low*\|*medium*\|*medium_plus*\|*high*) | X | *auto* |
| -i:inheritance_mode |- set to **off** when environment variables should not be inherited from the parent process<br/>- set **on** when the environment variables should be inherited from the  parent process<br/>- set to **auto** when some environment variables should be inherited from the parent process| X | *auto* |
| -c:configuration_file | text file, containing any configuration arguments | | |
| executable | executable file | | |
| command_line_args | command line arguments, the maximum total length of *executable* and *command_line_args* is 1024 characters | X | empty |

The _runAs_ tool uses several ways to login:

* When TC agent works under a service and an user wants to elevate the integrity level: `LogonUser(LOGON32_LOGON_NETWORK)`
* When TC agent works under a service and an user does not want to elevate the integrity level: 
`LogonUser(LOGON32_LOGON_INTERACTIVE)`
* When TC agent does not work under: 
`CreateProcessWithLogonW()`

Of course an Windows account should have appropriate [rights](https://msdn.microsoft.com/ru-ru/library/windows/desktop/bb545671(v=vs.85).aspx). This privileges can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment"* via a local security policy. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx).