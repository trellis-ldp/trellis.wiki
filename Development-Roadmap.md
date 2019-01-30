## Future Development priorities

  * Microprofile deployment
  * Websocket-based notifications as per the [SOLID specification](https://github.com/solid/solid-spec/blob/master/api-websockets.md)


## Current Development priorities

The target completion timeframe for this is Winter 2019

  * JavaScript [front-end application](https://github.com/trellis-ldp/trellis-ui) based on an RDFJS implementation such as [N3.js](https://github.com/rdfjs/N3.js)
  * Additional persistence layers (e.g. [JDBC](https://github.com/trellis-ldp/trellis-ext-db), [Cassandra](https://github.com/trellis-ldp/trellis-cassandra))
  * Camel-based [async processing routes](https://github.com/trellis-ldp/camel-ldp-recipes) (e.g. elasticsearch, external triplestore)
  * AWS-based [deployment options](https://github.com/trellis-ldp/trellis-ext-aws)
  * Docker support
  * Code builds and runs on Java 11


## Completed Development


### Summer 2018

**Status**: complete (May 25, 2018: [Trellis Application/0.7](https://github.com/trellis-ldp/trellis/releases/tag/trellis-0.7.0))

  * Reference implementation (based on Triplestore/local dataset)
  * Enterprise deployment support
  * OSGi deployment options
  * Code builds and runs on Java 10
  

### Winter 2018

**Status**: complete (Jan 5, 2018: [Trellis Application/0.3](https://github.com/trellis-ldp/trellis-rosid/releases/tag/trellis-rosid-0.3.0))

  * OSGi deployment support
  * Camel-based integration support
  * Document HTTP/2 support

### Fall 2017 Initial Release

**Status**: complete (Nov 1, 2017: [HTTP application](https://github.com/trellis-ldp/trellis-app/releases/tag/trellis-app-0.1.0), [Async processor](https://github.com/trellis-ldp/trellis-rosid-file-streaming/releases/tag/trellis-rosid-file-streaming-0.1.0))

  * Conformance with the [W3C Linked Data Platform](https://www.w3.org/TR/ldp/)
  * Conformance with [RFC 7089](https://tools.ietf.org/html/rfc7089) (HTTP Framework for Time-Based Access to Resource States -- Memento)
  * Conformance with [W3C Activity Streams](https://www.w3.org/TR/activitystreams-core/) notifications via message broker
  * Conformance with [SOLID Web ACL](https://github.com/solid/solid-spec#authorization-and-access-control) (Authorization and Access Control)
  * Conformance with [RFC 3230](https://tools.ietf.org/html/rfc3230) (instance digests in HTTP)
  * Containerless Deployment
  * Code builds and runs on Java 9
