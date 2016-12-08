# To build this plugin under Windows

* Install [Java JDK for Windows](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Ensure _JAVA_HOME_ environment variable is set and points to your JDK installation.
* Donwnload a latest version of [maven *bin.zip](http://maven.apache.org/download.cgi).
* Unzip it to some directory, for example `c:\maven`.
* Ensure _PATH_ environment variable points to `c:\maven\bin` directory.
* Clone git repo `git clone https://github.com/JetBrains/teamcity-runas-plugin.git`.
* Run _build.cmd_ to create plugin _runAs.zip_.
