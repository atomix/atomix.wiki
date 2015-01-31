Each Copycat instance can support any number of various named resources. *Resource* is an abstract term for all of the
high level log-based data types provided by Copycat. Ultimately, each resource - whether is be an
[event log](event-logs), [state log](state-logs), [state machine](state-machines), or [collection](collections) -
is backed by a Raft replicated [log](architecture/#logs) that is managed by the Copycat cluster coordinator internally.

### Resource lifecycle

When a Copycat instance is created and opened, any resources for which the local `Copycat` instance is listed as a
replica will be opened internally and immediately begin participating in leader election and replication for that
resource. Leader election and replication for resources occur separately from the global Copycat cluster. Therefore,
the leader for a given resource may frequently differ from the global Copycat cluster leader. This ensures that Copycat
can maintain consistency across multiple resources within the same cluster.

### Configuring resources

Each of Copycat's resource types - `EventLog`, `StateLog`, `StateMachine`, etc - has an associated `Config` class.
This configuration class is used to configure various attributes of the resource, including Raft-specific configuration
options such as election timeouts and heartbeat intervals as well as resource specific configuration options. Each of
these configuration classes can be used to configure their respective resources when the resources are created

```java
EventLogConfig config = new EventLogConfig()
  .withSerializer(KryoSerializer.class)
  .withLog(new FileLog()
    .withSegmentSize(1024 * 1024));

EventLog<String> eventLog = copycat.eventLog("event-log", config);
```

Each resource can optionally define a set of replicas separate from the global cluster configuration. The set of
replicas in the resource configuration *must be contained within the set of active members defined in the cluster
configuration*. The resource's replica set defines the members that should participate in leader election and
synchronous replication for the resource. Therefore, in a five node Copycat cluster, if a resource is configured with
only three replicas, writes will only need to be persisted on two nodes in order to be successful.

```java
CopycatConfig config = new CopycatConfig()
  .withClusterConfig(new ClusterConfig()
    .withProtocol(new NettyTcpProtocol())
    .withMembers(
      "tcp://123.456.789.0:1234",
      "tcp://123.456.789.1:1234",
      "tcp://123.456.789.2:1234",
      "tcp://123.456.789.3:1234",
      "tcp://123.456.789.4:1234"
    ));

Copycat copycat = Copycat.create("tcp://123.456.789.1:1234", config).open().get();

EventLogConfig eventLogConfig = new EventLogConfig()
  .withSerializer(KryoSerializer.class)
  .withReplicas("tcp://123.456.789.1:1234", "tcp://123.456.789.2:1234", "tcp://123.456.789.3:1234")
  .withLog(new FileLog()
    .withSegmentSize(1024 * 1024));

EventLog<String> eventLog = copycat.eventLog("event-log", eventLogConfig);
```


#### Resource replicas

Each of the resources in Copycat's cluster do not have to be replicated on all [active members](#active-members) on
the core cluster. Instead, Copycat allows replicas to be configured on a per-resource basis. This allows users to
configure replication for a specific resource on a subset of the core cluster of active members.

```java
CopycatConfig config = new CopycatConfig()
  .withClusterConfig(new ClusterConfig()
    .withMembers(
      "tcp://123.456.789.0:5000",
      "tcp://123.456.789.1:5000",
      "tcp://123.456.789.2:5000",
      "tcp://123.456.789.3:5000",
      "tcp://123.456.789.4:5000"));

EventLogConfig eventLogConfig = new EventLogConfig()
  .withReplicas(
    "tcp://123.456.789.1:5000",
    "tcp://123.456.789.2:5000",
    "tcp://123.456.789.3:5000"));
```

#### Log configuration

Each replica of each resource in the Copycat cluster writes to a separate, configurable log. Logs are defined in the
resource configuration via the `setLog` and `withLog` methods. Copycat provides several different log implementations
for different use cases:
* `FileLog` - A simple `FileChannel` based log. This is the default log for most Copycat data structures.
* `BufferedLog` - An in-memory log implementation built on `TreeMap`.
* `ChronicleLog` - A very efficient [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue) based log.

Many resource configuration options involve configuring the log itself. Users can configure the performance and
reliability of all Copycat logs by tuning the underlying file log configuration options, for instance, by configuring
the frequency with which Copycat flushes logs to disk.

```java
EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog()
    .withFlushInterval(60, TimeUnit.SECONDS));
```

Additionally, configurations for all logs or for specific logs can be overridden via
[Typesafe configuration](https://github.com/typesafehub/config) files. To override the default configuration for all
logs, define a `log.conf` configuration resource on the classpath. Alternatively, to configure a named log define
a configuration resource (i.e. `*.conf`, `*.json`, or `*.properties`) on the classpath and reference that resource
when constructing the log. For example:

`my-log.conf`

```
segment.interval: 60000
flush.on-write: true
```

Given a custom configuration resource on the classpath, simply pass that resource name to the log constructor:

```java
EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog("my-log"));
```

Log configurations are resolved with the following order of precedence:
* Code based configuration
* Custom file based configuration
* `log.conf`, `log.json`, or `log.properties`
* `log-defaults.conf`

Additionally, log configurations can be overridden within resource configuration files as well.

```
log {
  class: net.kuujo.copycat.log.FileLog
  segment.interval: 60000
  flush.on-write: true
}
```

#### Serialization

By default, entries to Copycat's logs are serialized using the default [Kryo](https://github.com/EsotericSoftware/kryo)
based serializer, so users can implement custom serializer for log entries by implementing `KryoSerializable`:

```java
public class MyEntry implements KryoSerializable {

  public void write (Kryo kryo, Output output) {
    // ...
  }

  public void read (Kryo kryo, Input input) {
     // ...
  }
}
```

To register custom classes for serialization by the Kryo serializer, create a `serializer.conf` on the classpath and
define classes and their IDs in the `registrations` object:

`serializer.conf`

```
registrations.1 = com.mycompany.myproject.MySerializableClass
registrations.2 = com.mycompant.myproject.OtherSerializableClass
```

In order to ensure portability between members, it's important that all nodes in the Copycat cluster contain the same
registrations with the same identifiers.

Serializer configurations can also be specified on a per-resource basis:

`my-resource.conf`

```
serializer {
  class: net.kuujo.copycat.util.serializer.KryoSerializer
  registrations {
    1: com.mycompany.myproject.MySerializableClass
    2: com.mycompany.myproject.OtherSerializableClass
  }
}
```

#### Executors

Copycat makes heavy use of Java 8's `CompletableFuture`. Each Copycat resource guarantees that completable future
callbacks will be executed on the same thread-per-resource. However, in some cases the user needs control over the
context in which resource callbacks are executed. For instance, when running Copycat within Vert.x, it can be useful
to execute `CompletableFuture` callbacks, election result handlers, message handlers, and other callbacks on the
Vert.x event loop. Copycat allows users to configure the `Executor` used by each resource instance.

To configure the `Executor` instance for a resource, add the executor to the resource's configuration:

```java
EventLogConfig config = new EventLogConfig()
  .withExecutor(new VertxEventLoopExecutor(vertx));
```

All user facing callbacks within the resource and its related [cluster](resources#resource-clusters) will be executed with
the given `Executor` instance.

To configure the executor for the global Copycat cluster and instance, add an `Executor` to the `CopycatConfig`:

```java
CopycatConfig config = new CopycatConfig()
  .withExecutor(new VertxEventLoopExecutor(vertx));
```

Note that because of the semantics of threads, executors are the one resource that *can not be specified via
configuration files*.

#### Resource configuration files

All resource configurations inherit from the base `ResourceConfig` configuration class. The `ResourceConfig` receives
defaults from the `resource-defaults.conf` [Typesafe configuration](https://github.com/typesafehub/config) file. To
override default resource configuration options for all resource types, define a `resource.conf` on the classpath. Any
configuration options specified in `resource.conf` will override equivalent values defined in `resource-defaults.conf`.

`resource.conf`

```
# Set the default resource log to BufferedLog
log.class: net.kuujo.copycat.log.BufferedLog
```

### Creating resources

With resources configured and the `Copycat` instance created, resources can be easily retrieved by calling any
of the resource-specific methods on the `Copycat` instance:
* `<T> EventLog<T> eventLog(String name)`
* `<T> StateLog<T> stateLog(String name)`
* `<T> StateMachine<T> stateMachine(String name)`
* `LeaderElection leaderElection(String name)`
* `<K, V> AsyncMap<K, V> map(String name)`
* `<K, V> AsyncMultiMap<K, V> multiMap(String name)`
* `<T> AsyncList<T> list(String name)`
* `<T> AsyncSet<T> set(String name)`
* `AsyncLock lock(String name)`

```java
Copycat copycat = Copycat.create("tcp://123.456.789.0", config);

copycat.open().thenRun(() -> {
  StateMachine<String> stateMachine = copycat.stateMachine("test");
  stateMachine.open().thenRun(() -> {
    Map<String, String> map = stateMachine.createProxy(Map.class);
    map.put("foo", "Hello world!").thenRun(() -> {
      map.get("foo").thenAccept(value -> {
        System.out.println(value);
      });
    });
  });
});
```

Java 8's `CompletableFuture` framework is extremely powerful. For instance, the previous code sample could be rewritten
as so:

```java
Copycat copycat = Copycat.create("tcp://123.456.789.0", config);

copycat.open()
  .thenCompose(copycat.stateMachine("test").open())
  .thenApply(stateMachine -> stateMachine.createProxy(Map.class))
  .thenAccept(map -> {
    map.put("foo", "Hello world!")
      .thenCompose(v -> map.get("foo"))
      .thenAccept(value -> System.out.println(value));
  });
```

### Resource clusters

In order to ensure consistency across resources, each resource performs leader election and replication separately
from the global `Copycat` cluster. Additionally, because each resource can be replicated on a separate set of nodes
than that which is defined in the global `ClusterConfig`, resources maintain a separate membership list as well.
Each resource exposes a separate `Cluster` instance that contains state regarding the resource's leader election and
membership. This `Cluster` can be used to communicate with other members in the resource's cluster.

```java
Cluster cluster = stateMachine.cluster();
```