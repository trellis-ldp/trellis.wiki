A list of differences between Trellis and the Modeshape-based reference implementation of Fedora

* Trellis contains no server-managed triples. Other than LDP-containment and -membership triples, whatever triples a user puts into a resource is what is part of the representation. In Trellis, much of what constitutes "server managed triples" are pushed into HTTP headers or simply removed.

* Trellis resources are created with a `Link: <LDP-uri>; rel="type"` header. In the absence of such a Link header, the server will default to the resource type defined in a linked `ldp:constrainedBy` Link header.

* With Trellis, clients cannot create/delete Mementos (versions). All changes to the repository create an addressable Memento.

* With Trellis, a resource's LDP resource type cannot be modified via PATCH.

* Trellis does not support HTTP MOVE or COPY operations, as neither is part of the Fedora or LDP specifications.

* Trellis does not support "backup" or "restore" via HTTP method, again, as neither is part of the Fedora or LDP specifications.

* Trellis has no notion of referential integrity. If the resource at `/foo/bar` doesn't exist, there is no constraint on adding a triple that links to that resource, such as `</some/resource> dc:isPartOf </foo/bar>`.

* Trellis does not enforce restrictions on Tombstone resources. That is, if a resource is DELETEd, there is no restriction on creating a new resource in the same location.

* Trellis creates LDP Containment and Membership triples asynchronously.

* Trellis deletes contained resources asynchronously. 

* Trellis optionally supports WebAC for Authorization. Users and groups must be represented as URIs. 

* Trellis implements a messaging format based on the Activity Streams 2.0 specification, in conformance with the Fedora specification.

* Trellis does not use `/fcr:metadata` URIs for LDP-NR descriptions.