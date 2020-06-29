# AdvantEDGE Radio Network Information Service REST API
Radio Network Information Service is AdvantEDGE's implementation of [ETSI MEC ISG MEC012 RNI API](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/012/01.01.01_60/gs_MEC012v010101p.pdf) <p>[Copyright (c) ETSI 2017](https://forge.etsi.org/etsi-forge-copyright-notice.txt) <p>**Micro-service**<br>[meep-rnis](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-rnis) <p>**Type & Usage**<br>Edge Service used by edge applications that want to get information about radio conditions in the network <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.1.1

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[ETSI MEC012 V1.1.1 Radio Network Information Service API](http://www.etsi.org/deliver/etsi_gs/MEC/001_099/012/01.01.01_60/gs_MEC012v010101p.pdf)
### Security
**OauthSecurity**  

|oauth2|*OAuth 2.0*|
|---|---|
|Flow|application|
|Token URL|https://oauth.exampleAPI/token|
|**Scopes**||
|all|Single oauth2 scope for API|

### /queries/rab_info

#### GET
##### Description:

Gets information on existing E-RABs that are associated with a specific mobile edge application instance

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| app_ins_id | query | Application instance identifier | No | string |
| cell_id | query | E-UTRAN Cell Identity as a bit string (size (28)), as defined in ETSI TS 136 413 | No | [ string ] |
| ue_ipv4_address | query | Comma separated list of IE IPv4 addresses as defined for the type for AssociateId | No | [ string ] |
| ue_ipv6_address | query | Comma separated list of IE IPv6 addresses as defined for the type for AssociateId | No | [ string ] |
| nated_ip_address | query | Comma separated list of IE NATed IP addresses as defined for the type for AssociateId | No | [ string ] |
| gtp_teid | query | Comma separated list of GTP TEID addresses as defined for the type for AssociateId | No | [ string ] |
| erab_id | query | E-RAB identifier | No | integer (uint32) |
| qci | query | QoS Class Identifier as defined in ETSI TS 123 401 | No | integer (uint32) |
| erab_mbr_dl | query | Maximum downlink E-RAB Bit Rate as defined in ETSI TS 123 401 | No | integer (uint32) |
| erab_mbr_ul | query | Maximum uplink E-RAB Bit Rate as defined in ETSI TS 123 401 | No | integer (uint32) |
| erab_gbr_dl | query | Guaranteed downlink E-RAB Bit Rate as defined in ETSI TS 123 401 | No | integer (uint32) |
| erab_gbr_ul | query | Guaranteed uplink E-RAB Bit Rate as defined in ETSI TS 123 401 | No | integer (uint32) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to rab_info request | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

### /queries/plmn_info

#### GET
##### Description:

Gets the information on Mobile Network(s) that are associated with a specific mobile edge application instance

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| app_ins_id | query | Application instance identifier | Yes | [ string ] |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to plmn_info request | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

### /queries/s1_bearer_info

#### GET
##### Description:

Gets information on existing E-RABs that are associated with a specific mobile edge application instance

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| temp_ue_id | query | The temporary identifier allocated for the specific UE as defined in ETSI TS 136 413 | No | [ string ] |
| ue_ipv4_address | query | Comma separated list of IE IPv4 addresses as defined for the type for AssociateId | No | [ string ] |
| ue_ipv6_address | query | Comma separated list of IE IPv6 addresses as defined for the type for AssociateId | No | [ string ] |
| nated_ip_address | query | Comma separated list of IE NATed IP addresses as defined for the type for AssociateId | No | [ string ] |
| gtp_teid | query | Comma separated list of GTP TEID addresses as defined for the type for AssociateId | No | [ string ] |
| cell_id | query | E-UTRAN Cell Identity as a bit string (size (28)), as defined in ETSI TS 136 413 | No | [ string ] |
| erab_id | query | E-RAB identifier | No | [ integer (uint32) ] |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to s1_bearer_info request | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

### /subscriptions/

#### GET
##### Description:

The GET method can be used to request information about the subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

### /subscriptions/cell_change

#### GET
##### Description:

The GET method can be used to request information about the cell_change subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors cell_change subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to cell change notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| CellChangeSubscriptionPost | body | Use to creates a subscription to cell change notifications based on the    filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to response to UE cell change notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/cell_change/{subscriptionId}

#### GET
##### Description:

Get cell change subscription information

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding cell change notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to cell change notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| CellChangeSubscription | body | Use to creates a subscription to cell change notifications based on the filter criteria | Yes | object |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription to response to cell change notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /subscriptions/s1_bearer

#### GET
##### Description:

The GET method can be used to request information about the s1_bearer subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors s1_bearer subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to S1 bearer notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| S1BearerSubscriptionPost | body | Use to creates a subscription to S1 Bearer notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to response to S1 Bearer notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/s1_bearer/{subscriptionId}

#### GET
##### Description:

Gets a subscription to S1 bearer notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription to response to S1 Bearer notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to S1 bearer notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| S1BearerSubscription | body | Use to creates a subscription to S1 Bearer notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription update to response to S1 Bearer notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /subscriptions/ta

#### GET
##### Description:

The GET method can be used to request information about the ta subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors ta subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to UE Timing Advance notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| MeasTaSubscriptionPost | body | Use to creates a subscription to UE Timing Advance notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to response to UE Timing Advance notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/ta/{subscriptionId}

#### GET
##### Description:

Gets UE Timing Advance subscription information from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding UE Timing Advance notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to UE Timing Advance notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| MeasTaSubscription | body | Use to creates a subscription to UE Timing Advance notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription to response to UE Timing Advance notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /subscriptions/meas_rep_ue

#### GET
##### Description:

The GET method can be used to request information about the meas_rep_ue subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors meas_rep_ue subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to UE measurement report notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| MeasRepUeSubscriptionPost | body | Use to creates a subscription to UE measurement report notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to response to UE measurement report notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/meas_rep_ue/{subscriptionId}

#### GET
##### Description:

Gets a subscription to UE measurement report notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription to response to UE measurement report notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to UE measurement report notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| MeasRepUeSubscription | body | Use to creates a subscription to UE measurement report notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful update subscription to response to UE measurement report notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content. Successful deletion of UE Measurment Report subscription |

### /subscriptions/rab_est

#### GET
##### Description:

The GET method can be used to request information about the rab_est subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors rab_est subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to RAB establishment notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| RabEstSubscriptionPost | body | Use to creates a subscription to RAB establishment notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to RAB establishment notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/rab_est/{subscriptionId}

#### GET
##### Description:

Gets a subscription to RAB establishment notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding RAB establishment notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to RAB establishment notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| RabEstSubscription | body | Use to creates a subscription to RAB establishment notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription update to RAB establishment notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content. Successful deletion of Rab Establishment subscription |

### /subscriptions/rab_mod

#### GET
##### Description:

The GET method can be used to request information about the rab_mod subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors rab_mod subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to RAB Modification notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| RabModSubscriptionPost | body | Use to creates a subscription to RAB Modification notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to RAB Modification notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/rab_mod/{subscriptionId}

#### GET
##### Description:

Gets a subscription to RAB Modification notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding RAB Modification notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to RAB Modification notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| RabModSubscription | body | Use to creates a subscription to RAB Modification notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription update to RAB Modification notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content. Successful deletion of Rab Modification subscription |

### /subscriptions/rab_rel

#### GET
##### Description:

The GET method can be used to request information about the rab_rel subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors rab_rel subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to RAB Release notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| RabRelSubscriptionPost | body | Use to creates a subscription to RAB Release notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to RAB Release notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/rab_rel/{subscriptionId}

#### GET
##### Description:

Gets a subscription to RAB Release notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding RAB Release notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to RAB Release notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| RabRelSubscription | body | Use to creates a subscription to RAB Release notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription update to RAB Release notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content. Successful deletion of Rab Release subscription |

### /subscriptions/ca_reconf

#### GET
##### Description:

The GET method can be used to request information about the ca_reconf subscriptions for this requestor

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Response body contains the list of links to requestors ca_reconf subscriptions. | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### POST
##### Description:

Creates a subscription to Carrier Aggregation Reconfiguration notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| CaReConfSubscriptionPost | body | Use to creates a subscription to Carrier Aggregation Reconfiguration notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Successful subscription to Carrier Aggregation Reconfiguration notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 415 | Unsupported Media Type | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

### /subscriptions/ca_reconf/{subscriptionId}

#### GET
##### Description:

Gets a subscription to Carrier Aggregation Reconfiguration notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Subscription information regarding Carrier Aggregation Reconfiguration notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 429 | Too Many Requests | object |

#### PUT
##### Description:

Updates a subscription to Carrier Aggregation Reconfiguration notifications from Radio Network Information Service

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |
| CaReConfSubscription | body | Use to creates a subscription to Carrier Aggregation Reconfiguration notifications based on the filter criteria | Yes | object |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful subscription to Carrier Aggregation Reconfiguration notifications | object |
| 400 | Bad Request | object |
| 401 | Unauthorized | object |
| 403 | Forbidden | object |
| 404 | Not Found | object |
| 406 | Not Acceptable | object |
| 412 | Precondition failed | object |
| 422 | Unprocessable Entity | object |
| 429 | Too Many Requests | object |

#### DELETE
##### Description:

Method to delete a subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription Id, specifically the "self" returned in the subscription request | Yes | string (uri) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### Models


#### ProblemDetails

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| type | string (uri) | A URI reference according to IETF RFC 3986 that identifies the problem type | No |
| title | string | A short, human-readable summary of the problem type | No |
| status | integer (uint32) | The HTTP status code for this occurrence of the problem | No |
| detail | string | A human-readable explanation specific to this occurrence of the problem | No |
| instance | string (uri) | A URI reference that identifies the specific occurrence of the problem | No |

#### PlmnInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| timeStamp | [TimeStamp](#timestamp) |  | No |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | Yes |
| ecgi | [Ecgi](#ecgi) |  | Yes |

#### RabInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| timeStamp | [TimeStamp](#timestamp) |  | No |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | Yes |
| requestId | string (string) | Unique identifier allocated by the Mobile Edge application for the Information request. | Yes |
| cellUserInfo | [ [CellUserInfo](#celluserinfo) ] |  | No |

#### S1BearerInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| timeStamp | [TimeStamp](#timestamp) |  | No |
| s1UeInfo | [ [S1UeInfo](#s1ueinfo) ] |  | Yes |

#### S1UeInfo

The information on users per cell.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| tempUeId | [ [TempUeId](#tempueid) ] |  | Yes |
| associateId | [ [AssociateId](#associateid) ] |  | No |
| ecgi | [ [Ecgi](#ecgi) ] |  | Yes |
| s1BearerInfoDetailed | [ [S1BearerInfoDetailed](#s1bearerinfodetailed) ] |  | Yes |

#### S1BearerInfoDetailed

Information on UEs in the specific cell.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| erabId | integer | The element that uniquely identifies a S1 bearer for a specific UE, as defined in ETSI TS 136 413 | Yes |
| s1EnbInfo | [S1EnbInfo](#s1enbinfo) |  | Yes |
| sGwInfo | [SGwInfo](#sgwinfo) |  | No |

#### TempUeId

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| mmec | string | MMEC as defined in ETSI TS 136 413 | Yes |
| mtmsi | string | M-TMSI as defined in ETSI TS 136 413 | Yes |

#### S1EnbInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ipAddress | string | eNB transport layer address of this S1 bearer. | Yes |
| tunnelId | string | eNB GTP-U TEID of this S1 bearer. | Yes |

#### SGwInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ipAddress | string | SGW transport layer address of this S1 bearer. | Yes |
| tunnelId | string | SGW GTP-U TEID of this S1 bearer. | Yes |

#### TimeStamp

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| seconds | integer (uint32) | The seconds part of the time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC | Yes |
| nanoSeconds | integer (uint32) | The nanoseconds part of the time. Time is defined as Unix-time since January 1, 1970, 00:00:00 UTC | Yes |

#### CellUserInfo

The information on users per cell.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ecgi | [Ecgi](#ecgi) |  | Yes |
| ueInfo | [ [UeInfo](#ueinfo) ] |  | Yes |

#### Ecgi

E-UTRAN CelI Global Identifier as defined in 3GPP TS 36.413

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| plmn | [Plmn](#plmn) |  | Yes |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | Yes |

#### Plmn

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| mcc | string (string) | The Mobile Country Code part of PLMN Identity as defined in 3GPP TS 36.413 | Yes |
| mnc | string (string) | The Mobile Network Code part of PLMN Identity as defined in 3GPP TS 36.413 | Yes |

#### UeInfo

Information on UEs in the specific cell.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| associateId | [ [AssociateId](#associateid) ] |  | No |
| erabInfo | [ [ErabQosParameters](#erabqosparameters) ] |  | Yes |

#### AssociateId

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| type | string | Numeric value (0-255) corresponding to specified type of identifier | Yes |
| value | string | Value for the identifier | Yes |

#### ErabQosParameters

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| qci | integer | QoS Class Identifier as defined in TS 23.401 | No |
| qos_information | [QosInformation](#qosinformation) |  | No |

#### QosInformation

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| erabMbrDl | integer | This IE indicates the maximum downlink E-RAB Bit Rate as defined in TS 23.401 for this bearer. | Yes |
| erabMbrUl | integer | This IE indicates the maximum uplink E-RAB Bit Rate as defined in TS 23.401 for this bearer. | Yes |
| erabGbrDl | integer | This IE indicates the guaranteed  downlink E-RAB Bit Rate as defined in TS 23.401 for this bearer. | Yes |
| erabGbrUl | integer | This IE indicates the guaranteed  uplink E-RAB Bit Rate as defined in TS 23.401 for this bearer. | Yes |

#### SubscriptionLinkList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| _links | [Link](#link) |  | Yes |
| subscription | [ [Subscription](#subscription) ] |  | No |

#### MeasRepUeSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssocTri](#filtercriteriaassoctri) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### MeasRepUeSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssocTri](#filtercriteriaassoctri) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### S1BearerSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| eventType | [EventType](#eventtype) |  | No |
| s1BearerSubscriptionCriteria | [S1BearerSubscriptionCriteria](#s1bearersubscriptioncriteria) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### S1BearerSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| eventType | [EventType](#eventtype) |  | No |
| s1BearerSubscriptionCriteria | [S1BearerSubscriptionCriteria](#s1bearersubscriptioncriteria) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabEstSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabEstSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabModSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabModSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabRelSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### RabRelSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssocQci](#filtercriteriaassocqci) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### CaReConfSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssoc](#filtercriteriaassoc) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### CaReConfSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssoc](#filtercriteriaassoc) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### CellChangeSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssocHo](#filtercriteriaassocho) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### CellChangeSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssocHo](#filtercriteriaassocho) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### MeasTaSubscriptionPost

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| filterCriteria | [FilterCriteriaAssoc](#filtercriteriaassoc) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### MeasTaSubscription

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| callbackReference | string (uri) | URL selected by the Mobile Edge application to receive notifications on the subscribed RNIS information. | Yes |
| _links | [Link](#link) |  | Yes |
| filterCriteria | [FilterCriteriaAssoc](#filtercriteriaassoc) |  | Yes |
| expiryDeadline | [TimeStamp](#timestamp) |  | No |

#### Link

List of hyperlinks related to the resource

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| self | string (uri) | URI referring to a resource | No |

#### Subscription

A link to a subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| href | string (uri) | URI referring to a resource | Yes |
| subscriptionType | [SubscriptionType](#subscriptiontype) |  | Yes |

#### SubscriptionType

Numeric value corresponding to specified type of subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| SubscriptionType | string | Numeric value corresponding to specified type of subscription. |  |

#### FilterCriteriaAssoc

List of filtering criteria for the subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | No |
| associateId | [AssociateId](#associateid) |  | No |
| plmn | [Plmn](#plmn) |  | No |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | No |

#### FilterCriteriaAssocQci

List of filtering criteria for the subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | No |
| associateId | [AssociateId](#associateid) |  | No |
| plmn | [Plmn](#plmn) |  | No |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | No |
| qci | integer | QoS Class Identifier as defined in TS 23.401 | No |

#### FilterCriteriaAssocHo

List of filtering criteria for the subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | No |
| associateId | [AssociateId](#associateid) |  | No |
| plmn | [Plmn](#plmn) |  | No |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | No |
| hoStatus | [HoStatus](#hostatus) |  | No |

#### FilterCriteriaAssocTri

List of filtering criteria for the subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| appInsId | string (string) | Unique identifier for the mobile edge application instance | No |
| associateId | [AssociateId](#associateid) |  | No |
| plmn | [Plmn](#plmn) |  | No |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | No |
| trigger | [Trigger](#trigger) |  | No |

#### S1BearerSubscriptionCriteria

List of filtering criteria for the subscription.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| associateId | [AssociateId](#associateid) |  | No |
| plmn | [Plmn](#plmn) |  | No |
| cellId | [ binary ] | The E-UTRAN Cell Identity as a bit string (size (28)), as defined in 3GPP TS 36.413 | No |
| erabId | integer | The element that uniquely identifies a S1 bearer for a specific UE, as defined in ETSI TS 136 413 | No |

#### HoStatus

Description of the subscribed to event

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| HoStatus | string | Description of the subscribed to event |  |

#### EventType

Description of the subscribed event.

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| EventType | string | Description of the subscribed event. |  |

#### Trigger

Unique identifier for the mobile edge application instance

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Trigger | string | Unique identifier for the mobile edge application instance |  |

#### ErabQosParameters_qci

QoS Class Identifier as defined in TS 23.401

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| qosInformation | [QosInformation](#qosinformation) |  | No |