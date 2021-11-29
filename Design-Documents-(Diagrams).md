## Use Case Diagram
Last Version:

![Use Case Diagram Last Version](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/Use%20Case%20Diagram%20ServicePool%20Updated.svg)

Old Version(Canceled):

![Use Case Diagram](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/Use%20Case%20Diagram%20ServicePool.svg)

## Class Diagram

#### High-Level Class Diagram (Includes Whole System)

![Class Diagram](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/Class%20Diagram%20ServicePool.png)

Mermaid Codes for Class Diagram
```mermaid
classDiagram
    User --|> Event:0..* User Create Event 0..*
    User --|> Event:0..* User Attend Event 0..*
    User *--|> Service:0..* User Offer Service 0..*
    User *--|> Service:0..* User Request Service 0..*
    User *-- Activity
    User *-- SearchQuery
    User *-- RequestHistory
    User *-- OfferHistory
    User *-- EventCreateHistory
    User *-- EventAttendHistory
    User *-- Service:Request
    Service *-- Feedback
    Service *-- ServiceProcesses
    User : +int id
    User : +String userName
    User : +String email
    User : +String firstName
    User : +String lastName
    User : +int age
    User : +String gender
    User : +String password
    User : +bool adminStatus
    User : +int timeCredit
    User: +create()
    User: +update()
    User: +login()
    User: +logout()
    class Service{
        +int id
        +String title
        +String details
        +int capacity
        +String location
        +dateFormat requestDeadline
        +dateFormat offerTime
        +create()
        +update()
        +apply()
        +approve()
        +decline()
        +delete()
    }
    class Event{
        +int id
        +String title
        +String details
        +int capacity
        +String location
        +dateFormat requestDeadline
        +dateFormat offerTime
        +create()
        +update()
        +apply()
        +approve()
        +decline()
        +delete()
    }
    class Feedback{
        +int id
        +String contributer
        +int score
        +create()
        +edit()
        +delete()
        +score()
    }
    class Activity{
        +int id
        +String kind
        +String userName
        +String serviceName
        +String eventName
        +dateFormat activityDate
        +create()
        +delete()
    }
    class SearchQuery{
        +int id
        +String searchText
        +String filters
        +String orderBy
        +create()
        +update()
    }
    class RequestHistory{
        +int id
        +String requestedService
        +create()
        +update()
    }
    class OfferHistory{
        +int id
        +String offer
        +create()
        +update()
    }
    class EventCreateHistory{
        +int id
        +String createdEvent
        +create()
        +update()
    }
    class EventCreateHistory{
        +int id
        +String createdEvent
        +create()
        +update()
    }
    class EventAttendHistory{
        +int id
        +String attendedEvent
        +create()
        +update()
    }
    class ServiceProcesses{
        +int id
        +String serviceID
        +String process
        +create()
        +update()
    }
            
```


## Sequence Diagrams

![SearchSequenceD](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/SearchSequenceDiagram.svg)

![CreateServiceSequenceD](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/CreateServiceSequenceDiagram.drawio.svg)

![RequestServiceSequenceD](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/RequestServiceSequenceDiagram.svg)

![FeedbackandBalanceSequenceD](https://github.com/haydarsinan/SWE573-2021-Fall/blob/main/Service%20Sharing%20App%20Design%20Files/ApproveFeedbackServiceSequenceDiagram.svg)