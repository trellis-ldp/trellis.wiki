## 0.1.0 Initial Release

**Status**: complete (Nov 1, 2017): [HTTP application](https://github.com/trellis-ldp/trellis-app/releases/tag/trellis-app-0.1.0), [Async processor](https://github.com/trellis-ldp/trellis-rosid-file-streaming/releases/tag/trellis-rosid-file-streaming-0.1.0))

  * Conformance with the [W3C Linked Data Platform](https://www.w3.org/TR/ldp/)
  * Conformance with [RFC 7089](https://tools.ietf.org/html/rfc7089) (HTTP Framework for Time-Based Access to Resource States -- Memento)
  * Conformance with [W3C Activity Streams](https://www.w3.org/TR/activitystreams-core/) notifications via message broker
  * Conformance with [SOLID Web ACL](https://github.com/solid/solid-spec#authorization-and-access-control) (Authorization and Access Control)
  * Conformance with [RFC 3230](https://tools.ietf.org/html/rfc3230) (instance digests in HTTP)
  * Containerless Deployment
  * Support for Java 9

## 0.2.0

**Status**: complete -- no release

  * Reorganization of codebase

## 0.3.0 

**Status**: complete (Jan 5, 2018): [Trellis Application](https://github.com/trellis-ldp/trellis-rosid/releases/tag/trellis-rosid-0.3.0)

  * OSGi deployment support
  * Camel-based integration support
  * Document HTTP/2 support

## 0.4.0

**Status**: In progress

  * Serverless deployment support (e.g. via AWS Kinesis/Dynamo/S3)
  * Alternate backend support (e.g. Bookkeeper, Kafka persistence, HDFS, Cassandra)
  
## 0.5.0
  * JavaScript "admin" application
  * Camel-based async processing
  * Kafka-streams async processing
  * Websocket-based notifications as per the SOLID specification
