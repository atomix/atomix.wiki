In a partially academic effort, Copycat provides a variety of strongly consistent distributed data structures built on
top of its [state machine](state-machines) framework.
* [AsyncMap](#asyncmap)
* [AsyncList](#asynclist)
* [AsyncSet](#asyncset)
* [AsyncMultiMap](#asyncmultimap)
* [AsyncLock](#asynclock)

Each collection provides options for configuring the consistency of read operations. To configure the consistency,
use the `setConsistency` method or `withConsistency` fluent method on the respective data structure configuration:

```java
AsyncMapConfig config = new AsyncMapConfig()
  .withConsistency(Consistency.STRONG);
```

Collections can either be created via the high-level `Copycat` API or through the respective collection constructors
themselves. Each collection interface exposes a static `create` factory method which creates a standalone instance of
the distributed collection.

To access collection factory methods directly add the `copycat-collections` module as a direct dependency:

```xml
<dependency>
  <groupId>net.kuujo.copycat</groupId>
  <artifactId>copycat-collections</artifactId>
  <version>0.5.0-SNAPSHOT</version>
</dependency>
```

To create a collection, call the static `create` factory method on the collection's interface, passing the collection
name, cluster configuration, and optional collection configuration.

```java
AsyncList.<String>create("my-list", cluster).open().thenAccept(list -> {
  list.add("Hello world!");
});
```

### AsyncMap

Copycat's map implementation uses a simple [state machine](state-machines) to provide access to a consistent
distributed map via state machine [proxies](state-machines#synchronous-proxies).

To create a map via the `Copycat` API, use the `map` method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addMapConfig("test-map", new AsyncMapConfig()
    .withConsistency(Consistency.STRONG));

Copycat.copycat("tcp://123.456.789.0", config).open()
  .thenApply(copycat -> copycat.<String, String>map("test-map"))
  .thenCompose(map -> map.open())
  .thenAccept(map -> {
    map.put("foo", "Hello world!").thenRun(() -> {
      map.get("foo").thenAccept(result -> System.out.println(result));
    });
  });
```

To create a map directly, use the `AsyncMap.create` factory method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

AsyncMapConfig config = new AsyncMapConfig()
  .withConsistency(Consistency.STRONG);

AsyncMap.<String, String>create("tcp://123.456.789.0", cluster, config).open().thenAccept(map -> {
  map.put("foo", "Hello world!").thenRun(() -> {
    map.get("foo").thenAccept(result -> System.out.println(result));
  });
});
```

### AsyncList

Copycat's list implementation uses a simple [state machine](state-machines) to provide access to a consistent
distributed list via state machine [proxies](state-machines#synchronous-proxies).

To create a list via the `Copycat` API, use the `list` method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addListConfig("test-list", new AsyncListConfig()
    .withConsistency(Consistency.STRONG));

Copycat.copycat("tcp://123.456.789.0", config).open()
  .thenApply(copycat -> copycat.<String>list("test-list"))
  .thenCompose(list -> list.open())
  .thenAccept(list -> {
    list.add("Hello world!").thenRun(() -> {
      list.get(0).thenAccept(result -> System.out.println(result));
    });
  });
```

To create a list directly, use the `AsyncList.create` factory method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

AsyncListConfig config = new AsyncListConfig()
  .withConsistency(Consistency.STRONG);

AsyncList.<String>create("tcp://123.456.789.0", cluster, config).open().thenAccept(list -> {
  list.add("Hello world!").thenRun(() -> {
    list.get(0).thenAccept(result -> System.out.println(result));
  });
});
```

### AsyncSet

Copycat's set implementation uses a simple [state machine](state-machines) to provide access to a consistent
distributed set via state machine [proxies](state-machines#synchronous-proxies).

To create a set via the `Copycat` API, use the `set` method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addSetConfig("test-set", new AsyncSetConfig()
    .withConsistency(Consistency.STRONG));

Copycat.copycat("tcp://123.456.789.0", config).open()
  .thenApply(copycat -> copycat.<String>set("test-set"))
  .thenCompose(set -> set.open())
  .thenAccept(set -> {
    set.add("Hello world!").thenRun(() -> {
      set.get(0).thenAccept(result -> System.out.println(result));
    });
  });
```

To create a set directly, use the `AsyncSet.create` factory method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

AsyncSetConfig config = new AsyncSetConfig()
  .withConsistency(Consistency.STRONG);

AsyncSet.<String>create("tcp://123.456.789.0", cluster, config).open().thenAccept(set -> {
  set.add("Hello world!").thenRun(() -> {
    set.get(0).thenAccept(result -> System.out.println(result));
  });
});
```

### AsyncMultiMap

Copycat's multimap implementation uses a simple [state machine](state-machines) to provide access to a consistent
distributed multimap via state machine [proxies](state-machines#synchronous-proxies).

To create a multimap via the `Copycat` API, use the `multiMap` method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addMultiMapConfig("test-multimap", new AsyncMultiMapConfig()
    .withConsistency(Consistency.STRONG));

Copycat.copycat("tcp://123.456.789.0", config).open()
  .thenApply(copycat -> copycat.<String, String>multiMap("test-multimap"))
  .thenCompose(multiMap -> multiMap.open())
  .thenAccept(multiMap -> {
    multiMap.put("foo", "Hello world!").thenRun(() -> {
      multiMap.get("foo").thenAccept(result -> System.out.println(result));
    });
  });
```

To create a multimap directly, use the `AsyncMultiMap.create` factory method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

AsyncMultiMapConfig config = new AsyncMultiMapConfig()
  .withConsistency(Consistency.STRONG);

AsyncMultiMap.<String, String>create("tcp://123.456.789.0", cluster, config).open().thenAccept(multiMap -> {
  multiMap.put("foo", "Hello world!").thenRun(() -> {
    multiMap.get("foo").thenAccept(result -> System.out.println(result));
  });
});
```

### AsyncLock

Copycat's lock implementation uses a simple [state machine](state-machines) to provide access to a consistent
distributed lock via state machine [proxies](state-machines#synchronous-proxies).

To create a lock via the `Copycat` API, use the `lock` method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

CopycatConfig config = new CopycatConfig()
  .withClusterConfig(cluster)
  .addLockConfig("test-lock", new AsyncLockConfig()
    .withConsistency(Consistency.STRONG));

Copycat.copycat("tcp://123.456.789.0", config).open()
  .thenApply(copycat -> copycat.lock("test-lock"))
  .thenCompose(lock -> lock.open())
  .thenAccept(lock -> {
    lock.lock().thenRun(() -> {
      System.out.println("Lock locked");
      lock.unlock().thenRun(() -> System.out.println("Lock unlocked");
    });
  });
```

To create a lock directly, use the `AsyncLock.create` factory method:

```java
ClusterConfig cluster = new ClusterConfig()
  .withProtocol(new NettyTcpProtocol())
  .withMembers("tcp://123.456.789.0", "tcp://123.456.789.1", "tcp://123.456.789.2");

AsyncLockConfig config = new AsyncLockConfig()
  .withConsistency(Consistency.STRONG);

AsyncLock.create("tcp://123.456.789.0", cluster, config).open().thenAccept(lock -> {
  lock.lock().thenRun(() -> {
    System.out.println("Lock locked");
    lock.unlock().thenRun(() -> System.out.println("Lock unlocked");
  });
});
```