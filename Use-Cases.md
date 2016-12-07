# Using an agent as a Windows service
If you are starting the agent as a Windows service, an agent's account (for example _AgentUser_) **must have an ability to replace a process level token (SeAssignPrimaryTokenPrivilege) and act as part of the operating system (SeTcbPrivilege)** or could work under the Local Service account. These privileges can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"* via a local security policy. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). To do it from a script, see [this page](https://gallery.technet.microsoft.com/scriptcenter/Grant-Revoke-Query-user-26e259b0). **The changes don't take effect until the next login, so you'll have to restart the agent.**

# Using with _Maven_

The issue: the Maven plugin passes an argument like _"-Dmaven.repo.local=C:/Users/AgentUser/.m2/repository"_ (if "Use own local artifact repository" is unchecked), thus maven repository directory cannot be not accessible for the _RunAsUser_ Windows account.

Perform at least one of the following required actions:
- Manually grant the read/write access to the _RunAsUser_ to the directory for _Maven_ repository and all nested directories of the _AgentUser_. For example: _"C:/Users/AgentUser/.m2"_.
- Select option _"Use own local artifact repository"_ in the TeamCity _Maven_ plugin.
- Use _RunAsUser_ with [elevated administrative privileges](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Use-Cases).

# Using with _Gradle_

The issue: the directory gradle's repository cannot be not accessible for the _RunAsUser_ Windows account.

Perform at least one of the following required actions:
- Manually grant the read/write access to the _RunAsUser_ to the directory for _Gradle_ repository and all nested directories of the _AgentUser_. For example: _"C:/Users/AgentUser/.gradle"_.
- Specify _"Additional Gradle command line parameters:"_ by path to your directory of _Gradle_ repository, for example ```-g c:\.gradle``` see [this page](https://docs.gradle.org/current/userguide/gradle_command_line.html) for details.
- Use _RunAsUser_ with [elevated administrative privileges](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Use-Cases).

# To run build steps as a **user** Windows account *".\user"*
* Run the TeamCity agent by any way
* Use the *".\user"* account from the ".\Users" group as the *runAs* user

# To run build steps as an **elevated administrative Windows account** *".\admin"*, option 1
* Run TeamCity agent as a Windows service under the *"LocalSystem"* account
* Use the *".\admin"* account from the *".\Administrators"* group as the *runAs* user
* Use [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool) _"-il:high"_.

# To run build steps as an **elevated administrative Windows account** *".\admin"*, option 2
* Run TeamCity as a Windows service under some administrative Windows account *".\agent"*
* Ensure the *".\agent"* Windows account has the privilege *"SeAssignPrimaryTokenPrivilege"*. This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). Restart the TeamCity agent if it is needed.
* Use the *".\admin"* account from the ".\Administrators" group as the *runAs* user
* Use [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool) _"-il:high"_.

_"high"_ is a [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)

# To run build steps as an **untrusted guest** Windows account *".\guest"*
* Run the TeamCity agent by any way
* Use the *".\user"* account from the ".\Guests" group as the *runAs* user
* Specify the [additional option](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool) _"-il:unrusted"_ to override the default Windows Integrity Level.

_"unrusted"_ is a [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625963.aspx)