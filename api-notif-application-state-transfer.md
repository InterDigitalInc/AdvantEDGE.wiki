# AdvantEDGE Mobility Group Application Notification REST API
This API enables the Mobility Group Service to post state transfer events to edge applications <p>**Micro-service**<br>None <p>**Type & Usage**<br>User's Edge Applications participating in a Mobility Group must implement this API <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address:30000/api_ <p>**Default Port**<br>This API is not exposed by default on the AdvantEDGE platform

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /mg/event

#### POST
##### Summary:

Send event notification to registered Mobility Group Application

##### Description:



##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| event | body | Mobility Group event notification | Yes | [MobilityGroupEvent](#mobilitygroupevent) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 400 | Bad request |
| 404 | Not found |
