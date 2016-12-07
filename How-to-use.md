All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use advanced options of any build step
* specify the user name for _RunAsUser_. For Windows the follwoing formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

You can also configure these settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_user"* and *"run_as_password"*.
To specify [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool), use the [TeamCity configuration parameter](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_additional_args"*.

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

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