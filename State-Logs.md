State logs are strongly consistent Raft replicated logs designed for persisting state. These logs are the basis of
Copycat's state machine and the data structures built on top of it. Whereas event logs are designed for time/size based
compaction, state logs support log compaction via snapshotting, allowing state to be persisted to the log and
replicated to other nodes in the cluster whenever necessary.

### Creating a state log

To create a state log, call the `stateLog` method on the `Copycat` instance.

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addStateLogConfig("state-log", new StateLogConfig()
    .withLog(new FileLog());

Copycat copycat = Copycat.create("tcp://123.456.789.0", config);

copycat.open().thenRun(() -> {
  copycat.<String>stateLog("state-log").open().thenAccept(stateLog -> {
    stateLog.commit("Hello world!");
  });
});
```

The `StateLog` interface exposes a static method for creating a standalone state log:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0:5000", "tcp://123.456.789.1:5000", "tcp://123.456.789.2:5000");

StateLogConfig config = new StateLogConfig()
  .withLog(new FileLog()
    .withFlushOnWrite(true));

StateLog<String> stateLog = StateLog.create("tcp:/123.456.789.0", cluster, config);
```

When a standalone state log is created via the `StateLog.create` static factory method, a `ClusterCoordinator` is
created and will be automatically shut down once `close` is called on the created `StateLog`.

The generic type - `T` - is the log entry type.

### State log configuration

Since state logs are designed to assist in managing state - including for Copycat's state machines and data structures -
it is strongly recommended that the state logs use persistent logs such as the `FileLog` and configure the log to
frequently flush the log to disk.

```java
StateLogConfig config = new StateLogConfig()
  .withFileLog(new FileLog()
    .withFlushOnWrite(true)
    .withSegmentSize(1024 * 1024 * 32));
```

The state log implementation uses the segment size to determine when to take snapshots. Once the log grows beyond a
single segment, the state log will take a snapshot and remove all but the first segment in the log. In order to prevent
performance issues from snapshotting too frequently, segments should not be made too small.

Alternatively, state log configurations can be defined by
[Typesafe configuration](https://github.com/typesafehub/config) files. Copycat resolves state log configurations
in the following order:
* `StateLogConfig` - the code based state log configuration can override all other configuration options
* User defined configuration file - the configuration resource specified when constructing a `StateLogConfig`,
  e.g. `new StateLogConfig("my-state-log")`
* `state-log` configuration resource - a `state-log.conf`, `state-log.json`, or `state-log.properties`
  file on the classpath
* `state-log-defaults.conf` - the state log defaults configuration file
* `resource` configuration resource - a `resource.conf`, `resource.json`, or `resource.properties` file on the classpath
* `resource-defaults.conf` - the resource defaults configuration file

To construct an event log configuration from a custom configuration file, simply specify the configuration resource
name in the `EventLogConfig` constructor:

```java
EventLogConfig config = new EventLogConfig("my-event-log");
```

### State commands

State logs work to alter state by applying log entries to registered state commands. Commands are operations which
alter the state machine state. When submitted to the state log, all commands (writes) go through the resource leader
and are logged and replicated prior to being applied to the command function.

To register a state command, use the `registerCommand` method.

```java
stateLog.registerCommand("add", entry -> data.add(entry));
```

### State queries

As you can see above state logs separate *read* operations from *write* operations, and for good reason. Write
operations require strong consistency and persistence, while read operations - which don't alter the state of the log -
can be performed without persistence. To register a read operation on the state log, use the `registerQuery` method:

```java
stateLog.registerQuery("get", index -> data.get(index));
```

Because of the flexibility of read-only operations, Copycat provides several consistency modes with which users can
trade consistency for performance and vice versa.
* `STRONG` - Guarantees strong consistency of all reads by performing reads through the leader which contacts a majority
  of nodes to verify the cluster state prior to responding to the request
* `DEFAULT` - Promotes consistency using a leader lease with which the leader assumes consistency for a period of time
  before contacting a majority of the cluster in order to check consistency
* `WEAK` - Allows stale reads from the local node

To specify the query consistency, simply pass an additional `Consistency` parameter to `registerQuery`:

```java
stateLog.registerQuery("get", index -> data.get(index), Consistency.FULL);
```

### Submitting operations to the state log

Once [commands](#state-commands) and [queries](state-logs#state-queries) have been registered on the log, commands and queries
can be submitted to the log. To submit a named operation to the log, call the `submit` method.

```java
stateLog.submit("add", "Hello world!");
```

The `CompletableFuture` returned by the `submit` method will be completed once the entry has been logged and replicated
on a majority of the resource's [active member](the-copycat-cluster#active-members) replicas.

### Snapshotting

Up until this point, if the state log were allowed to run unencumbered for a long enough period of time, presumably
your machines would run out of disk space for the log. Fortunately, the Raft algorithm has a mechanism for compacting
the state log: snapshots. By registering a snapshot handler on the state log, Copycat will periodically call the handler
and replace a portion of the log with the state returned by the snapshot provider. Then, in the event of a failure the
snapshot installer will be called to repopulate the state from the last snapshot.

To register a snapshot provider on the state log, use the `snapshotWith` methods:

```java
stateLog.snapshotWith(() -> data);
```

Any snapshot provider should be accompanied by a snapshot installer as well.

```java
stateLog.installWith(data -> {
  this.data = data;
});
```

Don't worry, Copycat will handle all the complexity of persisting, loading, and replicating snapshots. If you want to
see what can be built on top of the Copycat state log, see Copycat's replicated [state machine](state-machines)
implementation.