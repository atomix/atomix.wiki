The Copycat cluster is designed not only to support leader election and replication for Copycat and its resources, but
it also serves as a general messaging utility for users as well. At the center of Copycat's cluster is the
*cluster coordinator*. The coordinator is responsible for managing communication and resources throughout the cluster.
Each `Copycat` or standalone log instance contains a single `ClusterCoordinator` through which all resources
communicate. Resource clusters wrap the central cluster coordinator to provide resource-specific leader election and
messaging. This allows Copycat to support multiple contexts within the same cluster.

### Members

The Copycat cluster consists of two different types of members, [active](#active-members) and [passive](#passive-members). Copycat's
resource behavior differs on each member of the cluster according to the member type. Additionally, each Copycat
instance maintains several versions of the cluster configuration - one global version and a cluster for each
resource. This allows for a flexible replication model where different resources within the same Copycat cluster
operate completely independently from each other in terms of leader election and log replication.

### Active members

The core of the Copycat cluster consists of a set of *active members*. Active members are required, permanent, voting
members of the Copycat cluster. Active members are defined for each Copycat instance prior to startup:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0:5000", "tcp://123.456.789.1:5000", "tcp://123.456.789.2:5000");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addResourceConfig(...);

Copycat copycat = Copycat.create("tcp://123.456.789.0:5000", config);
```

By creating a Copycat instance with a URI that is defined as an active member in the cluster configuration, Copycat
knows that this is an active member of the cluster:

```java
assert copycat.cluster().member().type() == Member.Type.ACTIVE;
```

It is important that *all members of the Copycat cluster contain identical cluster configurations*. Note that this
cluster configuration identifies *only* the core active members of the Copycat cluster, and each cluster configuration
must specify at least one active cluster member. Members that are not represented in the cluster configuration are
known as [passive members](#passive-members).

Active members are distinguished from passive members in that they fully participate in log replication via the
[Raft consensus protocol](https://raftconsensus.github.io/). This means that only active cluster members can become
leaders, and only active members can serve as synchronous replicas to cluster resources.

Since each Copycat resource contains its own separate `Cluster`, Copycat allows the resource's active membership to
differ from the global Copycat cluster membership. This means that even though the Copycat cluster may consist of five
total nodes with three active member nodes, a resource can perform synchronous replication on only three of those nodes.
In that case, the resource's Raft algorithm would run on those three nodes, and an asynchronous gossip protocol would
perform replication to the remainder of the resource's cluster.

### Passive members

Passive members are members of the Copycat cluster that do not participate in synchronous replication via the Raft
consensus protocol. Instead, Copycat uses a simple gossip protocol to asynchronously replicate committed log entries
to passive members of the cluster.

Members are defined as nodes which are not represented in the Copycat cluster configuration. Thus, starting a `Copycat`
instance or any resource with a local member URI that is not contained within the provided `ClusterConfig` indicates
that the member is passive and should thus receive replicated logs passively:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0:5000", "tcp://123.456.789.1:5000", "tcp://123.456.789.2:5000");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addResourceConfig(...);

Copycat copycat = Copycat.create("tcp://123.456.789.4:5000", config);
```

By simply passing a URI that is not defined as an active member of the Copycat cluster, the Copycat instance becomes
a passive member of the cluster:

```java
assert copycat.cluster().member().type() == Member.Type.PASSIVE;
```

See below for more information on
[eventual consistency and Copycat's gossip protocol](architecture#eventual-consistency-and-copycats-gossip-protocol).

### Member states

Throughout the lifecycle of a Copycat cluster, passive members can join and leave the cluster at will. In the case of
passive members, Copycat does not distinguish between a member leaving the cluster and a member crashing. From the
perspective of any given member in the cluster, each other member of the cluster can be in one of three states at any
given time. These three states are defined by the `Member.State` enum:
* `ALIVE` - The member is alive and available for messaging and replication
* `SUSPICIOUS` - The member is unreachable and may have crashed or left the cluster voluntarily
* `DEAD` - The member is no longer part of the cluster

Just as cluster membership can differ across resources, so too can individual member states. Each member within a
resource cluster is guaranteed to also be present in the global Copycat cluster, but members in the Copycat cluster
may not be present in each resource cluster. This is because some passive members of the Copycat cluster may not have
opened all resources, and some resources may simply not be assigned to some active members of the cluster. Only once a
resource is opened on a passive member of the cluster will it join the resource's cluster and participate in
asynchronous replication via the [gossip protocol](architecture#eventual-consistency-and-copycats-gossip-protocol).

### Leader election

Leader election within the Copycat cluster is performed on a global and per-resource basis. Each Copycat cluster -
including the global cluster and per-resource clusters - maintains separate leader election state. Copycat provides
a simple API for listening for election events throughout the Copycat cluster.

To register an election listener for the entire Copycat cluster, use the `Copycat` instance's `Cluster`:

```java
copycat.cluster().election().addListener(result -> {
  System.out.println(result.winner() + " elected leader!");
});
```

Additionally, each resource contains the same method for accessing the resource specific cluster's election:

```java
copycat.stateMachine("my-state-machine").open().thenAccept(stateMachine -> {
  stateMachine.cluster().election().addListener(result -> {
    System.out.println(result.winner() + " elected leader!");
  });
});
```

### Direct messaging

Copycat uses a simple messaging framework to communicate between nodes in order to perform coordination, leader election,
and replication, and that framework is exposed to the user for each resource as well. Copycat's messaging framework
uses topics to route messages to specific message handlers on any given node.

To register a handler to receive messages for a topic, call the `registerHandler` method on the `LocalMember` instance.

```java
copycat.stateMachine("my-state-machine").open().thenAccept(stateMachine -> {
  stateMachine.cluster().member().registerHandler(message -> {
    return CompletableFuture.completedFuture("world!");
  });
});
```

Cluster message handlers must return a `CompletableFuture`. If the message is handled synchronously, simply return
an immediately completed future as demonstrated above. Otherwise, asynchronous calls to Copycat resources can be made
within the message handler without blocking the Copycat event loop.

To send a message to another member in the cluster, call the `send` method on any `Member` instance.

```java
copycat.stateMachine("my-state-machine").open().thenAccept(stateMachine -> {
  stateMachine.cluster().members().forEach(member -> {
    member.send("Hello").thenAccept(reply -> {
      System.out.println("Hello " + reply); // Hello world!
    });
  });
});
```

### Broadcast messaging

Copycat also allows the exposed `Cluster` to be used to broadcast messages to all members of the cluster. Note that
Copycat's broadcast functionality is *not* guaranteed, and Copycat makes no promises about either the order in which
messages will be delivered or even whether they'll be delivered at all.

Cluster-wide broadcast messages work similarly to direct messages in that they are topic based. To register a broadcast
message listener call `addBroadcastListener` on any `Cluster` instance:

```java
copycat.cluster().addBroadcastListener(message -> {
  System.out.println("Got message " + message);
});
```

To broadcast a message to all members of a cluster use the `broadcast` method on the `Cluster` instance:

```java
copycat.cluster().broadcast("Hello world!");
```

Note that broadcasts apply *only to the membership for the cluster on which the message was broadcast*. In other words,
broadcast messages will only be sent to `ALIVE` members of the cluster through which the message was sent. If you want
to broadcast a message to *all* of the members of the Copycat cluster, use the global `Cluster` which can be retrieved
through the `Copycat` instance.

### Remote execution

In addition to sending messages to other members of the cluster, Copycat also supports execution of arbitrary tasks on
remote nodes. For example, this is particularly useful for executing code on a resource's leader node once a leader has
been elected.

```java
Task<String> sayHello = () -> "Hello world!";

copycat.stateMachine("my-state-machine").open().thenAccept(stateMachine -> {
  stateMachine.cluster().election().addListener(result -> {
    result.winner().submit(sayHello).thenAccept(result -> {
      System.out.println(result); // Hello world!
    });
  });
});
```