# Layered Architecture

> Sometimes referred to as "Tiered Architecture", this pattern details a way for us to strictly identify aspects of our back-end applications that can be abstracted away with clear boundaries and are interrelated as a one-way chain of dependencies that ultimately satisfy user requests. This article provides a great run-down on the concept, but this is a good summary (ordered from high to low-level according to the Dependency Inversion Principle):

## Presentation

> Deals with presenting the UI to the user. In most modern systems, this layer is handled by a separate application that consumes the API, such as our TODO app. 

## Application

> Usually located at the **edge** and functions as the entry-point for handling user requests. In our case, the application layer will be our controllers and endpoints. This layer is meant to be as lean as possible and its responsibilities are:

* executing access control policies (authentication, authorization, etc)
* validating user input
* dispatching calls or commands to the appropriate Service method
* transforming service-returned entities to [Data Transfer Objects (DTOs)]( https://en.wikipedia.org/wiki/Data_transfer_object ) for output/serialization

> **No business logic should go here.**

## Domain

> Contains all domain-level concerns such as **business logic** and **domain objects** (entities). Business logic is arranged into services that provide methods that our controllers (or even other services) can call. These methods can receive either entities or DTOs as parameters, but should always return entities.
> Transformation to DTOs should be done exclusively at the edge (our controllers), because that is where serialization happens and also because, depending on our project requirements, several controllers or services can call these methods and they will want to deal with the purest form of the data.
> Direct data access is not done at this level. It is delegated to the next lower level abstraction that is the **Persistence Abstraction layer**.

## Persistence

> This is generally a persistence abstraction over the underlying infrastructure detail which can be any assortment of SQL or NoSQL databases or cloud storage services. This level serves as a mediator between that infrastructure detail and our domain.
> The general way of abstracting data access here is using the **Repository and Unit of Work Patterns**. They go hand-in-hand. More on this later.


Note: For small projects, it is acceptable to combine our application and domain layers into one. This means our controllers could contain business logic and access our persistence abstractions directly. Nevertheless, it is important to maintain consistency throughout the project and if it grows in the future, refactoring could be difficult.