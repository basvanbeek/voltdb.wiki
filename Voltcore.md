Voltcore encapsulates the basic cluster topology, socket mesh, and distributed coordination service used by Volt. VoltCore is separable from VoltDB - it has no dependencies (with 1 or 2 minor exceptions) on the database and is intended to remain dependency free.

VoltCore provides distributed coordination by embedding a ZooKeeper server and client pair at each node. The database (or other Voltcore clients) can use standard ZooKeeper interfaces and programming patterns to resolve their distributed problems. It drives updates to the internal instance of ZooKeeper using the preIV2 transaction scheduling mechanism. The preIV2 transaction scheduling mechanism is used because it is currently more flexible WRT to topology changes then ZooKeeper's own distributed agreement mechanism.

VoltCore also provides a mailbox system that can be used to generate globally addressable mailboxes with unique IDs that are never reused. Mailboxes are non-blocking for both send and receive and provide ordered but unreliable message delivery to each remote mailbox. A single underlying socket is used so technically the ordering guarantee spans each host, but that is not something guaranteed by spec. Mailbox ids are 64-bit longs containing a 32-bit host id and 32-bit site id. These IDs can be formatted for presentation using helper functions in org.voltcore.utils.CoreUtils. The IDs start at 0 and the -1 site id is reserved for the internal ZooKeeper server.

### What is VoltNetworkPool and how do I use it?
VoltNetworkPool is the message oriented NIO implementation used internally by VoltCore to drive mailbox messaging. VoltNetworkPool is backed by a fixed size pool of threads that is configurable but defaults to number of hardware threads / 2. SocketChannels can be registered with the pool along with an InputHandler. Most InputHandler implementations extend VoltProtocolHandler which assumes 4-byte signed big endian length prefixed messages that are less than 50 megabytes.

Register returns a Connection object that can be used to enabled/disable read selection and retrieve a WriteStream object. The WriteStream object provides non-blocking asynchronous writes that buffer in memory indefinitely. The  WriteStream manages enabling/disabling write interest internally. There is some functionality for monitoring write queue depths in order to detect TCP backpressure. WriteStream is thread safe and writes messages to the underlying socket in the order they are received. The combination of VoltProtocolHandler and WriteStream ensures atomic (but not reliable) message delivery

The NIO implementation is scalable with no global locks or shared fields (including statistics), but is not necessarily more performant than a BIO alternative.

### What version of zookeeper is used and where do I find the javadocs for it?
ZooKeeper version 3.3.3. The voltcore integrated source is in <code>voltdb/third_party/java/src/org/apache/zookeeper_voltpatches</code>. ZooKeeper java doc is online at: http://zookeeper.apache.org/doc/r3.3.3/api/org/apache/zookeeper/ZooKeeper.html

You should start by learning about the ZooKeeper data model and client interface as described at http://zookeeper.apache.org/doc/trunk/zookeeperProgrammers.html

Now you are ready to learn how ZooKeeper is incorporated into VoltCore. VoltCore does not reuse any of the transaction scheduling or cluster membership code from ZooKeeper. In VoltCore every HostMessenger has an AgreementSite which is equivalent to a single replicated partition in pre-IV2 volt. Instead of having a partition that contains an execution engine the agreement site contains a ZooKeeper client, the ZooKeeper server interface, and a ZooKeeper data tree. The server interface converts requests from the ZooKeeper client into POJOs that AgreementSite processes.

The agreement site uses Volt's pre-IV2 initiation scheme to schedule the operation at all hosts in the cluster. This is the higher latency restricted priority queue with heartbeating version of Volt that executes operations in serializable timestamp order. Read and write operations are all scheduled globally (and even transmitted remotely I believe), but reads are only executed at the originating agreement site.

There are two stronger guarantees in VoltCore's implementation of ZooKeeper.

