All you need to do is:
* add the *"RunAs"* [TeamCity Build Feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) or use the advanced options *"Run as"* of any build step
* specify the user name for _RunAsUser_. For Windows the following formats are acceptable: *username* or *username@domain* or *domain\\username*
* specify the password

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

That's it! Once the build is run, the plugin runs all the commands under the specified Windows user account.

For agents under Windows it is possible to specify [the Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625957.aspx), the logging level, and [additional arguments](https://github.com/JetBrains/runAs/blob/master/README.md).

# Implicit mode
There may be a case when all build steps on a TeamCity agent should be run under a specific user account by default. To do that

* Disable the UI extensions for the _runAs_ plugin, if needed, via the TeamCity server parameters. For example, using the `-Dteamcity.runAs.ui.enabled=false` command-line argument

* Configure the _runAs_ tool settings using the [TeamCity configuration parameters](https://confluence.jetbrains.com/display/TCDL/Configuring+Build+Parameters) or in  the file `buildAgent\conf\buildAgent.properties` for each build agent: 
- _teamcity.runAs.username_ - for user name, _teamcity.runAs.password_ - for password, and -
 _teamcity.runAs.additionalCommandLine_ - for additional command line arguments for the [_runAs_ tool](https://github.com/JetBrains/runAs/blob/master/README.md). 
For example, the file `c:\buildAgent\conf\buildAgent.properties` may contain the following additional lines: 

`teamcity.runAs.username=MyUser`

`teamcity.runAs.password=MyPassword`