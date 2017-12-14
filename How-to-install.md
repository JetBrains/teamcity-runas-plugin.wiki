System Administrators can download the runAs.zip from [here](https://teamcity.jetbrains.com/httpAuth/app/rest/builds/buildType:TeamCityPluginsByJetBrains_TeamCityRunAs_Plugin,pinned:true,status:SUCCESS,branch:master,tags:release/artifacts/content/runAs.zip) and install it on the TeamCity server [as usual](https://confluence.jetbrains.com/display/TCDL/Installing+Additional+Plugins).

## Configuring TeamCity Agents

### On Windows
The _teamcity-runas_ plugin requires the TeamCity agent’s account to have certain permissions. Depending on the way you run the agent, granting additional privileges may be required.

* If you are running the TeamCity agent as a Windows service under the _Local System_ account, it has all required permissions and the _teamcity-runas_ plugin works out-of-the-box.

* If you are starting the agent as a Windows service using a specified Windows account (for example _BuildUser_)
  * it must have **administrative privileges**
  * must have the ability to **replace a process level token** (_SeAssignPrimaryTokenPrivilege_)
  * and **act as a part of the operating system** (_SeTcbPrivilege_) 

  These privileges can be added via a security policy using **Control Panel | Administrative Tools | Local Security Policy | Local Policies | User Rights Assignment | Replace a process level token**. See Microsoft documentation for [details](https://technet.microsoft.com/ru-ru/library/dn135243(v=ws.10).aspx)
You can also do it using the provided [scripts](https://github.com/JetBrains/teamcity-runas-plugin/tree/master/scripts/windows) under an administrative Windows user account, e.g.:

  ```
  runGrantAccess.cmd BuildUser
  ```

  :warning: **The changes will not take effect until the next login, so you'll have to restart the agent.**

* If you are starting the TeamCity agent as a Windows console application, your Windows user account **must have administrative privileges**.

### On Mac

* With Mac, the recommended setup is to run the TeamCity agent as a user different from _ROOT_, you need to install _socat_ using the [following command](https://github.com/JetBrains/teamcity-runas-plugin/tree/master/scripts/mac):

  ```
  brew install socat
  ```

  :warning: **Make sure that any _runAs_ users have permissions to write and to execute files in the TeamCity agent's temporary directory: ```chmod a+rwx``` and to search in all its parent directories: ```chmod a+X```.**

### On Linux

* With Debian/Ubuntu/Linux, the recommended setup is to run the TeamCity agent as _ROOT_, as in this case the account has all the required privileges and the _teamcity-runas_ plugin works out-of-the-box.

* If you run the TeamCity agent as a user different from _ROOT_, you need to install _socat_ using the [following command](https://github.com/JetBrains/teamcity-runas-plugin/tree/master/scripts/linux):
  
  ```
  sudo apt-get update && sudo apt-get install socat
  ```

  :warning: **Make sure that any _runAs_ users have permissions to write and to execute files in the TeamCity agent's temporary directory: ```chmod a+rwx``` and to search in all its parent directories: ```chmod a+X```.**