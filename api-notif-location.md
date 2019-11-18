# AdvantEDGE Location Service Subscription Notification REST API
This API enables the Location Service to post location events to edge applications <p>**Micro-service**<br>None <p>**Type & Usage**<br>User's Edge Applications subscribing to Location events must implement this API <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>This API is not exposed by default on the AdvantEDGE platform

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[Find out more about MEC Location Services](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/013/01.01.01_60/gs_MEC013v010101p.pdf)
### /location_notifications/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE Location Service to issue a callback notification towards an ME application with a zonal or user tracking subscription

##### Description:

Zonal or User location tracking subscription notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription (user or zonal) | Yes | string |
| Notification | body | Zonal or User Tracking Notification | Yes | [TrackingNotification](#trackingnotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /zone_status_notifications/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE Location Service to issue a callback notification towards an ME application with a zone status tracking subscription

##### Description:

Zone status tracking subscription notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription (user or zonal) | Yes | string |
| Notification | body | Zone Status Notification | Yes | [ZoneStatusNotification](#zonestatusnotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### Models


#### Link

Link to other resources

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| rel | object | Describes the relationship between the URI and the resource. | Yes |
| href | object | URI | Yes |

#### OperationStatus

The operation status of the access point

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| OperationStatus | string | The operation status of the access point |  |

#### SubscriptionId

Unique Identifier for a notification subscription.  Created by the MEC Location Service and used to reference an individual subscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| SubscriptionId | string | Unique Identifier for a notification subscription.  Created by the MEC Location Service and used to reference an individual subscription |  |

#### TrackingNotification

Zonal or User tracking notification - callback generated toward an ME app with a zonal or user tracking subscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackData | string | CallBackData if passed by the application during the associated ZonalTrafficSubscription and UserTrackingSubscription operation. See [REST_NetAPI_Common]. | Yes |
| zoneId | string | Identifier of zone | No |
| address | string (uri) | Address of user (e.g. "sip" URI, "tel" URI, "acr" URI). | No |
| interestRealm | string | Interest realm of access point (e.g. geographical area, a type of industry etc.). | No |
| userEventType | [UserEventType](#usereventtype) |  | No |
| currentAccessPointId | string | Zone ID | No |
| previousAccessPointId | string | Zone ID | No |
| timestamp | dateTime | Indicates the time of day for zonal presence notification. | No |

#### UserInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userId | string | Unique identifier of a user or client node | No |
| address | string (uri) | Address of user (e.g. "sip" URI, "tel" URI, "acr" URI). | Yes |
| accessPointId | string | Identifier of access point, <E-CGI><Cell Portion ID> (reference ETSI TS 129 171). Where the E-CGI is made up of the PLMN and Cell Identity (28 bit string). Then the PLMN is made up of the 3 digit MCC & 2 or 3 digit MNC. The Cell Portion is an optional element | Yes |
| zoneId | string | Identifier of zone | Yes |
| resourceURL | string (url) | URL where the UE may be contacted for some service (application specific) | Yes |

#### UserList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userList | [ [UserInfo](#userinfo) ] |  | Yes |

#### UserEventType

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| UserEventType | string |  |  |

#### UserTrackingNotification

User tracking notification - callback generated toward an ME app with a user tracking subscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackData | string | CallBackData if passed by the application during the associated ZonalTrafficSubscription and UserTrackingSubscription operation. See [REST_NetAPI_Common]. | Yes |
| userInfo | [UserInfo](#userinfo) |  | Yes |
| timeStamp | dateTime | Indicates the time of day for zonal presence notification. | Yes |
| userEventType | [UserEventType](#usereventtype) |  | No |

#### ZoneInfo

A type containing zone information.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneId | string | Identifier of zone | Yes |
| numberOfAccessPoints | integer (uint32) | Number of access points or points of access within a Location Zone | Yes |
| numberOfUsers | integer (uint32) | The number of users currently on the access point | Yes |

#### ZoneStatusNotification

A type containing zone status notification.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackData | string | CallBackData if passed by the application during the associated ZonalTrafficSubscription and UserTrackingSubscription operation. See [REST_NetAPI_Common]. | No |
| zoneId | string | Identifier of zone | Yes |
| accessPointId | string | Identifier of access point, <E-CGI><Cell Portion ID> (reference ETSI TS 129 171). Where the E-CGI is made up of the PLMN and Cell Identity (28 bit string). Then the PLMN is made up of the 3 digit MCC & 2 or 3 digit MNC. The Cell Portion is an optional element | No |
| numberOfUsersInZone | integer (uint32) | This element shall be present when ZoneStatusSubscription includes numberOfUsersZoneThreshold element and the number of users in a zone exceeds the threshold defined in this subscription. | No |
| numberOfUsersInAP | integer (uint32) | This element shall be present when ZoneStatusSubscription includes numberOfUsersAPThreshold element and the number of users in an access point exceeds the threshold defined in the subscription. | No |
| operationStatus | [OperationStatus](#operationstatus) |  | No |
| timestamp | dateTime | Indicates the time of day for zonal presence notification. | Yes |
| link | [ [Link](#link) ] | Link to other resources that are in relationship with this notification. The server SHOULD include a link to the related subscription. No other links are required or suggested by this specification. | No |