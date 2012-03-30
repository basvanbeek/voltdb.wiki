## Key Points

* All VoltDB nodes in a cluster run identical software. All nodes are peers. There are not routing nodes and storage nodes, or computation nodes and storage nodes - they're all the same.

* Each node has a TCP/IP connection to every other node. There is a fully connected socket mesh. Nodes communicate by sending messages over these sockets.

## A summary of key subsystems

Each node can be divided roughly into a top-half and a bottom-half. The top-half is responsible for I/O, inter and intra node communication, and part of the transaction ordering protocol. The bottom half is responsible for transactionally running stored procedures, executing SQL and storing user data.

The major sub-systems of the top-half are:

* {VoltNetwork} - a network I/O pool and socket selector implemented with Java NIO
* {ClientInterface} - logic to accept, authenticate and authorize client connections and stored procedure invocations.
* {SimpleDTXNInitiator} - the top half the transaction manager that assigns transaction ids, correlates and de-dupes replicated responses, and runs the per-node portion of the transaction ordering protocol.

The major sub-systems of the bottom-half are:

* {ExecutionSite} - exclusively owns one partition replica. Runs stored procedures and processes multi-partition work units that require access to the associated partition replica. Owns a single {RestrictedPriorityQueue}, which runs the per-partition-replica part of transaction ordering protocol.
* {ExecutionEngine} - the  C++ storage and SQL implementation.