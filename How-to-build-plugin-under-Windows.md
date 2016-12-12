* Install [Java JDK for Windows](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Ensure the _JAVA_HOME_ environment variable is set and points to your JDK installation (`echo %JAVA_HOME%`).
* Download the latest version of [maven *bin.zip](http://maven.apache.org/download.cgi).
* Unzip it to some directory, for example `c:\maven`.
* Ensure the _PATH_ environment variable points to `c:\maven\bin` directory (`echo %PATH%`).
* Clone git repo using `git clone https://github.com/JetBrains/teamcity-runas-plugin.git`.
* Run _build.cmd_ to create the _runAs.zip_ plugin.
