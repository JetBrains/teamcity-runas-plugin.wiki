All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features)
* specify the user name in the format: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

You can also configure these settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_user"* and *"run_as_password"*.

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

# Agent as a Windows service
If you are starting the agent as a Windows service, the following requirements must be met:
- The agent's account must have an ability to replace a process level token.
This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). 
To do it from a script, see [this page](https://gallery.technet.microsoft.com/scriptcenter/Grant-Revoke-Query-user-26e259b0). **The changes don't take effect until the next login, so you have to restart the agent.**

# Additional options
See [this page](/JetBrains/teamcity-runas-plugin/wiki/Additional-options)

# Using with Maven
Maven plugin pass arg "-Dmaven.repo.local=C:/Users/Nikolay.Pianikov/.m2/repository"
You have several options:
* Run an agent as Windows service.
* Ran an agent as application with elevated administrative access.
* Grant an read/write access to the RunAs user to the directory for Maven repository and all nested directories of the Agent user. For example: C:\Users\AgentUser\.m2.
* Check option "Use own local artifact repository" in the TeamCity Maven plugin.