## Current Development priorities

  * S3 binary and memento storage, and SNS notifications, as an optional AWS variant of the applications

## Completed Development

### Late 2026

  * Requiring Java 21
  * Quarkus 4, Jakarta EE 11 and Jackson 3
  * Triplestore and PostgreSQL database applications built in the core project, replacing the separate Microprofile deployments
  * Database schema managed with Flyway

### Late 2020

  * Requiring Java 11

### Early 2020

  * JDBC persistence layer brought into trellis core project

### Late 2019

  * [Microprofile](https://microprofile.io/) deployment, supporting Quarkus and OpenLiberty
  * WebDAV API component

### Early 2019

  * Trellis API version [0.8 release](https://github.com/trellis-ldp/trellis/releases/tag/trellis-0.8.0)
  * Additional persistence layers (e.g. [JDBC](https://github.com/trellis-ldp/trellis-ext-db), [Cassandra](https://github.com/trellis-ldp/trellis-cassandra)); these projects are now archived
  * Camel-based [async processing routes](https://github.com/trellis-ldp/camel-ldp-recipes) (e.g. elasticsearch, external triplestore)
  * AWS-based [deployment options](https://github.com/trellis-ldp/trellis-ext-aws) (now archived)
  * [Docker support](https://hub.docker.com/u/trellisldp/)
  * Code builds and runs on Java 11

### Late 2018

  * [Reference implementation](https://github.com/trellis-ldp/trellis/releases/tag/trellis-0.7.0) (based on Triplestore/local dataset)
  * Enterprise deployment support
  * OSGi deployment options
  * Code builds and runs on Java 10
  

### Early 2018

  * [Trellis Application/0.3](https://github.com/trellis-ldp/trellis-rosid/releases/tag/trellis-rosid-0.3.0)
  * Camel-based integration support
  * Document HTTP/2 support

### Late 2017

  * [Initial Release](https://github.com/trellis-ldp/trellis-app/releases/tag/trellis-app-0.1.0), [Async processor](https://github.com/trellis-ldp/trellis-rosid-file-streaming/releases/tag/trellis-rosid-file-streaming-0.1.0))
  * Conformance with the [W3C Linked Data Platform](https://www.w3.org/TR/ldp/)
  * Conformance with [RFC 7089](https://tools.ietf.org/html/rfc7089) (HTTP Framework for Time-Based Access to Resource States -- Memento)
  * Conformance with [W3C Activity Streams](https://www.w3.org/TR/activitystreams-core/) notifications via message broker
  * Conformance with [SOLID Web ACL](https://github.com/solid/solid-spec#authorization-and-access-control) (Authorization and Access Control)
  * Containerless Deployment
  * Code builds and runs on Java 9
