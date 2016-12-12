All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use the advanced options *"Run as"* of any build step
* specify the user name for _RunAsUser_. For Windows the following formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

# TeamCity agent parameters
You also can configure settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) or in  the file `buildAgent\conf\buildAgent.properties` for each build agent:

* _run_as_user_ - user name

* _run_as_password_ - user password

* _run_as_additional_args_ - additional command line arguments for [_runAs_ tool](https://github.com/JetBrains/runAs/blob/master/README.md)

# TeamCity server parameters

-Dteamcity.runas.ui.enabled=false - to disable UI extensions for _runAs_ plugin