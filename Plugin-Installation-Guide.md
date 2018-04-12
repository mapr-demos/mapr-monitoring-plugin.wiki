## Prerequisites

* MapR Converged Data Platform 6.0
* MapR Monitoring (Spyglass Initiative)
* Java 1.8 or higher
* Gradle
* Telegraf

### MapR Converged Data Platform 6.0

Here you can find [installation guide](https://maprdocs.mapr.com/home/AdvancedInstallation/c_get_started_install.html). It can take up to 5 minutes for the cluster to start. You'll know it's finished starting if you can connect to the container with ``ssh root@localhost -p 2222`` using password "mapr" and the ``/apps/`` cluster directory is shown by the command, ``/opt/mapr/bin/hadoop fs -ls /apps``

 ### MapR Monitoring (Spyglass Initiative)

You can install [Spyglass](https://mapr.com/products/spyglass-initiative/) when setting up a cluster. Or use this [guide](https://maprdocs.mapr.com/52/AdvancedInstallation/InstallMonitoring.html) if you don't have a monitoring system on your cluster.

You can check installation with this command
```
$ hadoop fs -ls /var/mapr/mapr.monitoring/streams
```
And output must be 
```
tr--------   - mapr mapr          3 2018-04-02 10:26 /var/mapr/mapr.monitoring/streams/0
tr--------   - mapr mapr          3 2018-04-02 10:26 /var/mapr/mapr.monitoring/streams/1
```
### Telegraf

Here you can find how to [install telegraf](https://github.com/influxdata/telegraf#installation).
After installation, you should create telegraf.conf with preferred [output plugins](https://github.com/influxdata/telegraf/tree/master/plugins/outputs). For example, we will use influxdb plugin. It will write all input metrics to the influxdb. You can add few plugins simultaneously. 

More information about telegraf configuration you can find [here](https://github.com/influxdata/telegraf/blob/master/docs/CONFIGURATION.md)
```
$ telegraf --input-filter http_listener --output-filter influxdb config >> telegraf.conf
```
And run telegraf server with a created config file.
```
$ telegraf --config telegraf.conf
```
If all work well you will see something like this 

```
2018-04-02T08:57:21Z I! Starting Telegraf v1.5.3
2018-04-02T08:57:21Z I! Loaded outputs: influxdb
2018-04-02T08:57:21Z I! Loaded inputs: inputs.http_listener
2018-04-02T08:57:21Z I! Tags enabled: host=node4.cluster
2018-04-02T08:57:21Z I! Agent Config: Interval:10s, Quiet:false, Hostname:"node4.cluster", Flush Interval:10s 
2018-04-02T08:57:21Z I! Started HTTP listener service on :8186
```

### Work with Monitoring plugin

#### Clone this project
```
$ git clone https://github.com/mapr-demos/mapr-monitoring-plugin.git
```
#### Build the project
```
$ gradle clean build
```
#### This creates the following jar.
* ``build/libs/mapr-monitoring-plugin-0.0.1-SNAPSHOT.jar``

You need to run this from a ``mapr`` user.
```
$ java -jar mapr-monitoring-plugin-0.0.1-SNAPSHOT.jar --telegraph.path=http://<IpWhereInstalledTelegraf>:<TelegrafPort>
```