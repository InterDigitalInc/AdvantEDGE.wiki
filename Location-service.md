# Location Service
The Location Service provides Edge Applications with location information about devices including:
  - Location of a device within the network (PoA, zone)
  - Information on all devices connected within a zone or connected to a point of access
  - Updates on device location changes, as devices move across the network (zones, points of access, etc.)

## API Version
- Location Service is compliant with the ETSI MEC013 Specification, v1.1.1:
   - https://forge.etsi.org/gitlab/mec/gs013-location-api
   - https://www.etsi.org/deliver/etsi_gs/MEC/001_099/013/01.01.01_60/gs_MEC013v010101p.pdf

- Swagger, navigable version on ESTI Forge:
   - https://forge.etsi.org/swagger/ui/?url=https://forge.etsi.org/gitlab/mec/gs013-location-api/raw/master/LocationAPI.yaml

- MEC013 references the OMA RESTful Network API for Zonal Presence
   - OMA-TS-REST-NetAPI-ZonalPresence-V1-0-20160308-C
   - http://www.openmobilealliance.org/release/REST_NetAPI_ZonalPresence/V1_0-20160308-C/OMA-TS-REST_NetAPI_ZonalPresence-V1_0-20160308-C.pdf

- API
   - [API Definition](https://github.com/InterDigitalInc/AdvantEDGE/wiki/api-location)
   - based on OpenAPI Specification (OAS) 2.0
   - Support for OAS 3.0 is for future consideration
   - Depending on the availability of a code generator for Go language and OAS 3.0 baseline by ETSI
<br>
<br>

## API Endpoints
- [zones](#zones)
- [users](#users)
- [subscriptions](#subscriptions)

All endpoints defined in the MEC013 specification are fully supported.

### zones
#### implemented
Endpoint | Description
--------------|---------------------------
GET /zones | returns info for all zones in the network
GET /zones/{zoneId} | returns info for a single zone
GET /zones/{zoneId}/accessPoints | returns info for all access points in a zone
GET /zones/{zoneId}/accessPoints/{accessPointId} | returns info for a single point of access

<br>

### users
#### implemented
Endpoint | Description
--------------|---------------------------
GET /users | returns location information for all devices in the network
GET /users?zone= | returns location information for all devices within a zone
GET /users?zone=, accessPoint= | returns location information for all devices connected to an access point within a zone
GET /users/{address} | returns location information for a single device
<br>

### subscriptions
#### implemented
Endpoint | Description
--------------|---------------------------
GET /subscriptions/zonalTraffic | retrieves all active subscriptions for zonal traffic changes
POST /subscriptions/zonalTraffic | creates a new zonal traffic notification subscription
GET /subscriptions/zonalTraffic/{subscriptionId} | returns info for a zonal traffic subscription
PUT /subscriptions/zonalTraffic/{subscriptionId} | updates a zonal traffic subscription
DELETE /subscriptions/zonalTraffic/{subscriptionId} | removes a zonal traffic subscription
GET /subscriptions/userTracking | retrieves all active subscriptions for user tracking notifications
POST /subscriptions/userTracking | creates a new user tracking subscription
GET /subscriptions/userTracking/{subscriptionId} | returns info for a user tracking subscription
PUT /subscriptions/userTracking/{subscriptionId} | updates a user tracking subscription
DELETE /subscriptions/userTracking/{subscriptionId} | removes a user tracking subscription
GET /subscriptions/zoneStatus | retrieves all active subscriptions for zonal status changes
POST /subscriptions/zoneStatus | creates a new zonal status notification subscription
GET /subscriptions/zoneStatus/{subscriptionId} | returns info for a zonal status subscription
PUT /subscriptions/zoneStatus/{subscriptionId} | updates a zonal status subscription
DELETE /subscriptions/zoneStatus/{subscriptionId} | removes a zonal status subscription
<br>

## Data model
- [Location Service](#Location-Service)
  - [API Version](#API-Version)
  - [API Endpoints](#API-Endpoints)
    - [zones](#zones)
      - [implemented](#implemented)
    - [users](#users)
      - [implemented](#implemented-1)
    - [subscriptions](#subscriptions)
      - [implemented](#implemented-2)
  - [Data model](#Data-model)
    - [UserInfo](#UserInfo)
    - [AccessPointInfo](#AccessPointInfo)
    - [ZoneInfo](#ZoneInfo)
    - [ZonalTrafficSubscription](#ZonalTrafficSubscription)
    - [UserTrackingSubscription](#UserTrackingSubscription)
    - [ZoneStatusSubscription](#ZoneStatusSubscription)
    - [NotificationSubscriptionList](#NotificationSubscriptionList)
    - [ZonalPresenceNotification](#ZonalPresenceNotification)
    - [ZoneStatusNotification](#ZoneStatusNotification)
  - [Location Service Design and Implementation](#Location-Service-Design-and-Implementation)
  - [Sequence diagrams](#Sequence-diagrams)
<br>

### UserInfo
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
Address (anyURI) | UE Element Name |
AccessPointId | PoA Element Name |
ZoneId | Zone Element Name |
ResourceURL | [url] | self referring URL
LocationInfo | not populated | optional parameter
ContextLocationInfo | not populated | optional parameter
AncillaryInfo | not populated | optional parameter

*Unsupported or limitations*
- LocationInfo, ContextLocationInfo, Ancillary Info
<br>

### AccessPointInfo
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
AccessPointId | PoA Element Name |
LocationInfo | not populated| optional parameter
ConnectionType | "Unknown" | enum based on OMA Zonal Spec, 5.2.3.1
OperationStatus | "Serviceable" | enum based on OMA Zonal Spec, 5.2.3.2
NumberOfUsers | [calculated] | number of devices (UEs) connected to the access point
TimeZone | not populated | optional parameter
InterestRealm | not populated | optional parameter
ResourceURL | [url] | self referring URL

*Unsupported or limitations*
- ConnectionType:  Only Unknown is supported.  Specific access types (LTE, WiFi, etc.) are not supported.
- OperationStatus:  PoAs are always in service (unserviceable and unknown not supported)
- TimeZone, InterestRealm
<br>

### ZoneInfo
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
ZoneId | Zone Element Name |
NumberOfAccessPoints | [calculated] | total number of PoAs in the zone
NumberOfUnserviceableAccessPoints | [calculated] | number of PoAs not in service in the zone
NumberOfUsers | [calculated] | number of devices (UEs) connected within the zone
ResourceURL | [url] | self referring URL

*Unsupported or limitations*
- Unserviceable Access Points: PoAs are always in service, NumberOfUnservicaebleAccessPoints is 0
<br>

### ZonalTrafficSubscription
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
ClientCorrelator | | optional, client input returned unaltered in notification CallbackData
CallbackReference | Notify URL | notification destination
ZoneId | Zone Element Name | identifies zone to monitor
Interest realm | ignored | optional parameter
UserEventCriteria | list of events | events to trigger a notification = entering, leaving, transferring (between PoAs in the zone), if empty send for all
Duration | must be 0 | optional parameter
ResourceURL | [url] | optional, self referring URL

*Unsupported or limitations*
- InterestRealm not implemented (ignored if received)
- Duration other than 0 is not implemented, always set to 0
<br>

### UserTrackingSubscription
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
ClientCorrelator | | optional, client input returned unaltered in notification CallbackData
CallbackReference | Notify UTL | notification destination
Address | UE Element Name | identifies UE to track
UserEventCriteria | list of events | events to trigger notification = entering a zone, leaving a zone, transferring between PoAs, if empty send for all
ResourceURL | [url] | self referring URL
<br>

### ZoneStatusSubscription
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
ClientCorrelator | | optional, client input returned unaltered in notification CallbackData
ResourceURL | [url] | self referring URL
CallbackReference | Notify URL | notification destination
ZoneId | Zone Element Name | identifies zone to monitor
NumberOfUsersZoneThreshold | | optional, threshold number of users in the zone to trigger notification
NumberOfUsersAPThreshold | | optional, threshold number of users on a PoA in the zone to trigger notification
OperationStatus | ignored | optional

*Unsupported or limitations*
- OperationStatus not implemented (ignored if received)
<br>


### NotificationSubscriptionList
API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
ZonalTrafficSubscription | | list of
UserTrackingSubscription | | list of
ZoneStatusSubscription | | list of
ResourceURL | [url] | self referring URL
<br>

### ZonalPresenceNotification
This message is returned for both zonalTrafficSubscription and userTrackingSubscription

API defined | AdvantEDGE usage | Comment
--------------|----------------------------|-----------
CallbackData | | optional, present if passed during the subscription, clientCorrelator
ZoneId | Zone Element Name |
Address (anyURI) | UE Element Name |
InterestRealm | not populated | optional
UserEventType | | event that triggered the notification
CurrentAccessPointId | PoA Element Name |
PreviousAccessPointId | PoA Element Name | only present for "transferring" event
Timestamp |
Link | not populated | optional, link to other resource it has a relationship with

*Unsupported or limitations*
- InterestRealm not implemented (not present in notification)
- Link not implemented (not present in notification)
<br>


### ZoneStatusNotification
API defined | AdvantEDGE scenario mapping | Comment
--------------|----------------------------|-----------
CallbackData | | optional, present if passed during the subscription, clientCorrelator
ZoneId | Zone Element Name |
AccessPointId | PoA Element Name | present except if numberOfUsersInAP or operationStatus are present
NumberOfUsersInZone | | optional except if numberOfUsersZoneThreshold from the subscription is exceeded
NumberOfUsersInAP | | optional except if numberOfUsersAPThreshold from the subscription is exceeded
OperationStatus | | optional except if operationStatus from the subscription is met
Timestamp | |
Link | | optional, link to other resource it has a relationship with

*Unsupported optional parameters*
- OperationStatus not implemented (not present in notification, ignored from the subscription and not supported as criteria for triggering a notification)
- Link not implemented (not present in notification)
<br>
<br>


## Location Service Design and Implementation
- Location service is implemented as a single sandbox pod within AdvantEDGE, providing service for all applications running as part of that sandbox

- 3 components:
  - Northbound Interface (NBI) & Core - (tightly coupled) implements the Location Service API & internal service logic
  - Southbound Interface (SBI) - (decoupled from NBI/Core) implements glue logic between AdvantEDGE & the NBI/Core

- Threads:
  - Main thread      - (NBI/Core) Handles requests to the Location Service API (server) from users (i.e. scenario pods)
  - NBI event thread - (NBI/Core) Handles event channel from SBI (for Location Service subscriptions)
  - SBI event thread - (SBI) Handle events from AdvantEDGE (scenario updates, mobility events, etc.) & updates Loc. Service database)

- Supports hot-restart
  - User / app subscriptions with and without a duration parameter survive location service pod restarts
<br>


## Sequence diagrams

[![master](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/flow-mob-event.png)](https://github.com/InterDigitalInc/AdvantEDGE/wiki/images/flow-mob-event.png)
