
## Project Overview

MapR Spyglass capture all cluster metrics and push them into MapR Streams topics.

The goal of this project is to:

* write a plugin (consumer) that read the metrics
* publish them to 3rd party monitoring/monitoring tools like:
   * New Relic
   * Datadog
   * AppDynamics
   * ...

Note: if possible we should not use a connector for each target, and use a proxy that is simple to install/use. (for example telegraf - https://github.com/influxdata/telegraf _

* Create a documentation that explain in detail how it is done.