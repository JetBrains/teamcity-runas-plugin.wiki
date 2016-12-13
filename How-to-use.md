All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use the advanced options *"Run as"* of any build step
* specify the user name for _RunAsUser_. For Windows the following formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

That's it! Once the build is run, the plugin runs all commands under the specified Windows user account.

For agents under the Windows OS you could also specify [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625957.aspx), logging level and [additional arguments](https://github.com/JetBrains/runAs/blob/master/README.md).

# Implicit mode
Sometimes there is a case when all build steps on a TeamCity agent should be runned under the specific user account by default:

* You could disable UI extensions for _runAs_ plugin, if it is needed, via TeamCity server parameters. For example using the `-Dteamcity.runas.ui.enabled=false` command line argument

* Configure _runAs_ tool settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) or in  the file `buildAgent\conf\buildAgent.properties` for each build agent: _run_as_user_ - for user name, _secure\:run_as_password_ - for password and _run_as_additional_args_ - for additional command line arguments for [_runAs_ tool](https://github.com/JetBrains/runAs/blob/master/README.md). For example the file `c:\buildAgent\conf\buildAgent.properties` may contain the following additional lines: 

`run_as_user=MyUser`

`secure\:run_as_password=MyPassword`

Note that the symbol ":" should be escaped by the symbol "\".