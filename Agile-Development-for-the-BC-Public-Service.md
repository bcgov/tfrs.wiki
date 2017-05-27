**_\[DRAFT\]_**
_A Guided Approach for DevOps Teams_

# Purpose
This guide intends to provide the following functionality:  

|**Function**|**Description**|
| --- | --- |  
|_Project Context_|Give context to your development team for how you are implementing agile for your project|    
|_Toolkit_|There are tools that can be used to produce better project outcomes. Learning how, when, where and why to use them will help your team mature and be successful.|
||Find advice on where in the development of your product you may benefit from the use of a methodology|
||Identify the purposes for using the various activities in a methodology and what you can achieve or produce from it|
||Visualize the link between methodologies and the various phases of the agile development life cycle|
||Match method operations to desired outcomes|
|_Process_|While there is value in being able to do things in any order your team may want to do them in, certain steps if done first will help inform the team and establish guiding facts that future efforts will benefit from. |
||Describe the sequence of activities in agile product development |
||Suggest templates, tools, processes, and standards that can support the production of valuable working code|
||Demonstrate the alignment of various artefacts to the outcome required by the project|

## Behavioural Changes
This guide should support your efforts to:
* Improve the maturity of your team in the discipline of Agile, Scrum and Continuous Service Improvement
* Speed up the time for on-boarding new team members
* Increase the level of discipline in adherence to Scrum
* Make transparency the roadmap for implementing Agile Development projects

### Maturity Framework
|Level|3 Advanced|2 Mature|1 Evolving|0 Basic|-1 :( |
|---|---|---|---|---|---|
|Backlog||||||
|User Focus||||||
|Transparency||||||
|Inspection||||||
|Adaptation||||||
|Culture||||||
|DevOps||||||
|Planning||||||
|Review||||||
|Lean||||||

# Concept Phase: Pre-Project Planning
## Define Business Opportunity
### Service Design
Purpose: to conduct research with users about their services
**Artefacts:** 
The follow artefacts can be used to assist you in achieving the purpose of this activity
> Research Plan
> Business Design Canvas,  
> User Personas,  
> Value Proposition Canvas,  
> Journey Map (_evaluation of a process_)

### Conduct a Lean project
Purpose: <tbd>
**Artefacts:**
> [Value Stream Map](https://en.wikipedia.org/wiki/Value_stream_mapping),  
> [5S Plan](https://en.wikipedia.org/wiki/5S_(methodology)),  
> Continuous Improvement Target,   
> Metrics for measuring success  

### Behavioural Insights
Purpose: <tbd>  
**Artefacts:**
> Empirical evidence for change

## Solution Ideation
Purpose: <tbd>  
**Artefacts:**
> Options   
> Paper Prototype Design with users   
> Iterate the Prototype and create a Backlog of User Stories   
> Feasibility  

# Inception / Warm Up Phase: Project Initiation
## Project Sponsorship
Purpose: <tbd>  
- Garnering Project Support  
- Project Funding  
- Start Building the Team    

## Agile DevOps Processes and Tools
Purpose: <tbd>  
**Artefacts:**
- Establish Team Collaboration channels (e.g. Slack channel on https://devopspathfinder.gov.bc.ca)
- Set up Documentation Repository (e.g. Public: Github Wiki on your code repository, Private: Confluence, SharePoint)  
> Project Principles  
> Project Roadmap  

## Determine the initial architecture
Purpose: <tbd>  
**Artefacts:**
> Architecture Strategy  

## DevOps Tool-chain (Prepare a Development Environment)
Purpose: <tbd>  
### Configure Deployment Pipeline Features
| Feature | Notes |
| --- | --- | 
| Merging Pull Requests | a github webhook notifies jenkins of a commit |
| Code Compilation | oc build is called by jenkins |
| Integration Tests | written in python, see tests.py |
| Deployment | oc deply called after the built image is tagged|
| Functional Tests | each test scenario template will be run, each having many test permutations |
| Code Testing Coverage Report | will show what lines of code the tests are activating |
| Code Complexity Analysis | an assessment of the code |
| Code Security Scan | displays bugs and errors to be adressed |
| Data Model Inspection | shows reports of the tables, columns, relationships, constraints |

#### Deployment Pipeline Tools
| Tool | Purpose and Usage |
| --- | --- |
| Jira or Trello | Manage Product Backlog and Task completion status |
| Github, Git or Stash, Bitbucket | Manage Source Code, documentation of code changes |
| Jenkins | Control the pipeline flow |
| NavUnit | Functional Testing |
| Gradlew or Maven | Builds the software |
| Sonarqube | Scans code for various testing purposes like test coverage, code complexity or code quality |
| Schema Spy | Graphical inspection of the physical database as implemented |

## Estimate
Purpose: <tbd>  
**Artefacts:**
> Backlog of User Stories with story points  
> An initial range estimate of team velocity     
> Burn down chart using the gross and net velocity to give a date range
> Time, Budget and Scope report capability

# Construction Iterations
## Requirements, Design, Development and Testing
Purpose: <tbd>  
**Artefacts:**
> Low Fidelity Mockups for rapid user feedback and design,  
> High Fidelity Mockups to clarify the Definition of Done for a feature,  
> Description of the Data, logical data model,  
> Data Model Development (Spreadsheet for logical model),  
> Behavior Driven Development (BDD) Scenarios, (Tests)  
> Automated Code Generation (CRUD operations for all data objects, API to calls on the CRUD operations, Physical Database Models),  
> Custom API Specification & System Functions development,  
> Integration Tests,  
> Functional BDD tests  


Reference Materials: 
1. http://www.scaledagileframework.com/
2. http://www.ambysoft.com/essays/agileLifecycle.html
3. [[Agile-Resources]]
