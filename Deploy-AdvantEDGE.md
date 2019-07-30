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
kubectl get pods
```

When finished using AdvantEDGE:

```
meepctl delete core
meepctl delete dep
```

###### Note

> AdvantEDGE dependencies are a pre-requisite needed by the core group. Therefore behavior is undefined if the dependency group is absent/deleted when core containers are deployed
