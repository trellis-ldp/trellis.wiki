Below is a list of differences between Trellis and the Modeshape-based reference implementation of Fedora (Fedora4).

* Trellis resources contain no server-managed triples. Other than LDP-containment and -membership triples, whatever triples a user puts into a resource is what is part of the resource's representation. In Trellis, much of what constitute "server managed triples" are pushed into HTTP headers or simply removed.

* Trellis resources are created with a `Link: <LDP-uri>; rel="type"` header. In the absence of such a Link header, the server will default to the resource type defined in a linked `ldp:constrainedBy` Link header.

* Trellis resources do not enforce a single-subject restriction.

* Trellis does not (and will not) support batch operations.

* The descriptions of `LDP-NR`s will use hashURIs. So, for a `LDP-NR` at `/my/binary`, the description could be at `/my/binary#description` (the hash fragment will likely be opaque). Clients can request the description by using an `Accept` header with a concrete RDF syntax.

* It is possible to create a non-Container `ldp:RDFSource` resource in Trellis.

* Trellis has rules to constrain the RDF triples added to a resource. Those rules include: 
  - LDP properties appropriate to the interaction model (e.g. `ldp:insertedContentRelation` can only be added to `ldp:IndirectContainer` or `ldp:DirectContainer` resources)
  - certain properties have cardinality restrictions (e.g. `acl:accessControl` and `ldp:inbox`)
  - it is not possible to set the LDP interaction model via RDF triples (i.e anything matching `<> rdf:type ldp:*`)

* With Trellis, clients cannot create/delete/restore Mementos (versions). All changes to repository resources will create an addressable Memento, and clients have no control over that.

* With Trellis, a resource's LDP resource type cannot be modified via PATCH.

* Trellis does not support HTTP MOVE or COPY operations, as neither is part of the Fedora or LDP specifications.

* Trellis does not support "backup" or "restore" via HTTP methods, again, as neither is part of the Fedora or LDP specifications.

* Trellis has no notion of referential integrity. If the resource at `/foo/bar` doesn't exist, there is no constraint on adding a triple that links to that resource, such as `</some/resource> dc:isPartOf </foo/bar>`.

* Trellis does not enforce restrictions on Tombstone resources. That is, if a resource is DELETEd, there is no restriction on creating a new resource in the same location.

* When resources are DELETEd, a 410 will be returned to GET requests, but it will still be possible to retrieve older (Memento) versions. Data stored internally for the resources will continue to persist.

* Trellis persists LDP Containment and Membership triples asynchronously.

* Trellis deletes contained resources asynchronously.

* Trellis persists Inbound Reference triples asynchronously.

* Trellis persists user-supplied triples synchronously.

* Trellis optionally supports WebAC for Authorization. Users and groups must be represented as URIs. 

* Trellis implements a messaging format based on the Activity Streams 2.0 specification, in conformance with the Fedora specification.

* Trellis does not use `/fcr:metadata` URIs for LDP-NR descriptions.

* Trellis does not use `/fcr:version/<label>` URIs for Mementos.

* Trellis will support LDP Page requests. Only forward traversal will be supported and only the `max-triple-count` parameter will be supported. Any `include` or `omit` preferences used when initiating the paged resource will apply for the entire paged sequence.

* Trellis will support the [W3C Web Annotation protocol](https://www.w3.org/TR/annotation-protocol/) if a `oa:annotationService` property is supplied for a resource.

* Trellis will support the [W3C Linked Data Notifications protocol](https://www.w3.org/TR/ldn/) if a `ldp:inbox` property is supplied for a resource.

* A `Prefer: return=minimal` header will respond with a 204 (No Content) status code.

* PUT-on-create will fail if the parent resource (via directory containment) either doesn't exist or isn't a LDPC. If the PUT succeeds, then `ldp:contains` triples will be added to the parent resource, the object of which will be the newly created LDPR.

* Every extant, addressable resource in the Trellis repository domain will be an LDPR. As a consequence, there are no "PairTree" resources.

* As with the Fedora4 software, the subject of an LDP-RS that `describes` an LDP-NR will be the URI of that LDP-NR.

* Trellis repositories can be partitioned into different "roots". All data from the different root nodes will be partitioned into separate locations.

* Blank nodes will not be skolemized at `/.well-known/...`. It is likely that blank nodes will be supported, but uses should exercise caution when working with them.

* There are, at present, no plans for Trellis to support `Content-Type: message/external-body` interactions (unless such support is mandated by the Fedora spec, but even then, it is doubtful that it will be implemented).

* Trellis will support `text/turtle`, `application/n-triples` and `application/ld+json` (probably not `application/rdf+xml`)

* Trellis will support audit-related triples with a special Prefer header. The PROV namespace will be used for this purpose.

* Trellis will have several models for CREATE and DELETE operations, which can be defined by configuration. The models include:
    - `CREATE_RECURSIVE`/`DELETE_RECURSIVE`: intermediate resources are automatically created; contained resources are deleted (much like `mkdir -p` and `rm -r`)
    - `CREATE_CONSTRAINED`/`DELETE_CONSTRAINED`: if intermediate resources do not exist, the create will fail; likewise, if the resource contains other resources, the delete will fail (much like `mkdir` and `rmdir`)
    - `CREATE_UNCONSTRAINED`/`DELETE_UNCONSTRAINED`: uncontained resources can be created and resources can be deleted without removing any nested resources; this mode can lead to unconnected graphs in a repository
