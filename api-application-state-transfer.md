# AdvantEDGE Mobility Group Service REST API
Mobility Group Service allows to form groups formed multiple edge application instances and share user states automatically withing the group <p>**Micro-service**<br>[meep-mg-manager](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-mg-manager) <p>**Type & Usage**<br>Edge Service used by edge applications to share user state between the  Mobility Group members <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>`30005`

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /mg

#### GET
##### Summary:

Retrieve list of Mobility Groups

##### Description:



##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [MobilityGroup](#mobilitygroup) ] |
| 404 | Not found |  |

### /mg/{mgName}

#### GET
##### Summary:

Retrieve Mobility Groups with provided name

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [MobilityGroup](#mobilitygroup) |
| 404 | Not found |  |

#### POST
##### Summary:

Add new Mobility Group

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| mobilityGroup | body | Mobility Group to create/update | Yes | [MobilityGroup](#mobilitygroup) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### PUT
##### Summary:

Update Mobility Group

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| mobilityGroup | body | Mobility Group to create/update | Yes | [MobilityGroup](#mobilitygroup) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### DELETE
##### Summary:

Delete Mobility Group

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /mg/{mgName}/app

#### GET
##### Summary:

Retrieve list of Apps in provided Mobility Group

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [MobilityGroupApp](#mobilitygroupapp) ] |
| 404 | Not found |  |

### /mg/{mgName}/app/{appId}

#### GET
##### Summary:

Retrieve App information using provided Mobility Group Name & App ID

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [MobilityGroupApp](#mobilitygroupapp) |
| 404 | Not found |  |

#### POST
##### Summary:

Add new Mobility Group App

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |
| mgApp | body | Mobility Group App to create/update | Yes | [MobilityGroupApp](#mobilitygroupapp) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### PUT
##### Summary:

Update Mobility GroupApp

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |
| mgApp | body | Mobility Group App to create/update | Yes | [MobilityGroupApp](#mobilitygroupapp) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

#### DELETE
##### Summary:

Delete Mobility Group App

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /mg/{mgName}/app/{appId}/ue

#### POST
##### Summary:

Add UE to group tracking list

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |
| mgUe | body | Mobility Group UE to create/update | Yes | [MobilityGroupUE](#mobilitygroupue) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |

### /mg/{mgName}/app/{appId}/state

#### POST
##### Summary:

Send state to transfer to peers

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| mgName | path | Mobility Group name | Yes | string |
| appId | path | Mobility Group App Id | Yes | string |
| appState | body | Mobility Group App State to transfer | Yes | [MobilityGroupAppState](#mobilitygroupappstate) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |
