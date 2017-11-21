After the server restart, the plugin provides the Run As [build feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) and you can add it to your build configuration specifying the username and password.

![For example](/JetBrains/teamcity-runas-plugin/blob/master/docs/RunAs.png)

For Windows the following username formats are acceptable:〈username〉or〈username@domain〉or〈domain\username〉and it is possible to specify the [Windows Integrity Level](https://msdn.microsoft.com/en-us/library/bb625957.aspx), the logging level, and [additional arguments](https://github.com/JetBrains/runAs/blob/master/README.md).

If the credentials are invalid, the build fails with _“Authentication failure”_.

Alternatively, to make sure the teamcity-runas plugin is configured properly, you can get the user whose account was used to run the build by checking the environment variables: _USERNAME_ (for Windows) / _USER_, _LOGNAME_ (for Linux).

For example, you can add a command line build step with:

* **_set USERNAME_** command on Windows 
* **_echo "$USER" echo “$LOGNAME”_** on Linux

This will print the user whose account was used to run the build into the log.

## Accessing Files created by _‘Run As’_ User

**It is important to note** that when running a build under a specified user account, all processes run in the environment specific for this user.

It means that all files created during the build (e.g. compiled classes, object files, executables, _dlls_, _Gradle/Maven_ cache files, TeamCity artifacts, some test statistics and so on) will have the _teamcity-runas_ user as the file owner.

The TeamCity agent must have the full control over the files created in the build checkout directory and ideally, over files in other locations, e.g. _m2_ or _.gradle_ directories as well. Depending on the way you configured the agent, the access level will differ and granting additional permissions may be required.

* For Windows, the account with administrative permissions used to run the TeamCity build agent will have sufficient rights to manage the files.

* For Linux, if the TeamCity agent is not running under _ROOT_, it may encounter problems accessing artifacts in the build checkout directory. In this case the necessary permissions can be granted by running the [following command](https://github.com/JetBrains/teamcity-runas-plugin/tree/master/scripts/linux):

  ```
  chmod -R a+rwX %teamcity.build.checkoutDir%
  ```

as the last step of the build executed under the _‘Run As’_ user.