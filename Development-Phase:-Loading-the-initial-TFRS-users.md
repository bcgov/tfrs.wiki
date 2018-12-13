> page owner: [[TFRS Developer]]  

# Load the initial TFRS users

Loading the initial TFRS users can be done using a fixtures file. However, it lists the current team members of the TFRS team and their usernames, which may not be appropriate to release publicly. An easy way to do this is to have the developer keep the file in their local disk & copy it over to the OpenShift pod.

**DO NOT** DO THIS ON A LIVE SITE

This is meant to be used only when you don't have live data in your system yet

```
# NOTE: If there are existing users, delete them
oc rsh postgresql-4-j9bbd
psql tfrs

tfrs=# select * from "user"; 
(40 rows)
tfrs=# delete from "user";
DELETE 40
tfrs=# \q

$ exit
```

Copy the file & load it
```
# First, copy the files over to the pod

$ oc rsync initial_data tfrs-251-x5dbc:/opt/app-root/src/

# RSH into the pod

$ oc rsh tfrs-251-x5dbc
$ mv initial_data/test_tfrs_users.json api/fixtures/

$ python manage.py loaddata test_tfrs_users

# If you wish to load the test users too:
$ python manage.py loaddata test_users

```