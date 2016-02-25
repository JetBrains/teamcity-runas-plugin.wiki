Welcome to the TeamCity runAs plugin wiki!

runAs plugin provides an ability to run TeamCity builds under the specified windows user account.

# Purpose

* It allows you to isolate the build processes for Test Drive
* It allows you to isolate the build processes to the needs of users
* It allows you to run tests under:
** Administrator disabled/elevated privileges
** Guest/User/Power User/IIS_IUSRS/Domain users
** Specially created Windows accounts

# Scope
* It only works on Windows agents
* It is not responsible for the configuration accounts/groups
* It does not change the set of security privileges