## Feature Overview

In certain cases, a user may need to run scenario applications on a specific k8s node within the AdvantEDGE cluster. For example:

* Applications may require specific hardware (GPU, CPU, etc.) available on a single node only
* Scenarios with several client/server applications may require specific node placement in order to minimize network traffic between k8s nodes

## How to enable Pod Placement

The AdvantEDGE platform provides a configuration field named **_Placement Identifier_** that allows the user to specify the host name of the node where an application must be scheduled. If not specified, the default k8s scheduling algorithm is used. If specified, the k8s scheduler will only schedule the pod on a node with the requested host name. If no matching node is found in the cluster then the pod will remain in _Pending_ state.

Pod Placement compares the user-provided host name with the k8s node label `kubernetes.io/hostname=<host name>`. This label value can be obtained from the k8s cluster nodes by running the command `kubectl describe nodes | grep hostname`.

It should also be noted that Pod Placement does not apply to scenario application elements defined using user helm charts. If such applications require specific placement, the following must be added to the application helm chart:

```
affinity: 
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - <host name>
```
