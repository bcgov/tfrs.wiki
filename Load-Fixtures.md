> page owner: [[TFRS DevOps Specialist]]  

## Verifications before running dataload
* Verify if need to scale down the tfrs pod
* Verify if need to turn off archive mode on Postgresql
* Verify if need to run tfrs pipeline to checkout new code
## On postgres
```
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```
## On the server
```
$ python manage.py migrate
```
## Dataloads

### Load 1: core fixtures
```
$ python manage.py loaddata credit_trade_statuses \
credit_trade_types \
organization_actions_types \
organization_government \
organization_statuses \
organization_types \
organization_fuel_suppliers \
organization_balance_gov \
credittradezeroreason \
compliance_periods 
$ python manage.py loaddata organization_vancouver_island_propane_services
$ python manage.py loaddata permissions \
roles_permissions
```

### Load 2: our tfrs users fixtures 
Note: upload the test_tfrs_users.json to the server pod under .../api/fixtures folder, the file only contains tfrs users and it isn't in Git repo  
```
$ python manage.py loaddata test_tfrs_users
$ python manage.py loaddata users_roles
```

### Load 3: test bceid fixtures 
```
$ python manage.py loaddata test_organization_for_basic_bceid
$ python manage.py loaddata test_users_basic_bceid
```

### Load 4: test data fixtures
```
$ python manage.py loaddata test_credit_trades \
test_organization_balances
```

### Load 5: test users fixtures
Note: the pk is set to null in test_users.json, so the id fields will be added automatically by incremental order
```
$ python manage.py loaddata test_users
```

## Dev
Run Load 1, 2, 3, 4 and 5

## Test
Run Load 1, 2 and 3 only

## Prod
Run Load 1 and 2 only
