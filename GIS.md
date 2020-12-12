## Feature Overview

Starting with version 1.5, AdvantEDGE provides a built-in Geospatial Information System (GIS) that integrates with scenarios.

This feature provides the following capabilities:

- Definition of geospatial characteristics for different asset types
  - _Coordinates:_ devices (UE), point-of-access (PoA) & compute nodes (fog, edge, cloud)
  - _Wireless signal range limits:_ PoAs
  - _Path/speed/end-of-path (EOP) actions:_ UEs
  - _Wireless type support & priorities:_ UEs
- Map interactions:
  - Configuration & visualization of geospatial characteristics
  - Observation of geospatial assets on map at runtime
- Automations:
  - _Mobility events:_ UE connects to PoA according to PoA Selection algorithm
  - _UE movement:_ UE follows defined path according to speed & EOP action
  - _PoA in-range events:_ generates event listing all PoA in range
  - _Network Characteristic update events:_ drive network characteristics based on distance from PoA (**v1.6**)
  - Provides a more complete emulation for Location, RNI & WAI services

GIS feature components:
  - _Map server:_ Open Map Tiles is used to serve map data required by the frontend
  - _GIS Engine:_ Implements the GIS REST API
  - _Database:_ Postgres/Postgis backend database to store geospatial assets & perform calculations

## How to use GIS feature

### Map Provisioning
AdvantEDGE provides an integrated GIS service but does not provide any Map data out of the box. Prior to using the feature, it is therefore necessary to download the desired vector/raster map tiles that you will need for your experiment. These can be downloaded from [Open Map Tiles](https://openmaptiles.com/downloads/planet/) (we tested with _OpenStreetMap Vector Tiles_). Most maps have a free version available to experiment but may require a license fee for newer versions or to use in other contexts.

> **NOTE:** The Planet map file represent ~60GB of data, we therefore recommend to use only the region for which you are experimenting.

Once the map `.mbtiles` file is downloaded, copy it in the following location `<your-installation-folder>/.meep/omt`

> **NOTE:** Only a single `.mbtiles` file is supported at once.

### Scenario Configuration
To use the capabilities offered by GIS, it is necessary to configure geospatial information in the scenario, either by updating an existing scenario or  creating a new scenario from scratch.

As shown below, the configuration pane enables toggling of the visualization between the network hierarchy and map views (top left corner). Both views may be used to select and configure or edit geospatial data for the various scenario nodes (UE, PoA, edge, fog, cloud).

The map view is used to interactively place elements on the map, change existing element positions and define or modify paths for moving assets such as a UE.

The configuration pane is used to set other data such as PoA signal radius, speed, EOP action or UE supported wireless types.

> **NOTE:** When interacting with the map to configure geospatial data or any other configuration field, it is necessary to hit the `APPLY` button to retain modifications.

![gis-config.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-config.png)

Once the model has been updated, save it in the scenario store.

### Scenario Execution
At deployment time, a scenario containing geospatial data will automatically populate the GIS Engine databases.

From the execution tab, it is possible to visualize assets on a map by selecting the map view from the dashboard menu.

More details about a specific asset can be obtained by clicking on it in the map; this provides the latest available asset information.

![gis-exec-dashboard.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-exec-dashboard.png)

Once the scenario is successfully deployed, the GIS Engine will refresh the location of the various assets according to scenario evolution.

### Automations
If everything is static on the map, you may need to enable one or more automation mode; this is done by opening the event menu and selecting `automation` as shown below.

![gis-exec-event.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-exec-event.png)

The following automations are supported:
- _Movement_ - toggles UE movement according to their respective paths
  - Updates UE position along its path every 1 second
  - Runs PoA Selection algorithm and UE measurement calculations after every update (**v1.6**)
- _Mobility_ - toggles automatic generation of mobility events
  - Mobility event sent for each UE when its selected PoA has changed
  - UE always connects to the closest PoA, even if out of range (**v1.5**)
  - PoA Selection algorithm (described below) determines which PoA a UE connects to (**v1.6**)
- _PoA in range_ - generates the PoA in range events necessary for the state transfer service
  -  PoA in range event sent for each UE when its list of in-range PoAs has changed
- _Network Characteristics_ - modulates UE network characteristics based on distance from the PoA
  - Not supported (**v1.5**)
  - Sends Network Characteristic update events according to the following algorithm (**v1.6**):
    - PoA ranges are split into 4 concentric steps (linearly proportional to POA distance over radius)
    - Determine which PoA range step each UE is currently located in relative to its associated PoA
    - Calculate & apply maximum available UE throughput as a fraction of the maximum PoA throughput
    - NOTE: Throughput only updated when UE changes POA range step 

## PoA Selection
The GIS Engine calculates the distance from each UE to every PoA in order to determine if they are in range and to select which PoA a UE must attach to. This information allows the GIS Engine to automate Mobility, PoA in range and Network Characteristic update events when enabled.

To determine which PoA a UE must attach to, the following algorithm is used:

- No PoA in range:
  - UE selects no PoA
  - Automation:
    - _Mobility:_ A _DISCONNECTED_ Mobility event is sent
    - _PoA in range:_ PoA list is set to an empty list
    - _Network Characteristics_: Packet loss is set to 100%
- PoA(s) in range:
  - UE selects PoA with highest priority wireless type
    - If multiple PoAs with highest priority type, closest PoA is chosen
    - If already attached to PoA with highest priority type, remains attached until out of range
  - Automation:
    - _Mobility:_ Selected PoA is set
    - _PoA in range:_ PoA list is set to all PoAs in range
    - _Network Characteristics_: Characteristics  calculated based on distance from the selected PoA
