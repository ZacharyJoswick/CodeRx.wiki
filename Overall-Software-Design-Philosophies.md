# Overall System Design Philosophies

This page will serve as the main point where the design standards for CodeRx will be documented. Included are procedures, Methodologies, and architectural design decisions.

### Git Procedures
This project will follow the model described *[here.](https://nvie.com/posts/a-successful-git-branching-model/)
It is recommended that every contributor review this document and fully understand the system before committing any code.

## Methodologies and Architecture

### 12 Factor Application Design
12-factor application design is a methodology for creating applications that work as services instead of single-use applications. It defines 12 standards that work to create applications which work well in web application systems, particularly those that utilize the microservice framework (See below). To be brief in this document, you can read up on the 12-factor methodology on [thier official website:]( https://12factor.net/)

### System Design Patterns

When designing a web application, there are 2 main schools of thought as to the design pattern. 

#### Monolithic 
Firstly is the traditional monolithic application framework. Monolithic applications are the traditional method of creating an application. It works by combining all components of a system into one singular application. This design works well for small systems with a small number of core developers, and scalability is dependent on creating multiple instances of the application behind a load balancer system. For normal applications, this is a perfectly acceptable and widely used way of creating an application. However, it suffers when considering scalability and compartmentalization. This problem is especially prevalent when working with a team of developers, as any changes require that the entire application must be updated.

#### Microservice
In contrast, the microservice framework breaks down the monolithic application into a series of small, single-purpose service that all work together. This design works well for large applications and applications where developers are distributed geographically or cannot otherwise work in tight-knit groups. In this case, individual components can be developed in relative isolation and combined together in the end. This pattern does introduce some complexity, specifically in regards to a lack of communication and a stateless design. However, in the case of large distributed web applications, this design pattern's advantages far outweigh the disadvantages.

For those that wish to read more on the subject, here are some links discussing the 2 frameworks
* [Monolith vs microservices: which architecture is right for your team?](https://medium.freecodecamp.org/monolith-vs-microservices-which-architecture-is-right-for-your-team-bb840319d531)
* [Monolithic vs. Microservices Architecture](https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59)
* [Microservices vs Monolithic Architecture](https://www.mulesoft.com/resources/api/microservices-vs-monolithic)