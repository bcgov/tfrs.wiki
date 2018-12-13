> page owner: [[TFRS DevOps Specialist]]  

## Command to create key and public certificate
Two files will be created by the command
* dev-lowcarbonfuels.pathfinder.bcgov.key.pem 
* dev-lowcarbonfuels.pathfinder.bcgov.pem   

```
$ openssl req -newkey rsa:2048 -nodes -keyout dev-lowcarbonfuels.pathfinder.bcgov.key.pem -x509 -days 365 -out dev-lowcarbonfuels.pathfinder.bcgov.pem .   

> Generating a 2048 bit RSA private key
> ......................................+++
> ............................................................................................................+++
> writing new private key to 'dev-lowcarbonfuels.pathfinder.bcgov.key.pem'
> -----
> You are about to be asked to enter information that will be incorporated
> into your certificate request.
> What you are about to enter is what is called a Distinguished Name or a DN.
> There are quite a few fields but you can leave some blank
> For some fields there will be a default value,
> If you enter '.', the field will be left blank.
> -----
> Country Name (2 letter code) []:CA
> State or Province Name (full name) []:British Columbia
> Locality Name (eg, city) []:Victoria
> Organization Name (eg, company) []:Government of the Province of British Columbia
> Organizational Unit Name (eg, section) []:CSNR
> Common Name (eg, fully qualified host name) []:dev-lowcarbonfuels.pathfinder.bcgov
> Email Address []:
```

## Command to bind the key and public certificate
```
$ openssl pkcs12 -inkey dev-lowcarbonfuels.pathfinder.bcgov.key.pem -in dev-lowcarbonfuels.pathfinder.bcgov.pem -export -out dev-lowcarbonfuels.pathfinder.bcgov.p12
```
need to fill in password

