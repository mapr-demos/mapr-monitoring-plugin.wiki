## Prerequisites

* Previously installed [ monitoring plugin](https://github.com/mapr-demos/mapr-monitoring-plugin/wiki/Plugin-Installation-Guide)
* Datadog
* Telegraf

### Datadog

 You need to create an account, this requires to install datadog agent to your node. After creating an account simply copy your API key to the telegraf config. How to do this you will see below.

### Telegraf

```
$ cd ~/Apps/app1/src/github.com/influxdata/telegraf
$ ./telegraf --input-filter http_listener --output-filter datadog config >> ~/telegraf.conf
```
The command above will create a configuration file for telegraf with default parameters for connection with the datadog. You need to specify here api key for datadog. You can obtain it [here](https://app.datadoghq.com/account/settings#api). For this you must have a datadog account.
```
# Configuration for DataDog API to send metrics to.
[[outputs.datadog]]
  ## Datadog API key
  apikey = "my-secret-key" # required.

  ## Connection timeout.
  # timeout = "5s"
```
More information about this plugin for telegraf you can find [here](https://github.com/influxdata/telegraf/tree/master/plugins/outputs/prometheus_client)

Run telegraf
```
$ ./telegraf --config ~/telegraf.conf
```

```
2018-04-12T13:47:48Z I! Starting Telegraf v1.7.0~af68975
2018-04-12T13:47:48Z I! Loaded outputs: datadog
2018-04-12T13:47:48Z I! Loaded inputs: inputs.http_listener
2018-04-12T13:47:48Z I! Tags enabled: host=node4.cluster
2018-04-12T13:47:48Z I! Agent Config: Interval:10s, Quiet:false, Hostname:"node4.cluster", Flush Interval:10s 
2018-04-12T13:47:48Z I! Started HTTP listener service on :8186
```

When you will start to push metrics by telegraf to the datadog, you will see metrics in the datadog side menu (``Metrics->Explorer`` ) 