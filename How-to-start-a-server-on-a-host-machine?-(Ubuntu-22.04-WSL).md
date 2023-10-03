You can [run Docker](https://github.com/Danylo-Honcharenko/meters_data_server#how-to-run-dockerfile) the same way as on Windows.

I tested building and running the server with the following components:
* Ubuntu 22.04 WSL
* JDK-21 ([How to download JDK-21 on Ubuntu 22.04?](https://www.linuxcapable.com/how-to-install-openjdk-21-on-ubuntu-linux/))

Clone the repository. Now we need to make the mvnw file executable:
```
$ chmod +x mvnw
```
Next, we need to load the project dependencies:
```
$ ./mvnw dependency:go-offline
```
Create a file with our environment variables:
```
$ touch .env
```
Now write down the variables with the same names, otherwise, you will have to edit the [application.properties](https://github.com/Danylo-Honcharenko/meters_data_server/blob/main/src/main/resources/application.properties) file:
```
DB_NAME_METERS=*your db name*
DB_USER_METERS=*your db user*
DB_PASSWORD_METERS=*your db user password*
DB_IP_PORT_METERS=0.0.0.0:3306
```
Next, we need to load all the variables into the environment variable of your operating system:
```
$ export $(cat .env | xargs)
```
And finally, we launch our server:
```
$ ./mvnw spring-boot:run
```
The server should start