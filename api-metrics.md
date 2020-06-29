# AdvantEDGE Metrics Service REST API
Metrics Service provides metrics about the active scenario <p>**Micro-service**<br>[meep-metrics-engine](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-metrics-engine) <p>**Type & Usage**<br>Platform Service used by control/monitoring software and possibly by edge applications that require metrics <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /metrics/query/http

#### POST
##### Description:

Returns Http metrics according to specificed parameters

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| params | body | Query parameters | Yes | [HttpQueryParams](#httpqueryparams) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [HttpMetricList](#httpmetriclist) |
| 404 | Not found |  |
| 500 | Internal server error |  |

### /metrics/query/network

#### POST
##### Description:

Returns Network metrics according to specificed parameters

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| params | body | Query parameters | Yes | [NetworkQueryParams](#networkqueryparams) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [NetworkMetricList](#networkmetriclist) |
| 404 | Not found |  |
| 500 | Internal server error |  |

### /metrics/subscriptions/network

#### GET
##### Description:

Returns all Network subscriptions

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [NetworkSubscriptionList](#networksubscriptionlist) |
| 500 | Internal server error |  |

#### POST
##### Description:

Create a Network subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| params | body | Network subscription parameters | Yes | [NetworkSubscriptionParams](#networksubscriptionparams) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Created | [NetworkSubscription](#networksubscription) |
| 500 | Internal server error |  |

### /metrics/subscriptions/network/{subscriptionId}

#### GET
##### Description:

Returns a Network subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID - returned when the subscription was created | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [NetworkSubscription](#networksubscription) |
| 404 | Not found |  |
| 500 | Internal server error |  |

#### DELETE
##### Description:

Returns a Network subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID - returned when the subscription was created | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | deleted |
| 404 | Not found |
| 500 | Internal server error |

### /metrics/query/event

#### POST
##### Description:

Returns Event metrics according to specificed parameters

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| params | body | Query parameters | Yes | [EventQueryParams](#eventqueryparams) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [EventMetricList](#eventmetriclist) |
| 404 | Not found |  |
| 500 | Internal server error |  |

### /metrics/subscriptions/event

#### GET
##### Description:

Returns all Event subscriptions

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [EventSubscriptionList](#eventsubscriptionlist) |
| 500 | Internal server error |  |

#### POST
##### Description:

Create an Event subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| params | body | Event subscription parameters | Yes | [EventSubscriptionParams](#eventsubscriptionparams) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Created | [EventSubscription](#eventsubscription) |
| 500 | Internal server error |  |

### /metrics/subscriptions/event/{subscriptionId}

#### GET
##### Description:

Returns an Event subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID - returned when the subscription was created | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [EventSubscription](#eventsubscription) |
| 404 | Not found |  |
| 500 | Internal server error |  |

#### DELETE
##### Description:

Returns an Event subscription

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Subscription ID - returned when the subscription was created | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | deleted |
| 404 | Not found |
| 500 | Internal server error |
