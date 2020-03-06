The AdvantEDGE GUI can be accessed using a standard browser on port 30000 of the node where AdvantEDGE is deployed

Either `<your-node-ipaddress>:30000` or `<your-node-URL>:30000` should do the trick
> We currently do not perform cross-browser compatibility tests <br>Therefore your best chance of success is using Chrome

The GUI is sub-divided in 3 main areas:
- Top Bar
- Drawer (to the left)
- Main Area

The Top Bar is a fixed element that is always visible. It identifies the AdvantEDGE Contoller application and contains a health indicator of the platform
> Health indicator verifies that the AdvantEDGE Core components are present and running

The Drawer allows to select which view to display in the Main Area. It can be hidden by clicking on the InterDigital logo in the top bar.

Drawer Item | Description
------ | --------
_[Configure](#configuration-view)_ | Scenarios management operations (create/delete/open/import/export)
_[Execute](#execution-view)_ | Scenarios runtime operations (deploy/terminate/events)
_[Monitor](#monitoring-view)_ | Scenario monitoring (visualization dashboards)
_[Settings](#settings-view)_ | AdvantEDGE platform settings

The following sections provide useful information about each of the Main Area views.

## Configuration View
The Configuration view provides a graphical interface for the AdvantEDGE platform user to perform scenario management operations. You can use this view to create, update &delete scenarios in the platform backend persistent store.
> To learn more about scenarios check out the Network Model section of the [Platform Concepts wiki page](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-model)

The Configuration view is divided into the following sections:
- Headline bar
- Scenario visualisation area
- Network element configuration pane
- Network element table

### Headline Bar
The headline bar is always visible within the Configuration view. It provides the following buttons:

#### NEW
Create a new scenario:
- Opens a dialog prompt for a new scenario name
  - Validates the scenario name format & length
  - Verifies that scenario does not already exist in backend store
- Creates a new empty scenario
  - Displays the new scenario in the visualization area
  - Opens the Network Element configuration pane
  - Shows the Network Element table with a single _SCENARIO_ element

> **NOTE:** Operation fails silently if a scenario with the same name already exists. In this case you must click on NEW again and enter a unique scenario name.

> **NOTE:** At this point the scenario exists only in the frontend. Any operations performed on the scenario will be lost if the browser is refreshed. To persist the new scenario you must send it the the backend store using the _SAVE_ button.

#### OPEN
Open an existing scenario:
- Opens a dialog with a drop-down list of scenarios stored in the backend store
- Retrieves the selected scenario and loads it into the frontend
  - Displays the selected scenario in the visualization area 
  - Opens the Network Element configuration pane
  - Shows the Network Element table with the list of elements in the selected scenario

> **NOTE:** Any unsaved changes to a scenario being configured in the frontend will be lost when another scenario is opened.

> **NOTE:** Operations performed on the scenario will only be persisted when sent to the backend store using the _SAVE_ button.

#### SAVE
Save scenario modifications:
- Opens a dialog prompt for the scenario name to be saved
  - Defaults to the name of the currently configured scenario
  - Provides _Save As_ functionality by allowing you to change the scenario name
  - Validates the scenario name format & length
- Sends the latest scenario to the backend where it is added to the persistent store

> **NOTE:** Once saved, there is no means of retrieving the previously saved version.

> **NOTE:** This operation overwrites any existing scenario with the same name. Be careful to use a unique name when saving to another scenario name.

#### IMPORT
Import a scenario from a _yaml_ file:
- Opens a file explorer to find the scenario file to import
- Loads the chosen scenario file into the frontend
  - Displays the imported scenario in the visualization area 
  - Opens the Network Element configuration pane
  - Shows the Network Element table with the list of elements in the imported scenario

> **NOTE:** Any unsaved changes to a scenario being configured in the frontend will be lost when a scenario is imported.

> **NOTE:** At this point the scenario exists only in the frontend. To persist the imported scenario you must send it the the backend store using the _SAVE_ button.

> **NOTE:** Scenario validation during import operation is limited. We recommend a visual inspection of the network elements after import.

#### EXPORT
Export a scenario to a _yaml_ file:
- Opens a dialog prompt for the name of the _yaml_ file to be created
  - Defaults to the name of the currently configured scenario
- Downloads the exported file in the browser
  - Creates a unique download file name if file already exists

### Scenario Visualization Area
This area is only visible when a scenario is being configured. It provides a visual representation of the network element hierarchy for the scenario being configured. 
It is updated whenever a scenario is created, updated, opened, imported or deleted.

We use a 3rd party graphing tool called [vis.js](https://visjs.org/) to create a network view of the scenario elements. You can drag and zoom the network view using the provided controls or using your mouse click & scroll buttons.

The scenario visualization shows basic network element information such as type, name & network characteristics directly in the graph. For more details on a specific element you can click on it to open it in the network element configuration pane. You can switch between elements by clicking on a new one or on the graph background. You can set the network element positions using click & drag.

### Network Element Configuration Pane
This pane is only visible when a scenario is being configured. It provides a means of creating, editing, deleting & cloning network elements in the scenario. It provides the following buttons:

> **NOTE:** There is no _EDIT_ button. To edit an element you must click on it in the scenario visualization area.

> **NOTE:** Any updates made to the scenario using this pane will only be persisted when sent to the backend using the headline bar _SAVE_ button.

#### NEW
Configure a new scenario element:
- Enabled when no element is currently selected for editing
- Provides a set of forms to configure a new network element
- When applied, adds the new element to the scenario

Element configuration fields:

##### Element Type
Drop-down list of scenario element types. Divided into layers according to the [Network Model](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-model).

##### Parent Node
Drop-down list of available parent nodes. Only shows valid & available parent elements.

##### Unique Element Name
Text field to input network element name. Accepts lowercase alphanumeric or '-' or '.' with a limit of 30 characters.

##### Latency / Latency Variation / Packet Loss / Throughput
Number fields to input element network characteristics. Network characteristics are described in more detail [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-characteristics). 

##### Container Image Name
Text field to input docker container image name to run. By default, pulls images from [Docker Hub](https://hub.docker.com/) to your local registry. You may use another registry by adding the URL in the container image name (e.g. _meep-docker-registry:30001/demo-server_).

##### Port
Number field to input the service port to expose in the k8s pod. This port is pod-specific and can be accessed by all other pods.

> **NOTE:** Although the backend supports a set of service ports, the frontend currently supports a single service port. If you need to expose more than 1 service port, you must do so using user-defined charts.

##### External Port
Number field to input the service port to expose in the k8s cluster. This port maps to a k8s NodePort and must be unique within the cluster. Valid values range from 30000 to 32767.

External ports provide direct access from clients running outside the k8s cluster to a service running in a k8s pod. This connection **is not impacted by network characteristics** defined in the scenario.

> **NOTE:** To access an internal service and apply network characteristics to the connection you must configure an external node.

##### Protocol
Drop-down list of currently supported service protocol types.

##### Group Service Name
Text field to input the Mobility Group service name. This service identifies the service group to which a service instance belongs.

Several instances may join the same mobility group in order to offer a multi-edge service. Each service instance must register with the Mobility Group Manager as specified in the [Application State Transfer service](https://github.com/InterDigitalInc/AdvantEDGE/wiki/state-transfer).

##### GPU Count
Number field to input the number of required GPUs to reserve. The pod will not be scheduled unless the requested number of GPUs are available.

##### GPU Type
Drop-down list of currently supported GPU types.

##### Environment Variables
Text field to input a list of environment variables to set in the k8s container. Accepts a comma-separated list of variables (e.g. VAR=value\[,VAR=value\]) with alphanumeric or '_' or '-' or '.' characters.

##### Command
Text field to input the command to execute on container startup. This command replaces the default container entry point.

##### Arguments
Text field to input the arguments to pass to the container entry point command.

##### Placement Identifier
Text field to input the k8s node identifier where the pod must be scheduled. More details are provided in the [Pod Placement](https://github.com/InterDigitalInc/AdvantEDGE/wiki/pod-placement) wiki page.

##### External App / Ingress Service Mapping / Egress Service Mapping
Checkbox to indicate if the application is running externally to the k8s cluster.

When configuring an external application, text fields are enabled to input ingress & egress service mappings as detailed in the [External Nodes](https://github.com/InterDigitalInc/AdvantEDGE/wiki/external-nodes) wiki page.

##### User-Defined Chart
Checkbox to indicate if the application must be installed using a user-provided helm chart. When unchecked, the backend will automatically generate a helm chart using the configured values. When checked, the backend will install the user-provided helm chart.

When installing the user-defined chart, the _--name_ argument and the _fullnameOverride_ variable are both passed and set to the value **_\<scenario name\>-\<unique element name\>_**. This permits the installation of several instances using the same helm chart.

> **NOTE:** For more information on writing helm charts see the [Helm](https://helm.sh/) website or the [Helm Charts repository](https://github.com/helm/charts) for examples.

##### User Chart Location
Text field to input the user-defined chart location **on the backend host where the Virtualization Engine is running**. A full path is required, with the exception of the '~' character that is replaced by the _$HOME_ path.

##### User Chart Group
Text field to input the user chart service information. This field provides the necessary details about the user chart service to enable network characteristics and mobility group management. If not specified, the user chart services may be accessed but will bypass traffic management.

The field is formatted as follows: _`Svc instance:svc group name:port:protocol`_
- **_Svc instance:_** Name of exposed user chart service
- **_Svc group name:_** Mobility group name to which service belongs (optional)
- **_Port:_** Service port
- **_Protocol:_** Service protocol

> **NOTE:** The platform currently supports provisioning for a single user chart service.

##### User Chart Alternate Values
Text field to input the path to an alternate _values.yaml_ file to use during chart installation. A full path is required, with the exception of the '~' character that is replaced by the _$HOME_ path.

#### DELETE
Remove an existing scenario element:
- Enabled when an element is selected in the visualization area
- Removes the existing element from the scenario
  - Updates the network visualization
  - Updates the network element table

#### CLONE
Copy an existing scenario element with its child elements:
- Enabled when an element is selected in the visualization area
- Creates a new element and copies all configuration field values
  - A new unique name is automatically generated
  - The parent node field is cleared and must be manually selected
- When applied, adds the cloned node to the scenario and automatically clones the child elements
  - To avoid creating an invalid scenario, the following configuration fields are cleared for all cloned child elements:
    - External Port
    - Ingress service mapping
    - Egress service mapping

#### CANCEL
Cancels network element configuration changes:
- Enabled when an element is being configured
- Makes no changes to the scenario
- Returns element configuration pane to its original state

#### APPLY
Applies the network element configuration changes:
- Enabled when an element is being configured
- Verifies element field values for scenario validity
  - Provides visual error feedback
- Creates a new element or updates an existing element in the scenario
  - Updates the network visualization
  - Updates the network element table
  - Returns element configuration pane to its original state

### Network Element Table
This table is only visible when a scenario is being configured. It provides a list of network elements for the scenario being configured. It is updated whenever a scenario is created, updated, opened, imported or deleted.

The table provides basic element information such as name, type, parent name & total element count. The table is sortable, which makes it useful for quickly identifying network elements in larger scenarios.

## Execution View
The Execution view provides a graphical interface for the AdvantEDGE platform user to perform scenario runtime operations. It is divided into the following sections:
- Headline bar
- Event configuration bar
- Dashboard configuration bar
- Visualization dashboard
- Manual event pane
- Replay event pane
- Process status table

### Headline Bar
This bar is always visible within the Execution view. It provides the following buttons:

#### DEPLOY
Activate a scenario:

#### SAVE
Save deployed scenario:
- Opens a dialog prompt for the scenario name to be saved
  - Validates the scenario name format & length
- Sends the current state of the deployed scenario to the backend where it is added to the persistent store

> **NOTE:** This operation overwrites any existing scenario with the same name. Be careful to use a unique name when saving the deployed scenario.

#### TERMINATE
Deactivate a deployed scenario:

#### REFRESH
Refresh the frontend state of the deployed scenario:

#### EVENT
Open the event configuration bar:

#### DASHBOARD
Open the dashboard configuration bar:

### Event Configuration Bar

### Dashboard Configuration Bar

### Visualization Dashboard

### Manual Event Pane

### Replay Event Pane

### Process Status Table


## Monitoring View
The Monitoring view provides an interface for the AdvantEDGE platform user to view and edit external monitoring dashboards.

The Monitoring view is divided into the following sections:
- Headline bar
- Dashboard configuration pane
- Visualization iframe

### Headline Bar
This bar is always visible within the Execution view. It provides the following buttons:

#### DASHBOARD
Loads the selected dashboard URL in the visualization iframe.

#### EDIT
Opens the dashboard configuration pane to edit the list of dashboard URLs.

#### OPEN GRAFANA
Loads the Grafana frontend in a new browser tab with a connection to the _meep-grafana_ backend microservice. The Grafana web application may be used to view the default dashboards or to create and edit new user-defined dashboards.

### Dashboard Configuration Pane
This section provides an editable list of dashboards. The default dashboards can't be removed or modified. Additional dashboards can be added, modified or removed as follows:

> **NOTE:** Any user-configured dashboards will be deleted if the web application local storage is cleared via the browser or the Settings View button to clear the UI cache.

**Create Dashboard:**
- Click _NEW_
- Enter dashboard Name & URL
- Click _APPLY_

**Edit Dashboard:**
- Modify dashboard Name & URL
- Click _APPLY_

**Delete Dashboard:**
- Click checkbox next to dashboards to be deleted
- Click _DELETE_
- Click _APPLY_

### Visualization Iframe
This section uses an iframe to load the selected dashboard URL into the frontend.

> **NOTE:** Certain websites don't allow iframe embedding. Dashboards will only load if the _X-Frame-Options_ are not set in the http response.


## Settings View
The Settings view provides an interface for the AdvantEDGE platform user to configure frontend settings and view platform information.

The Settings view is divided into the following sections:
- Headline Bar
- Execution Settings
- Development Settings
- Local Storage Settings
- About Information

### Headline Bar
This bar is always visible within the Settings view. It provides a single button to reach this wiki page.

### Execution Settings
This section provides the following scenario execution options:

#### Automatic Refresh
Checkbox & Number field to enable automatic polling of the deployed scenario in the backend. If checked, when you are in the Execute View the frontend will poll the backend for the deployed scenario at the interval specified in the settings. This will trigger a periodic refresh of the Execute View visualization to match the latest backend state.

### Development Settings
This section provides the following developer options:

#### VIS Configuration Mode
Checkbox to enable development settings for the Configuration & Execution View visualizations. If checked, you will have access to visualization configuration options to edit the [vis.js](https://visjs.org/) graph look & feel.

### Local Storage Settings
This section provides the following browser options:

#### Clear UI Cache
Button to trigger deletion of the web application local storage. Certain frontend settings are persisted in the browser local storage to recover from a browser refresh. This button clears the local storage and resets the frontend state to its default values.

> **NOTE:** Clearing the UI cache should only be necessary in certain version upgrade cases where state values may have changed. This should not happen often.

### About Information
This section provides details about the running frontend version.

