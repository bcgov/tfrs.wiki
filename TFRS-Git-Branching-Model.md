# TFRS Git Branching Model  

## Description  
The documentation introduces the Git branching model used by TFRS team to manage the development code.  

## Git Branching 
* Master Branch
    - Master branch is deployed on test and prod. It will NOT be deployed on dev.
    - Master branch accepts PRs from release branches. The changes in the PR should be merged to develop branches after they are deployed on prod.
    - Master branch accepts PRs from develop branch when a new release ready to deploy on test and prod. Right after the merge, the new release branch needs to be created from develop branch in order to track the release.
* Develop Branch
    - Develop branch is deployed on dev only.
    - All feature branches are from develop branch and end with it after being merged to develop. 
    - The code changes on develop branch need to be merged to master when a new release is ready to deploy on test and prod. Right after the merge, the new release branch needs to be created from develop branch. 
    - Full set of tests will run against develop branch on dev
* Release Branch
    - Release branch is created from develop branch when the release is ready to be deployed on test for client testing and further to be deploy on prod
    - Release branch is NOT deployed at any environments. It holds the release code only.
    - After the release branch is created, all defect fixes for the release will be committed to it. Meanwhile, the features belong to next release can start to be merged to develop branch.
    - The defect fixes on the release branch need to be merged to master branch in order to deploy on test and prod. Once the fixes are on prod, they need to be merged to develop branch in order to bring them forward otherwise the changes will be lost.
    - Release branch is long lived branch in order to keep the history.
    - Only release branch is allowed to merge to master.
* Feature Branch  
    - Each developer creates the feature branch from develop branch when start to work on a new functionality.  
    - Feature branch is short lived branch. Once the feature is developed, tested and merged to develop branch, it should be removed from Git repository.
    - Unit test should always run on feature branch on developer's local environment before being merged to develop.
    - Before merging to develop, code review should have been conducted.

## Release Naming Conversion (TBD)
* May refer to https://www.drupal.org/node/1015226  

## Release v0.1.0
    - Develop branch is merged to master at Apr 17, 2018
    - Release v0.1.0 is branched from develop at same time
    - Develop branch is deployed on dev before merging to master and passed the test
    - Master branch is deployed on test and prod after the merging
    - All defect fixes for the release will be based on the release branch
    - The defect fixes on release branch will be merged to master and deployed on test and further prod. Once they are on prod, a PR needs to be raised to merge them to develop in order to carry the changes forward.
    - The features belong to next release can be merged to develop branch after the release v0.1.0 branch created
    - Release branches are long lived branches and kept for release history


