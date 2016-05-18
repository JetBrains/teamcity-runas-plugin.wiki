# The list of command line arguments

| Argument | Description | Optional | Default value|
| ------------- |:-------------:|:-------------:|:-------------:|
| -u:user_name  | *"user"* or *"domain\user"* or *"user@domain"* |||
| -p:password   | user's password | X | empty |
| -w:working_directory | current directory | X | empty |
| -b:exit_code_base | base number for exit code | X | -100000 |
| -e:environment_var | set an environment variable in the format "name=value" | X | |
| -l:log_level | logging level (*debug*\|*normal*\|*errors*\|*off*) | X | *normal* |
| -il:integrity_level | [integrity level](https://msdn.microsoft.com/en-us/library/bb625963.aspx) 
(*auto*\|*untrusted*\|*low*\|*medium*\|*medium_plus*\|*high*) | X | *auto* |
| -l:logon_type | logging level (*interactive*\|*network*\|*service*) | X | *interactive* |
| -i:inheritance_mode |- set to **off** when environment variables should not be inherited from the parent process<br/>- set **on** when the environment variables should be inherited from the  parent process<br/>- set to **auto** when some environment variables should be inherited from the parent process| X | *auto* |
| -c:configuration_file | text file, containing any configuration arguments | | |
| executable | executable file | | |
| command_line_args | command line arguments, the maximum total length of *executable* and *command_line_args* is 1024 characters | X | empty |

# Modes of operation
## "CreateProcessAsUser" mode
* Works with the primary security access token
* The privilege SeAssignPrimaryTokenPrivilege is needed (it allows the parent process to replace the access token associated with a child process)

## "CreateProcessWithLogonW" mode
* Uses the Secondary Logon service
* Cannot be used under Windows services (because a Logon SID is needed, but Windows services do not have it)

# Algorithm

runAs tries to start a process in the "CreateProcessAsUser" mode under the specified Integrity Level (but below the System Integrity Level) and it works when both conditions are met:
* the initiator has at least a High Integrity Level (LocalSystem / Administrators)
* the initiator has the privilege SeAssignPrimaryTokenPrivilege to replace the filtered access token (from the call "LogonUser") to the primary (unfiltered) access token

If an error occurs, runAs uses the "CreateProcessWithLogonW" mode. In this case the new process will have no more than Medium Integrity Level and the command line argument *"-il:integrity_level"* is ignored.