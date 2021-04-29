- [Project History](#project-progression)
- [Project Roadmap](#project-roadmap)

## Project Progression
| Timeline | Version | Description |
|---|---|---|
| 07-2018 |  | Project start
| 09-2018 |  | Demo: Single-zone Drones Edge-DAA @ Edge Congress (Berlin)<br>_DAA = Detect-And-Avoid_
| 02-2019 |  | Demo: Multi-zone Drones Edge-DAA @ MWC (Barcelona)<br>_DAA = Detect-And-Avoid_
| 05-2019 | [1.0.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.0.0) | Limited release to select partners |
| 07-2019 | [1.1.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.1.0) | Feature release |
| 09-2019 | [1.2.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.2.0) | <li>Apache 2.0 Open Source Release<br><li>Demo: OpenRTiST real-time video style transfer @ Edge Congress (London)
| 11-2019 | [1.3.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.3.0) | Feature release
| 03-2020 | [1.4.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.4.0) | <li> Feature release<br><li>Demo: In-Home Edge Gaming @ MWC (Barcelona)<br>_Demo Canceled due to COVA19 Virus_ :(
| 06-2020 | [1.5.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.5.0) | <li> Feature release<li> GIS support<li>Multi-user sandboxes<li>ETSI MEC 012 Radio Network Interface Service (RNIS)<li>Ansible playbooks install (beta)<li> containerized virt-engine<li>Net.Char.: Asymmetric max throughput + selectable jitter distribution<li>ingress controller (port 80/443)
| 12-2020 |[1.6.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.6.0)|<li>New MEC Service: ETSI-MEC WLAN Access Information Service (WAIS)<li>ETSI MEC RNIS & Location Service graduate to v2.1.1<li>Support different PoA radio technologies (5G/4G/WLAN), UE radio technologies & UE disconnected state<li>Possibility to limit CPU and Memory on scenario pods<li>Network characteristics automaion based on geolocation<li>Zone color coding on map + other map improvements<li>Platform API and GIS engine API improvements<li>Ansible playbook for dev. environment<li>Support for Ubuntu 20.04/K8s 1.19 & transition to Helm v3<li>Support for Open API v3.0 specifications<li>Various deployment knobs added (Let's Encrypt CA certs, max users, session management, user roles, OAuth) to support diverse deployments of the platform<li>Various bug fixes
|01-2021 | [1.6.1](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.6.1)| <li>Helm related hotfix
|04-2021 | [1.7.0](https://github.com/InterDigitalInc/AdvantEDGE/releases/tag/v1.7.0)| <li>Process lifecycle API to control containers @ scenario runtime<li>Network reachability/connectivity to control reachability of the network @ scenario runtime<li>Improved platform monitoring & KPIs (Prometheus)<li>New dashboards<li>RNIS improvements (L2Meas, measurement reports) 
|09-2021 | 1.8.0| TBD

## Project Roadmap
The following features are considered & prioritized in "as-needed" basis

| Feature | Description |
| --- | --- |
| Process Lifecycle Events| Platform allows to control a container lifecyle during a scenario execution |
| Value added KPIs | Platform provides new KPIs to allow application prototyping & experimentation |
| Scenario Validation | Platform provides scenario validation capabilities |
| New ETSI MEC Services | Platform supports new MEC services; WLAN API (MEC028) & BWM (MEC015) as the primary targets|
| Network Connectivity Events | Platform allows to control network connectivity between nodes at scenario definition & run-time |
| Mobile Edge/Fog Nodes | Platform allows mobility of edge nodes with creation and destruction of containers |
| Model extension | Platform allows to model new network typologies and types |
| Improved VM support | Provide guidance on installing AdvantEDGE in VM environment|
| Security improvements | Provide login/logout capabilities
| Multi-user isolation | Isolate user sandboxes
| Disconnected compute node | Support disconnected compute nodes (may be related to Network Connectivity Events)
| Metrics recording trigger | Start recording metrics on a user generated events
  
