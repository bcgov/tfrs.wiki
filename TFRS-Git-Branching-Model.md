# TFRS Git Branching Model  

## Description  
The documentation introduces the Git branching model used by TFRS team to manage the development code.  

## Git Branching 
* Feature Branch  
    - Each developer creates the feature branch from develop branch when starts to work on a new functionality.  
    - Feature branch is short lived branch. Once the feature is developed, tested and merged to master, it should be removed from Git repository
    - Unit test should be always to run on feature branch before raised the pull request to merge to master.
    - Before pull request is merged to develop, code review should have been done.
* Develop Branch
    - All feature branches are from develop branch and end with it. 
    - The code changes on develop branch need to be merged to master when reach a milestone.
    - Full set of tests will run against develop branch on develop pipeline
    - develop branch is deployed on dev
* Master branch  
    - Develop branch is merged to master branch periodically. TFRS master pipeline operations are based on the master branch.  
    - master branch is deployed on test and prod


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


