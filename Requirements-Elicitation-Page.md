# Requirements Elicitation Page, [Project Related](https://github.com/haydarsinan/SWE573-2021-Fall/projects/1)

## General Information about Project Scope

In the project, the service-sharing application will be developed. 
Details:
* In this app, people can share their abilities, expertise, and any other services.
* They can spend time and earn time as currency in the platform.
* People start with a standard balance for example 5 hour credits to get a service.
* People can add others as a friend.
* In the platform services can be searched with specific filters. People who demand a service send a request to get a service.
* People who give services can admit requests.
* At the end of the service transfer, hours spent during the service will be given as credit to the service provider.
* In the platform, people can create events and attend these events.


## Questions for Requirement Elicitation

## User Scenarios

## Requirements

### 1. User Requirements


##### 1.1 User Characteristics
*Main users of the application will be doctors, medical students, professors, academic staff.*
*They are very familiar (or at least want to be familiar) with Medical Domain.*
*However, their technological background varies from person to person.*

##### 1.2 System's Functionality
*The project aims to provide a system (application) that concerns extracting information from scientific documents in Medical Domain.*
*Scientific documents from the PubMed database shall be able to be searched and tagged depending on significant terms such as the amygdala.*
*Users shall be able to create semantic tags, where articles will be associated with URL from Wikidata.*

##### 1.3 User Interfaces
*Interfaces will be built as a web application. Users will face login, search, document detail, and account pages.*

### 2. System Requirements

##### 2.1 Questions to Understand Requirements Better
- *What kind of words do you need to search?*
- *Which database will be searched?*
- *Do you need to add tags for examining scientific documents?*
- *Which constraints do you have with current examining scientific documents?*
- *Do you need to find specific words in documents in Medical Domain?*
- *Why do you need to search more than one word?*

##### 2.2 Functional Requirements
- *In this app, people can share their abilities, expertise, and any other services.*
- *The application shall make enable users to search services.*
- *The system shall be able to give results for multiple-word terms.*
- *Users shall spend time and earn time as currency in the platform.*
- *The system shall have a login page for each specific user.*
- *The system shall have a search page that includes an input box and a search button.*
- *The system shall take data from users themselves.*
- *People shall start with a standard balance for example 5 hour credits to get a service.*
- *People can add others as a friend.*
- *The users shall be able to see search and activity history.*
- *In the platform services can be searched with specific filters like title or cost.*
- *People who demand a service shall send a request to get a service.*
- *People who give services can admit requests.*
- *At the end of the service transfer, hours spent during the service shall be given as credit to the service provider.*
- *In the platform, people can create events and attend these events.*

##### 2.3 Non-Functional Requirements
- *The application shall need a disc space of less than 10 GB.*
- *The response time for a search shall be less than 3 seconds.*
- *The application shall be available on the cloud for the 7/24 service.*