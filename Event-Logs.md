Event logs are eventually consistent Raft replicated logs that are designed to be compacted based on time or size.

### Creating an event log

To create an event log, call the `eventLog` method on the `Copycat` instance.

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addEventLogConfig("event-log", new EventLogConfig());

Copycat copycat = Copycat.create("tcp://123.456.789.0:5000", config);

copycat.open().thenRun(() -> {
  copycat.<String>eventLog("event-log").open().thenAccept(eventLog -> {
    eventLog.commit("Hello world!");
  });
});
```

Alternatively, an event log can be created independent of the high-level `Copycat` API by simply adding the
`copycat-event-log` module as a dependency directly:

```
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-event-log</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

The `EventLog` interface exposes a static method for creating a standalone event log:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0:5000", "tcp://123.456.789.1:5000", "tcp://123.456.789.2:5000");

EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog());

EventLog<String> eventLog = EventLog.create("tcp:/123.456.789.0", cluster, config);
```

When a standalone event log is created via the `EventLog.create` static factory method, a `ClusterCoordinator` is
created and will be automatically shut down once `close` is called on the created `EventLog`.

### Event log configuration

Event logs are designed to maintain long histories of events. Copycat provides a number of configuration options for
the file logs underlying event log resources which allow users to configure both the size of the event log and the
time for which event log segments are retained.

The three most notable `Log` configuration options for event logs are the segment size, the flush interval, and
retention policies.

All Copycat logs are broken into segments internally. In order for a segment of the log to be freed (deleted from disk),
the segment must not be the last segment in the log. This means if segments were configured with the size
`Long.MAX_VALUE` then Copycat would never clean the log. The segment size and interval can be configured by using the
`withSegmentSize` and `withSegmentInterval` methods of the `Log` interface respectively:

```java
Log log = new FileLog()
  .withSegmentSize(1024 * 1024)
  .withSegmentInterval(60, TimeUnit.MINUTES);
```

The segment size dictates the maximum size of any given segment, and the interval indicates that maximum amount of
time a segment can exist before the log is rolled over to a new segment.

Users can also configure the interval at which Copycat flushes logs to disk. For event logs, typically the flush
interval does not need to be configured, allowing the `FileChannel` implementation to handle flushing to disk
internally. However, to configure the event log's flush interval use the `withFlushInterval` method:

```java
Log log = new FileLog()
  .withFlushInterval(60, TimeUnit.SECONDS);
```

Alternatively, event log configurations can be defined by
[Typesafe configuration](https://github.com/typesafehub/config) files. Copycat resolves event log configurations
in the following order:
* `EventLogConfig` - the code based event log configuration can override all other configuration options
* User defined configuration file - the configuration resource specified when constructing a `EventLogConfig`,
  e.g. `new EventLogConfig("my-event-log")`
* `event-log` configuration resource - a `event-log.conf`, `event-log.json`, or `event-log.properties`
  file on the classpath
* `event-log-defaults.conf` - the event log defaults configuration file
* `resource` configuration resource - a `resource.conf`, `resource.json`, or `resource.properties` file on the classpath
* `resource-defaults.conf` - the resource defaults configuration file

To construct an event log configuration from a custom configuration file, simply specify the configuration resource
name in the `EventLogConfig` constructor:

```java
EventLogConfig config = new EventLogConfig("my-event-log");
```

Finally, event logs support configurable retention policies. Retention policies dictate the amount of
time for which a *segment* of the log is held on disk. For instance, the `FullRetentionPolicy` keeps logs forever,
while the `TimeBasedRetentionPolicy` allows segments of the log to be deleted after a certain amount of time has passed
since the segment was created.

```java
EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog().withSegmentSize(1024 * 1024 * 32))
  .withRetentionPolicy(new SizeBasedRetentionPolicy(1024 * 1024 * 128));
```

Copycat provides the following log retention policies:
* `FullRetentionPolicy` - keeps all log segments forever
* `ZeroRetentionPolicy` - deletes segments immediately after the log has been rotated
* `TimeBasedRetentionPolicy` - deletes segments after a period of time has passed since they were *created*
* `SizeBasedRetentionPolicy` - deletes segments once the complete log grows to a certain size

Note that additional logs such as the `ChronicleLog` may provide additional configuration options related to their
specific implementation.

### Writing events to the event log

To write events to an event log, simply call the `commit(T entry)` method:

```java
eventLog.commit("Hello world!");
```

The `CompletableFuture` returned by the `commit` method will be completed once the entry has been logged and replicated
to a majority of the resource's replica set.

### Consuming events from the event log

To consume messages from the event log, register a message consumer via the `consumer` method:

```java
eventLog.consumer(entry -> System.out.println(entry));
```