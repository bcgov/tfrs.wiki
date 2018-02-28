# Database Maintenance
## Routine Vacumming
The autovacuum daemon and manual Vacumming
The autovacuum daemon, if enabled, will automatically issue ANALYZE commands whenever the content of a table has changed sufficiently
/var/lib/pgsql/data/userdata/postgresql.conf
Vacuum maintains a visibility map for each table to keep track of which pages contain only tuples that are known to be visible to all active transactions 
Preventing Transaction ID Wraparound Failures
VACUUM: standard VACUUM and VACUUM FULL
VACUUM FULL can reclaim more disk space but runs much more slowly, requires exclusive lock on the table it is working on
standard form of VACUUM can run in parallel with production database operations

## Routine Reindexing
## Log File Maintenance

# Backup and Restore
## SQL Dump -- preferred
pg_dump tfrs > outfile
psql --set ON_ERROR_STOP=on --single-transaction tfrs < infile

## File System Level Backup 
run rsync while database is running
run rsync --checksum after database is shut down, --checksum can only copy the changed files so that can reduce the database down time.

pg_basebackup tool to create a base backup

## Continuous Archiving and Point-in-Time Recovery (PITR)
PostgreSQL maintains a write ahead log (WAL) in the pg_xlog/ subdirectory of the cluster's data directory. The log records every change made to the database's data files. This log exists primarily for crash-safety purposes: if the system crashes, the database can be restored to consistency by "replaying" the log entries made since the last checkpoint.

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
