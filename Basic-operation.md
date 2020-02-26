AdvantEDGE comes pre-bundled with a demo scenario that allows for rapid experimentation.

Going through the deployment/termination steps of that scenario is a good introduction to basic AdvantEDGE operations.

## Pre-requisites
- Familiarize with [AdvantEDGE Concepts](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)
- [Deploy AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge)
- [Configure Monitoring](https://github.com/InterDigitalInc/AdvantEDGE/wiki/scenario-monitoring)

## Using demo scenario
Prior to using the demo scenario, perform [these tasks](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/examples/demo1/README.md#using-the-scenario):
- Build demo applications (_optionally use pre-built binaries_)
- Dockerize demo applications
- Start iperf proxy

## Import Demo1 Scenario in AdvantEDGE
From AdvantEDGE GUI
- Select _Configure_ from Drawer
- Click on _Import_
- Browse to `AdvantEDGE/examples/demo1/` and select `demo1-scenario.yaml`
- Once the scenario topology appears, click on _Save_

> You successfully imported the scenario in AdvantEDGE internal storage. <br>Next time you need to use it, simply click on _Open_ and select it from the drop-down menu

## Deploy Demo1 Scenario
From AdvantEDGE GUI
- Select _execute_ from the Drawer
- Click on _Deploy_
- Select `demo1` from the drop-down menu

> After the scenario is deployed, a table appears below the topology graph and indicates status information about the scenarion deployment

## Experiment with Demo1 Scenario
The Service Maps that appears in the status table indicates which port the external UE should use to reach a given service.

> Make sure iperf-proxy was previously started. See [start the iperf-proxy](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/examples/demo1/README.md#start-iperf-proxy)

For an external Demo UE, we will use a browser (can be on a different computer)

- Access the demo edge service from the external UE
  - Open address `<AdvantEDGE-node-ip-address>:31111` <br> _The demo edge service instance closest to the PoA of ue2-ext serves the Demo GUI which constantly refreshes with localized edge data_

  > Verify that
  > - Node Instance Name (Demo GUI) matches demo edge service name closest to the PoA of _ue2-ext_ (AdvantEDGE GUI)

- Send a mobility event to _ue2-ext_
  - In _Execute_ window, click on _Create Event_
  - Select _UE-MOBILITY_ event type
  - Select _ue2-_ext_
  - Select _zone2-poa1_
  - Click on _Submit_

  > Verify that
  > - _ue-2-ext_ PoA changed on the topology graph (AdvantEDGE GUI)
  > - Node Instance Name and Image changed (Demo GUI) <br>_Information now originates from edge node closest to the new poa_

- Trigger an application state transfer
  - In Demo GUI, click on _Restart Counter_
  - State counter starts to increment in the edge service <br>_This counter is a "UE state" that lives in the demo edge service, the GUI only displays the value from its localized edge_
  - Send a mobility event to move _ue2-ext_ to _zone1-poa2_

  > Verify that
  > - _ue-2-ext_ PoA changed on the topology graph (AdvantEDGE GUI)
  > - Node Instance Name and Image changed (Demo GUI)
  > - The counter did not reset to 0 (Demo GUI)
  <br>The UE state (counter) was transferred to the newest edge insance

- Observe traffic
  - Select _monitor_ from the Drawer
  - Select Network Metrics Aggregation from the dashboard dropdown menu
    - Dashboard show latency, uplink/downlink throughput and events experienced between the _src_ process and all other processes of the scenario
    - Sending a Network Characteristic event from the _execute_ tab will show the event on the graphs and change in metrics can be observed
  - Select Network Metrics Point-to-Point from the dashboard dropdown menu
    - Dashboard show latency, uplink/downlink throughput and events experienced between the _src_ process and _dest_ process of the scenario
    - Sending a Network Characteristic event from the _execute_ tab will show the event on the graphs and change in metrics can be observed

## Terminate Demo Scenario
From AdvantEDGE GUI
  - Select _Execute_ from Drawer
  - Click on _Terminate_ <br>_After the scenario is terminated, the status table shows the termination status; a new scenario can be deployed only when all pods have been terminated_
