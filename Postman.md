## Get Token
### Create a Keycloak User
On the left panel, under Manage click Users.
Click Add User.
In the username field, enter czetsuyatech and hit save.
Open the Credentials tab, set the password to czetsuyatech, switch Temporary to OFF.
Click Set Password.
###. Create a Postman Request
Open Postman and create a post request with the following form of URL encoded values.
POST request URL: http://192.168.1.101:8081/auth/realms/czetsuyatech/protocol/openid-connect/token
Body Parameters
x-www-form-urlencoded
client_id=auth
username=czetsuyatech
password=czetsuyatech
grant_type=password
client_secret=
![](https://1.bp.blogspot.com/-TM2LwfKCiV4/X0RVG0vqf-I/AAAAAAAAL5I/KftgsBj_RAEH8DY9_IgpEI62CXCzI49awCLcBGAsYHQ/s1616/keycloak_get_token_postman.png)