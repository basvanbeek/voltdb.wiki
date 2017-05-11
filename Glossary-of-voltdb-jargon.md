## Terminology

_PARTITION_: A partition contains a logical subset of each partitioned table's rows. For example, if Table T has rows (A, B, C, D), partition 1 contains the subset (A, C) and partition 2 contains the subset (B, D).

_PARTITION REPLICA_: A partition replica is a physical instantiation of a partition and its data (tables, indexes, and materialized views). A database typically contains multiple partition replicas for each partition.

_SITE_: A synonym for partition replica.

_K-FACTOR_: K-factor is the partition replication factor. A partition is replicated (k + 1) times. A database can survive (k) node failures without loss of data availability.

_NODE_: A node is a computer running a VoltDB database process. Each node contains one or more partition replicas. This is often interchangeable with "host" or "process".
 
_CLUSTER_: A cluster comprises nodes that form a single VoltDB database.

### VoltDB Database Replication Terms

_MASTER_: A cluster that is a VoltDB Database Replication source for a remote cluster.

_REPLICA_: A cluster that is a VoltDB Database Replication destination / sink.