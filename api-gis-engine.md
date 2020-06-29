# AdvantEDGE GIS Engine REST API
This API allows to control geo-spatial behavior and simulation. <p>**Micro-service**<br>[meep-gis-engine](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-gis-engine) <p>**Type & Usage**<br>Platform runtime interface to control geo-spatial behavior and simulation <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /automation

#### GET
##### Summary:

Get automation state

##### Description:

Get automation state for all automation types

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [AutomationStateList](#automationstatelist) |

### /automation/{type}

#### GET
##### Summary:

Get automation state

##### Description:

Get automation state for the given automation type

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| type | path | Automation type.<br> Automation loop evaluates enabled automation types once every second.<br> <p>Supported Types: <li>MOBILITY - Sends Mobility events to Sanbox Controller when UE changes POA. <li>MOVEMENT - Advances UEs along configured paths using previous position & velocity as inputs. <li>POAS-IN-RANGE - Sends POAS-IN-RANGE events to Sanbox Controller when list of POAs in range changes. | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [AutomationState](#automationstate) |
| 500 | Internal server error |  |

#### POST
##### Summary:

Set automation state

##### Description:

Set automation state for the given automation type \

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| type | path | Automation type.<br> Automation loop evaluates enabled automation types once every second.<br> <p>Supported Types: <li>MOBILITY - Sends Mobility events to Sanbox Controller when UE changes POA. <li>MOVEMENT - Advances UEs along configured paths using previous position & velocity as inputs. <li>POAS-IN-RANGE - Sends POAS-IN-RANGE events to Sanbox Controller when list of POAs in range changes | Yes | string |
| run | query | Automation state (e.g. true=running, false=stopped) | Yes | boolean |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 500 | Internal server error |

### /geodata

#### GET
##### Summary:

Get geospatial data

##### Description:

Get geospatial data for all assets present in database

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| assetType | query | Filter by asset type | No | string |
| subType | query | Filter by asset sub type | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [GeoDataAssetList](#geodataassetlist) |
| 500 | Internal server error |  |

### /geodata/{assetName}

#### GET
##### Summary:

Get geospatial data

##### Description:

Get geospatial data for the given asset

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| assetName | path | Name of geospatial asset | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [GeoDataAsset](#geodataasset) |
| 404 | Not found |  |
| 500 | Internal server error |  |

#### DELETE
##### Summary:

Delete geospatial data

##### Description:

Delete geospatial data for the given asset

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| assetName | path | Name of geospatial asset | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |
| 500 | Internal server error |

#### POST
##### Summary:

Create/Update geospatial data

##### Description:

Create/Update geospatial data for the given asset

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| assetName | path | Name of geospatial asset | Yes | string |
| geoData | body | Geospatial data | Yes | [GeoDataAsset](#geodataasset) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 201 | Created |
| 500 | Internal server error |

### Models


#### AutomationStateList

List of automation states

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| states | [ [AutomationState](#automationstate) ] |  | No |

#### AutomationState

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| type | string | Automation type.<br> Automation loop evaluates enabled automation types once every second.<br> <p>Supported Types: <li>MOBILITY - Sends Mobility events to Sanbox Controller when UE changes POA. <li>MOVEMENT - Advances UEs along configured paths using previous position & velocity as inputs. <li>POAS-IN-RANGE - Sends POAS-IN-RANGE events to Sanbox Controller when list of POAs in range changes | No |
| active | boolean | Automation feature state | No |

#### GeoDataAssetList

List of geospatial assets data

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| geoDataAssets | [ [GeoDataAsset](#geodataasset) ] |  | No |

#### GeoDataAsset

List of geospatial data

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| GeoDataAsset |  | List of geospatial data |  |