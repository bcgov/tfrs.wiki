# TFRS Project Documentation  
> page owner: [[tfrs scrum master]]  

## Description
TFRS is a web application being built to support the [Low Carbon Fuels Program](https://bcdevexchange.org/programs/pro-low-carbon-fuels). 

## What is the TFRS Project producing?
* A [Credit Transfer App - Dev](https://dev-lowcarbonfuels.pathfinder.gov.bc.ca/) is being built (https://dev-lowcarbonfuels.pathfinder.gov.bc.ca/) to host the products of this Low Carbon Fuels program.
     - [[Business Scenarios]]
     - Enabling Functionality (Business)
          - Planned: 
            Please see the [[product features|Features]] page for the product roadmap
          - Released: 
            All releases are described in the [Github Releases](https://github.com/bcgov/tfrs/releases)
     - Enabling Solutions (Technology)
          - [[Application-Deployment-Strategy-and-Roll-Back-Method]]
          - [[Authentication-and-Authorization]]
          - [[Self-Signed-Certificate]]
          - [[Create-staging-database]]
          - [[DevOps-Pipeline]]
          - [[Load-Fixtures]]
          - [[OpenShift-projects-backup-and-restore]]
          - [[Overview-of-Testing]]
          - [[Postgresql-Database-Backup-Restore-and-Issue-Fix]]
          - [[TFRS-Git-Branching-Model]] 
          - [[TFRS-Public-URLs-Routes-and-Services]]
     - Consumers (Users)
* The TFRS product is tracking its tasks and issues using the tool [Trello](https://trello.com/b/O9L8CXes/transportation-fuels-reporting-system):  This contains the backlog of User Stories for the Product and the activity associated with their completion
* As part of this project the team is contributing to the development of a DevOps deployment pipeline as well as an [Agile Software Development Life-Cycle](https://github.com/bcgov/agile-sdlc/wiki) approach that works for BC Government scrum teams.

## How can I collaborate with the TFRS Team?
* [TFRS Slack Channel](https://devopspathfinder.slack.com/messages/C4J9ST4F3/team/)
* [[Team Members|All-Team-Members]]

## Information for the Development Team:
* GitHub Readme: [(README.md)](https://github.com/bcgov/tfrs/blob/master/README.md)
* Import the [YAML API Specification](https://raw.githubusercontent.com/bcgov/tfrs/master/APISpec/TFRSswagger.yaml) Using the [Online Swagger Editor](http://editor.swagger.io/#) to View and Test the API
* [OpenShift Console](https://console.pathfinder.gov.bc.ca:8443/console/) (Permission Required, need to be in the BCGOV and BCDevOps github organizations.  You can request access through [slack](https://devopspathfinder.slack.com/messages/C42F5AW6S/details/))
* Wireframes:
    * [HTML Mockups directory on Git](https://github.com/bcgov/tfrs-docs/tree/master/docs/mockups)
    * [Mockups - Balsamiq Wireframes on Cloudcompass](https://cloudcompass.mybalsamiq.com/projects/tfrs/grid)
    * [Balsamiq Source versions on Sharepoint](https://spc-mem.gov.bc.ca/TFRS/DevOps). Go to: wireframe archive - Balsamiq source.
    * [V1 PDFs](https://cloudcompass.mybalsamiq.com/projects/tfrs/grid)
    * [V2 PDFs](https://github.com/bcgov/tfrs/blob/brian-22-Wireframes/mockups/Wireframe/TFRS%20-%20Wireframe%20-%20CreditTransfers%20-%20v2.xlsx.pdf)
* [Style Guide](https://bcgov.github.io/tfrs-docs/docs/mockups/Master.html)
* [Specifications for Testing](https://github.com/bcgov/tfrs/tree/master/specifications): Behaviour Driven Design
* [TFRS-Dev Browsable API](http://dev.lowcarbonfuels.gov.bc.ca/api/doc) allows for users to manual interact with the system through this human friendly html output.
* [Application Health Check](https://monitoring-mem-tfrs-prod.pathfinder.gov.bc.ca/nagios3)
* Sharepoint site: https://spc-mem.gov.bc.ca/tfrs/SitePages/Home.aspx
* Product Roadmap: https://realtimeboard.com/app/board/o9J_ky6SyPI=/
* [Sprint Tracking](https://spc-mem.gov.bc.ca/TFRS/DevOps/Roadmap/SprintTracking.xlsx)
* [Code Quality Scan Dashboard](https://sonarqube-mem-tfrs-tools.pathfinder.gov.bc.ca/projects?sort=-analysis_date)
* [Testing Coverage Report](https://sonarqube-mem-tfrs-tools.pathfinder.gov.bc.ca/projects?sort=-analysis_date) - This will give a report on the degree to which our application code has been tested and allow us to drill down to the lines of code that are not tested, so we can write tests for them and continually improve the code quality
* [Application Vulnerabilities Report](https://sonarqube-mem-tfrs-tools.pathfinder.gov.bc.ca/projects?sort=-analysis_date) 
* [Automated redeployment of the schema spy](https://github.com/bcgov/tfrs/wiki/TFRS-Automated-SchemaSpy-Deployment)