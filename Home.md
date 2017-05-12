## What is TFRS?
* BC Dev Exchange page: [Low Carbon Fuels Program](https://bcdevexchange.org/programs/pro-low-carbon-fuels)
* [[Product Features|Features]] (wiki page)

## What is the TFRS Project producing?
* [Credit Transfer App - Dev](http://tfrs-mem-tfrs-dev.pathfinder.gov.bc.ca/): pathfinder.gov.bc.ca is the default URL provided by OpenShift for the TFRS app that we deploy from our MEM-TFRS Project Environment for DEV. There is a similar pattern for TEST and PROD. However when the requested application URL is created, we will use that instead. (https://lowcarbonfuels.gov.bc.ca/)
* [TFRS Trello Board](https://trello.com/b/O9L8CXes/transportation-fuels-reporting-system):  Contains the backlog of User Stories for the Product and the activity associated with their completion
* [Mockups Wireframes](https://bcgov.github.io/tfrs/mockups/)
* Contributing to the development of an [[Agile Development Life-Cycle Standard]]


## How can I collaborate with the TFRS Team?
* [TFRS Slack Channel](https://devopspathfinder.slack.com/messages/C4J9ST4F3/team/)
* [[Team Members]]

## Information for the Development Team:
* GitHub Readme: [(README.md)](https://github.com/bcgov/tfrs/blob/master/README.md)
* Import the [YAML API Specification](https://raw.githubusercontent.com/bcgov/tfrs/master/tfrs/APISpec/TFRSswagger.yaml) Using the [Online Swagger Editor](http://editor.swagger.io/#) to View and Test the API
* [OpenShift Console](https://console.pathfinder.gov.bc.ca:8443/console/) (Permission Required, need to be in the BCGOV and BCDevOps github organizations.  You can request access through [slack](https://devopspathfinder.slack.com/messages/C42F5AW6S/details/))
* [Mockups Code](https://github.com/bcgov/tfrs/tree/master/mockups)
* [Specifications for Testing](https://github.com/bcgov/tfrs/tree/master/specifications): Behaviour Driven Design
* [TFRS-Dev Browsable API](http://tfrs-mem-tfrs-dev.pathfinder.gov.bc.ca/api/) allows for users to manual interact with the system through this human friendly html output.
* [Application Health Check](http://tfrs-mem-tfrs-dev.pathfinder.gov.bc.ca/health/)
* Documentation for the [[DevOps ToolChain]] as implemented by the TFRS project

## Future Work
* [Code Quality Scan Dashboard](#) - Here is an example: https://sonarqube.com/dashboard?id=GW_MOTI_SCHOOLBUS
* [Testing Coverage Report](#) - This will give a report on the degree to which our application code has been tested and allow us to drill down to the lines of code that are not tested, so we can write tests for them and continually improve the code quality
* [Application Vulnerabilities Report](#) 