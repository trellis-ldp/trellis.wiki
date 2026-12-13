Trellis is a modular [LDP server](https://www.w3.org/TR/ldp/) that emphasizes both scalability and conformance with [Web standards](https://github.com/trellis-ldp/trellis/wiki/Web-Standards).

The [architecture](https://github.com/trellis-ldp/trellis/wiki/Trellis-Architecture) of Trellis supports scaling out a system horizontally, both to support large quantities of data, data redundancy and high server loads. Plans for new features are described in the [Development Roadmap](https://github.com/trellis-ldp/trellis/wiki/Development-Roadmap).

## Installation

The easiest way to install and run Trellis is to use Docker. Images are published on the [GitHub Container Registry](https://github.com/orgs/trellis-ldp/packages?repo_name=trellis) with each release; see [Dockerized Trellis](https://github.com/trellis-ldp/trellis/wiki/Dockerized-Trellis).

For developers extending Trellis, all Java components are available on Maven Central. Their versions can be managed in a Maven project by importing the Trellis BOM:

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.trellisldp</groupId>
                <artifactId>trellis-bom</artifactId>
                <version>0.19.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

## Core Features

[Resources are managed](https://github.com/trellis-ldp/trellis/wiki/Resource-Management) by means of a RESTful HTTP API, following the [Linked Data Platform specification](https://www.w3.org/TR/ldp/). Creation, modification and deletion operations are mapped to standard HTTP methods that a client can use to interact with server resources.

An HTTP client is also able to retrieve the historical state of a resource at any arbitrary point in time. This is done by following the interaction models of the [Memento specification](https://tools.ietf.org/html/rfc7089). For more information and examples of how a client interacts with versions of a resource, please refer to the [resource versioning document](https://github.com/trellis-ldp/trellis/wiki/Resource-Versioning).

In addition to accessing historical versions of a resource, it is also useful to understand who made what change at what point in time. This information is made available to HTTP clients with a [provenance (audit) feature](https://github.com/trellis-ldp/trellis/wiki/Resource-Provenance--(Audit)) that is part of every Trellis resource, though clients will need elevated privileges in order to access this information.

## Authentication and Authorization

Clients can authenticate to a Trellis repository using JWT tokens. This mechanism can be turned on or off with configuration values. More information about how Trellis authenticates users can be found on the [Authentication](https://github.com/trellis-ldp/trellis/wiki/Authentication) page. Furthermore, Trellis authentication can tie into any standard OIDC identity provider.

After a client is authenticated and a WebID is assigned to the agent, Authorization decisions can be controlled with WebAC, an RDF vocabulary for defining access to resources. For more information and examples, please visit the [Authorization](https://github.com/trellis-ldp/trellis/wiki/Authorization) page.

## External integrations

Trellis does not do everything. There will naturally be a desire to make use of external systems, such as a search engine or a triple store. Trellis makes it easy to support real-time integrations of such external components by [publishing a notification](https://github.com/trellis-ldp/trellis/wiki/Notifications) every time a resource is added, modified or deleted. These notifications conform to the [Activity Streams 2.0 specification](https://www.w3.org/TR/activitystreams-core/).
