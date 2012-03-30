## Terminology

_PARTITION_: A partition contains a logical subset of each partitioned table's rows. For example, if Table T has rows (A, B, C, D), partition 1 contains the subset (A, C) and partition 2 contains the subset (B, D).

_PARTITION REPLICA_: A partition replica is a physical instantiation of a partition and its data (tables, indexes, and materialized views). A database typically contains multiple partition replicas for each partition.

_SITE_: A synonym for partition replica.

_K-FACTOR_: K-factor is the partition replication factor. A partition is replicated (k + 1) times. A database can survive (k) node failures without loss of data availability.

_NODE_: A node is a computer running a VoltDB database process. Each node contains one or more partition replicas.
 
_CLUSTER_: A cluster comprises nodes that form a single VoltDB database.

## Key Points

* All VoltDB nodes in a cluster run identical software. All nodes are peers. There are not routing nodes and storage nodes, or computation nodes and storage nodes - they're all the same.

* Each node has a TCP/IP connection to every other node. There is a fully connected socket mesh. Nodes communicate by sending messages over these sockets.

## A summary of key subsystems

Each node can divided roughly into a top-half and a bottom-half. The top-half is responsible for I/O, inter and intra node communication, and the top half the transaction ordering protocol. The bottom half is responsible for transactionally running stored procedures, executing SQL and storing user data.

The major sub-systems of the top-half are:

* {VoltNetwork} - a network I/O pool and socket selector implemented with Java NIO
* {ClientInterface} - logic to accept, authenticate and authorize client connections and stored procedure invocations.
* {SimpleDTXNInitiator} - the top half the transaction manager that assigns transaction ids, correlates and de-dupes replicated responses, and runs the per-node portion of the transaction ordering protocol.

The major sub-systems of the bottom-half are:

* {ExecutionSite} - exclusively owns one partition replica. Runs stored procedures and processes multi-partition work units that require access to the associated partition replica. Owns a single {RestrictedPriorityQueue}, which runs the per-partition-replica part of transaction ordering protocol.
* {ExecutionEngine} - the  C++ storage and SQL implementation.