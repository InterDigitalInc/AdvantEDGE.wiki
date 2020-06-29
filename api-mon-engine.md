# AdvantEDGE Monitoring Engine REST API
This API provides AdvantEDGE microservice & scenario deployment status information collected in the Monitoring Engine. <p>**Micro-service**<br>[meep-mon-engine](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/go-apps/meep-mon-engine) <p>**Type & Usage**<br>Platform interface to retrieve AdvantEDGE microservice & scenario deployment status information <p>**Details**<br>API details available at _your-AdvantEDGE-ip-address/api_

## Version: 1.0.0

**Contact information:**  
InterDigital AdvantEDGE Support  
AdvantEDGE@InterDigital.com  

**License:** [Apache 2.0](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/LICENSE)

[GitHub Wiki](https://github.com/InterDigitalInc/AdvantEDGE/wiki)
### /states

#### GET
##### Summary:

Get pods states

##### Description:

Get status information of Core micro-services pods and Scenario pods

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| type | query | Pod type | No | string |
| sandbox | query | Sandbox name | No | string |
| long | query | Return detailed status information | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | [PodsStatus](#podsstatus) |

### Models


#### PodStatus

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| podType | string | Pod type | No |
| sandbox | string | Pod Sandbox | No |
| name | string | Pod name | No |
| namespace | string | Pod namespace | No |
| meepApp | string | Pod process name | No |
| meepOrigin | string | Pod origin(core, scenario) | No |
| meepScenario | string | Pod scenario name | No |
| phase | string | Pod phase | No |
| podInitialized | string | Pod initialized (true/false) | No |
| podReady | string | Pod ready (true/false) | No |
| podScheduled | string | Pod scheduled (true/false) | No |
| podUnschedulable | string | Pod unschedulable (true/false) | No |
| podConditionError | string | Pod error message | No |
| containerStatusesMsg | string | Failed container error message | No |
| nbOkContainers | string | Number of containers that are up | No |
| nbTotalContainers | string | Number of total containers in the pod | No |
| nbPodRestart | string | Number of container failures leading to pod restarts | No |
| logicalState | string | State that is mapping the kubernetes api state | No |
| startTime | string | Pod creation time | No |

#### PodsStatus

List of all pods status

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| podStatus | [ [PodStatus](#podstatus) ] |  | No |