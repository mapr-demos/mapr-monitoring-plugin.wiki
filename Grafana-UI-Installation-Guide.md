## Prerequisites

* Previously installed [ monitoring plugin](https://github.com/mapr-demos/mapr-monitoring-plugin/wiki/Plugin-Installation-Guide)
* Telegraf
* Influx (1.5)
* Grafana

### Influx

Here you can find the influx DB [installation guide](https://docs.influxdata.com/influxdb/v1.5/introduction/installation/). For telegraf you need to install influx v1.5.

```
$ influx
Connected to http://localhost:8086 version 1.5.1
InfluxDB shell version: 1.5.1
>
```

### Telegraf

```
$ cd ~/Apps/app1/src/github.com/influxdata/telegraf
$ ./telegraf --input-filter http_listener --output-filter influxdb config >> ~/telegraf.conf
```
The command above will create a configuration file for telegraf with default parameters for connection with the influxdb. You can change it, if you have a custom influxdb installation.
```
# Configuration for sending metrics to InfluxDB
[[outputs.influxdb]]
  ## The full HTTP or UDP URL for your InfluxDB instance.
  ##
  ## Multiple URLs can be specified for a single cluster, only ONE of the
  ## urls will be written to each interval.
  # urls = ["unix:///var/run/influxdb.sock"]
  # urls = ["udp://127.0.0.1:8089"]
  # urls = ["http://127.0.0.1:8086"]

  ## The target database for metrics; will be created as needed.
  # database = "telegraf"

  ## If true, no CREATE DATABASE queries will be sent.  Set to true when using
  ## Telegraf with a user without permissions to create databases or when the
  ## database already exists.
  # skip_database_creation = false

  ## Name of existing retention policy to write to.  Empty string writes to
  ## the default retention policy.
  # retention_policy = ""

  ## Write consistency (clusters only), can be: "any", "one", "quorum", "all"
  # write_consistency = "any"

  ## Timeout for HTTP messages.
  # timeout = "5s"

  ## HTTP Basic Auth
  # username = "telegraf"
  # password = "metricsmetricsmetricsmetrics"

  ## HTTP User-Agent
  # user_agent = "telegraf"

  ## UDP payload size is the maximum packet size to send.
  # udp_payload = 512

  ## Optional SSL Config
  # ssl_ca = "/etc/telegraf/ca.pem"
  # ssl_cert = "/etc/telegraf/cert.pem"
  # ssl_key = "/etc/telegraf/key.pem"
  ## Use SSL but skip chain & host verification
  # insecure_skip_verify = false

  ## HTTP Proxy override, if unset values the standard proxy environment
  ## variables are consulted to determine which proxy, if any, should be used.
  # http_proxy = "http://corporate.proxy:3128"

  ## Additional HTTP headers
  # http_headers = {"X-Special-Header" = "Special-Value"}

  ## HTTP Content-Encoding for write request body, can be set to "gzip" to
  ## compress body or "identity" to apply no encoding.
  # content_encoding = "identity"

  ## When true, Telegraf will output unsigned integers as unsigned values,
  ## i.e.: "42u".  You will need a version of InfluxDB supporting unsigned
  ## integer values.  Enabling this option will result in field type errors if
  ## existing data has been written.
  # influx_uint_support = false
```

```
$ ./telegraf --config ~/telegraf.conf
```

```
2018-04-02T08:57:21Z I! Starting Telegraf v1.5.3
2018-04-02T08:57:21Z I! Loaded outputs: influxdb
2018-04-02T08:57:21Z I! Loaded inputs: inputs.http_listener
2018-04-02T08:57:21Z I! Tags enabled: host=node4.cluster
2018-04-02T08:57:21Z I! Agent Config: Interval:10s, Quiet:false, Hostname:"node4.cluster", Flush Interval:10s 
2018-04-02T08:57:21Z I! Started HTTP listener service on :8186
```
If connection success telegraf will create ``telegraf`` table in the influx db.

```
$ influx
Connected to http://localhost:8086 version 1.5.1
InfluxDB shell version: 1.5.1
> show databases
name: databases
name
----
_internal
telegraf
>
```

### Grafana

[Grafana installation guide](http://docs.grafana.org/installation/)

You need to add a data source for grafana. How to do this you can find in this detailed guide.

[Connecting influx to grafana](http://docs.grafana.org/features/datasources/influxdb/)