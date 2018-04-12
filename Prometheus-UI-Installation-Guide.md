## Prerequisites

* Previously installed [ monitoring plugin](https://github.com/mapr-demos/mapr-monitoring-plugin/wiki/Plugin-Installation-Guide)
* Telegraf
* Prometheus

### Telegraf

```
$ cd ~/Apps/app1/src/github.com/influxdata/telegraf
$ ./telegraf --input-filter http_listener --output-filter prometheus_client config >> ~/telegraf.conf
```
The command above will create a configuration file for telegraf with default parameters for connection with the prometheus. You can change it if you have a custom prometheus installation.
```
# Configuration for the Prometheus client to spawn
[[outputs.prometheus_client]]
  ## Address to listen on
  listen = ":9237"

  ## Use TLS
  #tls_cert = "/etc/ssl/telegraf.crt"
  #tls_key = "/etc/ssl/telegraf.key"

  ## Use http basic authentication
  #basic_username = "Foo"
  #basic_password = "Bar"

  ## Interval to expire metrics and not deliver to prometheus, 0 == no expiration
  # expiration_interval = "60s"

  ## Collectors to enable, valid entries are "gocollector" and "process".
  ## If unset, both are enabled.
  collectors_exclude = ["gocollector", "process"]

  # Send string metrics as Prometheus labels.
  # Unless set to false all string metrics will be sent as labels.
  string_as_label = true
```
More information about this plugin for telegraf you can find [here](https://github.com/influxdata/telegraf/tree/master/plugins/outputs/prometheus_client)

Run telegraf
```
$ ./telegraf --config ~/telegraf.conf
```

```
2018-04-12T13:47:48Z I! Starting Telegraf v1.7.0~af68975
2018-04-12T13:47:48Z I! Loaded outputs: prometheus_client
2018-04-12T13:47:48Z I! Loaded inputs: inputs.http_listener
2018-04-12T13:47:48Z I! Tags enabled: host=node4.cluster
2018-04-12T13:47:48Z I! Agent Config: Interval:10s, Quiet:false, Hostname:"node4.cluster", Flush Interval:10s 
2018-04-12T13:47:48Z I! Started HTTP listener service on :8186
```

### Prometheus

Download the newest version of prometheus [here](https://prometheus.io/download/). 

```
$ curl -LO "https://github.com/prometheus/prometheus/releases/download/v2.2.1/prometheus-2.2.1.linux-amd64.tar.gz"
$ mkdir ~/Prometheus
$ cd Prometheus
$ tar -xvzf ~/prometheus-2.2.1.linux-amd64.tar.gz
```
After this change a default port for scrapping in the ``prometheus.yml``. This port must be the same as that which telegraf listens.
```
# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'telegraf'

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ['localhost:9237']
```
Go to installation folder.
```
$ cd ~/Prometheus/prometheus-2.2.1.linux-amd64/
```
And run prometheus process.
```
$ nohup ./prometheus > prometheus.log 2>&1 &
```
Logs you can find here
```
$ tail ~/Prometheus/prometheus-2.2.1.linux-amd64/prometheus.log
```
If everyting good you will see something like this
```
level=info ts=2018-04-12T13:37:59.875232584Z caller=main.go:220 msg="Starting Prometheus" version="(version=2.2.1, branch=HEAD, revision=bc6058c81272a8d938c05e75607371284236aadc)"
level=info ts=2018-04-12T13:37:59.875295815Z caller=main.go:221 build_context="(go=go1.10, user=root@149e5b3f0829, date=20180314-14:15:45)"
level=info ts=2018-04-12T13:37:59.875310884Z caller=main.go:222 host_details="(Linux 3.10.0-514.el7.x86_64 #1 SMP Tue Nov 22 16:42:41 UTC 2016 x86_64 node4.cluster (none))"
level=info ts=2018-04-12T13:37:59.875324274Z caller=main.go:223 fd_limits="(soft=65536, hard=65536)"
level=info ts=2018-04-12T13:37:59.878747878Z caller=main.go:504 msg="Starting TSDB ..."
level=info ts=2018-04-12T13:37:59.893781866Z caller=web.go:382 component=web msg="Start listening for connections" address=0.0.0.0:9090
level=info ts=2018-04-12T13:37:59.902373466Z caller=main.go:514 msg="TSDB started"
level=info ts=2018-04-12T13:37:59.90241646Z caller=main.go:588 msg="Loading configuration file" filename=prometheus.yml
level=info ts=2018-04-12T13:37:59.903293332Z caller=main.go:491 msg="Server is ready to receive web requests."
```
After this, you can go to the prometheus UI and visualise your metrics.