```mermaid
 classDiagram

    class User {

        +Int id

        +String name

        +String email

    }

    class Answer {

        +Int id

        +Int userId

        +String question

        +String response

        +Long timestamp

    }

    User "1" --> "many" Answer : answers
```