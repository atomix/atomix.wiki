## Configuration

All Copycat configuration types - `CopycatConfig`, `ClusterConfig`, `ResourceConfig`, etc - are backed by the excellent
[Typesafe Config](https://github.com/typesafehub/config) library.

Configuration for all configurable objects - cluster, logs, resources, and serializers - are backed by default
configuration files. Configurations use a hierarchical resolution process that allows users to override portions of
configurations by defining specifically named configuration files. In the documentation that follows, each section
regarding a configurable type will indicate how configurations can be overridden.

In general, all configurations are resolved with the following precedence:
* Code based configuration (e.g. `eventLogConfig.withRetentionPolicy(new SizeBasedRetentionPolicy(1024 * 1024));`)
* User defined file-based configuration (e.g. `my-event-log.conf`)
* Type specific file configuration (e.g. `event-log.conf`, `resource.conf`)
* Default type specific file configuration (e.g. `event-log-defaults.conf`, `resource-defaults.conf`)

Additionally, Copycat's configuration resolution process supports namespaced configurations for all configurable types.
So, users can define configuration namespaces by separating configuration sections in the resource name with a `.`. For
example, `new StateMachineConfig("foo.bar.baz")` will search for and resolve configuration files in the following order:
* `foo.bar.baz.conf`
* `foo.bar.conf`
* `foo.conf`
* `state-machine.conf`
* `state-machine-defaults.conf`
* `state-log.conf`
* `state-log-defaults.conf`
* `resource.conf`
* `resource-defaults.conf`

Additionally, configurable resources referenced within the given configuration will be resolved in a similar order.
For instance, the state machine's underlying `Log` will be resolved in the following order:
* The `log` section of `foo.bar.baz.conf`
* The `log` section of `foo.bar.conf`
* The `log` section of `foo.conf`
* The `log` section of `state-machine.conf`
* The `log` section of `state-machine-defaults.conf`
* The `log` section of `state-log.conf`
* The `log` section of `state-log-defaults.conf`
* `log.conf`
* `log-defaults.conf`

To learn more about Copycat's configuration format, users are encouraged to read the
[Typesafe Config documentation](https://github.com/typesafehub/config) and particularly the
[HOCON configuration format](https://github.com/typesafehub/config/blob/master/HOCON.md)
