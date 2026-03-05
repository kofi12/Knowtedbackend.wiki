### Overview

The architecture of the system follows an N-Layered architecture style. We've decided on the Domain Drive Design(DDD) pattern to satisfy this Layered style. DDD was chosen for a few reasons, its structure mimics the business structure and context, it's relatively easy for us to understand and more importantly it isn't too tightly coupled and provides good cohesion as well.

### Components/Layers

As seen in the diagram, there are 4 main components/layers. These are Domain, Presentation, Infrastructure and Application layers.

#### Domain

The domain layer contains Entities, Value Objects and Aggregates. Entities are the primary constituent here and have a key role.
An entity represents data that is core to the business like Users and Courses for example. Along with attributes an entity also have invariants which define the business rules. For example a Course entity must have a course_code and that code cannot be more than 4 characters for example. This can be considered a business rule, the entity is responsible for validating these rules and invariants.

<img width="401" height="938" alt="Knowted drawio" src="https://github.com/user-attachments/assets/0e7dddbe-3165-449f-8cc9-f56a44331c1b" />