The client interface cannot be partitioned from the ZooKeeper server. That means it is always readable and there is no need for reconnection/retry logic.
Transactions are globally ordered (even reads) so if process A does a write it is guaranteed that the write will be visible to process B. I believe that ZooKeeper short circuits reads and offers a stale read.
ZooKeeper latency is high (5 millis) and likely to be made higher as we gear towards working with larger clusters. You should avoid using ZooKeeper from within fast path code including system procedures that use ZK for coordination. ZooKeeper supports asynchronous operations so you can batch writes/reads using the Future like objects in org.voltcore.ZKUtil and you should use that to manage latency.

### Can I use the ZooKeeper CLI with VoltCore?
Yes you can use the ZooKeeper client from ZooKeeper 3.3.3 and likely earlier/older versions. ZooKeeper in Volt is hard coded to only bind to localhost so you won't be able to connect remotely. We try to always use JSON for node values to ensure that ZK nodes are human readable/writable, but there are one or two things using hand coded binary serialization.

You do need to be careful because we are not taking advantage of authentication and permissions in ZooKeeper.

### What if any interface contracts voltcore meets around ordering zookeeper updates when nodes fail.
A: Voltcore resolves socket and node failures and then drives updates to ZK. ZK consumers will see the results of node failure after voltcore has resolved a new topology. There is no direct visibility into what failed, but you can deduce what happened by the disappearance of ephemeral nodes. When the ephemeral nodes of host are deleted it is done atomically so you can't see a partial set of that host's ephemeral nodes. However publishing multiple nodes is never atomic in the version of ZK we are using so you have to think carefully when choosing how to publish state to ZooKeeper.

### What/any cluster mesh-state is guaranteed when voltcore users witness topology changes and what is the expected way of witnessing topology changes?
VotCore doesn't provide any external visibility into topology and topology changes directly. VoltCore does use ZooKeeper internally and the paths are leaked and accessible outside of VoltCore, but they shouldn't be accessed. They are all stored under the path "/core" (see org.voltcore.zk.CoreZK). In order to gain visibility into what is in the cluster applications are expected to publish persistent and ephemeral nodes and then add watches to those nodes. You can race to create persistent parents nodes and then set child watches on those parent nodes to monitor for changes.

We have found that it is useful to use persistent nodes to track entities joining the cluster and ephemeral nodes to detect them leaving. The right way to do this is to create the ephemeral node first which is not detected by other members of the cluster and to then create a persistent node. Once the persistent node is detected by the watchers they can also start watching the ephemeral node for current state.

Entities that have left will orphan their persistent nodes leaving a log of things that were once part of the cluster. The problem with only using ephemeral nodes to track membership is that it makes it difficult for surviving entitities to agree on what has failed because it possible for only some entities to have witnessed another entitity joining/leaving due to the snapshot vsibility that applications have of ZK nodes. This is an issue when peer to peer agreement is necessary (as opposed to master slave fail-over). By leaving persistent nodes behind you have a log structured visibility of all the events that led to the current point in time.

### Can a message from a dead-host be delivered after an ephemeral node for that host has been removed? What contract does voltcore implement around delivering messages from dead?
Currently there is no guarantee that no more messages will be delivered after the hosts ephemeral nodes are deleted, but it is very unlikely. If the socket is closed due to an error (remote hangup, exception processing message) then there will be no late messages. If the socket is closed due to a timeout then presumably the timeout has occurred because the node/link has failed, but there is a race there. There is a race because the socket is closed asynchronously with scheduling the transaction to delete the ephemeral nodes.

### What MessagingException means and what delivery contracts voltcore implements. What happens to undeliverable messages sent to non-existing (invalid hsid or unreachable hsid) HSId? What happens to messages sent before/during a failure?
A: Mailbox implements ordered but unreliable delivery. Message deliver will happen in the order of the sends however at any point the remote destination can become permanently unreachable. Mailbox.send() will not complain if addressing an unreachable destination. Use ephemeral ZK nodes to detect the failure of remote hosts or heartbeating if you are concerned that the remote host won't fail cleanly.

