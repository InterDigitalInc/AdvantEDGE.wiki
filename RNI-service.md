# Radio Network Information (RNI)
The RNI Service provides radio network related information to mobile edge applications, including:
- radio network conditions
- measurement information related to the user plane (3GPP)
- information about devices connected to the radio node(s) associated with the mobile edge host and their radio access bearers
- updates on information related to devices as they move across the network

## API Version
- Radio Network Information Service is compliant with the ETSI MEC012 Specification, v1.1.1:
   - https://forge.etsi.org/rep/mec/gs012-rnis-api
   - https://www.etsi.org/deliver/etsi_gs/MEC/001_099/012/01.01.01_60/gs_MEC012v010101p.pdf

- Swagger, navigable version on ESTI Forge:
   - https://forge.etsi.org/swagger/editor/?url=https://forge.etsi.org/gitlab/mec/gs012-rnis-api/raw/master/RniAPI.yaml#/default/s1_bearer_infoGET

- API
   - [API Definition](https://github.com/InterDigitalInc/AdvantEDGE/wiki/api-rni)
   - based on OpenAPI Specification (OAS) 2.0
   - Support for OAS 3.0 is for future consideration
   - Depending on the availability of a code generator for Go language and OAS 3.0 baseline by ETSI

## API Endpoints
- [queries](#queries)/[rab_info, plmn_info, s1_bearer_info]
- [subscriptions](#subscriptions)/[cell_change, rab_est, rab_mod, rab_rel, mas_rep_ue, ta, ca_reconf, s1_bearer]

### queries
[implemented]
Endpoint | Description
--------------|---------------------------
GET /queries/plmn_info | retrieves information about mobile networks associated with a specific mobile edge application

[not implemented, but planned for future implementation]
Endpoint | Description
--------------|---------------------------
GET /queries/rab_info | retrieves information about existing E-RABs associated with a specific mobile edge application

[not implemented]
Endpoint | Description
--------------|---------------------------
GET /queries/s1BearerInfo| retrieves information on existing S1 bearer associated with a specific mobile edge application



#### Data model
- [PlmnInfo](#plmninfo)
- [RabInfo](#rabinfo)
- [S1BearerInfo](#s1bearerinfo)

#### PLMNInfo
[implemented]
API defined | Type | Comment
--------------|----------------------------|-----------
TimeStamps | string - time object | The seconds and nanoseconds part of the Time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC
AppInsId | string | Application instance identifier determined by ME-APP (sent in POST for creation)
Ecgi | structure | Contains the plmn info and cellId

#### CellUserInfo
[implemented]
API defined | Type | Comment
--------------|----------------------------|-----------
Ecgi | structure | Contains the plmn info (mnc, mcc) and cellId
UeInfo | structure | Contains associateId, ip address, erabId and erabQos parameters

#### RabInfo
[not implemented, but planned for future implementation]
API defined | Type | Comment
--------------|----------------------------|-----------
TimeStamps | string - time object | The seconds and nanoseconds part of the Time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC
AppInsId | string | Application instance identifier determined by ME-APP (sent in POST for creation)
RequestType | Enum | APPLICATION_SPECIFIC_BW_ALLOCATION, SESSION_SPECIFIC_BW_ALLOCATION
CellUserInfo | structure | Structure containing the ecgi (plmn info and cellId), ueInfo (ip address, erabId, erabQos)*

#### S1BearerInfo
[not implemented]
API defined | Type | Comment
--------------|----------------------------|-----------
TimeStamps | string - time object | The seconds and nanoseconds part of the Time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC
S1UeInfo | structure | Constains associateId, Ecgi, tempUeId (mmec mtmsi), s1BearerInfoDetailed

#### S1UeInfo
[not implemented]
API defined | Type | Comment
--------------|----------------------------|-----------
ErabId | integer | Unique Id defining the E-RAB
S1EnbInfo | structure | Contains ip address and tunnelId of the EnodeB related to this E-RAB
SGwInfo | structure | Contains ip address and tunnelId of the SGW related to this E-RAB

### subscriptions
[partially implemented]
Endpoint | Description
--------------|---------------------------
GET /subscriptions | retrieves information about subscriptions for a subscriber
GET /subscriptions/cell_change | retrieves information about cell_change subscription
POST /subscriptions/cell_change | creates a subscription to a cell change notification from RNIS
PUT /subscriptions/cell_change | updates a subscription to a cell change notification from RNIS
DELETE /subscriptions/cell_change | deletes a subscription to a cell change notification

The same models applies to all types of notifications:
[implemented]
- cell change (mentionned above) [implemented]

[not implemented, but planned for future implementation]
- rab establishment
- rab release
- UE timing advance measurements
 
[not implemented]
- rab modification
- UE measurement report
- UE carrier aggregation reconfiguration
- s1 bearer

## RNI Service Design and Implementation options
- RNI service is implemented as a single sandbox pod within AdvantEDGE, providing service for all applications running as part of that sandbox

- 3 components:
  - Northbound Interface (NBI) & Core - (tightly coupled) implements the RNI Service API & internal service logic
  - Southbound Interface (SBI) - (decoupled from NBI/Core) implements glue logic between AdvantEDGE & the NBI/Core

  - Threads:
    - Main thread      - (NBI/Core) Handles requests to the RNI Service API (server) from users (i.e. scenario pods)
    - NBI event thread - (NBI/Core) Handles event channel from SBI (for RNI Service subscriptions)
    - SBI event thread - (SBI) Handle events from AdvantEDGE (scenario updates, mobility events, etc.) & updates Loc. Service database)

  - Supports hot-restart
    - User / app subscriptions with and without a duration parameter survive RNI service pod restarts
  <br>