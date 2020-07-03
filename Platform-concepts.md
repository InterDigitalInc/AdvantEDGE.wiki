- [Micro-service Architecture](#micro-service-architecture)
- [Network Model](#network-model)
- [Network Characteristics](#network-characteristics)
- [Events](#events)
- [External Node Support](#external-node-support)
- [Geospatial modeling](#geospatial-modeling)

## Micro-service Architecture
AdvantEDGE is a controller software that facilitates deployment of edge applications in a simulated network environment.

It is composed of a collection of micro-services that interact together to allow deployment and testing of edge scenarios.

AdvantEDGE micro-services are packaged in Docker containers which are designed to operate in a Kubernetes environment.

Containers belong to one of 4 groups

Groups | Description
---------|------------
_Core-Platform_ | micro-services implementing the AdvantEDGE controller platform level functionality
_Core-Sandbox_ | micro-services implementing the AdvantEDGE controller sandbox level functionality
_Dependency_ | 3rd party micro-services upon which the Core micro-services depends
_Scenario_ | containers implementing an edge application use case

High-level overview of AdvantEDGE micro-service architecture:

[![micro-service arch.](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/architecture.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/architecture.png)

The following subsystems compose the AdvantEDGE Platform:

Component | Role
---------|------------
_Platform Subsystem_ | Control interactions between the user (GUI) and other micro-services (scenario storage & sandbox API)
_Virtualization Subsystem_ | Deploy/Delete sandbox & scenario containers
_Access/Admission Subsystem_ | L7-HTTP ingress router/docker images storage/K8s admission hooks
_Monitoring Subsystem_ | Monitor the state of platform & sandbox containers
_Metrics Subsystem_ | Collect platform wide metrics

The following components compose each AdvantEDGE Sandbox:

Component | Role
---------|------------
_Sandbox controller_ | Controls interactions between the user (GUI) and a specific sandbox
_Traffic Controller Engine_ | Network characteristic controller for a scenario
_Traffic Controller Sidecar_ | Apply location specific network characteristics to a scenario container. Sidecar is dynamically injected into scenario pods at deployment time
_Mobility Group Manager_ | Orchestrate edge application state relocation
_Metrics Engine_ | Provide an interface to retrieve stored metrics
_Location Service_ | Provide an ETSI-MEC compliant Location service API
_RNI Service_ | Provide an ETSI-MEC compliant Radio Network Information Service API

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
_Latency_ | Amount of time that a packet takes to traverse a network to its final destination<br><br> <li>Expressed in milliseconds <li>Latency experienced is the sum of latencies between the source and destination nodes of all the latencies among the path segments between both<br><br>_NOTE: Latency is applied to **every** packet crossing the network regardless of direction; for example, each packet of the TCP Three-Way Handshake is equally affected when establishing a TCP connection (e.g. a total latency of 10ms between 2 nodes =  30ms TCP session establishment time)_
_Jitter_ | Variation of the latency parameter<br><br> <li>Expressed in milliseconds <li>Each latency in the model has its own jitter value <li> Jitter experienced is the sum of jitters between the source and destination node of all the jitters among the path segments between both
_Jitter Distribution_ | Distribution model for jitter: supports normal, pareto, pareto-normal or uniform - note distribution is specified at the scenario level and is the same for all nodes in the scenario.
_Throughput UL/DL_ | Maximum amount of data moved between two points in the network per direction (UpLink/DownLink) - note: supports asymmetric links<br><br> <li>Expressed in Megabits per seconds (Mbps) <li>Throughput experienced between two processes equals the minimum throughput observed on all the segments that are part of the data path
_Packet Loss_ | Packet loss occurs when data packets travelling across the network fail to reach their destination<br><br> <li>Expressed as a percentage <li>Packet Loss experienced between two nodes equals the compounded packet loss observed on the various elements of the data path (e.g, 90% packet loss on a terminal link and 90% packet loss on a fog node would result in a packet loss of 99% (90% for the terminal link packet loss + 90% of the 10% packets that passed the terminal link)

### Path example ###
A path is a collection of segments with each segments having its own network characteristics.<br>

Two processes exchanging data in one direction is called a flow. A flow contains a path. A path is unidirectional.<br>

The following provides a general overview of a path-segments evaluation between processes executing in different physical locations for a given scenario.
[![path-segments](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)

## Events

AdvantEDGE implements the [Sandbox Controller API](https://github.com/InterDigitalInc/AdvantEDGE/wiki/api-sandbox-ctrl). This API provides an **event** endpoint to modify the running network model topology and network characteristics. Key events are described below.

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

To enable this use case, AdvantEDGE creates a K8s pod that runs on the platform for **each** external node. External applications accessing internal services (edge/fog/distant cloud), or internal applications accessing external services must do so by routing traffic flows through their respective shadowing pod. This makes it possible for AdvantEDGE to track an external node location through the network and to apply the required network characteristics to that node.<br>

Want to know more on this feature: [External Nodes](https://github.com/InterDigitalInc/AdvantEDGE/wiki/external-nodes)

## Geospatial modeling
Starting with version 1.5, AdvantEDGE provides a built-in Geospatial Information System (GIS) that integrates with scenarios.<br>

This new feature provides the following capabilities:
- definition of geospatial characteristics for different asset types
  - coordinates: devices (UE), point-of-access (PoA) & compute nodes (fog, edge, cloud)
  - wireless signal limits: PoAs
  - path/speed/end-of-path (EOP) actions: UEs
- configuration/visualization of geospatial characteristics via map interaction
- observation of geospatial assets on map at runtime
- automations:
  - v1.5 - mobility events: UE connects to the closest PoA in range
  - v1.5 - UE movement: UE follows defined path according to speed & EOP
  - v1.5 - PoA in-range events: generates event listing all PoA in range
  - Future Release - net.char events: drive network characteristics based on distance from PoA
  - Provides a more complete emulation for Location and RNI services
  - others?

Want to know more on this feature: [Geospatial Information System (GIS)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/gis)
