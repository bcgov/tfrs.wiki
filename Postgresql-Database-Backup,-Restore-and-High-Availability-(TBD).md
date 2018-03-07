# Database Maintenance
## Routine Vacumming
* Autovacuum daemon
If enabled, will automatically issue ANALYZE commands whenever the content of a table has changed sufficiently
* Manual Vacumming
    * Standard vacuum: Autovacuum daemon runs it in parallel with production database operations
    * Full Vacuum: it can reclaim more disk space but runs much more slowly, requires exclusive lock on the table it is working on

## Routine Reindexing

## Log File Maintenance

# Backup and Restore
## SQL Dump -- preferred
1. Backup On Pod of dc\postgresql 
* Scale dc/tfrs down to zero
* Mount storage postgresql-backup-cns to /postgresql-backup
* run "pg_dump tfrs  | gzip > /postgresql-backup/tfrs.gz"
* Scale dc\postgresql  down to zero
2. Recover On Pod of dc\postgresql-standby
* make sure the pod of dc\postgresql-standby is running
* Mount  storage postgresql-backup-cns to /postgresql-backup
* Run “psql -c drop database tfrs”
* Run “psql -c create database tfrs"
* Run "gunzip -c /postgresql-backup/tfrs.gz | psql tfrs”
* Update postgresql service to select pods postgresql-standby
* Scale dc/tfrs from 0 to 1 so that tfrs is connected to dc\postgresql-standby
* Test dev login, you should see the up-to-date transactions

## File System Level Backup 
* Run rsync while * database is running
* Run rsync --checksum after database is shut down, --checksum can only copy the changed files so that can reduce the database down time.  


## Continuous Archiving and Point-in-Time Recovery (PITR)
### Backup
PostgreSQL maintains a write ahead log (WAL) in the pg_xlog/ subdirectory of the cluster's data directory. The log records every change made to the database's data files. This log exists primarily for crash-safety purposes: if the system crashes, the database can be restored to consistency by "replaying" the log entries made since the last checkpoint.
* pg_basebackup tool to create a base backup
* Update postgresql.conf
* full_page_writes set to be on
..* change wal_level=archive
..* change archive_mode=on
..* update postgres user password same as userXYK
..* change max_wal_senders=5
..* change archive_command='test ! -f /postgresql-backup/walbackup/%f && cp %p /postgresql-backup/walbackup/%f'
* base backup command: pg_basebackup -h localhost -D /postgresql-backup/basebackup
### Restore
rsh to pod of dc/postgresql-standby and run "debug dc/postgresql-standby"
scale down pod of dc/postgresql-standby to 0
sh-4.2$ cat recovery.conf 
restore_command = 'cp /postgresql-backup/walbackup/%f %p'
sh-4.2$ ls -l recovery.conf 
-rw-rw-rw-. 1 1000220000 root 58 Mar  6 20:11 recovery.conf

## Reference Material
* https://www.youtube.com/watch?v=WZps_MYYvV8
* https://www.youtube.com/watch?v=-3gs-akUg-g



# High Availability - (not required at the moment of writing this document)
Log-Shipping Standby Servers: Continuous archiving can be used to create a high availability (HA) cluster configuration with one or more standby servers ready to take over operations if the primary server fails. This capability is widely referred to as warm standby or log shipping.



# Database Performance Monitoring
## The Statistics Collectors
https://www.postgresql.org/docs/9.5/static/monitoring-stats.html
select * from pg_stat_activity;
select * from pg_stat_replication;
select * from pg_stat_ssl;
select * from pg_stat_archiver;
select * from pg_stat_bgwriter;
select * from pg_stat_database;
select * from pg_stat_database_conflicts;
select * from pg_stat_all_tables;
select * from pg_stat_all_indexes;
select * from pg_statio_all_tables;
select * from pg_statio_all_indexes;
select * from pg_statio_all_sequences;
select * from pg_stat_user_functions;
select * from Per-Backend Statistics;
Table 27-16. Additional Statistics Functions
Table 27-17. Per-Backend Statistics Functions

## Viewing Locks
command pg_locks: https://www.postgresql.org/docs/9.5/static/view-pg-locks.html

check_postgres is available for monitoring database health and reporting unusual conditions. check_postgres integrates with Nagios and MRTG, but can be run standalone too.

# Referenced Material
