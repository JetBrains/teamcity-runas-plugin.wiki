To install the plugin, put the zip archive to 'plugins' directory under TeamCity data directory. Restart the server.

All you need is to:
- Specify the configuration parameter "teamcity.agent.run_as_user" in the format: user_name or user_name@domain or domain\\user_name.
- Specify the configuration parameter "teamcity.agent.run_as_password".

The service's account of agent should have the foollowing privileges:
- Read/write access to "temp" directories for the agent
- Read/write access to the "checkout" directory for the agent
- ... will be specified

When a TeamCity agent is running as a windows service the following requirements must be met:
- The service's account of agent should have administrative privileges.
- The service's account of agent should have the ability to adjust memory quotas for a process and the ability to replace a process level token.
These privileges can be added via \"Control Panel\\Administrative Tools\\Local Security Policy\\User Rights Assignment\". See [page "Edit local security settings"](https://technet.microsoft.com/en-us/library/cc758168(v=ws.10).aspx). The changes don't take effect until the next login.

That's it! Once the build is run, the plugin runs all commands under the specified windows user account.