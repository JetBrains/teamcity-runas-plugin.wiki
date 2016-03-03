All you need is:
* add a [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) *"RunAs"*
* specify the an user name in the format: *username* or *username@domain* or *domain\\username*
* specify the a password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

Also you could specify these field using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_user"* and *"run_as_password"*.

That's it! Once the build is run, the plugin runs all commands under the specified windows user account.

# Agent as a windows service
If you are starting agent as a windows service the following requirements must be met:
- The agent's account should have administrative privileges.
- The agent's account should have an ability to replace a process level token.
This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). To do it from the a script see [this page](https://gallery.technet.microsoft.com/scriptcenter/Grant-Revoke-Query-user-26e259b0). **The changes don't take effect until the next login. So you have to restart an agent.**

# Additional options
See [this page](/JetBrains/teamcity-runas-plugin/wiki/Additional-options)