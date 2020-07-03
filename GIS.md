## Feature Overview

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

GIS feature is composed of these components:
  - Map server: Open Map Tiles is used to serve map data required by the frontend
  - gis-engine: implements the GIS REST API
  - Database: Postgres/Postgis backend database to store geospatial assets & perform calculations

## How to use GIS feature

#### Map provisioning
AdvantEDGE provides an integrated GIS service but does not provide any Map data out of the box.

As such, prior to using the feature, it is necessary to download the desired vector/raster map tiles that you will need for your experiment. These can be downloaded from [Open Map Tiles](https://openmaptiles.com/downloads/planet/) - we tested with _OpenStreetMap Vector Tiles_<br>
At the time of writing, most these maps have a free version available to experiment but may require a license fee for newer versions or to use in other contexts.

Note that the Planet map file represent ~60GB of data, we therefore recommend to use only the region for which you are experimenting.

Once the map `.mbtiles` file is downloaded, copy it in the following location `<your-installation-folder>/.meep/omt`<br>
A single `.mbtiles` file is supported.

#### Scenario Configuration
In order to use the capabilities offered by GIS, it is necessary to configure geospatial information in the scenario.

As such, information can be added to an existing scenario or a new scenario can be configured from scratch.

As shown on the picture, from the configuration pane it is possible to toggle visualization between the network hierarchy or the map view (top left corner) and editing the various scenario nodes (UE, PoA, edge, fog, cloud) to configure geospatial data.

It is possible to interact with the map to place an element on the map, move an existing element position or define/modify a path for a moving asset such as a UE.<br>
Other data such as PoA signal radius, speed or EOP action are defined directly in the configuration pane.<br>
 Note that when interacting with the map to configure geospatial data or any other configuration field, it is necessary to hit the `APPLY` button so modifications are retained.

![gis-config.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-config.png)

Once the model has been updated, save it in the scenario store.

#### Scenario execution
At deployment time, a scenario containing geospatial data will automatically populate the gis-engine databases.

From the execution tab, it is possible to visualize assets on a map by selecting the map view from the dashboard menu.

![gis-exec-dashboard.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-exec-dashboard.png)

Once the scenario is successfully deployed, the gis-engine will refresh location of the various assets according to scenario evolution.

If everything is static on the map, you may need to enable one or more automation modes; this is done by opening the event menu and selecting `automation` as shown below.

![gis-exec-event.png](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/gis-exec-event.png)

Automations:
- _Movement_ - toggles UE movement according to their respective paths
- _Mobility_ - toggles automatic generation of mobility events
  - Note that as of version 1.5 - a UE is always connected to the closest PoA (even if out of range).
  - version 1.6 will support disconnected UEs
- _PoA in range_ - generates the PoA in range events necessary for the state transfer service
- _Net.Char_ (future) - will modulate UE's network characteristics based on distance from the PoA
- _Others_ you are welcome to submit feature requests if you see new use cases
