AdvantEDGE uses InfluxDB and Grafana to provide monitoring capabilities.

## Pre-requisites

- [Deploy AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge)

## InfluxDB
Influx DB is a time series database; it provides a central aggregation point to store AdvantEDGE metrics.

Out-of-the-box metrics are:
- Latency
- UL/DL Throughput
- UL/DL Packet loss
- Events

InfluxDB runs as a dependency pod in the platform.
When deploying a scenario, AdvantEDGE creates a database for the scenario and stores aforementioned metrics in it.
After scenario termination, the stored metrics remain available until the scenario is re-deployed.
A user willing to preserve metrics must export these in between scenario runs.

InfluxDB is provided as a platform facility; if desired, users can use the InfluxDB database instance to store demo specific metrics & re-use them for graphing.

Externally from the platform, access to Influx DB are proxied through Grafana.

## Grafana
Grafana is a flexible graphing service that can pull metrics directly from known solution such as InfluxDB.

Grafana integrates with AdvantEDGE by providing dashboards that are embedded in AdvantEDGE frontend.
On platform bring-up, default AdvantEDGE dashboards are imported in the platform.

Grafana is provided as a platform facility; if desired, users can use Grafana to create and store demo specific dashboards.
Grafana provides a frontend that can be accessed from the Montitoring page; using Grafana frontend.
Demo-specific dashboards can be added to the Monitoring page or the execution page.

## Metrics engine
AdvantEDGE provides a `/metrics` endpoint in its REST API to allow user to collect/use metrics from their scenario control software or to experiment from their edge applications.<br>
The service currently allows to query/subscribe to metrics related to:
- network KPIs (latency, UL/DL throughput, jitter, packet-loss)
- events received on the `/events` endpoint (mobility, net.char. update, etc.)
- http requests received by the various REST APIs of the platform

Example usage of this API: in a past demo, we subscribed to this API to feed scenario data (throughput usage) into a ML algorithm of ours.
