# FreeChat's use of Travis CI

When it comes to continuous integration, we take a fairly laid back approach, based on the particular projects that we maintain. Servers just need to start up and stay alive for 20 to 30 seconds, then kill themselves, if it's a CI build. This prevents timeout failures, but still fails the build if the server fails to start properly - good!

Clients take a similar measure (since they usually don't close either), except their tests involve communicating with a Development Node. These communications involve message sending and receipt, and sometimes, registration. This allows us to get a more accurate picture of the build, and is more in-depth.