All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features)
* specify the user name for _RunAsUser_ in the format: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

You can also configure these settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_user"* and *"run_as_password"*.

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

# Additional options
See [this page](/JetBrains/teamcity-runas-plugin/wiki/Additional-options)

# Using an agent as a Windows service
If you are starting the agent as a Windows service, the following requirements must be met:
The agent's account (for example _AgentUser_) must have an ability to replace a process level token.
This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). 
To do it from a script, see [this page](https://gallery.technet.microsoft.com/scriptcenter/Grant-Revoke-Query-user-26e259b0). **The changes don't take effect until the next login, so you have to restart the agent.**

# Using with _Maven_

An issue: the maven plugin are passing an argument like _"-Dmaven.repo.local=C:/Users/AgentUser/.m2/repository"_ (if "Use own local artifact repository" is unchecked), thus maven repository directory could be not accessible for _RunAsUser_.

There are several options which can help:
- Run an agent as an Windows service with administrative privileges. I this case _RunAsUser_ has access to directory _"C:\Users\AgentUser\.m2"_ by default.
- Run an agent as an application with elevated administrative privileges. I this case _RunAsUser_ also has access to directory _"C:\Users\AgentUser\.m2"_ by default.
- Manually grant the read/write access to the _RunAsUser_ to the directory for Maven repository and all nested directories of the Agent user. For example: _"C:\Users\AgentUser\.m2"_.
- Select option _"Use own local artifact repository"_ in the TeamCity _Maven_ plugin.

# Using with _MTSest_

An issue: MSTest can't create a new process when running under a windows service.

Running an agent as an Windows service you should specify the additional parameter "/noisolation" for _MTSest_ to avoid the creating new process for tests.