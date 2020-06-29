# AdvantEDGE Radio Network Information Service Subscription Notification REST API
This API enables the Radio Network Information Service to post notification events to subscribers' applications <p>**Micro-service**<br>None <p>**Type & Usage**<br>User's Edge Applications subscribing to Radio Network Information events must implement this API <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_ <p>**Note**<br>This API is not exposed by default on the AdvantEDGE platform

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[ETSI MEC012 V1.1.1 Radio Network Information Service API](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/012/01.01.01_60/gs_MEC012v010101p.pdf)
### /notifications/cell_change/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE RNI Service to issue a callback notification to inform about teh cell change of a UE subscription

##### Description:

Cell change subscription notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription | Yes | string |
| Notification | body | Cell change Notification | Yes | [CellChangeNotification](#cellchangenotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /notifications/expiry/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE RNI Service to issue a notification with regards to expiry of an existing subscription

##### Description:

Subscription expiry notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription | Yes | string |
| Notification | body | Subscription expiry Notification | Yes | [ExpiryNotification](#expirynotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### Models


#### AssociateId

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| type | string | Numeric value (0-255) corresponding to specified type of identifier | Yes |
| value | string | Value for the identifier | Yes |

#### Ecgi

E-UTRAN CelI Global Identifier as defined in 3GPP TS 36.413

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| plmn | [Plmn](#plmn) |  | Yes |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | Yes |

#### HoStatus

Description of the subscribed to event

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| HoStatus | string | Description of the subscribed to event |  |

#### Link

List of hyperlinks related to the resource

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| self | string (uri) | URI referring to a resource | No |

#### Plmn

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| mcc | string (string) | The Mobile Country Code part of PLMN Identity as defined in 3GPP TS 36.413 | Yes |
| mnc | string (string) | The Mobile Network Code part of PLMN Identity as defined in 3GPP TS 36.413 | Yes |

#### TempUeId

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| mmec | string | MMEC as defined in ETSI TS 136 413 | Yes |
| mtmsi | string | M-TMSI as defined in ETSI TS 136 413 | Yes |

#### TimeStamp

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| seconds | integer (uint32) | The seconds part of the time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC | Yes |
| nanoSeconds | integer (uint32) | The nanoseconds part of the time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC | Yes |

#### ExpiryNotification

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| timestamp | [TimeStamp](#timestamp) |  | No |
| _links | [Link](#link) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | Yes |

#### CellChangeNotification

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| timestamp | [TimeStamp](#timestamp) |  | No |
| associateId | [AssociateId](#associateid) |  | No |
| srcEcgi | [Ecgi](#ecgi) |  | Yes |
| trgEcgi | [ [Ecgi](#ecgi) ] |  | Yes |
| hoStatus | [HoStatus](#hostatus) |  | Yes |
| tempUeId | [TempUeId](#tempueid) |  | No |