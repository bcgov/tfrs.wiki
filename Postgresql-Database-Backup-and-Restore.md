# Backup and Restore
Postgresql provides various backup and restore options. After exploring all of them, we choose the following two solutions for TFRS project:
* SQL Dump backup and restore
* Continuous Archiving and Point-in-Time Recovery (PITR)
## SQL Dump backup and restore
1. Backup on the pod of dc\postgresql 
* Scale dc/tfrs down to zero
* Create a gluster file cns storage postgresql-backup-cns with at least 5G
* Mount storage postgresql-backup-cns to /postgresql-backup for dc\postgresql and roll out the change
* Login the pod of dc\postgresql 
    * Run "pg_dump tfrs  | gzip > /postgresql-backup/SQLDump/tfrs-<DateTime>.gz"
2. Recover on the pod of dc\postgresql-standby
* Mount storage postgresql-backup-cns to /postgresql-backup for dc\postgresql-standby and roll out the change
* Run "psql -c drop database tfrs" to remove the existing tfrs database on standby server
* Run "psql -c create database tfrs" to create a new tfrs database on standby server
* Run "gunzip -c /postgresql-backup/SQLDump/tfrs-<DateTime>.gz | psql tfrs"

## Continuous Archiving and Point-in-Time Recovery (PITR)
PostgreSQL maintains a write ahead log (WAL) in the pg_xlog directory. The log records every change made to the database.  This logs exist primarily for crash-safety purposes: if the system crashes, the database can be restored to consistency by "replaying" the log entries made since the last checkpoint.
### Continuous Archiving
* Create a gluster file cns storage postgresql-backup-cns with at least 5G
* Scale dc/tfrs down to zero
* Mount storage postgresql-backup-cns to /postgresql-backup for dc\postgresql and roll out the change
* Login the pod of dc\postgresql
    * Update postgresql.conf
        * open and change wal_level=archive
        * open and change archive_mode=on
        * open and change max_wal_senders=3
        * open and change archive_command='test ! -f /postgresql-backup/walbackup/%f && cp %p /postgresql-backup/walbackup/%f'
    * Scale dc/postgresql down to 0, wait 10 seconds and scale it up to 1. Make sure /var/lib/pgsql/data/usrdata/pg_xlog contains log files.
    * run "psql tfrs" command to connect to database
        * run "SELECT pg_start_backup('<backup-datetime>')"
        * outside of psql env, run the command "cd /var/lib/pgsql/data; tar -cvf userdata /postgresql-backup/basebackup/tfrs-<datatime>.tar"
        * run "SELECT pg_stop_backup()"
    * Make sure /postgresql-backup/basebackup has the base backup tar file
    * Make sure /postgresql-backup/walbackup include the logs files transferred from /var/lib/pgsql/data/usrdata/pg_xlog folder.
### Point-in-Time Recovery (PITR)
The recovery has two steps including base backup restore and applying WAL log files.
* Base backup restore
    * scale down pod of dc/postgresql-standby to 0
    * run "debug dc/postgresql-standby"
        * cd to /var/lib/pgsql/data and remove the directory userdata
        * extract the basebackup to current folder by running command "tar -xvf /postgresql-backup/basebackup/tfrs-<datatime>.tar ."
        * remove all files in userdata/pg_xlog filer but keep the archive_status folder
        * if the pod of dc/posgresql folder /var/lib/pgsql/data/pg_xlog contains log files, copy them to /postgresql-backup and then copy them to here. This way, we can have the up to date transaction logs files which didn't get a chance to be archived.
* Applying WAL log files on top of base backup
    * still on the debug pod "debug dc/postgresql-standby"
        * create a file called recovery.conf under /var/lib/pgsql/data folder. 
             * the file contains one line "restore_command='cp /postgresql-backup/walbackup/%f %p'". The command will copy all archived transaction logs over to /var/lib/pgsql/data/pg_xlog folder.
             * make sure this file has same ownership of other files under same fold. also it it better to run command "chmod 666 recovery.conf" to grant read and write permission for others.
        * open file userdata/postgresql.conf file, update archive_command='test ! -f /postgresql-backup/walbackup/%f && cp %p /postgresql-backup/walbackup-standby/%f' and save the file.
* kick off the recovery
    * scale down pod of dc/postgresql-standby to 0 and up back to one
    * verify the userdata/postgresql.conf is renamed to be userdata/postgresql.done
    * rsh to the pod of dc/postgresql-standby, connect to tfrs database and verify if the credit_trade table has the up to date records as the original one
# Switch TFRS to use standby database
After the standby database has been recovered from master database. Here are the steps to have the standby database in working order with tfrs backend application:
* Scale down dc/tfrs to 0 (this should be done already)
* Scale down dc/posgresql to 0 (this should be done already)
* Open service postgresql yaml file
    * update selector -> name from postgresql to postgresql-standby
    * after saving the yaml file and verify the server is using the pod of dc/postgresql-standby
* Scale up dc/posgresql to 1
* Scale up dc/tfrs to 1 
* At this point, the standby database has been created from backup. It is ready to be connected by TFRS backend.
* Test login to make sure you can see the up to date credit trades.        =
# Referenced Material
* https://www.postgresql.org/docs/9.5/static/backup.html
* https://www.youtube.com/watch?v=WZps_MYYvV8
* https://www.youtube.com/watch?v=-3gs-akUg-g
# File System Level Backup 
This is the third option of backup. It backups the entire file system which is /var/lib/pgsql/data/userdata
* Run rsync while * database is running
* Run rsync --checksum after database is shut down, --checksum can only copy the changed files so that can reduce the database down time.  
Note, this option hasn't been tested a the time of writing this document.