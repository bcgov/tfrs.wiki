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
* Master branch  
    - Develop branch is merged to master branch periodically. TFRS master pipeline operations are based on the master branch.  


## Release Naming Conversion (TBD)
* May refer to https://www.drupal.org/node/1015226  

## Future Consideration
* Release Branch
    - Release branch is created from master when the project is basically ready to release.
    - The goal of having release branch is to allow developers continue to develop their features and still able to merge to master.
    - A new pipeline is created to checkout/build/deploy to test and prod environment. Bug fixes on release branch need to be merged to master once release branched is published to prod officially.
    - Release branches are long lived branches and kept for release history

TFRS project is still at early development stage. If need to use release branch is still under discussion.


