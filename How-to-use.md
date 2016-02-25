All you need is to add a [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) *"RunAs"*, specify the an user name in the format: *username* or *username@domain* or *domain\\username* and specify the a password.

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

# Agent as a windows service
If you are starting agent as a windows service the following requirements must be met:
- The agent's account should have administrative privileges.
- The agent's account should have the ability to adjust memory quotas for a process and the ability to replace a process level token.
This privilege can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"*. See for [details](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). **The changes don't take effect until the next login.**

# Additional options
To specify additional options use the [TeamCity configuration parameter](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_additional_args"*. The list of additional options see in [this page](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool).

That's it! Once the build is run, the plugin runs all commands under the specified windows user account.