This page covers the exploration of the Project On Containers application and assumes you've already: 

- Setup your development with [Running with Visual Studio 2022 on Windows](https://github.com/pavixonpl/projects-on-containers/wiki/Running-with-Visual-Studio-on-Windows)

## Overview of the application code

In this repo you can find simple microservice architecture based application using .NET 6 and Docker.
This is multi-container application. Each container is a microservice deployment (like issues-microservice, users-microservice and the auth-microservice) which is developed using ASP.NET 6 running on .NET 6 so they can run either on Linux Containers and Windows Containers. The screenshot below shows the VS Solution structure for those microservices/containers.

![solution](https://user-images.githubusercontent.com/56199357/154292861-5124e708-7ae5-46cd-abb0-c9986b877054.png)

In the image above you can see:
1. The `src\Architecture\Architecture.DDD` an project that contains basic classes and interfaces used in DDD project., like IAggregateRoot, or EntityBase with DomainEvent handling feature.
2. The `src\BuildingBlocks\EventBus...` projects, that contains a simplified messaging abstraction, and implementations for RabbitMQ and InMemory used for server test purpose.
3. The `src\Gateways\WebBff` folder that contains Web bff aggregator used to access other services by using HTTP REST interface.
4. The `src\Services\Auth` folder, with the Auth microservice. A Security Token Service (STS), based on [Identity Server 4](https://github.com/IdentityServer/IdentityServer4).
5. The `src\Services\Issues` folder with Issues microservice, the biggest of all microservices contains:
   * Issues microservice an Domain Driven Design (DDD) microservice, that uses several DDD patterns and SQL Server for persistence.
   * Tests including Acceptance for all methods, Functional for selected behaviours, and also small part of Unit Tests
6. The `src\Services\Users` folder with Users microservice, it contains:
   * Users microservice uses some DDD features, but it's much smaller then Issues service, also uses SQL Server for persistence.
   * Tests including Acceptance for all methods and also small part of Unit Tests
7. The `src\Web\WebStatus` folder, with the Web Status microservice, a health monitoring application, based on the open source [Xabaril/AspNetCore.DiagnosticsHealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks) project.
