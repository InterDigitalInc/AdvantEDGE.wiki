# AdvantEDGE Location Service REST API
Location Service is AdvantEDGE's implementation of [ETSI MEC ISG MEC013 Location API](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/013/01.01.01_60/gs_mec013v010101p.pdf) <p>The API is based on the Open Mobile Alliance's specification RESTful Network API for Zonal Presence <p>[Copyright (c) ETSI 2017](https://forge.etsi.org/etsi-forge-copyright-notice.txt) <p>**Micro-service**<br>[meep-loc-serv](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-loc-serv) <p>**Type & Usage**<br>Edge Service used by edge applications that want to get information about Users (UE) and Zone locations <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>`30007`

## Version: 1.1.1

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[ETSI MEC013 V1.1.1 Location Service API](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/013/01.01.01_60/gs_mec013v010101p.pdf)
### /zones

#### GET
##### Description:

Used to get a list of identifiers for zones authorized for use by the application.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query regarding the status of a zone | [ResponseZoneList](#responsezonelist) |

### /zones/{zoneId}

#### GET
##### Description:

Used to get the status of a zone.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zoneId | path | Zone ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query regarding the status of a zone | [ResponseZoneInfo](#responsezoneinfo) |

### /zones/{zoneId}/accessPoints

#### GET
##### Description:

Access point status can be retrieved for sets of access points matching attribute in the request.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zoneId | path | Zone ID | Yes | string |
| interestRealm | query | Interest realm of access point (e.g. geographical area, a type of industry etc.). | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query a named set of access point status request | [ResponseAccessPointList](#responseaccesspointlist) |

### /zones/{zoneId}/accessPoints/{accessPointId}

#### GET
##### Description:

Access point status can be retrieved for sets of access points matching attribute in the request.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zoneId | path | Zone ID | Yes | string |
| accessPointId | path | Access Point ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query a named set of access point status request | [ResponseAccessPointInfo](#responseaccesspointinfo) |

### /users

#### GET
##### Description:

Users currently using a zone may be retrieved for sets of access points matching attribute in the request

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zoneId | query | Zone ID | Yes | string |
| accessPointId | query | Identifier of access point, reference "definitions" for string format | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query users within a zone request | [ResponseUserList](#responseuserlist) |

### /users/{userId}

#### GET
##### Description:

Users currently using a zone may be retrieved for sets of access points matching attribute in the request

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| userId | path | User ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query users within a zone request | [ResponseUserInfo](#responseuserinfo) |

### /subscriptions/zonalTraffic

#### GET
##### Description:

This operation is used for retrieving all active subscriptions to zonal traffic change notifications.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve zonal traffic subscriptions | [ResponseZonalTrafficNotificationSubscriptionList](#responsezonaltrafficnotificationsubscriptionlist) |

#### POST
##### Description:

This operation is used for creating a new subscription to zonal traffic change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zonalTrafficSubscription | body | Zonal Traffic Subscription | Yes | [ZonalTrafficSubscription](#zonaltrafficsubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Response to create new zonal traffic subscription | [ResponseZonalTrafficSubscription](#responsezonaltrafficsubscription) |

### /subscriptions/zonalTraffic/{subscriptionId}

#### GET
##### Description:

This operation is used for updating an individual subscription to zonal traffic change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve individual zonal traffic subscription | [ResponseZonalTrafficSubscription](#responsezonaltrafficsubscription) |

#### PUT
##### Description:

This operation is used for updating an individual subscription to zonal traffic change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |
| zonalTrafficSubscription | body | Zonal Traffic Subscription | Yes | [ZonalTrafficSubscription](#zonaltrafficsubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to update individual zonal traffic subscription | [ResponseZonalTrafficSubscription](#responsezonaltrafficsubscription) |

#### DELETE
##### Description:

This operation is used for cancelling a subscription and stopping corresponding notifications.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No content |

### /subscriptions/userTracking

#### GET
##### Description:

This operation is used for retrieving all active subscriptions to user tracking change notifications.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve user tracking subscriptions | [ResponseUserTrackingNotificationSubscriptionList](#responseusertrackingnotificationsubscriptionlist) |

#### POST
##### Description:

This operation is used for creating a new subscription to user tracking change notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| userTrackingSubscription | body | User Tracking Subscription | Yes | [UserTrackingSubscription](#usertrackingsubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Response to create new user tracking subscription | [ResponseUserTrackingSubscription](#responseusertrackingsubscription) |

### /subscriptions/userTracking/{subscriptionId}

#### GET
##### Description:

This operation is used for retrieving an individual subscription to user tracking change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve individual user tracking subscription | [ResponseUserTrackingSubscription](#responseusertrackingsubscription) |

#### PUT
##### Description:

This operation is used for updating an individual subscription to user tracking change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |
| userTrackingSubscription | body | User Tracking Subscription | Yes | [UserTrackingSubscription](#usertrackingsubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to update individual user tracking subscription | [ResponseUserTrackingSubscription](#responseusertrackingsubscription) |

#### DELETE
##### Description:

This operation is used for retrieving an individual subscription to user tracking change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /subscriptions/zonalStatus

#### GET
##### Description:

This operation is used for creating a new subscription to zone status change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve zone status subscriptions | [ResponseZoneStatusNotificationSubscriptionList](#responsezonestatusnotificationsubscriptionlist) |

#### POST
##### Description:

This operation is used for creating a new subscription to zone status change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| zoneStatusSubscription | body | Zone Status Subscription | Yes | [ZoneStatusSubscription](#zonestatussubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Response to create new zone status subscription | [ResponseZoneStatusSubscription](#responsezonestatussubscription) |

### /subscriptions/zoneStatus/{subscriptionId}

#### GET
##### Description:

This operation is used for retrieving an individual subscription to zone status change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to retrieve individual zone status subscription | [ResponseZoneStatusSubscription2](#responsezonestatussubscription2) |

#### PUT
##### Description:

This operation is used for updating an individual subscription to zone status change notification.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |
| zoneStatusSubscription | body | Zone Status Subscription | Yes | [ZoneStatusSubscription](#zonestatussubscription) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response to update individual zone status subscription | [ResponseZoneStatusSubscription2](#responsezonestatussubscription2) |

#### DELETE
##### Description:

This operation is used for cancelling a subscription and stopping corresponding notifications.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No content |

### Models


#### AccessPointInfo

A type containing access point information.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| accessPointId | string | Identifier of access point, <E-CGI><Cell Portion ID> (reference ETSI TS 129 171). Where the E-CGI is made up of the PLMN and Cell Identity (28 bit string). Then the PLMN is made up of the 3 digit MCC & 2 or 3 digit MNC. The Cell Portion is an optional element | Yes |
| locationInfo | [LocationInfo](#locationinfo) |  | No |
| connectionType | [ConnectionType](#connectiontype) |  | Yes |
| operationStatus | [OperationStatus](#operationstatus) |  | Yes |
| numberOfUsers | integer (uint32) | The number of users currently on the access point. | Yes |
| timezone | dateTime | Time zone of access point | No |
| interestRealm | string | Interest realm of access point (e.g. geographical area, a type of industry etc.). | No |
| resourceURL | string (uri) | Self referring URL. | Yes |

#### AccessPointList

A type containing list of access points.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneId | string | Identifier of zone | Yes |
| accessPoint | [ [AccessPointInfo](#accesspointinfo) ] | Collection of the access point information list. | No |
| resourceURL | string (uri) | Self referring URL. | Yes |

#### ConnectionType

The connection type for the access point

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ConnectionType | string | The connection type for the access point |  |

#### Link

Link to other resources

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| rel | object | Describes the relationship between the URI and the resource. | Yes |
| href | object | URI | Yes |

#### LocationInfo

A type containing location information with latitude, longitude and altitude, in addition the accuracy of the information are provided.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| latitude | float |  | Yes |
| longitude | float |  | Yes |
| altitude | float |  | No |
| accuracy | integer |  | Yes |

#### OperationStatus

The operation status of the access point

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| OperationStatus | string | The operation status of the access point |  |

#### UserEventType

User event

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| UserEventType | string | User event |  |

#### UserInfo

A type containing user information.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| address | string (uri) | Address of user (e.g. "sip" URI, "tel" URI, "acr" URI). | Yes |
| accessPointId | string | Identifier of access point, <E-CGI><Cell Portion ID> (reference ETSI TS 129 171). Where the E-CGI is made up of the PLMN and Cell Identity (28 bit string). Then the PLMN is made up of the 3 digit MCC & 2 or 3 digit MNC. The Cell Portion is an optional element | Yes |
| zoneId | string | Identifier of zone | Yes |
| resourceURL | string (uri) | Self referring URL. | Yes |
| locationInfo | [LocationInfo](#locationinfo) |  | No |
| contextLocationInfo | string | Contextual information of a user location (e.g., aisle, floor, room number, etc.) | No |
| ancillaryInfo | string | Reserved for future use. | No |

#### UserList

A type containing list of users.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| user | [ [UserInfo](#userinfo) ] | Collection of the zone information list. | No |
| resourceURL | string (uri) | Self referring URL. | Yes |

#### UserTrackingSubscription

A type containing user tracking subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| clientCorrelator | string | Uniquely identifies this create subscription request. If there is a communication failure during the request, using the same clientCorrelator when retrying the request allows the operator to avoid creating a duplicate subscription. | No |
| callbackReference | object | Notification callback definition. | Yes |
| address | string (uri) | Address of user (e.g. "sip" URI, "tel" URI, "acr" URI). | Yes |
| userEventCriteria | [ [UserEventType](#usereventtype) ] | List of user event values to generate notifications for (these apply to address specified). If this element is missing, a notification is requested to be generated for any change in user event. | No |
| resourceURL | string (uri) | Self referring URL. | No |

#### ZonalPresenceNotification

A type containing zonal presence notification

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackData | string | CallBackData if passed by the application during the associated ZonalTrafficSubscription and UserTrackingSubscription operation. See [REST_NetAPI_Common]. | No |
| zoneId | string | Identifier of zone | Yes |
| address | string (uri) | Address of user (e.g. "sip" URI, "tel" URI, "acr" URI). | Yes |
| interestRealm | string | Interest realm of access point (e.g. geographical area, a type of industry etc.). | No |
| userEventType | [UserEventType](#usereventtype) |  | Yes |
| currentAccessPointId | string | Zone ID | Yes |
| previousAccessPointId | string | Zone ID | No |
| timestamp | dateTime | Indicates the time of day for zonal presence notification. | Yes |
| link | [ [Link](#link) ] | Link to other resources that are in relationship with this notification. The server SHOULD include a link to the related subscription. No other links are required or suggested by this specification. | No |

#### ZonalTrafficSubscription

A type containing zonal traffic subscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| clientCorrelator | string | Uniquely identifies this create subscription request. If there is a communication failure during the request, using the same clientCorrelator when retrying the request allows the operator to avoid creating a duplicate subscription. | No |
| callbackReference | object | Notification callback definition. | Yes |
| zoneId | string | Identifier of zone | Yes |
| interestRealm | [ string ] | Interest realms of access points within a zone (e.g. geographical area, a type of industry etc.). | No |
| userEventCriteria | [ [UserEventType](#usereventtype) ] | List of user event values to generate notifications for (these apply to zone identifier or all interest realms within zone identifier specified). If this element is missing, a notification is requested to be generated for any change in user event. | No |
| duration | string | Period (in seconds) of time notifications are provided for. If set to "0" (zero), a default duration time, which is specified by the service policy, will be used. If the parameter is omitted, the notifications will continue until the maximum duration time, which is specified by the service policy, unless the notifications are stopped by deletion of subscription for notifications. This element MAY be given by the client during resource creation in order to signal the desired lifetime of the subscription. The server MUST return in this element the period of time for which the subscription will still be valid. | No |
| resourceURL | string (uri) | Self referring URL. | No |

#### ZoneInfo

A type containing zone information.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneId | string | Identifier of zone | Yes |
| numberOfAccessPoints | integer (uint32) | The number of access points within the zone | Yes |
| numberOfUnservicableAccessPoints | integer (uint32) | Number of inoperable access points within the zone. | Yes |
| numberOfUsers | integer (uint32) | The number of users currently on the access point. | Yes |
| resourceURL | string (uri) | Self referring URL. | Yes |

#### ZoneList

Collection of the zone information list.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zone | [ [ZoneInfo](#zoneinfo) ] | Collection of the zone information list. | No |
| resourceURL | string (uri) | Self referring URL. | Yes |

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

#### ZoneStatusSubscription

A type containing zone status subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| clientCorrelator | string | Uniquely identifies this create subscription request. If there is a communication failure during the request, using the same clientCorrelator when retrying the request allows the operator to avoid creating a duplicate subscription. | No |
| resourceURL | string (uri) | Self referring URL. | No |
| callbackReference | object | Notification callback definition. | Yes |
| zoneId | string | Identifier of zone | Yes |
| numberOfUsersZoneThreshold | integer (uint32) | Threshold number of users in a zone which if crossed shall cause a notification. | No |
| numberOfUsersAPThreshold | integer (uint32) | Threshold number of users in an access point which if crossed shall cause a notification. | No |
| operationStatus | [ [OperationStatus](#operationstatus) ] | List of operation status values to generate notifications for (these apply to all access points within a zone). | No |

#### UserTrackingNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userTrackingSubscription | [ [UserTrackingSubscription](#usertrackingsubscription) ] |  | No |
| resourceURL | string (uri) | Self referring URL. | No |

#### ZonalTrafficNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zonalTrafficSubscription | [ [ZonalTrafficSubscription](#zonaltrafficsubscription) ] |  | No |
| resourceURL | string (uri) | Self referring URL. | No |

#### ZoneStatusNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneStatusSubscription | [ [ZoneStatusSubscription](#zonestatussubscription) ] |  | No |
| resourceURL | string (uri) | Self referring URL. | No |

#### ResponseAccessPointInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| accessPointInfo | [AccessPointInfo](#accesspointinfo) |  | No |

#### ResponseAccessPointList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| accessPointList | [AccessPointList](#accesspointlist) |  | No |

#### ResponseUserInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userInfo | [UserInfo](#userinfo) |  | No |

#### ResponseUserList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userList | [UserList](#userlist) |  | No |

#### ResponseUserTrackingNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| notificationSubscriptionList | [UserTrackingNotificationSubscriptionList](#usertrackingnotificationsubscriptionlist) |  | No |

#### ResponseUserTrackingSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userTrackingSubscription | [UserTrackingSubscription](#usertrackingsubscription) |  | No |

#### ResponseZonalTrafficNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| notificationSubscriptionList | [ZonalTrafficNotificationSubscriptionList](#zonaltrafficnotificationsubscriptionlist) |  | No |

#### ResponseZonalTrafficSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zonalTrafficSubscription | [ZonalTrafficSubscription](#zonaltrafficsubscription) |  | No |

#### ResponseZoneInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneInfo | [ZoneInfo](#zoneinfo) |  | No |

#### ResponseZoneList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneList | [ZoneList](#zonelist) |  | No |

#### ResponseZoneStatusNotificationSubscriptionList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| notificationSubscriptionList | [ZoneStatusNotificationSubscriptionList](#zonestatusnotificationsubscriptionlist) |  | No |

#### ResponseZoneStatusSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zonalTrafficSubscription | [ZoneStatusSubscription](#zonestatussubscription) |  | No |

#### ResponseZoneStatusSubscription2

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| zoneStatusSubscription | [ZoneStatusSubscription](#zonestatussubscription) |  | No |