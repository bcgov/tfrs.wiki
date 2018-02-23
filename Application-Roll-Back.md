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
