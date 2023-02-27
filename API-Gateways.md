KARN uses Traefik as an API Gateway.

The overall architecture is shown in the next diagram:

![Overall architecture of KARN](./images/API-gateways/karn-overall-architecture.png)

The image above is the architecture when running KARN on Kubernetes with Traefik.

It's important to highlight that:

- The communication between the client app and Traefik is HTTP/REST.
- The communication between Traefik and the microservices is HTTP/REST.

This could change in the future by using gRPC from the Traefik to the microservices.
