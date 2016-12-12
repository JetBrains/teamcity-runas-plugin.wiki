# Using with _Maven_

The issue: the Maven plugin passes an argument like _"-Dmaven.repo.local=C:/Users/AgentUser/.m2/repository"_ (if "Use own local artifact repository" is unchecked), thus maven repository directory might be not accessible for the _RunAsUser_ Windows account.

Perform at least one of the following required actions:
- Manually grant the read/write access to the _RunAsUser_ to the directory for _Maven_ repository and all the nested directories of the _AgentUser_. For example: _"C:/Users/AgentUser/.m2"_.
- Select the _"Use own local artifact repository"_ option in the TeamCity _Maven_ plugin.
- Use _RunAsUser_ with [elevated administrative privileges](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Use-Cases).

# Using with _Gradle_

The issue: the directory gradle's repository might be not accessible for the _RunAsUser_ Windows account.

Perform at least one of the following required actions:
- Manually grant the read/write access to the _RunAsUser_ to the directory for _Gradle_ repository and all the nested directories of the _AgentUser_. For example: _"C:/Users/AgentUser/.gradle"_.
- Specify _"Additional Gradle command line parameters:"_ by path to your directory of _Gradle_ repository, for example ```-g c:\.gradle``` see [this page](https://docs.gradle.org/current/userguide/gradle_command_line.html) for details.
- Use _RunAsUser_ with [elevated administrative privileges](https://github.com/JetBrains/teamcity-runas-plugin/wiki/Use-Cases).