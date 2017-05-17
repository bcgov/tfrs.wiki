# Feature Availability
| **Feature** | **Status** | **Release** | **Scheduled** |
| --- | --- | --- | --- |
| **Finalize front end and Scope of Project** |||
| Credit Transfer User Interface Demo v0.2 | In Progress | Prototype | May 2017 |
| Developer Tools for Bulk Loading of Test Data | In Progress | Prototype | May 2017 |
| Creating Test Data and Help Text | In Progress | Prototype | May 2017 |
| **Regenerate Back-End Code and API, plus code refactoring** |||
| REST API v0.2 | In Progress | Prototype | May 2017 |
| Credit Transfer Database v0.2 | In Progress | Prototype | May 2017 |
||||  
| **User Management and Roles** |||
| enable Siteminder login through dev.lowcarbonfuels.gov.bc.ca | In Progress | Prototype | May 2017 |
| User authentication and authorization (local) | Planned | Alpha | June 2017 |
| Manage the user accounts | Planned | Alpha| June 2017 |
| BCeID User (Fuel Supplier) can add Contacts | Planned | Alpha | July 2017 |
| Verify Company and Address through NRS Client Service API | Planned | Alpha | Aug 2017 |
| Implement Authorization (WebADE) | Planned | Alpha | Aug 2017 |
||||
| **Credit Transactions** |||
| Government user can add validated or awarded credits | Planned | Alpha| July 2017 |  
| View Fuel Supplier and Government User Dashboard  | Planned | Alpha| July 2017 |  
| Fuel Supplier can propose, cancel, authorize or reject a credit transfer  | Planned | Alpha| July 2017 |  
| Government Director can approve or reject an authorized transfer | Planned | Alpha| July 2017 |
||||
| **Subscription and Notifications for Transactions and Offers** |||
| All users can subscribe to an receive notifications | Planned | Alpha| August 2017 |
| Fuel Supplier can post an advertisement for a desired transfer | Planned | Alpha| August 2017 |
| Fuel Suppliers can browse credit transfer offers/ads | Planned | Alpha| August 2017 |
||||
| **COMPLETED** |||
| See Prototype User Interface through http://dev.lowcarbonfuels.gov.bc.ca | Complete | Prototype | May 2017 |
| REST API v0.1 | Complete | Prototype | April 2017 |
| Credit Transfer Database v0.1 | Complete | Prototype | April 2017 |
| Automated Deployment Pipeline | Complete | Prototype | April 2017 |
| Automated Integration Testing | Complete | Prototype | April 2017 |
| Credit Transfer User Interface Demo v0.1 | Complete | Prototype | April 2017 |
| Developer Tools for Automated Django Code Generation | Complete | Prototype | April 2017 |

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