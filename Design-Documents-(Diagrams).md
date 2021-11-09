## Use Case Diagram

![Use Case Diagram](https://raw.githubusercontent.com/haydarsinan/SWE573-2021-Fall/233536155f9daabca336ed410b51245c29eb6844/Service%20Sharing%20App%20Design%20Files/Use%20Case%20Diagram%20ServicePool.drawio.svg)

## Class Diagram

## High-Level Class Diagram (Includes Whole System)

```mermaid
classDiagram
    Tag <|-- Article
    User *-- Tag
    Article *-- Annotation :Annotation Add
    Article *-- Author :has
    Article *-- Keyword :has
    User *-- Activity
    User *-- SearchQuery
    Annotation <|-- AnnotationTarget
    User : +int id
    User : +String userName
    User : +String email
    User : +String firstName
    User : +String lastName
    User : +int age
    User : +String gender
    User : +String password
    User : +bool adminStatus
    User: +create()
    User: +login()
    User: +logout()
    class Article{
        +int id
        +String title
        +String abstract
        +int pubMedID
        +bool annotated
        +dateFormat publishDate
        +create()
        +update()
        +tag()
        +annotate()
    }
    class Tag{
        +int id
        +String text
        +String wikiData Link
        +create()
        +delete()
        +update()
    }
    class Annotation{
        +int id
        +String targetText
        +String annotateText
        +String annotateTag
        +String contributers
        +int numberOfUPVotes
        +int numberOfDOWNVotes
        +create()
        +edit()
        +delete()
        +thumbsup()
        +thumbsdown()
    }
    class AnnotationTarget{
        +int id
        +String targetText
        +create()
        +edit()
        +show()
        +delete()
    }
    class Author{
        +int id
        +String name
        +String surname
        +create()
    }
    class Keyword{
        +int id
        +String name
        +create()
    }
    class Activity{
        +int id
        +String kind
        +String userName
        +String articleName
        +String tagName
        +dateFormat activityDate
        +create()
        +delete()
    }
    class SearchQuery{
        +int id
        +String searchText
        +String dateFrom
        +String dateTo
        +String keyword
        +create()
        +update()
    }
            
            
```


## Sequence Diagram