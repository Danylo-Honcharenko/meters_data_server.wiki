The steps are very similar to those for Linux.

The components that I used when running the server on the host machine:
* Windows 10 Home N
* JDK-21
* PowerShell

> **Do not start the IDE before setting
> the environment variables, when you
> set the environment variables with
> the IDE running and save them, for
> the IDE they will not exist, so they
> will be null and as a result the server
> will crash.** [More details](https://stackoverflow.com/a/29784161)

We clone we clone the repository. Go to the folder and load the dependencies with the command below:
```
PS C:\Users\user\Documents\meters_data_server> ./mvnw dependency:go-offline
```
You may receive an error stating that the Java environment variable is not set.
```
Error: JAVA_HOME not found in your environment.
Please set the JAVA_HOME variable in your environment to match the
location of your Java installation.
```
Then let's set the environment variable
```
PS C:\Users\user\Documents\meters_data_server> $Env:JAVA_HOME = "C:\Program Files\Java\jdk-21"
```
It’s clear that where my path to the JDK is, you should have your own.

You can also check whether our environment variable is set.
```
PS C:\Users\user\Documents\meters_data_server> Get-ChildItem Env:JAVA_HOME
```
Then you can try loading the dependencies again.

If you receive a message about a successful build, that's good.
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  07:03 min
[INFO] Finished at: 2023-10-04T12:45:41+03:00
[INFO] ------------------------------------------------------------------------
```

After a successful build, let's set the environment variables. For convenience, let's create a file **env.cmd** and write the data for connecting to the database.
```
@echo=off
setx DB_NAME_METERS *your db name*
setx DB_USER_METERS *your db user*
setx DB_PASSWORD_METERS *your DB user password*
setx DB_IP_PORT_METERS 0.0.0.0:3306
```
Of course, you can open cmd and set the data for connecting to the database one by one. Once installed just start the server.
Now you can start the server from the IDE.