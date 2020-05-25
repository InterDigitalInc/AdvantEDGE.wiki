- [Project History](#history)
- [Project Roadmap](#roadmap)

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
| Planned<br>06-2020 | 1.5.0 | <li> GIS support: Platform provides native Geo-spatial support in scenario; allows to geo-locate PoAs, UEs, etc. and provide value added scenario automation & visualizations<br><li>Multi-instance sandboxes: Platform allows to run multiple scenarios simultaneously<br><li>ETSI MEC 012: Support for Radio Network Interface Service (RNIS) API<br><li>Various usage improvements: Install via Ansible playbooks, containerized virtualization engine, Wiki, etc. 

  ## Project Roadmap
  The following features are considered & prioritized in "as-needed" basis

  | Feature | Description |
  | --- | --- |
  | Container Lifecycle Events| Platform allows to control a container lifecyle during a scenario execution |
  | Value added KPIs | Platform provides new KPIs to allow application prototyping & experimentation |
  | GIS support | Platform provides native Geo-spatial support in scenario; allows to geo-locate PoAs, UEs, etc. and provide value added scenario automation & visualizations |
  | Scenario Validation | Platform provides scenario validation capabilities |
  | New ETSI MEC Services | Platform supports new MEC services; RNIS (MEC012), WLAN API (MEC028) & BWM (MEC015) as the primary targets|
  | Network Connectivity Events | Platform allows to control network connectivity between nodes at scenario definition & run-time |
  | Mobile Edge/Fog Nodes | Platform allows mobility of edge nodes with creation and destruction of containers |
  | Model extension | Platform allows to model new network typologies and types |
  | Facilitate installation process | Simplify installation process by using Ansible|
  | Improved VM support | Provide guidance on installing AdvantEDGE in VM environment|
  | Asymmetric links throughput | Provide capability to configure links to have different Uplink & Downlink|
  | Latency jitter profiles | Provide capability to select jitter distribution model|
  | Compute & Memory limitations | Provide capability to limit compute & memory allocated to a container from within the scenario |
