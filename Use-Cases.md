To run build steps as an **elevated administrative Windows account** *".\admin"*, option 1
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\admin"* account from the *".\Administrators"* group as the *runAs* user
* Use [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool) _"-lt:network"_.

To run build steps as an **elevated administrative Windows account** *".\admin"*, option 2
* Run TeamCity as a Windows service under some administrative Windows account *".\agent"*
* Ensure the *".\agent"* Windows account has the privilege *"SeAssignPrimaryTokenPrivilege"*. This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). Restart the TeamCity agent if it is needed.
* Use the *".\admin"* account from the ".\Administrators" group as the *runAs* user
* Use [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool) _"-lt:network"_.

To run build steps as a **limited** administrative Windows account *".\admin"*
* Run the TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\admin"* account from the ".\Administrators" group as the *runAs* user
* Specify the [additional option *"-il:medium"*](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Additional-options) to override the [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)

To run build steps as a **user** Windows account *".\user"*
* Run the TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\user"* account from the ".\Users" group as the *runAs* user

To run build steps as an **untrusted guest** Windows account *".\guest"*
* Run the TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\user"* account from the ".\Guests" group as the *runAs* user
* Specify the [additional option *"-il:unrusted"*](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Additional-options) to override the [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)