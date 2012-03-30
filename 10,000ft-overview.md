## Key Points

* All VoltDB nodes in a cluster run identical software. All nodes are peers. There are not specific routing nodes, storage nodes, or computation nodes - they're all the same.

* Each node has a TCP/IP connection to every other node. There is a fully connected socket mesh. Nodes communicate by sending messages over these sockets.

* VoltDB is a Java program. However, SQL execution, table data storage, table indexes and views are implemented in C++ and accessed via JNI. All user data is stored on the native (non-Java-GC'd) heap.

## A summary of key VoltDB subsystems

Each node can be divided roughly into a top-half and a bottom-half. The top-half is responsible for I/O, inter and intra node communication, and the per-node aspects of the transaction ordering protocol. The bottom half is responsible for transactionally running stored procedures, executing SQL and storing user data.

### Top-half

The top half includes several per-node components. Each node instantiates a single instance of these sub-systems. Some of these components include their own thread-pool and interact through internal messaging queues; others are reentrant and allow concurrent access.

The major top-half components that participate in transactional work are:

> todo: link {ClassNames} to github file browser.

* {VoltNetwork} - a network I/O thread pool and socket selector implemented with Java NIO
* {HostMessenger} - provides a messaging abstraction that delivers {VoltMessages} to addressable {Mailbox} instances, possibly on remote nodes.
* {ClientInterface} - logic to accept, authenticate and authorize client connections and stored procedure invocations.
* {SimpleDTXNInitiator} - the top half the transaction manager that assigns transaction ids, correlates and de-dupes replicated responses, and runs the per-node portion of the transaction ordering protocol.

There are additional components that participate in cluster and node management:

* {ZK} - a modified zookeeper that runs in-process with VoltDB that provides a common ZK data model to all VoltDB Nodes.
* {RealVoltDB} - the topmost global context. RealVoltDB is a global singleton that contains the real main() method for VoltDB and exposes references to the other global components.

### Bottom-half

The bottom half of the system comprises one or more independent ExecutionSites. Each ExecutionSite is serviced by a dedicated Java thread.

* {ExecutionSite} - exclusively owns one partition replica. Runs stored procedures and processes multi-partition work units that require access to the associated partition replica. Owns a single {RestrictedPriorityQueue}, which runs the per-partition-replica part of transaction ordering protocol.
* {ExecutionEngine} - the  C++ storage and SQL implementation.

## User and API visible classes

Users extend {VoltProcedure} when writing their own stored procedures. Stored procedures declare one or more parameterized SQL statements as {SQLStmts}. {VoltTable} and {VoltTableRow} provide an iterable results-set implementation to process data returned by a SQL query or to the client that invoked a stored procedure.

Clients (aka "drivers") implement the VoltDB Wire Protocol (todo: link). The Java implementation of the serialization required by that protocol is implemented by {FastSerializer}. (todo: link to python and C implementations?). 

Users run {VoltCompiler} to process a project XML file and stored procedure class files into a VoltDB catalog jarfile. {VoltCompiler} uses {org.voltdb.planner.QueryPlanner} to prepare plans for {SQLStmts} extracted from user stored procedures.