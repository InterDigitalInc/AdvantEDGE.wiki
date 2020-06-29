# AdvantEDGE Sandbox Controller REST API
This API is the main Sandbox Controller API for scenario deployment & event injection <p>**Micro-service**<br>[meep-sandbox-ctrl](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-sandbox-ctrl) <p>**Type & Usage**<br>Platform runtime interface to manage active scenarios and inject events in AdvantEDGE platform <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /active

#### GET
##### Summary:

Get the deployed scenario

##### Description:

Get the scenario currently deployed on the platform

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Scenario](#scenario) |

#### DELETE
##### Summary:

Terminate the deployed scenario

##### Description:

Terminate the scenario currently deployed on the platform

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /active/{name}

#### POST
##### Summary:

Deploy a scenario

##### Description:

Deploy a scenario present in the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Scenario name | Yes | string |
| activationInfo | body | Activation information | No | [ActivationInfo](#activationinfo) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

### /active/serviceMaps

#### GET
##### Summary:

Get deployed scenario's port mapping

##### Description:

Returns the deployed scenario's port mapping<p> <li>Ports are used by external nodes to access services internal to the platform <li>Port mapping concept for external nodes is available [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/external-ue#port-mapping)

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| node | query | Unique node identifier | No | string |
| type | query | Exposed service type (ingress or egress) | No | string |
| service | query | Exposed service name | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [NodeServiceMaps](#nodeservicemaps) ] |
| 404 | Not found |  |

### /events/{type}

#### POST
##### Summary:

Send events to the deployed scenario

##### Description:

Generate events towards the deployed scenario.
Events:
<li>MOBILITY: move a node in the emulated network
<li>NETWORK-CHARACTERISTICS-UPDATE: change network characteristics dynamically
<li>POAS-IN-RANGE: provide PoAs in range of a UE (used with ApplicationState Transfer)
<li>SCENARIO-UPDATE: Add/Remove/Modify node in active scenario

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| type | path | Event type | Yes | string |
| event | body | Event to send to active scenario | Yes | [Event](#event) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |

### /replay

#### GET
##### Summary:

Get all replay file names

##### Description:

Returns a list of all replay files names present in the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ReplayFileList](#replayfilelist) |
| 404 | Not found |  |

#### DELETE
##### Summary:

Delete all replay files

##### Description:

Delete all replay files present in the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /replaystatus

#### GET
##### Summary:

Get status of replay manager

##### Description:

Returns status information on the replay manager

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ReplayStatus](#replaystatus) |
| 404 | Not found |  |

### /replay/{name}

#### GET
##### Summary:

Get a specific replay file

##### Description:

Get a replay file by name from the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Replay](#replay) |
| 404 | Not found |  |

#### DELETE
##### Summary:

Delete a replay file

##### Description:

Delete a replay file by name from the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | replay file name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

#### POST
##### Summary:

Add a replay file

##### Description:

Add a replay file to the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |
| replay-file | body | Replay-file | Yes | [Replay](#replay) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /replay/{name}/generate

#### POST
##### Summary:

Generate a replay file from Active Scenario events

##### Description:

Generate a replay file using events from the latest execution of a scenario

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |
| replayInfo | body | Replay information | Yes | [ReplayInfo](#replayinfo) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

### /replay/{name}/play

#### POST
##### Summary:

Execute a replay file present in the platform store

##### Description:

Execute a replay file present in the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /replay/{name}/loop

#### POST
##### Summary:

Loop-Execute a replay file present in the platform store

##### Description:

Loop-Execute a replay file present in the platform store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /replay/{name}/stop

#### POST
##### Summary:

Stop execution of a replay file

##### Description:

Stop execution a replay file

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Replay file name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |
