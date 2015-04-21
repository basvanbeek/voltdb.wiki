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
* {The component formerly known asSimpleDTXNInitiator} - the top half of the transaction manager that assigns transaction ids, correlates and de-dupes replicated responses, and runs the per-node portion of the transaction ordering protocol.

There are additional components that participate in cluster and node management:

* {ZK} - a modified [Apache Zookeeper](http://zookeeper.apache.org/) that runs in-process with VoltDB that provides a common ZK data model to all VoltDB Nodes.
* {RealVoltDB} - the topmost global context. RealVoltDB is a global singleton that contains the real main() method for VoltDB and exposes references to the other global components.

### Bottom-half

The bottom half of the system comprises one or more independent ExecutionSites. Each ExecutionSite is serviced by a dedicated Java thread.

* {ExecutionSite} - exclusively owns one partition replica. The site runs stored procedures and it processes multi-partition work units (for example parts of SQL queries) that require access to the associated partition replica. Partition replicas are sometimes informally referred to simply as partitions. Each partition replica contains a part of the user data in the database. It is a replica in that multiple copies of the exact same part of the user data can be stored and actively operated on, on different nodes to increase the reliability of the system. For example, if a node becomes disconnected from the network, the Execution Sites on other nodes that own the replicas of the lost node's partitions continue to process transactions, effectively "covering for" the lost node until it can be reconnected and its partition replicas brought up to date with those on the surviving nodes. An ExecutionSite owns a single {RestrictedPriorityQueue}, which runs the per-partition-replica part of transaction ordering protocol.
While most user data is stored identically on only a fraction of a cluster's partition replicas, small amounts of commonly accessed data can also be specified for identical storage on ALL partitions to improve the performance of certain join queries.
* {ExecutionEngine} - the  C++ storage and SQL implementation.

## User and API visible classes

Users extend {VoltProcedure} when writing their own stored procedures. Stored procedures declare one or more parameterized SQL statements as {SQLStmts}. {VoltTable} and {VoltTableRow} provide an iterable results-set implementation to process data returned by a SQL query to the code of the stored procedure running on an ExecutionSite or to the client process that invoked a stored procedure from outside the cluster.

Client processes typically call into language-specific libraries (aka "drivers") that implement the VoltDB Wire Protocol (todo: link) used to communicate with the cluster. The Java implementation of the serialization required by that protocol is implemented by {FastSerializer}. (todo: link to python and C implementations?). 

In past releases, users ran {VoltCompiler} to process a project XML file and stored procedure class files into a VoltDB catalog jarfile. More recent releases use a more traditional approach of dynamically executing DDL statements, and loading stored procedure jar files referenced by those statements.  The {VoltCompiler} processes the stored procedures in these jar files using {org.voltdb.planner.QueryPlanner} to prepare plans for {SQLStmts} extracted from user stored procedures.

## A Note on Query Plan Execution

Plans are organized as a list or tree of plannodes that are serialized into the C++ ExecutionEngine where they drive the processing of the stored user data.

The processing proceeds in stages that include scanning tables and indexes, filtering, matching, and calculating aggregations. For some queries that cannot be satisfied by the data on a single partition replica, the plans are partially dismantled into PlanFragments. Each PlanFragment is a unit of work that can be completed independently by an ExecutionSite either because it processes only the data in its partition replica or because other data has been transmitted to that ExecutionSite as the intermediate result of an earlier PlanFragment. So, every PlanFragment starts with a scan of local partition data and/or data received from other ExecutionSites and ends with transmission of a result. That result may either be a partial result sent to an ExecutionSite for further processing in the next PlanFragment or a final result sent to the client process.  

By default, data processing within a PlanFragment currently proceeds in batches. For example, all of the data from a table or from a range within an index will be filtered, and then all aggregated, and then all sorted, and then all transmitted to the client process or to the ExecutionSite of the next PlanFragment. An alternative default approach of processing individual rows or small sets of rows "end to end" through several stages of processing before returning to do the same with the next row(s) is under consideration. There are natural limitations to this approach as some kinds of processing, like sorting, can only pass data to the next processing step when it has processed all of the rows. Even within such limitations, it is hoped that more granular processing will lower the temporary memory footprint of many common queries and that the contrary cases and any processing costs of the more frequent "context switches" between one processing phase and the next will be manageable. 

Over time, even as the alternative was being considered and prototyped, several special case exceptions were implemented to the default batch processing. Each exception is typically represented by an "inline plan node" that represents an incremental processing step that post-processes each result row of an underlying batch operation. This has a similar effect to the alternative explained above and has "evolved" into what may turn out to be a viable long-term alternative that does not require a widespread refactoring.