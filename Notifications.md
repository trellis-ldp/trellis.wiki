When Trellis resources are created, modified or deleted, a notification is made available, describing the change. One purpose of this feature is to support external integrations, such as indexing content in a triple store or search engine.

These notifications are serialized as [JSON-LD](https://json-ld.org/) and conform to the [W3C Activity Streams](https://www.w3.org/TR/activitystreams-core/) specification. Any consumer of these notifications should be capable of reading this format.

For example, a modification event might look like this:

    {
      "@context":"https://www.w3.org/ns/activitystreams",
      "id": "urn:uuid:031b0857-b1bd-4f19-989d-1ab0e22ca57c",
      "type": ["Update" , "http://www.w3.org/ns/prov#Activity"],
      "actor": ["https://acoburn.people.amherst.edu/"],
      "object": {
        "id": "http://localhost:8080/repository",
        "type": ["http://www.w3.org/ns/ldp#Container"]
      }
    }

And a creation event might look like this:

    {
      "@context":"https://www.w3.org/ns/activitystreams",
      "id": "urn:uuid:e5297053-52fd-4bed-a840-7ef2ba94f7de",
      "type": ["Create", "http://www.w3.org/ns/prov#Activity"],
      "actor": ["http://www.trellisldp.org/ns/trellis#AnonymousUser"],
      "object": {
        "id": "http://localhost:8080/repository/a290e05a-c09e-4f10-bd0b-3dbcba425e77",
        "type": ["http://www.w3.org/ns/ldp#RDFSource"]
      }
    }

Finally, this is an example of a delete event:

    {
      "@context":"https://www.w3.org/ns/activitystreams",
      "id": "urn:uuid:d7a418b8-151b-43dc-b5a9-ba1cd5d6f2aa",
      "type": ["Delete","http://www.w3.org/ns/prov#Activity"],
      "actor":["http://www.trellisldp.org/ns/trellis#RepositoryAdministrator"],
      "object": {
        "id": "http://localhost:8080/repository/ef29cb34-f112-433b-b944-9eaab268ebac",
        "type": ["http://www.w3.org/ns/ldp#NonRDFSource"]
      }
    }

## Using Apache Camel

The [Apache Camel](http://camel.apache.org) project makes writing and managing asynchronous external integrations considerably easier. The [camel-ldp](https://github.com/trellis-ldp/camel-ldp) project provides a collection of processors to make the existing `camel-http4` component easy to use with LDP servers.