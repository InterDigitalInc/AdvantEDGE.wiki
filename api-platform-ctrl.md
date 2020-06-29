# AdvantEDGE Platform Controller REST API
This API is the main Platform Controller API for scenario configuration & sandbox management <p>**Micro-service**<br>[meep-pfm-ctrl](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-platform-ctrl) <p>**Type & Usage**<br>Platform main interface used by controller software to configure scenarios and manage sandboxes in the AdvantEDGE platform <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /scenarios

#### GET
##### Summary:

Get all scenarios

##### Description:

Returns all scenarios from the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ScenarioList](#scenariolist) |
| 404 | Not found |  |

#### DELETE
##### Summary:

Delete all scenarios

##### Description:

Delete all scenarios present in the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /scenarios/{name}

#### GET
##### Summary:

Get a specific scenario

##### Description:

Get a scenario by name from the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Scenario name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Scenario](#scenario) |
| 400 | Bad request |  |
| 404 | Not found |  |

#### POST
##### Summary:

Add a scenario

##### Description:

Add a scenario to the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Scenario name | Yes | string |
| scenario | body | Scenario | Yes | [Scenario](#scenario) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### PUT
##### Summary:

Update a scenario

##### Description:

Update a scenario by name in the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Scenario name | Yes | string |
| scenario | body | Scenario to add to MEEP store | Yes | [Scenario](#scenario) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### DELETE
##### Summary:

Delete a scenario

##### Description:

Delete a scenario by name from the platform scenario store

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Scenario name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

### /sandboxes

#### GET
##### Summary:

Get all active sandboxes

##### Description:

Returns a list of all active sandboxes

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [SandboxList](#sandboxlist) |
| 404 | Not found |  |

#### POST
##### Summary:

Create a new sandbox

##### Description:

Create a new sandbox with a server-generated name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| config | body | Sandbox configuration information | Yes | [SandboxConfig](#sandboxconfig) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Sandbox](#sandbox) |
| 400 | Bad request |  |
| 404 | Not found |  |

#### DELETE
##### Summary:

Delete all active sandboxes

##### Description:

Delete all active sandboxes

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /sandboxes/{name}

#### GET
##### Summary:

Get a specific sandbox

##### Description:

Get sandbox information for provided sandbox name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Sandbox name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Sandbox](#sandbox) |
| 400 | Bad request |  |
| 404 | Not found |  |

#### POST
##### Summary:

Create a new sandbox

##### Description:

Create a new sandbox using provided name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Sandbox name | Yes | string |
| config | body | Sandbox configuration information | Yes | [SandboxConfig](#sandboxconfig) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Already exists |

#### DELETE
##### Summary:

Delete a specific sandbox

##### Description:

Delete the sandbox with the provided name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | path | Sandbox name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |
