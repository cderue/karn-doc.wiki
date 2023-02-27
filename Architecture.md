> **CONTENT**

- [Overview](#overview)
- [EventBus](#eventbus)
- [gRPC](#grpc)
- [API Gateways](#api-gateways)
- [Internal architectural patterns](#internal-architectural-patterns)
- [Database servers](#database-servers)
- [More on-line details and guidance](#more-on-line-details-and-guidance)

## Overview

This reference application is cross-platform for both the server and client side, thanks to Java and Python services, they are capable of running on Linux or Windows containers depending on your Docker host. It also has a SPA app that supports web and mobile.

The architecture proposes a microservice-oriented architecture implementation with multiple autonomous microservices (each one owning its own data/db). The microservices also showcase different approaches from simple CRUD to more elaborate Hexagonal Architecture patterns. HTTP is the communication protocol between client apps and microservices, and asynchronous message-based communication between microservices.  Message queues can be handled either with RabbitMQ or Azure Service Bus, to convey integration events.

![](images/Architecture/karn-architecture.png)

## EventBus

KARN includes a simplified EventBus abstraction to handle integration events, as well as two implementations, one based on [RabbitMQ](https://www.rabbitmq.com/) and another based on [Azure Service Bus](https://docs.microsoft.com/en-us/azure/service-bus/).

## API Gateways

The architecture also includes an implementation of the API Gateway pattern, to publish APIs and include additional security measures for hiding/securing the internal microservices from the client apps or outside consumers. 

This API Gateway is implemented using [Traefik](https://traefik.io/), an OSS high-performant, production-ready, proxy, and API Gateway. Currently, the API Gateway only performs request forwarding to internal microservices, giving the clients the experience of a single base URL.

If you need additional functionality and a much richer set of features suitable for commercial APIs, you can also add a full API Gateway product like [Azure API Management](https://azure.microsoft.com/services/api-management/) on top of this API Gateway.

![](images/Architecture/azure-api-management-gateway.png)

## Internal architectural patterns

There are different types of microservices according to their internal architectural pattern and approaches depending on their purposes, as shown in the image below.

![](images/Architecture/karn-microservice-types.png)

## More online details and guidance

You can get more details on the related technologies and components in these selected articles from the [.NET Microservices architecture guide](https://docs.microsoft.com/dotnet/standard/microservices-architecture/):

- [Introduction to containers and Docker](https://docs.microsoft.com/dotnet/standard/microservices-architecture/container-docker-introduction/)
- [Key concepts of microservices container-based applications](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/)
  - [Data sovereignty and eventual consistency](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/data-sovereignty-per-microservice)
  - [API gateways](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/direct-client-to-microservice-communication-versus-the-api-gateway-pattern)
  - [Communication in a microservices architecture](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/communication-in-microservice-architecture)
  - [Asynchronous message-based communications](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/asynchronous-message-based-communication)
  - [Resiliency](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/resilient-high-availability-microservices)
  - [Clusters and orchestrators](https://docs.microsoft.com/dotnet/standard/microservices-architecture/architect-microservice-container-applications/scalable-available-multi-container-microservice-applications)
- [Key concepts of Domain Driven Design (DDD) and Command and Query Responsibility Segregation (CQRS)](https://docs.microsoft.com/dotnet/standard/microservices-architecture/microservice-ddd-cqrs-patterns/)
- [Implementing resilient applications](https://docs.microsoft.com/dotnet/standard/microservices-architecture/implement-resilient-applications/)
- [Authentication and authorization](https://docs.microsoft.com/dotnet/standard/microservices-architecture/secure-net-microservices-web-applications/)
- [The development process for Docker-based applications](https://docs.microsoft.com/dotnet/standard/microservices-architecture/docker-application-development-process/)

