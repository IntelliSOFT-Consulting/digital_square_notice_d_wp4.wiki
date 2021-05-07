The information below is about logins to all the systems participating in this project:

# Bahmni

Version:  0.92-189

URL: https://ds.nd.bahmni.intellisoftkenya.com/
Username: superman
Password: Admin123

# HIE

## OpenHIM: 

Version:

URL: https://ds.nd.hie.intellisoftkenya.com:9000/
username: root@openhim.org 
password: Dsquare@1234

## OpenCR:

Version:
 
URL: https://45.33.84.72:3000/crux/
username:  root@intrahealth.org
password: intrahealth

## SHR:

Version

URL: http://ds.nd.hie.intellisoftkenya.com:8095

The end-point is secured via OAUTH2 authentication. To generate an authentication token, post the following credentials to the `/login` endpoint:
``` 
{  
   "password": "123",
   "username": "test"
}