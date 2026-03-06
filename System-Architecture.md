### Overview

The architecture of the system follows an N-Layered architecture style. We've decided on the Domain Drive Design(DDD) pattern to satisfy this Layered style. DDD was chosen for a few reasons, its structure mimics the business structure and context, it's relatively easy for us to understand and more importantly it isn't too tightly coupled and provides good cohesion as well.

### Components/Layers

As seen in the diagram, there are 4 main components/layers. These are Domain, Presentation, Infrastructure and Application layers.

#### Domain

The domain layer contains Entities, Value Objects and Aggregates. Entities are the primary constituent here and have a key role.
An entity represents data that is core to the business like Users and Courses for example. Along with attributes an entity also have invariants which define the business rules. For example a Course entity must have a course_code and that code cannot be more than 4 characters for example. This can be considered a business rule, the entity is responsible for validating these rules and invariants. 
When a particular business rule or function is complex or involves an aggregate of entities, then we create a DomainService and define that function there. The domain provides repository interfaces, these interfaces define functions that the infrastructure should implement. Lastly the Domain remains pure meaning it doesn't depend on any other layers.

#### Presentation

The presentation layer is closest to the end user. It provides the interface between the UI and the backend through API endpoints. It's concerned with HTTP. This layer depends on the application layer which controls the actions that the end user wants to perform. This layer should remain thin and should only handle HTTP exceptions and related validation. This layer may also own DTOs(Data Transfer Objects) which are responsible for transferring and transforming data that comes from the UI to the controller as JSON into an format or shape that is used within the system. JSON should only be seen by the presentation layer, DTOs transfer and transform data between JSON and Domain entities.

#### Application

The application layer is mainly responsible for orchestration. It depends on concrete implementations of the repository interfaces which are implemented by infrastructure classes. It has knowledge of database functions for reading, writing ect. It doesn't implement these functions but it uses them through classes from the Infrastructure layer. It depends on the Domain and indirectly depends on the Infrastructure layer through repository interfaces.

#### Infrastructure

The infrastructure layer deals with external dependencies like databases and 3rd party API integrations, in our case openai and Postgresql. Within the system, this layer depends on the Domain layer. Specifically domain service and repository interfaces. For example repositories are concerned with database functionality and a domain service could be file storage in the cloud and document generation via an LLM. eg. FileStorageService and LLMService.




<img width="1160" height="476" alt="image" src="https://github.com/user-attachments/assets/d7fe6a2c-08d3-4642-9186-a94ab4e7f8d1" />





<img width="1071" height="758" alt="Knowted-Page-3 drawio (1)" src="https://github.com/user-attachments/assets/56972e2d-649d-487f-a037-6fd0c8883d5c" />


