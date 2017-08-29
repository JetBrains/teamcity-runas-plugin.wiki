To install the plugin, put the zip archive into the _plugins_ directory under the TeamCity Data Directory. Restart the server. See the TeamCity documentation for [details](https://confluence.jetbrains.com/display/TCDL/Installing+Additional+Plugins).

# TeamCity agent on Windows

## As Windows service under a __Local System__ account

The Local System account has all required permissions and the _runAs_ plugin is working from-the-box.

## As Windows service under a __specified__ windows account

If you are starting the agent as a Windows service using the specified TeamCity agent's Windows account (for example _AgentUser_), it **must have administrative privileges, must have the ability to replace a process level token (SeAssignPrimaryTokenPrivilege), and act as a part of the operating system (SeTcbPrivilege)** or needs to work under the Local Service account.
 
These privileges can be added via a security policy using *"Control Panel\\Administrative Tools\\Local Security Policy\\Local Policies\\User Rights Assignment\\Replace a process level token"*. See [details](https://technet.microsoft.com/ru-ru/library/dn135243(v=ws.10).aspx). 

Or use this [scripts](https://github.com/JetBrains/teamcity-runas-plugin/tree/master/scripts/windows) to grant required permissions, for example:

```
runGrantAccess.cmd BuildUser
``` 

**The changes don't take effect until the next login, so you'll have to restart the agent.**

## As a console application

If you are starting the TeamCity agent as an Windows console application, your Windows user account **must have administrative privileges**.

# TeamCity agent on Linux

## As __ROOT__

The ROOT account has all required permissions and the _runAs_ plugin is working from-the-box.

## As not __ROOT__

Install [socat](http://www.dest-unreach.org/socat/). To install _socat_ under _Debian/Ubuntu_ Linux, use the following command:

`sudo apt-get update && sudo apt-get install socat`

To install _socat_ from source code:

`cd /opt`

`wget http://www.dest-unreach.org/socat/download/socat-1.7.3.1.tar.gz`

`tar -zxvf socat-1.7.3.1.tar.gz`

`cd socat-1.7.3.1`

`./configure`

`make`

`make install`