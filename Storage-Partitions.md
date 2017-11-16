Trellis's stock (file-based) persistence implementation is designed in such a way that the data is partitioned into a configurable number of "buckets". These buckets are defined in the server's configuration file, so a client cannot simply create a bucket through the REST API.

In particular, that means that when Trellis serves a resource at `http://localhost:8080/`, that resource is actually read-only: its contents are pulled entirely from the configuration file. For example, the configuration might include:

```yaml
partitions:
    - id: repository
      binaries:
          path: /mnt/data/repository/binaries
      resources:
          path: /mnt/data/repository/resources
    - id: testing
      binaries:
          path: /mnt/data/testing/binaries
      resources:
          path: /mnt/data/testing/resources
```

In this case, the resource at `http://localhost:8080/` would include two triples pointing to `/repository` and `/testing`. Each of those would be considered a repository root. (One could consider the resource at `/` to be the "server root" as opposed to a "repository root")

The purpose of this design is two-fold. In particular, the aim is to make it easier to support both multi-tenancy and testing.

In both cases it is possible to make do with a single repository root using LDP containment as a means for partitioning the collection. That said, certain administrative tasks become more difficult. For instance, when testing, it is often desirable to simply remove an entire hierarchy of data. Using the REST API for this is inefficient, and since Trellis does not support recursive deletes, it can be complicated from a client's perspective. What isn't complicated is: `rm -rf /mnt/data/testing/resources` (a server admin would issue a similar cmomand for the binaries). And by doing that, the data of an entire partition is removed and one can then start fresh.

Likewise, for multitenancy, one of the important questions that a system administrator will ask is: how much space is each tenant using? By using basic LDP containment for this, it would be possible to derive an approximation by walking the entire repository tree, but again, this is slow and imprecise, especially when considering how resource versions might be stored. But with Trellis, an administrator can run this command: `du -cks /mnt/data/repository/*` and get a precise figure of how much space a given tenant uses.

There are also other possibilities, such as placing some partitions on fast (e.g. SSD) disks, while other partitions are placed on slower (e.g. SAN) disks. Or, one may chose to configure heterogeneous (per-partition) storage, placing the binaries of one partition on local disk and another partition in the public cloud.

By default, the Trellis application contains a single partition at `/repository`. That means that issuing a `PUT` request to `/other` will result in an error until a partition at `/other` is added to the configuration.

**Note** if additional partitions are added to the `trellis-app` configuration, one would need to also add corresponding information to the asynchronous processor.
