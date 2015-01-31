The Copycat project is structured as several Maven submodules.

The primary module for Copycat is the `copycat-api` module. The Copycat API module aggregates all of the resource
modules into a single API, and allows multiple distributed resources to be created within a single Copycat instance.

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-api</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

Additionally, the following resource modules are provided:
* `copycat-event-log` - A replicated log designed for recording event histories
* `copycat-state-log` - A replicated log designed for strongly consistent recording of state machine
  command histories
* `copycat-state-machine` - A replicated state machine framework built on top of `copycat-state-log` using proxies
* `copycat-leader-election` - A simple leader election framework built on top of `copycat-state-log`
* `copycat-collections` - A set of strongly consistent distributed collection APIs built on top of `copycat-state-log`

Each of the Copycat resource modules can be used independently of one another and independently of the high level
`copycat-api`.

#### Thread safety

All of Copycat's user-facing APIs are thread safe. Additionally, each of Copycat's [resources](resources) and their
related [clusters](resources#resource-clusters) are executed on a single thread-per-resource.

### Configuring the protocol

Copycat supports a pluggable protocol that allows developers to integrate a variety of frameworks into the Copycat
cluster. Each Copycat cluster must specific a `Protocol` in the cluster's `ClusterConfig`. For more information
see the section on [protocols](protocols).

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol());
```

Alternatively, users can override the default protocol by overriding `cluster-defaults.conf` with `cluster.conf`.

`cluster.conf`

```
protocol {
  class: net.kuujo.copycat.netty.NettyTcpProtocol
  send.buffer.size: 8192
  receive.buffer.size: 8192
}
```

Copycat core protocol implementations include [Netty](protocols#netty-protocol), [Vert.x](protocols#vertx), and [Vert.x 3](vertx-3).
Each protocol implementation is separated into an independent module which can be added as a Maven dependency.

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-netty</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

The `copycat-core` module also contains a `LocalProtocol` which can be used for multi-threaded testing. When using
the `LocalProtocol` for testing, you should use the same `LocalProtocol` instance across all test instances.

### Setting up the cluster

In order to connect your `Copycat` instance to [the Copycat cluster](the-copycat-cluster), you must add a set of
protocol-specific URIs to the `ClusterConfig`. The cluster configuration specifies how to find the *active* members -
the core voting members of the Copycat cluster - by defining a simple list of active members URIs. Passive members are
not defined in the cluster configuration. Rather, they are added dynamically to the cluster via a gossip protocol.
For more about active members see the section on [cluster members](the-copycat-cluster#active-members).

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new VertxTcpProtocol())
  .withMembers("tcp://123.456.789.0:1234", "tcp://123.456.789.1:1234", "tcp://123.456.789.2:1234");
```

Alternatively, users can configure the cluster by overriding the default cluster configuration with a `cluster.conf`
[Typesafe configuration](https://github.com/typesafehub/config) file:

`cluster.conf`

```
protocol {
  class: net.kuujo.copycat.vertx.VertxTcpProtocol
  connect.timeout: 30000
}

members: [
  "tcp://123.456.789.0:1234"
  "tcp://123.456.789.1:1234"
  "tcp://123.456.789.2:1234"
]
```

Note that member URIs must be unique and all members of the cluster must agree with the configured protocol. Member URIs
will be checked at configuration time for validity.

Because of the design of the [Raft algorithm](architecture#strong-consistency-and-copycats-raft-consensus-protocol), it is strongly
recommended that any Copycat cluster have *at least three active voting members*. Raft requires a majority of the
cluster to be available in order to accept writes. Since passive members don't participate in the Raft protocol, only
active members contribute towards this membership count. So, for instance, a cluster of three active members can
tolerate one failure, a cluster of five active members can tolerate two failures, and so on.

### Creating a Copycat instance

To create a `Copycat` instance, call one of the overloaded `Copycat.create()` methods:
* `Copycat.create(String uri)` - creates a Copycat instance with the file-based cluster configuration
* `Copycat.create(String uri, ClusterConfig cluster)` - creates a Copycat instance with a custom cluster configuration
* `Copycat.create(String uri, CopycatConfig config)` - create a Copycat instance with a custom configuration

Note that the first argument to any `Copycat.create()` method is a `uri`. This is the protocol specific URI of the
*local* member, and it may or may not be a member defined in the provided `ClusterConfig`. This is because Copycat
actually supports eventually consistent replication for clusters much larger than the core Raft cluster - the cluster
of *active* members defined in the cluster configuration.

```java
Copycat copycat = Copycat.create("tcp://123.456.789.3", cluster);
```

When a `Copycat` instance is constructed, a central replicated state machine is created for the entire Copycat cluster.
This state machine is responsible for maintaining the state of all [cluster resources](resources). In other words, it
acts as a central registry for other log based structures created within the cluster. This allows Copycat to
coordinate the creation, usage, and deletion of multiple log-based resources within the same cluster.

Once the `Copycat` instance has been created, you must open the `Copycat` instance by calling the `open` method.

```java
CompletableFuture<Copycat> future = copycat.open();
future.get();
```

When the `Copycat` instance is opened, all the [resources](resources) defined in the
[configuration](resources#configuring-resources) will be opened and begin participating in leader election and log replication.

### Accessing the Copycat cluster
Each `Copycat` instance contains a reference to the global `Cluster`. The cluster handles communication between
Copycat instances and provides a vehicle through which users can [communicate](the-copycat-cluster#direct-messaging) with other Copycat instances
as well. To get a copy of the Copycat `Cluster` simply call the `cluster` getter on the `Copycat` instance.

```java
Cluster cluster = copycat.cluster();
```

For more information on using the `Cluster` object to communicate with other members of the cluster see the section
on [the Copycat cluster](the-copycat-cluster).