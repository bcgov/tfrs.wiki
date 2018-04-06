**Veirfy if need to scale down the tfrs pod**

**Veirfy if need to turn off archive mode on Postgresql**

**Veirfy if need to run tfrs pipeline to checkout new code**

**On postgres**

```
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```

**On the server**

```
$ python manage.py migrate
```

**Load 1: core fixtures**

```
$ python manage.py loaddata credit_trade_statuses credit_trade_types organization_actions_types organization_government organization_statuses organization_types organization_fuel_suppliers
```

**Load 2: test data fixtures**

```
$ python manage.py loaddata organization_balance_gov test_credit_trades test_organization_balances
```

**Load 3: our tfrs users fixtures**   
upload the test_tfrs_users.json to the server pod under .../api/fixtures folder, the file only contains tfrs users  

```
$ python manage.py loaddata test_tfrs_users
```

**Load 4: test users fixtures**  
Note: the pk is set to null, so the id fields will be added automatically by incremental order
```
$ python manage.py loaddata test_users
```