### What's synced as part of voltcore during startup?
At startup VoltCore syncs the entire ZooKeeper database from the existing cluster. All persistent and ephemeral nodes will be visible after joining. 

### What's the relationship between site tracker and zookeeper
A: SiteTracker is populated by MailboxTracker. MailboxTracker is a standard client of ZK. It watches a db/mailboxes nodes and rebuilds instances of SiteTracker as the ZK data changes.

### How does a new developer discover what's in zookeeper?
A: Most data in ZK is human-readable; however, there is limited documentation of the meaning and use of the various ZK nodes. All ZK nodes (by coding standards) should be given string constants expressed in VoltZK.java. VoltCore maintains its own set of constants for its internal use in org.voltcore.zk.CoreZK. VoltCore's internal nodes should not be accessed from applications built on top of VoltCore even though this is not enforced.

### Can watches run concurrently with each other on the same node? What kind of work can be done in a watch callback - what thread does the callback run in.
A: No. There is only one watch event thread. It is bad hygiene to rely on this. You should provide your own serialization (perhaps via a single threaded executor service?) if that's important. You also want to fork handling the event to your own thread so you don't risk deadlocking the cluster and delaying event delivery by the watch thread.

### What utilities have we built on top of ZooKeeper?
The biggest utility in Volt is SiteTracker/MailboxTracker/MailboxPublisher which is used to publish Volt's application level membership information. It contains a mapping of execution sites to partitions as well as sets containing site ids for various other agents and daemons.

In org.voltcore.zk.ZKUtil there are some callback implementations that are basically Futures. You can issue multiple requests and aggregate the callbacks in a list and then walk the list processing the response for each callback. There are some untested methods for uploading larger blobs into ZKUtil which need to be removed.

There is also a LeaderElector class in org.voltcore.zk that can be used manage leader election. We have found that it is best to do distributed coordination by electing a master and serializing all state through the master. If one master is a bottleneck you should shard the process across multiple non-overlapping masters. For leader election to work it should be the new masters responsibility to acquire mastership so the leader elector does not notify non-leaders of mastership changes. Your process should designate a specific node for followers to watch for mastership changes. This prevents the master from receiving messages destined for a master before it has been notified that it is the leader.

Another utility in org.voltcore.zk is MapCache which caches the children of a node as an immutable map. Each child node has a JSON object as it's value. This is a more generic version fo SiteTracker/MailboxTracker/MailboxPublisher. SiteTracker is a much more enriched domain specific interpretation of the output of a MapCache (although it is not currently implemented on top of MapCache).

### How else are we using ZK?
Scattered through the code we are using ZK to create all the synchronization mechanisms you can think of. Semaphores, barriers, locks, countdown latches. We aren't using third party wrappers to implement these primitives and they are mostly hacked together. This not meant to be a list, just a pointer to an example of how some complex behaviors are implemented on top of ZK (and not well in this case).

You can get a sense of what is out there by reading org.voltcore.zk.CoreZK and org.voltdb.VoltZK. Constants there defines a variety of paths in ZK that are parent paths, sentinel nodes and such.

One example is snapshot truncation. There is a hardcoded path for a snapshot truncation request that indicates that a some node desires that a truncation snapshot occur as soon as possible. The SnapshotDaemon that is currently a master (also a hacked together leader election) monitors for that node and attempts to start the truncation snapshot. Once the truncation snapshot is initiated the value of the truncation snapshot request node is set to indicate the txnid of the truncation snapshot. 

The SnapshotSaveAPI also uses ZK nodes to keep track of how many nodes are still snapshotting and the last node to finish snapshotting creates a node indicating the completion of the snapshot.

SnapshotCompletionMonitor monitors for new completed snapshot nodes and then invokes callbacks for interested parties. For snapshot truncation the txnid of the snapshot is used to know if the completed snapshot was a truncation snapshot and the log is truncated after the txnid.