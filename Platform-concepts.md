Topic | Abstract
------|------
[Micro-service Architecture](#micro-service-architecture) | An overview of the platform architecture
[Network Model](#network-model) | A representation of the hierarchical network model used to define a scenario and perform emulation
[Wireless Connectivity](#wireless-connectivity) | A presentation of the different radio technologies modeled and the connectivity model emulated between the terminal and network nodes.
[Network Characteristics](#network-characteristics) | A presentation of the different network characteristics that can be defined to control network traffic between a scenario actors
[Compute Characteristics](#compute-characteristics) | (TO DO) A presentation of the different computing characteristics that can be defined to control the behavior of a compute node`
[Events](#events) | A description of the event subsystem that defines the capabilities offered to a user for influencing the real-time execution of a scenario
[External Nodes](#external-node-support) | A description of capabilites offered for integrating external node with the AdvantEDGE platform
[Geospatial Modeling](#geospatial-modeling) | An overview of the Geospatial Information System (GIS) capabilities offered by the platform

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
_WAI Service_ | Provide an ETSI-MEC compliant WLAN Access Information Service API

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

## Wireless Connectivity
AdvantEDGE supports 4G, 5G and WLAN wireless connectivity types for PoAs within a scenario and a PoA supports a unique technology. Wireless connectivity is reserved for user terminals while edge and cloud nodes are considered wired (e.g. not supporting wireless edge nodes yet)

Accordingly, user terminals can be configured to support a subset or all existing wireless connectivity types. The wireless technologies of a terminal can also be prioritized in case a terminal is in range of several PoAs; in that case a UE woudl connect via the highest priority wireless technology which is physically the closest to the terminal.

User terminals also support having no connectivity; this can happen if the initial state has been configured as disconnected, if a terminal is out of range of all supported PoAs (when using the GIS automation) or when a user sends a Mobility event to `DISCONNECTED` destination.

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

### Compute Characteristics
AdvantEDGE supports the following compute characteristics: CPU limits (min & max), memory limits (min & max).

These can be specified at scenario configuration time and cannot be dynamically updated once a scenario is deployed. The compute characteristics are handled by the K8s platform.

CPU limitation will reserve the minimum value and automatically cap CPU usage to the to the maximum value specified.
CPU units can be specified as a fraction ( ex: 1.3, 0.5, 0.25 etc.); 1 CPU corresponds to 1 Core, 1 vCPU or 1 Hyperthread depending on the host platform you are running on.

Memory limitation will reserve the minimum value and automatically cap memory usage to the to the maximum value specified.
Memory units are in MegaBytes.

A workload will not execute if the system does not have enough resources to satisfy requirements; the following rules apply:

Min Specified | Max Specified | Description
---------|------------|------------
Yes | Yes | Both values are used as specified
Yes | No  | Min is used and the container has no limits
No  | Yes | Max is used & Min equals Max
No  | No  | No limits from available shared resources

### Path example ###
A path is a collection of segments with each segments having its own network characteristics.<br>

Two processes exchanging data in one direction is called a flow. A flow contains a path. A path is unidirectional.<br>

The following provides a general overview of a path-segments evaluation between processes executing in different physical locations for a given scenario.
[![path-segments](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/segments.png)

## Events

Events can be triggered against a scenario to modify the running network model topology and network characteristics; these events are described below.

Event | Description
---------|------------
Network Mobility | A network mobility event represents a Physical Location (e.g. a UE terminal, a fog node or an edge node) that changes its parent Network Location (e.g. a PoA for UE terminals or fog node, or Zone for edge node). When such an event happens, the network characteristics affecting the moved element are re-calculated by AdvantEDGE. Network mobility also allows to send `DISCONNECTED` event to terminals.
Network Characteristic Update | A network characteristic update event is used to apply, at runtime, new network characteristics to the selected network element. All traffic flows passing through or reaching the updated network element must be re-calculated and re-applied.

There are several modes of firing events towards a scenario at runtime.

Mode | Description
---------|------------
Manual (via GUI)| From the GUI it is possible to fire events that modify the network topology or characteristics.
Manual (via REST API) | AdvantEDGE implements the [Sandbox Controller API](https://github.com/InterDigitalInc/AdvantEDGE/wiki/api-sandbox-ctrl). This API is used by the GUI and provides the same capabilies; generating event programatically via the REST API is useful in certain scenarios.  
Automated | GIS engine introduces a geospatial aspect to scenarios. This geospatial dimention allows to define PoA and UE location and signal radius; enabling automation of various simulation aspects. The following automations are currently supported: terminal movement, mobility events, PoAs in terminal range and network characteristics. More details are available in the [Geospatial Modeling](#geospatial-modeling) section
Replay | All events sent during a scenario session (manual or automated) are captured and can saved in a replay file. In turn, replay files can be used to re-generate events previously recorded following the same timing as originally recorded. Replay files can be executed once or replayed in a loop.

With regards to events, the following must be understood:
- When an scenario node moves in the network, the child elements follow their parent and network characteristics need to be re-calculated accordingly by the platform.
- With regards to the AdvantEDGE model, when a Physical Location is moved, its associated Processes (e.g. edge-apps, ue-apps) are also moved and follow the Physical Location to its new parent Network Location.

_Process Mobility Feature_ : It is now possible to move a process between two Physical Locations; when triggering such event, the process is currently not re-started and only its network characteristics are updated. In the future, such mobility event will be improved to involve a process re-deployment.

## External Node Support
AdvantEDGE supports experimenting with applications and services that run on nodes external to the platform.

One of the complexities of supporting external nodes is applying network characteristics to the traffic flows as if they were running on the simulation platform.

To enable this use case, AdvantEDGE creates a K8s pod that runs on the platform for **each** external node. External applications accessing internal services (edge/fog/distant cloud), or internal applications accessing external services must do so by routing traffic flows through their respective shadowing pod. This makes it possible for AdvantEDGE to track an external node location through the network and to apply the required network characteristics to that node.<br>

Want to know more on this feature: [External Nodes](https://github.com/InterDigitalInc/AdvantEDGE/wiki/external-nodes)

## Geospatial modeling
AdvantEDGE provides a built-in Geospatial Information System (GIS) that integrates with scenarios.<br>

GIS Configuration | Description
------ | ------
Device coordinates | Terminal (UE), point-of-access (PoA) & compute nodes (fog, edge, cloud) can be configured in the scenario and geolocated on the map
Wireless signal limits | Signal radius of PoAs can be configured in the scenario
Terminal movement | It is possible to define a path for terminals and configure the terminal's speed and end-of-path (EOP) behavior
Zone color coding | Zones can be assigned a color so that all PoAs belonging to a zone can easily be recognized on the map
Map interactions | To facilitate configuration, geolocation of objects and path definitions are performed by interacting with the map

GIS Runtime | Description
------ | ------
Runtime map | Real-time observation of geospatial assets position while a scenario is executing
Mobility events Automation | Mobility events are automated based on terminal position and available wireless signal; terminal connects to the closest supported PoA in range and supports disconnection event when no suitable wireless signal is available
UE movement automation | Terminals follow configured path according to speed & EOP behavior configured; terminals can be paused if desired
PoA in-range events | Application state transfer requires to know PoAs in range of the UE; these events can be automatically generated as the UE moves throught he network
Net.char events automation | A terminal's throughput is influenced by its signal strength; network characteristics can thgerefore be automated using distance to PoA of the terminal
ETSI MEC Services | Some ETSI MEC services have geospatial component which is now integrated with GIS to provide accurate emulation

Want to know more on this feature: [Geospatial Information System (GIS)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/gis)
