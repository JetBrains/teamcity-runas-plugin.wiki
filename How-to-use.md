All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use the advanced options *"Run as"* of any build step
* specify the user name for _RunAsUser_. For Windows the following formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

# TeamCity agent parameters
You also can configure settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) or in  the file `buildAgent\conf\buildAgent.properties` for each build agent:

* _run_as_user_ - user name

* _secure:run_as_password_ - user password

* _run_as_additional_args_ - additional command line arguments for [_runAs_ tool](https://github.com/JetBrains/runAs/blob/master/README.md)

# Implicit mode
Sometimes there is a case when all build steps on the TeamCity agent should be runned under the specific user account. To use this scenario you should:

* Disable UI extensions for _runAs_ plugin via TeamCity server parameters. For example using the `-Dteamcity.runas.ui.enabled=false` command line argument

* Specify the user name and the user password in a `buildAgent\conf\buildAgent.properties` file for each build agent. For example the file `c:\buildAgent\conf\buildAgent.properties` may contain the following additional lines: 

`run_as_user=MyUser`

`secure\:run_as_password=MyPassword`