# Welcome to the rest_advanced_mjc_epam wiki!
## Installing the Server Keycloak
> You can install the server on Linux or Windows. The server download ZIP file contains the scripts and binaries to run the Keycloak server.

You should download keycloak from https://www.keycloak.org/downloads.

Place the file in a directory you choose.

Unpack the ZIP file using the appropriate unzip utility, such as unzip, tar, or Expand-Archive.

Linux/Unix:
> $ unzip keycloak-15.0.2.zip 

or

> $ tar -xvzf keycloak-15.0.2.tar.gz 

Windows:
Expand-Archive -Path 'C:Downloads\keycloak-{your version}.zip' -DestinationPath '{your_path}'

Starting the Keycloak server
You start the server on the system where you installed it.

### Prerequisites
You saw no errors during the Keycloak server installation.

### Procedure
Go to the bin directory of the server distribution.

Run the standalone boot script.

Linux/Unix:
> $ cd bin 
> $ ./standalone.sh 
Windows:
> ...\bin\standalone.bat 
##Instruction
### 1) Create your realm.
Choose your Default Signature Algorithm. Be careful with the choice of the algorithm, because if you use, for example, a symmetric encryption algorithm, and the token has an asymmetric one, this will lead to errors. In my example I will be use RS256. 

![](https://www.keycloak.org/resources/images/guides/add-realm.png)

### 2) Create your client 

![](https://www.keycloak.org/resources/images/guides/add-client.png)

* Set valid Redirect URIs to your app, or only * (don't do this in prod)
* Set Browser Flow: browser
* Set Direct Grant Flow: dirent grant
* Set Access Token Lifespan: (Lifespan of refresh should be bigger then access token
