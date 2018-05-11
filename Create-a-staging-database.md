## Backup prod database
* SQL Dump to backup prod postgresql database: run command "pg_dump tfrs | gzip > /postgresql-backup/SQLDump/prod/tfrs-[DateTime].gz"
* Copy the above database dump to local drive "oc rsync [pod name]:[path to the dump file] [local drive]"

## Create the secret for staging database on test
* Create secret tfrs-postgresql-staging which contains same content as prod secret tfrs-postgresql

## Create storage
* Create postgresql-staging-cns storage

## Create DC/postgresql-staging
* Create DC/postgresql-staging and mountpostgresql-backup-cns to it

## Copy the prod SQL Dump file to staging 
* oc rsync [local drive] [pod name]:[path to the dump file] 

## run following command to restore staging database from prod dump file
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;