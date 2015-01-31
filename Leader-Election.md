Leader elections are perhaps the simplest feature of Copycat, but often one of the most useful as well. One of the more
significant challenges faced by many distributed systems is coordinating leadership among a set of nodes. Copycat's
simple Raft based leader election implementation allows users to elect a leader within a resource cluster and then
use Copycat's messaging and remote execution features to react on that leader election.

Note that the leader election resource type simply wraps the resource `Cluster` based `LeaderElection` API. In reality,
all Copycat resources participate in elections, and resource elections can be accessed via each respective resource's
`Cluster`.

### Creating a leader election

To create a `LeaderElection` via the `Copycat` API, add the `LeaderElectionConfig` to your `CopycatConfig`.

```java
CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addElectionConfig("election", new LeaderElectionConfig());
```

By default, leader elections use an in-memory log - `BufferedLog`. Since leader elections only use a lightweight
implementation of the Raft election algorithm to elect leaders, persistent logs are unnecessary for most use cases.

Once the leader election has been defined as a cluster resource, create a new `Copycat` instance and get the leader
election. To register a handler to be notified once a node has become leader, use the `addListener` method.

```java
Copycat copycat = Copycat.create("tcp://123.456.789.0", config);

copycat.open()
  .thenCompose(c -> c.leaderElection("election").open())
  .thenAccept(election -> {
    election.addListener(member -> System.out.println(member.uri() + " was elected leader!");
  });
```

Alternatively, users can use the `LeaderElection` API as a standalone service by adding the `copycat-leader-election`
module as a direct dependency:

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-leader-election</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

The `LeaderElection` interface exposes a static factory method for creating standalone leader election instances:

```java
ClusterConfig cluster = new ClusterConfig()
  .withMembers("tcp://123.456.789.0:5000", "tcp://123.456.789.1:5000", "tcp://123.456.789.2:5000");

LeaderElection.create("election", cluster).open().thenAccept(election -> {
  election.addListener(member -> {
    System.out.println(member.uri() + " was elected leader!");
  });
});
```