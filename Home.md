# TFRS Project Documentation
## Description
TFRS is a web application being built to support the [Low Carbon Fuels Program](https://bcdevexchange.org/programs/pro-low-carbon-fuels). Please see the [[product features|Features]] page for the product roadmap.

## What is the TFRS Project producing?
* A [Credit Transfer App - Dev](http://dev.lowcarbonfuels.gov.bc.ca/) is being built (https://dev.lowcarbonfuels.gov.bc.ca/) to host the products of this Low Carbon Fuels program.
     - [[Business Scenarios]]
     - Enabling Functionality (Business)
     - Enabling Solutions (Technology)
     - Consumers (Users)
* The product is tracking the tasks and issues currently using the tool [Trello](https://trello.com/b/O9L8CXes/transportation-fuels-reporting-system):  This contains the backlog of User Stories for the Product and the activity associated with their completion
* Mockups or Wireframes that have been produced can be viewed here:
     - V1 (https://cloudcompass.mybalsamiq.com/projects/tfrs/grid)
     - [V2](https://github.com/bcgov/tfrs/blob/brian-22-Wireframes/mockups/Wireframe/TFRS%20-%20Wireframe%20-%20CreditTransfers%20-%20v2.xlsx.pdf)
* As part of this project the team is contributing to the development of a DevOps deployment pipeline as well as an [Agile Software Development Life-Cycle](https://github.com/bcgov/agile-sdlc/wiki) approach that works for BC Government scrum teams.

## How can I collaborate with the TFRS Team?
* [TFRS Slack Channel](https://devopspathfinder.slack.com/messages/C4J9ST4F3/team/)
* [[Team Members]]

## Information for the Development Team:
* GitHub Readme: [(README.md)](https://github.com/bcgov/tfrs/blob/master/README.md)
* Import the [YAML API Specification](https://raw.githubusercontent.com/bcgov/tfrs/master/APISpec/TFRSswagger.yaml) Using the [Online Swagger Editor](http://editor.swagger.io/#) to View and Test the API
* [OpenShift Console](https://console.pathfinder.gov.bc.ca:8443/console/) (Permission Required, need to be in the BCGOV and BCDevOps github organizations.  You can request access through [slack](https://devopspathfinder.slack.com/messages/C42F5AW6S/details/))
* Wireframes:
    * [store UX testing prototypes here](https://github.com/bcgov/tfrs/tree/master/mockups)
    * [use https://bcgov.github.io/tfrs/mockups/ to view them publicly](https://bcgov.github.io/tfrs/mockups/Master.html)
    * [Mockups - Balsamiq Wireframes](https://cloudcompass.mybalsamiq.com/projects/tfrs/grid)
    * [Mockups - Balsamiq Source versions](https://spc-mem.gov.bc.ca/TFRS/DevOps/Forms/AllItems.aspx?RootFolder=%2FTFRS%2FDevOps%2Fwireframe%20archive%2FBalsamiq%20source%2Fv1&FolderCTID=0x012000C20577DB18BB114984D5A3F0BC0C65A8&View={64AE2AE5-592C-4EB0-B7B8-BCDA7315B6FB})
* [Specifications for Testing](https://github.com/bcgov/tfrs/tree/master/specifications): Behaviour Driven Design
* [TFRS-Dev Browsable API](http://dev.lowcarbonfuels.gov.bc.ca/api/) allows for users to manual interact with the system through this human friendly html output.
* [Application Health Check](http://dev.lowcarbonfuels.gov.bc.ca/health/)
* Documentation for the [[DevOps Pipeline]] as implemented by the TFRS project
* Sharepoint site: https://spc-mem.gov.bc.ca/tfrs/SitePages/Home.aspx
* [[Overview of Testing]]

## Future Work
* [Code Quality Scan Dashboard](#) - Here is an example: https://sonarqube.com/dashboard?id=GW_MOTI_SCHOOLBUS
* [Testing Coverage Report](#) - This will give a report on the degree to which our application code has been tested and allow us to drill down to the lines of code that are not tested, so we can write tests for them and continually improve the code quality
* [Application Vulnerabilities Report](#) 
* automated redeployment of the schema spy