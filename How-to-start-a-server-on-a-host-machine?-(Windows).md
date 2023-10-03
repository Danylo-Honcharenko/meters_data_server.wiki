In development, I always use Windows and IntelliJ IDEA, so an example of starting a server will be for users using this operating system.

> **Do not start the IDE before setting
> the environment variables, when you
> set the environment variables with
> the IDE running and save them, for
> the IDE they will not exist, so they
> will be null and as a result the server
> will crash.** [More details](https://stackoverflow.com/a/29784161)

For convenience, let's create a file **env.cmd** and write the data for connecting to the database.
```
@echo=off
setx DB_NAME_METERS *your db name*
setx DB_USER_METERS *your db user*
setx DB_PASSWORD_METERS *your DB user password*
setx DB_IP_PORT_METERS 0.0.0.0:3306
```
Of course, you can open cmd and set the data for connecting to the database one by one. Once installed just start the server.