To install the plugin, put the zip archive into the _plugins_ directory under the TeamCity Data Directory. Restart the server. See the TeamCity documentation for [details](https://confluence.jetbrains.com/display/TCDL/Installing+Additional+Plugins).

# Using a TeamCity agent as a Windows service
If you are starting the agent as a Windows service, an agent's account (for example _AgentUser_) **must have an ability to replace a process level token (SeAssignPrimaryTokenPrivilege) and act as part of the operating system (SeTcbPrivilege)** or could work under the Local Service account. These privileges can be added via *"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\\Replace a process level token"* via a security policy. See for [details](https://technet.microsoft.com/ru-ru/library/dn135243(v=ws.10).aspx). To do it from a script, see [this page](https://gallery.technet.microsoft.com/scriptcenter/Grant-Revoke-Query-user-26e259b0). **The changes don't take effect until the next login, so you'll have to restart the agent.**

# Using a TeamCity agent on Linux
If TeamCity agent is not running under _root_ you should install [socat](http://www.dest-unreach.org/socat/).

To install _socat_ under Debian / Ubuntu Linux use the following command:

`sudo apt-get update && sudo apt-get install socat`

To install _socat_ from source code:

`cd /opt`

`wget http://www.dest-unreach.org/socat/download/socat-1.7.3.1.tar.gz`

`tar -zxvf socat-1.7.3.1.tar.gz`

`cd socat-1.7.3.1`

`./configure`

`make`

`make install`