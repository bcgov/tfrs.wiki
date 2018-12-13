> page owner: [[TFRS-DevOps-Specialist]]  

### What is SchemaSpy  
[SchemaSpy](http://schemaspy.sourceforge.net) is a tool to explore database schema. It can connect to database and generate html pages and diagrams to reflect the structure of the database.
### How SchemaSpy is integrated with TFRS  
SchemaSpy is part of TFRS pipeline, once the application is deployed successfully. The SchemaSpy instances will be redeployed to connect to TFRS database and recreate the htmls pages and diagrams in order to show the most up-to-date database structure.
### The SchemaSpy URLs for TFRS  
#### Dev  
* [TFRS DEV public Schema](https://schema-spy-public-mem-tfrs-dev.pathfinder.gov.bc.ca)  
* [TFRS DEV tfrs-audit Schema](https://schema-spy-audit-mem-tfrs-dev.pathfinder.gov.bc.ca)  
#### Test  
* [TFRS TEST public Schema](https://schema-spy-public-mem-tfrs-test.pathfinder.gov.bc.ca)  
* [TFRS TEST tfrs-audit Schema](https://schema-spy-audit-mem-tfrs-test.pathfinder.gov.bc.ca)  
#### Prod
* [TFRS PROD public Schema](https://schema-spy-public-mem-tfrs-prod.pathfinder.gov.bc.ca)
* [TFRS PROD tfrs-audit Schema](https://schema-spy-audit-mem-tfrs-prod.pathfinder.gov.bc.ca)

## Database Comments  
Django Rest Framework has no way to insert comments into the postgresql database. To overcome this our team built an extension to the DRF.  
https://github.com/bcgov/ldf_drf_db_comments   
This module is built in support of the [Living Documentation Framework](https://github.com/bcgov/agile-sdlc/wiki/living-documentation)