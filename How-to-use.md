All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use advanced options *"Run as"* of any build step
* specify the user name for _RunAsUser_. For Windows the follwoing formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

You can also configure these settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_user"* and *"run_as_password"*.
To specify [additional options](/JetBrains/teamcity-runas-plugin/wiki/runAs-tool), use the [TeamCity configuration parameter](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) *"run_as_additional_args"*.

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.