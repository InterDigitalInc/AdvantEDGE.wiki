## Pre-requisites

- Setup [AdvantEDGE Runtime Environment](https://github.com/InterDigitalInc/AdvantEDGE/wiki/runtime-environment)
- Install and configure [meepctl CLI tool](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md)

## Summary

- [Configure deployment](#configuration)
- [`meepctl deploy dep`](#dependencies)
- [`meepctl dockerize all`](#dockerization)
- [`meepctl deploy core`](#core)

> **NOTE:** As per the Docker/Kubernetes workflow, Docker images must be stored in a Docker registry prior to being deployed.

## Configuration
AdvantEDGE deployments may be configured by modifying the deployment settings in the repo configuration file.

A detailed list of the configurable parameters with their default values is provided in the [Deployment cheat sheet - _Deployment Configuration_](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deployment-cheat-sheet#deployment-configuration).

> **NOTE:** For private deployments, we recommend using the default configuration settings

## Deployment
AdvantEDGE deployment is achieved using the [_meepctl CLI tool_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md).

AdvantEDGE micro-services are classified in two groups: _core_ & _dependencies_. [_meepctl_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl.md) tool is used to create & destroy these micro-services on the K8s cluster; this is achieved through the [_deploy_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_deploy.md) & [_delete_](https://github.com/InterDigitalInc/AdvantEDGE/blob/master/docs/meepctl/meepctl_delete.md) commands.

### Dependencies
The first step is to deploy the _dependencies_. The following command creates the micro-services required to run AdvantEDGE on a K8s cluster (e.g. docker registry, ingress, etc).

```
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

> **NOTE:** This default registry is configurable in _meepctl_ if a different public registry or local node docker registry is required instead.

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
kubectl get pods --all-namespaces | grep meep
default       meep-couchdb-couchdb-0                          1/1     Running   0          26h
default       meep-docker-registry-65b77797cb-95qs5           1/1     Running   0          26h
default       meep-grafana-7b954dcddd-dklmv                   1/1     Running   0          26h
default       meep-influxdb-0                                 1/1     Running   0          26h
default       meep-ingress-controller-7xmkb                   1/1     Running   0          26h
default       meep-ingress-default-backend-74fc9c869f-tw82h   1/1     Running   0          26h
default       meep-kube-state-metrics-6ff5b7d96-j98sb         1/1     Running   0          26h
default       meep-mon-engine-7b77768b9d-7stv4                1/1     Running   0          21h
default       meep-open-map-tiles-7d99b886f-8979k             1/1     Running   0          26h
default       meep-platform-ctrl-669d4889ff-8bsvt             1/1     Running   0          21h
default       meep-postgis-0                                  1/1     Running   0          26h
default       meep-redis-master-0                             1/1     Running   0          26h
default       meep-redis-slave-dfdb46754-xtcwg                1/1     Running   0          26h
default       meep-virt-engine-6455c6854c-xxxvd               1/1     Running   0          21h
default       meep-webhook-6865678784-vdnft                   1/1     Running   0          21h
```

Alternatively, a green indicator on the top right corner of the frontend indicates that all the pods are running.<br>
If some pods are not, indicator will be red & hovering indicates which pods are missing.

When finished using AdvantEDGE:

```
meepctl delete core
meepctl delete dep
```

> **NOTE:** AdvantEDGE dependencies are a pre-requisite needed by the core group. Therefore behavior is undefined if the dependency group is absent/deleted when core containers are deployed
