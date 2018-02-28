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


# Database Performance Monitoring
check_postgres is available for monitoring database health and reporting unusual conditions. check_postgres integrates with Nagios and MRTG, but can be run standalone too.

