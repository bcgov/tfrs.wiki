> page owner: [[TFRS DevOps Specialist]]  

# Products Used
[BBD Stack](https://github.com/BCDevOps/BDDStack)  
[SonarQube](http://sonarqube-tfrs-tools.pathfinder.gov.bc.ca/)  
[BootLint](https://github.com/twbs/bootlint#in-the-browser)  
[AChecker](https://achecker.ca/checker/index.php): A tool recommended on the [BC Government Accessibility](https://www2.gov.bc.ca/gov/content/home/accessibility) page  

# Implementation
## SonarQube 
Administration --> system --> Update Center  
_Installed Plugins_ ( ...over and above the defaults)  
* CSS / SCSS / Less
* Web

## BDD Stack
https://github.com/BCDevOps/BBDStack/Wiki  
_Build out:_  
* Page Definitions
* Test Specification for each Gerkin as Classes extending the GebReportingSpec
     * FlowSpecs
     * Login
     * Credit Transfer Status Changes
     * Credit Balance Updates
     * Credit Transfer History Records
