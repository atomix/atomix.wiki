Copycat is a distributed coordination framework built on the
[Raft consensus protocol](https://raftconsensus.github.io/). Copycat facilitates numerous types of strongly consistent
distributed data structures - referred to as [resources](resources) - based on a replicated log. Each Copycat
cluster can support multiple resources, and each resource within a cluster runs a separate instance of the consensus
algorithm to perform leader election and log replication.

The Copycat [cluster](the-copycat-cluster) consists of a core set of [active members](the-copycat-cluster/#active-members) which
participate in the [Raft leader election and replication protocol](architecture/#strong-consistency-and-the-raft-consensus-algorithm)
and perform all synchronous replication. Additionally, the cluster may contain a set of additional
[passive members](the-copycat-cluster/#passive-members) which can be added and removed from the cluster dynamically. While active members
participate in replication of logs via Raft, passive members
[perform replication asynchronously using a simple gossip protocol](architecture/#eventual-consistency-and-copycats-gossip-protocol).

The following image demonstrates the relationship between active and passive members in the Copycat cluster:

![Copycat cluster](http://s8.postimg.org/5dm2xzbz9/Copycat_Cluster_New_Page.png)

Active members participate in synchronous log replication via the Raft consensus protocol and ultimately gossip
committed log entries to passive members, while passive members gossip among each other.

For more information on Copycat's leader election and replication implementation see the in depth explanation of
[Copycat's architecture](architecture).

In addition to supporting multiple resources within the same cluster, Copycat supports different cluster configurations
on a per-resource basis. This allows Copycat's resources to be optimized by partitioning resources and assigning
different partitions to different members in the cluster.

The following image depicts the partitioning of resources across the Copycat cluster:

![Copycat resources](http://s15.postimg.org/56oyaa7cr/Copycat_Resources_New_Page.png)

Each [resource](resources) in the cluster has its own related logical `Cluster` through which it communicates with
other members of the [resource's cluster](resources/#resource-clusters). Just as each resource performs replication for its
associated [log](architecture/#logs), so too does each resource cluster perform leader elections independently of other resources
in the cluster. Additionally, Copycat's global and resource clusters can be used to send arbitrary messages between
members of the cluster or execute tasks on members remotely.