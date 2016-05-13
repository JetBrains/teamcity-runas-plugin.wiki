To build this plugin, the following requirements must be met:
* Ability to compile Visual Studio 2015 projects with supporting C++
 * [Visual Studio 2015](https://www.visualstudio.com/) with supporting C++
 * or [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159) and [Microsoft Visual C++ Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=49983)
* [Maven](https://maven.apache.org/)

Use 'createAccounts.cmd' under administrative privileges to create a Windows user accounts for integration tests.
Use 'build.cmd' to create the plugin and to run integration tests. 
The resulting package 'runAs.zip' will be placed in the solution's root directory.
