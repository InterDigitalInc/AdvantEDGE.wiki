## Pre-requisites

- Setup [AdvantEDGE Runtime Environment](https://github.com/InterDigitalInc/AdvantEDGE/wiki/runtime-environment)
- Install and configure [meepctl CLI tool](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md)

## Summary

- [`meepctl deploy dep`](#dependencies)
- [`meepctl dockerize all`](#dockerization)
- [`meepctl deploy core`](#core)

###### Note

> As per the Docker/Kubernetes workflow, Docker images must be stored in a Docker registry prior to being deployed.

## Deployment

AdvantEDGE deployment is achieved through the [_meepctl CLI tool_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md)

AdvantEDGE micro-services are classified in two groups: _core_ & _dependencies_. [_meepctl_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) tool is used to create & destroy these micro-services on the K8s cluster; this is achieved through the [_deploy_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_deploy.md) & [_delete_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_delete.md) commands.

### Dependencies

The first step is to deploy the _dependencies_. The following command creates the micro-services required to run AdvantEDGE on a K8s cluster (e.g. docker registry, Elastic Stack, etc).

```
# Temporary meepctl patch to manually create certificate directory if it does not exist
mkdir -p ~/.meep/certs

meepctl deploy dep
```

Typically, when a new AdvantEDGE version becomes available, only _core_ components need to be updated and the _dependencies_ may be kept up & running. If they must be removed, the following command may be used to remove the _dependencies_.

```
meepctl delete dep
```

### Dockerization

Prior to deploying AdvantEDGE _core_ components, an intermediate step is needed. Container images of AdvantEDGE micro-services must be generated and stored in a Docker registry.

[_meepctl_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) tool is used to dockerize these micro-services and store them in the configured docker registry; this is achieved through the [_dockerize_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_dockerize.md) command.

```
meepctl dockerize all
```

The default docker registry is installed as part of the AdvantEDGE _dependencies_ deployment described above. Make sure the _dependencies_ are running prior to creating the AdvantEDGE docker images.

###### Note

> This default registry is configurable in _meepctl_ if a different public registry or local node docker registry is required instead.

To verify that the operation was successful, you can list the local registry content and verify the creation time of the AdvantEDGE containers

```
docker images | grep meep
```

### Core

After deploying the _dependencies_ and creating docker images for the _core_ components, the _core_ micro-services may be deployed using the following command.

```
meepctl deploy core
```

To update the _core_ components when a new AdvantEDGE version becomes available, you must delete and re-deploy the _core_ group.

```
meepctl delete core
meepctl deploy core
```

Alternatively `meepctl deploy core --force` achieves the same result.

Our favorite command to verify if everything is running
```
kubectl get pods | grep meep

meep-couchdb-couchdb-0                       2/2     Running   0          2m56s
meep-ctrl-engine-86d9c74c9b-6blbn            1/1     Running   0          23s
meep-docker-registry-6f845578dd-kmfgm        1/1     Running   0          3m1s
meep-elasticsearch-client-68dc699587-cplr8   1/1     Running   0          3m1s
meep-elasticsearch-data-0                    1/1     Running   0          3m1s
meep-elasticsearch-master-0                  1/1     Running   0          3m1s
meep-elasticsearch-master-1                  1/1     Running   0          118s
meep-filebeat-vvgdx                          1/1     Running   0          2m56s
meep-kibana-7654648664-fsrwz                 1/1     Running   0          2m59s
meep-kube-state-metrics-bc79c7c87-wjfxb      1/1     Running   0          2m53s
meep-loc-serv-7cbbf59b55-729rw               1/1     Running   1          21s
meep-metricbeat-fffd56479-ppw4p              1/1     Running   0          2m52s
meep-metricbeat-xvhh9                        1/1     Running   0          2m52s
meep-mg-manager-677c67d8-pr42q               1/1     Running   1          19s
meep-mon-engine-7c8f877bdd-p2bx4             1/1     Running   1          22s
meep-redis-master-0                          1/1     Running   0          2m54s
meep-redis-slave-57779dd978-2g485            1/1     Running   0          2m54s
meep-tc-engine-587b784fb4-krw8z              1/1     Running   1          20s
meep-webhook-678db59d7d-jrdg8                1/1     Running   0          17s
```
Alternatively, a green indicator on the top right corner of the frontend indicates that all the pods are running.<br>
If some pods are not, indicator will be red & hovering indicates which pods are missing.

When finished using AdvantEDGE:

```
meepctl delete core
meepctl delete dep
```

###### Note

> AdvantEDGE dependencies are a pre-requisite needed by the core group. Therefore behavior is undefined if the dependency group is absent/deleted when core containers are deployed
