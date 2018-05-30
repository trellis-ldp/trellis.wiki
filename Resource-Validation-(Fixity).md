It is often important to verify a resource at a bit level to confirm that no corruption has occurred.

Trellis supports [RFC 3230: Instance Digests in HTTP](https://tools.ietf.org/html/rfc3230) as a method for allowing clients to validate resource bitstreams. This applies only to binary ([LDP-NR](https://www.w3.org/TR/ldp/#dfn-linked-data-platform-non-rdf-source)) resources.

Typically, an external application will keep track of the computed digest value for each resource, allowing one to compare a stored value and a freshly-computed value.

## Read requests

For any `GET` or `HEAD` requests on a LDP-NR, a client can supply a `Want-Digest` header with one or more accompanying algorithms:

```http
Want-Digest: md5, sha-256
```

If a supported algorithm is provided, the response will include a `Digest` header, identifying the algorithm that was used:

```http
Digest: md5=HUXZLQLMuI/KZ5KDcJPcOA==
```

The digest is computed with each request; for large resources, that could introduce a considerable delay or increase in CPU utilization. Clients should take that into consideration when using this feature.

For digital preservation workflows, it is recommended that the value of this header be stored in an external system for later comparison. This can be used to identify instances of storage-level data corruption.

## Write requests

For `PUT` and `POST` requests in which a binary (LDP-NR) resource is created or modified, a `Digest` header can be supplied in the client request. The server will compare the value of the supplied header with a digest that it computes on the resource body. If the two align, the resource will be created or modified; if not, an error will be reported (`HTTP 400 Bad Request`).

## Supported algorithms

Trellis supports the `md5`, `sha`, `sha-256` and `sha-512` algorithms.