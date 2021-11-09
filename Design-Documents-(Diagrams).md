## Use Case Diagram

![Use Case Diagram](https://raw.githubusercontent.com/haydarsinan/SWE573-2021-Fall/233536155f9daabca336ed410b51245c29eb6844/Service%20Sharing%20App%20Design%20Files/Use%20Case%20Diagram%20ServicePool.drawio.svg)

## Class Diagram

## High-Level Class Diagram (Includes Whole System)

```mermaid
classDiagram
    User *-- Event:Create
    User *-- Event:Attend
    User *-- Service:Offer
    User *-- Activity
    User *-- SearchQuery
    User *-- RequestHistory
    User *-- OfferHistory
    User *-- EventCreateHistory
    User *-- EventAttendHistory
    User *-- Service:Request
    User *-- Feedback
    ServiceProcesses *-- Service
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
            
```


## Sequence Diagram