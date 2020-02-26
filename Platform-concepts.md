- [Micro-service Architecture](#micro-service-architecture)
- [Network Model](#network-model)
- [Network Characteristics](#network-characteristics)
- [Events](#events)
- [External Node Support](#external-node-support)
- [Frontend](https://github.com/InterDigitalInc/AdvantEDGE/wiki/frontend-concepts)

## Micro-service Architecture
AdvantEDGE is a controller software that facilitates deployment of edge applications in a simulated network environment.

It is composed of a collection of micro-services that interact together to allow deployment and testing of edge scenarios.

AdvantEDGE micro-services are packaged in Docker containers which are designed to operate in a Kubernetes environment.

Containers belong to one of 3 groups

Groups | Description
---------|------------
_Core_   | micro-services implementing the AdvantEDGE controller functionality
_Dependency_ | 3rd party micro-services upon which the Core micro-services depends
_Scenario_ | containers implementing an edge application use case

High-level overview of AdvantEDGE micro-service architecture:

[![micro-service arch.](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/architecture.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/architecture.png)

AdvantEDGE components have the following roles:

Component |Type| Role
---------|------------|------------
_Controller Engine_ |core| Orchestrate interactions between the user (GUI) and other micro-services
_Virtualization Engine_ |core| Deploy/Delete scenario containers
_Scenario Webhook_ |core| Dynamically modify scenario containers at deployment time
_Monitoring Engine_ |core| Monitor the state of core and scenario containers
_Traffic Controller Engine_ |core| Orchestrate application of network characteristics to the scenario containers
_Traffic Controller Sidecar_ |core| Apply location specific network characteristics to a scenario container. Sidecar is dynamically injected into scenario pods at deployment time
_Mobility Group Manager_ |core| Orchestrate edge application state relocation
_Metrics Engine_ |core| Provide an interface to retrieve stored metrics
_Location Service_ |core| Provide an ETSI-MEC compliant location service API
_Couchdb_ |dep.| Store user scenarios
_Helm CLI + Tiller_ | dep.| Deploy K8s containers
_Redis_ | dep. | Store internal runtime data
_Elastic Stack_ | dep. | Monitoring pipeline
_InfluxDB_ | dep. | Metrics aggregation database (time-series)
_Grafana_ | dep. | Metrics visualization service
_Docker Registry_ | dep. | Cluster-level docker image registry

## Network Model
AdvantEDGE uses the following model to define a scenario.

[![network model](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/model.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/model.png)

Layer | Description
---------|------------
_Scenario_ | Scenario is the top level component of the network model<br><br> <li>AdvantEDGE users creates scenarios <li>AdvantEDGE can store multiple scenarios <li>Each scenario is uniquely named <li> One scenario is deployed at a time (e.g. the "active" scenario) <li> Scenario defines Inter-Domain network characteristics for traffic crossing between domains
_Logical Domain_ | Defines the number and types of domains of within a scenario<br><br> <li>Internet/Distant cloud is the default domain <li> Each MNO represents a domain <li>Logical Domain defines Inter-Zone network characteristics for traffic crossing between zones
_Logical Zone_ | A domain can be decomposed in different zones<br><br> <li>Zones allow to group multiple Network locations together <li>Logical Zone defines Intra-Zone network characteristics for traffic crossing between these network locations
_Network Location_ | Defines locations within a zone where nodes attach to the network<br><br> <li>Also referred to as a Point of Attachment (PoA) <li>PoA represent the network connection point of a physical location (e.g. edge/fog/cloud/UE nodes) <li>Network location defines terminal link network characteristics
_Physical Location_ | Defines the physical location of a device; each device in a system occupies its own unique physical location<br><br> <li>Defines the node type that occupies the physical location <li>Example of node types are edge, fog, cloud & UE <li> All node types can be internal or external to the platform (ex: a physical mobile phone or a physical fog node can be interconnected with the platform scenario) <li>UEs, edge & fog nodes may dynamically be changed of PoA at scenario runtime by sending a Mobility Event <li>Physical location defines node network characteristics which represents the node's impact on traffic (ex. latency/throughput limitations of an overloaded edge node)
_Process_ | The "leaf" of the model tree; process represents an application executing at a specific Physical Location<br><br> <li>Each process is realized by deploying a container in K8s <li>Process are impacted by network characteristics as described [here](#network-characteristics) <li>External UEs have their process running outside of the AdvantEDGE platform as described  [here](#external-node-support) <li>Process defines application network characteristics which represents application's impact on traffic (ex. simulate extra latency of a slow disk access / overloaded database)

## Network Characteristics
AdvantEDGE supports the following network characteristics: latency, jitter, throughput and packet loss.

With regards to the AdvantEDGE model, network characteristics can be applied on a Scenario (Inter-Domains, including Distant cloud elements which are considered as part of another domain), Domains (Inter-Zones), Zones (Intra-Zones), POAs (Terminal-links), Physical Locations (Distant clouds, Edge nodes, Fog nodes, UEs) and Processes (Applications)

At deployment time, containers are started in a Kubernetes pod; AdvantEDGE inserts a companion container (a sidecar) in each deployed pod. The sidecar has the mandate to apply network characteristics from the simulation model. The TC-engine is the micro-service responsible for implementing the real-time simulation model; it constantly maintains & updates network characteristics using multiple inputs such as the scenario values, scenario updates (mobility & net.char events), current bandwidth used by every pod, etc. providing each sidecar of the scenario with values to apply. The "tc" acronym comes from Traffic Control and relates to the underlying _tc-netem_ technology used to realize network characteristics in each sidecar.

About network emulation, the emulation model is _path emulation_ and is only concerned with emulating _end-to-end network characteristics_ between processes, using a network hierarchy defined by the scenario. The resulting network characteristics applied between two communicating processes are then the result of calculations based on the scenario topology (see table below for the details).
Internally, each possible path between processes is sub-divided in segments onto which network characteristics are applied; finally, using these segments, an end-to-end path calculation is done. For example, in its simplest form, end-to-end segment latencies are added to compute the path latency; at a higher complexity level, available bandwidth requires a calculation that is function of the segments configuration and real-time consumption by other processes sharing the path segments.

Each network characteristic has the same configuration points: Inter-Domain, Inter-Zone, Intra-Zone, Terminal Link, Node and Application.

Characteristic | Description
---------|------------
_Latency_ | Amount of time that a packet takes to traverse a network to its final destination<br><br> <li>Expressed in milliseconds <li>Latency experienced is the sum of latencies between the source and destination nodes of all the latencies among the path segments between both<br><br>_NOTE: Latency is applied to **every** packet crossing the network regardless of direction; for example, each packet of the TCP Three-Way Handshake is equally affected when establishing a TCP connection (e.g. a total latency of 10ms betweeen 2 nodes =  30ms TCP session establishment time)_
_Jitter_ | Variation of the latency parameter<br><br> <li>Expressed in milliseconds <li>Each latency in the model has its own jitter value <li> Jitter experienced is the sum of jitters between the source and destination node of all the jitters among the path segments between both
_Throughput_ | Maximum amount of data moved between two points in the network<br><br> <li>Expressed in Megabits per seconds (Mbps) <li>Throughput experienced between two processes equals the minimum throughput observed on all the segments that are part of the data path
_Packet Loss_ | Packet loss occurs when data packets travelling across the network fail to reach their destination<br><br> <li>Expressed as a percentage <li>Packet Loss experienced between two nodes equals the compounded packet loss observed on the various elements of the data path (e.g, 90% packet loss on a terminal link and 90% packet loss on a fog node would result in a packet loss of 99% (90% for the terminal link packet loss + 90% of the 10% packets that passed the terminal link)

### Path example ###
A path is a collection of segments with each segments having its own network characteristics.<br>

Two processes exchanging data in one direction is called a flow. A flow contains a path. A path is unidirectional.<br>

The following provides a general overview of a path-segments evaluation between processes executing in different physical locations for a given scenario.
[![path-segments](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)

## Events

AdvantEDGE implements the [Controller API](https://github.com/InterDigitalInc/AdvantEDGE/wiki/api-controller). This API provides an **event** endpoint to modify the running network model topology and network characteristics. Key events are described below.

### Network Mobility
With regards to the AdvantEDGE model, a network mobility event represents a Physical Location (e.g. a UE terminal, a fog node or an edge node) that changes its parent Network Location (e.g. a PoA for UE terminals or fog node, or Zone for edge node). When such an event happens, the network characteristics affecting the moved element are re-calculated by AdvantEDGE.

Mobility events can be triggered via the AdvantEDGE REST API; events can be triggered either manually (via platform frontend) or programmatically by a user specific application.

When an element moves in the network, the child elements follow their parent and network characteristics need to be re-calculated accordingly.

With regards to the AdvantEDGE model, when a Physical Location is moved, its associated Processes (e.g. edge-apps, ue-apps) are also moved and follow the Physical Location to its new parent Network Location.

_Preliminary Process Mobility Feature_ : It is now possible to move a process between two Physical Locations; when triggering such event, the process is currently not re-started and only its network characteristics are updated. In the future, such mobility event will be improved to involve a process re-deployment.

### Network Characteristic Update
A network characteristic update event is used to apply, at runtime, new network characteristics to the selected network element. All traffic flows passing through or reaching the updated network element must be re-calculated and re-applied.

## External Node Support
AdvantEDGE supports experimenting with applications and services that run on nodes external to the platform.

One of the complexities of supporting external nodes is applying network characteristics to the traffic flows as if they were running on the simulation platform.

To enable this use case, AdvantEDGE creates a K8s pod that runs on the platform for **each** external node. External applications accessing internal services (edge/fog/distant cloud), or internal applications accessing external services must do so by routing traffic flows through their respective shadowing pod. This makes it possible for AdvantEDGE to track an external node location through the network and to apply the required network characteristics to that node.
