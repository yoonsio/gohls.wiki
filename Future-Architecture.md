# Future Architecture

## Tech Stack

* GRPC Server (internal API)
* GraphQL Server (public API)
* Cache (Redis)
* Database (PostgreSQL)
* Temporal Workflow (Scheduler Framework)

## Architecture

```mermaid
flowchart LR
    user(User) <--> gql(GraphQL Server) --> grpc(GRPC Server) --> workers(Workers)--> hls(External HLS server)
```

## Cloud Infrastructure

* Docker (containerization)
* Kubernetes cluster
* Kubernetes Job (TBD)
* helm chart
* terraform (unnecessary)
