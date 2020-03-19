# AdvantEDGE Metrics Service Notification REST API
This API enables the Metrics Service to post metrics measurements/events to edge applications <p>**Micro-service**<br>None <p>**Type & Usage**<br>User's Edge Applications subscribing to Metrics measurements/events must implement this API <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>This API is not exposed by default on the AdvantEDGE platform

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /network/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE Metrics Service to issue a callback notification towards an ME application with a Network Metrics subscription

##### Description:

Network metrics subscription notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription | Yes | string |
| Notification | body | Network Notification | Yes | [NetworkNotification](#networknotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /event/{subscriptionId}

#### POST
##### Summary:

This operation is used by the AdvantEDGE Metrics Service to issue a callback notification towards an ME application with an Event subscription

##### Description:

Events subscription notification

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| subscriptionId | path | Identity of a notification subscription | Yes | string |
| Notification | body | Event Notification | Yes | [EventNotification](#eventnotification) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |
