# Requirements Elicitation Page, [For That Project](https://github.com/haydarsinan/SWE573-2021-Fall/projects/1)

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

## User Scenarios

#### 1. Scenario 1: The user who is a doctor search for private online lessons for her son.

##### 1.1. User Characteristics and Persona
- Ayşe is a doctor in American Hospital. He is 35 years old female.
- She is very familiar with high school lectures, her son is 17 years old and needs private lessons for math.
- Her technological background is so strong, likes to do research on electronic sources since her university years.
- She uses very different platforms like a conversation with friends.
- She wants to search the term "Private Math Course". 

##### 1.2. Preconditions
1. Ayşe has already logged in to the system.
2. Ayşe has already visited the search page.

##### 1.3. Specific Actions of the Scenario
1. User clicks the text field.
2. The user writes keywords "math private lessons".
3. User clicks the button "Search".
4. User can see search results displayed.

##### 1.4. Acceptance Criteria
1. Search results should be related words searched.
2. Search results should include words together.
3. Search results show details without one more step.
4. Search results should have a link to services provided.

#### 2. Scenario 2: The User who is a university student wants to teach to play guitar.

##### 2.1. User Characteristics and Persona
- Selin is an engineering student at Boğaziçi University. She is 19 years old female.
- She is very familiar with the music.
- Besides, her technological background is so strong, likes to do practice playing guitar.
- She uses different sources for her personal development about playing chess.
- She wants to share her ability to get earn money (time) to get course about how to play chess.". 

##### 2.2. Preconditions
1. Selin has already logged in to the system.
2. Selin has already created a service management page.

##### 2.3. Specific Actions of the Scenario
1. User clicks the "service" text field.
2. The user writes the keywords "playing guitar".
3. User gives details about her service in the text field.
4. The user writes keywords "value".
5. The user writes keywords "name of the service".
6. The user writes keywords "time slots".
7. User clicks the button "Add Service".
8. User can see the new service in the Services List.

##### 2.4. Acceptance Criteria
1. Services of a specific person should be unique.
2. Users should be warned if some text fields are mandatory.
3. Services list should include the new service.

#### 3. Scenario 3: The User who is a retired officer adds an event.

##### 3.1. User Characteristics and Persona
- Ahmet is a retired officer. He is 55 years old male and lives in Alaçatı.
- He is a very social and talented person.
- However, her technological background is not so strong, uses just Facebook and Whatsapp to be social.
- He is searching for more meaningful meetings and events in which people share knowledge and skills with each other.
- He wants to add an event about sailing to a social platform to meet people interested in sailing.

##### 3.2. Preconditions
1. Ahmet has already logged in to the system.
2. Ahmet has already visited the event to create the page.
3. Ahmet has already found the event idea.

##### 3.3. Specific Actions of the Scenario
1. The user clicks the "event create" button.
1. The user writes the keywords "Sailing meeting in Alaçatı".
1. The user writes the keywords "Location", "Time", "Quota" etc.
1. The user clicks the button "Add Event".
1. Users can see the new event in the event list.

##### 3.4. Acceptance Criteria
1. Events should be listed and able to be searched.
2. Users should be warned if required text fields are not written.


## Requirements

### 1. User Requirements


##### 1.1 User Characteristics
*Main users of the application will be developers, artists, teachers, students, shortly service providers, and buyers.*
*They are very familiar (or at least want to be familiar) with Marketplace Domain.*
*However, their technological background varies from person to person.*

##### 1.2 System's Functionality
*The project aims to provide a system (application) that concerns service sharing, buying with time currency, and event management.*

##### 1.3 User Interfaces
*Interfaces will be built as a web application. Users will face login, search, service and event details, and account pages.*

### 2. System Requirements

##### 2.1 Questions to Understand Requirements Better
- *What kind of services do you need to search for?*
- *Which database will be searched?*
- *Do you need to add specific hashtags or categories for services and events?*
- *Which constraints do you have with the current platforms?*
- *Do you need to find specific words or sentences to filter better?*
- *Why do you need to search more than one word?*
- *Is there any relationship between events and services?*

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
- *In the platform services can be searched using GEOLOCATION to order by location in terms of distance to user.*
- *People who demand a service shall send a request to get a service.*
- *People who give services can admit requests.*
- *At the end of the service transfer, hours spent during the service shall be given as credit to the service provider.*
- *In the platform, people can create events and attend these events.*

##### 2.3 Non-Functional Requirements
- *The application shall need a disc space of less than 10 GB.*
- *The response time for a search shall be less than 3 seconds.*
- *The application shall be available on the cloud for the 7/24 service.*