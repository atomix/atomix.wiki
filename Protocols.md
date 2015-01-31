Copycat's communication system provides a pluggable framework that allows the underlying message transport to be
configured based on the environment in which Copycat is deployed. Copycat uses the cluster protocol to perform all
messaging around the cluster, including for leader elections, replication, and other communication. *It is essential
that all members of the cluster configure the same protocol*, otherwise communication will fail and the cluster will
be deadlocked. Copycat provides a number of existing protocol implementations for various asynchronous frameworks.

### The local protocol

The local protocol is a special protocol that is implemented purely for testing purposes. It supports passing messages
across threads via a `ConcurrentHashMap` member registry.

The local protocol is part of `copycat-core` and thus can be simply added to any `ClusterConfig` within the need for
dependencies:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new LocalProtocol());
```

### Netty protocol

The Netty protocol is a fast [Netty](http://netty.io) based TCP protocol. To add the Netty protocol to your Maven
project, add the `copycat-netty` module to your `pom.xml`:

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-netty</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

Then add the netty TCP protocol to your Copycat cluster configuration:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol());
```

### Vert.x protocol

The Vert.x protocol module provides several protocol implementations for [Vert.x 2](http://vertx.io), including:
* `VertxEventBusProtocol`
* `VertxTcpProtocol`
* `VertxHttpProtocol`

The Vert.x 2 protocol module provides an event bus protocol implementation for [Vert.x](http://vertx.io). To add the
Vert.x 2 protocol to your Maven project, add the `copycat-vertx` module to your `pom.xml`:

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-vertx</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

Then add the Vert.x 2 event bus protocol to your Copycat cluster configuration:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new VertxEventBusProtocol("localhost", 1234));
```

You can also pass a `Vertx` instance in to the protocol:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new VertxEventBusProtocol(vertx));
```

The Vert.x module also provides a `VertxEventLoopExecutor` which executes resource callbacks on the Vert.x event loop.
To ensure callbacks are executed on the Vert.x event loop context, add the `VertxEventLoopExecutor` to the resource
configuration:

```java
EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog()
    .withRetentionPolicy(new TimeBasedRetentionPolicy(1, TimeUnit.HOURS)))
  .withExecutor(new VertxEventLoopExecutor(vertx));
```

To configure the executor for the global Copycat cluster and instance, add an `Executor` to the `CopycatConfig`:

```java
CopycatConfig config = new CopycatConfig()
  .withExecutor(new VertxEventLoopExecutor(vertx));
```

### Vert.x 3 protocol

The Vert.x 3 protocol module provides an event bus protocol implementation for [Vert.x 3](http://vertx.io). To add the
Vert.x 3 protocol to your Maven project, add the `copycat-vertx3` module to your `pom.xml`:

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-vertx3</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

Then add the Vert.x 3 event bus protocol to your Copycat cluster configuration:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new VertxEventBusProtocol("localhost", 1234));
```

You can also pass a `Vertx` instance in to the protocol:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new VertxEventBusProtocol(vertx));
```

The Vert.x 3 module also provides a `VertxEventLoopExecutor` which executes resource callbacks on the Vert.x event loop.
To ensure callbacks are executed on the Vert.x event loop context, add the `VertxEventLoopExecutor` to the resource
configuration:

```java
EventLogConfig config = new EventLogConfig()
  .withLog(new FileLog()
    .withRetentionPolicy(new TimeBasedRetentionPolicy(1, TimeUnit.HOURS)))
  .withExecutor(new VertxEventLoopExecutor(vertx));
```

To configure the executor for the global Copycat cluster and instance, add an `Executor` to the `CopycatConfig`:

```java
CopycatConfig config = new CopycatConfig()
  .withExecutor(new VertxEventLoopExecutor(vertx));
```
