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

`## User Scenarios`

`#### 1. Scenario 1: The user who is a doctor search for private online lessons for her son.`

`##### 1.1. User Characteristics and Persona`
`- Ayşe is a doctor in American Hospital. He is 35 years old female.`
`- She is very familiar with high school lectures, her son is 17 years old and needs private lessons for math.`
`- Her technological background is so strong, likes to do research on electronic sources since her university years.`
`- She uses very different platforms like conversation with friends, .`
`- She wants to search the term "covid19's effects on the skin". `

`##### 1.2. Preconditions`
`1. Ayşe has already logged in to the system.`
`2. Ayşe has already visited the search page.`

`##### 1.3. Specific Actions of the Scenario`
`1. User clicks the text field.`
`2. User writes keywords "covid-19 and skin".`
`3. User clicks the button "Search".`
`4. User can see search results displayed.`

`##### 1.4. Acceptance Criteria`
`1. Search results should be related words searched.`
`2. Search results should include the tags or words together.`
`3. Search results show details without one more step.`
`4. Search results should have a link to the articles.`


`#### 2. Scenario 2: The User who is a doctor create tags which is a medical term related to a specific word(s) like the left amygdala`

`##### 2.1. User Characteristics and Persona`
`- Ayşe is a doctor in American Hospital. He is 35 years old female.`
`- She is very familiar with Medical Domain, especially in the dermatology field of medicine.`
`- However, her technological background is so strong, likes to do research on electronic sources since her university years.`
`- She uses very different electronic sources for his personal development and also to solve rare cases of her patients`
`- She wants to add the term "covid-19 and skin cancer". `

`##### 2.2. Preconditions`
`1. Ayşe has already logged in to the system.`
`2. Ayşe has already visited the tag management page.`

`##### 2.3. Specific Actions of the Scenario`
`1. User clicks the "tag" text field.`
`2. User writes keywords "covid-19 and skin".`
`3. User clicks the "wiki data link" text field.`
`4. User writes keywords "https://www.wikidata.org/wiki/Q97676197".`
`5. User writes keywords "code of term".`
`6. User writes keywords "Q97676197".`
`7. User clicks the button "Add Tag".`
`8. User can see the new tag in the tag list.`

`##### 2.4. Acceptance Criteria`
`1. Tags should be unique.`
`2. Users should be warned if the tag is already written before.`
`3. Tag list should show also related articles when they are tagged.`

`#### 3. Scenario 3: The User who is a doctor add semantic tags to articles`

`##### 3.1. User Characteristics and Persona`
`- Ayşe is a doctor in American Hospital. He is 35 years old female.`
`- She is very familiar with Medical Domain, especially in the dermatology field of medicine.`
`- However, her technological background is so strong, likes to do research on electronic sources since her university years.`
`- She uses very different electronic sources for his personal development and also to solve rare cases of her patients`
`- She wants to add the term "covid19's effects on the skin" to an article as a tag. `

`##### 3.2. Preconditions`
`1. Ayşe has already logged in to the system.`
`2. Ayşe has already visited the search page.`
`3. Ayşe has already found the article and its page that she wants to add tags.`

`##### 3.3. Specific Actions of the Scenario`
`1. User clicks the "tag" text field.`
`2. User writes keywords "covid-19 and skin" or select from dropdown.`
`7. User clicks the button "Add Tag".`
`8. User can see the new tag in the tag list of the article.`

`##### 3.4. Acceptance Criteria`
`1. Tags of the article should be not repeated.`
`2. Users should be warned if the tag is already written before.`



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
- *Do you need to add specific tags for services and events?*
- *Which constraints do you have with the current platforms?*
- *Do you need to find specific words or sentences to filter better?*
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