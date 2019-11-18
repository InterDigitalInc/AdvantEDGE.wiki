# AdvantEDGE Metrics Service REST API
Metrics Service provides metrics about the active scenario <p>**Micro-service**<br>[meep-metrics-engine](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-metrics-engine) <p>**Type & Usage**<br>Platform Service used by control/monitoring software and possibly by edge applications that require metrics <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>`30005`

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /metrics

#### GET
##### Description:

Used to get a list of all metrics for a specific message type, destination pd and source pod combination

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| dest | query | Pod where the log message is taken from | No | string |
| dataType | query | Log Message Type | No | string |
| src | query | Pod that originated the metrics logged in the message | No | string |
| starTime | query | Starting timestamp of time range | No | string |
| stopTime | query | Ending timestamp of time range | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Successful response to a query regarding metrics based on search criteria | [LogResponseList](#logresponselist) |
| 404 | Not found |  |
| 500 | Internal server error |  |

### Models


#### LogResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| dest | string | Pod where the log message is taken from | Yes |
| dataType | string | Pod where the log message is taken from | Yes |
| src | string | Pod that originated the metrics logged in the message | Yes |
| timestamp | string | System time at which the metric was logged | Yes |
| data | object |  | No |

#### LogResponseList

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| logResponse | [ [LogResponse](#logresponse) ] |  | No |

#### Inline_response_200

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| logResponseList | [LogResponseList](#logresponselist) |  | No |