To build this plugin following requirements must be met:
* Ability to compile Visual Studio 2015 projects with supporting C++
 * [Visual Studio 2015](https://www.visualstudio.com/) with supporting C++
 * or [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159) and [Microsoft Visual C++ Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=49983)
* [Maven](https://maven.apache.org/)

Use 'createAccounts.cmd' under administrative privileges to create Windows user accounts for integration tests. Use 'build.cmd' to create your plugin and run integration tests. Resulting package 'runAs.zip' will be placed in solution's root directory.
