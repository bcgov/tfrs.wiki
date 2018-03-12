## BCeID Test Users
Each of team members have three BCeID users on BCeID Test server. Each user is mapped to a different role.

## DNS Settings
* dev.lowcarbonfuels.gov.bc.ca    142.34.241.25
* test.lowcarbonfuels.gov.bc.ca   142.34.241.29
* lowcarbonfuels.gov.bc.ca        142.34.241.30

## Reverse Proxy Settings
* Dev:
    * ProxyPass  http://dev-lowcarbonfuels.pathfinder.bcgov/
    * ProxyPassReverse http://dev-lowcarbonfuels.pathfinder.bcgov/
* Test:
    * ProxyPass  http://test-lowcarbonfuels.pathfinder.bcgov/
    * ProxyPassReverse  http://test-lowcarbonfuels.pathfinder.bcgov/
* Prod:
    * ProxyPass  http://lowcarbonfuels.pathfinder.bcgov/
    * ProxyPassReverse  http://lowcarbonfuels.pathfinder.bcgov/

## Openshift Routes
* Dev:
    * main	http://dev-lowcarbonfuels.pathfinder.bcgov 
    * api	http://dev-lowcarbonfuels.pathfinder.bcgov/api
* Test:
    * main	http://test-lowcarbonfuels.pathfinder.bcgov 
    * api	http://test-lowcarbonfuels.pathfinder.bcgov/api
* Prod:
    * main	http://prod-lowcarbonfuels.pathfinder.bcgov 
    * api	http://prod-lowcarbonfuels.pathfinder.bcgov/api

## Nginx settings
Only serve /, don't serve /api  
location / {  
    root   /tmp/app/dist;  
    index  index.html index.htm;  
    try_files $uri $uri/ /index.html;  
    gzip            on;  
    gzip_min_length 1000;  
    gzip_types      *;  
}  

## SiteMinder Headers
* location /api
    * Sm-UniversalId "[idir or bceid name]";
    * Smgov-Userguid "1111-306c-4b0c-a614-11111";
    * Sm-Authdirname "IDIR";
    * Smgov-USERTYPE "Internal";
    * Smgov-Useremail "first.last@gov.bc.ca";
    * Smgov-UserDisplayName "first, last CSNR:EX";

* location /api-business
    * Sm-UniversalId "[idir or bceid name]";
    * Smgov-Userguid “343-aa81-47d9-90a1-4333333";
    * Smgov-BusinessLegalName "TFRS Biz Test";
    * Smauth-Businesslegalname "TFRS Biz Test";
    * Smgov-Businessguid “45355-345c-4c8f-996e-55555";
    * Smgov-Useremail “First.Last@gmail.com";
    * Smgov-UserDisplayName “First Last";

## Application Handling
Here is [Authentication handling](https://github.com/bcgov/tfrs/blob/develop/docs/system/auth.md)

## Database Models (TBD)
What are the related database tables?
