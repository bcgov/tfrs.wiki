> page owner: [[TFRS DevOps Specialist]]  

## Description  
The documentation introduces the Git branching model used by TFRS team to manage development and deployment.  

## Git Branching 
* Master Branch
    - Master branch is the place to store changes from develop and release branch
    - Master branch is NOT going to deploy on any environment
    - Master branch is rebased on top of release branch in order to bring the changes in release branch in. This is done once the commits(on release branch) are deployed on Prod.
    - Master branch accepts PR to merge from developer. The way to confirm the merge is just Confirm and Merge on Pull Request.
``` 
The followings are deprecated    
    - Master branch is deployed on test and prod. It is never be deployed on dev.
    - Master branch accepts PRs from release branches. The changes in the PR should be merged to develop branches after they are deployed on prod.
    - Master branch accepts PRs from develop branch when a new release ready to deploy on test and prod. Right after the merge, the new release branch needs to be created from develop branch in order to track the release.
```
* Develop Branch
    - Develop branch is deployed on dev only. 
    - Develop branch is merged to master and gets recreated after each sprint planning
    - Full set of tests will run against develop branch on dev
``` 
The followings are deprecated   
    - All feature branches are from develop branch and ends after being merged to develop. 
    - The code changes on develop branch need to be merged to master when a new release is ready to deploy on test and prod. Right after the merge, the new release branch needs to be created from develop branch. 
```
* Release Branch
    - Release branch is created from master branch when the release is ready to be deployed on test for client testing and further to be deploy on prod
    - Release branch is deployed at test and prod environment
    - After the release branch is created, all defect fixes for the release will be committed to it. Meanwhile, the features belong to next release can start to be merged to develop branch.
``` 
The followings are deprecated  
    - Release branch is created from develop branch when the release is ready to be deployed on test for client testing and further to be deploy on prod
    - Release branch is NOT deployed at any environment. It holds the release code only.
    - After the release branch is created, all defect fixes for the release will be committed to it. Meanwhile, the features belong to next release can start to be merged to develop branch.
    - The defect fixes on the release branch need to be merged to master branch in order to deploy on test and prod. Once the fixes are on prod, they need to be merged to develop branch in order to bring them forward otherwise the changes will be lost.
    - Release branch is long lived branch in order to keep the history.
```
* Feature Branch  
    - Each developer creates the feature branch from develop branch when start to work on a new functionality.  
    - Feature branch is short lived branch. Once the feature is developed, tested and merged to develop branch, it should be removed from Git repository.
    - Unit test should always run on feature branch on developer's local environment before being merged to develop.
    - Before merging to develop, code review should have been conducted.

## How to deploy hostfix to prod, ex. v1.0.0-hotfix
* Create v1.0.0-hotfix from tag v1.0.0. Master is already on v1.0.2 release
* Create client-prod-angular-app-build, client-prod, tfrs-prod, prod-client-pipeline and prod-tfrs-pipeline in OpenShift mem-tfrs-tools project
* Create backend/Jenkinsfile-prod and frontend /Jenkinsfile-prod
* Re-use image stream client-angular-app, client and tfrs
* Backup database
* Consolidate the releases from v0.3.1.12 to v1.0.0
* Deploy v1.0.0-hotfix to prod through the two new pipelines
    * remove autoscaler for client, bring down client pods to zero
    * kick off prod-tfrs-pipeline
    * apply consolidated scripts
    * kick off prod-client-pipeline
    * start client pods
    * add autoscaler for client back
* After application is deployed on prod, rebase master on v1.0.0-hotfix.

## Release v0.1.0
* Develop branch is merged to master at Apr 17, 2018
* Release v0.1.0 is branched from develop at same time

## Release v0.2.0
* Compare release-v0.1.0 with master, they should NOT have any differences
* Create release-v0.2.0 branch from develop 
* freeze the release-v0.1.0 branch by creating tag freeze-v0.1.0
* Tag master to keep a backup
```
git tag -a -m "Backup tag before merge release-v0.2.0 to master" master-final-v0.1.0  
git push origin master-final-v0.1.0
```    
* Create pull request from release-v0.2.0 to merge it to master
* Create data dump for test database before deploying on test
* Create data dump for prod database before deploying on prod
* kick off master pipelines to deploy on test
* kick off master pipelines to deploy on prod after product owner confirms
* remove release v0.1.0 branch
    
## Release v0.3.0
* Pull request to merge commits in developers' repo to develop branch. Use GitHub Squash Commit to confirm the merge and the new commit comment uses the pull request name, also could include other info in the details of the comment.
* Pull request to merge develop to master. Do NOT use squash commit to merge, just normal merge. This way Git can bring all commits from develop to master to keep a history.
* For defect fixes on release branch, pull request to bring them into release branch. The way to approve is squash commit. Meanwhile same changes need to be brought into develop branch. Use another pull request and use squash commit to approve it.
* Pull request to bring changes in release to master, the way to approve the PR is Rebase Merge.


## Each Sprint
* Before sprint review, merge all changes to develop branch
* After sprint review, recreate develop branch from master.
* Whenever changes committed to release branch. Rebase master on release branch right away.


## Release Tracking Documentation
* https://github.com/bcgov/tfrs-docs/tree/master/release-tracking

## Referenced Material
* http://nvie.com/posts/a-successful-git-branching-model/

