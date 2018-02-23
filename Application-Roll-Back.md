After application goes live production. A back out plan should be in place in case of new deployment failed for any reason and application should be restored to previous release.

## Openshift Platform deployment strategy
* Rolling Strategy
* Recreate Strategy

##Things to consider
* N-1 Compatibility
* Release/Feature flag
* Graceful Termination
* A/B Deployment
* Maintenance page
* blue-green deployment strategy:  implement more complex checks of the application (such as sending real user workloads to the new instance),

When to Use a Rolling and Recreate Deployment. Referenced from https://docs.openshift.com/container-platform/3.6/dev_guide/deployments/deployment_strategies.htm
Rolling Deployment . 
* When you want to take no downtime during an application update.  
* When your application supports having old code and new code running at the same time.  

Recreate Deployment
* When you must run migrations or other data transformations before your new code starts.
* When you do not support having new and old versions of your application code running at the same time.
* When you want to use a RWO volume, which is not supported being shared between multiple replicas.

Database backup before applying new deployment

## Blue/Green Deployment
* Need new release can work with old release at same time.
* Existing and running deployment config is green(on v1 image) 
* Green Service uses the pods created by green config
* Existing route is using existing green service
* Create the blue deployment config uses v2 image
* Create Blue Service to use blue deployment config
* Fully test blue service before switch the route to use Blue service.
* Switch the route to use Blue service.
* Stop the green pods and delete the Green deployment config

##A/B Deployment
* Need new release can work with old release at same time.
* Existing and running deployment config is A(on v1 image) 
* Existing A Service uses the pods created by A config
* Existing route is using existing A service
* Create the B deployment config uses v2 image
* Create B Service to use blue deployment config
* Fully test B version through B service
* Add the B service to exiting Route to let the route use both service A and B.
* Update the route apply weight 90 on service A and weight 10 on service B so that the traffics can be split accordingly among A and B.
* Watch the B version to make sure it works as expected. Then update the weight to service B to 100 and lower the weight of service A to 0.
* Finally remove service A from route and shutdown A pods.

One Route can use 2 services, one service uses pods of current running version which is A version, the other service uses pods of new release which is B version. Give weights on the two services.

