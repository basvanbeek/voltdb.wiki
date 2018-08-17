## Basics

Clients need to:
 - create connections to VoltDB servers
 - call procedure
 - receive a response that may consist of multiple tables
 - provide an API for the application to read the records from the response tables
 - handle errors (loss of connection, timeouts, SQL errors, rollbacks)

## The Wire Protocol

The binary coding used for messages between a client and VoltDB servers.

See the document: [VoltDB Client Wire Protocol](http://downloads.voltdb.com/documentation/wireprotocol.pdf)

## Client Affinity

Client affinity is an optimization for minimizing latency.

The client can have multiple connections, and should try maintain one connection to each host in the cluster. Each procedure call must be sent to the cluster once, using one of these connections. Some clients use a round-robin approach to distribute procedure calls across these connections, which is a good default approach. However, most procedure calls are to partitioned procedures, which will only need to run within one partition on the database. Each partition has essentially a queue for the incoming procedure calls that is maintained on one of the hosts in the cluster. This is referred to as "mastership". Using a round-robin approach, most of the requests will be received on a host that does not have mastership for the partition. The host parses the request and determines which partition it will go to, and which host is the master for that partition. It then routes the request to the master/queue on the right host. That host doesn't have to re-parse the request, it goes directly into the queue, but the response will have to be sent back to the host that received the request, to be sent back to the client. These two extra network hops add to the latency of the response. Client affinity is an optimization where the client determines which host has the mastership for the partition that the request needs to go to, so each procedure call is sent to the most appropriate host and these additional network hops are minimized if not eliminated.

Client needs to know:
 - which host in the cluster has mastership for each partition
 - how to determine for each procedure call:
    - what is the procedure
    - is this a partitioned procedure
    - which input parameter is the partitioning key
    - what is the type of that parameter (integer or string)
    - implement "the hashinator" and use it to get the partition id for a given partitioning key
        - "the hashinator" uses a consistent hashing algorithm that works in two parts:
        1. hash the value to one of 16384 tokens
        2. look up the partition_id for the given token. This table is maintained by the database, but the client can subscribe to it and receive updates if/when the assignments change

When client affinity is enabled, the client must maintain two lookup tables in memory. One is the assignment of partition mastership to hosts. The other is the mapping of tokens to partitions. Each of these can change over time. The first can change if a node fails, or if nodes are added elastically to the cluster. The second only changes when nodes are added elastically to the cluster, but it changes many hundreds of times throughout the "rebalancing" stage of elastically adding the nodes. During this "rebalancing" stage, it is to be expected that the updates to the mapping of tokens to partitions may lag behind the latest state within the cluster, and so client affinity may not be effective for all of the requests during rebalancing, but generally the changes affect a few tokens at a time, so it shouldn't affect a high percentage of the requests. It may be possible to "subscribe" to changes to these mappings, or at least the client can periodically poll the database for changes.

The best way to learn exactly how these features work may be to read the java client code, but hopefully this helps explain the concept.

On a 3-node cluster, with k=1 and sitesperhost=2, I get this topology:

```sql
1> exec @Statistics TOPO 0;

Partition  Sites     Leader 
---------- --------- -------

         0 1:0, 2:0  1:0    

         1 1:1, 2:1  2:1    

         2 0:0, 1:2  1:2    

         3 0:1, 1:3  0:1    

         4 0:2, 2:2  2:2    

         5 0:3, 2:3  0:3    

     16383 0:4       0:4    



(Returned 7 rows in 0.01s)

HASHTYPE  HASHCONFIG                     

--------- -------------------------------

ELASTIC   000040008000000000000005800... 
```

For client affinity, you want to build a map from the PARTITION_ID to the HOST_ID that is the leader:

```sql
Partition  Sites     Leader 
---------- --------- -------

         0 1:0, 2:0  1:0     
```
Leader is made up of <host_id>:<site_id>
This line means partition_id 0 requests should go to host_id 1

 
You can get the mapping of HOST_ID to hostname or IP address and port from @SystemInformation OVERVIEW:

exec @SystemInformation OVERVIEW;

HOST_ID  KEY                       VALUE                          

-------- ------------------------- -------------------------------

       0 IPADDRESS                 10.10.182.51                   

       0 HOSTNAME                  Ballard-MBP                    

       0 CLIENTINTERFACE                                          

       0 CLIENTPORT                21212          


From @Statistics TOPO, you also get a second table with the HASHTYPE and HASHCONFIG.

HASHTYPE  HASHCONFIG                     

--------- -------------------------------

ELASTIC   000040008000000000000005800... 


ELASTIC means that the value needs to be Murmur hashed to a token. There is an alternative (rarely used and no longer supported in v8), I'm not sure what the HASHTYPE string would be, but that would use the older mod function to hash the value directly to a partition.

The HASHCONFIG is a byte[] that contains the mapping of tokens to partitions. You probably need to read HashinatorLite.java source code to see exactly how it reads this byte[] and creates a map. There may be a header that contains some metadata followed by (token,partition_id) pairs. Also, note that HashinatorLite.java creates a map not from the token values to the partition_ids directly, but from the token values to the offset in the byte[] where the partition_id can be read. This enables changes to the topology to be applied by replacing the byte[] with the new one. The positions of the tokens within the array never change, only the partition_id values within the byte[] change. It would certainly work to use a direct mapping to partition_id, but then when the topology changes the map would need to be completely rebuilt. The way HashinatorLite.java does it is more efficient for a dynamically changing topology, which occurs frequently during the "rebalancing" process after nodes have been elastically added to a cluster.

The other thing needed is for a procedure call, it needs to know whether it is partitioned and if so, which parameter value to hash. Here is an example:

```sql
3> create table FOO (id integer not null, msg VARCHAR(10));

4> partition table foo on column id;

5> create procedure p partition on table foo column id as insert into foo (id, msg) values (?,'HELLO');

6> create procedure s as select * from foo order by id;


9> exec @SystemCatalog procedures;

PROCEDURE_CAT  PROCEDURE_SCHEM  PROCEDURE_NAME  RESERVED1  RESERVED2  RESERVED3  REMARKS                         PROCEDURE_TYPE  SPECIFIC_NAME 

-------------- ---------------- --------------- ---------- ---------- ---------- ------------------------------- --------------- --------------

NULL           NULL             FOO.insert      NULL       NULL       NULL       {"partitionParameter":0,"partitionParameterType":5,"readOnly":false,"singlePartition":true}               0 FOO.insert    

NULL           NULL             p               NULL       NULL       NULL       {"partitionParameter":0,"partitionParameterType":5,"readOnly":false,"singlePartition":true}               0 p             

NULL           NULL             s               NULL       NULL       NULL       {"readOnly":true,"singlePartition":false}               0 s             
```


This should get mapped so that for each procedure, the client knows if it is singlePartition or not, and if it is singlePartition, which parameter is the partition key value, and what is its type.

With all of this information, it is then possible for the client to:
1. look up the procedure name
    1. If it's partitioned, get the partition parameter number and type
        1. get the value of this parameter
        2. Hash it using Murmur hash to get the token (see HashinatorLite.java for exactly how).
        3. look up the token in the map and get the partition_id
    2. If it's not partitioned, it will go to partition_id 16383 (which represents the multi-partition initiator).
2. look up the partition_id in the map to get the host_id
3. Send the request to that host_id

That is basic client affinity.

The other complications are:
- If a node fails, you not only lose connection to it, but the TOPO mapping will need to be updated. Any partitions where that host was the leader will be assigned to a new leader.
- If a node or nodes are being added, much of this is in flux
when they are first added it will create a new set of partitions, and assign leader hosts for those partitions.
    - Initially, the HASHCONFIG will not map any tokens to the new partitions.
    - Gradually over the course of the "rebalancing" process, the database will be moving records from existing partitions to new partitions, and will simultaneously update the HASHCONFIG to update the mapping of tokens to partitions. It is beneficial if the implementation only has to replace the HASHCONFIG byte[] and doesn't need to re-parse it or rebuild any maps.

Ultimately, client affinity is an optimization that improves latency. It is still valid to send any request to any node.