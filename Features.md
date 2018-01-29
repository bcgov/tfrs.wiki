# Feature Availability
| **Milestone** | **Features** | **Status** | **Release** | **Scheduled** |
| --- | --- | --- | --- | --- |
| **User Management and Roles** ||||
| |enable Siteminder login through dev.lowcarbonfuels.gov.bc.ca | In Progress | v0.0.3-Alpha | Dec 2017 |
| |User authorization| Planned | v0.0.4-Alpha | Jan 2018 |
|| Manage the user accounts | Planned |MVP| Feb 2018 |
| |BCeID User (Fuel Supplier) can add Contacts | Planned | v0.0.4-Alpha | Jan 2018 |
|| Verify Company and Address through NRS Client Service API | Planned | v1.x | Aug 2018 |
| |Implement Authorization (WebADE) | Planned | v1.x | Aug 2018 |
|||||
| **Credit Transactions** ||||
| |Government user can add validated or awarded credits | In Progress | v0.0.3-alpha| Dec 2017 |  
| |View Fuel Supplier and Government User Dashboard  | Planned | v0.0.4-Alpha| Jan 2018|  
| |Fuel Supplier can create, save, edit, view, propose, accept, rescind or reject a credit transfer  | In Progress | v0.0.3-Alpha| Dec 2017 |  
| |Government Director can approve or reject a transfer | In Progress | v0.0.3-Alpha| Dec 2017 |
|||||
| **Subscription and Notifications for Credit Transfers** ||||
|| All users can subscribe to an receive notifications | Planned | v1.x| Aug 2018|
| |Fuel Supplier can post an advertisement for a desired transfer | Planned | v1.x| Aug 2018 |
|||||
| **COMPLETED** ||||
| **front end prototype and Scope of Project** ||||
| |Credit Transfer User Interface Demo v0.2 |Completed| Prototype | Aug 2017 |
| |Developer Tools for Bulk Loading of Test Data | Completed | Prototype | Aug 2017 |
| |Creating Test Data and Help Text | Completed | Prototype | Aug 2017 |
| **Regenerate Back-End Code and API, plus code refactoring** ||||
| |REST API v0.2 | Completed | Prototype | Aug 2017 |
| |Credit Transfer Database v0.2 | Completed | Prototype | Aug 2017 |
| |See Prototype User Interface through http://dev.lowcarbonfuels.gov.bc.ca | Complete | Prototype | May 2017 |
| |REST API v0.1 | Complete | Prototype | April 2017 |
| |Credit Transfer Database v0.1 | Complete | Prototype | April 2017 |
| |Automated Deployment Pipeline | Complete | Prototype | April 2017 |
| |Automated Integration Testing | Complete | Prototype | April 2017 |
| |Credit Transfer User Interface Demo v0.1 | Complete | Prototype | April 2017 |
| |Developer Tools for Automated Django Code Generation | Complete | Prototype | April 2017 |

# Feature Descriptions
## [[Transactions]] 
> Enables carbon credits transfers between Fuel Suppliers to be proposed, authorized, and approved. Also enables credits to be awarded by the Government to the Fuel Suppliers
## [[Advertisements]]
> Fuel Suppliers can use this features to post an opportunities to buy or sell credits. It would also be possible for government to post opportunities to fuel suppliers to be awarded credits.
## [[Notifications]]
> Permits system users to subscribe to receive email or text messages when the status of a transaction changes
## [[REST API]]
> Provide a means to GET(select existing records), PUSH(create new records), PUT(update records) and DELETE information from the Database. It supports all systems interactions with the Database.
## [[Authorization]]
> Create and manage users, roles, and permissions.  This may include integration with WEBADE.
## [[User Management]]
> Controls the access to the system and provides security for the user credentials. This includes Authentication through Siteminder
## [[Compliance]]
> Collects fuel supply and fuel transfer information and evaluates compliance