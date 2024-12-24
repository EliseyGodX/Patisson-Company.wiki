# **Patisson Company**

[Patisson Company](https://github.com/orgs/Patisson-Company) is a distributed system providing an API for a book club.

## Repositories:

___
#### Internal Libraries:
(These have a prefix "_" at the beginning of their name)

- [Request](https://github.com/Patisson-Company/_Request) - enables communication between microservices within the boundary (a space not directly accessible from the outside).
- [AppLauncher](https://github.com/Patisson-Company/_AppLauncher) - a tool for easily and correctly launching microservices within the boundary.
- [GraphQl](https://github.com/Patisson-Company/_GraphQL) - a library for services that provide GraphQL responses. It uses SQLAlchemy and Ariadne.
___

#### Services:

###### Inside the boundary:

- [Authentication](https://github.com/Patisson-Company/Authentication) - a microservice that issues and validates JWT tokens for services within the boundary and users. It provides only a REST API.
- [Books](https://github.com/Patisson-Company/Books) - a microservice responsible for books, authors, genres, and user ratings. It provides only a GraphQL API.
- [Users](https://github.com/Patisson-Company/Users) - a microservice that registers users and stores all information about them. It provides both GraphQL and REST APIs.
- [Forum](https://github.com/Patisson-Company/Forum) - a microservice that provides a chat for users to discuss books. It offers both REST and WebSockets APIs.
- [InternalMedia](https://github.com/Patisson-Company/InternalMedia) - a microservice that allows adding files to the media storage. It provides only a REST API.

###### Outside the boundary:

- [ExternalMedia](https://github.com/Patisson-Company/ExternalMedia) - a microservice that serves media files to users. It provides only a REST API.
- [ApiGateway](https://github.com/Patisson-Company/ApiGateway) - a gateway microservice. It allows users to access the APIs of services within the boundary. It redirects REST requests (including GraphQL, which uses the HTTP protocol as transport) and WebSocket connections (creating intermediate connections), adding its own authentication header.

___

## Microservices Interaction Diagram:

![scheme](https://github.com/user-attachments/assets/7d88a016-995f-4cc2-bc3b-5b2ccf611ef3)
