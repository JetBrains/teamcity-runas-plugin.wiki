To run build steps as **elevated administrative Windows account** *".\admin"*, option 1
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\admin"* account form the *".\Administrators"* group as the *runAs* user

To run build steps as **elevated administrative Windows account** *".\admin"*, option 2
* Run TeamCity as a Windows service under some administrative Windows account *".\agent"*
* Ensure Windows account the *".\agent"* has the privilege *"SeAssignPrimaryTokenPrivilege"*. This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). Restart the TeamCity agent if it is needed.
* Use the *".\admin"* account form the ".\Administrators" group as the *runAs* user

To run build steps as **limited** administrative Windows account *".\admin"*
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\admin"* account form the ".\Administrators" group as the *runAs* user
* Specify [additional option *"-il:medium"*](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Additional-options) to override [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)

To run build steps as **user** Windows account *".\user"*
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\user"* account form the ".\Users" group as the *runAs* user

To run build steps as **unrusted guest** Windows account *".\guest"*
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\user"* account form the ".\Guests" group as the *runAs* user
* Specify [additional option *"-il:unrusted"*](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Additional-options) to override [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)