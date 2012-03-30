# Terminology

_PARTITION_: A partition is a logical subset of each partitioned table's rows. For example, if Table T has rows (A, B, C, D), partition 1 contains the subset (A, C) and partition 2 contains rows (B, D).

_PARTITION REPLICA_: A partition replica is a physical instantiation of a partition and its data (tables, indexes, and materialized views). A database typically contains multiple partition replicas for each partition.

_SITE_: A synonym for partition replica.

_K-FACTOR_: K-factor is the partition replication factor. A partition is replicated (k + 1) times. A database can survive (k) node failures without loss of data availability.

_NODE_: A node is a computer running a VoltDB database process. Each node contains one or more partition replicas.
 
_CLUSTER_: The collection of nodes comprising a VoltDB database.

* All VoltDB nodes run identical software. Each node is capable of receiving a transaction request, initiating a transaction, routing a transaction to the required partition replicas and executing stored procedures and SQL.

* 